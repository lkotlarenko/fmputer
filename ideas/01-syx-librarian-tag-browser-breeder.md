# 01 · Pocket DX7 Librarian, Tag Browser & Patch Breeder

> **Codename:** `SyxVault` · **Rank #1 · Score 8.95** · App id: `librarian`
>
> Carry tens of thousands of DX7 patches on the Cardputer's microSD, find any sound in seconds with the QWERTY keyboard, and beam it to either FM-1 wirelessly. Breed two favourites into new sounds.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:** the FM-1 is DX7-patch compatible, and the internet is full of free DX7 banks (tens of thousands of voices). On stock V16, getting them onto the synth means a computer, a USB cable and a SysEx tool. Once loaded, they're 128 presets behind one knob and a tiny screen. There is no search, no tags, no favourites, and no way to curate a library on the go. Bank imports also **overwrite factory presets** with no built-in backup.

**What FMputer adds:**

* A browsable, searchable library of every `.syx` on the SD card, with names, algorithms, tags and duplicate detection.
* **One-key audition**: send a single voice to the FM-1 and hear it immediately.
* **Bank builder**: assemble your own 32-voice "set list" bank from anywhere in the library and push it in one go.
* **Breeder / mutator**: crossbreed two patches or mutate one to discover new sounds, with DX7-aware rules so offspring stay musical.
* **Safety net**: automatic backups before any bank write.

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **10** | Fixes the single biggest workflow gap: library access away from a computer. |
| Z: Zero-solder | **9** | BLE by default. Bank SysEx over BLE is unverified (probe P1); USB OTG cable is the documented fallback. |
| D: Dual synergy | **7** | Send to A, B or both; build complementary banks per unit; A/B compare across units. |
| F: Feasibility | **9** | Parsing/indexing is deterministic, testable on PC, and tiny in RAM. |
| **Weighted** | **8.95** | |

---

## 2. Setup & Connection Mode

| Mode | Use it for | Notes |
|---|---|---|
| **Wireless BLE (default)** | Audition single voices, push banks (if probe P1 passes) | Pair once in Settings → Units; FMputer auto-reconnects. |
| **USB-C Host** | Fast, guaranteed bank loads | OTG cable (or powered OTG hub for both units). The documented SysEx path on the FM-1. |
| **Offline** | Browse, tag, breed, build banks with no synth around | Everything except "send" works on battery with no units connected. |

**Getting patches onto the card:** copy any folder of `.syx` files into `/fmputer/patches/` from a computer. Subfolders become browsable "crates". On first launch (or `Ctrl+R`), the Storage task builds `index/voices.idx`.

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

### 3.1 Browser (home screen)

```text
┌──────────────────────────────────────────────┐
│ A● B●  BLE  LIBRARIAN          12,416 voices │
├──────────────────────────────────────────────┤
│ / brass_                      [★][ALG][TAG▼] │  ← search line (live filter)
│ ▸ BRASS 1     ALG18 FB6  ★ brass,80s   ROM1A │
│   BRASS 2     ALG18 FB7    brass       ROM1A │
│   BRASSY PAD  ALG05 FB3    pad,brass   vint3 │
│   BRASS HORN  ALG22 FB4  ⧉ dup×3       tx81z │
│   ...                                        │
│ ─────────────────────────────────────────────│
│ ◇ op stack ▁▃▅▇▅▃  bright ▅  atk ▂  → A      │  ← mini preview of highlighted voice
├──────────────────────────────────────────────┤
│ ␣ Audition  ⏎ Add to bank  T Tag  B Breed  ? │
└──────────────────────────────────────────────┘
```

### 3.2 Key map

| Key | Action |
|---|---|
| **Type letters** | Jump straight into search (no need to press `/`). Matches name substrings, and `alg:5`, `tag:pad`, `fb:>5`, `file:rom1`, `dup`, `fav`. |
| `Fn + ; / .` | Move selection · `Fn + , / /` page up/down |
| `SPACE` | **Audition** the highlighted voice on the current target unit (single-voice SysEx) |
| `Shift + SPACE` | Audition on **Unit B** · `Opt + SPACE` on **both** |
| `ENTER` | Add the voice to the **Bank Builder** (next free slot) |
| `F` | Toggle favourite ★ |
| `T` | Tag editor (type tag names; autocomplete from existing tags) |
| `S` | "Similar sounds": sort by feature-vector distance to the highlighted voice |
| `B` | Mark as **Parent A** (first press) / **Parent B** (second press), then open the Breeder |
| `M` | Mutate the highlighted voice (opens the Breeder in single-parent mode) |
| `TAB` | Switch panel: Browser ⇄ Bank Builder ⇄ Crates (folder tree) |
| `1`–`8` | Set audition **target part** (V16 multitimbral; default part 1) |
| `A` / `Shift+A` | Set default target to Unit A / Unit B |
| `Ctrl + E` | Open in the Editor (idea 03) |
| `Ctrl + D` | Hide duplicates (keep the first occurrence of each hash) |
| `Ctrl + R` | Rescan the library |

