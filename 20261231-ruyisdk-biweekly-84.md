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


### 开发板示例仓库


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
