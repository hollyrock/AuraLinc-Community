# LoRaWAN の最小環境を作る

EcoCONNECT のデータを、自分で用意したゲートウェイとサーバーで受信・保存する手順です。
オープンソースの LoRaWAN ネットワークサーバー **ChirpStack** を Docker で動かし、PostgreSQL に保存したデータを Python で読み出します。

## LoRaWAN とは

LoRaWAN（Long Range Wide Area Network）は、少量のデータを超低消費電力・長距離でやり取りするための無線ネットワーク規格です。
給電設備に乏しい屋外や遠隔地に設置する IoT デバイスで使われています。

::: warning 国内規制について
日本国内で LoRaWAN を使う場合は、920MHz 帯（ARIB STD-T108 準拠、AS923）に対応し、技術基準適合証明（技適）を取得した機器を使用してください。
EcoCONNECT の通信モジュール（A660-900T22）は国内規制に準拠しています。制御コードのパラメータを変更する場合も、国内規制を守ってください。
:::

## 最小構成

![LoRaWAN の最小構成](/images/docs/pict_LoRa_overview.svg)

| 役割 | このガイドで使うもの | 説明 |
| --- | --- | --- |
| エンドデバイス | EcoCONNECT | センサーデータを LoRaWAN で送信する |
| ゲートウェイ | SenseCAP M2 Multi-Platform など | LoRaWAN の電波を受信し、IP ネットワーク経由でサーバーへ転送する |
| ネットワークサーバー | ChirpStack v4（Docker） | デバイスの認証・復号・ルーティングを行う |
| アプリケーション | PostgreSQL + Python スクリプト | データを保存し、読み出して表示する |

## 用意するもの

| もの | 備考 |
| --- | --- |
| EcoCONNECT | [Pico 2 カスタムファームウェア](../tech/firmware-pico2) を書き込み済みのもの |
| LoRaWAN ゲートウェイ | AS923（日本）対応、Semtech UDP パケットフォワーダーに対応したもの |
| サーバー用の PC または Raspberry Pi | Docker が動くもの。ゲートウェイと同じネットワークに接続する |
| DevEUI | LoRaWAN モジュールに固有の 16 桁の値（購入時の添付資料を確認） |

## 手順 1: ChirpStack を起動する

