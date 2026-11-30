---
title: "NeurBand: An 8-Channel Wristband That Reads Muscle Signals"
description: "An open, minimal sEMG wristband built around the ADS1298 and nRF52832: 24 dry electrodes on a flex, a 28.7 × 27 mm four-layer board, and a host-side gesture/typing pipeline."
locale: en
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
- EMG
- Open Hardware
- Wearables
draft: false
sourceUrl: https://github.com/jlcjak/neurband
author: EmbeddedNote
seoTitle: 'NeurBand: 8-Channel sEMG Wristband for Muscle Signals'
seoDescription: "Inside NeurBand, an open 8-channel sEMG wristband with dry gold electrodes, an ADS1298 front end, nRF52832 BLE, a 3D forearm model and a host-side gesture pipeline."
---

Meta's Neural Band made wrist-worn EMG a visible category, but there are still few designs that another engineer can actually copy. NeurBand, by jlcjak, is one attempt: eight bipolar sEMG channels, 24 dry electrodes, an ADS1298 front end and an nRF52832 radio on a 28.7 × 27 mm board, inside a 31 × 36 mm case.

It does not read nerves. It reads the electrical activity of forearm muscles. Eight channels separate the contributions of different muscles, and the host side turns that into gesture or typing models. The project was published in late October 2026. Rev C boards are built and running; the rev C2 housing was printed on 28 November and is being worn.

| Item | Details |
| --- | --- |
| Channels | 8 bipolar channels, 20 mm P–N spacing, plus a driven bias pad in every pod |
| Front end | TI ADS1298, 24 bit, gain 6, 4 kSPS, about 1.2 µVrms (20–150 Hz) |
| Radio | nRF52832, BLE 5 2M PHY, 2 kSPS × 8 ch, 16-bit stream |
| IMU | LSM6DSL, 208 Hz |
| Power | Protected 302030 LiPo, XC6206 3.3 V, TP4054 magnetic charging |
| Board | 28.7 × 27 mm, four layers, single-sided assembly |
| Enclosure | 31 × 36 mm, two pieces, 44.4 mm lug spacing, 11.75 mm from electrode face to top |
| Strap | 22 mm nylon, QuickFit pattern, up to about 162 mm wrist circumference |

**GitHub:** https://github.com/jlcjak/neurband

![NeurBand worn on the wrist](/uploads/neurband/neurband-hero.webp)

*The band sits on the palm side of the wrist, with the hand end toward the hand. The strap is 22 mm nylon. Image: jlcjak / NeurBand.*

## Electrodes first, then the board

The electrodes are not off-the-shelf dry electrodes. They are fabricated directly on a two-layer polyimide flex: 24 gold pads, 6.5 mm each, ENIG finish. The pads form eight groups, each with a P, a bias and an N pad. P–N spacing is 20 mm along the forearm.

Every middle pad in a group is a driven bias pad. The main board drives all of them together to hold the common mode steady; the flex reaches the board through a 20-pin FPC. Each electrode group sits under a printed pod, and two spring fins on the pod press the flex against the skin. Changing wrist size means sliding the pods and changing the strap, not reprinting the band.

![NeurBand module, exploded](/uploads/neurband/neurband-module.webp)

*From top to bottom: slide-on lid, LiPo cell, main board, bottom shell and electrode flex. Image: jlcjak / NeurBand.*

The signal chain is short, but every stage has a noise budget. The ADS1298 samples all eight channels simultaneously, which removes an external multiplexer and the time skew between channels. There are 16 × 10 kΩ input resistors, 24-bit conversion, gain 6 and 4 kSPS sampling. The nRF52832 sends 2 kSPS × 8 channels of 16-bit data over BLE 5 2M PHY; a Python host receives the packets and writes them to an `.npz` file. The LSM6DSL runs at 208 Hz and is there for motion and posture context, not for the EMG signal itself.

Power comes from a protected 302030 LiPo. An XC6206 makes 3.3 V, the analog supply gets an additional RC filter, and a TP4054 handles charging through magnetic contacts. The bias loop has a worst-case phase margin of 57° in ngspice, which is part of why every pod gets its own bias pad instead of sharing one along the whole band.

The chain in one line: **8 electrode groups → 20-pin FPC → ADS1298 → nRF52832 → BLE 5 2M → USB dongle → host `.npz`**.

![NeurBand main board, top side](/uploads/neurband/neurband-board-top.webp)

*Top side: the ADS1298 is the large IC on the left, the nRF52832 sits on the right, and the FPC connector and power section are along the bottom. Image: jlcjak / NeurBand.*

![NeurBand main board, bottom side](/uploads/neurband/neurband-board-bottom.webp)

*Bottom side: battery and 5 V pads, SWD, and the rev C marking. The board is only 28.7 × 27 mm. Image: jlcjak / NeurBand.*

The board is four layers with single-sided assembly. The FPC connector, battery pads and SWD header are all on the same face, so the board does not have to be flipped during assembly. The housing is designed around single-material printing; the blue logo on the lid is the only two-colour detail. Dry electrodes do not need conductive gel, but sweat, hair and contact pressure change the electrode impedance. The repository's `signal_chain.md` turns dry-contact impedance, mains pickup, sampling and BLE throughput into bench gates rather than assumptions.

