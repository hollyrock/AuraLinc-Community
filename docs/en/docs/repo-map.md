# Repo map

Where to find files in the public community repository [AuraLinc-Community](https://github.com/hollyrock/AuraLinc-Community).

## Folder structure

```text
AuraLinc-Community/
├── firmware/
│   ├── main/                      # EcoCONNECT control code (MicroPython)
│   │   ├── main.py
│   │   ├── hal_hardware.py
│   │   └── device.json.example
│   ├── pico2/                     # Pico 2 custom firmware
│   │   ├── auralinc_c_modules/    # Custom C module sources
│   │   │   └── board_power/
│   │   └── release/               # Ready-to-flash image (ecoconnect-pico2.uf2)
│   └── LICENSE-MIT.txt
├── hardware/
│   ├── main-board/                # Main board design files (KiCad)
│   │   └── libs/                  # Symbols and footprints
│   ├── steam-board/               # STEAM sensor board design files (KiCad)
│   │   └── libs/
│   └── LICENSE-CERN-OHL-P.txt
├── docs/                          # Source of this documentation site (VitePress)
│   └── LICENSE-CC-BY.txt
└── scripts/                       # Scripts for building the site and pre-publish checks
```

## What each folder contains

| Folder | Contents | License |
| --- | --- | --- |
| `firmware/main/` | Control code for measurement, transmission, and sleep | MIT |
| `firmware/pico2/auralinc_c_modules/` | C source of the low-power module `board_power` | MIT |
| `firmware/pico2/release/` | Ready-to-flash firmware (`.uf2`) | MIT |
| `hardware/main-board/` | Main board schematic and PCB data | CERN-OHL-P |
| `hardware/steam-board/` | STEAM sensor board schematic and PCB data | CERN-OHL-P |
| `docs/` | Documentation and workshop materials | CC BY |
| `scripts/` | Documentation build and pre-publish checks | — |

Schematic PDFs are also available from the documentation.

- [Main board schematic](/pdf/Schematic-EcoCONNECT.pdf)
- [STEAM sensor board schematic](/pdf/sch-steam-board.pdf)

## Where to go next

1. Get the big picture in [What is EcoCONNECT?](./what-is-ecoconnect)
2. Understand the hardware and control code in [Technical information](./tech/)
3. To look at the design, open `hardware/main-board/` or `hardware/steam-board/` in KiCad
4. Try custom firmware or your own LoRaWAN environment in [Maker's Space](./hack/)
