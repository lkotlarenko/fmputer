# Idea #5: Split-Brain Live Rig

> An asymmetric live setup. **FM-1 A runs M-VAVE's official FM1 Open firmware** (808 drums, 303 bass, sampler) and **FM-1 B stays on stock V16** (20-voice, 8-part poly FM with DX7 patches). The Cardputer-Adv conducts: clock, song sections, chord progressions, drum variations and one-key performance macros like drop, build and stutter.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#5** of 9: **31 / 40** |
| **Devices** | Cardputer-Adv + FM-1 A (**FM1 Open V14**) + FM-1 B (**stock V16**) |
| **Scores** | Musical Impact 5 (×3) · Hardware Synergy 5 (×2) · Feasibility 2 (×2) · Build Time 2 |
| **Build order** | 7th (combines the [#1](01-twin-fm-groovebox.md) sequencer and the [#6](06-chord-arp-companion.md) voicing engine with a second device profile) |
| **Est. effort** | 19–25 evenings |

**Why it ranks #5.** It has the highest musical ceiling of any project: a full drum/bass/harmony live act from three pocket devices. It uses the firmware ecosystem the way it's meant to be used, giving each FM-1 a different job. Feasibility is the lowest of the trio projects. It depends on two different MIDI maps (one of them community-documented), a custom-firmware flash (with the brick-risk caveat), and the most complex UI. Build it after the simpler trio projects have proven the rig.

---

## 2. Hardware Setup & Connections

| Item | Detail |
|---|---|
| Topology | [T4 Hybrid](../docs/connection-topologies.md#4-t4-hybrid-wired--wireless-recommended-trio): TRS A/B for clock + notes, BLE B for voice dumps between songs |
| FM-1 A firmware | **FM1 Open V14** (`m-vave/fm1_open`, installed via the browser Workbench). ⚠ Check UC25HQ80 flash support first ([HW ref §11](../docs/hardware-reference.md#11-fm-1-open-source-firmware-ecosystem)). M-UPGRADE restores stock. |
| FM-1 A channels | FM1 Open defaults: tracks 1–7 → ch 1–7, **drums (track 8) → ch 10** |
| FM-1 B firmware | Stock V16. Plan A channels (Voice 1–8 → ch 1–8, Effect Ch 16). |
| Profiles | `fm1-open-v14.json` for A, `fm1-stock-v16.json` for B |
| Audio | Mixer ([T6](../docs/connection-topologies.md#6-t6-hybrid-audio-routing)). Drums/bass on A usually want more level. |

**Role assignment**

| Device | Channel | Role | Engine |
|---|---|---|---|
| A | 10 | Drum kit (36 kick, 38 snare, …) | 808 |
| A | 1 | Bassline | 303 (CC74 cutoff, CC71 resonance, CC75 decay, CC5 slide) |
| A | 2 | Sample stabs / vocal chops | Sampler |
| A | 3 | Chip lead / FX | PSG |
| B | 1–3 | Pads, keys, bells (chords) | 6-op FM |
| B | 4 | Lead | 6-op FM, ±2 bend |
| B | 5 | Arp (FM-1 ARP fed by external notes, V16) | 6-op FM |

---

## 3. Core Features & User Workflow

### 3.1 Song structure

A **set** is a list of **songs**. A song has up to 8 **sections** (Intro, Verse, Build, Drop, Break, Outro…). Each section holds:

- A drum pattern (64 steps, ch 10 notes) + 3 variations + fills
- A bass pattern (generated from the chord roots with a style, or step-programmed)
- A chord progression (1–8 chords, bars per chord, voicing style), played on B pads, plus an optional arp feed
- FX snapshots for A (FM1 Open per-engine CCs + CC91 reverb send) and B (stock FX CC70–93)
- Length in bars and a "next section" rule (manual / auto)

### 3.2 Split keyboard layout

```
 Row 1:  `  [1  2  3  4  5  6  7  8] 9  0  -  =  Del      1–8: queue SECTION (bar-quantized) · -/= BPM
 Row 2:  Tab [Q  W  E  R  T] [Y  U  I  O  P  [  ]] \      Q–T: drum var 1–4 + FILL(T) · Y–]: chord degree I–VII override
 Row 3:  Fn Sh [A  S  D  F  G] [H  J  K  L  ;  ']  Ent     A–G: mute kick/snare/hats/perc/bass · H–': mute pad/keys/lead/arp/stab/all-B
 Row 4:  Ctl Opt Alt [Z  X  C  V  B] [N  M  ,  .  /]  Spc  macros: Z DROP · X BUILD · C STUTTER · V WASH · B KILL-LOW
                                                             N–/: next/prev song, tap, panic-B, panic-A · Space = play/stop
```

| Macro | What it sends |
|---|---|
| **DROP** | Mute drums + bass for 1 bar, B filter to LPF 30 (CC72), then everything slams back on the downbeat with cutoff restored |
| **BUILD** (hold) | Ramps over the held bars: snare ratchets 1→4, B cutoff 20→107, A reverb send up, A 303 resonance up. Release = auto-DROP. |
| **STUTTER** | Retriggers the current 1/16 of all A tracks (gated repeats) while held |
| **WASH** | B reverb Hall + mix 90 + delay mix 60 for 2 bars, then restore |
| **KILL-LOW** | Mutes kick + bass (momentary) |

### 3.3 Screens

| Screen | Content |
|---|---|
| **PERFORM** (home) | Section strip with queue marker, bar:beat, current chord name, mute grid, macro states |
| **SECTION EDIT** | Drum grid, bass style, chord list, FX snapshot capture ("capture current") |
| **SET** | Song list, BPM per song, Program Changes to send on song load (B Voices via PC 0–127) |
| **PATCH** (between songs) | Push a DX7 voice set to B over BLE (reuses the [#2](02-syxlab-patch-librarian.md) codec) |

---

## 4. Technical Architecture

### 4.1 Reused modules

| From | Module |
|---|---|
| #8 / `lab-core` | TRS dual out, BLE, router, clock, profiles |
| #1 | Step engine, pattern storage, note-off heap |
| #6 | Chord/scale/voicing engine (voice-leading nearest-inversion) |
| #2 | DX7 codec for between-song patch pushes |

### 4.2 New modules

- `section_player`: bar-quantized section queue, auto-advance, fills on the last bar.
- `bass_gen`: root/fifth/octave/passing-tone styles (pump, offbeat, walking, acid with slides via CC5) generated from the progression.
- `macro_engine`: timed CC ramps with **snapshot + restore** semantics, keyed by profile CC names so the same macro adapts to A (FM1 Open) or B (stock).
- `dual_profile_router`: resolves `("A","Cutoff")` to CC74 on A's 303 channel and `("B","Cutoff")` to CC72 on B's Effect Ch.

### 4.3 Timing & tasks

Same task layout as [Project index → Standard FreeRTOS layout](README.md#standard-freertos-layout-all-trio-projects). Extra rules:
- PC messages and FX snapshots for the next section are sent **one tick before** the bar line (PC can glitch notes, so place it on a rest if possible).
- BLE SysEx pushes are **disabled while playing** (BLE stack load adds jitter to everything else on core 0).
- FM1 Open's own sequencer stays **stopped**. The Cardputer plays all A tracks directly. Sync is still sent in case you want A's internal arps.

### 4.4 Storage

```
/lab/projects/splitbrain/<set>/set.json
/lab/projects/splitbrain/<set>/<song>/song.json      # sections, progressions, styles, FX snapshots
/lab/projects/splitbrain/<set>/<song>/patterns.bin   # drum/bass/variation steps (same 6-byte step format as #1)
```

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | Flash + profile | FM1 Open on unit A (flash chip checked). `fm1-open-v14.json` written and verified: ch 10 drums, 303 CCs, CC91 reverb send. |
| **M1** | Dual-profile router (MVP) | The same named macro (e.g. "Cutoff") moves the right parameter on each device |
| **M2** | Drum + bass playback | One section with drums (A ch 10) and a step bass (A ch 1), clocked over TRS |
| **M3** | Chords on B | Progression with voice-leading on B ch 1–3. Bass follows the roots. |
| **M4** | Sections + queue | 8 sections, bar-quantized switching, fills on the last bar |
| **M5** | PERFORM screen + split keyboard | Full keyboard map live |
| **M6** | Macros | DROP / BUILD / STUTTER / WASH / KILL-LOW with snapshot-restore |
| **M7** | Bass styles + external arp | `bass_gen` styles. B Voice 5 fed to the FM-1 ARP. |
| **M8** | Set management | Multiple songs, PC on load, BPM per song |
| **M9** | Polish | Between-song DX7 pushes over BLE. Section editor capture. Setlist rehearsal timer. |
