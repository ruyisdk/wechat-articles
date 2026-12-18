# RuyiSDK 双周进展汇报 第 083 期 · 2026 年 12 月 17 日

## 卷首语

各位 RISC-V 开发者与 RuyiSDK 社区伙伴，大家好！

近期，RuyiSDK 随如意社区亮相上海举办的 2026 RISC-V 产业发展大会，现场多套可交互开发样例开放体验，与产业伙伴和开发者做了面对面交流，欢迎阅读[现场报道](https://ruyisdk.cn/t/topic/2978)。本期各条线进展如下：

- **工具与开发体验**：包管理器 [0.56.0-beta.20261217](https://github.com/ruyisdk/ruyi/releases/tag/0.56.0-beta.20261217) 开放测试，正式版预计 12 月底发布。本期最大亮点是 `ruyi install` 现已支持为 GUI 应用安装符合 XDG 规范的桌面启动器与图标，并随软件更新或移除自动同步；若集成文件被用户改动，安装器会拒绝操作并给出差异供用户决断。以 RuyiSDK IDE 为例，安装后即可在 GNOME 等桌面环境中直接启动。此外，`ruyi venv` 新增兼容 POSIX sh 的 `ruyi-activate.sh`；插件 API 引入 Jinja2 渲染、子进程输出捕获与"系统集成类别"插件（感谢 [@weilinfox](https://github.com/weilinfox) 贡献）。VS Code 插件发布 [0.1.9-beta.1](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases/tag/0.1.9-beta.1)，支持安装过程取消、移除 5 分钟超时等改进；Ruyi Imager [2.0.0 RC1](https://github.com/ruyisdk/ruyi-imager/releases/tag/v2.0.0-rc.1) 也同期发布。三个工具均欢迎测试和反馈。

- **社区与内容建设**：软件源新增 `editor/ruyisdk-ide` 软件包，并为 QEMU 补上桌面启动器；开发板支持矩阵更新 Banana Pi BPI-F3 的 Armbian/Fedora 测试报告；示例仓库新增 SpacemiT K3 Pico-ITX 的 ArcFace 人脸相似度示例，并将 ROS 2 课程第 24–32 章移植到 K3 CoM260 Kit，涵盖机械臂建模、MoveIt2 运动规划、抓取放置与手眼标定。

- **基础组件与工具链**：glibc 完成本轮 libmvec 例程移植，`cdfnorm`/`cdfnorminv` 在测试范围内相对 MPFR 的最大误差不超过 1 ULP；调优 `acosf`、`asinf` 等 6 个向量例程，其中 `asinf` 在 MUSE-Pi 上性能最高达标量实现的 5.38 倍。newlib 13 个字符串接口的 RVV 优化实现合入上游。GCC 完善标准 Profiles 与 SPMP 扩展支持；Binutils 修复 Zcmp 寄存器列表解析、完善 Zcmt/Zcd 冲突检测，并推进 RV64 COFF 重定位与 UEFI 启动验证。RISE-CI 将 12 种测试配置下的 196 条新增失败定位到同一项汇编检查，进而发现 RV64 向量栈帧回溯存在 16 字节偏差（跟踪修复中），同时优化测试资源调度、归档 409 条历史报告。

- **编译器与运行时**：LLVM 本期 5 项 PR 合入主线，SelectionDAG 符号位提取泛化使 scimark2 提升约 4.8%，P 扩展代码生成将 RV64 上 32 位打包子向量插入从 14–16 条指令缩减为 1 条；V8 继续以 RVC 压缩代码尺寸，将小常量加载压成 `c.li`；OpenJDK 合入 JEP 544 AOT 代码编译这一大型特性，并推进 sv39 指针物化、原子内存序等 RISC-V 优化与正确性修复；Go 处于 1.28 特性冻结期，本期以 bug 修复、文档完善与汇编器能力补充为主，新增 Zbs 立即数范围检查、CJ→JAL 放宽、FMA 取整模式与原子顺序后缀支持。

更多细节请见正文。获取更多资讯、下载最新工具或参与技术讨论，欢迎通过文章最下方的渠道找到我们，期待您与我们一同参与社区共建。

## 基础开发环境

### 包管理器

由于 RuyiSDK 发版周期调整，RuyiSDK 包管理器的 0.56.0 版本预期将在 12 月底正式发布，对应的包管理器版本也为 0.56.0。欢迎大家下载 [0.56.0-beta.20261217](https://github.com/ruyisdk/ruyi/releases/tag/0.56.0-beta.20261217) 版本进行测试，或下载 RuyiSDK 包管理器当前最新稳定版本 0.55.0 试用。

本次 RuyiSDK 包管理器的更新主要包含了以下内容：

* `ruyi install` 现已支持为图形界面（GUI）应用安装符合 XDG 规范的桌面启动器条目与图标。这些启动器和图标会随着软件的更新或移除被自动同步更新或移除。大部分 Linux 桌面环境均遵循此规范，这意味着用户通过 `ruyi install` 安装 GUI 应用之后，可以方便地在桌面环境直接使用这些应用了。
  * 如一个包本身被安装成功，但它的系统集成安装却失败，可以在原先的 `ruyi install` 命令上增加 `--resync-integrations` 以重试。
  * `ruyi` 会记录每个受系统集成管理的文件的“出厂状态”。若用户发起更新或移除一个软件包，而这个软件包的系统集成文件被用户或其他程序修改过，`ruyi` 将拒绝更新或移除该软件包，并向用户提供相应文件原貌与被检测到的差异，供用户自行决断：停止原定的软件包操作，或是回退相关修改以允许软件包被操作。
* `ruyi venv` 现已提供 `ruyi-activate.sh` 以兼容 POSIX sh。激活方法相同，但需要用 `ruyi_deactivate`（注意下划线而非连字符）取消激活。为保持统一，现有的 Bash、Fish 激活脚本也支持了 `ruyi_deactivate` 的用法，且原先的 `ruyi-deactivate` 支持不会被移除。许多环境，如一些 CI 的运行环境，或容器化发行版，默认不提供 Bash 等“重量级”shells，而只提供最基本的 POSIX sh 功能，例如 dash 或 BusyBox ash。
* 修复了虚拟环境激活脚本的一些有问题的边界情况。
* 插件 API 迭代：
  * 在提供 `call-subprocess-v1` 特性的上下文，新增了 `call-subprocess-capture-v1` 特性，表示 `RUYI.call_subprocess_argv` 可接受一个 `capture_output: bool` 的 keyword-only 参数，当它为真时返回类型将变为 `tuple[int, str]`，即子进程状态码与其 stdout 的已解码字符串形式。因为暂未支持流式处理，请不要试图抓取巨大的输出内容，此能力预计将在后续版本推出。感谢 [@weilinfox][@weilinfox] 贡献此功能！
  * 新增了 `jinja2-v1` 特性。具备此特性时，`RUYI.jinja2` 可用；初期提供 `RUYI.jinja2.render` 接口，供插件调用 Jinja2 渲染复杂文本内容。详见 ruyi 源码相关实现。
  * 新增了“系统集成类别”类型的插件，约定命名为 `ruyi-integration-<类别 ID>`，用于为包管理器提供安装某些软件包后，代用户将其集成进（当前用户身份有权修改配置的）用户系统的能力。
* 工程化迭代：
  * 升级了 Python 静态检查器 ruff 到 0.17.x，对 ruyi 代码库进行了全量重构以通过大量新增检查。
  * 更新了依赖版本。
  * 更新了 Linux 环境的构建环境基础镜像。
  * 更新所有单文件 `ruyi` 发行版的构建用 Python 版本到 3.15.x。
  * 将 linux/riscv64 移植的构建过程接入 [RISE 提供的 Python wheels 服务](https://pypi.riseproject.dev/)以稍许提高构建速度。

[@weilinfox]: https://github.com/weilinfox

以 RuyiSDK IDE 为例，您用 0.56.x 版本的 ruyi 通过 `ruyi install ruyisdk-ide` 成功将其安装后，将可以从桌面环境方便访问它了。在 GNOME 桌面环境下的展示效果如：

![GNOME 启动器中的 RuyiSDK IDE](images/biweekly-83/ruyisdk-ide-in-desktop-launcher-menu.webp)

欢迎试用或来上游围观；您的需求是我们迭代开发的目标和动力。

RuyiSDK 团队仍在常态化维护 RuyiSDK 软件源。如您已有 RuyiSDK 包管理器了，您可通过 `ruyi update` 获取近两周的更新：我们保证这些内容兼容 RuyiSDK 包管理器的近 3 个正式版本。

### RuyiSDK IDE

VS Code 插件近期发布了 [0.1.9-beta.1](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases/tag/0.1.9-beta.1) 版本，主要更新包括：

(1) 功能改进

- 安装软件包的过程现在支持随时取消，用户可在安装完成前中止操作。[`3a16d0a`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/3a16d0a)
- 移除了安装软件包的 5 分钟超时限制，大体积软件包不会再因超时被中途打断。[`6a53de4`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/6a53de4)
- 当系统没有 bash 可用时，构建步骤会自动改用 sh 执行，避免在精简环境下构建失败。[`44f761b`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/44f761b)
- 创建 venv 时，如果当前主机没有可用工具链，或者没有工具链满足所选配置方案的要求，现在会直接报错并说明具体原因，不再返回空列表。[`7a3394f`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/7a3394f)
- 解压软件包选择保存位置时，较长的路径改为在下方详情行显示，选项标题保持简短，提升长路径场景下的可读性。[`1f0f0c5`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/1f0f0c5)

(2) 问题修复

- 修复了手动删除 venv 目录后再次执行清理操作时报错的问题。[`0b62c47`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/0b62c47)
- 创建 venv 时，同一工具链不允许同时选中多个版本，避免产生冲突的配置。[`0a3b861`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/0a3b861)
- 软件包数量标签现按单复数正确显示，例如「1 package / 2 packages」「1 version / 2 versions」。[`f59c13d`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/f59c13d)
- 仅在特定上下文中有意义的命令（复制包 ID、删除 venv、仓库启用/禁用/删除/设置优先级等）不再出现在命令面板里。[`34d4064`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/34d4064)
- 新闻缓存目录改为跨平台的正确位置：遵循 XDG_CACHE_HOME 环境变量，macOS 下使用 `~/Library/Caches`。[`02951e6`](https://github.com/ruyisdk/ruyisdk-vscode-extension/commit/02951e6)

(3) 开发体验

- 开发环境要求升级至 Node.js ≥ 22.12，`@vscode/test-electron` 升级到 3.x，并在贡献指南中补充了 `npm test` 自动化测试的说明。

RuyiSDK IDE 近期更新：
- 插件分组功能调整为仅工作区生效
- 测试 K3 开发板的适配
- 预装中文语言包

## 社区与内容建设


### packages-index 资源更新

本次 RuyiSDK 软件源的更新主要包含了以下内容：

* 新增软件包：
  * `editor/ruyisdk-ide`: 完整的基于 VSCode 架构的 RuyiSDK IDE。
* 更新软件包：
  * `emulator/qemu-system-riscv-upstream`: 新增桌面启动器支持，无其他更新。如有需要，可用 `ruyi install --resync-integrations` 为其补上桌面启动器。
  * `board-image/zhihe-*`: 补充明文 HTTP 下载链接，以绕过知合计算官方服务器 TLS 证书过期的问题。感谢 [@weilinfox] 的贡献！

您也可以亲自参与
RuyiSDK 软件的打包与分发工作：目前您可以直接在 GitHub 上查看、修改我们的[部分打包脚本](https://github.com/ruyisdk/ruyici)与[软件源仓库](https://github.com/ruyisdk/packages-index)。今后，按照本年度的开发计划，我们也将支持有权的第三方贡献者通过程序化的方式上传软件包、系统镜像等分发文件，以便利打包工作。


### 开发板支持矩阵

- 更新 Banana Pi BPI-F3 的 Armbian 26.11.3 Xfce、Fedora 42 Minimal 中英文测试报告。[PR #418](https://github.com/ruyisdk/support-matrix/pull/418)

### 开发板示例仓库

- 新增 SpacemiT K3 Pico-ITX 的 ArcFace 人脸相似度中文示例。[PR #63](https://github.com/ruyisdk/board-docs/pull/63)
- 将 ROS 2 课程第 24 至 32 章移植到 SpacemiT K3 CoM260 Kit，并在开发板文档网站展示课程内容，涵盖机械臂建模、MoveIt2 运动规划、抓取与放置、目标检测及手眼标定。[前端更新](https://github.com/DuoQilai/board-docs-frontend/compare/9919d1195769467fdd2802936cdc348c2453cd70...4ea02beb1179fdab40966ee01372e6e5464c7d49)

## 基础组件

### 基础C库

- glibc
  - 将 `cdfnorm`、`cdfnorminv` 移植至 RISC-V libmvec 框架，完成本轮例程移植。两项例程在测试范围内相对 MPFR 的最大误差均不超过 1 ULP。
  - 调优 `acosf`、`asinf` 等 6 个向量例程，其中 `asinf` 在 MUSE-Pi 上的测试性能最高达到标量实现的 5.38 倍。
- newlib
  - `strlen`、`strnlen`、`strchr`、`strrchr`、`strcmp`、`strncmp`、`strcpy`、`strncpy`、`strcat`、`strncat`、`strspn`、`strcspn`、`strpbrk` 共 13 个接口的 RISC-V RVV 向量优化实现已合入上游主线。

### GCC
- 完善 RISC-V 标准 Profiles 支持，新增 RVA20S64、RVA22S64，并更新 RVA23S64、RVB23S64 的特权架构版本信息。
  https://github.com/gcc-mirror/gcc/commit/44d7843e25e171970477dbafae7d0f9a850c588e
  https://github.com/gcc-mirror/gcc/commit/2d45a31123e2cc5cd46f02d0861e4f1fb132fdc5
- 新增 S 模式物理内存保护（SPMP）相关扩展支持，完善 Sspmp、Sspmpen、Smpmpdeleg 的架构识别及依赖关系。
  https://github.com/gcc-mirror/gcc/commit/bc9097a6ed8f319cc024239e70bc15ca2efcc982
  
### Binutils
- 修复 Zcmp 压栈指令寄存器列表解析错误，解决汇编器未报错但实际生成指令遗漏寄存器保存的问题。
  https://github.com/gnutools/binutils-gdb/commit/a74d3500e747f4b7a6f3d41019b76acd859f6ec8
- 完善 Zcmt 与 Zcd 扩展冲突检测，在汇编和链接阶段识别指令编码冲突，避免生成不兼容的目标文件。
  https://github.com/gnutools/binutils-gdb/commit/585d995c543ec8ab9a50352bd564ccc864e5db73
- 完成 RV64 COFF 重定位支持原型及 UEFI 启动验证，支持原生 COFF 目标文件汇编与链接，目前处于上游审核及标准化讨论阶段。
  https://patchwork.sourceware.org/project/binutils/list/?series=71136
  https://github.com/riscv-non-isa/riscv-elf-psabi-doc/issues/522#issuecomment-7383778713
  
### 生态建设（RISE-CI）
- 通过 CI 定位 GCC 栈回溯问题。 将 12 种测试配置下的 196 条新增失败定位至同一项汇编检查，进一步构造最小复现用例，发现 RV64 向量栈帧回溯存在 16 字节偏差，目前持续跟踪修复。
  https://github.com/riseproject-dev/gcc-postcommit-ci/issues/370
- 优化 Precommit 与 Postcommit 测试资源调度，实现重复测试任务去重、空闲构建机双向共享及大规模源码包断点续传，提高现有计算资源利用率。
  https://github.com/riseproject-dev/gcc-precommit-ci/pull/399
  https://github.com/riseproject-dev/gcc-postcommit-ci/pull/356
  https://github.com/riseproject-dev/gcc-precommit-ci/pull/558
- 完善补丁测试报告自动归档机制，解决历史报告因分页限制长期积压的问题，本期累计关闭 409 条补丁测试报告。
  https://github.com/riseproject-dev/riscv-gnu-toolchain-ci/pull/6
  https://github.com/riseproject-dev/gcc-precommit-ci/pull/414

### LLVM

本期 5 项 PR 合入 LLVM 主线，涵盖 SelectionDAG 通用优化与 RISC-V P 扩展代码生成改进。

#### SelectionDAG 通用优化

- [DAG] Generalize sign-bit extraction in visitAND to low-bit masks
  https://github.com/llvm/llvm-project/pull/248920
  将符号位提取的合并规则从单比特掩码推广至连续低位掩码，在满足符号位条件时，将右移与掩码合并为一次右移，减少部分有符号除法、取余中计算修正量的指令。据本次测试结果，llvm-test-suite 中的 scimark2 性能提升约 4.8%。已合并

#### P 扩展代码生成

- [RISCV][P-ext] Select MSEQ, MSLT and MSLTU for scalar comparison masks
  https://github.com/llvm/llvm-project/pull/252143
  在 RV32+P 上，为符号扩展为全零或全一掩码的标量比较选择 `MSEQ`、`MSLT`、`MSLTU` 指令，减少比较结果转换为掩码所需的指令。已合并
- [RISCV][P-ext] Add IsSignExtendingOpW to PABDSUMU.B
  https://github.com/llvm/llvm-project/pull/252581
  为 `PABDSUMU.B` 补充 `IsSignExtendingOpW` 属性，利用 RV64 上无符号字节绝对差之和最大为 2040 的范围信息，消除结果后冗余的 `sext.w`。已合并
- [RISCV][P-ext] Fold 32-bit packed subvector inserts to PPAIREO.W/PACK on RV64
  https://github.com/llvm/llvm-project/pull/248413
  在 RV64 类型合法化前合并 32 位打包子向量插入，复用 `v2i32` 构造模式选择 `PPAIREO.W` 或 `PACK`，将相关序列从 14–16 条指令缩减为 1 条。已合并
- [RISCV][P-ext] Fold shifts with out-of-range signed shift amounts
  https://github.com/llvm/llvm-project/pull/243813
  根据 P 扩展有符号移位量的语义，折叠常量移位量超出元素位宽的移位操作，减少冗余指令。已合并

### V8
本期继续使用RVC指令集对代码尺寸进行深度优化。

1. 本期提交并合入的patch：

(1) **[riscv] Implement Builtins::Generate_JSBuiltinEntryTrampoline on riscv**
[RISC-V] 在 RISC-V 上实现 Builtins::Generate_JSBuiltinEntryTrampoline [CL8996117](https://chromium-review.googlesource.com/c/8996117)

(2) **[riscv] Add JSBuiltinEntry and JSBuiltinEntryTrampoline**
[RISC-V] 添加 JSBuiltinEntry 与 JSBuiltinEntryTrampoline [CL8989811](https://chromium-review.googlesource.com/c/8989811)

(3) **[riscv] Compress small constant loads to c.li in RV_li**
[RISC-V] 在 RV_li 中将小常量加载压缩为 c.li [CL8959819](https://chromium-review.googlesource.com/c/8959819)

(4) **[riscv][execution] Guard stack limit checks against unsigned underflow**
[RISC-V][Execution] 防止栈限制检查发生无符号下溢 [CL8895338](https://chromium-review.googlesource.com/c/8895338)

(5) **[riscv] Enable RVC compression for moves, sext.w, and jumps**
[RISC-V] 为 moves、sext.w 和 jumps 启用 RVC 压缩 [CL8885620](https://chromium-review.googlesource.com/c/8885620)

(6) **[riscv] Fix reg-alloc constraint mismatch for BitcastWord32PairToFloat64**
[RISC-V] 修复 BitcastWord32PairToFloat64 的寄存器分配约束不匹配 [CL8913508](https://chromium-review.googlesource.com/c/8913508)

(7) **[riscv][wasm][jspi] Fix stack frame and context when throwing on rejection**
[RISC-V][Wasm][JSPI] 修复拒绝时抛异常的栈帧与上下文 [CL8895337](https://chromium-review.googlesource.com/c/8895337)

2. 本期审阅并合入的patch：

(1) **[riscv] Hoist invariant work out of sub-word atomic LR/SC loops**
[RISC-V] 将子字原子 LR/SC 循环中的不变计算外提 [CL8903779](https://chromium-review.googlesource.com/c/8903779)

(2) **[riscv][maglev] Port allocation folding as a post-hoc pass**
[RISC-V][Maglev] 将分配折叠移植为后置处理阶段 [CL8968245](https://chromium-review.googlesource.com/c/8968245)

(3) **[riscv][liftoff] Fix sub-word atomic compare-exchange**
[RISC-V][Liftoff] 修复子字原子比较交换 [CL8895339](https://chromium-review.googlesource.com/c/8895339)

(4) **[test][wasm-simd] Add mixed-lane coverage for i32x4.trunc_sat_f32x4**
[测试][Wasm SIMD] 增加 i32x4.trunc_sat_f32x4 的混合通道覆盖 [CL8825361](https://chromium-review.googlesource.com/c/8825361)

(5) **[riscv] Lower wasm select branchlessly with Zicond**
[RISC-V] 使用 Zicond 以无分支方式降级 wasm select [CL8889367](https://chromium-review.googlesource.com/c/8889367)

(6) **[riscv] Classify compressed loads and stores correctly**
[RISC-V] 正确分类压缩加载与存储指令 [CL8889527](https://chromium-review.googlesource.com/c/8889527)

(7) **[riscv] Use a 32-bit load for float32**
[RISC-V] 对 float32 使用 32 位加载 [CL8869308](https://chromium-review.googlesource.com/c/8869308)

(8) **[riscv] Change some lw to lwu**
[RISC-V] 将部分 lw 改为 lwu [CL8692425](https://chromium-review.googlesource.com/c/8692425)

### OpenJDK

Reviewed JDK-mainline PRs 工作总结:

(1) 大型特性

- **[#30778](https://github.com/openjdk/jdk/pull/30778) — JEP 544: AOT Code Compilation**（已合并）
  Leyden 项目的重要一步，在训练运行中将应用方法编译为优化本地代码并存入 AOT cache（JEP 483），生产运行启动时直接加载，显著改善启动与预热时间。Vladimir Kozlov 主导的大型改动（107 commits、10 位 co-author），涉及 hotspot/build/GC 多模块。

(2) RISC-V 性能优化

- **[#32346](https://github.com/openjdk/jdk/pull/32346) — sv39 下用更少指令物化指针**（open，review 中）
  `movptr` 原按 48 位 VA 生成 5–6 条指令；检测到 satp 为 sv39 时改用 `lui+addi+slli(9)` 短序列，低 9 位并入尾部访存/跳转 offset。review 中处理了 ic_call 哨兵值、SV57 回退安全性等问题；SPECjbb2015 max-jOPS 约 +2%。

- **[#33126](https://github.com/openjdk/jdk/pull/33126) — add/xchg 使用编译器原子内存序**（已合并）
  原实现对所有非 relaxed 原子操作一律 "fence + relaxed AMO + fence"；改为按 acquire/release/seq_cst 语义直接用编译器原子内存序，映射到 AMO 的 aq/rl 位，每次省两条 fence。

- **[#33051](https://github.com/openjdk/jdk/pull/33051) — Xuantie 上代码入口对齐改为 32 字节**（已合并）
  默认 64 字节对齐在玄铁处理器上产生过多 nop 填充，平台默认值改为 32 字节，节省代码缓存。

- **[#33016](https://github.com/openjdk/jdk/pull/33016) — 删除窄值 Zacas cmpxchg 冗余寄存器拷贝**（已合并）
  UseZacas 路径中一条"保存期望值"的 `mv` 实为同寄存器自拷贝（no-op），直接删除。

(3) RISC-V 正确性修复

- **[#33081](https://github.com/openjdk/jdk/pull/33081) — 加载 AOT code cache 时检查 SATP 模式**（已合并）
  不同虚拟地址位数（Sv39/48/57）下指针物化序列不同，跨模式复用缓存会出错；创建时记录 satp 模式，加载时不一致则拒用缓存。与 #32346 配套。

- **[#33182](https://github.com/openjdk/jdk/pull/33182) — float16ToFloat 忽略参数高位**（已合并）
  验证器允许 short 参数高 16 位未规范化，NaN/Inf 慢路径直接移位整个寄存器导致错误结果（如 0xffff7c00 误转负无穷）；构造前显式符号扩展低 16 位。

- **[#33082](https://github.com/openjdk/jdk/pull/33082) — TestLoadN2PUnscaled 测试修复**（已合并）
  测试场景继承 jtreg 外部堆选项（-Xms、HeapBaseMinAddress）会破坏 unscaled 压缩 oops 前提；所有场景显式固定 `-Xms64m -XX:HeapBaseMinAddress=2g`。

- **[#31774](https://github.com/openjdk/jdk/pull/31774) — Zbb andn/orn/xnor AD 匹配**（closed 未合并）
  review 中纠正了前提——andn/orn 实际已能匹配，只缺 xnor 规则，且性能数据不可信；建议改为聚焦 IR 测试并移至 compiler/c2/riscv64。作者改题后关闭，拟重新提交。

(4) Serviceability

- **[#33024](https://github.com/openjdk/jdk/pull/33024) — RISCV64CurrentFrameGuess 死循环**（已合并，commit 2365ecc）
  SA 栈回溯中猜测帧形成循环 sender 链导致 JStackStressTest 超时；与 AArch64/AMD64 一致，拒绝 sender SP 不前进的候选帧。

### Go

Go 1.28特性冻结，因此本期变更聚焦于修复bug与文档说明

本期提出的主线CL:

- 871824: cmd/internal/obj/riscv: check shamt range for Zbs | https://go-review.googlesource.com/c/go/+/871824 新增对zbs shamt 范围的检查与限制 【合入】
- 871881: cmd/internal/obj/riscv: relax CJ to JAL for large offset | https://go-review.googlesource.com/c/go/+/871881 新增对 CJ 指令跳转条件过大时 relax 到 JAL 的功能
- 871022: cmd/internal/obj/riscv: clarify non-commutative operand for riscv64 | https://go-review.googlesource.com/c/go/+/871022 新增对非交换指令的文档说明 【合入】
- 873161: cmd/internal/obj/riscv: document default rounding modes | https://go-review.googlesource.com/c/go/+/873161 新增对取整模式的文档
- 873162: cmd/internal/obj/riscv: enable FMA rounding modes for riscv64 | https://go-review.googlesource.com/c/go/+/873162 汇编器添加 FMA 取整模式的支持
- 872864: cmd/internal/obj/riscv: support atomic ordering suffixes | https://go-review.googlesource.com/c/go/+/872864 添加原子指令的顺序后缀支持
- 872865: cmd/compile: use release stores for StoreRel on riscv64 | https://go-review.googlesource.com/c/go/+/872865 优化 store 指令的 lower 性能

本期审阅的主线CL:

- 869823: cmd/internal/obj/riscv: fix loads and stores with large offsets | https://go-review.googlesource.com/c/go/+/869823 修复大范围跳转内存 load/store 【合入】
- 869469: hash/crc32: fix riscv64 CLMUL byte-alignment operand order | https://go-review.googlesource.com/c/go/+/869469 修复 crc32 中 CLMUL 对齐指令顺序问题 【合入】
- 874681: internal/cpu: add zba and zbs extension detection for riscv64 | https://go-review.googlesource.com/c/go/+/874681 runtime 新增 zba/zbs 扩展侦测
- 717980: runtime, cmd/internal/obj/riscv: support spin lock on riscv64 | https://go-review.googlesource.com/c/go/+/717980 通过Zihintpause 扩展添加 spin lock 支持

## 社区动态
**[RuyiSDK 亮相 2026 RISC‑V 产业发展大会，多套交互式样例现场开放体验](https://ruyisdk.cn/t/topic/2978)**：RuyiSDK 随如意社区参与上海举办的RISC‑V产业发展大会，现场展出多套可交互开发样例，与产业伙伴、开发者开展技术交流。

---

## 项目资源入口

获取更多资讯、下载最新工具、查阅硬件适配资料或参与社区共建，欢迎通过以下官方渠道访问：

- RuyiSDK 官网：[ruyisdk.org](https://ruyisdk.org/)
- RISC-V 开发板与操作系统支持矩阵：[matrix.ruyisdk.org](https://matrix.ruyisdk.org/)
- RISC-V 开发板应用示例库：[boards.ruyisdk.org](https://boards.ruyisdk.org/)
- RuyiSDK 技术社区（交流、投稿、问题反馈）：[ruyisdk.cn](https://ruyisdk.cn/)
- 官方工具下载页面：[ruyisdk.org/downloads](https://ruyisdk.org/downloads)
- RuyiSDK 开源组织仓库：[github.com/ruyisdk/](https://github.com/ruyisdk/)
