# firmware/

There's no code yet. This folder will hold one PlatformIO workspace for all projects once a blueprint from [`ideas/`](../ideas/README.md) is picked.

## Planned layout

```
firmware/
├── platformio.ini            # one [env:<slug>] per project, shared base config
├── lib/
│   └── lab-core/             # shared library (see ideas/README.md → "Shared foundation")
│       ├── transport_trs/    # UART1/UART2 @ 31 250, real-time injection, SysEx pacing
│       ├── transport_ble/    # NimBLE central ×2, BLE-MIDI packetizer
│       ├── transport_usb/    # TinyUSB MIDI device / experimental host
│       ├── clock/            # gptimer 96 PPQN master, external follow
│       ├── router/           # (device, part) → (port, channel)
│       ├── profiles/         # /lab/profiles/*.json loader, CC lookup by name, range scaling
│       ├── ui_kit/           # 240×135 sprite widgets, Fn-arrow navigation
│       ├── input/            # TCA8418 keys + BMI270, single I²C owner
│       └── storage/          # low-priority SD writer, atomic saves
├── apps/
│   ├── 04-tiltfx/            # built first
│   ├── 08-switchboard/
│   ├── 01-twin-fm-groovebox/
│   └── …                     # one folder per idea, named after its blueprint file
└── test/                     # native-env unit tests (parsers, router, DX7 codec, Bjorklund)
```

## Baseline toolchain

PlatformIO with `espressif32@6.7.0` (Arduino-ESP32 2.0.x, M5Stack's recommended setup) and the `M5Cardputer`, `NimBLE-Arduino` 2.x, `MIDI Library` and `ArduinoJson` 7 libraries. The full annotated `platformio.ini` baseline is in [hardware-reference.md §3.1](../docs/hardware-reference.md#31-platformio-baseline--m5stacks-own-snippet-annotated).
