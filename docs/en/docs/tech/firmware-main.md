# Control code (main.py)

MicroPython code that controls EcoCONNECT's measurement, transmission, and sleep.
The source is in `firmware/main/` and is published under the MIT license.

| File | Contents |
| --- | --- |
| `main.py` | Main logic (sensor measurement, LoRaWAN join and uplink, deep sleep) |
| `hal_hardware.py` | Hardware abstraction layer (pin setup, I2C / UART init, battery voltage, sleep) |
| `device.json.example` | Template for LoRaWAN connection settings |

::: warning
The control code is designed to run on the [Pico 2 custom firmware](./firmware-pico2).
It also runs on stock MicroPython, but the idle current is much higher and the batteries drain faster.
:::

## How it works

`main.py` runs its job once and then enters deep sleep.
On wake-up the whole chip reboots and `main.py` runs again from the top.

1. **Initialize**: put unused GPIOs into a low-power state and initialize I2C0 and UART0
2. **Detect sensors**: auto-detect the BME280 address (0x76 / 0x77) and load its calibration coefficients
3. **Secure a LoRaWAN session** (`_ensure_lorawan_session`)
   1. If the LoRaWAN module is still joined, use it as is
   2. If not joined and `session.json` exists, restore the saved session keys as ABP
   3. Otherwise, join via OTAA with the keys in `device.json` and save the obtained session keys to `session.json`
4. **Measure**: read temperature, humidity, pressure, light, and battery voltage (VSYS)
5. **Send**: send the data as a confirmed uplink (up to 3 attempts)
6. **Sleep**: put the sensors and LoRaWAN module into low-power mode and deep sleep for 2 hours

If the device cannot join the LoRaWAN network, it retries after 60 seconds.
If sending fails, `session.json` is deleted and the next cycle starts again from OTAA.

## Payload

The payload is 8 bytes, big-endian (`struct` format `>BBHHH`), sent on FPort 1.

| Byte | Type | Field | Unit / conversion | Invalid value |
| --- | --- | --- | --- | --- |
| 0 | uint8 | Temperature | °C (integer, 0–254) | `0xFF` |
| 1 | uint8 | Humidity | % (integer, 0–254) | `0xFF` |
| 2–3 | uint16 | Light | lx (0–65534) | `0xFFFF` |
| 4–5 | uint16 | Pressure | hPa (integer) | `0xFFFF` |
| 6–7 | uint16 | Battery voltage (VSYS) | mV | `0xFFFF` |

- Any field whose sensor read fails is set to the invalid value. If all sensors fail, nothing is sent.
- In the current format, temperatures below 0 °C become the invalid value (`0xFF`). Handling sub-zero temperatures requires changing the payload format.
- Right after an OTAA join, a 1-byte join confirmation (`0x01`) is sent as an unconfirmed uplink.

Decoding example (Python):

```python
import struct

def decode(payload: bytes) -> dict:
    t, h, lux, hpa, mv = struct.unpack(">BBHHH", payload)
    return {
        "temperature_c": None if t == 0xFF else t,
        "humidity_pct": None if h == 0xFF else h,
        "lux": None if lux == 0xFFFF else lux,
        "pressure_hpa": None if hpa == 0xFFFF else hpa,
        "battery_mv": None if mv == 0xFFFF else mv,
    }
```

## Main settings

You can change the behavior with the constants at the top of `main.py`.

| Constant | Default | Meaning |
| --- | --- | --- |
| `SLEEP_TIME_MS` | `7_200_000` (2 hours) | Interval between measurements and uplinks |
| `DEBUG_USB` | `False` | `True` keeps USB enabled during sleep (higher current) |
| `DEBUG_LOG` | `False` | `True` prints runtime logs |
| `DEBUG_I2C_SCAN` | `False` | `True` lists I2C devices at boot |
| `LORA_REGION` | `3` | LoRaWAN region (AS923) |
| `LORA_MAX_TX_POWER` | `13` | Maximum transmit power (dBm) |
| `LORA_CRXP_PARAMS` | `"0,2,923200000"` | RX2 window settings (923.2 MHz) |
| `LORA_DTRX_CONFIRM` | `1` | `1` for confirmed uplinks |
| `LORA_DTRX_NB_TRIALS` | `3` | Number of transmission attempts |
| `LORA_APP_FPORT` | `1` | Application port |
| `LORA_JOIN_TIMEOUT_MS` | `120_000` | How long to wait for an OTAA join |
| `LORA_FAIL_RETRY_SLEEP_MS` | `60_000` | Wait before retrying after a failed join |

::: danger Radio regulations
Transmit power, frequency, and airtime are regulated by law in every country. In Japan, LoRaWAN must comply with the Radio Act (ARIB STD-T108).
If you change any LoRaWAN constants, keep them within the regulations that apply where you operate.
:::

## hal_hardware.py

The `Board` class and helper functions that hold all hardware-dependent logic.

| Item | Setting |
| --- | --- |
| I2C0 | SDA = GP20, SCL = GP21, 400 kHz |
| UART0 (LoRaWAN) | TX = GP0, RX = GP1, 9600 bps, AUX = GP3 |
| Battery voltage | Averages 10 readings of GP29 (ADC3) and multiplies by the 3x divider ratio (`read_batt_mv()`) |
| Sleep | `go_deepsleep_ms()` calls `board_power.dormant_ms()`; falls back to `machine.deepsleep()` if the module is missing |

To connect your own sensor to an expansion connector, add the pin definitions and initialization to the `Board` class and register the pins in `active_gpio_pins()` (unregistered pins are pulled down before sleep).

## Installation

### 1. Flash the firmware

First flash the [Pico 2 custom firmware](./firmware-pico2#flashing).

### 2. Prepare device.json

Download `main.py`, `hal_hardware.py`, and `device.json.example` from `firmware/main/`.

Write your LoRaWAN connection settings into `device.json.example` and rename it to `device.json`.

```json
{
  "deveui": "0123456789ABCDEF",
  "appeui": "0000000000000000",
  "appkey": "0123456789ABCDEF0123456789ABCDEF"
}
```

| Key | Length | Where to get it |
| --- | --- | --- |
| `deveui` | 16 hex digits | Unique to the LoRaWAN module; check the documents that came with it |
| `appeui` (JoinEUI) | 16 hex digits | The value set on your network server |
| `appkey` | 32 hex digits | The key issued or set on your network server |

`appeui` and `appkey` are decided when you register the device on the network server.
To build your own environment, see [Build a minimal LoRaWAN environment](../hack/lorawan).

### 3. Copy the files to the Pico 2

With `mpremote` you can copy files from the command line.

```bash
pip install mpremote
mpremote cp main.py hal_hardware.py device.json :
mpremote reset
```

::: warning
Once `main.py` is on the board, USB is disabled during deep sleep and the board disappears from your PC.
To update files, connect with `mpremote` and press `Ctrl+C` right away to stop `main.py`, or flash the firmware again.
:::

When copying is done, unplug the USB cable and turn on the power switch.
`main.py` runs at boot and starts sending data.

::: tip
To check operation, set `DEBUG_LOG = True`, `DEBUG_USB = True`, and `SLEEP_TIME_MS = 60_000`. You can then keep USB connected and watch the logs every 60 seconds with `mpremote`. Restore the values when you are done.
:::
