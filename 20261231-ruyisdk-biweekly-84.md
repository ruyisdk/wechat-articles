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

### QEMU

---

## 项目资源入口

获取更多资讯、下载最新工具、查阅硬件适配资料或参与社区共建，欢迎通过以下官方渠道访问：

- RuyiSDK 官网：[ruyisdk.org](https://ruyisdk.org/)
- RISC-V 开发板与操作系统支持矩阵：[matrix.ruyisdk.org](https://matrix.ruyisdk.org/)
- RISC-V 开发板应用示例库：[boards.ruyisdk.org](https://boards.ruyisdk.org/)
- RuyiSDK 技术社区（交流、投稿、问题反馈）：[ruyisdk.cn](https://ruyisdk.cn/)
- 官方工具下载页面：[ruyisdk.org/downloads](https://ruyisdk.org/downloads)
- RuyiSDK 开源组织仓库：[github.com/ruyisdk/](https://github.com/ruyisdk/)
