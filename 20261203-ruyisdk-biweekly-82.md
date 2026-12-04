# RuyiSDK 双周进展汇报 第 082 期 · 2026 年 12 月 03 日

## 卷首语

各位 RISC-V 开发者与 RuyiSDK 社区伙伴，大家好！

时值十二月，2026 年已近年末。此前在 RVSC 2026 上亮相的“芯动挑战”手势识别小游戏，其演示源码现已上架 RuyiSDK 软件源，欢迎参照这篇[使用分享](https://ruyisdk.cn/t/topic/2955)部署试玩；也欢迎在社区继续告诉我们，您还想看到哪些演示与示例。 包管理器 [0.55.0](https://github.com/ruyisdk/ruyi/releases/tag/0.55.0) 和 VS Code 插件 [0.1.8](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases/tag/0.1.8) 已发布，欢迎大家使用并给与建议与反馈。

本期各条线进展丰富，要点如下：

- **P 扩展验证与编译器上游**：LLVM 已完成 P 扩展 intrinsics 的全部上游提交，并完成基于草案 v0.6 的 API 覆盖率、正确性与动态指令数验证——RV64 991/991、RV32 971/971 全部通过，图像 SAD 与 Q15 DSP 用例结果均与独立参考实现一致、动态指令数显著下降（指令数降幅不等于实机加速比）；本期另有 ACLIC 快速中断代码生成等 3 项 PR 合入。GCC 完成 5 项上游提交，Zbkb/Zbkc 的 CRC64 优化在 K1 实机微基准中减少 83.1% 的执行周期。

- **工具链生态与运行时**：Binutils 8 项上游提交中，Zcmt 表跳转链接器松弛优化正式进入主线，并新增 Svukte 1.0 与多款标准 Profile 支持；RISE CI 打通上游补丁自动发现与回归基线比对，合入 6 项 PR；V8 以 2 字节压缩指令改写常量装载与偏移调整，内置静态库体积减少约 7.5%；OpenJDK 合入 12 项 RISC-V 优化与修复，Go 在 1.28 特性冻结期提交多项浮点优化 CL，CRC32 及 archLog 等 2 项已合入。

- **工具与开发体验**：包管理器 [0.55.0](https://github.com/ruyisdk/ruyi/releases/tag/0.55.0) 已发布并官方支持 Python 3.15，VS Code 插件 [0.1.8](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases/tag/0.1.8) 版本也在月前发布；RuyiSDK IDE 适配新版下载后端、支持从状态栏检查并更新 Ruyi，初步支持插件分组启停；官网两款网页版镜像刷写工具正在内测，欢迎前往[设备页](https://ruyisdk.org/tryruyi/device/)与[镜像页](https://ruyisdk.org/tryruyi/imager/)试用并反馈建议。

- **社区与内容建设**：软件源新增“芯动挑战”演示源码并更新 Bianbu、Armbian 等多款板级镜像；支持矩阵补齐 CanMV K230 与 Banana Pi BPI-F3 的中英文测试报告；开发板示例仓库新增 YOLOv8、ResNet50、Silero VAD、OpenBLAS SGEMM 等中文示例，SpacemiT K3 CoM260 Kit 的 ROS 2 课程开放至第 23 章。

欢迎阅读正文，了解更详尽的更新内容，并期待您与我们一同参与社区共建。获取更多资讯、下载最新工具或参与技术讨论，欢迎通过文章最下方的渠道找到我们。

下个版本计划于 2026 年 12 月底发布，敬请期待！

## 基础开发环境


### 包管理器

由于 RuyiSDK 发版周期调整，RuyiSDK 包管理器的 0.56.0 版本预期将在 12 月底正式发布。欢迎下载 RuyiSDK 包管理器当前最新版本 0.55.0 试用。

RuyiSDK 包管理器 0.55.0 的更新主要包含了以下内容：

* 对格式错误的软件源（如有些插件或软件包正在调试中等情况下）更加宽容，不要崩溃。
* 根据 XDG 基础目录规范，正确无视了使用相对路径的相应配置。
* 在 `ruyi repo get` 中暴露 `repo.disabled` 配置项。
* 更新了下载失败的排查指南文案，加入了服务器问题与终端网络环境等因素。
* 工程化迭代：
  * 更新了依赖版本。
  * 现已官方支持 Python 3.15 运行环境。

RuyiSDK 团队仍在常态化维护 RuyiSDK 软件源。如您已有 RuyiSDK 包管理器了，您可通过 `ruyi update` 获取近两周的更新：我们保证这些内容兼容 RuyiSDK 包管理器的近 3 个正式版本。

欢迎试用或来上游围观；您的需求是我们迭代开发的目标和动力。

### RuyiSDK IDE

- 适配新版 Ruyi 下载后端，优化软件包下载进度显示
- 支持通过状态栏版本弹窗随时检查并更新 Ruyi
- 优化主页与开发板文档页面右键菜单，支持选中文本复制
- 修复创建虚拟环境时显示不可安装工具链的问题
- 修复虚拟环境自动检测的目录深度与路径校验问题
- 统一错误详情通知，避免直接暴露原始报错及阻塞进度条
- 规范 Ruyi 版本号显示，并优化部分错误提示文案
- 初步支持插件分组启用和禁用

### 版本测试及遗留问题

Ruyi 0.55.0-beta.20261120 版本（[测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/tree/master/20261123)）和 VS Code 插件 0.1.8-beta.1 版本（[测试报告](https://github.com/ruyisdk-test/ruyisdk-vscode-extension-test/tree/v0.1.8)）符合出口标准，准予发版。

## 社区与内容建设


### packages-index 资源更新

本次 RuyiSDK 软件源的更新主要包含了以下内容：

* 新增软件包：
  * `source/cyber-energy-demo`: RVSC 2026 上 RuyiSDK 展位展示的“芯动挑战”演示源码。您可参考[这篇论坛帖子](https://ruyisdk.cn/t/topic/2955)部署。
* 更新软件包：
  * `board-image/bianbu-desktop-lite-uefi-spacemit-k1*`: 更新到了 2.3.5。
  * `board-image/zhihe-*`: 更新到了 2.9.0。
  * `board-image/bianbu-*-k3-*`: 更新到了 4.0.8。
  * `board-image/armbian-starfive-visionfive2-minimal`: 移除了上游不再提供的版本 26.11.0-trunk.19。
  * `board-image/armbian-orangepi-rv2-minimal`: 移除了上游不再提供的版本 26.11.0-trunk.19。
  * `board-image/armbian-spacemit-musepipro-minimal`: 更新到了 26.11.0-trunk.154。
  * `board-image/armbian-starfive-visionfive2-minimal`: 更新到了 26.11.0-trunk.137。
  * `board-image/armbian-orangepi-rv2-minimal`: 更新到了 26.11.0-trunk.137。

您也可以亲自参与
RuyiSDK 软件的打包与分发工作：目前您可以直接在 GitHub 上查看、修改我们的[部分打包脚本](https://github.com/ruyisdk/ruyici)与[软件源仓库](https://github.com/ruyisdk/packages-index)。今后，按照本年度的开发计划，我们也将支持有权的第三方贡献者通过程序化的方式上传软件包、系统镜像等分发文件，以便利打包工作。

### 开发板支持矩阵

- 更新 CanMV K230 的 Linux + RT-Smart SDK 中英文测试报告，并新增 RT-Smart Only SDK 中英文测试报告。[PR #415](https://github.com/ruyisdk/support-matrix/pull/415)
- 更新 Banana Pi BPI-F3 的 Armbian 26.11.3 Noble、openKylin 2.0-SP2、openEuler 25.09 中英文测试报告。[PR #416](https://github.com/ruyisdk/support-matrix/pull/416)、[PR #417](https://github.com/ruyisdk/support-matrix/pull/417)

### 开发板示例仓库

- 新增 Milk-V Jupiter2 的 YOLOv8 目标检测中文示例。[PR #59](https://github.com/ruyisdk/board-docs/pull/59)
- 新增 SpacemiT K3 Pico-ITX 的 ResNet50 图片分类、Silero VAD 语音活动检测、OpenBLAS SGEMM 矩阵运算及 SpineRuntime 多核任务执行中文示例。[PR #61](https://github.com/ruyisdk/board-docs/pull/61)
- 新增 HiFive Premier P550 的 ResNet50 CPU 推理中文示例。[PR #62](https://github.com/ruyisdk/board-docs/pull/62)
- 将教程中的 Ruyi 安装链接统一改为最新稳定版固定下载地址，移除月度自动升版流程。[PR #60](https://github.com/ruyisdk/board-docs/pull/60)
- 开发板文档前端开放 SpacemiT K3 CoM260 Kit 的 ROS 2 第 20 至 23 章课程入口，并完善实验入口和章节内跳转。[PR #20](https://github.com/DuoQilai/board-docs-frontend/pull/20)、[课程同步](https://github.com/DuoQilai/board-docs-frontend/commit/66b7900128889d1acb63e923222709cf42efba6d)
- 开发板示例页补充嵌入式浏览器右键菜单事件转发，支持传递选中文本。[PR #21](https://github.com/DuoQilai/board-docs-frontend/pull/21)

### 官网&文档

- 官网新增两个网页版镜像刷写工具，目前暂时处于内部测试完善阶段，还未正式上线，欢迎大家试用并给与反馈和建议：
  - https://ruyisdk.org/tryruyi/device/
  - https://ruyisdk.org/tryruyi/imager/
- 包管理器和 VS Code 插件使用文档进行了更新，详见 [PR #154](https://github.com/ruyisdk/docs/pull/154) 和 [PR #157](https://github.com/ruyisdk/docs/pull/157) 。内容暂时还未更新到官网，待其它模块文档更新完成后将统一更新。
- RuyiSDK 使用分享：[使用 RuyiSDK IDE 在 CyberCAM 部署手势识别小游戏"芯动挑战"](https://ruyisdk.cn/t/topic/2955)

## 基础组件


### 基础C库

- GLIBC:
  - 移植了 tgamma, tgammaf, acoshf, acospif  至现有的 glibc libmvec 框架。
- newlib:
  - 移植了 cbrtf, erf, erfc, erfcf, erff, tgamma, tgammaf 至现有的 newlib 向量数学框架。

### GCC

- 完成5项上游提交。优化Zbkb、Zbkc扩展的指令生成，其中CRC64优化在K1实机特定微基准中减少83.1%的执行周期。
  https://github.com/gcc-mirror/gcc/commit/2d5b266733b5bd4157a4be05868ce1f070458e20

- 完善RISC-V ISA扩展兼容性检查，解决Zclsd与Zcf扩展冲突问题，提高编译器架构配置的正确性。
  https://github.com/gcc-mirror/gcc/commit/f448da768744c423118fd46a5fbcd580d362139c

### Binutils

- 完成8项上游提交。其中Zcmt表跳转链接器松弛优化正式进入Binutils主线，实现基于跳转表的代码尺寸优化，推动研究成果上游落地。
  https://github.com/gnutools/binutils-gdb/commit/99c18f8bb1daec80197d31288b0898d1faf890a9

- 完善RISC-V标准Profiles支持，新增RVA20S64、RVA22S64，并更新RVA23S64、RVB23S64的特权扩展依赖关系。
  https://github.com/gnutools/binutils-gdb/commit/c876d9f45414d5ba01a615e306c41abdbb64b483
  https://github.com/gnutools/binutils-gdb/commit/3bcc359a28e67919b5ee598ce44a6a0d5cfce7ca

- 完成Svukte 1.0扩展支持。
  https://github.com/gnutools/binutils-gdb/commit/1b4acca9ab1bd00f73e81252510cab503fae0cac

### 生态建设（RISE CI）

- 完成3个CI核心仓库的6项PR合入，建立RISC-V上游补丁自动发现、隔离环境测试及Patchwork结果反馈机制。
  https://github.com/riseproject-dev/gcc-precommit-ci/pull/4

- 完善Precommit与Postcommit回归检测机制，基于DejaGnu原始测试结果进行基线配对比较，提高回归识别准确性，减少测试误报。
  https://github.com/riseproject-dev/gcc-precommit-ci/pull/29
  https://github.com/riseproject-dev/gcc-postcommit-ci/pull/321
  https://github.com/riseproject-dev/riscv-gnu-toolchain-ci/pull/5

### LLVM

#### P 扩展 intrinsics 覆盖率与验证

P 扩展 intrinsics 支持已全部提交至 llvm-project。本期基于 P 扩展草案 v0.6，对 LLVM/Clang 进行了 API 覆盖率、正确性和动态指令数测试。

使用 [riscv-p-spec 官方脚本](https://github.com/riscv/riscv-p-spec/tree/b17cc358029412b7ad17e6e65b8efe8caf797903/intrinsic-utils)生成 API 编译测试，RV64 的 991 项全部通过，覆盖 79 项标量 intrinsics、830 项打包 intrinsics 和 82 项类型重解释接口。RV32 排除 20 项 RV64 专用接口后，971 项测试全部通过，两种架构的 API 编译测试通过率均为 100%。

![P 扩展 intrinsic API 编译测试覆盖率，RV64 为 991/991，RV32 为 971/971。](images/biweekly-82/llvm-p-intrinsic-coverage.png)

在 [RVP-Example 示例](https://github.com/pz9115/RVP-Example)中，图像 SAD 通过 82,640 个正确性用例，289 个候选位置的搜索代价均与独立参考实现一致。Q15 DSP 通过 110,597 个正确性用例，点积及 FIR 滤波结果均与独立参考实现一致。

以下对比采用 LLVM 主线 Clang，在允许硬件处理非对齐访存的配置下，使用 QEMU 统计每次内核调用执行的访客指令数。图像 SAD 在 RV32/RV64 的 `-O2`、`-O3`、`-Os` 配置下，相比标量 C 减少约 76%–81% 的动态指令。

![图像 SAD 的 QEMU 动态指令数对比，P intrinsics 在六种架构与优化级别组合下减少约 76%–81% 的指令。](images/biweekly-82/llvm-p-image-sad-instructions.png)

Q15 点积与 FIR 在 `-O3` 下减少约 70%–78% 的动态指令。其中，RV64 点积由 7,173 条降至 1,551 条，FIR 由 15,375 条降至 4,323 条。这些数据衡量指令数降幅，不代表执行周期或实机加速比。

![Q15 点积与 FIR 的 QEMU 动态指令数对比，RV32/RV64 在 -O3 下减少约 70%–78% 的指令。](images/biweekly-82/llvm-p-q15-dsp-instructions.png)

#### 本期合入 PR

- [RISCV] Add Codegen support for ACLIC
  https://github.com/llvm/llvm-project/pull/238325
  新增 ACLIC 快速中断扩展的代码生成支持，支持 `preemptible` 和 `push-pop` 两种中断处理形式。已合并
- [DAG] Use the alignment of actual stored type
  https://github.com/llvm/llvm-project/pull/244632
  修正 `INSERT_VECTOR_ELT` 经栈展开时的对齐计算，按隐式截断后实际存储的类型确定对齐，避免使用原操作数类型造成错误。已合并
- [RISCV] Avoid pairing QCI interrupt hardware-saved registers
  https://github.com/llvm/llvm-project/pull/246249
  在 Zilsd 被调用者保存寄存器合并中，跳过 QCI 中断由硬件保存的寄存器，避免寄存器配对破坏固定栈槽识别并产生冗余保存与恢复。已合并

### V8
1. 本期亮点：
通过将常量装载移位和超范围偏移调整改写为 c.slli/c.lui/c.add 等 2 字节压缩指令，使内置静态库体积从2.57MB降至2.38MB，减少约 0.19 MB（约 7.5%）减少 192,688 字节（约 7.5%）。

2. 本期提交并合入的patch：

（1）[riscv] Fix zero-extension of spilled Word32 values
[RISC-V] 修复溢出 Word32 值的零扩展 [CL8824064](https://chromium-review.googlesource.com/c/8824064)

（2）[riscv] Use FP scratch register for move cycles
[RISC-V] 使用 FP 暂存寄存器处理 move 循环 [CL8835150](https://chromium-review.googlesource.com/c/8835150)

（3）[riscv][wasm] Account for Liftoff frame setup cost in tier-up budget
[RISC-V][Wasm] 在分层优化预算中计入 Liftoff 帧建立开销 [CL8855860](https://chromium-review.googlesource.com/c/8855860)

（4）[riscv][baseline][maglev] Move interrupt budget reduction to function entry
[RISC-V][Baseline][Maglev] 将中断预算扣减移至函数入口 [CL8855802](https://chromium-review.googlesource.com/c/8855802)

（5）[riscv][sandbox][wasm] Decompress tagged parameters
[RISC-V][Sandbox][Wasm] 解压带标签参数 [CL8857151](https://chromium-review.googlesource.com/c/8857151)

（6）[riscv] Compress out-of-range offset adjustments
[RISC-V] 压缩超范围偏移调整 [CL8860319](https://chromium-review.googlesource.com/c/8860319)

（7）[riscv] Compress RV_li constant shifts with c.slli
[RISC-V] 使用 c.slli 压缩 RV_li 常量移位 [CL8863570](https://chromium-review.googlesource.com/c/8863570)

（8）[riscv] Enable Sparkplug Plus on riscv64
[RISC-V] 在 riscv64 上启用 Sparkplug Plus [CL8429483](https://chromium-review.googlesource.com/c/8429483)

（9）[riscv] Save SIMD registers in WasmDebugBreak
[RISC-V] 在 WasmDebugBreak 中保存 SIMD 寄存器 [CL8885603](https://chromium-review.googlesource.com/c/8885603)

（10）[riscv][regexp] Use unsigned stack-limit check in prologue
[RISC-V][Regexp] 在序言中使用无符号栈上限检查 [CL8870115](https://chromium-review.googlesource.com/c/8870115)


3. 本期审阅并合入的patch：

（1）[riscv][maglev] Fix Int32ModulusWithOverflow logic for negative LHS
[RISC-V][Maglev] 修复左操作数为负时 Int32ModulusWithOverflow 的判断逻辑 [CL8689667](https://chromium-review.googlesource.com/c/8689667)

（2）[riscv] Correct code start address offset
[RISC-V] 修正代码起始地址偏移 [CL8772949](https://chromium-review.googlesource.com/c/8772949)

（3）[riscv] Fix instruction scheduler opcode classifications
[RISC-V] 修正指令调度器的操作码分类 [CL8814541](https://chromium-review.googlesource.com/c/8814541)

（4）[riscv] Fix protected pointer load access mode
[RISC-V] 修正受保护指针的加载访问模式 [CL8819832](https://chromium-review.googlesource.com/c/8819832)

（5）[riscv] Emit the Zihintpause hint for pause
[RISC-V] 为 pause 指令发射 Zihintpause 提示 [CL8848554](https://chromium-review.googlesource.com/c/8848554)

### OpenJDK

本期审阅并合入的JDK主线PR链接:

- https://github.com/openjdk/jdk/pull/32746 (8391943: RISC-V: Use Zba add.uw for additions with zero-extended 32-bit values)
- https://github.com/openjdk/jdk/pull/32833 (8392205: RISC-V: Small refactoring for C1 volatile load handling)
- https://github.com/openjdk/jdk/pull/32856 (8392321: RISC-V: Enable Zabha extension)
- https://github.com/openjdk/jdk/pull/32900 (8392467: RISC-V: Enable several extensions in Xuantie vendor at product mode)
- https://github.com/openjdk/jdk/pull/32893 (8389895: RISC-V: Fuse LoadN with DecodeN to eliminate redundant register moves)
- https://github.com/openjdk/jdk/pull/32916 (8392529: Take into account trampoline stub size and its relocations on RISC-V)
- https://github.com/openjdk/jdk/pull/32874 (8392388: RISC-V: Optimize ADC instructions in BigInteger multiplication)
- https://github.com/openjdk/jdk/pull/32974 (8392749: RISC-V: Correct misleading macro parameter names)
- https://github.com/openjdk/jdk/pull/32876 (8392740: RISC-V: Rename MacroAssembler::shadd to shift_left_add with optional scratch register)
- https://github.com/openjdk/jdk/pull/32775 (8392016: RISC-V: Add Zawrs-assisted retry for contended monitor acquisition)
- https://github.com/openjdk/jdk/pull/33008 (8392845: RISC-V: Fix unaligned instruction access in MacroAssembler::is_srli_at)
- https://github.com/openjdk/jdk/pull/33029 (8392927: RISC-V: explicitly narrow unsigned subword types in extract_v)

本阶段围绕 OpenJDK RISC-V 平台的性能优化、指令扩展支持与稳定性提升，推进了 12 项 PR 相关工作：
- 性能方面，利用 Zba 指令优化零扩展整数加法，融合压缩对象指针加载与解码以消除冗余寄存器移动，精简BigInteger 乘法中的进位处理，
  并引入 Zawrs 辅助的竞争锁获取重试，减少进入运行时慢路径的开销；平台支持方面，启用 Zabha 扩展，完善玄铁平台多项指令扩展在 product 模式下的支持；
- 正确性方面，修正调用跳板桩大小及重定位数量估算，为 AOT 代码生成提供准确的空间预算，修复压缩指令场景下的非对齐指令访问，以及
  向量元素提取中无符号窄类型的结果处理；同时重构 C1 volatile 加载逻辑，规范汇编宏参数命名并简化移位加法接口，提升代码可维护性与跨架构实现一致性。

### Go

Go 1.28 特性冻结，本期除bug修复外，特性变更和性能优化类CL均需等到1.28发布

本期提出的主线CL:

- 867801: cmd/compile: optimize float32 copysign on riscv64 | https://go-review.googlesource.com/c/go/+/867801 优化 riscv64 float32 copysign 性能
- 868621: cmd/compile: optimize float min/max by zfa on riscv64 | https://go-review.googlesource.com/c/go/+/868621 优化 riscv64 min/max 函数性能
- 866346: cmd/compile: optimize float32 rounding on riscv64 | https://go-review.googlesource.com/c/go/+/866346 优化 riscv64 float32 取整性能

本期审阅的主线CL:
- 868341: cmd/compile: use Zfa FROUND.D for math rounding intrinsic on riscv64 | https://go-review.googlesource.com/c/go/+/868341 使用 zfa 优化 math float64 取整
- 851245: cmd/internal/obj/riscv: use FLIS/FLID for float constants on rva23u64 | https://go-review.googlesource.com/c/go/+/851245 使用 flis/flid 优化浮点加载
- 769960: hash/crc32: add crc32 assembly support for riscv64 | https://go-review.googlesource.com/c/go/+/769960 优化 riscv64 crc32 性能【合入】
- 862822: math: add assembly func archLog for riscv64 | https://go-review.googlesource.com/c/go/+/862822 优化 riscv64 archLog 性能【合入】


---

## 项目资源入口

获取更多资讯、下载最新工具、查阅硬件适配资料或参与社区共建，欢迎通过以下官方渠道访问：

- RuyiSDK 官网：[ruyisdk.org](https://ruyisdk.org/)
- RISC-V 开发板与操作系统支持矩阵：[matrix.ruyisdk.org](https://matrix.ruyisdk.org/)
- RISC-V 开发板应用示例库：[boards.ruyisdk.org](https://boards.ruyisdk.org/)
- RuyiSDK 技术社区（交流、投稿、问题反馈）：[ruyisdk.cn](https://ruyisdk.cn/)
- 官方工具下载页面：[ruyisdk.org/downloads](https://ruyisdk.org/downloads)
- RuyiSDK 开源组织仓库：[github.com/ruyisdk/](https://github.com/ruyisdk/)
