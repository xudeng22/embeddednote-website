---
title: "BetterSPICE: A Live SPICE Simulator That Runs While You Draw"
description: "A Rust simulation engine that runs in the browser and on the desktop, updates wires and scopes as you edit, and checks its results point by point against ngspice."
locale: en
translationKey: betterspice
pubDate: '2026-12-05'
category: tools
contentType: deep
tags:
- BetterSPICE
- SPICE
- Circuit Simulation
- ngspice
- Rust
- WebAssembly
- EDA
- LTspice
draft: false
sourceUrl: https://github.com/arwidcool/BetterSPICE
author: EmbeddedNote
seoTitle: "BetterSPICE: Live SPICE Circuit Simulator for Desktop and Browser"
seoDescription: "Inside BetterSPICE: a Rust and WebAssembly SPICE engine with live wire voltages, ngspice-verified analyses, 160,807 vendor models, MCU scripting and an AGPL-3.0 + Commons Clause licence."
---

Most SPICE workflows run in one direction: draw the schematic, export a netlist, start a simulation, wait for a result. BetterSPICE reverses the order. The circuit starts solving as soon as there is a source and a ground. Wires take the colour of their voltage, dots show current, and the scope updates while you edit. It is not a browser toy: the engine is written in Rust, compiled to WebAssembly for the browser and natively for the desktop, and the same schematic can run a full transient, AC or DC analysis with F5 before the result is compared point by point with ngspice.

The project is by arwidcool and started as the simulator for an EasyEDA Spark 2026 entry, a 15 V / 3 A power analyser. It was published in November 2026 and is now at version 1.0.0.

| Item | Details |
| --- | --- |
| Engine | Rust; MNA + Newton, device equations aligned with ngspice |
| Runs on | Browser via WASM, Windows/macOS/Linux desktop, `bspice` CLI |
| Live view | Voltage-coloured wires, current dots, scope updates while editing, about 144 fps |
| Analyses | Transient, AC, DC, operating point, noise, pole-zero, loop gain, FFT, parameter steps |
| Library | About 160,807 vendor models, 132 Part Wizard types, 1,000 examples |
| Import | KiCad, EasyEDA Pro, LTspice, Altium, Multisim, SPICE netlists |
| Licence | AGPL-3.0 + Commons Clause (source-available, not OSI open source) |

**GitHub:** https://github.com/arwidcool/BetterSPICE

![BetterSPICE live view, with a Sallen-Key high-pass filter running](/uploads/betterspice/betterspice-live.webp)

*A Sallen-Key high-pass filter running live: wire colour is voltage, dots are current, and the scope follows the edit. Image: arwidcool / BetterSPICE.*

## One engine, three places

The UI is Preact and TypeScript. Every edit, whether it comes from a hand drawing a wire, a script or an AI agent, becomes the same document op; the live engine follows each op in a Web Worker. The solver is `bs-engine`, a Rust crate: modified nodal analysis, Newton iteration, and device equations aligned with ngspice. The browser build uses `bs-wasm`; the desktop app can switch a large board to `bs-live`, the native engine. On a 578-part board, the native path is about 1.4× faster and stays frame-identical.

The live view and Simulate start from the same step and share the same equations, so at any given time they are solving the same point rather than two different approximations. Wire colours come from one 1 mV–1 kV scale: the same voltage always gets the same colour. Current dots swell into dashes as current rises. Change a capacitor or inductor while the circuit is running, and the engine keeps the capacitor voltage and inductor current instead of resetting the state; the slider ramps over run time, not one frame per jump. A heavy circuit switches to the native engine automatically, and the status bar names the engine, step size and render rate. Selecting any part shows its live voltage, current and power in the Inspector.

[![Digital buck converter with an MCU in the loop](/uploads/betterspice/betterspice-buck.webp)](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/digital-buck.gif)

