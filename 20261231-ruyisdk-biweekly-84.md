# RuyiSDK 双周进展汇报 第 084 期 · 2026 年 12 月 31 日

## 卷首语

各位 RISC-V 开发者与 RuyiSDK 社区伙伴，大家好！

辞旧迎新之际，祝愿大家元旦快乐、万事如意！回望 2026 年，RuyiSDK 一路随 RISC-V 生态稳步前行；在 2026 年的最后一天，我们也很高兴把一份里程碑式的版本交付给大家——**RuyiSDK 2026.12 已于 12 月 31 日正式发布**，欢迎阅读[RuyiSDK 2026.12：面向 RISC-V 开发套件，从工具链到板级调试](https://ruyisdk.cn/t/topic/2989)了解产品全貌，并前往[下载页面](https://ruyisdk.org/downloads)获取最新版本。

包管理器、VS Code 插件、IDE 这些核心工具组件版本号统一升级并对齐至 1.0.0，后续各组件按语义化版本 SemVer 规范独立演进。各组件保留独立版本号，可单独下载与使用。

本期各条线进展如下：

- **社区与内容建设**：软件源补齐历史上提供下载但未以 `source` 包形式收录的源码，并更新 QEMU（基于上游 11.2.0）、GNU/LLVM 工具链及 Bianbu、Armbian、Ubuntu、FreeBSD 等多款板级镜像；开发板支持矩阵更新 CanMV K230、Milk-V Mars、Banana Pi BPI-F3 的中英文测试报告；示例仓库新增 Milk-V Jupiter2 的 tiny-AES-c、HiFive Premier P550 的 ResNet50 与 BF16 GEMM/Zstd 示例，ROS 2 课程已移植至 SpacemiT K3 CoM260 Kit 第 33–35 章。
- **基础 C 库与工具链**：glibc 持续调优 libmvec 向量例程（`hypotf`、`asinf` 在 MUSE-Pi 上分别达标量实现的 5.21 倍和 4.27 倍），并适配 Linux 上游 RVA23 探测接口；newlib 继续优化 gamma 族函数，重提 `strchrnul`、`strstr` v4 补丁。GCC 升级至 16.2.0 并新增 `make check-smoke` 安装后验证；Binutils 新增沁恒青稞 `Xwchc` 支持并修复链接松弛与反汇编问题；RISE-CI 推进补丁回归定位、测试基线与构建故障归并，P 扩展规范明确了 `xsat`/`xcsr` 拟议地址及特权访问控制方案。
- **编译器与运行时**：LLVM 本期 5 项 PR 合入主线，新增 Worlds v0.1 实验性 MC 支持与多项 P 扩展代码生成优化，并上线 `llvm-k3-bench` 真机评测系统（覆盖 2,150 项用例，实测 PR #256802 在 SpacemiT K3 上令 TSVC/LinearDependence-dbl 提速 7.39%）；V8 继续以 RVC 压缩指令，AOT builtin 代码体积下降 4.66%；OpenJDK 围绕 RISC-V 后端推进 10 个 PR，Zvkned AES 加解密提升约 3.4–4.8 倍、C2 冗余 `vsetvli` 消除带来约 40% 微基准吞吐提升；Go 聚焦 1.28 bug 修复与 OGO proposal 更新。

更多细节请见正文。新的一年，期待继续与各位开发者、贡献者一同打磨 RISC-V 开发体验，欢迎通过文末渠道参与社区共建。祝大家元旦快乐，万事如意！

## 基础开发环境

### 包管理器

RuyiSDK 包管理器 已于 2026 年 12 月 26 日发布 [1.0.0](https://github.com/ruyisdk/ruyi/releases/tag/1.0.0) 版本。由于包管理器功能趋于稳定，我们将原计划的 0.56.0 正式版改为了 1.0.0 以表示未来的不兼容变更趋于减少。本次 RuyiSDK 包管理器的更新主要包含了以下内容：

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

以 RuyiSDK IDE 为例，您用 1.0.0 版本的 ruyi 通过 `ruyi install ruyisdk-ide` 成功将其安装后，将可以从桌面环境方便访问它了。在 GNOME 桌面环境下的展示效果如：

![GNOME 启动器中的 RuyiSDK IDE](images/biweekly-83/ruyisdk-ide-in-desktop-launcher-menu.webp)

RuyiSDK 团队仍在常态化维护 RuyiSDK 软件源。如您已有 RuyiSDK 包管理器了，您可通过 `ruyi update` 获取近两周的更新：我们保证这些内容兼容 RuyiSDK 包管理器的近 3 个正式版本。

欢迎试用或来上游围观；您的需求是我们迭代开发的目标和动力。

### RuyiSDK IDE

VS Code 插件于 12 月 28 日发布了 [1.0.0](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases/tag/1.0.0) 正式版，在 0.1.9-beta.1 的基础上，主要更新包括：

(1) 功能改进

- 支持添加仅本地使用的软件仓库，在输入仓库 URL 时直接按回车即可。[PR #315](https://github.com/ruyisdk/ruyisdk-vscode-extension/pull/315)

(2) 问题修复

- 修复 Ruyi 0.54 和 0.55 下软件包下载进度无法正常显示的问题，根据包管理器版本选择相应的进度解析方式。[PR #306](https://github.com/ruyisdk/ruyisdk-vscode-extension/pull/306)
- 修复用户主动取消软件包安装时误报安装失败的问题，并在安装操作结束后刷新软件包列表。[PR #316](https://github.com/ruyisdk/ruyisdk-vscode-extension/pull/316)

RuyiSDK IDE 于近日发布了 [1.0.0](https://github.com/ruyisdk/ruyisdk-ide/releases/tag/1.0.0) 版本，包含以下内容：

(1) 功能改进 [PR #1](https://github.com/ruyisdk/ruyisdk-ide/pull/1) 具体包含：

- 解决打包的内置插件的语言问题，避免 VSCode 插件始终显示为英语。
- 引入 clangd 语言服务器，为用户提供正确的语法高亮和引用跳转等功能。
- 引入 Open Remote - SSH 插件，为用户提供类似在 VSCode 上的远程开发体验。
- 限制版本号为正式版(vN.N.N)与测试版(vN.N.N-beta.N)。
- 优化发布信息，添加与上一个正式版本的对比链接。

(2) 文档 [PR #676](https://github.com/ruyisdk/ruyisdk-website/pull/676)  [PR #160](https://github.com/ruyisdk/docs/pull/160)
- 添加以香蕉派 BPI-SM10 为例的基础 C++ 开发、调试流程，包含截图和配置文件样例。
- 更新了 Eclipse IDE 文档中过时的信息。

### 版本测试及遗留问题
- Ruyi 包管理器 0.56.0-beta.20261217 版本经测试符合出口标准，准予发版。[测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/tree/master/20261218)
- RuyiSDK VSCode 插件 0.1.9-beta.1 版本经测试符合出口标准，准予发版。 [测试报告](https://github.com/ruyisdk-test/ruyisdk-vscode-extension-test/tree/v0.1.9)
- RuyiSDK IDE 1.0.0-beta.1 版本经测试符合出口标准，准予发版。[测试报告](https://github.com/ruyisdk-test/ruyisdk-ruyisdk-ide-test/tree/v1.0.0-beta.1)

## 社区与内容建设

### packages-index 资源更新

本次 RuyiSDK 软件源的更新主要包含了以下内容：

* 新增软件包：
  * 新增打包了历史上 RuyiSDK 在软件源提供了下载，但未以 `source` 包形式提供的各种软件。
* 更新软件包：
  * `board-image/*oerv-sipeed-lpi4a-*`: 更新到了 0.2509.0。
  * `board-image/armbian-spacemit-musepipro-minimal`: 更新到了 27.2.0-trunk.3，移除了 26.11.0-trunk.154。
  * `board-image/armbian-{orangepi-rv2,starfive-visionfive2}-minimal`: 更新到了 26.11.0-trunk.181，移除了 26.11.0-trunk.120。
  * `board-image/bianbu-*-k3-*`: 更新到了 4.0.9。
  * `board-image/buildroot-sdk-milkv-duo256m`: 修正了 1.1.2 的文件大小。
  * `board-image/buildroot-sdk-milkv-{duo,duo256m,duos-sd}`: 更新到了 2.0.2。
  * `board-image/buildroot-sdk-sipeed-licheervnano`: 更新到了 0.20261228.0。
  * `board-image/freebsd-riscv64-mini-live`: 更新到了 15.2。
  * `board-image/openwrt-sifive-unmatched`: 更新到了 25.12.7。
  * `board-image/uboot-revyos-sipeed-lcon4a-*`: 修正了 0.20250729.0 的文件大小与校验和。
  * `board-image/ubuntu-server-riscv64-sifive-unmatched`: 更新到了 24.04.5，并补充了 24.04.4、20.04.5 版本。
  * `editor/ruyisdk-ide`: 修复镜像 URL 声明，避免一个 HTTP 404 错误。
  * `emulator/qemu-system-riscv-upstream`、`emulator/qemu-user-riscv-upstream`: 更新到了 11.2.0-ruyi.20261216，基于上游 QEMU 11.2.0。
  * `toolchain/gnu-ruyisdk`: 更新到了 0.20261229.0。
  * `toolchain/llvm-ruyisdk`: 更新到了 23.1.9-ruyi.20261228。
  * `toolchain/gnu-upstream`: 更新到了 0.20261231.0。
  * `toolchain/llvm-upstream`: 更新到了 23.1.8-ruyi.20261215。
* 其他：
  * 修复了软件源内部插件在主干开发版本 Ruyi 中暴露出的 Starlark 兼容性问题。
  * 移除了已经不再必要的字符串翻译兼容模块。

您也可以亲自参与
RuyiSDK 软件的打包与分发工作：目前您可以直接在 GitHub 上查看、修改我们的[部分打包脚本](https://github.com/ruyisdk/ruyici)与[软件源仓库](https://github.com/ruyisdk/packages-index)。今后，按照本年度的开发计划，我们也将支持有权的第三方贡献者通过程序化的方式上传软件包、系统镜像等分发文件，以便利打包工作。

### 开发板支持矩阵

- 更新 CanMV K230 的 Debian trixie/sid、Ubuntu 24.04 LTS、NuttX 13.1.1 中英文测试报告，新增 Buildroot 2025.02.1 中英文测试报告。[PR #419](https://github.com/ruyisdk/support-matrix/pull/419)、[PR #421](https://github.com/ruyisdk/support-matrix/pull/421)
- 补全 Milk-V Mars 的 Debian 13.1 测试报告元数据。[PR #420](https://github.com/ruyisdk/support-matrix/pull/420)
- 更新 Banana Pi BPI-F3 的 OpenWrt SNAPSHOT 中英文测试报告，新增 Fedora 42 Workstation（GNOME）和 Fedora 41 Xfce 中英文测试报告。[PR #422](https://github.com/ruyisdk/support-matrix/pull/422)

### 开发板示例仓库

- 新增 Milk-V Jupiter2 的 tiny-AES-c 加解密中文示例。[PR #64](https://github.com/ruyisdk/board-docs/pull/64)
- 为 HiFive Premier P550 补充 ResNet50 CPU 推理示例的源码和构建文件，并提交 BF16 GEMM 测试向量验证、Zstd 压缩与解压中文示例。[PR #62](https://github.com/ruyisdk/board-docs/pull/62)、[PR #65](https://github.com/ruyisdk/board-docs/pull/65)
- 将 ROS 2 课程第 33 至 35 章移植到 SpacemiT K3 CoM260 Kit，并在开发板文档网站展示课程内容，涵盖视觉大模型应用、视觉抓取和综合实训。[课程移植](https://github.com/DuoQilai/ROS2_RISCV/compare/28eac13fbd55713aaeed2fd0aef673b1272fc8f7...956333f687630c7075daeeb736a17aa5a0d82966)、[前端更新](https://github.com/DuoQilai/board-docs-frontend/commit/8a433f514da78a612238d109353f6c16c70b4e57)
- 在开发板文档网站为 CoM260 Kit 的 ROS 2 第 23 章分别提供建图和导航实验入口，并修复课程视频无法拖动进度条的问题。[PR #22](https://github.com/DuoQilai/board-docs-frontend/pull/22)、[PR #23](https://github.com/DuoQilai/board-docs-frontend/pull/23)

### 官网&文档

- 更新了 RuyiSDK 2026.12 产品介绍与[下载页面](https://ruyisdk.org/downloads/)，欢迎大家下载试用 RuyiSDK 产品。
- [RuyiSDK 2026.12：面向 RISC-V 开发套件，从工具链到板级调试](https://ruyisdk.cn/t/topic/2989)

## 基础组件

### 基础C库

- glibc:
  - 优化了 `tanpif`、`sinhf`、`sqrt`、`hypotf` 等向量例程；`hypotf` 在 MUSE-Pi 上的实测性能达到标量实现的 5.21 倍。
  - 优化了 `atan2pi`、`asinf`，其中 `asinf` 在 MUSE-Pi 上的实测性能达到标量实现的 4.27 倍。
  - 适配了 Linux 上游 RVA23 探测接口变更，更新了 hwcaps-subdir 的探测逻辑。
- newlib:
  - 继续优化 gamma 族函数，在 MUSE-Pi 上绝大部分函数的加速比超过 1；在数组元素数较大的前提下，向量接口已普遍优于标量接口。
  - 将此前因性能问题未合入的 `strchrnul`、`strstr` 补丁修订至 v4 并重新提交上游，在 A210 和 MUSE-Pi 的 glibc benchtests 测试中，两者性能均较 v3 有所提升。两项补丁当前仍在评审中。

### GCC

- **GCC 版本升级**　工具链更新至 GCC 16.2.0 — [升级](https://github.com/riscv-collab/riscv-gnu-toolchain/pull/1894) · [构建调整](https://github.com/riscv-collab/riscv-gnu-toolchain/pull/1918)
- **Profile 支持合入**　`--with-arch` 支持 `rva23u64_zacas` 等组合 — [PR #1869](https://github.com/riscv-collab/riscv-gnu-toolchain/pull/1869)

- **安装后验证**　引入 `make check-smoke` 编译运行 C/C++ 小程序，补齐 musl、uClibc 和 picolibc 的安装后测试 — [PR #1920](https://github.com/riscv-collab/riscv-gnu-toolchain/pull/1920)

- **构建系统评审**　反馈新版 Python 脚本的两处行为变化，空架构参数会回退到 `rv64gc`，`--with-abi=default` 不再自动推导 — [评审意见](https://github.com/riscv-collab/riscv-gnu-toolchain/pull/1921#issuecomment-8240853707)

- **GCC 16 分支验证**　用 16.2.0 加回移补丁复测 `vsm3me.vv`，m1、m4 在默认优化和 `-O2` 下均通过 Spike 验证 — [复测记录](https://github.com/riscv-collab/riscv-gnu-toolchain/issues/1872#issuecomment-8153824649)

- **Fortran 回归验证**　复现 RISE-CI 报告的间歇性失败，确认上游补丁能正确传递数组维数和元素大小，并向社区反馈 — [CI #452](https://github.com/riseproject-dev/gcc-postcommit-ci/issues/452) · [上游](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg431899.html)

### Binutils

- **指令扩展支持**　部分沁恒青稞处理器新增 `Xwchc` 汇编与反汇编支持，`Xsmtvdotii` 恢复对 `Zve32x` 的隐式依赖 — [Xwchc](https://github.com/gnutools/binutils-gdb/commit/80842d0cf7b2812ca9ace24873b416e6dde50524) · [依赖修复](https://github.com/gnutools/binutils-gdb/commit/4dd7019f8af38da64c4be92853ed9e39c00c1b8d)
- **链接与反汇编**　修复链接松弛处理绝对符号时的崩溃，避免反汇编器将 XCVsimd 保留编码识别为合法指令 — [链接器](https://github.com/gnutools/binutils-gdb/commit/4b7ac6d0e0488a18076acf0e91e007fa6e70287c) · [反汇编](https://github.com/gnutools/binutils-gdb/commit/d30eb833978f225011775d4d818268da11a1490d)

### RISE-CI 与生态建设

- **补丁回归定位**　逐个对比补丁叠加前后的测试结果，区分新增失败与已有失败，并向 Patchwork 回传整组结论 — [提交前 CI #925](https://github.com/riseproject-dev/gcc-precommit-ci/pull/925) · [工具链 CI #9](https://github.com/riseproject-dev/riscv-gnu-toolchain-ci/pull/9)
- **测试基线**　仅选取构建和测试对比均成功完成的主线任务作为基线，按运行编号取回对应测试产物 — [基线筛选](https://github.com/riseproject-dev/gcc-postcommit-ci/pull/460) · [产物配对](https://github.com/riseproject-dev/gcc-precommit-ci/pull/873)
- **构建故障归并**　将 5 个 Linux 构建中出现的同一编译器崩溃归为一项，保留各自日志并关联 GCC 问题单 — [实现](https://github.com/riseproject-dev/gcc-postcommit-ci/pull/469) · [实际报告 #472](https://github.com/riseproject-dev/gcc-postcommit-ci/issues/472)
- **P 扩展规范**　在规范草案中明确 `xsat`、`xcsr` 拟议地址及 `Zicsr` 依赖，另提交特权级访问控制方案 — [地址](https://github.com/riscv/riscv-p-spec/pull/398) · [依赖](https://github.com/riscv/riscv-p-spec/pull/399) · [访问控制](https://github.com/riscv/riscv-isa-manual/pull/3686)

### LLVM

本期 LLVM 进展包括 5 项已合并 PR 和 3 项 review 中的 PR。

#### 通用优化与 RISC-V 扩展支持

- [LoopPeel] Fix estimated trip count updates when peeling a loop multiple times
  https://github.com/llvm/llvm-project/pull/257177
  修正多次循环剥离时的估计迭代次数更新，仅扣除本次剥离的迭代次数并将结果下限限制为零，避免重复扣除历史剥离次数。已合并
- [RISCV] Experimentally support worlds extensions
  https://github.com/llvm/llvm-project/pull/254427
  新增 Worlds v0.1 草案的实验性 MC 支持，涵盖 `Smwid`、`Smlwid`、`Smlwidlist`、`Smwiddeleg` 和 `Sswid` 扩展，补充特性依赖及相关 CSR 的汇编、反汇编支持。已合并

#### P 扩展代码生成

- [RISCV][P-ext] Select PSABS for umin(X, ssubsat(0, X))
  https://github.com/llvm/llvm-project/pull/255110
  当饱和取负结果仅有一个使用者时，将 `umin(X, ssubsat(0, X))` 合并为单条饱和绝对值指令 `PSABS`，替代 `PSSUB` 与 `PMINU` 的组合。已合并
- [RISCV][P-ext] Remove unnecessary shift amout masks
  https://github.com/llvm/llvm-project/pull/255676
  利用相关 P 扩展移位指令仅读取 `rs2[7:0]` 的语义，移除不影响低 8 位的冗余移位量掩码，减少生成的指令。已合并
- [RISCV][P-ext] Fold packed shifts with out-of-range constant shift amounts
  https://github.com/llvm/llvm-project/pull/256928
  对 `PSLL`、`PSRL`、`PSRA` 按规范取常量移位量的低 5 位，将超出元素位宽的逻辑移位折叠为零，并将算术右移量限制为元素位宽减一，以便选择立即数形式。已合并
- [RISCV][P-ext] Select predsum for vecreduce_add
  https://github.com/llvm/llvm-project/pull/256219
  为向量加法规约选择 `predsum`，将归约结果的后续加法并入累加器操作数，并完善 RV64 上 `v4i8`、`v2i16` 零扩宽的匹配，使其选择 `PACK` 或 `PPAIREO.W`。正在 review

#### llvm-k3-bench 真机评测与 RVV 优化

`llvm-k3-bench` 真机评测系统支持通过 PR、分支或 commit SHA 发起评测，在 SpacemiT K3 上原生构建基线与待测 Clang。系统覆盖 2,150 项 llvm-test-suite 用例，通过 ELF 差分筛选代码实际变化的程序进行计时，并结合周期、动态指令数及 `.text` 体积进行统计检验和可视化诊断。

- [RISCV] Fold insert_vector_elt of slide-by-1 shuffle into v(f)slide1{up,down}
  https://github.com/llvm/llvm-project/pull/256802
  将定长向量的单元素滑动重排与首尾位置的标量插入合并，选择单条 `vslide1up/down` 或 `vfslide1up/down` 指令，精简 RVV 代码生成。正在 review

以 PR #256802 为验证实例，在 SpacemiT K3（X100）上使用 `-O3 -march=rva23u64` 运行 llvm-test-suite，`TSVC/LinearDependence-dbl` 和 `TSVC/LinearDependence-flt` 的性能分别提升 7.39% 和 3.95%，动态指令数分别减少 6.61% 和 8.64%。

![k3bench 在 K3-12 实机 generic/rvv 配置下对 PR #256802 的诊断结果，上图为运行性能变化，下图为动态指令数变化。](images/biweekly-84/llvm-k3-bench-pr256802-diagnostics.png)

*图：PR #256802 的 K3 实机评测结果。蓝色表示提速或指令数减少，灰色表示噪声范围内的变化。*

#### Clang 正确性修复

- [Clang][Sema] Consider array_filler in Sema::canThrow()
  https://github.com/llvm/llvm-project/pull/253598
  将补齐数组尾部未显式初始化元素的 `array_filler` 表达式纳入异常分析，修正 `noexcept`、`__is_nothrow_constructible`、C++20 复合 `noexcept` 要求及隐式异常规格的判定。正在 review

### V8
本期亮点：
继续基于RVC指令集优化代码生成，AOT builtin code size从 2375152 字节降低到 2264472 字节，减少了110680 字节，降幅达到 4.66%。

本期提交并合入的patch：
1. **[riscv] Compress c.srai/c.srli for the full RV64 shamt range**
   [RISC-V] 在 RV64 全部移位量范围上对 c.srai / c.srli 做压缩优化 [CL9055684](https://chromium-review.googlesource.com/c/9055684)
2. **[riscv] Compress commutative ALU ops when rd matches either source**
   [RISC-V] 目标寄存器与任意源寄存器相同时，压缩可交换 ALU 运算 [CL9055304](https://chromium-review.googlesource.com/c/9055304)
3. **[riscv] Skip redundant sext.w in Tst32 for non-negative immediate masks**
   [RISC-V] 掩码为非负立即数时，在 Tst32 中省略冗余 sext.w [CL9035345](https://chromium-review.googlesource.com/c/9035345)
4. **[riscv] Compress plain register jumps and returns to c.jr**
   [RISC-V] 将普通寄存器跳转与返回指令压缩为 c.jr [CL8977366](https://chromium-review.googlesource.com/c/8977366)
5. **[riscv][wasmfx] Pass effect handler slice to resume_wasmfx_stack**
   [RISC-V][WasmFX] 将效果处理器切片传递给 resume_wasmfx_stack [CL8999082](https://chromium-review.googlesource.com/c/8999082)

本期审阅并合入的patch：
1. **[riscv][sim] Move memory-check failure paths out of line**
   [RISC-V][模拟器] 将内存检查失败分支改为离线处理 [CL8971627](https://chromium-review.googlesource.com/c/8971627)
2. **[riscv][sim] Inline the instruction decoders into the dispatch loop**
   [RISC-V][模拟器] 将指令解码器内联到分发循环 [CL8971372](https://chromium-review.googlesource.com/c/8971372)
3. **[riscv] Decompress tagged values with add.uw**
   [RISC-V] 使用 add.uw 解压缩标记值 [CL8975564](https://chromium-review.googlesource.com/c/8975564)
4. **[riscv][turbofan] Load only the upper half of an untagged Smi field**
   [RISC-V][Turbofan] 无标记 Smi 字段仅加载高半部分 [CL8994918](https://chromium-review.googlesource.com/c/8994918)
5. **[riscv] Emit the false-label jump after 32-bit overflow branches**
   [RISC-V] 在 32 位溢出分支后生成假标签跳转 [CL9021371](https://chromium-review.googlesource.com/c/9021371)
6. **[riscv][turbofan] Fold zero extensions into add.uw and sh[123]add.uw**
   [RISC-V][Turbofan] 将零扩展合并进 add.uw 与 sh[123]add.uw [CL8978887](https://chromium-review.googlesource.com/c/8978887)
7. **[riscv][sim] Read the zero register without a special case**
   [RISC-V][模拟器] 读取零寄存器，不再单独特殊判断 [CL9006307](https://chromium-review.googlesource.com/c/9006307)
8. **[riscv][turbofan] Branch on a 64-bit compare with zero without a li**
   [RISC-V][Turbofan] 64 位与零比较分支，省去 li 指令 [CL9000286](https://chromium-review.googlesource.com/c/9000286)
9. **[riscv][sim] Test for invalid FP operations only on a NaN result**
   [RISC-V][模拟器] 仅在结果为 NaN 时校验非法浮点操作 [CL9013635](https://chromium-review.googlesource.com/c/9013635)
10. **[riscv][sim] Tell the compiler that the fast loop does not trace**
    [RISC-V][模拟器] 告知编译器快速循环不做 trace 追踪 [CL9048512](https://chromium-review.googlesource.com/c/9048512)
11. **[riscv][turbofan] Elide sign extensions of sign-extended values**
    [RISC-V][Turbofan] 对已经符号扩展的值省略重复符号扩展 [CL8974829](https://chromium-review.googlesource.com/c/8974829)
12. **[riscv][sim] Test the instruction size once per instruction**
    [RISC-V][模拟器] 每条指令只做一次指令长度判断 [CL9048511](https://chromium-review.googlesource.com/c/9048511)
13. **[riscv][sim] Dispatch 32-bit instructions on their major opcode**
    [RISC-V][模拟器] 依据主操作码分发 32 位指令 [CL9050904](https://chromium-review.googlesource.com/c/9050904)
14. **[riscv][sim] Reset vill_ignore only for vector instructions**
    [RISC-V][模拟器] 仅在向量指令时重置 vill_ignore [CL9050902](https://chromium-review.googlesource.com/c/9050902)
15. **[riscv][sim] Compute the address of a store once**
    [RISC-V][模拟器] 存储地址只计算一次 [CL9043954](https://chromium-review.googlesource.com/c/9043954)
16. **[maglev] Inline Math.clz32**
    [Maglev] 内联 Math.clz32 [CL6469911](https://chromium-review.googlesource.com/c/6469911)


### OpenJDK

本期主要围绕 **OpenJDK RISC-V 后端**开展代码评审、技术讨论与验证支持，覆盖模板解释器、C1/C2 编译器、RVV 向量化、加密指令、原子操作及运行时内存管理等方向，共参与 10 个 PR 的推进工作。

1. 完善浮点转换与加密运算支持

- 推进模板解释器和 C1 对 `Float.float16ToFloat`、`Float.floatToFloat16` 的内联支持，补充 Zfh/Zfhmin 能力检查，并处理非规格化参数及 NaN、无穷值转换的正确性问题。[#32968](https://github.com/openjdk/jdk/pull/32968)
- 推进基于 Zvkned 的 AES ECB 加解密 stubs，实现随向量长度扩展的批量处理、轮密钥复用及 AES-128/192/256 统一支持。PR 中的硬件测试显示，不同数据规模下加解密性能提升约 **3.4～4.8 倍**。[#32472](https://github.com/openjdk/jdk/pull/32472)

2. 优化编译器代码生成与原子操作性能

- 将 compare-to-int 改为无分支实现，减少分支预测失败开销，并简化目标寄存器与源寄存器重名时的处理。[#31960](https://github.com/openjdk/jdk/pull/31960)
- 优化 LR/SC 实现的 CAS，利用 `sc.rl` 已有的内存序语义消除冗余前置内存屏障，在保证 RVWMO 内存序要求的前提下精简指令序列。[#33296](https://github.com/openjdk/jdk/pull/33296)
- 推进 C2 冗余 `vsetvli/vsetivli` 消除优化，在寄存器分配后跟踪 SEW/VL 配置，支持基本块内及单前驱跨块复用，并对调用、安全点、GC 屏障和控制流汇合等场景进行保守失效处理；相关微基准吞吐量提升约 **40%**。[#33206](https://github.com/openjdk/jdk/pull/33206)

3. 提升平台兼容性与运行时正确性

- 放宽 SV57 环境下的 `satp` 模式检查，解决部分 Linux 环境中 JVM 初始化阶段误报“不支持 satp 模式”的问题，扩展 RISC-V 平台适配能力。[#32001](https://github.com/openjdk/jdk/pull/32001)
- 修正 RISC-V 和 s390x 压缩类指针空间预留逻辑，避免启用压缩对象头时错误地按 4MiB 而非 4GiB 范围尝试预留地址空间。[#32954](https://github.com/openjdk/jdk/pull/32954)

4. 修复 RVV 与 C2 相关问题

- 修复 `Replicate/MaskAll` 节点被多个使用者共享时，因重复克隆和匹配触发 C2 断言的问题，通过检查使用者兼容性决定克隆或保留共享节点，提升向量化编译稳定性。[#32000](https://github.com/openjdk/jdk/pull/32000)
- 修正 `replicate_imm5` 将向量的字节数误传为元素个数的问题，确保 `vsetvli_helper` 使用正确的 AVL/VL 配置。[#33219](https://github.com/openjdk/jdk/pull/33219)

5. 完善测试适配与质量保障

- 修正启用 Zalasr 时 `TestImplicitNullChecks` 的 IR 检查规则，区分间接寻址下无法进行隐式空指针检查的场景，同时保留禁用 Zalasr 时的测试覆盖，不改变运行时空指针检查行为。[#33205](https://github.com/openjdk/jdk/pull/33205)
- 相关改动覆盖 tier1～tier3、Vector API、Float16、AES、jcstress 及 JMH 微基准测试，并涉及 QEMU、K3、SG2044 和不同 VLEN 配置，兼顾功能正确性、性能收益和硬件适配。

整体来看，本月工作兼顾了**新功能建设、性能优化、缺陷修复和平台适配**，进一步完善了 OpenJDK RISC-V 后端的编译与运行时能力。

### Go

围绕 Go 1.28 修复bug，更新 OGO 的 proposal

- 877461: runtime: fix riscv64 stack alignment for C calls | https://go-review.googlesource.com/c/go/+/877461 修复 C 调用的栈对齐问题
- 849965: cmd/internal/obj/riscv: reject a masked instruction writing over v0 | https://go-review.googlesource.com/c/go/+/849965 拒绝RVV mask类型指令写入 v0
- 877941: cmd/compile: fix the riscv64 compressed register mask | https://go-review.googlesource.com/c/go/+/877941 修复错误的 riscv64 压缩指令的寄存器分配mask
- 878071: cmd/internal/objabi,cmd/link: support riscv64 absolute relocation | https://go-review.googlesource.com/c/go/+/878071 支持 riscv64 绝对地址的重定位
- 878072: cmd/internal/objabi,cmd/link: support TLS relocation for riscv64 | https://go-review.googlesource.com/c/go/+/878072  支持 riscv64 的 TLS 重定位
- proposal: all: support RISC-V optimization guidance options in GORISCV64 | https://github.com/golang/go/issues/81935 更新 OGO proposal

---

## 项目资源入口

获取更多资讯、下载最新工具、查阅硬件适配资料或参与社区共建，欢迎通过以下官方渠道访问：

- RuyiSDK 官网：[ruyisdk.org](https://ruyisdk.org/)
- RISC-V 开发板与操作系统支持矩阵：[matrix.ruyisdk.org](https://matrix.ruyisdk.org/)
- RISC-V 开发板应用示例库：[boards.ruyisdk.org](https://boards.ruyisdk.org/)
- RuyiSDK 技术社区（交流、投稿、问题反馈）：[ruyisdk.cn](https://ruyisdk.cn/)
- 官方工具下载页面：[ruyisdk.org/downloads](https://ruyisdk.org/downloads)
- RuyiSDK 开源组织仓库：[github.com/ruyisdk/](https://github.com/ruyisdk/)
