---
title: "Pi.MX8: A CM4-Compatible i.MX 8M Plus Module with a Beautiful PCB Layout"
description: "A 55 × 40 mm, 200-pin compute module that keeps the Raspberry Pi CM4 outline and puts NXP's i.MX 8M Plus behind a 10-layer 2+N+2 HDI stackup."
locale: en
translationKey: pi-mx8
pubDate: '2026-12-11'
category: open-source
series: open-hardware
contentType: deep
tags:
- Pi.MX8
- i.MX 8M Plus
- Raspberry Pi CM4
- HDI
- Open Hardware
draft: false
sourceUrl: https://github.com/OV-Tech-GmbH/Pi.MX8
author: EmbeddedNote
seoTitle: "Pi.MX8: CM4-Compatible i.MX 8M Plus Module"
seoDescription: "Pi.MX8 fits i.MX 8M Plus, LPDDR4, eMMC, Wi-Fi and a GbE PHY into 55 × 40 mm, using a 10-layer 2+N+2 HDI stackup and a CM4-compatible connector."
---

The Raspberry Pi CM4 turned a compute module into a de facto standard: 55 × 40 mm, four 3.2 mm mounting holes, two 100-pin board-to-board connectors on 0.4 mm pitch, and a 2 mm mated height. Plenty of “CM4-compatible” modules stop at making the pins fit. Pi.MX8, from OV Tech, redraws the mechanical, electrical and PCB design around NXP's i.MX 8M Plus and still fits the same envelope. The repository was published in April 2026; the electronics are licensed CERN-OHL-S-2.0.

![The Pi.MX8 module](/uploads/pi-mx8/pimx8-board.webp)

*55 × 40 mm, four 3.2 mm mounting holes, and two 100-pin 0.4 mm board-to-board connectors. The SoC, LPDDR4, eMMC and Wi-Fi module sit on the top side. Image: OV Tech GmbH / Pi.MX8.*

## What is on the module

| Item | Details |
| --- | --- |
| SoC | NXP i.MX 8M Plus: 4× Cortex-A53 up to 1.8 GHz, Cortex-M7 up to 700 MHz, 2.3 TOPS NPU |
| Memory | 32-bit LPDDR4, 1/2/4/8 GB |
| Storage | eMMC 8/16/32 GB; 32 MB QSPI NOR (IS25WP256D) |
| PMIC | PCA9450, 11 rails, two-phase buck for the A53 cores |
| Ethernet | LAN8840 GbE PHY, IEEE 1588v2 and SyncE |
| Wireless | Murata LBEE5PK2BC, Wi-Fi 2.4/5 GHz and Bluetooth 5.2 |
| Expansion | PCIe Gen3 x1, optional Coral Edge TPU |
| Connectors | 2 × 100-pin, 0.4 mm pitch, 2 mm mated height |

The i.MX 8M Plus is not a pin-for-pin BCM2711 replacement. It gives the module its own mix of media interfaces and industrial features, but the CM4 outline means existing carriers, heatsinks and enclosures are at least mechanically in scope. The GPIO section follows the CM4 ALT0 function set; the rest of the pinout is the i.MX 8M Plus.

![Pi.MX8 block diagram](/uploads/pi-mx8/pimx8-block.webp)

*Block diagram: connectors A and B on either side, i.MX 8M Plus in the centre, with PMIC, LPDDR4, eMMC, PHY, Wi-Fi and Coral around it. Image: OV Tech GmbH / Pi.MX8.*

## Ten layers, 2+N+2

The board uses a 10-layer 2+N+2 HDI stackup, an IPC-2226 type III construction. TOP, L2, L7 and BOTTOM carry signals; L1, L3, L6 and L8 are ground planes; L4 and L5 are power planes. The power copper is only 18 µm thick, separated from the adjacent ground planes by 75 µm of prepreg, which also adds plane capacitance for the high-frequency end of the PDN.

The microvias are 0.08–0.15 mm laser-drilled and staggered rather than stacked, with at least 0.35 mm centre-to-centre offset. The SoC is on 0.5 mm pitch, so the fanout has to drop to 0.08 mm traces with 0.085 mm trace-to-pad clearance. The two board-to-board connectors sit on the back, with decoupling capacitors directly above them, which rules out ordinary through-hole vias in those areas. Almost the entire breakout has to happen through the HDI layers.

The routing order is deliberate: fanout first, then MIPI-CSI/DSI and LVDS, then PCIe, USB, HDMI and Ethernet, and finally SDIO, GPIO and RGMII. Return-path vias go in with every differential-pair layer change. A multiplexer shared by DSI and LVDS adds a long delay on one leg, so the layout uses X-signals to tune that path rather than adding a pile of serpentine.

![Pi.MX8 stackup and assembly](/uploads/pi-mx8/pimx8-stack.webp)

*Module, IO board, FPC and enclosure stack. The module itself is a 10-layer HDI board; the IO board sits underneath through the two B2B connectors. Image: OV Tech GmbH / Pi.MX8.*

