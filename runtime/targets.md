---
description: cincc 的四个机器码目标：x86_64-linux ELF、x86_64-windows PE32+、aarch64-linux ELF 与 aarch64-darwin Mach-O —— 容器布局、系统调用 ABI、功能号支持矩阵与验证方式。
---

# 机器码目标与平台后端

`cincc` 把同一份 CIN 源码编译成四种平台的原生可执行文件。四条出口共用同一个
前端（`codecin/native/compiler`）与同一套 IR，区别只在**指令选择器**与
**可执行文件容器**：

| `-target` | 产物 | 容器写出器 | 系统调用 ABI | 指令选择器 |
| --- | --- | --- | --- | --- |
| `x86_64-linux` | ELF64 可执行 | `mc/elf.go` | Linux x86-64，`rax` 放号 + `syscall` | `mc/x86_64.go` |
| `x86_64-windows` | PE32+ 可执行 | `mc/pe.go` | Win64 API（只导入 `kernel32`，无 CRT） | `mc/x86_64.go` |
| `aarch64-linux` | ELF64 可执行 | `mc/elf_aarch64.go` | Linux ARM64，`x8` 放号 + `svc #0` | `mc/aarch64.go` |
| `aarch64-darwin` | Mach-O 可执行 | `mc/macho.go` | XNU ARM64，`x16` 放号 + 进位标志判错 | `mc/aarch64.go` |

四个目标都是**单文件、无第三方动态依赖**的产物：ELF 只有一段 `PT_LOAD`，PE 只导入
`kernel32.dll`，Mach-O 只挂 `/usr/lib/dyld` 且不链接任何 dylib。它们都不经过 C 编译器，
也不经过 UCBC 字节码。

## 用法

### cincc 直接调用

```bash
cd codecin/native && go build -o cincc ./cmd/cincc

./cincc -o hi          hi.cin                          # 默认 x86_64-linux
./cincc -o hi.exe      -target x86_64-windows  hi.cin
./cincc -o hi-arm64    -target aarch64-linux   hi.cin
./cincc -o hi-mac      -target aarch64-darwin  hi.cin
```

`-target` 必须排在入口文件**之前**——Go 的 flag 解析遇到第一个位置参数就停，
写在后面会被当成多余参数。目标名不在上表内时报
`cincc: 暂不支持目标 <name>` 并以退出码 2 结束。

### Python CLI

`--native` / `--native-out` 用 `--build-target` 选目标，写法是 `OS/ARCH`：

| `--build-target` | 传给 cincc 的 `-target` |
| --- | --- |
| `linux/amd64`、`linux/x86_64` | `x86_64-linux` |
| `linux/arm64`、`linux/aarch64` | `aarch64-linux` |
| `windows/amd64`、`windows/x86_64` | `x86_64-windows` |
| `darwin/arm64`、`darwin/aarch64` | `aarch64-darwin` |

其他值直接报 `cincc 暂不支持目标 <OS/ARCH>`，不会退化成默认目标。

```bash
codecin hello.cin --native --build-target linux/arm64    # 编译并运行 (交叉目标需对应平台或 WSL)
codecin hello.cin --native-out hi.arm --build-target linux/arm64
codecin hello.cin --native-out hi.exe --build-target windows/amd64
codecin hello.cin --native-out hi.mac --build-target darwin/arm64
```

::: warning 不指定 `--build-target` 时的默认目标

- **Windows 宿主**：默认 `x86_64-windows`（本机 PE 直出，产物带 `.exe`）。
  若程序用到 Windows 后端尚未实现的宿主能力，CLI 自动改用
  `x86_64-linux` 并经 WSL 运行，并打印一行黄色提示。
- **Linux / macOS 宿主**：默认仍是 `x86_64-linux`。也就是说在 Apple Silicon
  上直接跑 `codecin hello.cin --native` 会得到一个**本机跑不了的 Linux ELF**，
  必须显式加 `--build-target darwin/arm64`。
- 交叉产出的 ELF/Mach-O 只在对应平台上能执行；`--native`（不指定
  `--native-out`）在 Windows 上遇到底层是 ELF 时会经 WSL 启动，找不到 WSL 就报
  `产物是 Linux ELF，Windows 无法直接运行`。

