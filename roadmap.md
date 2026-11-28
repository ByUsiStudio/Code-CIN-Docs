# Code CIN 后续更新目标（Roadmap）

> 起点：**8.2.0（2026-11-28）**
> 主线方向：**CIN → Go 编译器 → 目标机器码**，Python 只保留 CLI 与日志。
> 本文按「已落地 / 待补 / 已决 / 待决」组织，每项都给可验收的完成定义（DoD）。

---

## 0. 基线与结论（8.1.2 实测）

| 维度 | 现状 |
|---|---|
| 机器码目标 | `x86_64-linux`（ELF64）、`x86_64-windows`（PE32+）、`aarch64-linux`（ELF64）、`aarch64-darwin`（Mach-O + ad-hoc 签名）四个目标均可产出 |
| 内置标准库 | 41 个；机器码可编过 **x86_64-windows 36 个 / 其余三个目标 35 个**（8.2.0 复测：Windows 因补齐 `SYS 83/93–96/129–131` 反超） |
| 执行引擎 | 单一 Go 原生引擎（c-shared）；纯 Python 解释器与 JIT 已于 5.9.0 移除 |
| 工具链 | `codecin` / `mkn` / `pic` / `cvm` 四个 Python 入口 + `cincc`（Go，内部编译器） |
| 测试 | 1110 通过 / 63 跳过；覆盖率 **80%**（CI 门槛 70%）；CI 有 linux 全量 + windows PE 作业，integration 作业会构建 cincc 以真正跑机器码用例 |
| Python | `requires-python >= 3.9`（CI 矩阵 3.9 / 3.11 / 3.13） |

**四个目标的容器布局、系统调用 ABI、逐功能号矩阵见
[`runtime/targets.md`](runtime/targets.md)**（该页是能力矩阵的唯一真源）。

---

## 1. 已落地（原计划的阶段目标，现已完成）

| 原计划 | 结果 |
|---|---|
| Windows PE 直出 | 完成。`mc/x86_64.go` 的参数化编码器 + `mc/win64.go` 只留导入表/`.data`/PE 容器 |
| AArch64 可运行 | 完成（ELF64 与 Mach-O 共用 `mc/aarch64.go`，三角/幂在 `aarch64_math.go` 软件实现） |
| 剩余 syscall（7.23.0 表） | 大部分完成：`SYS 58/61/64/65/67/83/84–90` 在两个 Linux 目标落地；Windows 侧 15 个文件/目录功能号落 Win32 |
| 通用系统调用 / 通配导入 / 平台专用源码 | 完成（8.0.x） |
| GUI / 音频 / 画布 | **已完成**（Go 引擎 + Win32/X11 后端；`--native` 机器码路径不含这些能力，属设计约束） |

> 上一版本页把 GUI/音频/画布列为「未完成」是过期的：它们在 8.0.x 已随 Go 引擎实现，
> 只是不进机器码后端。

---

## 2. 待补（按优先级）

### 2.1 机器码后端的 SYS 缺口（P1，决定 6–7 个库能否 `--native`）

四个目标共同的缺口：

| SYS | 名称 | 对应库 | 备注 |
|---:|---|---|---|
| 68 | TERMUX 专用 | `termux` | Termux 专属；桌面平台可明确报不支持 |
| 117 | KEY* | `key` | 需要控制台输入（Win32 `ReadConsoleInput` / termios raw） |
| 119 | GUI* | `gui` | 需要窗口句柄表与事件循环，工作量最大 |
| ~~129–131~~ | ~~`arg_count` / `arg` / `readline`~~ | `gostd` | **8.2.0 已在 Windows 实现**（其余三目标仍缺） |
| 140 | FFI* | `ffi` | 需要 `dlopen`/`dlsym`/`LoadLibrary` |
| 145 | NET*（TCP/UDP/DNS） | `net` | 目前只有 `x86_64-linux` 有 TCP/UDP |

单目标缺口：`x86_64-windows` 还缺 **`SYS 83`（PATHABS）**，因此 `io.cin` 在该目标编不过。

**DoD**：每补一个功能号，`cincc -target <t>` 编出对应库的产物，并新增一条**真实执行**
测试（Windows 本机跑 PE / AArch64 走 `mc/emu_test.go` 差分），不许只验证「能编译」。

### 2.1.1 本机已可完整验证 C 路径（P2，本轮完成）

装上 clang（llvm-mingw，`CODECIN_CC_X86_64_WINDOWS` 指向它）后，此前长期 skip 的
对象链接（`--emit-object`/`--link`/`--emit-archive`）与 AOT C 路径（`--build-exe`）
用例全部真实执行并通过，`--build-exe` 端到端产出静态 PE 并可运行。

仍未验证：`x86_64-linux` 目标的交叉编译（Windows 上需要 Linux sysroot 的交叉
工具链，`llvm-mingw` 编不出 ELF）—— 这条仍由 CI 的 ubuntu 作业覆盖。

### 2.2 真机验证（P1）

- `x86_64-linux` 的 `SYS 58/83/84–88` 与 `aarch64-*` 两个目标：目前只有「逐条 objdump
  反汇编核对」与「自写解释器差分」，**没有在真实 Linux / ARM 机器上跑过**（本机 WSL 被拦）。
- **DoD**：CI 增加 `aarch64` 与 `x86_64-linux` 的 runner（或 qemu-user 作业），对四个目标
  各跑一遍同一份 hello/fib/文件 IO 程序，输出与引擎逐字节一致。

### 2.3 覆盖率（P2）