There is a mechanical detail that is easy to miss. The module is fixed to an aluminium enclosure through four holes, and aluminium and FR4 expand at different rates, so the board warps as it warms up. Ceramic capacitors larger than 0603, without soft terminations, are kept at least 3.5 mm from the mounting holes so the stress does not crack them.

## The schematic is hierarchical

The Pi.MX8 schematic is not one giant sheet. A top-level page holds the SoC, the two B2B connectors and the functional blocks; the SoC itself is split across several sheets. Interfaces are colour-coded by voltage when they leave a page, 1.8 V and 3.3 V are distinct, and power nets are drawn thicker. Notes for configuration, naming and bring-up are placed next to the circuits instead of being kept in a separate document.

The IO board uses the same approach. The two B2B connectors break out 200 pins first, then USB and power, the SD card, HDMI and GbE each get their own page. The USB page shows the TPS25200 current limiter, the USB 2.0 HS hub, USB-C CC and ESD. The HDMI page uses a PCMF2HDMI2 for ESD and common-mode filtering plus a 5 V current limit. The Ethernet page carries the 7499111121AR MagJack, the LAN8840 RGMII pairs, centre taps and ESD arrays. Each page can be used on its own during bring-up.

![IO board top-level block diagram](/uploads/pi-mx8/pimx8-topblock.webp)

*Pi.MX8MP IO board top level: connector A and B on the sides, with USB + power, FPC daughterboard, SD, HDMI and GbE in between. Image: OV Tech GmbH / Pi.MX8.*

![B2B connector P1–P100 schematic](/uploads/pi-mx8/pimx8-b2b.webp)

*B2B connector P1–P100: Ethernet, GPIO, SD, I2C, UART, PCM, PCIe and CSI, colour-coded by interface voltage. Image: OV Tech GmbH / Pi.MX8.*

![USB and power schematic](/uploads/pi-mx8/pimx8-usb.webp)

*USB + power: USB-C, TPS25200 current limit, USB 2.0 HS hub, USB 2.0 CPU and uBoot settings. Image: OV Tech GmbH / Pi.MX8.*

![HDMI schematic](/uploads/pi-mx8/pimx8-hdmi.webp)

*HDMI 2.0a: PCMF2HDMI2 for ESD and common-mode filtering; the 5 V rail is current-limited by a TPS25200. Image: OV Tech GmbH / Pi.MX8.*

![Gigabit Ethernet schematic](/uploads/pi-mx8/pimx8-eth.webp)

*Gigabit Ethernet: 7499111121AR MagJack, LAN8840 RGMII, centre taps and ESD arrays. Image: OV Tech GmbH / Pi.MX8.*

## It is not a Raspberry Pi with a different SoC

Pi.MX8 matches the CM4 mechanical outline, connectors and electrical conventions, and the GPIO block follows the CM4 ALT0 functions, so many existing carriers should at least power up. It is not a drop-in replacement for every CM4 design. The CM4 has two HDMI outputs; the i.MX 8M Plus has one, and the author does not add a DSI-to-HDMI bridge. Dual-display carriers need their own solution. Wi-Fi/BLE, eMMC and the Coral Edge TPU are assembly variants, not fitted to every board.

The IO board is Rev 0.1 and the module is Rev 0.3. The PDFs label the design as R&D, not production. The 3D renders, IO board photos, schematics and PDFs are downloadable, but the mechanical and firmware parts are still marked “upcoming”. This is a platform for custom carriers, industrial gateways and edge AI devices, or for studying how a 10-layer HDI board breaks out 200 pins in 55 × 40 mm. Treating it as a plug-in Raspberry Pi replacement undersells what it is.

![Pi.MX8 module and IO board](/uploads/pi-mx8/pimx8-io.webp)

*The module on its IO board: USB-C power, two USB-A ports, GbE, HDMI, microSD, and an FPC for PCIe, 5 V/3.3 V and CSI. Image: OV Tech GmbH / Pi.MX8.*

## Sources

- [Pi.MX8 repository](https://github.com/OV-Tech-GmbH/Pi.MX8)
- [Pi.MX8 Module Rev 0.3 PDF](https://github.com/OV-Tech-GmbH/Pi.MX8/blob/main/01_Electronics/PiMX8MP_r0.3_release/DOC/Pi.MX8%20Module%20Rev%200.3.pdf)
- [PiMX8MIO Rev 0.1 PDF](https://github.com/OV-Tech-GmbH/Pi.MX8/blob/main/01_Electronics/PiMX8MIO_r0.1_release/DOC/PiMX8MIO%20Rev%200.1.pdf)
- [Altium Pi.MX8 design series: board layout part 1](https://resources.altium.com/p/pimx8-project-chapter-three)

*Images are from the repository's 3D renders and PDF schematic pages. The electronics are CERN-OHL-S-2.0; mechanical and firmware files are listed as forthcoming. Module Rev 0.3 and IO board Rev 0.1 are R&D.*

## Related

- [ESP-FLUTTER: A 70 g Bionic Butterfly on Two Servos](/en/articles/esp-flutter/)
- [STM32-Mavlink: An STM32F103 Co-Pilot for Pixhawk](/en/articles/stm32-mavlink/)
