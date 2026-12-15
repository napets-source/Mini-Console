# Mini Console (MC-G1.0)

A small handheld game console built around the ESP32-S3, with a 0.96" OLED,
a D-pad, A/B/Start/Select buttons and a buzzer, powered over USB-C.
Designed in KiCad 10 as a PCB design learning project.

<p align="center">
  <img src="docs/render.png" width="100%" alt="Mini Console PCB, front and back">
</p>

> The render above shows V2.0. The current version (V2.1) has small changes,
> so use the image as a reference only.

## Status

| Version | Status |
|---|---|
| **V2.1** | Current design. Not yet manufactured. |
| V2.0 | Never ordered. Superseded by V2.1. |
| V1.0 | Never built or tested. Superseded by V2.0. |

Firmware and a 3D-printed case are planned.

## Changelog

**V2.1**
- Added an exposed pad on the back of the ESP32's ground pad, so it can be
  hand-soldered from underneath
- Mounting holes added to the schematic, with round copper clearance around them
- Tighter routing for better ground fill

**V2.0**
- Bigger board (80 × 120 mm) with room under the Wi-Fi antenna
- AP7361C 1 A regulator, extra decoupling, pull-ups on all buttons
- Ground fill on both layers with stitching vias

## Features

- ESP32-S3-WROOM-1-N8 (Wi-Fi + Bluetooth LE, 8 MB flash)
- 0.96" 128×64 I2C OLED on a plug-in socket
- D-pad, A, B, Start, Select (all with 10 kΩ pull-ups)
- Reset and Boot buttons
- Buzzer driven by a PN2222A transistor
- Power LED
- USB-C for power and programming (native USB, no extra USB chip)
- AP7361C 3.3 V regulator (1 A), sized for Wi-Fi use
- Board size: 80 × 120 mm, 2 layers

## Pin map

| Function | GPIO |
|---|---|
| Up | IO4 |
| Down | IO5 |
| Left | IO6 |
| Right | IO7 |
| A | IO15 |
| B | IO16 |
| Select | IO17 |
| Start | IO18 |
| OLED SDA | IO8 |
| OLED SCL | IO9 |
| Buzzer | IO12 |
| Boot | IO0 |
| USB D− / D+ | IO19 / IO20 |

Buttons are **active low**: they read `LOW` when pressed.
The OLED uses I2C address `0x3C`.

## Display

Any 0.96" **SSD1306** I2C OLED module should work, **as long as its pins are in
this order: GND, VCC, SCL, SDA**. Some modules swap GND and VCC, so check before
plugging one in. Tested with an ELEGOO 0.96" module.

The board does not add its own I2C pull-ups, because most modules already have
them. If yours doesn't, it won't work without adding 4.7 kΩ pull-ups.

## Parts

SMD parts (with LCSC part numbers) are listed in
`kicad/production/v2.1/MC-G1.0-v2.1_bom.csv`.

Hand-soldered through-hole parts:

| Part | Qty |
|---|---|
| 6 × 6 mm tactile button | 10 |
| 5 mm red LED | 1 |
| 12 mm passive buzzer | 1 |
| PN2222A NPN transistor (TO-92) | 1 |
| 1×4 female pin socket, 2.54 mm | 1 |

## Flashing

The ESP32-S3 is programmed straight over USB-C. If the board stops showing up
on your computer (for example, after uploading broken firmware):
hold **Boot**, tap **Reset**, then release **Boot** and upload again.

## Repo layout

- `kicad/`: schematic, PCB, custom footprints
- `kicad/production/v2.1/`: Gerbers, BOM and position files for ordering

## License

MIT (see `LICENSE.md`).
The modified ESP32-S3-WROOM-1 footprint is licensed under CC BY-SA 4.0.
See `kicad/README.md` for details.
