# HackPad

A small 9-key macropad that I designed as part of my Hack Club hardware project.

I wanted to build my own macropad instead of buying one, so I worked on the PCB, case, and firmware separately. This repository contains the files for the project.

[![Built with Hack Club](https://hackclub.com/assets/hackClubLogoRed.svg?dpl=dpl_CQGn6LyKfXLdmCgbW3HM4Ux6qqpL)](https://hackclub.com/)

## Preview

### PCB
![HackPad PCB](Screenshot/pcb.png)

### Schematic
![HackPad schematic](Screenshot/schematic.png)

### Case design
![HackPad case](Screenshot/top.png)
![HackPad case](Screenshot/bottom.png)

### Screw
![HackPad case](Screenshot/screw.png)

## Features

- 9 mechanical keys in a 3×3 layout
- Seeed Studio XIAO RP2040 microcontroller
- Custom-designed PCB
- 3D-printed enclosure
- KMK firmware
- Compact design for everyday shortcuts

## Hardware

The main components used in this project are listed in `BOM.csv`.

Some of the main parts include:

- Seeed Studio XIAO RP2040
- Mechanical keyboard switches
- Keycaps
- Custom PCB
- 3D-printed top and bottom case
- Screws and mounting hardware

## Repository structure

```text
HackPad/
├── 3D Printed Files/
│   └── Case design files
├── Firmware/
│   └── KMK/
│       └── Firmware files
├── PCB/
│   └── PCB and schematic files
├── Screenshot/
│   └── Project screenshots
├── BOM.csv
└── README.md
```

## Firmware

The firmware is based on KMK and runs on the RP2040.

The firmware files are available in the `Firmware/KMK` folder.

## PCB and case

The PCB was designed specifically for this macropad. The enclosure was designed separately and can be found in the `3D Printed Files` folder.

## Building the project

1. Get the components listed in `BOM.csv`.
2. Fabricate the PCB using the provided design files.
3. Print the enclosure using the 3D files.
4. Assemble the switches, keycaps, PCB, and case.
5. Set up the KMK firmware on the XIAO RP2040.
6. Connect the macropad and test the keys.

## What I learned

This project helped me understand more about PCB design, mechanical design, firmware, and how all the parts of a hardware project fit together. I also got to work with CAD and 3D printing while designing the enclosure.

It took some trial and error to get the different parts to fit together, but that was a useful part of building it.

---

Made as a personal hardware project with Hack Club.

