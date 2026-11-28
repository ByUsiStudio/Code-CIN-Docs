# Code CIN 开发者编译文档 (BUILDING)

> 本文档面向开发者: 环境搭建、Go 原生库编译、字节码/CROM 构建产物、独立可执行文件打包、日志、扩展指南。
> CIN 语言使用方法见 [CIN 编程指南](CIN_GUIDE.md)。

---

## 目录

- [1. 项目结构](#1-项目结构)
- [2. 环境要求](#2-环境要求)
- [3. 从源码运行](#3-从源码运行)
- [4. 构建 Go 原生库 (必需步骤)](#4-构建-go-原生库-必需步骤)
- [5. 构建产物: .bin 字节码与 .crom 镜像](#5-构建产物-bin-字节码与-crom-镜像)
- [6. 打包独立可执行文件](#6-打包独立可执行文件)
- [7. 日志系统 (rich)](#7-日志系统-rich)
- [8. 回归验证](#8-回归验证)
- [9. 扩展指南: 新增指令 / 系统调用](#9-扩展指南-新增指令--系统调用)
- [10. 常见问题](#10-常见问题)

---

## 1. 项目结构

```
Code CIN/
├── cli.py                  # 入口 (转发到 codecin.cli)
├── codecin/                   # 主 Python 包
│   ├── __init__.py         # 包导出: CPU / Config / Opcode / 异常类 / __version__
│   ├── cli.py              # 命令行入口: 参数解析 -> 加载 -> 调用原生引擎执行
│   ├── config.py           # 运行配置 (dataclass) 与 CLI 参数映射
│   ├── console.py          # rich 封装: Console / Table / Panel / Colors 适配层
│   ├── logger.py           # rich 日志: DEBUG/INFO/WARNING/ERROR + trace/dump/hexdump
│   ├── isa.py              # 指令集定义: Opcode(112) / Syscall(0..157) / Cond / Constants
│   ├── assembler.py        # ASM / PL 汇编器 (统一入口, PL 关键字映射)
│   ├── cin.py              # CIN 高级语言编译器 (词法/语法/代码生成)
│   ├── cpu.py              # CPU 编排: 编译/装载 (.cin/.asm/.pl/.bin/.crom) + 调用原生引擎
│   ├── memory.py           # FastMemory: 稀疏分页内存 (4 KiB 按需提交) + 保护 + 读写日志
│   ├── registers.py        # RegisterFile (X0-X31 + XZR) / VectorRegisterFile
│   ├── stats.py            # 统计: 指令计数 / 执行耗时
│   ├── sdgcc.py            # .sdgcc 容器 (v1/v2, CODE/META/SYMS/SRCS, 可选压缩)
│   ├── crom.py             # CROM v4 段式内存镜像 存/取 + .bin (BIN v3) 字节码
│   ├── native.py           # Go 原生库 ctypes 桥接 (ABI v2: codecin_run_v2)
│   ├── aot.py              # AOT 构建器: C/Go native/VM 后端 + 缓存 + 工具链调用
│   ├── cbackend.py         # C 后端: 指令流 -> C 源码 -> GCC/Clang/zig cc
│   ├── native_codegen.py   # 旧 Go native 后端: 指令流 -> NativeRuntime Go 源码
│   ├── optimizer.py        # IR 优化器: -O0..3 (窥孔/常量折叠/不可达代码删除)
│   ├── object.py           # 可重定位对象/.colib 归档/链接器/GC
│   ├── disasm.py           # 字节码反汇编 (--disasm, 支持 .sdgcc)
│   ├── errors.py           # 异常层次: CPUSimulatorError 及子类
│   └── native/             # Go 原生库/编译器源码 (默认执行引擎 + cincc)
│       ├── go.mod          # Go 模块定义 (module codecin-native)
│       ├── engine/         # 字节码 VM + NativeRuntime + CROM + UCBC 编码
│       │   ├── vm.go       # 原生字节码 VM (engine.Run, 含全部宿主 SYS)
│       │   ├── native.go   # NativeRuntime: native 后端直接调用的指令原语
│       │   ├── crom.go     # CROM 压缩/解压 (Go 端)
│       │   ├── encode.go   # IR → UCBC 字节码编码
│       │   └── isa_gen.go  # 生成常量 (操作码/SYS/操作数种类)
│       ├── ir/             # 中间表示 (ir.Program / Instr / Operand)
│       ├── aot/            # AOT 产物运行时 (aot.Main) + 共享 main.go 模板
│       │   ├── aot.go      # 产物运行时 + stub_main.go.txt (Go/Python 共用)
│       │   └── stub_main.go.txt  # 生成的入口 shell
│       ├── compiler/       # Go 版 CIN 编译器 (tokenizer/parser/codegen)
│       ├── mc/             # cincc 原生编译器 (指令选择/寄存器分配/ELF)
│       ├── cmd/cincc/      # cincc 命令入口 (package main, 仅供 --native)
│       ├── main.go         # c-shared 库入口 (与 Python ctypes 共享, 非 CLI)
│       ├── build.ps1       # Windows 构建脚本
│       └── build.sh        # Linux / Termux / macOS 构建脚本
├── basic.cin               # CIN 综合示例 (回归基准)
├── test_asm.asm            # 汇编测试样例
└── docs/                   # 文档 (本目录)
```

> **Go 侧没有用户 CLI**: 语言实现全部在 Go, 但用户入口只有 Python
> (`codecin` console script)。`codecin/native/` 下允许两个 `package main`:
> cgo 的 c-shared 库入口 `main.go`, 以及编译器命令 `cmd/cincc/main.go`
> (`--native` 使用)。`cmd/cincc` 不是用户 CLI, 只负责把 CIN 编成机器码。
> 构建产物 (`codecin/native/codecin*`、`cincc*`) 不入库, 原生库构建命令一律是
> `go build -buildmode=c-shared`, 详见 §4。

## 执行模型 (v5.9.0 native-only, v7.22.10 双主线)

默认路径是 **Go 原生引擎**: Python 侧完成编译/装载
(`.cin` / `.asm` / `.pl` / `.sdgcc` / `.bin` / `.crom`), 通过 ABI v2
(`codecin_run_v2`) 一次调用把字节码、段式内存与输入交给原生 VM, 结束后回传寄存器、
向量、NZCV 标志、脏内存段与程序输出。纯 Python 解释器与 JIT 已**整体删除**
(`jit.py` / `debugger.py` / `cache.py` 不复存在), **没有解释器回退**:
原生库缺失或版本不匹配 (缺少 `codecin_run_v2` 导出) 时抛 `CPUSimulatorError`,
并附重建指引 (见 §4)。内存默认 1 GiB (1073741824 字节, 4 KiB 稀疏分页按需提交),
堆基址 = `mem_size//2`, 栈顶 = `(mem_size-8) & ~0x7`。

第二条主线是 **`cincc` 原生机器码**: `codecin prog.cin --native` 调用 Go 编译器
`cincc` 直出原生可执行文件 (x86-64 Linux ELF、Windows PE32+、arm64 Linux ELF、
macOS arm64 Mach-O, 由 `--build-target` 选), 不经 C、不经 UCBC 字节码;
`--native-out` 只构建不运行。需要先 `cd codecin/native && go build -o cincc ./cmd/cincc`,
或用 `CODECIN_CINCC` 指定。`cincc` 覆盖语言子集 (无 GUI/音频/HTTP/DNS/FFI/命令行
参数), 完整宿主能力请用默认路径。各目标的能力矩阵见 `docs/runtime/targets.md`。

AOT 产物在这两条路径之外还有三种构建形态: **C 后端** (默认, 指令流 → C 源码 →
GCC/Clang/`zig cc`)、**native 后端** (指令流 → `engine.NativeRuntime` Go 调用)、
**VM 后端** (内嵌 UCBC 交给内置 VM), 见 §6.1。

---

## 2. 环境要求

| 组件 | 版本 | 必需 | 用途 |
|------|------|------|------|
| Python | 3.8+ | 是 | 工具链: CLI / 编译 / 装载 / 持久化 |
| rich | 任意近期版本 | 是* | 终端输出、日志、表格、错误面板与彩色 traceback |
| Go | 1.26+ | 是** | 编译原生库 (c-shared) 与 AOT 产物 |
| C 编译器 | gcc / clang | 随 Go | Go cgo (c-shared 模式) 需要 |

\* rich 为唯一第三方依赖, 未安装时可尝试运行但输出/日志功能受限。
\** 原生库是唯一执行引擎: 源码检出必须先编译 (见 §4), 否则程序启动即抛
`CPUSimulatorError`; `pip install codecin` (从 sdist) 会在安装时自动现场编译。

安装依赖:

```bash
pip install rich
```

---

## 3. 从源码运行

```bash
git clone https://github.com/ByUsiStudio/codecin.git
cd codecin

# 0) 先构建原生库 (必需步骤, 见第 4 节)
powershell -ExecutionPolicy Bypass -File codecin\native\build.ps1   # Windows
sh codecin/native/build.sh                                          # Linux / macOS / Termux

codecin basic.cin                     # CIN 程序 (console script, pyproject 定义)
python cli.py basic.cin               # 等价入口 (仓库根的 cli.py 转发到 codecin.cli)
python cli.py test_asm.asm            # 汇编程序
python cli.py program.pl              # PL 关键字风格汇编
codecin --help                        # 完整帮助
codecin --build-info                  # 版本 / 解释器 / 平台 / 原生库 / 包路径
```

> `program` 之后的裸参数原样传给 CIN 程序 (`arg_count()` / `arg(i)` 读取);
> 形如选项的参数请用 `--` 显式分隔。

常用命令行选项 (完整列表见 `codecin --help`):

| 选项 | 作用 |
|------|------|
| `--help` / `-h` | 显示帮助 |
| `--version` / `-V` | 显示版本号并退出 |
| `--build-info` | 显示构建/运行环境信息后退出; 配合 `--json` 输出机器可读 JSON |
| `--libs` | 列出内置标准库并标注执行路径要求后退出 |
| `--sandbox` | 沙箱模式: 仅放行 ALLOCFRAME/TIMEUS/TIMENS, 其余宿主 SYS 报错 |
| `--mem-size <bytes>` | 内存大小 (默认 1073741824, 即 1 GiB) |
| `--max-instructions <n>` | 已弃用 (隐藏参数); 默认不限制指令数, 死循环用 `Ctrl+C` 中断 |
| `--compile` / `--compile-only` | 编译为 `.sdgcc` (后者编译后退出); `-o *.bin` 可显式写兼容 BIN v3 |
| `-o, --output <file>` | 指定 `.sdgcc` / `.bin` 输出路径 (`--build-exe` 用自己的 `OUT` 参数) |
| `--crom <file>` | 加载 .crom 内存镜像 |
| `--save` / `--no-compress` | 保存 .crom / 关闭 zlib 压缩 |
| `--optimize <0-3>` | 优化级别 |
| `--strict` | 严格汇编模式 |
| `--seed <n>` | 固定 `rand()` 随机种子 |
| `--bounds-check` | 数组/内存边界检查 |
| `--disasm` | 反汇编字节码 |
| `--build-exe [name]` | AOT 编译为独立可执行文件 (见 §6.1) |
| `--build-target OS/ARCH` | AOT 交叉编译目标 (如 `linux/arm64`) |
| `--build-backend auto\|c\|native\|vm` | AOT 后端选择 (默认 auto 优先 C) |
| `--no-build-cache` | 禁用 AOT 增量缓存 |
| `--build-debug` | 保留符号表/DWARF |
| `--build-keep-temp` | 保留 AOT 临时构建目录 |
| `--emit-object` | 编译为可重定位 `.co` 对象 |
| `--link INPUT` | 链接 `.cin/.asm/.pl/.co/.colib` |
| `--emit-archive` | 打包 `.colib` 静态库 |
| `--gc-sections` | 链接期删除不可达代码 |
| `--log-level <lvl>` | DEBUG / INFO / WARNING / ERROR |
| `--log-file <file>` | 日志重定向到文件 |

> CLI 参数表唯一来源为 `codecin/cli.py: build_parser()` (argparse); 本文档仅作摘要,
> 完整列表与最新选项请以 `codecin --help` 为准。

---

## 4. 构建 Go 原生库 (必需步骤)

原生库通过 Go `-buildmode=c-shared` 编译为共享库, 由 `codecin/native.py` 用 ctypes 加载。
**这是必需步骤**: 原生库是唯一执行引擎, 库缺失或版本不匹配时程序启动即抛
`CPUSimulatorError` 并附重建指引, 没有解释器回退。Python 侧当前使用的导出接口:

| 符号 | 功能 |
|------|------|
| `codecin_run_v2` | 原生字节码 VM (ABI v2, 段式内存), 一次载入整程序执行, 回传寄存器/向量/NZCV/脏内存段/输出 |
| `codecin_free` | 释放返回缓冲区 |
| `codecin_set_args` | 传入命令行参数 (arg_count()/arg(i) 读取) |
| `codecin_crom_pack` | CROM 打包 (含 zlib 压缩) |
| `codecin_crom_unpack` | CROM 解包校验 |
| `codecin_version` | 版本字符串 |

加载器会检查 `codecin_run_v2` 导出是否存在: 旧版库 (只有 `codecin_run`) 会被识别为
版本不匹配并提示重建, 不会带着错误 ABI 继续跑。

`get_engine()` 的库搜索顺序 (`codecin/native.py: _lib_candidates`):

1. 环境变量 `CODECIN_NATIVE_LIB` (显式指定);
2. `codecin/native/<架构专属名>` → `codecin/native/<通用名>`;
3. `codecin/<架构专属名>` → `codecin/<通用名>`;
4. PyInstaller frozen 路径 (`_MEIPASS` 与 exe 目录)。

架构专属名形如 `libcodecin_native-linux-arm64.so` / `codecin_native-windows-x64.dll`,
同一目录内**架构专属名优先于通用名** (避免拿到"能 dlopen 但跑不了"的错架构库)。

### Windows (PowerShell)

依赖: Go 1.26+ 与 cgo 可用的 C 编译器 (MinGW-w64 / TDM-GCC 的 `gcc`, 需在 PATH)。

```powershell
cd codecin\native
.\build.ps1
```

或在仓库根单行执行 (注意 PowerShell 不支持 `&&`, 需要分开或用单条命令):

```powershell
powershell -ExecutionPolicy Bypass -File codecin\native\build.ps1
```

产物: `codecin/codecin_native.dll` (c-shared 附带的 `codecin_native.h` 会被脚本自动删除)。

### Linux

```bash
sudo apt install golang gcc    # 或使用发行版等价命令
cd codecin/native
sh build.sh
```

产物: `codecin/libcodecin_native.so`

### Termux (Android)

```bash
pkg install golang
cd codecin/native
sh build.sh    # Termux 自带 cgo 工具链, 支持 c-shared
```

### macOS

```bash
xcode-select --install   # clang
brew install go
cd codecin/native
sh build.sh
```

产物: `codecin/libcodecin_native.dylib`

### 跨平台兼容性与静态链接

- **平台相关代码用构建约束隔离**: 例如音频后端
  `engine/audio_windows.go` (`//go:build windows`, winmm `PlaySoundW`) 与
  `engine/audio_other.go` (`//go:build !windows`, `afplay` / `aplay` / `paplay` / `ffplay`)。
  其余代码 (VM / 编译器 / CROM / 系统交互 / Termux) 均为纯 Go 跨平台实现。
  **新增平台相关 API 时必须用 `//go:build` 拆分, 否则会导致其它平台无法编译。**
- **静态链接**: 构建脚本默认先尝试 `-ldflags "-linkmode external -extldflags -static"`
  把 C 运行时静态链入共享库, 失败时自动回退动态链接 (可用 `CODECIN_STATIC=0` 强制动态,
  `CODECIN_STATIC=1` 强制静态并要求必须成功)。macOS 不支持共享库完全静态链接, 始终动态。
  Windows 上 Go c-shared 通常已只依赖系统 DLL (`kernel32` / `msvcrt` 等), 无 MinGW 运行时依赖。
- **跨平台编译自检** (无需 C 交叉工具链, 只检查纯 Go 包):

  ```bash
  cd codecin/native
  for t in linux/amd64 linux/arm64 darwin/amd64 darwin/arm64 windows/amd64; do
    GOOS="${t%/*}" GOARCH="${t#*/}" CGO_ENABLED=0 \
      go build ./engine ./ir ./compiler ./aot
  done
  ```

  CI 的 `native` 作业会执行该检查 (见 `.github/workflows/ci.yml`)。

### 验证

```bash
python -c "from codecin import native; print(native.get_engine())"
```

输出非 `None` 即加载成功 (会打印库路径与 `codecin_version`)。之后运行程序时日志会出现原生库路径;
若失败, `get_engine()` 返回 `None`, 运行程序会抛 `CPUSimulatorError`, 错误信息内含
重建指引 (`powershell -ExecutionPolicy Bypass -File codecin\native\build.ps1` /
`sh codecin/native/build.sh`) 与检测到的加载原因。

> 手动编译等价命令: `go build -buildmode=c-shared -o ../codecin_native.dll .` (在 `codecin/native/` 目录)。

> **常量单一事实来源**: Go 端操作码/操作数类型/SYS 功能号常量由 `codecin/native/engine/isa_gen.go`
> 提供, Go 编译器用的 SYS 常量在 `codecin/native/compiler/syscalls.go`; 两者均由
> `python script/gen_native_isa.py` 从 `codecin/isa.py` **自动生成** (勿手工改动)。
> 修改指令集后: `python script/gen_native_isa.py` → 重新编译原生库 → 跑 `python -m pytest`。
> CI 中的 `script/gen_native_isa.py --check` 会拦截两者漂移。

### 为什么没有 Go 用户 CLI

Go 是语言实现的**唯一核心** (编译器 / 字节码 VM / CROM / AOT 产物运行时 / `cincc`),
但**不提供用户命令行入口**: `codecin/native/` 下允许的 `package main` 只有
c-shared 库入口 `main.go` 与编译器命令 `cmd/cincc/`。唯一用户 CLI 是 Python 侧
(`python cli.py` / 安装后的 `codecin` console script)。

这避免了历史上"两套 CLI、两套语义、产物不对应"的问题:

- Go 侧源码树里不再有 `cmd/codecin/`, 也没有需要单独分发的用户级 Go 二进制;
- `cmd/cincc` 只被 `--native` / `mkn build --native` 调用, 不是供人直接使用的 CLI;
- AOT(`--build-exe`)仍然产出独立可执行文件, 那是**用户程序的产物**, 不是工具链 CLI。

---

## 5. 构建产物: .sdgcc / .bin / .crom

### .sdgcc (默认编译产物, SDGCC v1/v2)

`--compile` / `--compile-only` 不指定 `-o` 时的默认产物, 头部 magic `SDGCC`,
`CODE` 段内嵌完整 BIN v3 (逐字节一致), 另带 `META`/`SYMS`/`SRCS` 段。
`--sdgcc-compress` 只压缩 META/SYMS/SRCS (版本升为 2), CODE 段永不压缩。
读取时 `sdgcc.unwrap()` 嗅探魔数, 裸 `.bin` 原样透传。

```bash
codecin basic.cin --compile-only                 # basic.sdgcc
codecin basic.cin --compile-only --sdgcc-compress
codecin basic.sdgcc                               # 直接运行
```

### .bin (UCBC 字节码, BIN v3)

汇编/CIN 统一编译产物, 头部 magic `CPUSA`。v3 起**段式存储** (只存已分配页):

```
头部 50B: MAGIC 5B | version u8 | mem_size u64 | entry u32 | sp u64 |
          heap_base u64 | bc_len u32 | seg_count u32 | 保留 8B
段表:     每段 (addr u64 + len u64 + data)
字节码:   opcode u8 | argc u8
操作数:   kind u8 | value i64 | extra i64   (小端, 每操作数 17 字节)
```

操作数 kind: `0=reg 1=imm 2=vec 3=veclane 4=mem 5=cond 6=float(bits) 7=str`。

旧版 BIN v2 (整块内存镜像) 仍可读入, 但写出始终是 v3。v2 头部没有 `heap_base`,
因此当前 `--mem-size` 必须与文件头部的 `mem_size` 完全一致; 否则加载阶段直接报
`Load Error` 并提示重新编译或使用 `--mem-size <文件头 mem_size>`。

生成与执行:

```bash
python cli.py basic.cin --compile-only -o basic.bin   # 显式写兼容 BIN v3
python cli.py basic.cin --compile                     # 编译并继续执行
python cli.py basic.bin                               # 直接运行字节码
```

### .crom (内存镜像, v4 段式)

v4 只保存**已分配的 4 KiB 页** (段式), 1 GiB 逻辑内存不再整块落盘:

| 偏移 | 大小 | 字段 | 说明 |
|------|------|------|------|
| 0x00 | 4 | Magic | `'CROM'` |
| 0x04 | 1 | Version | `0x04` |
| 0x05 | 1 | Flags | bit0: zlib 压缩 (校验和覆盖压缩后的 body) |
| 0x06 | 4 | Seg Count | 段数 |
| 0x0A | 4 | Checksum | CRC32 (对压缩/原始 body) |
| 0x0E | 2 | Reserved | 保留 |
| 0x10 | N | Body | 段表 (addr u64 + len u64 + data) , 可整体 zlib 压缩 |

```bash
python cli.py basic.cin --save                  # 运行后保存 basic.crom (zlib)
python cli.py basic.cin --save --no-compress    # 不压缩
python cli.py --crom basic.crom                 # 加载镜像运行
```

旧版 CROM v3 (整块内存) 可读入, 但写出始终是 v4。
镜像打包优先走原生库 (Go), 原生库不可用时由 Python (zlib) 完成, 两种实现二进制兼容。

---

## 6. 打包独立可执行文件

### 6.1 AOT 编译 (默认 C 后端)

把 CIN/ASM/PL/SDGCC/BIN/CO 程序编译成**独立可执行文件** (Windows / Linux / macOS)。
默认 `auto` 后端优先 **C 后端** (`codecin/cbackend.py` → GCC/Clang/`zig cc`,
默认动态链接, `--build-static` 静态链接); C 不支持程序指令时回退 Go native 或 VM
(内嵌 UCBC 字节码由 Go VM 执行)。C 后端目标为 windows/amd64、linux/amd64、
linux/arm64; macOS / windows-arm64 需显式 `--build-backend native` 或 `vm`。

```bash
python cli.py basic.cin --build-exe basic            # 本机平台
python cli.py basic.cin --build-exe app --build-target linux/amd64 --build-static
python cli.py basic.cin --build-exe app --build-backend native --optimize 3
python cli.py basic.cin --build-exe app --build-debug
```

实现要点:

| 环节 | 说明 |
|------|------|
| 前端 | CIN `CINCompiler` / ASM-PL 汇编器 / `.sdgcc`、`.bin` `crom.load_bin` / `.co` 对象读取 |
| IR 优化 | `codecin/optimizer.py`, `--optimize 0..3` |
| C 后端 | `codecin/cbackend.py` → C 源码 → GCC/Clang/`zig cc`; `--build-keep-c` 保留 `program.c` |
| native 代码生成 | `codecin/native_codegen.py` → 直接调用 `engine.NativeRuntime` 的 Go 源码; 超过 800 条指令自动基本块拆分 |
| VM 产物 | `codecin/native/aot/stub_main.go.txt` + `aot.Main(bytecode, segFile)` |
| 构建器 | Python: `codecin/aot.py` (生成临时包/调用 C 工具链) |
| 临时包 | Go 后端模块内 `.aotbuild-<rand>/`; Go 忽略以 `.` 开头的目录, 故不影响 `go build ./...`。每次构建前会清扫超过 6 小时的残留 (`codecin.aot.sweep_stale_build_dirs`), 清理失败会记 warning |
| Go 静态链接 | `CGO_ENABLED=0` (+ `-tags netgo,osusergo`), Linux 产物无 `PT_INTERP`, 不依赖 glibc |
| 体积 | C 后端几百 KB; Go 后端约 3.4–6.6 MiB (`--build-debug` 保留符号/DWARF) |
| 缓存 | 源文件/依赖/目标/后端/O/工具链指纹; 对象/归档链接单独按内容缓存 |
| 前置条件 | C 后端需 C 编译器或 `zig`; Go 后端需 Go 1.26+ 与源码树; 产物本身不需要运行时 |

对象与链接:

```bash
codecin --emit-object main.cin -o main.co
codecin --emit-object lib.cin  -o lib.co
codecin --link main.co --link lib.co -o app --gc-sections

# 直接链接源文件
codecin --link main.cin --link lib.cin -o app

# 静态库归档
codecin --emit-archive --link lib.co --link lib2.co -o lib.colib
codecin --link main.co --link lib.colib -o app
```

CIN 库文件不写 `main`, 用 `extern function` / `extern int` 声明跨对象符号;
链接器处理代码/数据基址、`NAME±N`、`DW/DD/DQ label` 与 CIN 字符串/全局/struct
指针槽重定位, 支持链接期优化与 `--gc-sections`。

产物行为: 标准输入只在被重定向时读取 (交互终端下不阻塞); 正常结束退出码 0,
运行期错误打印 stderr 并以 1 退出。

> **Go 后端 AOT 强制 `CGO_ENABLED=0`**: 依赖 cgo 的源文件被构建标签排除
> (例如 FFI 的 cgo 实现, 另有 `ffi_nocgo.go` 桩保证纯 Go 包可编译)。
> C 后端按其 SYS 白名单执行, 同样不含 FFI。
> 因此 AOT 产物内**不能**使用 FFI (dlopen/ffi_call 等): 运行时调用会报错。
>
> `--native` 是另一条路径: `cincc` 直出机器码, 不是 `--build-exe` 的后端。
> 它只覆盖语言子集 (无 GUI/音频/HTTP/DNS/FFI), 不适用时需要默认 `.sdgcc` 路径。

> 若默认 Go 构建缓存不可写 (只读 HOME / 受限 CI), 构建器会自动回退到仓库内
> `.gocache` 重试一次, 并在仍失败时提示显式设置 `GOCACHE`。
>
> AOT 是**面向源码检出**的构建期功能: 它需要 Go 工具链与 `codecin/native` 的
> Go 源码 (发行 wheel / 独立 CLI 里不含这些源码), 因此不适用于已安装的二进制。

### 6.2 分发包 (sdist 为主)

发行路径统一为 **pip 包**, 不再维护 PyInstaller spec 或独立安装脚本
(`codecin.spec` / `codecin_linux.spec` / `install.sh` / `install.ps1`
/ `build_win.bat` 已删除):

```bash
sh build.sh                # = python -m build --sdist + twine check/upload
python -m build            # 需要 wheel 时手动构建 (默认会带上本机原生库)
```

要点:

- **原生库不进包**。`.dll/.so/.dylib` 是构建产物: `pyproject.toml` 的
  `package-data` 与 `MANIFEST.in` 都刻意不含它们。库由 `setup.py` 的
  `build_py` 钩子 (`BuildPyWithNative`) 在构建时调用
  `codecin/native/build.ps1|build.sh` 编译, 并单独拷进安装目录 ——
  所以 **`pip install codecin`(从 sdist) 会在用户机器上现场编译出原生库**。
- `build.sh` / `build.bat` **只发布 sdist**。若把 wheel 也发到 PyPI, pip 会优先装
  wheel 而不执行上面那条构建, 用户拿到的包将缺原生库而无法运行 ——
  要发 wheel 就得自己确认清楚它的目标平台。
- `CODECIN_SKIP_NATIVE=1` 可跳过本地编译 (仅用于 CI/发布场景: 产物**无法运行**,
  因为原生库是唯一执行引擎; CI/Release 构建发布物时设这个变量, 是为了保证
  `dist/` 里没有任何平台二进制, 用户安装时再现场编译);
- `codecin/lib/<name>/src/<name>.cin` (内置标准库) 通过 `package-data` 与 `MANIFEST.in`
  **同时进入 wheel 与 sdist**; 缺了它们安装后任何 `import "math.cin"` 都会失败。
  CI 的 `dist` 作业会断言 wheel/sdist 内至少含 19 个 `.cin`, 断言**不含**预编译库,
  并实际从 sdist 安装后验证原生库确实被编译出来。
- 原生库搜索顺序见 §4 (`codecin/native.py: _lib_candidates`: 环境变量 →
  `codecin/native/` → 包目录 → PyInstaller frozen 路径, 架构专属名优先)。
- rich 输出 (表格/面板/彩色 traceback) 依赖终端。

### 6.3 预编译原生库资产 (x64 与 arm64)

不想在安装时编译 (或机器上没有 Go/cgo) 的用户, 可以直接从 Release 拿预编译库。
Release 为**五种平台组合**构建 c-shared 库, 资产名带 `平台-架构` 后缀
(各平台的原生库文件名必须互不相同, 否则汇总时会互相覆盖):

| 资产 | 目标 | Runner |
|------|------|--------|
| `libcodecin_native-linux-x64.so` | linux/amd64 | `ubuntu-latest` |
| `libcodecin_native-linux-arm64.so` | linux/arm64 | `ubuntu-24.04-arm` |
| `libcodecin_native-macos-x64.dylib` | darwin/amd64 | `macos-15-intel` |
| `libcodecin_native-macos-arm64.dylib` | darwin/arm64 | `macos-15` |
| `codecin_native-windows-x64.dll` | windows/amd64 | `windows-latest` |

> `windows/arm64` 暂未纳入: `windows-11-arm` 仍是 public preview, 需要时在
> `.github/workflows/release.yml` 的 `native` 矩阵里加回一条
> (`os: windows-11-arm` / `asset: codecin_native-windows-arm64.dll`) 即可,
> 查找侧 (`native.py`) 已经支持该命名。

构建后会用 `go version -m <库>` 读出真实的 `GOOS`/`GOARCH` 并**断言与资产名一致**
—— 防止把错架构的库当成 arm64/x64 发出去。

**用法** (任一平台): 装完包后把对应资产丢进包目录即可, 例如 Linux arm64:

```bash
pip install codecin
cd "$(python -c 'import codecin,os;print(os.path.dirname(codecin.__file__))')"
curl -L -O https://github.com/ByUsiStudio/Code-CIN/releases/latest/download/libcodecin_native-linux-arm64.so
python -c "from codecin import native; print(native.get_engine())"   # 非 None 即生效
```

`_lib_candidates` 的查找顺序是 **架构专属名 → 通用名** (每个目录内), 所以同目录下
即使还有一个其它架构的通用名库, 也会优先选本机架构的那个。所有候选都加载失败时
`get_engine()` 返回 `None` (记 warning), 程序启动时报 `CPUSimulatorError` ——
换上与本机架构一致的库即可。

---

## 7. 日志系统 (rich)

### 架构

- `codecin/console.py`: rich 的适配层。所有模块禁止直接 `print`, 统一经 `Console.print` / `Panel` / `Table` / `Colors` 输出。
- `codecin/logger.py`: 基于 `rich.logging.RichHandler` 的日志器, 级别 `DEBUG < INFO < WARNING < ERROR`, 支持 `--log-file` 重定向。
- 错误统一 rich 面板化: 加载/汇编/编译/运行错误均输出红色 `Panel`, 附带 `rich` 彩色完整 traceback (`Console.print_exception`)。

### 日志级别行为

| 级别 | 内容 |
|------|------|
| `ERROR` | 仅错误面板 |
| `WARNING` | + 告警 (如原生库候选加载失败、AOT 临时目录清理失败) |
| `INFO` (默认) | + 编译汇总 (指令数)、执行起止、统计表 |
| `DEBUG` | **超详细**: 全部埋点 (编译/汇编/装载/原生库调用参数等) |

开启方式: `--log-level DEBUG`。

### 文件日志

```bash
codecin basic.cin --log-level DEBUG --log-file codecin.log
```

---

## 8. 回归验证

### 自动化测试 (pytest)

```bash
pip install -r requirements-dev.txt   # rich + pytest + ruff
python -m pytest                      # 编译/装载/执行端到端 + 各特性回归 + CLI
python script/gen_isa_docs.py --check     # docs/ISA.md 操作码表与 codecin/isa.py 同步
python script/gen_native_isa.py --check   # native/isa_gen.go 与 codecin/isa.py 同步
ruff check .                         # 按仓库根的 [tool.ruff] 配置检查全仓
```

测试内容概要 (`tests/`, 与原生库强相关用例需先编译好原生库):

- `test_isa_single_source.py` — ISA 单一事实来源: `isa.py` / Go 常量 / 文档一致;
- `test_cli.py` — 参数解析、退出码与 `--help` 行为;
- `test_native_hardening.py` / `test_native_lib_lookup.py` / `test_lib_path.py` —
  原生库加载、搜索顺序、版本不匹配与缺失时的报错路径;
- `test_sparse_memory.py` — 1 GiB 稀疏分页内存、按需提交与段式快照;
- `test_ffi_net.py` — FFI (SYS 140-144) 与网络 (SYS 145-157) 内建;
- `test_gui.py` / `test_keyboard.py` — GUI 窗口与键盘轮询宿主能力;
- `test_aot.py` — AOT 构建与产物运行;
- `test_cin_*.py` / `test_lib_*.py` — CIN 语法特性与标准库逐库回归。

### 手动验证清单

```bash
python cli.py basic.cin                        # 原生引擎执行, 输出正确
python cli.py test_asm.asm                     # 汇编路径
python cli.py basic.cin --compile-only -o basic.bin
python cli.py basic.bin                        # 字节码路径与直接运行输出一致
python cli.py basic.cin --save
python cli.py --crom basic.crom                # CROM 往返一致
```

AOT 产物独立运行:

```bash
python cli.py basic.cin --build-exe basic   # AOT 编译为独立可执行文件
./basic                                     # 独立运行 (Windows 产物为 basic.exe)
```

验收标准:

- [ ] `basic.cin` / `test_asm.asm` 输出正确
- [ ] `.bin` 编译往返 (compile -> run) 与直接运行一致
- [ ] `.crom` 保存/加载往返一致
- [ ] 临时移走原生库后启动报 `CPUSimulatorError` (附重建指引), 而非静默变慢
- [ ] AOT 产物在本机可独立运行

---

## 9. 扩展指南: 新增指令 / 系统调用

新增一条指令需要同步改动的位置 (以 `MINUS` 为例):

1. `codecin/isa.py`
   - `Opcode` 枚举追加成员 (新编号);
   - `Constants.OPCODE_NAMES` / `OPCODE_NAME_TO_ENUM` 加显示名;
   - `Constants.ARG_COUNTS` 声明参数个数 (`-1` 为变长);
   - 如是分支/浮点类, 加入 `BRANCH_OPS` / `FP_OPS` 集合。
2. `codecin/native/engine/vm.go` — 原生 VM `switch` 加实现 (唯一执行引擎,
   不实现即不可用)。Go 侧常量来自生成的 `engine/isa_gen.go`, **不要手工改**。
3. `codecin/assembler.py` — 若有特殊操作数语法, 在汇编器适配; 常规 `reg/imm/label/mem` 自动支持。

新增后同步 (防止文档/原生常量漂移):

```bash
python script/gen_isa_docs.py      # 重写 docs/ISA.md 操作码表
python script/gen_native_isa.py    # 重写 codecin/native/engine/isa_gen.go 与 compiler/syscalls.go
python script/gen_native_isa.py --check
go build -buildmode=c-shared ...   # 重新编译原生库 (见第 4 节)
python -m pytest
```

新增系统调用 (SYS): `isa.py: Syscall` 编号 -> `vm.go` SYS 分支 ->
`cin.py: HOST_BUILTINS` 内建映射。编号必须一致, 且生成器 (`gen_native_isa.py`)
会把编号同步到 Go 侧。

**宿主能力内建**采用表驱动: 在 `cin.py` 的 `HOST_BUILTINS` 与
`compiler/codegen.go` 的 `hostBuiltins` 各加一行
(名称 → SYS 号 / 参数个数 / 返回类型), `engine/vm.go` 的 SYS handler 实现宿主调用。
沙箱模式下新增宿主 SYS 默认被拒 (只放行 ALLOCFRAME/TIMEUS/TIMENS),
如属核心 VM 机制需同步更新沙箱放行表。

---

## 10. 常见问题

**Q: 提示原生库加载失败 / `CPUSimulatorError`?**
v5.9.0 起 native-only, 原生库缺失、依赖的 C 运行时缺失 (Windows 缺 MinGW 运行库、
Linux 未装 `gcc`) 或版本不匹配 (缺少 `codecin_run_v2` 导出) 都会启动失败。
按错误信息里的指引重建:
`powershell -ExecutionPolicy Bypass -File codecin\native\build.ps1` (Windows) 或
`sh codecin/native/build.sh` (Linux / macOS / Termux)。

**Q: rich 未安装会怎样?**
建议始终安装 (`pip install rich`); 所有终端美化、表格、彩色 traceback 都依赖它。

**Q: .bin 与 .crom 有什么区别?**
`.bin` 是程序字节码 (BIN v3, 段式), 由 VM 执行; `.crom` 是运行时内存快照
(CROM v4, 只存已分配页), 用于保存/恢复整机状态, 两者不通用。

**Q: 大数组程序内存不够?**
默认内存已是 1 GiB (稀疏分页按需提交, 未触碰的页不占真实内存),
一般无需调整 `--mem-size`; 上限 1 TiB (`1 << 40`)。
