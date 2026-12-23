# 制御コード（main.py）

EcoCONNECT の計測・送信・スリープを制御する MicroPython コードです。
ソースは `firmware/main/` にあり、MIT ライセンスで公開しています。

| ファイル | 内容 |
| --- | --- |
| `main.py` | メインロジック（センサー計測・LoRaWAN 接続と送信・ディープスリープ） |
| `hal_hardware.py` | ハードウェア抽象化層（ピン設定・I2C / UART 初期化・電池電圧計測・スリープ） |
| `device.json.example` | LoRaWAN 接続情報のテンプレート |

::: warning
制御コードは [Pico 2 カスタムファームウェア](./firmware-pico2) 上での動作を前提にしています。
標準の MicroPython でも動きますが、待機中の消費電流が大きくなり電池が早く消耗します。
:::

## 動作の流れ

`main.py` は 1 回だけ処理を実行し、ディープスリープに入ります。
スリープから復帰するとチップ全体が再起動し、`main.py` が最初から実行されます。

1. **初期化**: 未使用 GPIO を省電力状態にし、I2C0 と UART0 を初期化する
2. **センサー検出**: BME280 のアドレス（0x76 / 0x77）を自動検出し、補正係数を読み込む
3. **LoRaWAN セッション確保**（`_ensure_lorawan_session`）
   1. LoRaWAN モジュールが接続済みなら、そのまま使う
   2. 未接続で `session.json` があれば、保存済みのセッション鍵で ABP として復元する
   3. どちらもだめなら `device.json` の鍵で OTAA 参加し、取得したセッション鍵を `session.json` に保存する
4. **計測**: 気温・湿度・気圧・照度・電池電圧（VSYS）を読む
5. **送信**: 確認付きアップリンク（最大 3 回試行）でデータを送る
6. **スリープ**: センサーと LoRaWAN モジュールを省電力状態にし、2 時間ディープスリープする

LoRaWAN に参加できなかった場合は 60 秒後に再試行します。
送信に失敗した場合は `session.json` を消去し、次回は OTAA からやり直します。

## 送信データ（ペイロード）

ペイロードは 8 バイトのビッグエンディアン（`struct` フォーマット `>BBHHH`）で、FPort 1 で送信されます。

| バイト | 型 | 項目 | 単位・変換 | 無効値 |
| --- | --- | --- | --- | --- |
| 0 | uint8 | 気温 | °C（整数、0〜254） | `0xFF` |
| 1 | uint8 | 湿度 | %（整数、0〜254） | `0xFF` |
| 2–3 | uint16 | 照度 | lx（0〜65534） | `0xFFFF` |
| 4–5 | uint16 | 気圧 | hPa（整数） | `0xFFFF` |
| 6–7 | uint16 | 電池電圧（VSYS） | mV | `0xFFFF` |

- センサーの読み取りに失敗した項目は無効値になります。すべてのセンサーが失敗した場合は送信しません。
- 現在の仕様では 0°C 未満の気温は無効値（`0xFF`）になります。氷点下を扱いたい場合はペイロード形式の変更が必要です。
- OTAA 参加直後には、参加確認用の 1 バイト（`0x01`）を確認なしアップリンクで送信します。

デコード例（Python）:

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

## 主な設定値

`main.py` 冒頭の定数で動作を変更できます。

