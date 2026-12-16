# RuyiSDK 双周进展汇报 第 083 期 · 2026 年 12 月 17 日

## 卷首语

>

## 基础开发环境


### 包管理器


### RuyiSDK IDE

### 版本测试及遗留问题

## 社区与内容建设


### packages-index 资源更新


### 开发板支持矩阵


### 开发板示例仓库


### 官网&文档


## 基础组件


### 基础C库

### GCC

### LLVM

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

### Go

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
