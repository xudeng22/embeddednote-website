---
title: "Github上硬核嵌入式项目之——兼容树莓派 CM4 的 i.MX 8M Plus 核心板，布局布线相当漂亮"
description: "55×40mm、2×100pin、10 层 2+N+2 HDI：Pi.MX8 把 i.MX 8M Plus 做成了 CM4 兼容核心板，也把布局布线的难点摊开给你看。"
locale: zh
translationKey: pi-mx8
pubDate: '2026-12-11'
category: open-source
series: open-hardware
contentType: deep
tags:
- Pi.MX8
- i.MX 8M Plus
- 树莓派 CM4
- HDI
- 开源硬件
draft: false
sourceUrl: https://github.com/OV-Tech-GmbH/Pi.MX8
author: EmbeddedNote
seoTitle: "Pi.MX8：兼容树莓派 CM4 的 i.MX 8M Plus 核心板"
seoDescription: "Pi.MX8 用 55×40mm 的 CM4 外形装下 i.MX 8M Plus、LPDDR4、eMMC、Wi-Fi 和千兆 PHY，10 层 2+N+2 HDI 是这块板最硬的部分。"
---

树莓派 CM4 把核心板做成了一个事实标准：55×40mm、四个 3.2mm 安装孔、两排 0.4mm 间距的 100pin 板对板连接器，连 mating height 都卡在 2mm。市面上不少“兼容 CM4”的模块只做到引脚能插上，OV Tech 的 Pi.MX8 是少数把机械、电气和 PCB 都重新做了一遍的：NXP i.MX 8M Plus、LPDDR4、eMMC、Wi-Fi/BLE、千兆以太网 PHY 全塞进同一块 55×40 的板子里，200 个引脚从两排 B2B 连接器引出来。CM4 的生态是现成的：大量载板、外壳、散热器都按这个尺寸做，兼容它等于直接接上一个成熟市场。项目 2026 年 4 月公开，仓库 260 个 star，电子部分用 CERN-OHL-S-2.0。

![Pi.MX8 模块正反面](/uploads/pi-mx8/pimx8-board.webp)

*55×40mm，四个 3.2mm 安装孔，两排 0.4mm 间距、每排 100pin 的板对板连接器；SoC、LPDDR4、eMMC、Wi-Fi 模块都在正面。图片：OV Tech GmbH / Pi.MX8*

## 先把 CM4 的壳撑满

Pi.MX8 的主 SoC 是 i.MX 8M Plus：4 个 Cortex-A53 最高 1.8GHz，1 个 Cortex-M7 最高 700MHz，带 2.3 TOPS 的 NPU 和 Vivante GC7000UL。内存是 32bit LPDDR4，容量 1/2/4/8GB；存储可选 8/16/32GB eMMC，另外有一颗 32MB 的 QSPI NOR 做启动和板级数据。千兆以太网由 Microchip LAN8840 负责，支持 IEEE 1588v2 和 SyncE；PCIe Gen3 x1 留给 Coral Edge TPU；Wi-Fi/BLE 用 Murata LBEE5PK2BC，2.4/5GHz 加 Bluetooth 5.2。

| 主要器件 | 型号 / 规格 |
| --- | --- |
| SoC | NXP i.MX 8M Plus，4×A53 1.8GHz + M7 700MHz，2.3 TOPS NPU |
| 内存 | LPDDR4，32bit，1/2/4/8GB |
| 存储 | eMMC 8/16/32GB；32MB QSPI NOR（IS25WP256D） |
| PMIC | PCA9450，11 路电源，A53 核心用两相 buck |
| 以太网 | LAN8840 GbE PHY，IEEE 1588v2 / SyncE |
| 无线 | Murata LBEE5PK2BC，Wi-Fi 2.4/5GHz + BLE 5.2 |
| 扩展 | PCIe Gen3 x1，可装 Coral Edge TPU |
| 连接器 | 2×100pin，0.4mm pitch，2mm mating height |

![Pi.MX8 框图](/uploads/pi-mx8/pimx8-block.webp)

*Pi.MX8 的框图：左边是连接器 A，右边是连接器 B，中间是 i.MX 8M Plus；PMIC、LPDDR4、eMMC、PHY、Wi-Fi 和 Coral 都挂在 SoC 周围。图片：OV Tech GmbH / Pi.MX8*

## 10 层、2+N+2，难点不在“画得密”

这块板子用 10 层 2+N+2 的 HDI 叠层，属于 IPC-2226 的 type III。TOP、L2、L7、BOTTOM 走信号，L1、L3、L6、L8 是地平面，L4、L5 是电源平面，电源铜箔只有 18µm，和相邻地平面之间只隔 75µm prepreg，靠这个间距做高频去耦。微孔用 0.08–0.15mm 的激光孔，而且只做 stagger，不做 stack，孔与孔中心至少错开 0.35mm。

真正的麻烦在 SoC 下面：i.MX 8M Plus 是 0.5mm pitch，fanout 只能把线宽压到 0.08mm、线到焊盘 0.085mm；B2B 连接器又贴在板子背面，很多去耦电容正好在连接器上方，普通通孔不能打，只能靠 HDI 的微孔一层层翻出去。200 个引脚、2mm 的对接高度、正面几乎摆满的器件，留给布线的空间其实很窄。作者的做法是先做 fanout、再规划每层走什么，MIPI-CSI/DSI、LVDS 先走，PCIe/USB/HDMI/Ethernet 第二，SDIO/GPIO/RGMII 最后；差分对换层时，回流地孔跟着一起放。

