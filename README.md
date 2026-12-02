# FMputer

**Turn an M5Stack Cardputer-Adv into the missing brain, screen and storage drive for one or two M-VAVE FM-1 pocket FM synths. 100 % software, zero soldering.**

[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)
![Status: design phase](https://img.shields.io/badge/status-design%20phase-blue)
![Target: FM-1 V16](https://img.shields.io/badge/FM--1-stock%20V16-green)
![Hardware mods: none](https://img.shields.io/badge/soldering-none-brightgreen)

---

## Why

The FM-1 is a brilliant little 6-operator, DX7-compatible FM synth. Since firmware **V16** it is also 8-part multitimbral with 20 voices. But it has a tiny screen, edits 145 parameters through a knob, can't browse a `.syx` library without a computer, hides its 24 FX parameters, and **two FM-1s can't talk to each other at all**.

The Cardputer-Adv has exactly what's missing: a 56-key QWERTY keyboard, a colour screen, a microSD slot, Bluetooth LE, USB-C OTG and an IMU, in your pocket.

**FMputer** is open-source firmware for the Cardputer-Adv that connects to your FM-1(s) over **wireless Bluetooth LE MIDI** (or a plain USB-C cable) and adds a librarian, editor, multi-unit workstation, FX rack and more. It all runs on **stock FM-1 firmware**, so you never have to risk reflashing your synth.

## Zero-soldering quickstart

> ⚠️ Firmware isn't written yet. This is the planned flow, documented so the design stays honest.

1. **Update each FM-1 to official firmware V16** using M-VAVE's own updater ([m-vave.com/download](https://www.m-vave.com/download)).
2. **Flash FMputer** to the Cardputer-Adv over USB-C (PlatformIO, or a web flasher later).
3. **Copy DX7 `.syx` files** into `/fmputer/patches/` on a microSD card and insert it into the Cardputer.
4. **Power on both devices.** In *Settings → Units*, FMputer scans for BLE MIDI devices. Press `A` (and `B` for a second FM-1) to bind them. Done: it reconnects automatically from now on.
5. Optional **wired mode**: USB-C OTG cable for one FM-1, or a **powered** USB-C OTG hub for two.

| Connection | Hardware | Best for |
|---|---|---|
| **Wireless BLE MIDI** (default) | none | Everything; one or two FM-1s at once |
| **USB-C Host** | OTG cable / powered OTG hub | Fast bank loads, tightest timing |

## The suite: ranked blueprints

Every tool is an app inside one firmware, sharing the same connections, storage and UI. Full rubric and build order: [`ideas/INDEX.md`](ideas/INDEX.md).

| Rank | App | What it gives your FM-1 | Score |
|:-:|---|---|:-:|
| 1 | [**Pocket DX7 Librarian, Tag Browser & Patch Breeder**](ideas/01-syx-librarian-tag-browser-breeder.md) | Search thousands of DX7 patches on microSD, audition and beam them wirelessly, build banks, breed new sounds | **8.95** |
| 2 | [**Dual-FM-1 Workstation**](ideas/02-dual-fm1-workstation-arranger.md) | 16 parts across two units, split/layer, recallable scenes, song arranger | **8.70** |
| 3 | [**Visual 6-Operator Editor**](ideas/03-visual-fm-operator-editor.md) | Algorithm diagrams, operator cards, drawn envelopes, live parameter push | **8.50** |
| 4 | [**6-FX Macro Rack & LFO**](ideas/04-fx-macro-rack-lfo.md) | All 24 FX params visible, correct V16 ranges (no dead zones), macros, tempo-synced LFOs | **8.45** |
| 5 | [**40-Voice Expander & Motion**](ideas/05-dual-unit-voice-expander-motion.md) | Two units as one 40-voice synth, unison stacks, tilt-to-modulate | **8.20** |
| 6 | [**Chord Pad, Strummer & Euclid**](ideas/06-chord-pad-strummer-euclid.md) | Scale-locked chords on one key, voice-leading, polymetric Euclidean grooves | **8.05** |
| 7 | [**MIDI Lab**](ideas/07-midi-lab-router-probe.md) | Monitor, router (play unit B from unit A's keys), clock master, protocol probe | **8.00** |
| 8 | [**Pocket FM Audition Engine**](ideas/08-pocket-fm-audition-engine.md) | Preview patches through headphones with no FM-1 around | **6.40** |

## Documentation

| Doc | Contents |
|---|---|
| [Hardware & MIDI Spec](docs/HARDWARE_AND_MIDI_SPEC.md) | Cardputer-Adv pins and limits, FM-1 V16 MIDI implementation, FX CC 70–93 table with ceilings and rescaling formulas, DX7 SysEx byte layouts, BLE-MIDI UUIDs and SysEx chunking, USB host rules, custom-firmware and flash-chip caveats, open questions |
| [Software Architecture](docs/SOFTWARE_ARCHITECTURE.md) | Dual-core FreeRTOS task map, BLE Central manager, router and firewall, shadow-state model, microSD layout and file formats, timing engine, UI framework, app model |
| [Ideas Index](ideas/INDEX.md) | Gap analysis, scoring rubric, ranked matrix, build order |

## Safety first

* **Stock firmware only.** Newer FM-1 units (reportedly those sold from autumn 2026) use a different flash chip. Some community firmwares are incompatible with it, and at least one unit has been reported bricked. FMputer adds advanced features **from the outside, over standard MIDI**, and never asks you to reflash.
* FMputer's MIDI router **hard-blocks** M-VAVE's firmware-update SysEx, so a bug can never push your synth into update mode.
* Destructive actions (like loading a 32-voice bank, which overwrites presets) require a typed confirmation and keep a backup on the SD card.

## Contributing

Hardware findings, probe results and blueprint reviews are hugely valuable right now. See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## Credits

Created with 💜 by Elly

Built on the shoulders of the FM-1 community's research: the FM-1 MIDI guide authors, the [fm1-custom-fw](https://github.com/aroum/fm1-custom-fw) resource hub, and the many firmware developers documenting this little synth. Also thanks to the maintainers of [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino), [ESP32_Host_MIDI](https://github.com/sauloverissimo/ESP32_Host_MIDI) and [M5Cardputer](https://github.com/m5stack/M5Cardputer).

*FMputer is an independent project and is not affiliated with M-VAVE/Cuvave, M5Stack or Yamaha. "DX7" is a trademark of Yamaha Corporation, used here only to describe patch-format compatibility.*

## License

[MIT](LICENSE). Copyright (c) 2026 Elly (lkotlarenko)
