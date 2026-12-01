# sd-card/

Ready-to-copy microSD contents for every project in this repo. Format the card **FAT32** and copy the `lab/` folder to the card root. You should end up with `/lab/` on the card.

```
lab/
├── config.example.json      # rename to config.json; BLE addresses are filled by the pairing screen
├── profiles/
│   ├── fm1-stock-v16.json   # stock FM-1 V16: 8 parts, Effect Ch 16, full FX CC70–93 table with ranges
│   ├── fm1-open-v14.json    # FM1 Open V14: tracks 1–7 + drums on ch 10, per-engine CCs
│   └── generic-gm.json      # any General MIDI receiver
├── projects/                # per-app songs/patterns (written by the apps)
├── syx/                     # drop DX7 .syx banks here (SyxLab indexes them)
└── logs/                    # Switchboard monitor captures
```

## Profiles

Apps look up controls **by name** ("Cutoff", "Rev Mix", "Dist On"…), never by hard-coded CC number. That way one project works on stock V16, FM1 Open or a custom firmware. Format and rationale: [Connection Topologies §7](../docs/connection-topologies.md#7-device-profile-files-on-microsd).

Each profile has a `verified` block. After running the [2-minute verification script](../docs/hardware-reference.md#85-two-minute-verification-script-run-once-per-firmware) on your units, set `fxGroupOrder` / `partChannelDefaults` to `true`, fill in `date`, and commit the result.

| Field in `fm1-stock-v16.json` | Status |
|---|---|
| FX group boundaries (70–73 Filter … 90–93 Phaser) | ✅ official V16 release notes |
| Order inside each group (Switch, P1, P2, P3) and ranges | 🟡 carried over from the official V15 sheet |
| `partChannels` 1–8, `fxChannel` 16 | Lab convention (Plan A). Set these on the device. V16 defaults are undocumented. |
| `sysex.maxTrsBytes` 60 | 🟡 community report |