:::

### mkn 项目

`mkn build --native` 同样接受 `--build-target`，产物写到
`target/<name>-<version>`（`x86_64-windows` 追加 `.exe`）：

```bash
mkn build --native                                     # Windows 宿主出 PE
mkn build --native --build-target linux/arm64
mkn build --native --build-target darwin/arm64 -o dist/app-mac
```

未指定时与 CLI 一致：Windows 宿主出 PE，其余平台走 `cincc` 的默认目标。

## 容器布局要点

### x86_64-linux：ELF64

- 基址 `0x400000`，入口固定 `0x400078`（`Ehdr` 64 字节 + 一个 `Phdr` 56 字节）。
- 只有一个 `PT_LOAD` 段，权限 `RWE` 全开——机器码与静态数据同段，省掉重定位；
  VM 内存（1 GiB）另由入口处的 `mmap` 取得，不占文件体积。
- 编译器静态数据从 `0x410000`（`dataBase`）开始，中间的地址空洞由内核零填。

### x86_64-windows：PE32+

- `ImageBase` 固定 `0x200000`（不是链接器默认的 `0x140000000`），
  `AddressOfEntryPoint = 0x1000`。
- 导入表只有一个 DLL（`kernel32.dll`）、24 个符号：`GetStdHandle` / `WriteFile` /
  `ExitProcess` / `VirtualAlloc` / `GetSystemTimeAsFileTime` / `GetTickCount64` /
  `Sleep` / `GetTempPathA` / `CreateFileA` / `ReadFile` / `CloseHandle` /
  `DeleteFileA` / `GetFileAttributesA` / `CreateDirectoryA` / `RemoveDirectoryA` /
  `MoveFileA` / `CopyFileA` / `GetFileSizeEx` / `GetFileTime` / `GetCurrentDirectoryA` /
  `SetCurrentDirectoryA` / `FindFirstFileA` / `FindNextFileA` / `FindClose`。
  没有 CRT，也不依赖 msvcrt。
- 文件/目录一律走 **ANSI（`*A`）系列**，CIN 字符串按 UTF-8 字节原样传入。因此
  非 ASCII 路径只在系统 ANSI 代码页与 UTF-8 一致时可靠；中文 Windows（GBK 代码页）
  上这类路径会失效——这是 PE 后端的已知限制，默认 `.sdgcc` 引擎路径没有这个问题。

### aarch64-linux：ELF64

与 x86-64 版布局同构（基址 `0x400000`、入口 `0x400078`），差别只有
`e_machine = 183`（`EM_AARCH64`）与指令编码。

### aarch64-darwin：Mach-O + ad-hoc 签名

macOS 对 arm64 可执行文件的签名是硬性要求，缺签名的进程会被内核直接
`Killed: 9`，所以 `mc/macho.go` 不只是"写个头"，而是把签名一起算出来：

| 项 | 取值 |
| --- | --- |
| 魔数 / CPU | `MH_MAGIC_64 (0xFEEDFACF)` / `CPU_TYPE_ARM64 (0x0100000C)` |
| 文件类型 / 标志 | `MH_EXECUTE (2)` / `MH_PIE｜MH_NOUNDEFS (0x00200001)` |
| 页大小 | 16 KiB（`0x4000`，不是 x86-64 的 4 KiB） |
| `__PAGEZERO` | `0` 起，长度 `0x100000000` |
| `__TEXT` | `0x100000000` 起，固定 `0x10000`（64 KiB），`r-x` |
| `__DATA` | `0x100010000` 起，`rw-` |
| `__LINKEDIT` | 签名 blob，页面向上对齐 |
| 装载命令 | `LC_SEGMENT_64`×4、`LC_MAIN`、`LC_LOAD_DYLINKER`、`LC_BUILD_VERSION`、`LC_CODE_SIGNATURE` |

两个容易踩的点：

- `LC_MAIN.entryoff` 是**相对 `__TEXT` 段起点**的文件偏移，不是段内偏移也不是
  虚拟地址；写成别的值会在 `dyld` 启动阶段报错退出。
