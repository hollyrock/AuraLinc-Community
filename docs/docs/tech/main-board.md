# メインボード

メインボードは、各センサーからのデータを処理して LoRaWAN で送信する 4 層基板です。
設計ファイルは `hardware/main-board/`（KiCad）にあり、CERN-OHL-P ライセンスで公開しています。

![summary](/images/docs/pict-main-board-summary.png)

## 概要

| 項目 | 内容 |
| --- | --- |
| MPU | Raspberry Pi Pico 2（RP2350） |
| LoRaWAN モジュール | A660-900T22（単体モジュール、または評価モジュールを搭載可能） |
| 基板 | 4 層 |
| 電源 | 単3アルカリ乾電池 3本（J1）、または USB（Pico 2 の Micro USB） |
| センサー接続 | I2C0（GP20 = SDA / GP21 = SCL）→ J2 |
| LoRaWAN 接続 | UART0（GP0 = TX / GP1 = RX、9600bps、47Ω 直列抵抗）、AUX = GP3 |
| 電池電圧の計測 | VSYS を GP29（ADC3、1/3 分圧）で計測 |

## 構造

MPU には Raspberry Pi Pico 2 を使用し、LoRaWAN モジュール（A660-900T22）と UART で接続しています。
STEAM センサーボードのセンサーとは I2C バスで通信します。

LoRaWAN モジュールはモジュール単体、または評価モジュールのどちらかを搭載できます。
LoRaWAN の動作を確認したい場合は、ピンヘッダーを使って評価モジュールを搭載するとデバッグがスムーズです。

USB 給電時は、VBUS で制御される P-MOSFET（Q1）が電池からの給電を切り替えます。
制御コードは未使用の GPIO をハイインピーダンス（またはプルダウン）にして、待機電流を抑えています。

- [メインボード回路図（PDF）](/pdf/Schematic-EcoCONNECT.pdf)

## コネクタとピンアサイン

![main board](/images/docs/main-board.png)

| コネクタ | ピンアサイン | 用途 |
| --- | --- | --- |
| J1 | 1 : GND<br>2 : VBAT sens.<br>3 : VBAT<br>4 : Reserve | 電池ボックスに接続 |
| J2 | 1 : SCL<br>3 : SDA<br>5 : 3V3<br>2/4/6/7/8 : GND | STEAM センサーボードに接続 |
| J4 | 1 : VBUS<br>2 : 3V3_EN<br>3 : 3V3<br>4 : ADC_VREF<br>5 : AGND<br>6 : GPIO19<br>7 : GPIO18<br>8 : GPIO17 | 拡張用コネクタ（Pico 2 の各ピンに接続） |
| J5 / J8 | 1 : GPIO16<br>4 : VSYS<br>6 : J8 P4<br>7 : J8 P5<br>10 : J8 P1<br>2/3/5/8/9/11/12 : GND | アドオンボード用（予約） |
| J6 | 1 : GPIO2<br>2 : GPIO4<br>3 : GPIO5<br>4 : GPIO6<br>5 : GPIO7<br>6 : GPIO8<br>7 : GPIO9<br>8 : GPIO10<br>9 : GPIO11<br>10 : GPIO12<br>11 : GPIO13<br>12 : GPIO15 | 拡張用コネクタ（Pico 2 の各ピンに接続） |
| J7 | 1 : VCC<br>2 : CTS<br>3 : SETB<br>4 : GND<br>5 : TXD<br>6 : XRES | LoRaWAN モジュール（A660-900T22）のファームウェア更新用 |

- STEAM センサーボードを使う場合は J1 と J2 を使用します。
- 拡張用コネクタ（J4 / J6）のピンは自由に使用できます。
- アドオンボード用コネクタ（J5 / J8）は将来の拡張用の予約ピンです。
- J7 は LoRaWAN モジュールのファームウェアを更新するときに使用します。

## Pico 2 のピン使用状況

| GPIO | 用途 |
| --- | --- |
| GP0 / GP1 | LoRaWAN モジュール UART（TX / RX） |
| GP3 | LoRaWAN モジュール AUX |
| GP20 / GP21 | I2C0 SDA / SCL（STEAM センサーボード） |
| GP25 | VSYS 計測時に使用（Pico 2 W の場合） |
| GP29 | VSYS 電圧計測（ADC3） |
| その他 | J4 / J5 / J6 / J8 に引き出し（制御コードでは未使用） |

## 改造するときは

- 拡張用コネクタに自作センサーをつなぐ場合は、[制御コード](./firmware-main) の `hal_hardware.py` にピン設定を追加します。
- 基板を作り直す場合は、`hardware/main-board/libs/` のシンボル・フットプリントを使って KiCad でプロジェクトを開いてください。
