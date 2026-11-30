---
title: "Github上硬核嵌入式项目之——能读肌肉信号的 8 通道手环"
description: "用 ADS1298、nRF52832 和 24 个干电极做的 8 通道 sEMG 手环：28.7×27mm 四层板、3D 打印外壳，以及主机侧的手势和打字模型。"
locale: zh
translationKey: neurband-wristband
pubDate: '2026-11-30'
category: open-source
series: open-hardware
contentType: deep
tags:
- NeurBand
- sEMG
- ADS1298
- nRF52832
- 肌电
- 开源硬件
- 可穿戴
draft: false
sourceUrl: https://github.com/jlcjak/neurband
author: EmbeddedNote
seoTitle: "NeurBand：能读肌肉信号的 8 通道 sEMG 手环"
seoDescription: "拆解 NeurBand：8 通道 sEMG、24 个干电极、ADS1298、nRF52832、28.7×27mm 四层板、3D 打印外壳，以及前臂模型和主机侧手势/打字流程。"
---

Meta 的 Neural Band 让“手腕上的肌电”火了一把，但公开资料里能自己复刻的并不多。NeurBand 是 jlcjak 做的一条开源 sEMG 手环：8 个双极通道、24 个干电极、ADS1298、nRF52832，主板 28.7×27mm，外壳 31×36mm。它不读神经信号，读的是前臂肌肉电；8 个通道把不同肌肉的动作分开，再在主机上做手势或打字模型。项目 10 月底开源，现在 rev C 板子已经跑起来，rev C2 外壳 11 月 28 日打印完，作者正戴在手腕上。

| 项目 | 内容 |
| --- | --- |
| 通道 | 8 个双极通道，P–N 间距 20mm，每个 pod 另有一个 driven bias 盘 |
| 前端 | TI ADS1298，24 bit，gain 6，4kSPS，约 1.2µVrms（20–150Hz） |
| 无线 | nRF52832，BLE 5 2M PHY，2kSPS × 8ch、16 bit 数据流 |
| IMU | LSM6DSL，208Hz |
| 电源 | 带保护的 302030 锂电，XC6206 3.3V，TP4054 磁吸充电 |
| 主板 | 28.7×27mm，四层，单面贴装 |
| 外壳 | 31×36mm，两件式，lugs 间距 44.4mm，电极面到顶 11.75mm |
| 表带 | 22mm 尼龙，QuickFit 结构，约 162mm 腕围以内 |

**GitHub：** https://github.com/jlcjak/neurband

![NeurBand 戴在手腕上](/uploads/neurband/neurband-hero.webp)

*手环戴在手腕内侧，手端朝手；表带是 22mm 尼龙。图片：jlcjak / NeurBand*

## 电极先做，板子后做

电极不是买现成的干电极，而是直接做在 2 层 polyimide flex 上：24 个 6.5mm ENIG 金盘，8 组，每组 P、bias、N 三个；P–N 间距 20mm，沿前臂排。每组中间那个 bias 盘由主板上的驱动放大器一起驱动，用来把共模拉稳；flex 通过 20-pin FPC 进主板。每组电极外面套一个打印 pod，pod 两侧的 spring fin 把 flex 压到皮肤上；换腕围就滑 pod、换表带。

![模块爆炸图](/uploads/neurband/neurband-module.webp)

*从上到下：滑盖、锂电、主板、底壳和电极 flex。图片：jlcjak / NeurBand*

## 信号链不长，但每一段都卡噪声

ADS1298 是 8 通道同步采样，省掉了外部多路开关和通道间的时间差；输入端有 16 个 10kΩ 电阻，24 bit、gain 6、4kSPS 采样。nRF52832 以 2kSPS × 8ch、16 bit 的流走 BLE 5 2M PHY，主机上的 Python 收包存成 npz；IMU 208Hz，只做动作和姿态辅助。

电源是 302030 锂电，XC6206 出 3.3V，AVDD 再过一级 RC 滤波，TP4054 通过磁吸触点充电。偏置环在 ngspice 里最差有 57° 相位裕度，这也是为什么每个 pod 都要有自己的 bias 盘，而不是整条手环共用一个。把链路压成一行：**8 组电极 → 20-pin FPC → ADS1298 → nRF52832 → BLE 5 2M → USB dongle → 主机 .npz**。

