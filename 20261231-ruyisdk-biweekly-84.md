# RuyiSDK 双周进展汇报 第 084 期 · 2026 年 12 月 31 日

## 卷首语

>

## 基础开发环境


### 包管理器


### RuyiSDK IDE

### 版本测试及遗留问题

## 社区与内容建设


### packages-index 资源更新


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

### LLVM

### V8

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

### QEMU

## 社区动态


---

## 项目资源入口

获取更多资讯、下载最新工具、查阅硬件适配资料或参与社区共建，欢迎通过以下官方渠道访问：

- RuyiSDK 官网：[ruyisdk.org](https://ruyisdk.org/)
- RISC-V 开发板与操作系统支持矩阵：[matrix.ruyisdk.org](https://matrix.ruyisdk.org/)
- RISC-V 开发板应用示例库：[boards.ruyisdk.org](https://boards.ruyisdk.org/)
- RuyiSDK 技术社区（交流、投稿、问题反馈）：[ruyisdk.cn](https://ruyisdk.cn/)
- 官方工具下载页面：[ruyisdk.org/downloads](https://ruyisdk.org/downloads)
- RuyiSDK 开源组织仓库：[github.com/ruyisdk/](https://github.com/ruyisdk/)
