---
title: 编译器与程序翻译
description: 从编译流水线和 IR，走向 JIT、AOT、binary lifting、shader 重编译与张量编译。
order: 30
---

# 编译器与程序翻译

传统编译器把源语言降低到目标 ISA；模拟器和静态重编译器面对的输入却常常已经是机器码；张量编译器还要把算子语义映射到特定硬件的存储、并行和同步结构。它们都会经历“恢复或接收语义、转换表示、优化、生成目标代码”，但输入契约和允许的变换不同。

```mermaid
flowchart TB
    S[源代码] --> FE[语言前端]
    FE --> IR[编译器 IR]
    G[Guest 机器码] --> D[解码与控制流恢复]
    D --> LIR[提升后的 IR / C]
    T[Tensor DSL] --> TIR[张量 IR]
    IR --> O[优化与 Lowering]
    LIR --> O
    TIR --> O
    O --> B[目标后端]
    B --> H[Host 机器码或硬件 Kernel]
    SH[Guest Shader] --> SIR[Shader IR]
    SIR --> SPV[SPIR-V / Host Shader]
```

## 阅读顺序

| 顺序 | 笔记 | 要建立的认识 |
| --- | --- | --- |
| 1 | [JIT 与 AOT：翻译时机的选择](./jit-and-aot.md) | 为什么 Lichii 在运行时翻译，而 Hookshot 在构建时翻译 |
| 2 | [从 ARM64 机器码恢复程序：Binary Lifting](./binary-lifting.md) | 怎样恢复指令语义、控制流、函数、跳转表与运行时状态 |
| 3 | [中间表示为何是翻译系统的核心](./intermediate-representation.md) | IR 如何隔离 guest 前端、优化与 host 后端 |
| 4 | [从 Clang 到链接器：编译流水线](./compilation-pipeline.md) | Clang、LLVM、汇编器、对象文件和链接器怎样协作 |
| 5 | [Shader Recompiler：从 GPU ISA 到 SPIR-V](./shader-recompilation.md) | Guest GPU 语义怎样经 Shader IR 与 SPIR-V 交给 Vulkan 驱动 |
| 6 | [张量编译器](./tensor-compilers.md) | Tensor DSL、TIR 和模型图编译器的职责边界 |
| 7 | [Lowering 与硬件代码生成](./lowering-and-codegen.md) | Layout、流水、内存、同步与硬件 codegen 怎样组成 pass 链 |

## 四种容易混淆的路径

| 路径 | 输入 | 翻译发生时机 | 主要难点 |
| --- | --- | --- | --- |
| 普通 AOT 编译 | 源代码 | 构建期 | 保留语言语义并面向目标机优化 |
| JIT / 动态二进制翻译 | IR、字节码或 guest 机器码 | 运行期 | 启动成本、缓存、间接跳转、自修改代码与精确状态 |
| 静态二进制提升 | guest 可执行文件 | 构建期 | 函数边界、控制流、重定位、动态行为和系统接口 |
| 张量编译 | Tensor DSL / TIR | 构建期或 JIT | shape、layout、并行层级、存储空间、同步和硬件映射 |

“先转成 C”不会自动解决二进制提升问题：生成的 C 只是中间载体，guest 寄存器、内存和控制流语义仍须显式保存。JIT 也不天然比 AOT 更快；它用运行时信息换取额外编译和缓存成本。张量编译器虽然同样使用 IR 和 lowering，却不能脱离算子数学、数据布局及目标 NPU/GPU 的资源约束。

AI Infra 的[模型导出、异构推理与性能测量](../../ai-infra/模型导出、异构推理与性能测量.md)面对计算图与运行时；[Tensor Kernel 工程](../../ai-infra/kernel-engineering/)把单个算子的 tile、layout 和数据流落实到硬件。这里则关注表示转换和代码生成本身，三者通过链接衔接而不重复讲解。

## 主要资料入口

- [LLVM Language Reference](https://llvm.org/docs/LangRef.html)
- [LLVM Code Generator](https://llvm.org/docs/CodeGenerator.html)
- [TVM TensorIR](https://tvm.apache.org/docs/deep_dive/tensor_ir/)
- [SPIR-V Specification](https://registry.khronos.org/SPIR-V/)
