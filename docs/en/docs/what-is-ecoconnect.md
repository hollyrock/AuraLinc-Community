# What is EcoCONNECT?

EcoCONNECT is an **open-source LoRaWAN IoT device** for the AuraLinc environmental monitoring system.

It runs on batteries for long periods, measures temperature, humidity, air pressure, and light, and sends the data over LoRaWAN.
The schematics, PCB data, control code, and firmware are all public, so you are free to modify it, add your own sensors, or "hack" it for uses beyond environmental monitoring.

Use it in school and community workshops, for environmental monitoring on farms, or in clubs and maker spaces taking on IT engineering.

![summary](/images/docs/pict-main-board-summary.png)

## Components

EcoCONNECT consists of the following parts.

| Component | Role | Availability |
| --- | --- | --- |
| Main board | Carries the Pico 2 and LoRaWAN module; handles data processing and transmission | Open hardware (CERN-OHL-P) |
| STEAM sensor board | Carries the temperature, humidity, pressure, and light sensors | Open hardware (CERN-OHL-P) |
| Control code (`main.py` etc.) | MicroPython code that controls measurement, transmission, and sleep | Open source (MIT) |
| Pico 2 custom firmware | MicroPython with a built-in low-power module | Open source (MIT) |
| Soil sensor | Measures soil moisture, temperature, and EC (for the AuraLinc commercial edition) | Not public |

::: info
The soil sensor is closed hardware, so this community does not cover its circuit or control details.
:::

## Specifications

| Item | Details |
| --- | --- |
| MPU | Raspberry Pi Pico 2 (RP2350) |
| Communication | LoRaWAN (A660-900T22, AS923 / Japan 920 MHz band, Class A, OTAA) |
| Sensors | Temperature, humidity, pressure (BME280); light (BH1750) |
| Sensor bus | I2C (GP20 = SDA / GP21 = SCL, 400 kHz) |
| Power | 3x AA alkaline batteries, or USB (Micro USB) |
| Language | MicroPython (with custom modules) |
| Transmission interval | Every 2 hours (default; change with `SLEEP_TIME_MS` in `main.py`) |
| Idle behavior | Deep sleep using RP2350 POWMAN (reboots on wake-up and runs `main.py`) |
| Expansion | GPIO expansion connectors (J4 / J6), add-on board connectors (J5 / J8) |
| Design tool | KiCad |

## How it works

1. Wake up (power on, or return from deep sleep)
2. Check the LoRaWAN network connection (join via OTAA if not connected)
3. Measure with the sensors
4. Send the data
5. Deep sleep (2 hours), then back to step 1

## Technical documents

To learn more about what is inside EcoCONNECT, see [Technical information](./tech/).

| Document | Contents |
| --- | --- |
| [Main board](./tech/main-board) | Board structure, connectors, pin assignments, schematic |
| [STEAM sensor board](./tech/steam-board) | Sensors, connectors, cabling |
| [Control code (main.py)](./tech/firmware-main) | Measurement, transmission, sleep logic, and settings |
| [Pico 2 custom firmware](./tech/firmware-pico2) | Low-power module `board_power` and how to flash it |

## Let's hack

| Document | Contents |
| --- | --- |
| [Build custom firmware for Pico 2](./hack/custom-firmware) | Add your own C module to MicroPython |
| [Build a minimal LoRaWAN environment](./hack/lorawan) | Receive EcoCONNECT data with a gateway and ChirpStack |

If you use the AuraLinc dashboard (commercial edition), see [Use with AuraLinc](./auralinc/).
