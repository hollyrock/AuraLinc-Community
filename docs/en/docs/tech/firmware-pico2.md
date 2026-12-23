# Pico 2 custom firmware

EcoCONNECT runs on MicroPython with a built-in custom C module for low power consumption.
The source is in `firmware/pico2/` and is published under the MIT license.

| Path | Contents |
| --- | --- |
| `release/ecoconnect-pico2.uf2` | Ready-to-flash firmware image |
| `auralinc_c_modules/micropython.cmake` | C module entry file passed to the build |
| `auralinc_c_modules/board_power/` | Source of the low-power module `board_power` |

## Why custom firmware?

In stock MicroPython (rp2 port), `machine.deepsleep()` is actually a light sleep followed by a reset, and it still draws several mA while idle.
EcoCONNECT sends data every 2 hours, so it spends almost all of its time idle, and the batteries would not last long this way.

So we added the `board_power` module, which uses the RP2350 power manager (POWMAN) to switch off the cores and SRAM while waiting.

## The board_power module

| API | Description |
| --- | --- |
| `board_power.dormant_ms(ms)` | Powers down the switched core (including SRAM / XIP cache) for the given milliseconds and wakes from the always-on timer |

- Uses `hardware_powman` from the Pico SDK.
- On wake-up the whole chip reboots, MicroPython starts, and `main.py` runs from the top (same behavior as `machine.deepsleep()`, but with far lower idle current).
- The function never returns, so save anything you need to flash before calling it (the control code saves the LoRaWAN session to `session.json`).

Example:

```python
import board_power

# Sleep for 10 seconds, then reboot and run main.py
board_power.dormant_ms(10_000)
```

In the control code, `hal_hardware.go_deepsleep_ms()` calls this function, falling back to `machine.deepsleep()` if the module is missing.

## Flashing

1. Download `ecoconnect-pico2.uf2` from `firmware/pico2/release/`
2. Unplug the main board's USB cable
3. Hold the **BOOTSEL** button on the Pico 2, connect the USB cable to your PC, then release the button
4. A drive named `RP2350` appears on your PC
5. Drag and drop `ecoconnect-pico2.uf2` onto the drive
6. The board reboots automatically when flashing is done (you can ignore any "device not ejected properly" warning)

You can confirm the flash succeeded from the REPL.

```bash
pip install mpremote
mpremote
```

```python
>>> import board_power
>>> board_power
<module 'board_power'>
```

Next, install the [control code](./firmware-main#installation).

## Building it yourself

To build from source or add your own C modules, see [Build custom firmware for Pico 2](../hack/custom-firmware).
