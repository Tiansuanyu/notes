---
title: Nintendo Switch 1 BootROM 漏洞案例
description: 以 Fusée Gelée 与 ShofEL2 为例，分析 USB RCM 长度错误怎样破坏 Tegra X1 的启动信任链。
order: 100
---

# Nintendo Switch 1 BootROM 漏洞案例

2018 年公开的 Fusée Gelée 与 ShofEL2 利用了 NVIDIA Tegra X1（T210）BootROM 的同一类 USB Recovery Mode（RCM）缺陷。这个案例最值得研究的不是某个利用步骤，而是一个系统问题：**为什么一个响应长度处理错误，能够越过数字签名，最终动摇整条启动信任链？**

本文只讨论公开披露的漏洞机理和开源 Linux 启动链，不提供实机操作、载荷、密钥或受保护固件的获取方法。内存安全的一般定义见[内存安全](./memory-safety.md)，启动信任链见[Secure Boot](./secure-boot.md)。

## 1. 先分清芯片、处理器与启动阶段

Tegra X1 是一颗 **SoC（System on Chip）**，不是“一个 GPU”。与本案例直接相关的计算域至少有：

- **BPMP（Boot and Power Management Processor）**：T210 上的 ARM7 处理器，复位后执行 BootROM，负责早期启动和电源管理；漏洞首先在这里取得控制权。
- **CCPLEX（CPU Complex）**：包含 Cortex-A57 应用处理器，承担后续 bootloader、固件和操作系统工作。
- **BootROM**：固化在芯片中的早期代码，选择正常启动或 RCM，并验证正常路径的下一阶段镜像。它既是根信任的实现者，也是最早的输入解析器。
- **Bootloader / firmware**：BootROM 之后的多个软件阶段。bootloader 是职责类别，不等同于 BootROM。
- **Horizon OS**：Nintendo 的系统软件，位于正常启动链的后段；本漏洞发生在它运行之前，并不是 Horizon 内核漏洞。

```mermaid
flowchart TB
    Reset["SoC 复位"] --> BPMP["BPMP：ARM7 执行 BootROM"]
    BPMP --> Choice{"启动来源与策略"}
    Choice -->|"正常路径"| Verify["验证下一阶段启动镜像"]
    Verify --> Boot["后续 bootloader / firmware"]
    Boot --> CCPLEX["启动 CCPLEX：Cortex-A57"]
    CCPLEX --> Horizon["Horizon OS 或其他系统软件"]
    Choice -->|"恢复路径"| RCM["USB RCM：接收并验证恢复命令"]
    RCM --> Verify
```

一个容易混淆的边界是异常级别：BPMP 的 ARM7 执行环境不能套用 Cortex-A57 的 ARMv8-A EL0–EL3 模型。EL3、TrustZone 固件和 EL2 的讨论，是后续启动 CCPLEX 后的 ARMv8-A 执行环境；它们不是描述漏洞发生时 BPMP 所处的“权限级别”。

## 2. Fusée Gelée、ShofEL2 与影响范围

