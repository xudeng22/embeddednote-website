---
title: "BetterSPICE：边画边跑的 SPICE 电路仿真器"
description: "Rust 引擎、WASM 浏览器版和原生桌面版的实时电路仿真器：边画边跑、按 F5 做完整分析，并用 ngspice 逐点核对。"
locale: zh
translationKey: betterspice
pubDate: '2026-12-05'
category: tools
contentType: deep
tags:
- BetterSPICE
- SPICE
- 电路仿真
- ngspice
- Rust
- WebAssembly
- EDA
- LTspice
draft: false
sourceUrl: https://github.com/arwidcool/BetterSPICE
author: EmbeddedNote
seoTitle: "BetterSPICE：边画边跑的 SPICE 电路仿真器"
seoDescription: "拆解 BetterSPICE：Rust + WASM 实时仿真引擎、ngspice 逐点验证、16 万器件模型、MCU 解释器，以及 AGPL-3.0 + Commons Clause 的许可边界。"
---

大多数 SPICE 是画完、导网表、点仿真、等结果。BetterSPICE 反过来：放下电源和地线就开始跑，导线颜色是电压，线上点表示电流，示波器跟着改值实时变。它不是网页小玩具：Rust 引擎编译成 WASM 在浏览器跑，桌面版有原生版本；同一张原理图按 F5 跑完整瞬态、AC、DC，再和 ngspice 逐点对。作者 arwidcool，项目 2026 年 11 月公开，现在 1.0.0。

| 项目 | 内容 |
| --- | --- |
| 引擎 | Rust；MNA + Newton，器件方程对齐 ngspice |
| 运行位置 | 浏览器 WASM、Windows/macOS/Linux 桌面、`bspice` CLI |
| 实时视图 | 导线电压颜色、电流点、示波器随编辑更新，约 144fps |
| 完整分析 | 瞬态、AC、DC、OP、噪声、零极点、环路增益、FFT |
| 器件库 | 约 16 万 vendor 模型、132 种 Part Wizard 类型、1000 示例 |
| 导入 | KiCad、EasyEDA Pro、LTspice、Altium、Multisim、网表 |
| 许可证 | AGPL-3.0 + Commons Clause（source-available） |

**GitHub：** https://github.com/arwidcool/BetterSPICE

![BetterSPICE 的实时视图](/uploads/betterspice/betterspice-live.webp)

*有源高通滤波器正在跑：导线颜色表示电压，点表示电流，示波器跟着编辑更新。图片：arwidcool / BetterSPICE*

## 一个引擎，三个地方

界面是 Preact + TypeScript，编辑器把手画、脚本、AI agent 的改动都写成同一种 document op；live engine 在 Web Worker 里跟每个 op。求解核心 `bs-engine` 是 Rust：MNA + Newton，器件方程按 ngspice；浏览器用 `bs-wasm`，桌面大板用 `bs-live` 原生跑，578 个器件约快 1.4 倍，帧对帧一致。

live 和 F5 共用方程、同一步长起步，所以同一时刻给同一点。导线颜色用同一套 1mV–1kV 刻度，同电压同颜色，电流点从小点长成虚线；改电容、电感的值时，live 引擎会保留电容电压、电感电流，滑块按运行时间斜坡，不是一帧跳一次。重电路桌面版自动切原生引擎，状态栏写明当前引擎、步长和渲染帧率；选中任何器件，Inspector 会实时显示它的电压、电流和功率。

[![数字 Buck 的 MCU 闭环](/uploads/betterspice/betterspice-buck.webp)](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/digital-buck.gif)

*数字 PI 环把 12V 降到 5V：U1 每 20k 次/秒采样，跑 PI，输出 100kHz PWM。点图片看 GIF 演示。图片：arwidcool / BetterSPICE*

## 精度不是一句“和 ngspice 一样”

`bspice verify` 把同一批电路过 BetterSPICE 和 ngspice：1.0.0 的 455 个电路、858 个分析、5,767 个信号全过，其中 4,647 对 ngspice，1,120 对闭式解或数据手册窗口。瞬态要求 0.1% 信号范围，AC 0.01dB/0.1°，DC/OP 逐点容差。

边界也写清楚：只有 5.8% 的模型做过数据手册核对，其余只是“能跑”；PSpice 加密模型要 PSpice for TI；macOS 没真实用户验证，Linux 的 GPU/Wayland 没测。

![瞬态分析](/uploads/betterspice/betterspice-analysis.webp)

*同一个原理图按 F5 的瞬态结果；live view 和 Simulate 用同一套方程、同一个步长。图片：arwidcool / BetterSPICE*

## MCU 跑的是解释器，不是固件

`mcu` 器件跑自己的小语言，不是编译固件；GPIO、边沿中断、ADC/DAC/PWM、定时器、UART/I2C/SPI/CAN 都有。ADC 读引脚上的真实电压和真实电源，所以电源塌陷会进读数。代码可以写成 Arduino 风格，能下断点、Step/Continue/Pause、看变量；Code 标签还能导出 Arduino sketch 或 STM32 HAL 文件当起点。

![两个 MCU 通过 UART 通信](/uploads/betterspice/betterspice-mcu-uart.webp)

*两个 MCU 通过 UART 通信：U1 发一个字节，U2 收到后改 LED 亮度，Console 里能看到字节。图片：arwidcool / BetterSPICE*

