# Connection Topologies

> Wiring and pairing recipes for the Cardputer-Adv and one or two FM-1s. Pin, resistor and protocol details live in [hardware-reference.md](hardware-reference.md). This file covers **how to connect things** and **which topology fits which project**.
>
> Navigation: [README](../README.md) · [Hardware Reference](hardware-reference.md) · [Project Index](../ideas/README.md)

---

## Contents

0. [Topology picker](#0-topology-picker)
1. [T1: Duo BLE (one FM-1, wireless)](#1-t1-duo-ble-one-fm-1-wireless)
2. [T2: Dual TRS UART (wired trio)](#2-t2-dual-trs-uart-wired-trio)
3. [T3: Dual BLE central (wireless trio)](#3-t3-dual-ble-central-wireless-trio)
4. [T4: Hybrid wired + wireless (recommended trio)](#4-t4-hybrid-wired--wireless-recommended-trio)
5. [T5: USB Host (librarian duo)](#5-t5-usb-host-librarian-duo)
6. [T6: Hybrid audio routing](#6-t6-hybrid-audio-routing)
7. [Device profile files on microSD](#7-device-profile-files-on-microsd)
8. [FM-1 setup checklist (per unit)](#8-fm-1-setup-checklist-per-unit)
9. [Power plan](#9-power-plan)
10. [Bring-up test order](#10-bring-up-test-order)

---

## 0. Topology picker

| Topology | Devices | Cables | Clock quality | SysEx | Best for |
|---|---|---|---|---|---|
| **T1** Duo BLE | Cardputer + 1 FM-1 | none | OK | 🟡 small | Gesture/FX controller, chord companion |
| **T2** Dual TRS | Cardputer + 2 FM-1 | 2 × TRS + DIY board | ★ excellent | param-change only | Sequencers, grooveboxes |
| **T3** Dual BLE | Cardputer + 2 FM-1 | none | fair (jitter) | 🟡 small | Couch jamming, demos, no soldering |
| **T4** Hybrid | Cardputer + 2 FM-1 | 2 × TRS + board | ★ excellent | param-change + BLE voice dumps | **Default trio rig** |
| **T5** USB Host | Cardputer + 1 FM-1 | USB-C OTG (+ power inject) | ★ excellent | ★ full banks | Patch librarian |
| **T6** Audio | any | 3.5 mm audio | n/a | n/a | Mixing 2–3 sound sources |

Which projects use which topology: see the "Topology" column in [ideas/README.md](../ideas/README.md).

---

## 1. T1: Duo BLE (one FM-1, wireless)

```
  ┌───────────────────┐        BLE MIDI (Cardputer = central)        ┌──────────────┐
  │  Cardputer-Adv    │  ◄───────────── notifications (keys, ch1) ── │   FM-1 #1    │
  │  NimBLE client    │  ── write-w/o-response (notes, CC, SysEx) ─► │  peripheral  │
  └───────────────────┘                                              └──────────────┘
```

**Pairing procedure**
1. Disconnect the FM-1 from any phone/DAW (it accepts one central).
2. Cardputer: scan 5 s, filtering on service `03B80E5A-EDE8-4B33-A751-6CE34EC4C700`.
3. List results by RSSI. Press `1` to assign the strongest one as **FM-1 A**. Save the address to `/lab/config.json`.
4. Connect, discover characteristic `7772E5DB-3868-4112-A1A9-F2669D106BF3`, subscribe to notify, request MTU 247 and a 7.5–15 ms connection interval.
5. Auto-reconnect: on disconnect, rescan for the **saved address** only, with backoff of 0.5 s → 1 s → 2 s (max 5 s).

**Data rules**: coalesce all messages pending in a 5 ms window into one write. Scale FX CCs (see [HW ref §8.4](hardware-reference.md#84-value-scaling-quirk-dead-zone)). Don't send clock faster than needed. Prefer letting the FM-1 run on its internal tempo in duo setups where tight sync doesn't matter.

---

## 2. T2: Dual TRS UART (wired trio)

```
                          ┌────────────── DIY "MIDI-2OUT" board on EXT ──────────────┐
  ┌──────────────────┐    │                                                          │
  │ Cardputer-Adv    │    │  G13 ─► 74HCT125/1 ─[220Ω]─► Jack A Tip                  │     TRS-TRS     ┌──────────┐
  │                  │ EXT│  5VOUT ─────────────[220Ω]─► Jack A Ring        Jack A ──┼───────────────► │ FM-1 #1  │
  │  UART1 TX = G13  ├────┤  GND ──────────────────────► Jack A Sleeve               │                 │ TRS IN   │
  │  UART2 TX = G15  │    │                                                          │                 └──────────┘
  │  5VOUT, GND      │    │  G15 ─► 74HCT125/2 ─[220Ω]─► Jack B Tip                  │     TRS-TRS     ┌──────────┐
  └──────────────────┘    │  5VOUT ─────────────[220Ω]─► Jack B Ring        Jack B ──┼───────────────► │ FM-1 #2  │
                          │  GND ──────────────────────► Jack B Sleeve               │                 │ TRS IN   │
                          └──────────────────────────────────────────────────────────┘                 └──────────┘
```

- Cables: **3.5 mm stereo TRS ↔ TRS**, straight-through, ≤ 3 m. Don't use a mono TS cable, since it shorts Ring to Sleeve and kills the loop.
- Channel plan: **Plan A (mirrored)**: both FM-1s with Voice 1–8 on ch 1–8 and Effect Ch 16. See [HW ref §8.1](hardware-reference.md#81-channels).
- The Cardputer addresses a part as `(port, channel)`. Internally, 16 logical tracks map to `A:1–8`, `B:1–8`.
- Clock goes to **both ports**, generated from the same timer tick, so the two synths stay phase-locked (skew is under one byte time, ≈ 0.32 ms).
- What you lose: FM-1 → Cardputer data (keys), since TRS is one-way. Add T4's BLE links if you need them.

**Fan-out variant (one stream)**: tie both buffer inputs to G13, use **Plan B** channels (FM-1 #1 ch 1–7 + FX 8, FM-1 #2 ch 9–15 + FX 16), and keep G15 free for something else.

---

## 3. T3: Dual BLE central (wireless trio)

```
                         ┌──────────────── BLE link A (conn handle 0) ──────────────► FM-1 #1
  Cardputer-Adv ─────────┤
  (NimBLE central,       └──────────────── BLE link B (conn handle 1) ──────────────► FM-1 #2
   MAX_CONNECTIONS ≥ 2)
```

- Build flag: `-DCONFIG_BT_NIMBLE_MAX_CONNECTIONS=4`.
- Pair FM-1 A first, then B. Power off A while scanning for B so you can tell the units apart, or pick by RSSI with one held close.
- **Connection scheduling**: give both links the same interval (e.g. 11.25 ms = 9 units). The controller alternates events. Expect **≈ 10–25 ms latency** with a few ms of jitter.
- **Clock over BLE**: send `F8` in the same coalesced packets as notes. With timestamps, BLE-MIDI receivers *can* de-jitter, but ❓ the FM-1 probably ignores BLE timestamps. Expect a slightly loose groove. Fine for pads and arps, noticeable for tight drums. If it bothers you, use T4.
- Wi-Fi **off**. Keep the units within 2 m and line of sight (2.4 GHz is body-absorbed).
- Each link needs its own TX coalescing buffer. Never block on one link (a stalled link B must not delay link A).

---

## 4. T4: Hybrid wired + wireless (recommended trio)

Use each transport for what it's good at:

```
                        ┌─ TRS A (G13) ─ clock, start/stop, notes, CC ───────────────► FM-1 #1
                        │
  Cardputer-Adv ────────┼─ TRS B (G15) ─ clock, start/stop, notes, CC ───────────────► FM-1 #2
   (clock master)       │
                        ├─ BLE link A ◄─ FM-1 #1 key notes (ch 1) as live input ──────  FM-1 #1
                        │             ─► SysEx voice dumps / param-change bursts ──────►
                        │
                        └─ BLE link B ◄─ FM-1 #2 key notes ─────────────────────────── FM-1 #2
                                      ─► SysEx voice dumps ────────────────────────────►
```

| Traffic | Transport | Why |
|---|---|---|
| Clock / Start / Stop | **TRS** | Deterministic timing |
| Sequenced notes, drums | **TRS** | Tight timing |
| FX CC lanes | TRS (or BLE if TRS is busy) | Both fine. TRS keeps ordering with notes. |
| FM-1 keys → Cardputer | **BLE** notify | TRS is IN-only on the FM-1 |
| Single voice dumps (163 B) | **BLE** | TRS overflows above ~60 B |
| Param-change morphs (7 B each) | TRS paced at ≥ 3 ms, or BLE | Either |

⚠ **Duplicate-input trap**: if a note goes out on **both** TRS and BLE to the same FM-1, it plays twice. The router must send each event to **exactly one** transport per device. Make "transport per traffic class" a profile setting.

---

## 5. T5: USB Host (librarian duo)

```
                         USB-C OTG adapter with power injection ("OTG Y-cable")
  ┌────────────────┐     ┌───────────────────────────────────────────┐      ┌──────────┐
  │ Cardputer-Adv  │ USB │  host side ◄────── D+/D-/GND ──────► device │ USB  │  FM-1    │
  │ (USB host mode)├─────┤                                            ├──────┤ (device) │
  └────────────────┘     │       5 V in (power bank) ──► VBUS ────────┘      └──────────┘
                         └───────────────────────────────────────────┘
```

- **Firmware**: build with `-DARDUINO_USB_MODE=0` (TinyUSB/OTG), or use ESP-IDF `usb_host` directly. Serial logging moves to the screen or a Grove UART.
- **VBUS**: ❓ undocumented on the Cardputer-Adv. Inject 5 V on the OTG cable so the FM-1 always sees VBUS (also charges it). Don't back-feed the Cardputer's port without checking the schematic.
- **Enumeration**: look for Audio class (0x01) / MIDI Streaming subclass (0x03). Claim the MIDIStreaming interface. Open bulk IN + bulk OUT. Ignore the audio-streaming interfaces (V16 USB audio).
- **SysEx**: send VMEM banks as 4-byte USB-MIDI packets (CIN 0x4 … 0x5/0x6/0x7). After the transfer, **the FM-1 asks on-screen for a destination bank**. The librarian UI should prompt "Choose bank on FM-1 now".
- **Fallback if host mode is flaky**: do the librarian over BLE (single voices) and use a computer only for full-bank transfers.

---

## 6. T6: Hybrid audio routing

The FM-1 has a 3.5 mm **stereo TRS line/headphone out**. The Cardputer-Adv has a 3.5 mm headphone out (ES8311) and a speaker.

### 6.1 Two FM-1s into one pair of headphones (passive)

```
  FM-1 #1 out L ──[1 kΩ]──┐                    FM-1 #1 out R ──[1 kΩ]──┐
  FM-1 #2 out L ──[1 kΩ]──┼──► Mix L           FM-1 #2 out R ──[1 kΩ]──┼──► Mix R
  Cardputer L*  ──[1 kΩ]──┘                    Cardputer R*  ──[1 kΩ]──┘
                     all grounds (sleeves) common ──► Mix GND
  * optional third source (click track / drums from Idea 09)
```

- Feed the mix into a **powered** input (small mixer, recorder, powered speaker, phone audio interface). A passive resistor sum loses ~6–10 dB, so it's too quiet for low-impedance headphones without an amp.
- Off-the-shelf alternative: any small 3–4 channel 3.5 mm mini-mixer.

### 6.2 Ground-loop & noise notes

- All devices on **battery** = no loops. Best for live use.
- Charging several devices from **one** USB hub while mixing audio can add whine. If it does, unplug the chargers.
- BLE/Wi-Fi bursts can couple into high-gain inputs. Keep the Cardputer away from the mixer input cables.

### 6.3 Recording

- FM-1 V16 is a **USB audio device**. Record each FM-1 into a computer/phone over USB-C (turn **USB Loopback off** for synth-only).
- The Cardputer-Adv has **no line input** (only a MEMS mic), so it can't be the recorder.

---

## 7. Device profile files on microSD

Every project reads target-device capabilities from JSON, so the same code drives stock V16, FM1 Open, or a custom firmware. Ready-to-copy versions of these files live in [`sd-card/lab/`](../sd-card/README.md). Layout:

```
/lab/
├── config.json                  # BLE addresses, port→device binding, UI prefs
├── profiles/
│   ├── fm1-stock-v16.json
│   ├── fm1-open-v14.json
│   └── generic-gm.json
├── projects/                    # per-app song/pattern files
├── syx/                         # DX7 banks (*.syx), user voices
└── logs/
```

`/lab/config.json`

```json
{
  "devices": {
    "A": { "profile": "fm1-stock-v16", "ble": "c8:2e:18:aa:bb:01", "trs": "A" },
    "B": { "profile": "fm1-open-v14",  "ble": "c8:2e:18:aa:bb:02", "trs": "B" }
  },
  "routing": { "clock": "trs", "notes": "trs", "cc": "trs", "sysex": "ble", "input": "ble" },
  "clock":   { "bpm": 120, "swing": 0, "sendStartOnLoad": false },
  "ui":      { "brightness": 160, "fps": 30 }
}
```

`/lab/profiles/fm1-stock-v16.json` (abridged here; the full file is [`sd-card/lab/profiles/fm1-stock-v16.json`](../sd-card/lab/profiles/fm1-stock-v16.json))

```json
{
  "id": "fm1-stock-v16",
  "parts": 8, "polyphony": 20, "fxChannel": 16,
  "partChannels": [1, 2, 3, 4, 5, 6, 7, 8],
  "clockIn": true, "continueIsStart": true, "transmitsClock": false,
  "sysex": {
    "paramChange": "F0 43 10 {hi} {lo} {val} F7",
    "maxTrsBytes": 60, "trsPacingMs": 3
  },
  "partCC": {
    "mod": 1, "breath": 2, "foot": 4, "volume": 7, "expression": 11, "sustain": 64
  },
  "fxCC": [
    { "cc": 70, "name": "Filter On",  "max": 1 },
    { "cc": 71, "name": "Filter Type","max": 2, "labels": ["LPF","BPF","HPF"] },
    { "cc": 72, "name": "Cutoff",     "max": 107 },
    { "cc": 73, "name": "Q",          "max": 10 },
    { "cc": 76, "name": "Rev Decay",  "max": 100 },
    { "cc": 77, "name": "Rev Mix",    "max": 100 }
  ],
  "verified": { "fxGroupOrder": false, "date": null }
}
```

Set `"verified.fxGroupOrder": true` after running the [2-minute verification script](hardware-reference.md#85-two-minute-verification-script-run-once-per-firmware).

---

## 8. FM-1 setup checklist (per unit)

| Step | FM-1 #1 | FM-1 #2 |
|---|---|---|
| Firmware | Stock **V16** (or FM1 Open for [Idea 05](../ideas/05-split-brain-live-rig.md)) | Stock **V16** |
| Voice 1–8 receive channels | 1–8 (Plan A) / 1–7 (Plan B) | 1–8 (Plan A) / 9–15 (Plan B) |
| Effect Ch | 16 (Plan A) / 8 (Plan B) | 16 |
| ARP/SEQ Sync | **On** (follow external clock) | **On** |
| Pitch-bend range | Per Voice, e.g. ±2 for leads, ±12 for FX | same |
| USB Loopback | Off | Off |
| Bluetooth | On if using T1/T3/T4 | same |
| Label the unit | Put a sticker **A** / **B** on it and record its BLE address in `config.json` | |

---

## 9. Power plan

| Device | Source | Runtime estimate |
|---|---|---|
| Cardputer-Adv | 1500 mAh internal | ~154.6 mA with BLE active → **≈ 8–9 h** theoretical, ~5–6 h with backlight + MIDI board |
| MIDI-2OUT board | Cardputer 5VOUT | < 15 mA (two loops at ~5 mA when active + buffer) |
| FM-1 ×2 | 2000 mAh internal each | Battery. Check the on-screen meter before gigs. |
| Bench | 4-port USB-C charger | Watch for audio ground noise (§6.2) |

---

## 10. Bring-up test order

1. **Cardputer only**: flash a hello-world with M5Cardputer. Check the keyboard (TCA8418), display, and SD mount, and run an I²C scan (expect 0x18, 0x34, 0x68/0x69).
2. **One TRS port**: build half the MIDI-2OUT board and send middle C on ch 1 every 500 ms. The FM-1 should play.
3. **Second port + clock**: start both FM-1 sequencers with SEQ Sync on and send `FA` + 120 BPM clock. They should stay locked for 10 minutes.
4. **FX verification**: run the [2-minute script](hardware-reference.md#85-two-minute-verification-script-run-once-per-firmware) on each unit and save the profiles.
5. **BLE link A**: connect, receive FM-1 key notes on the Cardputer screen, send a CC back.
6. **BLE link B** concurrently. Measure round-trip and jitter: echo a note and timestamp it on the Cardputer.
7. **Hybrid routing**: make sure the duplicate-input trap (T4) is avoided. Every event should go out on one transport per device.
