# Code CIN 原生后端现状（交接文档）

> 面向站点读者的版本见 [runtime/targets.md](runtime/targets.md)（机器码目标与平台后端）。
> 后续更新目标见 [roadmap.md](roadmap.md)。本文件不参与文档站构建（`srcExclude`）。

## 1. 架构

```
CIN 源码
  ├─(默认) Python 编译器 ──► .sdgcc 容器（CODE 段 = BIN v3）──► VM / Go native
  └─(--native) cincc (Go) ──► 目标机器码 ──► ELF64 / PE32+ / Mach-O
```

- **Python 只负责 CLI 与日志**：`codecin --native` / `mkn build --native`
  通过 `subprocess` 调用 `cincc`（`CODECIN_CINCC` 可覆盖路径）。
- `cincc` 前端复用 `codecin/native/compiler`（Go），产出 `ir.Program`；
  后端 `codecin/native/mc` 把 IR 直接编码成机器码，**不经过 C、不经过 UCBC**。
- 前端与 IR 是四个目标共用的，差异只在**指令选择器**与**容器写出器**。

## 2. 构建与使用

```bash
cd codecin/native && go build -o cincc ./cmd/cincc

./cincc -o hello            hello.cin                     # 默认 x86_64-linux
./cincc -o hello.exe        -target x86_64-windows hello.cin
./cincc -o hello-arm64      -target aarch64-linux  hello.cin
./cincc -o hello-macho      -target aarch64-darwin hello.cin
```

`-target` 必须写在入口文件之前（Go flag 解析遇第一个位置参数即停）。

Python 入口：

```bash
codecin hello.cin --native                                  # 编译并运行
codecin hello.cin --native-out app                          # 只产出二进制
codecin hello.cin --native-out app.mac --build-target darwin/arm64
mkn build --native --build-target linux/arm64               # 多文件工程
```

`--build-target` 的 `OS/ARCH` → `-target` 映射在两个地方各有一份拷贝
（`codecin/cli.py` 与 `codecin/mkn.py` 的 `_native_target`），改动要同时改两处：

| `OS/ARCH` | `-target` |
| --- | --- |
| `linux/amd64`、`linux/x86_64` | `x86_64-linux` |
| `linux/arm64`、`linux/aarch64` | `aarch64-linux` |
| `windows/amd64`、`windows/x86_64` | `x86_64-windows` |
| `darwin/arm64`、`darwin/aarch64` | `aarch64-darwin` |

未显式指定时：Windows 宿主默认 `x86_64-windows`（失败且报
`Windows 后端暂未实现` 时自动改 `x86_64-linux` 走 WSL），其余宿主默认
`cincc` 的 `x86_64-linux`。

## 3. 文件分布

| 文件 | 职责 |
| --- | --- |
| `mc/x86_64.go` | x86-64 指令编码、寄存器分配、序言/系统调用分发 |
| `mc/x86_64_dirlist.go` | `SYS 58` DIRLIST（open + getdents64） |
| `mc/x86_64_fileops.go` | `SYS 83/84/85/86/87/88`（path_abs、copy/move/rmdir/isdir/mtime） |
| `mc/win64.go` / `mc/win64_fileio.go` | Win64 ABI、kernel32 导入清单、文件/目录 Win32 实现 |
| `mc/aarch64.go` | AArch64 编码器（Linux 与 Darwin 共用） |
| `mc/aarch64_sys.go` | AArch64 系统调用分发与字符串/算术系统调用 |
| `mc/aarch64_io.go` | AArch64 文件/目录（Linux dirent64 与 Darwin `getdirentries64` 双布局） |
| `mc/aarch64_math.go` | `pow` / `sin` / `cos` / `tan` 软件实现 |
| `mc/elf.go` / `mc/elf_aarch64.go` / `mc/pe.go` / `mc/macho.go` | 四种容器写出与自检 |
| `mc/emu_test.go` | AArch64 解释器夹具（Linux/Darwin 双模式，真跑机器码做差分） |
| `mc/macho_test.go` | Mach-O 结构自检 + Darwin 差分用例 |

## 4. 各目标能力（实测）