*A digital PI loop regulating 12 V down to 5 V: U1 samples 20,000 times a second, runs the PI loop and sets a 100 kHz PWM. Click the image for the GIF. Image: arwidcool / BetterSPICE.*

## The live view and F5 share the same equations

`bspice verify` runs the same circuits through BetterSPICE and ngspice and compares them point by point. On 1.0.0, 455 circuits, 858 analyses and 5,767 signals pass. Of those signals, 4,647 are compared against ngspice and 1,120 against a closed form or a datasheet window. Transient results are required to stay within 0.1% of the signal's range; AC within 0.01 dB and 0.1°; DC and operating point at every point's tolerance.

The report also states what the number does not mean. Only about 5.8% of the model library has been checked against a datasheet; the rest is “works”, not “matches the datasheet”. PSpice-encrypted TI models need PSpice for TI, otherwise BetterSPICE falls back to fitted models. The macOS build has no real-user validation yet, and Linux GPU and Wayland use are untested. The pass count is about the engine against ngspice, not every vendor model against its maker's curve.

![Transient analysis of the same filter](/uploads/betterspice/betterspice-analysis.webp)

*The same schematic after F5: live view and Simulate use the same equations and the same starting step. Image: arwidcool / BetterSPICE.*

## Microcontrollers are interpreted, not compiled

The `mcu` part runs a small language inside the simulator, not a compiled ARM firmware image. GPIO, edge interrupts, ADC, DAC, PWM, timers, UART, I2C, SPI master and CAN are available. The ADC reads the actual pin voltage and the actual supply, so a sagging rail shows up in the reading.

Code can look like Arduino: `pinMode`, `digitalWrite`, `analogRead`, `every`, `on(BTN, FALLING, debounce: 20ms)`, and named pins. The Code tab allows breakpoints on line numbers; the circuit stops at that simulated time, and Step, Continue, Pause and the variable panel let you walk through the program. It is an interpreter, not a firmware build. The same tab can export an Arduino sketch or STM32 HAL file as a starting point for real hardware.

![Two MCUs talking over UART](/uploads/betterspice/betterspice-mcu-uart.webp)

*Two MCUs over UART: U1 sends a byte, U2 changes the LED brightness, and the Console shows the received value. Image: arwidcool / BetterSPICE.*

## 160,807 models and a pile of importers

The full desktop package contains 207,849 files and about 3 GB. The UI exposes about 160,807 vendor models from more than 70 manufacturers, including TI, ADI, Infineon, Vishay, Murata, Würth, Rohm and NXP. Each library has its own namespace, so a helper with the same name in two TI op-amp models does not overwrite the other.

Import covers KiCad 6–10, EasyEDA Pro, LTspice `.asc`, Altium `.SchDoc`/`.PrjPcb`, Multisim `.ms11`–`.ms14` and SPICE netlists. The 61 LTspice examples imported with the same connectivity as LTspice's own netlist. The import report marks each part as matched, approximated or not imported instead of pretending every symbol survived untouched. The Part Wizard has 132 part types, from a resistor to a stepper driver.

![Assign model dialog](/uploads/betterspice/betterspice-models.webp)

*Assign model: about 160,000 models, filtered by manufacturer, format and verified status, with the selected part's parameters on the right. Image: arwidcool / BetterSPICE.*

![LTspice astable multivibrator imported into BetterSPICE](/uploads/betterspice/betterspice-import.webp)

*An LTspice astable multivibrator imported and running with its symbols, wires, 2N3904s and models. Image: arwidcool / BetterSPICE.*

## Tolerance, examples and agents

`View > Tolerance band` shades the range a live trace takes with the parts at their tolerance limits: 1% for resistors, 10% for capacitors, 20% for inductors. Each corner gets its own worker, so the band does not run ahead of the main trace. Probes can be named, and the name and colour follow the trace into the scope, analyses, measurements, reports and agent tools. The Scope tab also has Bode, FFT and Logic views, and a probe can be dragged onto a net.