サーバー用の PC に [Docker](https://docs.docker.com/get-docker/) をインストールし、ChirpStack 公式の Docker 構成を取得します。

```bash
git clone https://github.com/chirpstack/chirpstack-docker.git
cd chirpstack-docker
```

### AS923 用に設定する

初期設定は欧州向け（EU868）になっているため、日本向けの AS923 に変更します。

1. `docker-compose.yml` の `chirpstack-gateway-bridge` サービスで、MQTT トピックの接頭辞 `eu868` を `as923` に変更する
2. `configuration/chirpstack/chirpstack.toml` の `enabled_regions` に `as923` が含まれていることを確認する

```yaml
  chirpstack-gateway-bridge:
    environment:
      - INTEGRATION__MQTT__EVENT_TOPIC_TEMPLATE=as923/gateway/{{ .GatewayID }}/event/{{ .EventType }}
      - INTEGRATION__MQTT__STATE_TOPIC_TEMPLATE=as923/gateway/{{ .GatewayID }}/state/{{ .StateType }}
      - INTEGRATION__MQTT__COMMAND_TOPIC_TEMPLATE=as923/gateway/{{ .GatewayID }}/command/#
```

### 起動する

```bash
docker compose up -d
```

ブラウザで `http://<サーバーのIPアドレス>:8080` を開き、ChirpStack の管理画面にログインします（初期ユーザー: `admin` / パスワード: `admin`）。
ログインしたら、パスワードを変更してください。

## 手順 2: ゲートウェイを設定する

### ゲートウェイ側

ゲートウェイの管理画面で、パケットフォワーダーの送信先をサーバーに向けます（SenseCAP M2 の場合は LoRa ネットワーク設定で Packet Forwarder モードを選択）。

| 項目 | 設定値 |
| --- | --- |
| モード | Semtech UDP Packet Forwarder |
| リージョン（周波数プラン） | AS923（AS923-1 / Japan） |
| サーバーアドレス | サーバー用 PC の IP アドレス |
| ポート（アップ / ダウン） | 1700 / 1700 |

### ChirpStack 側

1. 管理画面の **Gateways** → **Add gateway** を開く
2. ゲートウェイの **Gateway ID（EUI）** と名前を入力して登録する（Gateway ID はゲートウェイ本体の管理画面やラベルで確認できます）
3. しばらくして **Last seen** が更新されれば接続成功

## 手順 3: デバイスプロファイルを作る

**Device profiles** → **Add device profile** で、EcoCONNECT 用のプロファイルを作ります。

| 項目 | 設定値 |
| --- | --- |
| Name | `EcoCONNECT` |
| Region | AS923 |
| MAC version | LoRaWAN 1.0.x（通信モジュールの仕様に合わせる） |
| Supports OTAA | 有効 |
| Expected uplink interval | 7200 秒（制御コードの初期値 2 時間） |

### ペイロードデコーダー

**Codec** タブで「JavaScript functions」を選び、次のコードを貼り付けます。
EcoCONNECT のペイロード形式（`>BBHHH`）を数値に変換します（形式の詳細は [制御コード](../tech/firmware-main#送信データ-ペイロード) を参照）。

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

## 手順 4: EcoCONNECT を登録する

1. **Applications** → **Add application** でアプリケーションを作る（例: `ecoconnect`）
2. アプリケーションの中で **Add device** を開き、次を入力する

| 項目 | 設定値 |
| --- | --- |
| Name | 任意（例: `ecoconnect-01`） |
| Device EUI (EUI64) | LoRaWAN モジュールの DevEUI |
| Join EUI (EUI64) | 任意の 16 桁（例: `0000000000000000`） |
| Device profile | `EcoCONNECT` |

3. 登録後に表示される **OTAA keys** で **Application key** を生成（または入力）する

### device.json に書き込む

ChirpStack に登録した値を `device.json` に書き込み、EcoCONNECT にコピーします（手順は [制御コード](../tech/firmware-main#インストール) を参照）。

| device.json | ChirpStack の項目 |
| --- | --- |
| `deveui` | Device EUI |
| `appeui` | Join EUI |
| `appkey` | Application key |

EcoCONNECT の電源を入れると OTAA で参加し、データを送信します。
ChirpStack のデバイス画面の **Events** タブに `join` と `up` が表示され、`up` イベントの中にデコード済みの値（`temperature_c` など）が見えれば成功です。

::: tip
動作確認中は、`main.py` の `SLEEP_TIME_MS` を `60_000`（60 秒）にすると待ち時間が短くなります。確認後は元に戻してください。
:::

## 手順 5: PostgreSQL にデータを保存する

ChirpStack の PostgreSQL インテグレーションを有効にすると、受信データがデータベースに自動で保存されます。

### データベースを作る

```bash
docker compose exec postgres psql -U chirpstack -c \
  "create role chirpstack_integration with login password 'chirpstack_integration';"
docker compose exec postgres psql -U chirpstack -c \
  "create database chirpstack_integration with owner chirpstack_integration;"
```

### ChirpStack の設定を変更する

`configuration/chirpstack/chirpstack.toml` に次を追加（または変更）します。

```toml
[integration]
  enabled = ["mqtt", "postgresql"]

  [integration.postgresql]
    dsn = "postgres://chirpstack_integration:chirpstack_integration@postgres/chirpstack_integration?sslmode=disable"
```

Python からデータベースに接続するため、`docker-compose.yml` の `postgres` サービスにポート公開を追加します。

```yaml
  postgres:
    ports:
      - "5432:5432"
```

設定を反映するため再起動します。

```bash
docker compose up -d
docker compose restart chirpstack
```

次にデータを受信すると、`event_up` テーブルにレコードが追加されます。

::: warning
ポートを公開すると同じネットワーク内から PostgreSQL に接続できるようになります。学校や共用のネットワークでは、パスワードを変更するか、サーバー内でのみスクリプトを実行してください。
:::

## 手順 6: Python でデータを読み出す

サーバー用 PC で、最新 10 件のデータを表示するスクリプトを作ります。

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
            f"  気温 {obj.get('temperature_c')} °C"
            f"  湿度 {obj.get('humidity_pct')} %"
            f"  照度 {obj.get('lux')} lx"
            f"  気圧 {obj.get('pressure_hpa')} hPa"
            f"  電池 {obj.get('battery_mv')} mV"
        )
```

```bash
python3 read_ecoconnect.py
```

デコード済みの値は `object` 列（JSON）に入っています。
このデータを使って、グラフを描いたり、しきい値を超えたら通知したりと、自由にアプリケーションを作ってみましょう。

## うまくいかないときは

| 症状 | 確認すること |
| --- | --- |
| ゲートウェイの Last seen が更新されない | サーバーアドレス・ポート 1700（UDP）・Gateway ID、PC のファイアウォール |
| `join` イベントが出ない | DevEUI / Join EUI / Application key が `device.json` と一致しているか、リージョンが AS923 か |
| `join` はできるが `up` が来ない | ゲートウェイとの距離、アンテナの接続、電池残量 |
| `up` は来るが値が空 | デバイスプロファイルの Codec が保存されているか |
| `event_up` テーブルがない | `chirpstack.toml` の `enabled` に `postgresql` があるか、ChirpStack を再起動したか |

## 次のステップ

- 送信間隔やペイロードを変えたい: [制御コード](../tech/firmware-main)
- センサーを追加したい: [メインボード](../tech/main-board) の拡張用コネクタ