已从 72% 提到 **80%**：`packaging/vcs.py` 33 例、`pic_registry.py` 18 例、
`pic_api.py` 31 例，并把「缺 C 工具链」掩盖的对象链接 / AOT 用例真正跑起来。
各模块现状：`pic_registry.py` 85%、`pic_api.py` 82%、`pic_login.py` 66%、
`packaging/vcs.py` 61%（余下是 HTTP/进程分支）。仍偏弱：`pic.py`、`toolchain.py`。

**DoD**：在 CI 上实测一轮真实覆盖率后，把 `--cov-fail-under` 从 70% 提到 75%
（本机已 80%，但 CI 口径需实测，不在本地猜）。

### 2.4 SDK（P2）

`SDK/` 目前只有一份 README。目标是把 `codecin_native.h` 的 C ABI 做成可用封装：
四个平台各有能跑通的示例（加载库 → 运行一段 CIN → 取回输出）。

**DoD**：`SDK/<平台>/` 下的示例能在对应平台编译并运行，且有一个自动化用例验证
「示例与当前库 ABI 一致」。

---

## 3. 已决（本轮决策，不再列为待办）

### 3.1 阶段 2/3 的「删除清单」：**不删，改成长期保留**

上一版路线图把 `assembler.py` / `disasm.py` / `aot.py` / `cbackend.py` / `nativegen.py`
（合计约 5.6k 行）标成「阶段 2 删除」。实际情况是：

- `aot.py` + `cbackend.py` 仍是 `--build-exe`（C 后端）与对象/链接（`--emit-object`、
  `--link`、`--emit-archive`）的实现，8.1.2 的 Python 测试大量覆盖它们；
- `assembler.py` + `disasm.py` 支撑 `.pl`/`.asm` 输入与 `--disasm`；
- `nativegen.py` 是 `--build-backend c` 的历史路径。

**决策**：这些模块**长期保留**，并已在文件头标注 `LEGACY`（仅 `--build-backend` 与向后
兼容使用，CLI/mkn 默认不再走）。真要删除，必须作为一次独立的 **BREAKING** 版本立项，
前置条件是：`cincc` 覆盖全部语言面、`--build-exe` 改由 `cincc` 承担、旧产物有迁移命令。
在这之前，路线图不再宣称「下一版就删」。

### 3.2 Python 版本基线：3.9

声明与 CI 矩阵统一到 `>=3.9`（原声明 3.8 从未被任何作业覆盖）。

### 3.3 `docs/` 归属：独立仓库

文档站是独立仓库；`.gitmodules` 已移除（它与索引长期不一致），`docs/` 整目录进
`.gitignore`。本地克隆只用于对照查阅，不进本仓库版本控制。

---

## 4. 待决（需要产品/架构拍板）

| 编号 | 问题 | 建议 |
|---|---|---|
| D1 | AArch64 / Linux 的真机验证手段（qemu / 自建 runner / 仅解释器差分） | 用 GitHub Actions 的 arm runner + qemu-user 双保险 |
| D2 | GUI/音频是否进入机器码后端 | 维持现状：机器码只做 SYS 封装，GUI 逻辑留在 CIN 标准库 |
| D3 | arm32 / riscv64 后端 | 复用 IR，新增编码器；先做 riscv64（有 qemu 可直接验证） |
| D4 | 预编译 `cincc` 是否继续入库 | 继续入库（不装 Go 的用户要用），但由 `tests/test_cincc_binary_freshness.py` 兜底一致性 |

---

## 5. 里程碑看板

### 8.2.0（已发布，2026-11-28）

- [x] `x86_64-windows` 补 `SYS 83` / `93–96` / `129–131`
- [x] `gostd.cin` 在 Windows 机器码路径可编译（36/41）
- [x] CI 构建 cincc 并加 Windows PE 作业（机器码路径不再静默 skip）
- [x] SDK Python 封装 + 四平台加载说明
- [x] 覆盖率 72% → 80%，`docs/` 归属与 roadmap 对齐
- [ ] 上述功能号补齐到两个 Linux 目标与 `aarch64-darwin`
- [ ] 四目标产物在 CI 里真实执行（x86-64 本机 / arm64 走 qemu）

### 8.1.x（维护）

- [x] Windows PE 完整后端（函数调用/递归/数组/字符串/文件 IO）
- [x] AArch64 ELF + Mach-O（含 ad-hoc 签名）
- [x] Linux x86-64 功能号补齐到与 ARM64 同水位
- [x] 编译期 `const`、`FTOA` 真实十进制、x87 三角函数
- [x] 预编译 `cincc` 与源码一致性门禁
- [x] `x86_64-windows` 补 `SYS 83`（`GetFullPathNameA`，`io.cin` 已可编译，四目标均 35/41）

### 8.2（下一次能力升级）

- [ ] 机器码后端：`SYS 117`/`119`/`129`/`140`/`145`（按库收益从高到低排）
- [ ] 四目标真机/模拟器验证进 CI
- [ ] 覆盖率 75% 并把门槛同步提高

### 9.0（平台扩展）

- [ ] arm32 / riscv64 后端
- [ ] SDK 四平台可运行示例
- [ ] 依赖预编译缓存（`mkn` / `cvm`）

---

## 6. 验收原则（所有阶段通用）

1. **能跑才算完成**：每个能力必须有真实执行测试，不接受「能编译」。
2. **失败要吵**：不支持的特性必须明确报错，不允许静默降级或产出会崩溃的二进制。
3. **文档同步**：CHANGELOG 记录行为变化；`docs/` 更新能力矩阵；能力数字以
   `runtime/targets.md` 为准。
4. **版本纪律**：`codecin/__init__.py` 与 `version_gen.go` 单一来源同步，release 前跑
   `tests/test_version.py`。
5. **缺工具不装哑**：依赖外部工具（Go / git / C 编译器）的用例必须 skip 并说明原因，
   不能以「失败」掩盖环境缺失。