### 3.3 Bank Builder

```text
┌──────────────────────────────────────────────┐
│ BANK BUILDER  "Gig Set"            24/32     │
├──────────────────────────────────────────────┤
│ 01 E.PIANO 1   09 STRINGS 2   17 BASS 1      │
│ 02 RHODES 3  ▸ 10 BRASS 1     18 SYN BASS    │
│ 03 WURLI       11 ---         19 ...         │
├──────────────────────────────────────────────┤
│ ⏎ Send→A  ⇧⏎ Send→B  Ctrl+S Save .syx  ⌫ Del │
└──────────────────────────────────────────────┘
```

* Arrow keys move around the 4 × 8 grid. `Ctrl + ;` / `Ctrl + .` reorders.
* `Ctrl+S` writes a standard **4,104-byte VMEM `.syx`** to `/fmputer/patches/banks/`.
* **Send** shows a `ConfirmDialog`: "This writes 32 presets on Unit A. Back up first? (recommended)". Type `Y`. Then a progress bar (packets sent / 4,104 bytes). On **V16 the FM-1 then asks you to choose the destination Bank on the synth** before it writes. FMputer shows "Pick a bank on the FM-1 now" until the transfer completes.
* **Backup** (`Ctrl+B`): FMputer arms a SysEx capture and asks you to run **Bank Export** on the FM-1 (V16). The incoming 4,104-byte DX7 bank is saved to `/fmputer/patches/factory-backup/` and indexed. This is a true backup of what is on the synth (transport support: probe P15).

### 3.4 Breeder

```text
┌──────────────────────────────────────────────┐
│ BREEDER   A: BRASS 1   ×   B: GLASS BELL     │
├──────────────────────────────────────────────┤
│ Mode: [Crossover] Morph  Mutate              │
│ Blend ████████▒▒▒▒  65% A                    │
│ Mutation ███▒▒▒▒▒▒▒  low   Keep ALG: A       │
│ Locks: [EG] [Ratios] [Levels] [LFO]          │
│ ┌ child 1 ┐┌ child 2 ┐┌ child 3 ┐┌ child 4 ┐ │
│ │ ALG18   ││ ALG18   ││ ALG07   ││ ALG18   │ │
├──────────────────────────────────────────────┤
│ 1-4 Audition  ⏎ Keep  R Reroll  L Locks  ⌫   │
└──────────────────────────────────────────────┘
```

* `1`–`4` audition each child instantly. `ENTER` saves the selected child into `/fmputer/patches/bred/` (auto-named, e.g. `BRS×GLS 01`, renameable) and indexes it.
* `R` re-rolls (new random seed). The seed is shown, so results are reproducible.

---

## 4. Technical Architecture

### 4.1 Modules