| 定数 | 初期値 | 内容 |
| --- | --- | --- |
| `SLEEP_TIME_MS` | `7_200_000`（2 時間） | 計測・送信の間隔 |
| `DEBUG_USB` | `False` | `True` でスリープ中も USB を有効にする（消費電流増） |
| `DEBUG_LOG` | `False` | `True` で動作ログを出力する |
| `DEBUG_I2C_SCAN` | `False` | `True` で起動時に I2C デバイスを一覧表示する |
| `LORA_REGION` | `3` | LoRaWAN リージョン（AS923） |
| `LORA_MAX_TX_POWER` | `13` | 最大送信出力（dBm） |
| `LORA_CRXP_PARAMS` | `"0,2,923200000"` | RX2 ウィンドウの設定（923.2MHz） |
| `LORA_DTRX_CONFIRM` | `1` | `1` で確認付きアップリンク |
| `LORA_DTRX_NB_TRIALS` | `3` | 送信の試行回数 |
| `LORA_APP_FPORT` | `1` | アプリケーションポート |
| `LORA_JOIN_TIMEOUT_MS` | `120_000` | OTAA 参加の待ち時間 |
| `LORA_FAIL_RETRY_SLEEP_MS` | `60_000` | 参加失敗時の再試行までの時間 |

::: danger 国内規制について
日本国内で LoRaWAN を使う場合、送信出力・周波数・送信時間には電波法（ARIB STD-T108）の制限があります。
LoRaWAN 関連の定数を変更する場合は、必ず国内規制の範囲内で設定してください。
:::

## hal_hardware.py

ハードウェアに依存する処理をまとめた `Board` クラスと補助関数です。

| 項目 | 設定 |
| --- | --- |
| I2C0 | SDA = GP20、SCL = GP21、400kHz |
| UART0（LoRaWAN） | TX = GP0、RX = GP1、9600bps、AUX = GP3 |
| 電池電圧 | GP29（ADC3）を 10 回平均し、分圧比 3 倍で換算（`read_batt_mv()`） |
| スリープ | `go_deepsleep_ms()` が `board_power.dormant_ms()` を呼び出す。モジュールがない場合は `machine.deepsleep()` で代替 |

拡張用コネクタに自作センサーをつなぐ場合は、`Board` クラスにピン定義と初期化処理を追加し、`active_gpio_pins()` に使用ピンを登録してください（登録しないピンはスリープ前にプルダウンされます）。

## インストール

### 1. ファームウェアを書き込む

先に [Pico 2 カスタムファームウェア](./firmware-pico2#書き込み方法) を書き込んでおきます。

### 2. device.json を用意する

`firmware/main/` から `main.py`、`hal_hardware.py`、`device.json.example` をダウンロードします。

`device.json.example` に LoRaWAN の接続情報を書き込み、ファイル名を `device.json` に変更します。

```json
{
  "deveui": "0123456789ABCDEF",
  "appeui": "0000000000000000",
  "appkey": "0123456789ABCDEF0123456789ABCDEF"
}
```

| キー | 桁数 | 入手先 |
| --- | --- | --- |
| `deveui` | 16 桁（16 進数） | LoRaWAN モジュール固有の値。購入時の添付資料を確認 |
| `appeui`（JoinEUI） | 16 桁（16 進数） | ネットワークサーバーで設定した値 |
| `appkey` | 32 桁（16 進数） | ネットワークサーバーで発行・設定した値 |

`appeui` と `appkey` は、ネットワークサーバーにデバイスを登録するときに決まります。
自分で環境を作る場合は [LoRaWAN の最小環境を作る](../hack/lorawan) を参照してください。

### 3. ファイルを Pico 2 にコピーする

`mpremote` を使うと、コマンドラインからファイルをコピーできます。

```bash
pip install mpremote
mpremote cp main.py hal_hardware.py device.json :
mpremote reset
```

::: warning
`main.py` が書き込まれた状態では、ディープスリープ中に USB が無効になり PC から見えなくなります。
ファイルを更新したいときは、`mpremote` で接続してすぐに `Ctrl+C` で `main.py` を止めるか、ファームウェアを書き込み直してください。
:::

コピーが終わったら USB ケーブルを外し、電源スイッチを入れます。
起動と同時に `main.py` が実行され、データ送信が始まります。

::: tip
動作を確認したいときは `DEBUG_LOG = True`、`DEBUG_USB = True`、`SLEEP_TIME_MS = 60_000` にすると、USB 接続したまま 60 秒ごとのログを `mpremote` で確認できます。確認が終わったら元に戻してください。
:::
