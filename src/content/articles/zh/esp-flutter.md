---
title: "Github上硬核嵌入式项目之——70 克的仿生蝴蝶，靠两颗舵机飞，PCB 只有 68×35mm"
description: "XIAO ESP32-C3、两颗 7.4V 数字舵机、50 颗 LED，以及一块 68×35mm 的 4 层飞行控制板：ESP-FLUTTER 把扑翼机做成了能复刻的周末项目。"
locale: zh
translationKey: esp-flutter
pubDate: '2026-12-11'
category: open-source
series: open-hardware
contentType: deep
tags:
- ESP-FLUTTER
- ESP32-C3
- 扑翼机
- 舵机
- 开源硬件
draft: false
sourceUrl: https://github.com/maximagination1/ESP-FLUTTER
author: EmbeddedNote
seoTitle: "ESP-FLUTTER：70 克仿生蝴蝶，XIAO ESP32-C3 + 两颗舵机"
seoDescription: "仓库只有固件和 Web App，硬件在作者官方教程里：XIAO ESP32-C3、2S 电池、MP2307、SI2300、50 颗 0805 LED，整机 70 克。"
---

ESP-FLUTTER 不是 Flutter 框架，是一只会飞的机器蝴蝶。它没有螺旋桨，靠两颗舵机带动碳纤维骨架和塑料薄膜翅膀，翅膀边缘串了 50 颗 0805 LED，夜里飞起来像一片会动的发光叶子。主控是 Seeed XIAO ESP32-C3，手机连上它的 Wi-Fi 就能用浏览器控制，也可以接 ELRS 接收机或 ESP-NOW 遥控器。整机约 70 克，作者 Max Imagination 把固件放在 GitHub，硬件图纸和 BOM 放在项目文件夹里。

![手机上的控制器](/uploads/esp-flutter/espflutter-controller.webp)

*手机浏览器里的 Controller 面板：左边摇杆控制油门和转向，上面是电压、飞行计时和模式。图片：仓库 README*

## 70 克，没有螺旋桨

XIAO ESP32-C3 负责舵机信号、Wi-Fi、电池监测和灯光，外接 T 天线。两颗舵机是 ServoMy SDS1601，180°、7.4V 空心杯数字舵机，60° 行程 0.08 秒；作者特别提醒不要用普通 5–6V 金属齿轮舵机，速度不够。电池是 2S LiPo，约 200mAh，整机 70 克，官方教程里实测能飞约 5 分钟，遥控距离约 25 米。XIAO 的 GPIO 不多，但分得很紧：D0/D1 舵机、D2 电池、D3 灯带、D6/D8 状态灯、D9/D10 ELRS，刚好够用。

| 主要器件 | 型号 / 作用 |
| --- | --- |
| 主控 | Seeed XIAO ESP32-C3，Wi-Fi + 外接天线 |
| 舵机 | 2× ServoMy SDS1601，180°，7.4V |
| 电源 | 2S LiPo，约 200mAh；MP2307 降压到 5V |
| 电池检测 | 51kΩ / 20kΩ 分压，进 D2 |
| 灯光 | 50× 0805 LED，SI2300 N-MOSFET 驱动 |
| 遥控 | 手机 Web App、ELRS/CRSF、ESP-NOW |
| PCB | 4 层、1mm，约 68×35mm |

## 4 层板，电源和驱动都塞进去

PCB 版把 ESP32-C3、MP2307 降压、电池分压、SI2300 MOSFET、舵机和灯带接口、ELRS 串口、可选的 I2C 传感器全放在一块 68×35mm 的 4 层板上。原理图里左边是电池输入和分压，中间是 XIAO，右边是左右舵机、ELRS 和 I2C，下面是 MP2307 和灯带 MOSFET。板子 1mm 厚，打样 5 片加钢网只要十几美元，作者的成本是 PCB 版约 88 美元、模块版约 86 美元。

![PCB 原理图](/uploads/esp-flutter/espflutter-schematic.webp)

*飞行控制板原理图：XIAO ESP32-C3、MP2307、电池分压、SI2300、舵机/灯带接口和 ELRS。图片：Elektor / Max Imagination*

![装好的 PCB 版机身](/uploads/esp-flutter/espflutter-pcb.webp)

*PCB 版机身：4 层板直接卡进 3D 打印框架，前面是两颗舵机，后面是电池和天线。图片：Elektor / Max Imagination*

![PCB 裸板](/uploads/esp-flutter/espflutter-pcb-bare.webp)

*PCB 裸板：68×35mm、4 层、1mm 厚，XIAO 直接贴在板子中间，舵机和灯带接口排在两边。图片：Elektor / Max Imagination*

## 控制链路

手机连 `Butterfly_RC`，密码 `12345678`，浏览器打开 `192.168.4.1`，Controller 页面用摇杆控制，Preferences 里调舵机中位、上下振幅、频率、波形、转向补偿和低压保护。接 ELRS 时，接收机 TX/RX 接 D9/D10；用 ESP-NOW 就省掉接收机，但遥控器要加一个 ESP32 转发。

固件是 Arduino + PlatformIO，主循环 1ms 一次，`updateWingMotion()` 用 `micros()` 算相位和 deltaTime，输出左右舵机的 PWM；默认 50Hz 刷新，SDS1601 可以到 333Hz；作者通常把扑翼频率放在 4Hz 左右，代码里的硬上限是 7Hz。转向不是方向舵，而是让左右翅膀的振幅不一样：一边大、一边小，机身就偏过去；代码里还有转向曲线、死区、斜坡和回中。低压保护会锁控制，灯带闪红。固件还带 Cruise/Sport/Hover 三个 profile、sine/triangle 两种波形和 Perch 停栖模式；2S 的低压阈值作者用 7.0–7.2V，触发后锁控制。

![Preferences 页面](/uploads/esp-flutter/espflutter-preferences.webp)

*Preferences：舵机微调、上下振幅、舵机频率、扑翼频率、脉宽和低压阈值都在这里。图片：仓库 README*

![零件全家福](/uploads/esp-flutter/espflutter-parts.webp)

*零件全家福：碳纤维杆、薄膜翅膀、0805 LED、舵机、2S 电池、降压板和 3D 打印件。图片：Elektor / Max Imagination*

## 它不是玩具，但也不是成品

这东西对新手不友好：翅膀要自己裁碳杆、蒙薄膜、焊 50 颗 LED，重心和舵机中位要一点点试；作者自己也是摔了几次才调好。Hover 只是一个调参 profile，不是自动定高；机上没有 IMU 闭环，风一大就明显吃力。固件源码公开，但许可证是 PolyForm Noncommercial 1.0.0，商用要作者书面授权；3D 文件在 Cults3D 付费，Gerber 和 BOM 免费。拿它当周末项目可以，拿它当消费级产品还差得远。

![飞行中的 ESP-FLUTTER](/uploads/esp-flutter/espflutter-flying.webp)

*飞行中的机器蝴蝶：没有螺旋桨，靠翅膀扑动产生升力。图片：Elektor / Max Imagination*

**GitHub：** https://github.com/maximagination1/ESP-FLUTTER

**制作视频：** https://youtu.be/5Le4I-1Pf9I

**License：** 固件 PolyForm Noncommercial 1.0.0；商用需授权。

## 相关

- [Pi.MX8：兼容树莓派 CM4 的 i.MX 8M Plus 核心板](/zh/articles/pi-mx8/)
- [STM32-Mavlink：一块 STM32F103 给 Pixhawk 当 MAVLink 副驾](/zh/articles/stm32-mavlink/)
