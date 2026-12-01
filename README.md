# synth: Cardputer-Adv × FM-1 lab

An engineering reference and ranked project library for a pocket music rig:

- **1 × M5Stack Cardputer-Adv** (K132-Adv: Stamp-S3A / ESP32-S3FN8, 56-key keyboard, 240×135 ST7789V2, ES8311 audio, BMI270 IMU, microSD, Grove + EXT-14P, BLE / Wi-Fi / USB-OTG)
- **2 × M-VAVE FM-1** pocket FM synths (6-op / 32-algorithm DX7-compatible engine. Stock **V16**: 20 voices, 8-part multitimbral, 64-step sequencer, 6 FX. USB-C MIDI/audio, BLE MIDI, 3.5 mm TRS Type-A MIDI IN.)

There's no firmware code yet. This repo is the research and architecture pass. Pick a blueprint from [`ideas/`](ideas/README.md) and say **"Let's build Idea #X"**.

---

## Navigation

| Document | What's inside |
|---|---|
| [docs/hardware-reference.md](docs/hardware-reference.md) | Full Cardputer-Adv GPIO map (EXT-14P, Grove, display, SD, I²C, I²S, IMU, keyboard). 3.3 V → TRS Type-A MIDI OUT circuits and resistor values. BLE-MIDI UUIDs and packet format. USB host notes. **FM-1 V16 MIDI implementation** (channels, CC table, FX CC70–93, value ranges, clock, SysEx, DX7 parameter map). Transport quirks. Open-firmware ecosystem. 20-item gotcha list. |
| [docs/connection-topologies.md](docs/connection-topologies.md) | Six wiring/pairing recipes (Duo BLE, Dual TRS, Dual BLE, Hybrid, USB Host, Audio). Device-profile JSON format. FM-1 setup checklist. Power plan. Bring-up test order. |
| [ideas/](ideas/README.md) | Scoring rubric, ranked matrix of 9 projects, recommended build order, the shared `lab-core` architecture and FreeRTOS layout. One blueprint file per project. |
| [sd-card/](sd-card/README.md) | Ready-to-copy microSD contents: device profiles (FM-1 stock V16, FM1 Open V14, generic GM) and a config template |
| [firmware/](firmware/README.md) | Planned PlatformIO workspace layout (empty until a project starts) |

## Quick-start hardware matrix

| | Cardputer-Adv | FM-1 (stock V16) |
|---|---|---|
| Role in the lab | Brain: sequencer, controller, librarian, router, clock master | Sound: 20-voice / 8-part FM engine + FX chain |
| MIDI out | 2 × TRS via a DIY buffer board (G13, G15), BLE central (2 links), USB device/host | Notes only (ch 1) over USB + BLE. **No TRS out, no clock out.** |
| MIDI in | BLE, USB, optional opto TRS IN (Grove G1) | USB, BLE, **TRS Type-A IN** |
| Clock | Master (gptimer, 96 PPQN internal) | Follows 24 PPQN when Sync is on. **Continue = Start.** |
| Patch data | microSD: `.syx` library, profiles, projects | DX7 single voice / 32-voice bank import & export. 7-byte param-change. |
| Expression | 56 keys, IMU, Grove knob units | Knobs + 27 keys on the device |
| Power | 1500 mAh, ≈ 150 mA with BLE | 2000 mAh |

## Ranked projects at a glance

| Rank | Project | Setup | Score /40 | Build order |
|:--:|---|---|:--:|:--:|
| 1 | [Twin-FM Pocket Groovebox](ideas/01-twin-fm-groovebox.md) | Trio | 34 | 3 |
| 2 | [SyxLab: DX7 librarian / mutator](ideas/02-syxlab-patch-librarian.md) | Duo | 33 | 4 |
| 3 | [Euclid-16 polymeter + macros](ideas/03-euclidean-polymeter-macro.md) | Trio | 32 | 5 |
| 4 | [TiltFX IMU controller](ideas/04-tiltfx-imu-controller.md) | Duo | 32 | **1** |
| 5 | [Split-Brain Live Rig](ideas/05-split-brain-live-rig.md) | Trio | 31 | 7 |
| 6 | [Chord & Arp Companion](ideas/06-chord-arp-companion.md) | Duo | 30 | 6 |
| 7 | [Twin-Firmware Generative Pair](ideas/07-twin-firmware-generative-pair.md) | Dual FM-1 | 29 | 8 |
| 8 | [MIDI Switchboard (`lab-core`)](ideas/08-midi-switchboard.md) | Trio utility | 28 | **2** |
| 9 | [PocketOp standalone synth](ideas/09-pocketop-standalone.md) | Cardputer only | 22 | 9 |

## Five facts that shape every design

1. **Stock V16 moved the FM-1's FX CCs from 0–23 to 70–93** on the Effect channel. Tutorials and the V15 sheet show the old map. FX ranges are 0–100 / 0–107 / 0–10, not 0–127, so always rescale.
2. **The FM-1's TRS jack is IN-only (Type-A)**, and SysEx over TRS overflows above ~60 bytes. Use TRS for clock and notes, BLE/USB for patches.
3. **The Cardputer-Adv EXT header has no 3.3 V pin.** MIDI OUT uses a 5 V-powered 74HCT buffer from 5VOUT.
4. **The FM-1 never sends clock**, so the Cardputer is always the clock master. Two UARTs give two phase-locked, independent streams.
5. **Different firmware per FM-1 is a feature.** FM1 Open (drums/bass) + stock V16 (poly FM) is the strongest asymmetric pairing. Check flash-chip (UC25HQ80) support before flashing any custom firmware.

## Repository layout

```
synth/
├── README.md                     # this file: overview, hardware matrix, navigation
├── LICENSE                       # GPL-3.0 (compatible with Dexed and the FM-1 open-firmware ecosystem)
├── docs/
│   ├── hardware-reference.md     # pinouts, MIDI circuits, BLE/USB, FM-1 MIDI/SysEx tables, gotchas, sources
│   └── connection-topologies.md  # wiring & pairing recipes, profile format, setup checklist, bring-up order
├── ideas/
│   ├── README.md                 # ranked matrix, rubric, build order, shared architecture
│   └── 01-…09-*.md               # one self-contained blueprint per project
├── sd-card/
│   └── lab/                      # copy to the microSD root: profiles/, config.example.json, projects/, syx/, logs/
└── firmware/                     # future PlatformIO workspace: lib/lab-core + apps/<idea>
```

## Verification status

Facts are tagged ✅ official / 🟡 community or derived / ❓ unverified in the hardware reference. Items to bench-test first:

- FX CC order **within** each V16 group of four (inferred from V15 + group boundaries in the V16 release notes)
- Default per-Voice receive channels in V16 (undocumented, so set them manually)
- Whether the Cardputer-Adv USB-C supplies VBUS in host mode
- Whether the FM-1 accepts large SysEx over BLE
- BMI270 address (0x68 vs 0x69) and M5Cardputer library support for the Adv's TCA8418 keyboard

Note: **"FM1-RDX" couldn't be found** in any source (awesome-fm-1, GitHub, news). It's listed as not found in the reference.