机械上还有一个容易忽略的点：模块用四个孔固定在铝壳里，铝和 FR4 的热膨胀系数不一样，温度一上来板子会翘；作者把大于 0603、非软端子的陶瓷电容离安装孔至少 3.5mm，避免应力把电容拉裂。DSI/LVDS 共用 MUX 时，其中一条线延迟明显，作者用 X-signal 在共用器件上做精确等长，这部分比单纯绕蛇形线难。

![Pi.MX8 叠层和整机 stackup](/uploads/pi-mx8/pimx8-stack.webp)

*模块、IO 板、FPC 和外壳的堆叠；模块本身是 10 层 HDI，IO 板通过两排 B2B 连接器压在下面。图片：OV Tech GmbH / Pi.MX8*

## 原理图不是一张大图

Pi.MX8 的原理图用层次化结构：顶层一张总图，SoC 按功能拆成多张，两个 B2B 连接器各用一个大 sheet symbol 表示，其他功能块各自成页。接口离开一页时按电压等级上色，1.8V、3.3V 和“don't care”分得很清楚；电源网络用粗线，调试时的配置、命名和注意事项直接写在图上。

IO 板也是同一套思路：B2B 连接器 P1-P100/P101-P200 先把 200 个引脚拆开，USB 和电源、SD 卡、HDMI、千兆以太网各一页。USB 这页能看到 TI TPS25200 限流开关、USB 2.0 HS hub、USB-C 的 CC 和 ESD；HDMI 这页是 PCMF2HDMI2 的 ESD/共模滤波和 5V 限流；以太网这页是 7499111121AR MagJack、LAN8840 的 RGMII 和中心抽头。原理图不是“画得好看”，是每一页都能单独拿去做 bring-up。

![Pi.MX8 IO 板顶层框图](/uploads/pi-mx8/pimx8-topblock.webp)

*Pi.MX8MP IO Board 顶层框图：左边连接器 A，右边连接器 B，中间是 USB+Power、FPC DB、SD、HDMI 和 GbE。图片：OV Tech GmbH / Pi.MX8*

![B2B 连接器 P1-P100 原理图](/uploads/pi-mx8/pimx8-b2b.webp)

*B2B 连接器 P1-P100：以太网、GPIO、SD、I2C、UART、PCM、PCIe、CSI 都在这一页按电压等级分色。图片：OV Tech GmbH / Pi.MX8*

![USB 和电源原理图](/uploads/pi-mx8/pimx8-usb.webp)

*USB + Power：USB-C、TPS25200 限流、USB 2.0 HS hub、USB 2.0 CPU 和 uBoot 设置。图片：OV Tech GmbH / Pi.MX8*

![HDMI 原理图](/uploads/pi-mx8/pimx8-hdmi.webp)

*HDMI 2.0a：PCMF2HDMI2 做 ESD/共模滤波，5V 经过 TPS25200 限流。图片：OV Tech GmbH / Pi.MX8*

![千兆以太网原理图](/uploads/pi-mx8/pimx8-eth.webp)

*千兆以太网：7499111121AR MagJack、LAN8840 RGMII、中心抽头和 ESD 阵列。图片：OV Tech GmbH / Pi.MX8*

## 它不是“树莓派换芯”

Pi.MX8 和 CM4 的机械尺寸、连接器、电气规范是对齐的，GPIO 还兼容 CM4 的 ALT0 功能，所以现成的 CM4 底板大概率能直接上。但它不是把 BCM2711 换成 i.MX8 那么简单：CM4 有两个 HDMI，i.MX 8M Plus 只有一个，作者没有加 DSI-to-HDMI 桥，想双屏得自己想办法；Wi-Fi/BLE、eMMC、Coral TPU 都是 assembly variant，不是每块板都焊满。

IO 板也还是 Rev 0.1，模块是 Rev 0.3，仓库里的 PDF 明确写着 R&D 状态，不是量产板。模块的 3D 渲染、IO 板的照片、原理图和 PDF 都能下载，但机械和固件部分还标着“upcoming”。这套东西最适合拿来做定制载板、工业网关、边缘 AI 设备，或者单纯想研究一块 10 层 HDI 怎么在 55×40 里把 200 个引脚全部扇出——拿它当树莓派替代品插上就能用，反而低估了它。

![Pi.MX8 和 IO 板](/uploads/pi-mx8/pimx8-io.webp)

*Pi.MX8 模块插在 IO 板上：USB-C 供电、两个 USB-A、千兆 RJ45、HDMI、microSD，FPC 再把 PCIe、5V/3.3V 和 CSI 引到自定义硬件。图片：OV Tech GmbH / Pi.MX8*

**仓库：** https://github.com/OV-Tech-GmbH/Pi.MX8

**视频：** 作者在 Altium 的布局过程（外部链接）：https://youtu.be/4Xt_JHUyDKs ；原理图结构：https://youtu.be/5CH9TqPe0-s

**License：** 电子部分 CERN-OHL-S-2.0；机械和固件在仓库中标注为后续补充。

## 相关

- [ESP-FLUTTER：70 克的仿生蝴蝶，靠两颗舵机飞](/zh/articles/esp-flutter/)
- [STM32-Mavlink：一块 STM32F103 给 Pixhawk 当 MAVLink 副驾](/zh/articles/stm32-mavlink/)