- ad-hoc 签名是 `SuperBlob (0xFADE0CC0)` 里套一个
  `CodeDirectory (0xFADE0C02)`：对签名 blob 之前的全部字节（头 + 装载命令 + 代码 +
  数据）**按 4 KiB 一页**算 SHA-256（`pageSize` 字段记的是 `log2(4096)=12`，与段的
  16 KiB 对齐无关），`codeLimit` 就是签名起始偏移；`__LINKEDIT` 的 `vmsize` 再按
  16 KiB 向上取整。

## 功能号支持矩阵

四个后端都实现了语言核心（运算、字符串、数组/struct、分支循环、函数调用、
`malloc`、浮点数与超越函数），差异集中在**宿主能力**上（✓ 已实现，— 未实现）：

| 功能号 | 能力 | x86_64-linux | x86_64-windows | aarch64-linux | aarch64-darwin |
| --- | --- | --- | --- | --- | --- |
| 0–12 | `sqrt` / `pow` / `sin` / `cos` / `tan` / 浮点四则 / `fcmp` / 互转 | ✓ | ✓ | ✓ | ✓ |
| 13–15 | `rand` / `srand` / `time` | ✓ | ✓ | ✓ | ✓ |
| 16–17 | `strlen` / `strcmp` | ✓ | ✓ | ✓ | ✓ |
| 20 | `malloc`（bump 分配器） | ✓ | ✓ | ✓ | ✓ |
| 22–26 | `itoa` / `ftoa` / 打印 / 拼接 / 布尔转字符串 | ✓ | ✓ | ✓ | ✓ |
| 28–38 | `substr` / `indexof` / 大小写 / `floor` / `ceil` / `round` / `atoi` / `trim` | ✓ | ✓ | ✓ | ✓ |
| 51–58 | 文件读写 / 追加 / 存在 / 删除 / 大小 / 建目录 / `dir_list` | ✓ | ✓ | ✓ | ✓ |
| 63 / 66 | `os_name` / `cwd` | ✓ | ✓ | ✓ | ✓ |
| 80–82 | `path_join` / `path_basename` / `path_dirname` | — | — | ✓ | ✓ |
| 83 | `path_abs` | ✓ | ✓ | ✓ | ✓ |
| 93–96 | `cpu_count` / `arch_name` / `mem_info` / `is_android` | — | ✓ | — | — |
| 129–131 | `arg_count` / `arg` / `readline` | — | ✓ | — | — |
| 84–88 | `file_copy` / `file_move` / `dir_remove` / `is_dir` / `file_mtime` | ✓ | ✓ | ✓ | ✓ |
| 89–92 | `temp_dir` / `chdir` / `time_ms` / `sleep_ms` | ✓ | ✓ | ✓ | ✓ |
| 137 | `allocframe` | ✓ | ✓ | ✓ | ✓ |
| 147–150 | TCP `dial` / `send` / `recv` / `close` | ✓ | — | — | — |
| 153–156 | UDP `open` / `sendto` / `recvfrom` / `close` | ✓ | — | — | — |

四个目标**都还没有**（用默认 `.sdgcc` 路径才有）：

| 功能号 | 能力 | 缺了会怎样 |
| --- | --- | --- |
| 97–99 | `http_get` / `http_post` / `download` | HTTP 封装不可用（`net.cin` 实际先卡在 145） |
| 100–102 | `sha256` / `base64` | — |
| 117–125、128 | 键盘轮询与 GUI 窗口/鼠标 | `key.cin`（117）、`gui.cin`（119）编译失败 |
| 129–131 | `arg_count` / `arg` / `readline` | 仅 `x86_64-windows` 已实现; 其余三个目标仍报 `暂不支持指令: SYS 129`（`gostd.cin` 因此只在 Windows 的机器码路径可用） |
| 140–144 | FFI `dlopen` / `dlsym` / `ffi_call` | `ffi.cin` 失败（SYS 140） |
| 145–146 | `http_req` / `http_code` | `net.cin` 失败（SYS 145） |
| 157 | `dns_lookup` | 只能对 `tcp_dial` 直连 IP |
| 39–50、59–62、68–79 | 音频 / 画布 / `exec` / `getenv` / Termux API | — |

