# Build a minimal LoRaWAN environment

How to receive and store EcoCONNECT data with your own gateway and server.
We run the open-source LoRaWAN network server **ChirpStack** in Docker, store the data in PostgreSQL, and read it with Python.

## What is LoRaWAN?

LoRaWAN (Long Range Wide Area Network) is a wireless network standard for exchanging small amounts of data over long distances with very low power consumption.
It is used by IoT devices installed outdoors or in remote places with little access to power.

::: warning Radio regulations
This guide targets Japan. To use LoRaWAN in Japan, use equipment that supports the 920 MHz band (ARIB STD-T108, AS923) and has Japanese technical conformity certification (Giteki).
EcoCONNECT's communication module (A660-900T22) complies with Japanese regulations. If you change any parameters in the control code, stay within the regulations.
:::

## Minimal setup

![Minimal LoRaWAN setup](/images/docs/pict_LoRa_overview.svg)

| Role | Used in this guide | Description |
| --- | --- | --- |
| End device | EcoCONNECT | Sends sensor data over LoRaWAN |
| Gateway | SenseCAP M2 Multi-Platform, etc. | Receives LoRaWAN radio and forwards it to the server over IP |
| Network server | ChirpStack v4 (Docker) | Authenticates, decrypts, and routes device data |
| Application | PostgreSQL + Python script | Stores the data, then reads and displays it |

## What you need

| Item | Notes |
| --- | --- |
| EcoCONNECT | With the [Pico 2 custom firmware](../tech/firmware-pico2) already flashed |
| LoRaWAN gateway | Supports AS923 (Japan) and the Semtech UDP packet forwarder |
| PC or Raspberry Pi for the server | Must run Docker; connected to the same network as the gateway |
| DevEUI | The 16-digit value unique to the LoRaWAN module (check the documents that came with it) |

## Step 1: Start ChirpStack

Install [Docker](https://docs.docker.com/get-docker/) on the server PC and get the official ChirpStack Docker setup.

```bash
git clone https://github.com/chirpstack/chirpstack-docker.git
cd chirpstack-docker
```

### Configure for AS923

The default configuration is for Europe (EU868), so change it to AS923 for Japan.

1. In the `chirpstack-gateway-bridge` service in `docker-compose.yml`, change the MQTT topic prefix `eu868` to `as923`
2. Make sure `enabled_regions` in `configuration/chirpstack/chirpstack.toml` includes `as923`

```yaml
  chirpstack-gateway-bridge:
    environment:
      - INTEGRATION__MQTT__EVENT_TOPIC_TEMPLATE=as923/gateway/{{ .GatewayID }}/event/{{ .EventType }}
      - INTEGRATION__MQTT__STATE_TOPIC_TEMPLATE=as923/gateway/{{ .GatewayID }}/state/{{ .StateType }}
      - INTEGRATION__MQTT__COMMAND_TOPIC_TEMPLATE=as923/gateway/{{ .GatewayID }}/command/#
```

### Start it

```bash
docker compose up -d
```

Open `http://<server IP address>:8080` in a browser and log in to the ChirpStack web interface (default user: `admin` / password: `admin`).
Change the password after logging in.

## Step 2: Set up the gateway

### On the gateway

In the gateway's admin page, point the packet forwarder at your server (on the SenseCAP M2, choose Packet Forwarder mode in the LoRa network settings).

| Item | Value |
| --- | --- |
| Mode | Semtech UDP Packet Forwarder |
| Region (frequency plan) | AS923 (AS923-1 / Japan) |
| Server address | IP address of the server PC |
| Port (up / down) | 1700 / 1700 |

### In ChirpStack

1. Open **Gateways** → **Add gateway**
2. Enter the gateway's **Gateway ID (EUI)** and a name, then register it (you can find the Gateway ID in the gateway's admin page or on its label)
3. If **Last seen** updates after a moment, the gateway is connected

## Step 3: Create a device profile

In **Device profiles** → **Add device profile**, create a profile for EcoCONNECT.

