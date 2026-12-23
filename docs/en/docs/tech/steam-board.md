# STEAM sensor board

The STEAM sensor board is a 4-layer PCB carrying environmental sensors (temperature, humidity, pressure, and light).
The design files are in `hardware/steam-board/` (KiCad) and are published under the CERN-OHL-P license.

## Sensors

Each sensor talks to the Pico 2 on the main board over a single I2C bus.
The BME280 is mounted on the top side and the BH1750 on the bottom side.

| Sensor | Measures | Module | Part number | I2C address |
| --- | --- | --- | --- | --- |
| BME280 | Temperature, humidity, pressure | Switch Science BME280 temperature/humidity/pressure sensor module | SSCI-022361 | 0x76 or 0x77 (auto-detected) |
| BH1750 | Light | GY-302 BH1750 light intensity module | GY-302 compatible | 0x23 |

- To use a sensor module not listed here, change the I2C address in the control code and add the required signal pins or wire them with a cable.
- Add the pull-up resistors (R1 / R2) only if neither sensor module has its own pull-up resistors.

- [STEAM sensor board schematic (PDF)](/pdf/sch-steam-board.pdf)

## Connectors and pin assignments

![steam board](/images/docs/steam-board.png)

| Connector | Pin assignment | Purpose |
| --- | --- | --- |
| J1 | 1 : SDA<br>3 : SCL<br>5 : 3V3<br>2/4/6/7/8 : GND | To the main board (J2) |
| J2 | 1 : ADDR<br>2 : SDA<br>3 : SCL<br>4 : GND<br>5 : 3V3 | For the BH1750 (bottom side) |
| J3 | 1 : SDO<br>2 : SCL<br>3 : SDA<br>4 : CSB<br>5 : GND<br>6 : Vcore<br>7 : VIO | For the BME280 (top side) |

## Cabling

Connect the main board (J2, left) and the STEAM sensor board (J1, right) as shown below.
Keep the cable 30 cm or shorter to preserve I2C signal quality.

![steam board connection](/images/docs/steam-board-connection.png)

## How measurements are handled

The control code wakes up every 2 hours, takes one reading from each sensor, and puts the sensors to sleep after sending.

| Measurement | Handling |
| --- | --- |
| Temperature, humidity, pressure | BME280 measures in normal mode, values are compensated with calibration coefficients, then it enters sleep mode |
| Light | BH1750 measures in one-shot high-resolution mode, then powers down |

For the transmitted data format, see the [control code](./firmware-main#payload).
