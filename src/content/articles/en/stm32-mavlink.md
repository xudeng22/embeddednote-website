---
title: "STM32-Mavlink: An STM32F103 MAVLink Co-Pilot for Pixhawk"
description: "A bare-metal STM32F103RCT6 hangs off a Pixhawk V6X TELEM2 port, parses MAVLink 2 telemetry and sends 20 Hz Offboard velocity setpoints with hard-coded safety limits."
locale: en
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
seoTitle: "STM32-Mavlink: STM32F103 MAVLink Co-Pilot for Pixhawk"
seoDescription: "STM32F103RCT6 on Pixhawk V6X TELEM2: MAVLink 2 at 921600, DMA plus IDLE receive, 20 Hz Offboard setpoints and multiple return-to-zero safety limits."
---

Using an STM32 as a flight controller is not unusual. Using one as a co-pilot for a Pixhawk is more interesting. epcellic's STM32-Mavlink puts an STM32F103RCT6 on the Pixhawk V6X TELEM2 port, runs MAVLink 2 at 921600 baud, and registers as an independent component: `system_id=2`, `component_id=191`, an onboard computer from PX4's point of view. The project was published in September 2026. It is bare metal, uses the STM32 standard peripheral library, has no RTOS, and is small enough to read in an evening.

![CUAV Pixhawk V6X](/uploads/stm32-mavlink/stm32mav-pixhawk.webp)

*The CUAV Pixhawk V6X (V2). TELEM2 is the port the STM32 connects to. Image: repository README.*

The F103RCT6 is a 72 MHz Cortex-M3 with 256 KB of flash, 48 KB of RAM, an LQFP64 package and no FPU. Attitude quaternions have to run in software floating point, so the firmware avoids expensive math and leans on fixed-point logic and state machines rather than a large control law.

## Wiring is simple, getting it wrong is not

The STM32 uses USART3 on PB10/PB11 for the Pixhawk TELEM2 link, with DMA and IDLE interrupt reception. USART1 on PA9/PA10 goes to a USB-TTL adapter at 115200 for logs and commands. The OLED is on I2C PB8/PB9, and LED1 is on PA1. The author notes that the original Key2 button occupied PB11 and collided with USART3_RX, so the firmware does not initialise the button.

| Direction | STM32 pin | Connects to |
| --- | --- | --- |
| MAVLink TX/RX | PB10 / PB11 | Pixhawk V6X TELEM2 |
| Debug UART | PA9 / PA10 | USB-TTL, 115200 |
| OLED | PB8 / PB9 | Onboard I2C OLED |
| Status LED | PA1 | LED1 |

PX4 usually maps TELEM2 to `ttyS4`. Running 921600 baud over a random jumper wire is not a good idea; the DMA buffer and IDLE handling need to be sized so high-rate telemetry does not drop frames.

The data path in one line: **Pixhawk TELEM2 → USART3 (DMA + IDLE) → MAVLink parser → flight-data aggregation → USART1/OLED**. The other direction is **USART1 command → safety state machine → 20 Hz SET_POSITION_TARGET_LOCAL_NED → USART3 → Pixhawk**. There is no hardware schematic or PCB in the repository. The pin table and the firmware are the hardware description; this is a protocol and state-machine project, not a board-layout project.

## The receive path is not the hard part

The firmware feeds bytes into the official MAVLink parser and handles `HEARTBEAT`, `ATTITUDE`, `LOCAL_POSITION_NED`, `DISTANCE_SENSOR`, `SYS_STATUS`, `EXTENDED_SYS_STATE`, `HIGHRES_IMU` and `COMMAND_ACK`. It also tracks parse errors, hardware overruns and an estimate of lost packets. After the link recovers, it uses `MAV_CMD_SET_MESSAGE_INTERVAL` to request a higher rate for `LOCAL_POSITION_NED` and `DISTANCE_SENSOR`, with ACK confirmation and up to three retries.

The main loop is not an RTOS. It runs Poll → timeout check → command handling → rate request → send → display, with TIM4 providing a 1 ms timebase. USART3 DMA + IDLE does the reception, and the main loop only consumes completed frames. USART1 accepts `SP_ON` / `SP_OFF`, `TEST_ON` / `TEST_OFF`, `VX+` / `VX-` / `VY+` / `VY-`, `STOP`, `status` (the firmware also accepts `状态`), `Q` and `V`, and prints a status summary at 1 Hz.

![The bench drone](/uploads/stm32-mavlink/stm32mav-drone.webp)

*A bench-test quad: the STM32 sits next to the Pixhawk, with the propellers removed. Image: repository README.*

## The safety state machine is the interesting part

The send side runs `SET_POSITION_TARGET_LOCAL_NED` at 20 Hz, but it is not “set a velocity and go”. The code has pre-send, ready, moving and return-to-zero states. Single-axis speed is capped at 0.10 m/s, acceleration at 0.20 m/s², `vz` and `yaw_rate` are held at zero, only one axis can move at a time, and a command automatically returns to zero after one second. After returning, the output is held at zero for at least three seconds. If any permission condition is not met, the output goes to zero immediately.

A bench-test macro, `BENCH_TEST_ALLOW_UNSAFE_MOTION`, allows the ramp logic to be tested while disarmed or outside Offboard mode. The README is explicit that it must be commented out before real flight. The repository also splits its documentation into stage A and stage B notes, with a quick test checklist, message-rate notes and diagnostic output.

![Flight-controller stack close-up](/uploads/stm32-mavlink/stm32mav-stack.webp)

*Close-up of the flight-controller stack: the Pixhawk, the STM32 adapter and a lot of jumper wires. This is still bench hardware. Image: repository README.*

## It is not a flying drone yet

The README calls the project a work in progress. Telemetry reception passed a 27-minute zero-error run; the independent component and the 20 Hz zero-velocity setpoint are done; USART1 command control of a single-axis timed slow motion passed on the bench. Altitude hold, the K230 vision serial link and the visual closed loop are not implemented. There has been no powered flight with propellers, only bench tests with the props removed.

That makes it a useful starting point for someone with a Pixhawk who wants an STM32 onboard computer without adopting ROS. The MAVLink receive path, the rate request and the safety state machine are separated into readable C files. It is much lighter than modifying PX4 directly for an indoor-positioning or vision-guidance experiment. It is not a production flight controller, and the code does not pretend otherwise.

## Sources

- [STM32-Mavlink repository](https://github.com/epcellic/STM32-Mavlink)
- [PX4 CUAV Pixhawk V6X documentation](https://docs.px4.io/main/en/flight_controller/cuav_pixhawk_v6x)

*All images are from the repository README. There is no PCB, schematic or flight video in the repository. The README says MIT, but there is no LICENSE file; confirm with the author before commercial use.*

## Related

- [Pi.MX8: An i.MX 8M Plus Module in a CM4 Footprint](/en/articles/pi-mx8/)
- [ESP-FLUTTER: A 70 g Bionic Butterfly on Two Servos](/en/articles/esp-flutter/)
