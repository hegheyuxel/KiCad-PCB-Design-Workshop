# KiCad PCB Design Workshop

A hands-on PCB design workshop I prepared and taught for my university robotics team's electrical-electronics group. It takes people from opening KiCad for the first time to designing a working ESP32-C6 board and preparing it for manufacturing.

> The course material is written in **Turkish**. This README gives an English overview.

![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)
![ESP32-C6](https://img.shields.io/badge/ESP32--C6-RISC--V-E7352C?logo=espressif&logoColor=white)
![Language](https://img.shields.io/badge/material-Turkish-lightgrey)

## Why this exists

I'm mostly self-taught in PCB design, so I know where beginners get stuck: the interface, reading datasheets, and small mistakes that ERC never catches. This workshop is the guide I wish I had when I started. It focuses on a repeatable workflow instead of memorizing buttons:

**study a reference board → read the datasheet → draw the schematic → check parts → lay out the PCB → pass DRC → manufacture**

## Part 1

Course notes: [`Docs/Part-1/Devre Tasarimi Odev 1.pdf`](Docs/Part-1/Devre%20Tasarimi%20Odev%201.pdf)

| Section | Topic | Highlights |
|---------|-------|------------|
| I | KiCad interface | Every editor in the project manager and what it's for |
| II | Schematic editor | ERC, the shortcuts you actually use, connected vs. unconnected wires |
| III | PCB editor | Layers, Board Setup, pre-defined track/via sizes, DRC |
| IV | Assignment | ESP32-C6 board with a starter schematic and a step-by-step checklist |
| V | Resources | Datasheets, reference schematics and open-source projects for every option |

### Example from class

[`example/part-1/`](example/part-1/) is a **32 V → 3.3 V buck converter (AP63203)** designed straight from the datasheet during the lesson, including the two real wiring mistakes I made and how to catch them.

### Assignment

Participants design an ESP32-C6 board in KiCad, starting from the starter project in [`homework/Part1/`](homework/Part1/) (USB-C, CC and series resistors and the ESP32-C6-MINI-1 module already placed). They can choose between:

- **A) Dev board:** a clean, working ESP32-C6 board powered and programmed over USB-C.
- **B) Project board:** the same core plus one project, for example an e-paper badge, an Arduboy-style handheld, a Zigbee/Thread sensor, a macro pad, a mini weather station or a WS2812 LED controller.

Every board must include ESD protection, native USB on GPIO12/13, a 500 mA+ 3.3 V LDO, an EN (reset) RC circuit, a BOOT button on GPIO9, LEDs, pin headers, a 2-layer board with a ground plane and a clear antenna keep-out, and zero DRC errors.

**AI policy:** AI tools are allowed, but as a tutor, not a ghostwriter: *"teach me and I'll do it"* instead of *"do it for me"*. Every pin number and value has to be checked against the datasheet.

## My own board: Noin Fuel ESP32

[`projects/Noin_Fuel_Esp32/`](projects/Noin_Fuel_Esp32/) is an ESP32 board I designed from scratch outside the course.

- Schematic (PDF): [`Noin_Fuel_Esp32.pdf`](projects/Noin_Fuel_Esp32/Noin_Fuel_Esp32.pdf)
- Bill of materials: [`bom/`](projects/Noin_Fuel_Esp32/bom/)

<!-- Add a short description and a 3D render here, e.g.:
![Noin Fuel ESP32](projects/Noin_Fuel_Esp32/3d.png)
-->

## Repository structure

```
.
├── Docs/
│   └── Part-1/
│       └── Devre Tasarimi Odev 1.pdf   # course notes + assignment (Turkish)
├── example/
│   └── part-1/                         # 32 V → 3.3 V buck converter from class
│       ├── 32vTO3v.kicad_pro
│       ├── 32vTO3v.kicad_sch
│       └── 32vTO3v.kicad_pcb
├── homework/
│   └── Part1/                          # starter project for the assignment
│       ├── odev.kicad_pro
│       ├── odev.kicad_sch
│       └── odev.kicad_pcb
├── projects/
│   └── Noin_Fuel_Esp32/                # my own ESP32 board
│       ├── bom/
│       ├── Noin_Fuel_Esp32.kicad_pro
│       ├── Noin_Fuel_Esp32.kicad_sch
│       ├── Noin_Fuel_Esp32.kicad_pcb
│       └── Noin_Fuel_Esp32.pdf
├── .gitignore
├── LICENSE                             # MIT (KiCad projects)
├── LICENSE-DOCS.md                     # CC BY 4.0 (course material)
└── README.md
```

New parts of the workshop will follow the same pattern: `Docs/Part-2/`, `example/part-2/`, `homework/Part2/`.

## Getting started

1. Install [KiCad](https://www.kicad.org/download/) (9.x recommended).
2. Read the Part 1 course notes in `Docs/Part-1/`.
3. Open `homework/Part1/odev.kicad_pro` in KiCad and follow the checklist in section IV.
4. Submit your own public repo and link this one in your README.

## Key references

- [ESP32-C6 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c6/)
- [ESP32-C6-MINI-1 datasheet](https://documentation.espressif.com/esp32-c6-mini-1_mini-1u_datasheet_en.pdf)
- [ESP32-C6-DevKitC-1 schematic](https://dl.espressif.com/dl/schematics/esp32-c6-devkitc-1-schematics.pdf)
- [Olimex ESP32-C6-DevKit-Lipo](https://www.olimex.com/Products/IoT/ESP32-C6/ESP32-C6-DevKit-Lipo/open-source-hardware) (open-source board with the same module)

The full list (30+ links grouped by project) is in section V of the course notes.

## Student boards

*Coming soon: a gallery of boards designed by participants.*

## About

Made by **ME** ([@hegheyuxel](https://github.com/hegheyuxel)), electrical-electronics student and member of the team's EE group. Feedback and pull requests are welcome.

## License

- **KiCad projects** (schematics, PCBs, BOMs): [MIT](LICENSE)
- **Course notes:** [CC BY 4.0](LICENSE-DOCS.md)

Third-party screenshots, product photos and datasheets belong to their respective owners and are used for educational purposes only.