![主板正面](/uploads/neurband/neurband-board-top.webp)

*主板正面：大芯片是 ADS1298，右侧是 nRF52832，下方是 FPC 座和电源部分。图片：jlcjak / NeurBand*

![主板背面](/uploads/neurband/neurband-board-bottom.webp)

*主板背面：电池/5V 焊盘、SWD 和 rev C 标记；板子只有 28.7×27mm。图片：jlcjak / NeurBand*

主板四层、单面贴装，FPC 座、电池焊盘和 SWD 都在同一面，装配时不用翻板；外壳也尽量按单材料打印，盖子上的蓝色 logo 可以单独双色。干电极不用导电膏，但汗、毛发和压力会直接改接触阻抗；作者在 `signal_chain.md` 里把干接触阻抗、工频拾取、采样和 BLE 吞吐都列成了 bench gate，过了才继续。

## 为什么是 8 通道

前臂肌肉是叠在一起的，单通道很难把指浅屈肌、指深屈肌、尺侧腕屈肌这些分开。作者用 3D 有限差分前臂模型（骨、肌肉、脂肪、皮肤、各向异性肌肉）算 8 个通道的 lead field，再让运动单位动作电位在模型里传播；结果是 8 通道对单块肌肉的分离度在 98–100%，pad 大小、间距、手环旋转角度也都做了量化。这个模型比“先焊一块板再试”更省时间，也解释了 P–N 为什么是 20mm。

![电极 flex 的 3D 图](/uploads/neurband/neurband-flex.webp)

*8 组、24 个 6.5mm 金盘，P–N 间距 20mm；flex 是 2 层 polyimide，带 GND 屏蔽。图片：jlcjak / NeurBand*

![电极 flex 原理图](/uploads/neurband/neurband-flex-schematic.webp)

*flex 原理图：8 个 pod 的 P/bias/N 盘，20-pin 尾巴进主板 J1；所有 bias 盘共用一条 BIAS_E。图片：jlcjak / NeurBand*

## 外壳和 spring fin

机械部分是两件式：tub 加滑盖，31×36mm，lugs 间距 44.4mm，电极面到顶 11.75mm；表带是 22mm 尼龙，QuickFit 结构，能戴到约 162mm 腕围。电极 flex 先贴在打印的 bonding tray 上，再把 pod 压上去；pod 的 spring fin 提供压力。rev C2 把手环放在手腕内侧（palm side），手端朝手。作者说 lug 拉力和 spring fin 的长期磨损还没测。

![pod 和 flex 的装配](/uploads/neurband/neurband-pod.webp)

*pod 内部：flex 从 pod 底下穿过，两侧 spring fin 下压；中间是 bias 盘。图片：jlcjak / NeurBand*

![前臂模型和 8 通道灵敏度](/uploads/neurband/neurband-skin-map.webp)

*前臂模型里的运动单位动作电位，以及 8 个双极通道的响应；8 通道对单块肌肉的分离度 98–100%。图片：jlcjak / NeurBand*

## 哪些已经跑起来，哪些还没验证

项目现在 rev C 板子已经打样并运行，rev C2 外壳 11 月 28 日打印，正在戴。仓库里没有 LICENSE 文件——代码、KiCad、FreeCAD 都能下载，但默认版权仍在作者手里，商用或再分发前需要再确认。安全方面：只能电池供电，电极贴皮肤时不要接充电器、USB、调试器或接地仪器；这是研究原型，不是医疗设备。

仓库里还有一套完整的主机侧：BLE 录制、实时 EMG+IMU Web app、CTC 打字 ML、Meta 数据集读取、质量门限和合成数据；没有硬件也能跑 `python3 -m analysis synth`。信号链、前臂模型、数据/模型三份 science 文档都在仓库，连偏置环 57° 相位裕度这种细节都没藏。

它现在还不是能买到的产品：rev C2 的打印件、拉力、长期佩戴都没验证；8 通道能解多少手势，要看训练数据和使用姿势；干电极的阻抗会随出汗、毛发、压力变化。

[![NeurBand 产品图](/uploads/neurband/neurband-video.webp)](https://github.com/jlcjak/neurband/blob/main/docs/media/turntable_r2.mp4)

*▶ 1080×1350 转台视频（MP4，GitHub），点图片打开。*