## Why eight channels

Forearm muscles overlap. A single pair of electrodes struggles to separate flexor digitorum superficialis, flexor digitorum profundus and flexor carpi ulnaris, especially when the hand posture changes. The project uses a 3D finite-difference model of the distal forearm, with bone, muscle, fat, skin and anisotropic muscle, to compute the lead field of all eight channels and propagate motor-unit action potentials through the volume.

The model puts single-muscle separation at 98–100% with eight channels, and quantifies how pad size, spacing and band rotation affect that number. It is a cheaper way to choose the electrode geometry than building several boards and testing them by hand, and it explains why P–N spacing is 20 mm rather than an arbitrary number.

![The electrode flex, 3D view](/uploads/neurband/neurband-flex.webp)

*Eight groups, 24 gold pads, 6.5 mm each, 20 mm P–N spacing. The flex is two-layer polyimide with a ground shield. Image: jlcjak / NeurBand.*

![Electrode flex schematic](/uploads/neurband/neurband-flex-schematic.webp)

*Flex schematic: the P, bias and N pads for all eight pods, a 20-pin tail into the main-board J1, and one shared BIAS_E line. Image: jlcjak / NeurBand.*

## The case and the spring fins

The enclosure is a two-piece tub plus slide-on lid, 31 × 36 mm, with 44.4 mm lug spacing and 11.75 mm from the electrode face to the top. The strap is 22 mm nylon in a QuickFit pattern, which fits wrists up to about 162 mm in this build; larger wrists need a longer two-piece strap.

The flex is first taped to a printed bonding tray, then the pods are pressed onto it. The spring fins on the pods provide contact pressure. Rev C2 puts the case on the palm side of the wrist, with the hand end toward the hand. The author notes that lug pull strength and long-term wear of the printed spring fins have not been tested yet.

![Pod and flex assembly](/uploads/neurband/neurband-pod.webp)

*Inside a pod: the flex passes underneath, the two spring fins press down, and the middle pad is the bias electrode. Image: jlcjak / NeurBand.*

![Forearm model and eight-channel sensitivity](/uploads/neurband/neurband-skin-map.webp)

*A motor-unit action potential in the forearm model and the response of the eight bipolar channels. Eight channels separate single muscles at 98–100%. Image: jlcjak / NeurBand.*

## What is built, and what is not

Rev C boards have been fabricated and are running. The rev C2 housing was printed on 28 November and is being worn. The repository has no `LICENSE` file: the code, KiCad and FreeCAD sources are downloadable, but copyright remains with the author by default, so commercial use or redistribution needs a conversation first.

The safety note is explicit. Wear the band only on its own battery. Do not connect a charger, USB cable, debugger or grounded instrument while the pads are on skin. This is a research prototype, not a medical device.

The host side is more complete than a typical demo. It includes a BLE recorder, a live EMG + IMU web app, a CTC typing ML stack, a reader for Meta's open datasets, quality gates and synthetic data. The full pipeline can run without hardware via `python3 -m analysis synth`. The repository also carries the signal-chain, forearm-model and data/model notes, down to details such as the 57° bias-loop phase margin.

[![NeurBand product render](/uploads/neurband/neurband-video.webp)](https://github.com/jlcjak/neurband/blob/main/docs/media/turntable_r2.mp4)

*▶ 1080 × 1350 turntable video (MP4, GitHub). Click the image to open it.*

The project is not a product yet. The rev C2 print, lug pull strength and long-term wear are unverified; how many gestures eight channels can decode depends on the training data and the user's posture; dry-electrode impedance changes with sweat, hair and pressure. It is, however, a complete public record of how an eight-channel sEMG wristband is put together, from the board and flex to the case, firmware and host models.

## Engineering check

| Claim | What is behind it |
| --- | --- |
| 8 bipolar sEMG channels, 20 mm P–N | Electrode flex schematic and `docs/rev_c/README.md` |
| 24 dry 6.5 mm ENIG pads | Flex layout and render; eight groups of P/bias/N |
| ADS1298 at 24 bit, gain 6, 4 kSPS | Main-board schematic and README |
| nRF52832 BLE 5 2M, 2 kSPS × 8 ch | Firmware and README data path |
| 98–100% single-muscle separation | 3D finite-difference forearm model; simulation, not a clinical study |
| 57° bias-loop phase margin | ngspice simulation in `sim/` |
| Rev C running, rev C2 printed | Author's build notes; long-term wear not tested |
| No LICENSE file | Repository root; commercial reuse needs the author's permission |

What we did not verify: a physical unit, electrode impedance on real skin, long-term wear, lug strength, gesture accuracy, battery life, EMC or production yield. The article is based on the repository, its design notes and the published renders.

## Sources

- [NeurBand repository](https://github.com/jlcjak/neurband)
- [`docs/rev_c/README.md`](https://github.com/jlcjak/neurband/blob/main/docs/rev_c/README.md)
- [`docs/science/signal_chain.md`](https://github.com/jlcjak/neurband/blob/main/docs/science/signal_chain.md)
- [Turntable video](https://github.com/jlcjak/neurband/blob/main/docs/media/turntable_r2.mp4)