| Module | Role |
|---|---|
| `dx7/vmem.cpp` | Pack/unpack 128-byte VMEM ↔ 155-byte VCED, masking and clamping (spec [§6](../docs/HARDWARE_AND_MIDI_SPEC.md#6-sysex-dx7-voice-formats)) |
| `dx7/syx_file.cpp` | Detect file type by size and header: 163 / 155 (single), 4,104 / 4,096 (bank), multi-message files (concatenated `F0…F7`), and tolerant parsing of bad checksums (flagged, still loadable) |
| `dx7/hash.cpp` | FNV-1a over VCED 0–144 → duplicate detection |
| `dx7/features.cpp` | 4-byte feature vector: brightness (carrier/modulator level ratio, feedback), attack (carrier R1), decay (carrier R2/R3), modulation (LFO depths) |
| `dx7/breed.cpp` | Crossover / morph / mutate (below) |
| `storage/index.cpp` | Builds `voices.idx` + `files.idx` (spec in [SOFTWARE_ARCHITECTURE.md §7.2](../docs/SOFTWARE_ARCHITECTURE.md#72-voice-index-voicesidx-binary-little-endian)) |
| `storage/tags.cpp` | `tags.json` keyed by voice hash, so tags survive renames, moves and duplicates |
| `apps/librarian/*` | Browser, Bank Builder, Breeder screens |

### 4.2 Tasks & data flow

```text
UI (Core 0) ──search query──► Storage task: stream voices.idx pages (4 KB) → match → result ids (max 256 held)
UI ──"audition id"──► Storage: read 128 B from source file at offset → unpack → VCED (155 B)
                   ──► MidiEngine (Core 1): build F0 43 00 00 01 1B … cs F7 → qSysExTx[unit]
                   ──► BleTx: chunk to MTU-3, pace, retry   (or UsbHost: 4-byte event packets)
```

* **Index build:** walks `/fmputer/patches/` recursively, ~15 ms per bank file (estimated), with a progress bar. Incremental: unchanged files (same size + mtime) are skipped. 500 banks ≈ 16,000 voices ≈ 8 s full scan (🟡 estimate).
* **RAM:** one 4 KB index page, one 4,104-byte SysEx pool block, 256 result ids (1 KB). Total ≈ 10 KB.

### 4.3 Audition strategy (depends on probe P2)

| Probe outcome | Audition implementation |
|---|---|
| Single voice lands in an **edit buffer** without overwriting a slot | Ideal: send VCED on `SPACE`. |
| Single voice **overwrites a slot** | Reserve a user-chosen "scratch" preset slot. Before the first audition, send a PC to that slot, then VCED. |
| Single voice **ignored** | Fallback: write the voice into slot 32 of a "scratch bank" and send it (slow over BLE, ~1 s over USB). Show "Audition needs USB" if BLE banks also fail. |

### 4.4 Breeding algorithms (DX7-aware)

All operate on **unpacked VCED** with per-parameter metadata (`range`, `kind = continuous|enum|ratio|level|rate`).

* **Crossover:** choose the algorithm from a selected parent (or lock it). Then, **per operator** (not per byte), copy each operator's block from A or B by weighted coin flip. This keeps operator-internal coherence (EG + level + ratio belong together). Globals (LFO, pitch EG) are copied by group.
* **Morph:** linear interpolation `v = round(a + t·(b−a))` on continuous params. Enums snap at `t = 0.5`. **Frequency coarse/fine are interpolated in log-ratio space**, so a morph between 1:1 and 2:1 passes through musically sensible ratios. Only allowed when both parents share the algorithm (or ALG is locked).
* **Mutate:** Gaussian jitter scaled by `mutation × range × sensitivity[param]`. Output levels of **carriers** get lower sensitivity than modulators (to keep loudness stable). Ratios jump to neighbouring **harmonic** values (0.5, 1, 2, 3, …) with probability `p`, not to arbitrary fine values. Locks exclude parameter groups.
* **Safety post-pass:** clamp every value, ensure at least one carrier has output level ≥ 70, and cap feedback at 6 when mutation exceeds 50 % (avoids pure noise). The child's name is derived from the parents.
* Deterministic PRNG (xorshift32) seeded from the displayed seed.

### 4.5 microSD format

* Library: the user's original `.syx` files are **never modified**.
* `index/voices.idx`, `index/files.idx`: rebuildable caches.
* `index/tags.json`:

```json
{ "version": 1,
  "tags": { "3f9a12c4": ["brass", "80s"], "a01b77e0": ["pad"] },
  "fav":  ["3f9a12c4"],
  "notes": { "3f9a12c4": "great with chorus on" } }
```

* Backups: `/fmputer/patches/factory-backup/unitA-bank<n>-<date>.syx`, captured from the FM-1's own **V16 Bank Export**. If export over the active transport isn't available (P15), FMputer falls back to its shadow of the last bank it sent.

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-0** | DX7 codec + native unit tests (pack/unpack round-trip on public test banks, checksum, hash) | 100 % round-trip on fixtures, CI green |
| **MVP-1** | Index builder + name search + list UI (offline) | 10k voices searchable in < 300 ms on device |
| **MVP-2** | Audition over **USB** (single voice) and over **BLE** (pending probe P2) | Hear a selected patch within 200 ms of pressing `SPACE` |
| **v0.5** | Bank Builder + `.syx` export + bank send with confirm & progress | 4,104-byte bank delivered intact (verified by MIDI Lab capture) |
| **v0.7** | Tags, favourites, duplicate hiding, query syntax | |
| **v0.8** | Breeder: crossover, morph, mutate, locks, save | Children audition-able and saved/indexed |
| **v1.0** | Similar-sounds, crates (folder tree), dual-unit A/B compare, incremental rescans, polish | Docs + screenshots |
| **Later** | Wi-Fi drop-folder (upload `.syx` from a phone browser), Editor hand-off (idea 03), audition on the internal engine (idea 08) | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| BLE bank SysEx rejected or corrupted (P1) | USB path. Conservative pacing defaults. Per-unit "SysEx transport" setting. |
| Single-voice behaviour unknown (P2) | Three audition strategies (§4.3), chosen automatically from the probe report. |
| Malformed `.syx` in the wild | Tolerant parser, masking/clamping, "bad checksum" badge. Never crash on input. |
| Accidental overwrite of the user's presets | Typed `Y` confirm, guided Bank Export backup before writing, V16's own destination-bank prompt, and the firewall blocks non-DX7 M-VAVE restore traffic. |
