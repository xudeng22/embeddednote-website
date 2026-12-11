---
title: "Github上硬核嵌入式项目之——一块 STM32F103 挂在 Pixhawk 上，给无人机当 MAVLink 副驾"
description: "STM32F103RCT6 从 Pixhawk V6X 的 TELEM2 接进去，跑 MAVLink 2、解析遥测、发 20Hz Offboard 速度设定值；代码不大，安全约束写得很细。"
locale: zh
translationKey: stm32-mavlink
pubDate: '2026-12-11'
category: open-source
contentType: deep
tags:
- STM32F103
- MAVLink
- Pixhawk
- PX4
- Offboard
draft: false
sourceUrl: https://github.com/epcellic/STM32-Mavlink
author: EmbeddedNote
seoTitle: "STM32-Mavlink：STM32F103 给 Pixhawk 当 MAVLink 副驾"
seoDescription: "STM32F103 接 Pixhawk V6X TELEM2，MAVLink 2 @ 921600，DMA + IDLE 收包，20Hz 速度设定值和多重安全回零。"
---

STM32 做飞控不稀奇，拿它给 Pixhawk 当“副驾”就有意思了。epcellic 的 STM32-Mavlink 用一块 STM32F103RCT6，从 Pixhawk V6X 的 TELEM2 口接进去，跑 MAVLink 2，921600 波特率，自己算一个独立组件：`system_id=2`、`component_id=191`，在 PX4 眼里就是一台机载计算机。项目 2026 年 9 月公开，裸机、SPL、无 RTOS，代码量不大，但把“接收遥测、请求频率、发速度设定值”这条链路走通了。

F103RCT6 是 72MHz Cortex-M3、256KB Flash、48KB RAM，LQFP64，没有 FPU；姿态四元数只能靠软件浮点，作者把能省的计算都省了。这也解释了为什么代码里到处是定点和状态机，而不是上来就做一条大控制律。

![CUAV Pixhawk V6X](/uploads/stm32-mavlink/stm32mav-pixhawk.webp)

*CUAV Pixhawk V6X（V2）：TELEM2 是这次 STM32 接进去的口。图片：仓库 README*

## 接线不复杂，难的是别接错

STM32 这边用 USART3 的 PB10/PB11 接 Pixhawk 的 TELEM2，DMA 加 IDLE 中断收数据；USART1 的 PA9/PA10 接 USB-TTL 到电脑，115200，用来打日志和收命令；OLED 走 I2C 的 PB8/PB9，LED 在 PA1。作者专门写了：原来 Key2 占 PB11，和 USART3_RX 冲突，所以工程干脆不初始化按键。PX4 里 TELEM2 通常映射到 `ttyS4`；921600 不是随便一根杜邦线都能跑，DMA 缓冲和 IDLE 中断得配合好，不然高波特率下很容易丢帧。

| 方向 | STM32 引脚 | 对端 |
| --- | --- | --- |
| MAVLink TX/RX | PB10 / PB11 | Pixhawk V6X TELEM2 |
| 调试串口 | PA9 / PA10 | USB-TTL，115200 |
| OLED | PB8 / PB9 | 板载 I2C OLED |
| 状态灯 | PA1 | LED1 |

把链路画成一行：**Pixhawk TELEM2 → USART3（DMA + IDLE）→ MAVLink 解析 → 飞行数据聚合 → USART1/OLED**；反方向是 **USART1 命令 → 安全状态机 → 20Hz SET_POSITION_TARGET_LOCAL_NED → USART3 → Pixhawk**。仓库里没有硬件原理图，也没有 PCB，只有这张接线表和代码；这不是一块“画板子”的项目，重点在协议和状态机。

![台架上的无人机](/uploads/stm32-mavlink/stm32mav-drone.webp)

*台架测试用的四轴：STM32 挂在 Pixhawk 旁边，测试时拆桨。图片：仓库 README*

![飞控栈近景](/uploads/stm32-mavlink/stm32mav-stack.webp)

*飞控栈近景：Pixhawk、STM32 转接板和一堆杜邦线；这套东西离“能飞”还差几次真机验证。图片：仓库 README*

## 代码的重点不是“能收”

接收走的是官方 MAVLink 解析器，逐字节喂进去，`HEARTBEAT`、`ATTITUDE`、`LOCAL_POSITION_NED`、`DISTANCE_SENSOR`、`SYS_STATUS`、`EXTENDED_SYS_STATE`、`HIGHRES_IMU`、`COMMAND_ACK` 都解析；同时统计解析错误、硬件溢出和丢包估计。链路恢复后，它会用 `MAV_CMD_SET_MESSAGE_INTERVAL` 主动把 `LOCAL_POSITION_NED`、`DISTANCE_SENSOR` 的频率要上来，带 ACK 确认和最多 3 次超时重试。

主循环不是 RTOS，顺序是 Poll → 超时检测 → 命令 → 频率请求 → 发送 → 显示，TIM4 给 1ms 时基；USART3 的 DMA + IDLE 负责收，主循环只搬已经收完的帧。USART1 这头有 `SP_ON` / `SP_OFF`、`TEST_ON` / `TEST_OFF`、`VX+` / `VX-` / `VY+` / `VY-`、`STOP`、`状态`、`Q` / `V`，1Hz 打印一次状态摘要。

发送侧是 20Hz 的 `SET_POSITION_TARGET_LOCAL_NED`，但它不是“直接给个速度就完事”。代码里有预发送、就绪、运动、回零几个状态；单轴速度上限 0.10 m/s，加速度上限 0.20 m/s²，`vz` 和 `yaw_rate` 恒 0，单轴互斥，动作 1 秒自动回零，回零后强制保持至少 3 秒；许可条件任一不满足，立即回零。台架测试还有一个 `BENCH_TEST_ALLOW_UNSAFE_MOTION` 宏，允许在未解锁、非 Offboard 状态下验证斜坡逻辑，作者明确写了“正式飞行前必须注释掉”。仓库里的文档按阶段 A/B 拆开，快速测试清单、频率请求说明、诊断输出都有，照着台架能复现，不是只丢一份源码上来。

## 它现在还不是一架能飞的无人机

README 写得很清楚：这是一份半成品。遥测接收做过 27 分钟零错误验证，独立组件和 20Hz 零速度 setpoint 完成，USART1 命令控制单轴定时低速运动也过了台架；但定高闭环、K230 视觉串口、视觉闭环都还没做，也没有带桨真机飞行验证。仓库里没有试飞视频，只有两张台架照片，这点作者自己也没藏。

这东西适合谁？适合手里有 Pixhawk、想把 STM32 当成机载协处理器、又不想一上来就碰 ROS 的人。它把 MAVLink 2 的收、发、频率请求和安全状态机拆成了能读的 C 文件，拿来做室内定点、视觉引导的前置验证，比在飞控里直接改 PX4 轻得多；但要拿它当成品飞控，还差得远。

**GitHub：** https://github.com/epcellic/STM32-Mavlink

**License：** README 写的是 MIT；仓库里没看到 LICENSE 文件，商用前最好和作者确认一下。

## 相关

- [Pi.MX8：兼容树莓派 CM4 的 i.MX 8M Plus 核心板](/zh/articles/pi-mx8/)
- [ESP-FLUTTER：70 克的仿生蝴蝶，靠两颗舵机飞](/zh/articles/esp-flutter/)