| Item | Value |
| --- | --- |
| Name | `EcoCONNECT` |
| Region | AS923 |
| MAC version | LoRaWAN 1.0.x (match the communication module's spec) |
| Supports OTAA | Enabled |
| Expected uplink interval | 7200 seconds (the control code's default of 2 hours) |

### Payload decoder

On the **Codec** tab, choose "JavaScript functions" and paste the following code.
It converts the EcoCONNECT payload format (`>BBHHH`) into values (see the [control code](../tech/firmware-main#payload) for the format details).

```js
function decodeUplink(input) {
  var b = input.bytes;
  if (b.length < 8) {
    return { data: {} };
  }
  function u16(i) { return (b[i] << 8) | b[i + 1]; }
  function valid8(v) { return v === 0xff ? null : v; }
  function valid16(v) { return v === 0xffff ? null : v; }
  return {
    data: {
      temperature_c: valid8(b[0]),
      humidity_pct: valid8(b[1]),
      lux: valid16(u16(2)),
      pressure_hpa: valid16(u16(4)),
      battery_mv: valid16(u16(6))
    }
  };
}
```

## Step 4: Register EcoCONNECT

1. Create an application in **Applications** → **Add application** (for example `ecoconnect`)
2. Inside the application, open **Add device** and enter the following

| Item | Value |
| --- | --- |
| Name | Anything (for example `ecoconnect-01`) |
| Device EUI (EUI64) | The LoRaWAN module's DevEUI |
| Join EUI (EUI64) | Any 16 digits (for example `0000000000000000`) |
| Device profile | `EcoCONNECT` |

3. In the **OTAA keys** screen shown after registration, generate (or enter) the **Application key**

### Write device.json

Write the values you registered in ChirpStack into `device.json` and copy it to EcoCONNECT (see the [control code](../tech/firmware-main#installation) for the steps).

| device.json | ChirpStack field |
| --- | --- |
| `deveui` | Device EUI |
| `appeui` | Join EUI |
| `appkey` | Application key |

When you power on EcoCONNECT, it joins via OTAA and sends data.
If `join` and `up` appear on the device's **Events** tab in ChirpStack, and the `up` event contains decoded values such as `temperature_c`, it worked.

::: tip
While testing, setting `SLEEP_TIME_MS` in `main.py` to `60_000` (60 seconds) shortens the wait. Restore it afterwards.
:::

## Step 5: Store the data in PostgreSQL

Enable ChirpStack's PostgreSQL integration to store received data in a database automatically.

### Create the database

```bash
docker compose exec postgres psql -U chirpstack -c \
  "create role chirpstack_integration with login password 'chirpstack_integration';"
docker compose exec postgres psql -U chirpstack -c \
  "create database chirpstack_integration with owner chirpstack_integration;"
```

### Change the ChirpStack settings

Add (or change) the following in `configuration/chirpstack/chirpstack.toml`.

```toml
[integration]
  enabled = ["mqtt", "postgresql"]

  [integration.postgresql]
    dsn = "postgres://chirpstack_integration:chirpstack_integration@postgres/chirpstack_integration?sslmode=disable"
```

So Python can reach the database, publish the port on the `postgres` service in `docker-compose.yml`.

```yaml
  postgres:
    ports:
      - "5432:5432"
```

Restart to apply the settings.

```bash
docker compose up -d
docker compose restart chirpstack
```

From the next received uplink on, records are added to the `event_up` table.

::: warning
Publishing the port lets anyone on the same network connect to PostgreSQL. On school or shared networks, change the password or run scripts only on the server itself.
:::

## Step 6: Read the data with Python

On the server PC, create a script that shows the 10 most recent records.

```bash
pip install "psycopg[binary]"
```

`read_ecoconnect.py`:

```python
import psycopg

DSN = "postgresql://chirpstack_integration:chirpstack_integration@localhost:5432/chirpstack_integration"

QUERY = """
select time, device_name, object
from event_up
order by time desc
limit 10
"""

with psycopg.connect(DSN) as conn:
    for time, name, obj in conn.execute(QUERY):
        obj = obj or {}
        print(
            f"{time:%Y-%m-%d %H:%M}  {name:<16}"
            f"  temp {obj.get('temperature_c')} °C"
            f"  hum {obj.get('humidity_pct')} %"
            f"  light {obj.get('lux')} lx"
            f"  pressure {obj.get('pressure_hpa')} hPa"
            f"  battery {obj.get('battery_mv')} mV"
        )
```

```bash
python3 read_ecoconnect.py
```

The decoded values are in the `object` column (JSON).
Use this data to build whatever you like: draw graphs, send alerts when a threshold is crossed, and more.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The gateway's Last seen does not update | Server address, port 1700 (UDP), Gateway ID, and the PC's firewall |
| No `join` event | DevEUI / Join EUI / Application key match `device.json`, and the region is AS923 |
| `join` works but no `up` | Distance to the gateway, antenna connection, battery level |
| `up` arrives but values are empty | The device profile's Codec was saved |
| No `event_up` table | `enabled` in `chirpstack.toml` includes `postgresql`, and ChirpStack was restarted |

## Next steps

- Change the interval or payload: [Control code](../tech/firmware-main)
- Add sensors: the expansion connectors on the [Main board](../tech/main-board)
