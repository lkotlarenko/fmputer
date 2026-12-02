# Contributing to FMputer

Thanks for helping turn the Cardputer-Adv into the missing brain for the M-VAVE FM-1! This guide covers how the repo is organised and the conventions we follow.

> By participating you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Project status

FMputer is in the **design phase**. The repository currently holds research and blueprints:

* [`docs/HARDWARE_AND_MIDI_SPEC.md`](docs/HARDWARE_AND_MIDI_SPEC.md): hardware facts and protocols
* [`docs/SOFTWARE_ARCHITECTURE.md`](docs/SOFTWARE_ARCHITECTURE.md): firmware architecture
* [`ideas/`](ideas/INDEX.md): ranked app blueprints

Firmware (`firmware/`, PlatformIO) starts after the maintainer approves the build plan.

## Ground rules (non-negotiable)

1. **Zero soldering.** Every feature must work with an unmodified Cardputer-Adv and unmodified FM-1(s) over **BLE MIDI** or **USB-C MIDI** (an off-the-shelf OTG cable or powered hub is fine). No breadboards, no TRS MIDI circuits, no custom adapters.
2. **Stock FM-1 firmware.** We target official **V16** (with V15 fallbacks). Never require users to flash their synth. Never send M-VAVE firmware-update or factory-restore SysEx.
3. **Mark your confidence.** In docs, label facts as ✅ Verified, 🟡 Derived, or 🔬 Probe (see the legend in the [spec](docs/HARDWARE_AND_MIDI_SPEC.md)). If you confirm something on hardware, update the tag and cite your probe report.
4. **Privacy & hygiene.** No real names beyond public handles, no emails, no absolute file paths from your machine (home directories, user-profile folders), no credentials, no BLE MAC addresses of your devices in committed files or probe reports.
5. **Licence compatibility.** The project is MIT. Only bring in code under MIT, BSD, Apache-2.0, Zlib, or similar permissive licences. **No GPL code**, including from the (excellent) FM-1 custom-firmware community. Reimplement from specs instead.

## How to contribute

### Reporting hardware findings (very welcome!)

The FM-1 sends almost no data back, so community probe results are gold. Open an issue titled `Probe: <question id> on <firmware>` (e.g. `Probe: P3 on V16`) and include:

* FM-1 firmware version and approximate purchase date (flash-chip revision matters for some topics)
* Transport (BLE or USB; cable or hub model if USB)
* What you sent (hex), what you heard/saw, and an anonymised probe JSON if available

### Proposing a new app idea

Copy the structure of an existing blueprint in [`ideas/`](ideas/INDEX.md) (all five sections: limitation & rank, connection mode, UI & keys, architecture, roadmap), score it with the rubric in [`ideas/INDEX.md`](ideas/INDEX.md#2-scoring-rubric), and open a PR. Gimmicks without a clear FM-1 gap will be politely declined.

### Pull requests

1. Fork and create a branch: `docs/<topic>`, `feat/<app>-<thing>`, `fix/<thing>`.
2. Keep PRs focused; one logical change per PR.
3. Run the docs check before pushing (see below).
4. Fill in the PR description: what, why, how verified.

## Conventions

### Commits

[Conventional Commits](https://www.conventionalcommits.org/) style:

```text
docs(spec): confirm V16 filter CC ceilings on hardware
feat(librarian): add duplicate hiding by voice hash
fix(ble): retry SysEx chunk on ENOMEM instead of dropping
```

### Markdown

* One `#` H1 per file; sentence-case headings; tables for specs.
* Relative links between docs (`../docs/...`). Every link must resolve.
* Code blocks always have a language tag (`c`, `cpp`, `json`, `ini`, `text`).
* Hex bytes written as `F0 43 00 …` (uppercase, space-separated).

### Firmware (once it starts)

* C++17, PlatformIO, Arduino-ESP32 ≥ 3.0 on ESP-IDF.
* `clang-format` (config to be added), 4-space indent, 100 columns.
* No dynamic allocation in the MIDI engine path; static queues and pools.
* Unit tests for every codec (DX7, BLE-MIDI, USB-MIDI, scaling) in the PlatformIO `native` environment.
* File/dir names: `snake_case.cpp`, classes `PascalCase`, functions `camelCase`, constants `kPascalCase`, macros `FMP_UPPER_CASE`.

### Docs check

Before pushing, verify:

* all relative Markdown links and `#anchors` resolve,
* no personal paths, emails or credentials (search for home-directory paths and `@` addresses; only intentional URLs should match),
* no trailing whitespace.

A scripted checker will be added under `tools/` alongside the firmware.

## Questions

Open a GitHub Discussion or issue. Please keep conversations kind and on-topic. 💜