[Fusée Gelée 披露](https://switch.hacks.guide/fusee_gelee)由 Katherine Temkin / ReSwitched 发布；[ShofEL2](https://fail0verflow.com/blog/2018/shofel2/)是 fail0verflow 独立研究并公开的漏洞利用与 Switch Linux 启动栈。fail0verflow 在 2018 年 4 月 24 日的文章中明确说明：ShofEL2 与提前公开的 Fusée Gelée 利用的是**同一个 BootROM 缺陷**。二者不是 Horizon 内核的两个漏洞，也不应把研究团队、利用实现和 CVE 身份混成一件事。

[CVE-2018-6242](https://nvd.nist.gov/vuln/detail/CVE-2018-6242)描述的是 Tegra RCM 问题。NVIDIA 的[安全公告](https://nvidia.custhelp.com/app/answers/detail/a_id/4660)给出的关键边界是：攻击者需要接触受影响处理器的 USB，问题不是联网即可远程触发；Tegra X2 及之后列出的 SoC 不受该问题影响。公开披露主要分析 T210 环境，不能由此推出“所有名为 Switch 1 的硬件修订都相同”。

已经出厂的易受影响芯片无法用普通系统更新改写 mask ROM 中的代码。修复通常需要新的硅片 / BootROM 修订，或在不可变的更早控制点阻断路径；后来生产的硬件因此可能不再受影响。**设备商品名、系统版本和 BootROM 硅片修订是三个不同维度**，没有芯片级证据时不应仅凭型号标签判断。

## 3. 根因：设备在构造 USB 响应时用错长度

USB control transfer 由 setup packet 描述请求，其中 `wLength` 是本次数据阶段允许传输的**最大长度**。它不是“设备一定拥有这么多响应数据”的声明。对 `GET_STATUS` 来说，可用状态数据只有 2 字节，因此正确的响应长度应是

$$
L_{\mathrm{tx}} = \min(L_{\mathrm{available}},\ wLength),
\qquad L_{\mathrm{available}}=2.
$$

公开逆向报告还原出 endpoint recipient 分支错误地把主机请求的 `wLength` 当成了 `memcpy()` 长度。下面是为解释数据流进一步简化的**教学伪代码**，不是 NVIDIA 源码，也没有保留原报告中的全部分支：

```c
// 根据公开逆向报告整理的教学伪代码；不是 NVIDIA 原始源码。
uint16_t status = endpoint_status(setup.index);
size_t requested = setup.wLength;       // host 给出的响应上限
size_t available = sizeof(status);      // 实际只有 2 字节

size_t copy_len = requested;            // 缺陷：本应先取 min(available, requested)
memcpy(usb_dma_buffer, &status, copy_len);

size_t tx_len = min(copy_len, requested); // 此时再截断已经太晚
send_control_response(usb_dma_buffer, tx_len);
```

这段错误同时造成两种访问：

| 方向 | 对象边界 | 结果 |
| --- | --- | --- |
| 读取源 `&status` | 源对象只有 2 字节 | `copy_len > 2` 时发生 **out-of-bounds read**，继续读取栈及其邻近区域 |
| 写入目标 `usb_dma_buffer` | DMA 缓冲区容量有限 | `copy_len` 超过目标容量时发生 **buffer overflow / out-of-bounds write** |

所以它不是“主机向设备发送了太长的数据，把接收缓冲区撑爆”。主机发送的是一个包含较大 `wLength` 的 setup request；真正危险的动作发生在**设备构造响应**时：固件把“对端愿意接收的上限”误作“本地确实可复制的对象长度”。正确检查必须同时约束协议语义、源对象大小和目标容量：

$$
L_{\mathrm{copy}} \le
\min(L_{\mathrm{protocol}},L_{\mathrm{source}},L_{\mathrm{destination}}).
$$

这也是[安全的二进制解析](./safe-binary-parsing.md)中“同一长度经过不同单位与对象边界时必须重新验证”的具体实例。

## 4. 从越界访问到控制流劫持

ReSwitched 的报告针对一份易受影响的 T210 BootROM 建立了内存布局：USB 使用有限的 DMA 缓冲区，执行栈向低地址增长，而 RCM 在签名验证完成前已经把命令及相关数据暂存在另一段内存。具体地址属于该报告分析的版本，不能外推到所有 Tegra 芯片；真正关键的是对象之间的**相对位置与可控性**。

```mermaid
flowchart BT
    DMA["较低地址：USB DMA 缓冲区"]
    Stack["执行栈：向低地址增长"]
    Payload["较高地址：RCM 暂存的未验证数据"]
    DMA -->|"目标越界写向更高地址跨越对象"| Stack
    Stack -->|"源越界读向更高地址经过邻近数据"| Payload
    Stack -.-> Corrupt["栈帧、保存寄存器或返回控制数据被覆盖"]
```

把结论按证据强度拆开：

1. **逆向报告直接给出的事实**：存在由 host `wLength` 驱动的过长复制；报告所分析 T210 版本的 DMA 缓冲区、栈和 RCM 暂存区具有可利用的布局；栈向低地址增长。
2. **由数据流和布局得到的分析**：源越界读取可以跨过栈并读到已暂存数据，目标越界写可以覆盖活动栈，从而改变保存的返回控制数据。
3. **一般利用原理**：若攻击者能够控制覆盖内容、目标返回点和可执行落点，函数返回时才可能把内存破坏转化为控制流劫持。

因此，“发现 buffer overflow”不等于“已经证明任意代码执行”。还必须证明输入可控性、精确覆盖范围、控制数据确实被使用，以及目标执行环境允许跳转并继续运行。Fusée Gelée 报告提供了这些附加条件在所分析 T210 环境中如何组合的证据；本文不复述可操作的载荷布局。

```mermaid
flowchart LR
    Input["不可信 USB setup request"] --> Length["错误的响应长度数据流"]
    Length --> OOB["源越界读 + 目标越界写"]
    OOB --> Stack2["执行栈被破坏"]
    Stack2 --> Conditions{"覆盖内容与执行落点均可控？"}
    Conditions -->|"否"| Crash["崩溃、泄漏或未确定影响"]
    Conditions -->|"是"| Hijack["控制流劫持"]
```

## 5. 为什么 Secure Boot 没有阻止它

Secure Boot 的正常目标是：BootROM 用不可轻易替换的根密钥或策略，验证下一阶段代码的真实性与完整性，再决定是否执行。Fusée Gelée 没有破解 RSA、AES 或签名数学；它在签名策略完成之前，利用了负责接收和解析恢复请求的可信代码。

```mermaid
flowchart LR
    USB["RCM 不可信输入"] --> Parse["BootROM 解析与搬运"]
    Parse --> Verify["密码学验证恢复命令"]
    Verify --> Execute["执行已授权下一阶段"]
    Parse -. "内存破坏绕过后续控制流" .-> Execute
```

这揭示了两条不同的安全命题：

- **密码学安全**：攻击者不能伪造受信签名、恢复密钥或构造等价认证结果。
- **实现安全**：验证程序在处理未认证长度、缓冲区和状态机时不会被夺取控制权。

Root of Trust 不是一个只包含公钥的抽象盒子。它还包括读取输入、定位字段、复制数据、失败退出和移交执行权的代码。只要验证前存在可利用的内存破坏，就可能跳过“只执行签名代码”的决策点。进一步的通用边界见[Secure Boot 与固件信任链](./secure-boot.md)和[威胁模型与信任边界](./threat-models-and-trust-boundaries.md)。

## 6. ShofEL2 之后仍有一整条系统工程链

早期代码执行只证明能够改变 BootROM 的控制流，不会自动产生可用的 Linux 系统。fail0verflow 公布的启动栈还要解决 SRAM 空间、DRAM 初始化、应用处理器启动、异常级别交接、板级外设和内核驱动等问题。

```mermaid
flowchart TB
    ROM["BootROM / RCM：BPMP 上的早期入口"] --> Shof["ShofEL2 与早期 loader：建立最小加载能力"]
    Shof --> CB["coreboot bootblock / romstage：基础硬件与 DRAM"]
    CB --> CR["coreboot ramstage：切到 CCPLEX 并继续平台初始化"]
    CR --> ATF["ARM Trusted Firmware：建立 ARMv8-A 安全世界与固件服务"]
    ATF --> CR2["coreboot：回到非安全侧后装载最终 payload"]
    CR2 --> UB["U-Boot：板级引导、设备与内核装载环境"]
    UB --> Linux["Linux：内核、设备树与驱动"]
```

这里的两个“coreboot”节点是同一启动框架的不同阶段，不代表重复启动。按 fail0verflow 的公开描述：最早的 loader 和 coreboot 前期阶段运行在 BPMP；romstage 初始化 SDRAM并把后续所需内容切换到 RAM；随后启动 Cortex-A57 CCPLEX，coreboot ramstage 进入 ARMv8-A 环境。ARM Trusted Firmware 在 EL3 建立 TrustZone 相关状态与固件服务，再把控制交还给较低异常级别；U-Boot 最终负责装载 Linux，Linux 才负责完整的内核设备模型与驱动。

因此要严格区分三类工作：

- **漏洞利用**解决“怎样获得未经授权的早期控制流”；
- **固件移植**解决“怎样初始化 DRAM、时钟、电源与处理器并完成权限交接”；
- **操作系统移植**解决“怎样描述并驱动显示、存储、输入等硬件”。

## 7. 固定提交的公开源码证据

以下审计固定到 2026-11-18 读取的提交。路径和函数用于说明职责，不把研究仓库的实现等同于 NVIDIA BootROM 源码。

| 仓库与提交 | 已核实文件 | 能确认的实现 |
| --- | --- | --- |
| [`shofel2` `16e2e9c`](https://github.com/fail0verflow/shofel2/tree/16e2e9c8da399961dcb9d65638434d416fcbc332) | [`exploit/shofel2.py`](https://github.com/fail0verflow/shofel2/blob/16e2e9c8da399961dcb9d65638434d416fcbc332/exploit/shofel2.py) | `RCM` 类封装 host 侧 USB 通信；`cbfs()` 在后续阶段按请求提供 `coreboot.rom` 数据。文件也包含触发逻辑，但本文不展开操作参数。 |
| 同一提交 | [`exploit/cbfs.c`](https://github.com/fail0verflow/shofel2/blob/16e2e9c8da399961dcb9d65638434d416fcbc332/exploit/cbfs.c)、[`exploit/romhax.ld`](https://github.com/fail0verflow/shofel2/blob/16e2e9c8da399961dcb9d65638434d416fcbc332/exploit/romhax.ld) | 早期 loader 复用 RCM transport、接收 coreboot 初始内容并移交执行；linker script 组织 `.init`、代码、只读数据、GOT 与 BSS，配合可重定位的早期执行。 |
| [`switch-coreboot` `a7dad93`](https://github.com/fail0verflow/switch-coreboot/tree/a7dad936d16ba4400b600f41b783b9bb92615582) | [`cbfs_usb.c`](https://github.com/fail0verflow/switch-coreboot/blob/a7dad936d16ba4400b600f41b783b9bb92615582/src/mainboard/nintendo/switch/cbfs_usb.c)、[`romstage.c`](https://github.com/fail0verflow/switch-coreboot/blob/a7dad936d16ba4400b600f41b783b9bb92615582/src/mainboard/nintendo/switch/romstage.c) | 代码注释明确 BootROM RCM transport 只能在 BPMP 使用；romstage 把整个 ROM 复制到 SDRAM 并切换到 RAM-backed CBFS，使 CCPLEX 上的 ramstage 不再依赖 BPMP 的 BootROM transport。 |
| 同一提交 | [`ccplex.c`](https://github.com/fail0verflow/switch-coreboot/blob/a7dad936d16ba4400b600f41b783b9bb92615582/src/soc/nvidia/tegra210/ccplex.c) | Tegra210 SoC 代码准备 CPU 时钟、电源分区，并由 `ccplex_cpu_start()` 启动 CPU0；它给出了处理器交接的一部分，不单独证明完整 EL3/EL2 协议。 |
| [`switch-u-boot` `a2d885d`](https://github.com/fail0verflow/switch-u-boot/tree/a2d885d448eacb72085f262f9b28951384a8e678) | [`nintendo-switch.c`](https://github.com/fail0verflow/switch-u-boot/blob/a2d885d448eacb72085f262f9b28951384a8e678/board/nintendo/switch/nintendo-switch.c)、[`nintendo-switch_defconfig`](https://github.com/fail0verflow/switch-u-boot/blob/a2d885d448eacb72085f262f9b28951384a8e678/configs/nintendo-switch_defconfig) | 板级代码配置 pinmux 和电源相关外设；配置启用 Tegra210、ARMv8 secure firmware、MMC 和 USB 等引导能力。它是后续 bootloader，不是漏洞根因。 |
| [`switch-linux` `01b404c`](https://github.com/fail0verflow/switch-linux/tree/01b404c2112028a48ccf533b84218689032054c3) | [`tegra210-nintendo-switch.dts`](https://github.com/fail0verflow/switch-linux/blob/01b404c2112028a48ccf533b84218689032054c3/arch/arm64/boot/dts/nvidia/tegra210-nintendo-switch.dts)、[`nintendo-switch_defconfig`](https://github.com/fail0verflow/switch-linux/blob/01b404c2112028a48ccf533b84218689032054c3/arch/arm64/configs/nintendo-switch_defconfig) | 设备树描述 T210 Switch 板级内存和外设连接，内核配置选择相应驱动。该树体现 Linux 移植层，不实现 BootROM 利用。 |

这里有意没有把文件路径当作漏洞证明：Fusée Gelée 根因来自对 BootROM 二进制的逆向报告，而 ShofEL2 源码展示的是漏洞公开后搭建的 host、早期 loader 与 Linux 启动工程。如何区分反编译事实、数据流推断和运行验证，见[逆向工程的方法与证据](./reverse-engineering.md)。

## 8. 工程启示

1. **边界检查必须绑定对象，而非只检查整数。** 一个长度同时受协议上限、源对象大小、目标容量和执行状态约束。
2. **认证之前也有攻击面。** 为了定位签名和读取镜像，可信代码必须先解析一部分不可信输入；这部分代码与密码学验证同样属于根信任。
3. **不可更新代码应尽量小。** BootROM 的恢复便利性扩大了永久攻击面，复杂协议处理应尽可能移到可更新、受隔离的阶段。
4. **缺陷、可利用性和后续系统工程是三层问题。** OOB 访问、控制流劫持、启动 Linux 分别需要不同证据，不能用其中一项代替其余两项。
5. **物理访问不是“没有威胁”。** 它是威胁模型中的前提条件；设备密钥、启动策略和供应链场景仍可能要求抵抗此类攻击。
6. **审计整条启动链。** 只检查 Horizon/Linux 内核看不到 BootROM 恢复口；只检查签名算法也看不到验证前的内存破坏。

## 原始资料

- [ReSwitched：Fusée Gelée Vulnerability Disclosure](https://switch.hacks.guide/fusee_gelee)
- [fail0verflow：ShofEL2, a Tegra X1 and Nintendo Switch exploit](https://fail0verflow.com/blog/2018/shofel2/)
- [NVIDIA：Tegra RCM Security Notice](https://nvidia.custhelp.com/app/answers/detail/a_id/4660)
- [CVE-2018-6242](https://nvd.nist.gov/vuln/detail/CVE-2018-6242)
- [Arm：TrustZone for Armv8-A](https://developer.arm.com/documentation/102418/latest/)
