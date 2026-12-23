# Technical information

EcoCONNECT, taken apart. This section explains how the hardware and software work.

## Hardware

| Document | Contents | Design files |
| --- | --- | --- |
| [Main board](./main-board) | Board structure, connectors, pin assignments | `hardware/main-board/` |
| [STEAM sensor board](./steam-board) | Sensors, connectors, cabling | `hardware/steam-board/` |

## Software

| Document | Contents | Source |
| --- | --- | --- |
| [Control code (main.py)](./firmware-main) | Measurement, transmission, sleep logic, and settings | `firmware/main/` |
| [Pico 2 custom firmware](./firmware-pico2) | Low-power module and how to flash it | `firmware/pico2/` |

## System overview

| Layer | Component | Connection |
| --- | --- | --- |
| Sensing | STEAM sensor board (BME280 / BH1750) | I2C (sensor board J1 ⇔ main board J2) |
| Processing | Raspberry Pi Pico 2 on the main board + control code | — |
| Communication | A660-900T22 LoRaWAN module | UART to the Pico 2 |
| Destination | LoRaWAN gateway → network server | 920 MHz band radio |
| Power | 3x AA alkaline batteries (J1), or USB | — |

If you want to modify the firmware yourself, head to [Maker's Space](../hack/).