## 16 万个模型和一堆导入器

桌面 Full 包带 207,849 个文件、约 3GB，界面约 160,807 个 vendor 模型，覆盖 TI、ADI、Infineon、Vishay、Murata、Würth、Rohm、NXP 等 70 多个厂商。每个库有独立 namespace，两个 TI 运放里同名的 helper 不会互相覆盖。

导入支持 KiCad 6–10、EasyEDA Pro、LTspice `.asc`、Altium `.SchDoc`/`.PrjPcb`、Multisim `.ms11`–`.ms14` 和 SPICE 网表；LTspice 的 61 个示例导入后，连接和 LTspice 自己的网表一致。报告把每个器件标成 matched、approximated 或 not imported，不假装全都完美；Part Wizard 有 132 种器件类型，从电阻到步进驱动。

![Assign model 对话框](/uploads/betterspice/betterspice-models.webp)

*Assign model：约 16 万个模型，按厂商、格式和 verified 过滤；右边是选中器件的参数。图片：arwidcool / BetterSPICE*

![LTspice 导入](/uploads/betterspice/betterspice-import.webp)

*LTspice 的 astable multivibrator 导入后直接跑；符号、连线、2N3904 和模型都带过来。图片：arwidcool / BetterSPICE*

## 容差、示例和 agent

`View > Tolerance band` 在实时波形上画器件容差两端的范围：电阻 1%，电容 10%，电感 20%，每个 corner 有自己的 worker。Probe 可以命名，名字和颜色跟着进 scope、analysis、measurement、report 和 agent 工具；Scope 旁边还有 Bode、FFT、Logic 三个标签，探针拖到 net 上就能加。

17 个计算器能算分压、滤波、LC、555、buck/boost、PCB 线宽/过孔/阻抗，还能把它算出的电路放回原理图并跑一遍验证；1000 个示例分 40 类，其中 50 个是“常见错误 vs 正确做法”的对照。`bspice mcp` 让 Claude Code 或其他 agent 在同一张图上改，Activity 记录每次编辑。

![实时容差带](/uploads/betterspice/betterspice-tolerance.webp)

*容差带：输入 200Hz + 20kHz 的 RC 低通，阴影是器件在容差两端时的输出范围。图片：arwidcool / BetterSPICE*

[![三路反激](/uploads/betterspice/betterspice-flyback.webp)](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/flyback.gif)

*24V 输入、三路输出的反激：+12V、−12V、+5V 共用一套磁芯和开关。点图片看 GIF 演示。图片：arwidcool / BetterSPICE*

## 它不是 ngspice 的替代品

live 和 Simulate 对得上，但 vendor 模型、温度、噪声、收敛、极端电路仍要看模型和设置；模型库越大，未核对的“能跑”模型也越多。自动步长最多 50,000 步，太快的振铃会被留在那里；MCU 也不是编译固件，只跑解释器。

许可证是 AGPL-3.0 + Commons Clause：源码可见、免费用、可改，也可以拿它设计并销售产品，但不能销售 BetterSPICE 本身或基于它的付费服务。它不是 OSI 意义上的开源项目，商用前先看 `LICENSE`。

![AC 扫描](/uploads/betterspice/betterspice-ac.webp)

*同一个有源高通滤波器的 AC 扫描：增益和相位。图片：arwidcool / BetterSPICE*

## 工程核对

| 说法 | 依据 |
| --- | --- |
| Rust 引擎、MNA + Newton | `crates/bs-engine`、`CODEBASE.md` |
| 1.0.0 的 5,767 个信号通过 | `bspice verify` 报告，4,647 对 ngspice、1,120 对闭式解/数据手册窗口 |
| 160,807 个 vendor 模型 | 仓库模型库与 README 统计 |
| MCU 不是编译固件 | `mcu` 器件是解释器；支持断点和导出 HAL |
| AGPL-3.0 + Commons Clause | 仓库 `LICENSE`，不是 OSI 开源 |

没有验证的部分：真实项目上的收敛、极端温度、EMC、所有 vendor 模型的数据手册一致性，以及 Mac/Linux 的完整桌面体验。

## 主要模块

| 模块 | 作用 |
| --- | --- |
| `ui` | Preact + TypeScript 编辑器、Inspector、Scope、Analysis |
| `bs-engine` | Rust 仿真引擎：live、OP、TRAN、AC、DC、全部器件 |
| `bs-live` / `bs-wasm` | 桌面大板原生引擎 / 浏览器 WASM 引擎 |
| `bs-import` / `bs-models` | KiCad/EasyEDA/LTspice/Altium/Multisim 导入，vendor 模型转换 |
| `bs-cli` | `bspice` 命令行、MCP server、浏览器 relay |

## 资料

- [BetterSPICE 仓库](https://github.com/arwidcool/BetterSPICE)
- [在线试用](https://app.bspicesim.com)
- [`docs/VERIFICATION.md`](https://github.com/arwidcool/BetterSPICE/blob/main/docs/VERIFICATION.md)
- [用户手册](https://github.com/arwidcool/BetterSPICE/blob/main/docs/manual/BetterSPICE-User-Manual.pdf)
- [数字 Buck GIF](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/digital-buck.gif)
- [三路反激 GIF](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/flyback.gif)

*图片和 GIF 帧来自仓库；BetterSPICE 是 source-available，不是 OSI 开源。*
