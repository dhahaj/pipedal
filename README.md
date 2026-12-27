# PiPedal Stomp Box

A controller board for [PiPedal](https://github.com/rerdavies/pipedal), the guitar effects processor for Raspberry Pi. It has eight buttons, two knobs and a small LCD, built around a [Waveshare RP2350-LCD-0.96](https://www.waveshare.com/wiki/RP2350-LCD-0.96) module.

![Angled view of the assembled board](images/6e9d675b-6f56-4ed9-9445-754879880e9b.PNG)

This repository contains the Altium Designer hardware files, currently at Rev 1.0. It does not include firmware.

## Features

- Six snapshot buttons (SNAP 1 to SNAP 6), plus NEXT and PREV
- Two 20k potentiometers, read by the RP2350's ADC
- 0.96" 160×80 colour LCD on the module
- Power LED and one LED controlled by firmware
- Two 4-pin JST XH connectors for spare GPIO and 3.3 V
- UART0 header for serial debugging
- USB-C on the module, accessible at the board edge

| Front | Back |
| --- | --- |
| ![Front of the board](images/Front.png) | ![Back of the board](images/Back.png) |

## Pin assignments

### Controls and LEDs

| Function | Ref | GPIO | Module pin |
| --- | --- | --- | --- |
| SNAP 1 | S1 | GP2 | 4 |
| SNAP 2 | S2 | GP3 | 5 |
| SNAP 3 | S3 | GP4 | 6 |
| SNAP 4 | S4 | GP5 | 7 |
| SNAP 5 | S5 | GP6 | 9 |
| SNAP 6 | S6 | GP7 | 10 |
| NEXT | S7 | GP14 | 19 |
| PREV | S8 | GP15 | 20 |
| Left knob | R1 | GP27 (ADC1) | 32 |
| Right knob | R3 | GP26 (ADC0) | 31 |
| User LED | D2 | GP18 | 24 |
| Power LED | D1 | None (3.3 V rail) | 36 |

Notes for firmware:

- The buttons connect to GND and have no pull-up resistors on the board. Enable the internal pull-ups and treat the inputs as active low.
- The user LED is active high.
- The knobs run between the module's VREF pin and GND. Each wiper has a 100 nF capacitor and a 1 MΩ pull-down to GND.

### LCD

The schematic reserves these pins for the module's LCD. They are not routed anywhere else on the board.

| Signal | GPIO |
| --- | --- |
| DC | GP8 |
| CS | GP9 |
| CLK | GP10 |
| DIN | GP11 |
| RST | GP12 |
| BL | GP13 |

### Connectors

J1 and J2 are JST B4B-XH-A headers. J3 is a 3-pin 2.54 mm header.

| Pin | J1 | J2 | J3 (UART0) |
| --- | --- | --- | --- |
| 1 | GP20 | GND | RX (GP1) |
| 2 | GP21 | GP19 | TX (GP0) |
| 3 | GND | GP22 | GND |
| 4 | 3V3 | GP28 (ADC2) | – |

GP20 and GP21 can be used as I2C0 SDA and SCL, so J1 can connect an I2C device. The board has no I2C pull-ups.

TX and RX are named from the module's side: connect TX to the adapter's RX, and RX to its TX. All GPIO signals are 3.3 V.

## Bill of materials

| Ref | Qty | Part | Value or part number |
| --- | --- | --- | --- |
| M1 | 1 | Waveshare RP2350-LCD-0.96 | |
| S1–S8 | 8 | Tactile switch, SPST-NO | TE FSM4JSMA footprint |
| R1, R3 | 2 | RK097 potentiometer | 20k |
| R2, R4 | 2 | Resistor, 0603 | 1 MΩ, CRGH0603F1M0 |
| R5, R6 | 2 | Resistor, 0603 | 1 kΩ, CRCW06031K00FKEB |
| C1, C2 | 2 | Capacitor, 0603 | 100 nF, 0603ZD104KAT2A |
| D1, D2 | 2 | 5 mm red LED | LTL-5223 |
| J1, J2 | 2 | 4-pin JST XH header | B4B-XH-A |
| J3 | 1 | 1×3 pin header, 2.54 mm | |

## Board details

- Size: 103.05 × 51.45 mm, with notched corners
- Layers: 2
- Mounting: four 3.2 × 5 mm plated slots, connected to GND

## Repository contents

| File | Description |
| --- | --- |
| `PiPedal.PrjPcb` | Altium project; open this first |
| `Sheet1.SchDoc` | Schematic |
| `PCB1.PcbDoc` | PCB layout |
| `Job1.OutJob` | Output job for Gerber X2 files |
| `Sketch1.dxf` | Board outline and mounting slots |
| `images/` | Board renders |

## Generating fabrication files

Generated files are not tracked in git. To create them:

1. Open `PiPedal.PrjPcb` in Altium Designer. The project was last exported with version 26.
2. Open `Job1.OutJob` and generate the Gerber X2 output.
3. Collect the files from `Project Outputs for PiPedal/GerberX2/`. The set includes the drill files.

## Using it with PiPedal

PiPedal can be controlled over MIDI. Its [system MIDI bindings](https://rerdavies.github.io/pipedal/UsingMidi.html) can select up to six snapshots within a preset and move to the next or previous preset, which matches the buttons on this board. Firmware for the RP2350 needs to turn button and knob changes into MIDI messages, for example as a USB MIDI device.
