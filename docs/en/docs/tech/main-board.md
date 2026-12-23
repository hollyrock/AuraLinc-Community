# Main board

The main board is a 4-layer PCB that processes data from the sensors and sends it over LoRaWAN.
The design files are in `hardware/main-board/` (KiCad) and are published under the CERN-OHL-P license.

![summary](/images/docs/pict-main-board-summary.png)

## Overview

| Item | Details |
| --- | --- |
| MPU | Raspberry Pi Pico 2 (RP2350) |
| LoRaWAN module | A660-900T22 (either the bare module or the evaluation module can be mounted) |
| PCB | 4 layers |
| Power | 3x AA alkaline batteries (J1), or USB (Pico 2 Micro USB) |
| Sensor bus | I2C0 (GP20 = SDA / GP21 = SCL) → J2 |
| LoRaWAN link | UART0 (GP0 = TX / GP1 = RX, 9600 bps, 47 Ω series resistors), AUX = GP3 |
| Battery voltage | VSYS measured on GP29 (ADC3, 1/3 divider) |

## Structure

The MPU is a Raspberry Pi Pico 2, connected to the LoRaWAN module (A660-900T22) over UART.
It talks to the sensors on the STEAM sensor board over an I2C bus.

Either the bare LoRaWAN module or its evaluation module can be mounted.
To check LoRaWAN behavior, mounting the evaluation module on pin headers makes debugging easier.

When powered over USB, a VBUS-controlled P-MOSFET (Q1) switches off the battery supply.
The control code puts unused GPIOs into high impedance (or pull-down) to keep the idle current low.

- [Main board schematic (PDF)](/pdf/Schematic-EcoCONNECT.pdf)

## Connectors and pin assignments

![main board](/images/docs/main-board.png)

| Connector | Pin assignment | Purpose |
| --- | --- | --- |
| J1 | 1 : GND<br>2 : VBAT sens.<br>3 : VBAT<br>4 : Reserve | To the battery box |
| J2 | 1 : SCL<br>3 : SDA<br>5 : 3V3<br>2/4/6/7/8 : GND | To the STEAM sensor board |
| J4 | 1 : VBUS<br>2 : 3V3_EN<br>3 : 3V3<br>4 : ADC_VREF<br>5 : AGND<br>6 : GPIO19<br>7 : GPIO18<br>8 : GPIO17 | Expansion connector (wired to Pico 2 pins) |
| J5 / J8 | 1 : GPIO16<br>4 : VSYS<br>6 : J8 P4<br>7 : J8 P5<br>10 : J8 P1<br>2/3/5/8/9/11/12 : GND | For add-on boards (reserved) |
| J6 | 1 : GPIO2<br>2 : GPIO4<br>3 : GPIO5<br>4 : GPIO6<br>5 : GPIO7<br>6 : GPIO8<br>7 : GPIO9<br>8 : GPIO10<br>9 : GPIO11<br>10 : GPIO12<br>11 : GPIO13<br>12 : GPIO15 | Expansion connector (wired to Pico 2 pins) |
| J7 | 1 : VCC<br>2 : CTS<br>3 : SETB<br>4 : GND<br>5 : TXD<br>6 : XRES | Firmware update for the LoRaWAN module (A660-900T22) |

- When using the STEAM sensor board, J1 and J2 are used.
- The pins on the expansion connectors (J4 / J6) are free to use.
- The add-on board connectors (J5 / J8) are reserved for future expansion.
- J7 is used to update the LoRaWAN module's firmware.

## Pico 2 pin usage

| GPIO | Use |
| --- | --- |
| GP0 / GP1 | LoRaWAN module UART (TX / RX) |
| GP3 | LoRaWAN module AUX |
| GP20 / GP21 | I2C0 SDA / SCL (STEAM sensor board) |
| GP25 | Used while measuring VSYS (on Pico 2 W) |
| GP29 | VSYS voltage measurement (ADC3) |
| Others | Broken out to J4 / J5 / J6 / J8 (unused by the control code) |

## Modifying the board

- To connect your own sensor to an expansion connector, add the pin settings to `hal_hardware.py` in the [control code](./firmware-main).
- To redesign the board, open the project in KiCad using the symbols and footprints in `hardware/main-board/libs/`.