内置库的实测结论（`codecin/lib/*/src/*.cin` 共 41 个，全部带 `-lib codecin/lib`
编译）：四个目标都是 **35 个通过**，失败的 6 个恰好落在上表未实现区间
（`ffi` 140、`gostd` 129、`gui` 119、`key` 117、`net` 145、`termux` 68）。
也就是说除去这 6 个依赖宿主能力的库，其余纯计算、字符串、容器与文件类库在四个
目标上都能编译通过。

> `x86_64-windows` 此前是 34 个：`io.cin` 卡在 `SYS 83 path_abs`。该功能号已用
> `GetFullPathNameA` 补齐（`mc/win64_fileio.go: winPathAbs`），Windows 因此追平
> 另外三个目标。它的返回值语义与引擎 `filepath.Abs` 逐字对齐，由
> `tests/test_features_native_windows.py::test_pe_path_abs_matches_engine` 守住。

## AArch64 后端实现要点

要给 ARM64 调 bug 或加指令，下面三条是关键背景（代码注释里也有）：

1. **寄存器组在 VM 高端，不在偏移 0**。`x20` 存 `mmap` 返回的 VM 基址，`x19`
   存寄存器组基址（`1 GiB - 2 MiB`）。一开始把寄存器组放在 VM 偏移 0，结果和
   编译器静态数据（也从 0 开始）重叠，字符串字面量被返回值直接写坏。
2. **分支位宽按指令种类分开**。`B`/`BL` 是 26 位偏移，`B.cond`/`CBZ`/`CBNZ`
   只有 19 位。回填时统一按 19 位掩码截断，超过 ±128 KiB 的 `B` 会带着错误的
   符号位跳到映像外。
3. **超越函数是软件实现**。AArch64 没有 x87 的 `fsin`/`fyl2x`/`f2xm1`，
   `mc/aarch64_math.go` 里 `sin`/`cos` 走象限规约 + Taylor，
   `pow` 整数指数走平方乘快速幂、非整数指数走 `2^(y·log2 x)`
   （`log2` 用 atanh 级数、`exp2` 用 Taylor）。与 Go 引擎的误差在 1–2 ULP。

## 验证方式

| 目标 | 怎么验证的 |
| --- | --- |
| `x86_64-windows` | 本机 Windows 直接执行 PE 产物 |
| `x86_64-linux` | 早期在 WSL 实跑；8.1.2 新增的 `SYS 58/83/84–88` 是逐条 `objdump` 反汇编核对 |
| `aarch64-linux` / `aarch64-darwin` | `mc/emu_test.go` 里的 AArch64 解释器按位模式解码、真执行机器码，再与 Go 引擎比对 stdout 与退出码（Linux/Darwin 双模式） |

::: warning ARM64 与 macOS 尚未在真机运行

两个 AArch64 目标目前只有解释器级验证：指令语义、系统调用编号、容器结构都
按真实 ABI 实现并有单测覆盖（Mach-O 结构自检会校验装载命令、签名 blob 与页哈希
覆盖范围），但没有在 Apple Silicon 或 arm64 Linux 机器上执行过。首次在真机
上跑如果失败，优先查 `mc/aarch64_io.go` 里的系统调用参数顺序与
`mc/macho.go` 的签名页数计算。

:::

产物自检（`file` / `otool` 对得上就说明容器没问题）：

```bash
file hello-linux        # ELF 64-bit LSB executable, x86-64
file hello-arm64        # ELF 64-bit LSB executable, ARM aarch64
file hello.exe          # PE32+ executable (console) x86-64
file hello-mac          # Mach-O 64-bit executable arm64
codesign -dv hello-mac  # Signature=adhoc
```

## 相关页面

- [执行路径](/guide/execution-paths)——默认 `.sdgcc` 路径与 `--native` 机器码路径
- [命令行参考](/guide/cli)——`--build-target` 与 `--native` 的完整选项
- [二进制格式](/runtime/formats)——`.sdgcc` / `.bin` / `.crom` 的段式容器
- [Go 原生运行时](/runtime/native)——原生库、cincc 与宿主能力边界
- [mkn 项目构建](/tools/mkn)——`mkn build --native` 的工程用法