功能号矩阵的完整表格见 [runtime/targets.md](runtime/targets.md#功能号支持矩阵)，
这里只记结论：

| 目标 | 已实现 | 明显缺口 |
| --- | --- | --- |
| `x86_64-linux` | 0–17、20、22–26、28–38、51–58、63、66、83–92、137、147–150、153–156 | 80–82（path_join/basename/dirname）、93–96、117–131、140–146、157 |
| `x86_64-windows` | 同上，另去 147–156 | 网络 |
| `aarch64-linux` | 0–17、20、22–26、28–38、51–58、63、66、80–92、137 | 147–157（TCP/UDP/DNS）、93–96、117–131、140–146 |
| `aarch64-darwin` | 与 `aarch64-linux` 同集 | 同上 |

内置库实测（`codecin/lib/*/src/*.cin` 共 41 个，`-lib codecin/lib`）：
`x86_64-linux` / `aarch64-linux` / `aarch64-darwin` 各 **35 通过**，
失败 6 个是 `ffi`(140)、`gostd`(129)、`gui`(119)、`key`(117)、`net`(145)、
`termux`(68)；四个目标都是 **35 通过**（`x86_64-windows` 在补齐 SYS 83 后追平）。

## 5. 内存与寄存器模型

| | x86-64 | AArch64 |
| --- | --- | --- |
| VM 基址 | `R15`（`mmap` 1 GiB 匿名内存） | `x20`（`mmap` 1 GiB） |
| 寄存器组 | `dataBase`(=VM+`0x100000`) 起，33×8 | `x19 = VM + (1 GiB - 2 MiB)` |
| VM 栈指针 | `R32` | `x19` 组内固定槽 |
| 标志 | `dataBase + 0x400` | `x19 + 0x200` |
| 堆 | bump 分配器，堆顶 `dataBase + 0x480` | `x19 + 0x500` |
| 临时缓冲 | `itoa@+0x500` / `ftoa@+…` | `scrItoa 0x300` / `scrFtoa 0x400` |

AArch64 把寄存器组放在 **VM 高端**而不是偏移 0：偏移 0 处放的是编译器静态数据，
早期版本让两者重叠，`R0` 的写入直接覆盖了字符串字面量（表现为 `file_write` 返回
-1、`file_exists` 恒为 0、所有字符串都空）。

## 6. 踩坑记录

| 现象 | 根因 |
|---|---|
| 字符串全空（x86） | 数据拷贝 `rep movsb` 源/目标寄存器写反 |
| 循环不跳转（x86） | ZF 标志字节与 `JZ/JNZ` 极性弄反 |
| 程序段错误（x86） | `Encode` 在首个 `HALT` 提前返回，`CALL main` 跳到偏移 0 |
| `println(42)` 崩溃（x86） | fixup 位置记录在操作码之前，回填把 `0F 85` 覆写了 |
| 裁剪无效（x86） | `emitMalloc` 破坏 `rcx` 中的长度 |
| UDP 收不到包（x86） | IPv4 解析累加器是 `eax`，却清零了 `r8d` |
| `cmp r13, N` 变成 `cmp rbp, N` | `r13` 作 `rm` 时 REX 必须是 `0x49`（带 REX.B），写成 `0x48` 就指向 `rbp` |
| AArch64 字符串/文件变量全坏 | 寄存器组与静态数据都在 VM 偏移 0 |
| AArch64 跳到映像外 | `patch()` 把 26 位的 `B`/`BL` 偏移按 19 位截断，±128 KiB 外符号位错 |
| `println(42)` 输出 `-42` | `emitITOA` 的 `skipMinus` 用了 `phCB`（=CBNZ），正数反而写负号 |
| CBNZ 当 CBZ 执行 | 解释器掩码 `0xFE000000` 不含 bit24，应 `0xFF000000` |
| `"AB"+"CD"` 得 `ACD` | `emitCopyZ` 循环停在 NUL 上，调用方再 `subImm` 吃掉末字符 |
| `substr` 死循环 | `emitCopyN` 的 skip 记成分支指令之后的位置，`ldrb` 被改写成跳转 |
| `trim` 结果为空 | 起点存在 `x1`，`emitMalloc` 会覆盖 `x1/x2` |
| `pow(2,0.5)` 得 1.69 | `exp2` 的 Taylor 嵌套少一层，和式成了 `1 + u/2! + …`，缺 `u/1!` |
| `3.4` 打印成 `3.399999999999999` | 逐位「乘 10 取整」丢精度，改为先 `frac*1e15` 一次 `frinta` |
| Mach-O 启动即 `Killed: 9` | 缺 ad-hoc 签名；`LC_MAIN.entryoff` 还必须相对 `__TEXT` 起点 |
| `open` 追加变成覆盖（Darwin） | 两平台 `O_*` 位值不同：Darwin `0x200/0x400/0x8`，Linux `0x40/0x200/0x400` |

## 7. 测试

```bash
cd codecin/native
go build ./... && go vet ./mc
go test ./... -count=1 -timeout 300s

# 只跑 AArch64 / Mach-O
go test ./mc -run "AArch64|Darwin|MachO" -count=1 -v

python -m pytest tests/test_nativegen.py tests/test_cli.py \
    tests/test_mkn.py tests/test_version.py tests/test_sdgcc.py
```

AArch64 与 Mach-O 的验证方式是 **解释器差分**：`mc/emu_test.go` 里的解释器按位模式
解码 AArch64 指令、真执行机器码（含 Linux / Darwin 两套系统调用语义），再把 stdout
与退出码同 Go 引擎逐字节比对。它抓出了本文件第 6 节里几乎所有 AArch64 条目。

`macho_test.go` 另外做结构自检：`MH_MAGIC_64`/`CPU_TYPE_ARM64`/装载命令总长、
`LC_SEGMENT_64` 数量、签名区落在文件末尾、`SuperBlob`+`CodeDirectory` 魔数、
页哈希覆盖 `codeLimit`。

## 8. 未实现 / 后续

| 项 | 说明 |
|---|---|
| `SYS 80–82`（x86-64） | `path_join` / `path_basename` / `path_dirname`，AArch64 已实现，x86-64 两个目标都缺 |
| ~~`SYS 83`（Windows）~~ | 已补齐（`winPathAbs` 走 `GetFullPathNameA`），`io.cin` 现可在 PE 目标编译 |
| TCP / UDP / DNS | 只有 `x86_64-linux` 有（147–150、153–156）；AArch64 与 Windows 全缺 |
| 命令行参数 / 行输入 | 129–131 全目标缺，`gostd.cin` 因此失败 |
| FFI | 140–144 全目标缺 |
| GUI / 音频 / 画布 / 键盘 | 39–50、117–128 全目标缺 |
| HTTP | 97–99、145–146 全目标缺 |
| 真机验证 | `aarch64-linux` / `aarch64-darwin` 尚未在 Apple Silicon 或 arm64 Linux 上执行过 |
