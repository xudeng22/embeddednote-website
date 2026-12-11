---
title: "ESP-FLUTTER: A 70 g Bionic Butterfly on Two Servos and a 68 × 35 mm PCB"
description: "An ESP32-C3, two 7.4 V digital servos, 50 LEDs and a 68 × 35 mm four-layer board: the hardware and firmware behind a flapping-wing RC butterfly."
locale: en
translationKey: esp-flutter
pubDate: '2026-12-11'
category: open-source
series: open-hardware
contentType: deep
tags:
- ESP-FLUTTER
- ESP32-C3
- Ornithopter
- Servo
- Open Hardware
draft: false
sourceUrl: https://github.com/maximagination1/ESP-FLUTTER
author: EmbeddedNote
seoTitle: "ESP-FLUTTER: 70 g Bionic Butterfly on Two Servos"
seoDescription: "ESP-FLUTTER uses a XIAO ESP32-C3, two SDS1601 servos, a 2S LiPo and a 68 × 35 mm four-layer board to fly a 70 g flapping-wing butterfly."
---

ESP-FLUTTER is not a Flutter app. It is a flying machine: a 70 g bionic butterfly with no propellers, two servos driving carbon-fibre wings covered in plastic film, and 50 0805 LEDs along the wing edges. The controller is a Seeed Studio XIAO ESP32-C3. A phone connects to its Wi-Fi access point and opens a browser joystick; an ELRS receiver or an ESP-NOW transmitter can take over instead. Max Imagination published the firmware on GitHub and the hardware files through the project folder linked from the build guide.

![The Controller web app on a phone](/uploads/esp-flutter/espflutter-controller.webp)

*The Controller page: a joystick for throttle and steering, with voltage, flight timers and mode controls above it. Image: repository README.*

## 70 grams, no propellers

The XIAO ESP32-C3 handles the servo signals, Wi-Fi, battery monitoring and lighting, with an external T antenna. The servos are ServoMy SDS1601 180° 7.4 V coreless digital units, specified at 60° in 0.08 s. The author warns against ordinary 5–6 V metal-gear servos; they are too slow for the wing. The battery is a 2S LiPo of about 200 mAh. The finished butterfly weighs about 70 g and, in the official build, flies for around five minutes with about 25 m of usable radio range.

| Part | Details |
| --- | --- |
| MCU | Seeed XIAO ESP32-C3, Wi-Fi and external antenna |
| Servos | 2× ServoMy SDS1601, 180°, 7.4 V |
| Power | 2S LiPo, about 200 mAh; MP2307 buck to 5 V |
| Battery sense | 51 kΩ / 20 kΩ divider into D2 |
| Lighting | 50× 0805 LEDs, SI2300 N-MOSFET |
| Control | Phone web app, ELRS/CRSF, ESP-NOW |
| PCB | Four layers, 1 mm, about 68 × 35 mm |

The XIAO does not have many GPIOs, but the assignment is tight: D0/D1 for the servos, D2 for battery voltage, D3 for the wing LEDs, D6/D8 for status and low-battery LEDs, and D9/D10 for the ELRS UART.

## A four-layer board with the power and driver on it

The PCB version puts the ESP32-C3, the MP2307 buck converter, the battery divider, the SI2300 MOSFET, the servo and LED connectors, the ELRS UART and an optional I2C sensor on one 68 × 35 mm four-layer board. In the schematic, the battery input and divider sit on the left, the XIAO in the middle, the two servos, ELRS and I2C on the right, and the MP2307 and LED MOSFET along the bottom.

The board is 1 mm thick. Five pieces plus a stencil cost a little over $13 excluding shipping, and the author puts the complete build at about $88 for the PCB version and $86 for the modular version. The 3D-printed parts are sold on Cults3D; the Gerbers, BOM and wiring diagrams are in the free project folder.

![Flight-controller schematic](/uploads/esp-flutter/espflutter-schematic.webp)

*Flight-controller schematic: XIAO ESP32-C3, MP2307, battery divider, SI2300, servo and LED connectors, and ELRS. Image: Elektor / Max Imagination.*

![Assembled PCB body](/uploads/esp-flutter/espflutter-pcb.webp)

*The PCB body: a four-layer board clipped into the printed frame, with the two servos at the front and the battery and antenna at the rear. Image: Elektor / Max Imagination.*

![Bare flight-controller PCB](/uploads/esp-flutter/espflutter-pcb-bare.webp)

*The bare board: 68 × 35 mm, four layers, 1 mm thick, with the XIAO in the centre and the servo and LED connectors on the edges. Image: Elektor / Max Imagination.*

## How it is controlled

The butterfly creates a Wi-Fi access point called `Butterfly_RC` with the password `12345678`. Open `192.168.4.1`, and the Controller tab gives you a joystick; the Preferences tab sets servo trims, upper and lower wing amplitude, servo refresh rate, flap frequency, waveform, steering compensation and the low-voltage cutoff. For ELRS, the receiver's TX/RX go to D9/D10. ESP-NOW removes the receiver, but the radio needs an ESP32 translator in the JR bay.

The firmware is Arduino and PlatformIO. The main loop runs every millisecond; `updateWingMotion()` uses `micros()` to advance phase and deltaTime and writes the two servo PWM channels. The default servo frame is 50 Hz, the SDS1601 can run at 333 Hz, and the author runs the flap around 4 Hz; the firmware allows up to 7 Hz. Steering is not a rudder: the code makes one wing's amplitude larger than the other, so the body yaws. There are steering curves, a deadband, a slew limit and a return-to-centre path. The low-voltage failsafe locks the controls and flashes the LED.

![Preferences page](/uploads/esp-flutter/espflutter-preferences.webp)

*Preferences: servo trims, upper and lower amplitude, servo frequency, flap frequency, pulse limits and the low-voltage threshold. Image: repository README.*

![Parts laid out for the build](/uploads/esp-flutter/espflutter-parts.webp)

*The parts: carbon rods, wing film, 0805 LEDs, servos, 2S packs, the buck board and printed parts. Image: Elektor / Max Imagination.*

## It flies, but it is not a product

The build is not beginner-friendly. You cut and glue the carbon frame, stretch and bond the wing film, solder 50 LEDs, and tune the centre of gravity and servo centres by trial. The author crashed a few times before getting it right. Hover is a tuning profile, not an altitude-hold mode; there is no IMU loop, so wind is a real limit.

The firmware is public, but the licence is PolyForm Noncommercial 1.0.0. Commercial use needs written permission. The 3D files are paid on Cults3D; the Gerbers, schematics and BOM are free. It is a serious weekend project, not a consumer aircraft.

![ESP-FLUTTER in flight](/uploads/esp-flutter/espflutter-flying.webp)

*In flight: no propellers, just flapping wings. Image: Elektor / Max Imagination.*

## Sources

- [ESP-FLUTTER repository](https://github.com/maximagination1/ESP-FLUTTER)
- [Official build video](https://youtu.be/5Le4I-1Pf9I)
- [Elektor build guide](https://www.elektormagazine.com/labs/make-an-esp32-rc-bionic-butterfly-that-flies-esp-flutter)

*The two web-app screenshots come from the repository README. The hardware, schematic and flight photos are from the author's official Elektor build guide, not AI-generated. Firmware licence: PolyForm Noncommercial 1.0.0.*

## Related

- [Pi.MX8: An i.MX 8M Plus Module in a CM4 Footprint](/en/articles/pi-mx8/)
- [STM32-Mavlink: An STM32F103 Co-Pilot for Pixhawk](/en/articles/stm32-mavlink/)