There are 17 calculators for dividers, filters, LC circuits, 555 timers, buck/boost converters, PCB trace width, vias and impedance. A calculated circuit can be placed back on the schematic and run for verification. The example library has 1,000 circuits in 40 categories, with 50 “common mistake vs correct version” pairs. `bspice mcp` exposes the same tools to Claude Code or another agent; edits happen on the schematic you have open, the Activity panel records each one, and `check_drawing` rejects shorts, wires through parts and net labels used in place of actual connections.

![Live tolerance band on an RC low-pass filter](/uploads/betterspice/betterspice-tolerance.webp)

*Tolerance band: a 200 Hz + 20 kHz input through an RC low-pass, with the shaded output range at the part limits. Image: arwidcool / BetterSPICE.*

[![Three-output flyback](/uploads/betterspice/betterspice-flyback.webp)](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/flyback.gif)

*A 24 V input, three-output flyback: +12 V, −12 V and +5 V share one core and one switch. Click the image for the GIF. Image: arwidcool / BetterSPICE.*

## What it is not

BetterSPICE is not a replacement for ngspice or LTspice at sign-off. The live view and Simulate agree, but vendor models, temperature, noise, convergence and extreme circuits still depend on the model and the settings. A larger library also means more “works” models that have not been checked against a datasheet. Auto step is capped at 50,000 steps, so a ring faster than that is left alone; the MCU is an interpreter, not compiled firmware.

The licence matters too. BetterSPICE is source-available under AGPL-3.0 with the Commons Clause. You can use it for free, including at work, modify it, and design and sell products with it. You cannot sell BetterSPICE itself, a modified version, or a paid service built on it. It is not OSI open source, and the vendor model library keeps each manufacturer's terms.

![AC sweep of the high-pass filter](/uploads/betterspice/betterspice-ac.webp)

*AC sweep of the same active high-pass filter: gain and phase. Image: arwidcool / BetterSPICE.*

## Engineering check

| Claim | What is behind it |
| --- | --- |
| Rust engine, MNA + Newton | `crates/bs-engine`, `CODEBASE.md` |
| 5,767 signals pass on 1.0.0 | `bspice verify`: 4,647 against ngspice, 1,120 against closed forms or datasheet windows |
| 160,807 vendor models | Repository library and README count |
| MCU is interpreted, not compiled | The `mcu` part is an interpreter; breakpoints and Arduino/STM32 HAL export are documented |
| AGPL-3.0 + Commons Clause | Repository `LICENSE`; source-available, not OSI open source |

What we did not verify: convergence on a real production design, extreme temperatures, EMC, every vendor model against its datasheet, or the full Mac/Linux desktop experience.

## Main modules

| Module | Role |
| --- | --- |
| `ui` | Preact + TypeScript editor, Inspector, Scope, Analysis |
| `bs-engine` | Rust engine: live, OP, TRAN, AC, DC, all devices |
| `bs-live` / `bs-wasm` | Native engine for large desktop boards / browser WASM engine |
| `bs-import` / `bs-models` | KiCad, EasyEDA, LTspice, Altium, Multisim import; vendor model conversion |
| `bs-cli` | `bspice` command line, MCP server, browser relay |

## Sources

- [BetterSPICE repository](https://github.com/arwidcool/BetterSPICE)
- [Browser app](https://app.bspicesim.com)
- [`docs/VERIFICATION.md`](https://github.com/arwidcool/BetterSPICE/blob/main/docs/VERIFICATION.md)
- [User manual](https://github.com/arwidcool/BetterSPICE/blob/main/docs/manual/BetterSPICE-User-Manual.pdf)
- [Digital buck GIF](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/digital-buck.gif)
- [Flyback GIF](https://github.com/arwidcool/BetterSPICE/blob/main/docs/readme/flyback.gif)

*Images and GIF frames are from the repository. BetterSPICE is source-available, not OSI open source.*
