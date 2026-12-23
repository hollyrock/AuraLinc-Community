# Pico 2 カスタムファームウェア

EcoCONNECT は、低消費電力のためのカスタム C モジュールを組み込んだ MicroPython で動作します。
ソースは `firmware/pico2/` にあり、MIT ライセンスで公開しています。

| パス | 内容 |
| --- | --- |
| `release/ecoconnect-pico2.uf2` | すぐに書き込めるファームウェアイメージ |
| `auralinc_c_modules/micropython.cmake` | ビルド時に指定する C モジュールのエントリ |
| `auralinc_c_modules/board_power/` | 低消費電力モジュール `board_power` のソース |

## なぜカスタムファームウェアが必要か

標準の MicroPython（rp2 ポート）の `machine.deepsleep()` は、実際にはライトスリープ後にリセットする実装で、待機中も数 mA の電流が流れます。
2 時間ごとに送信する EcoCONNECT では待機時間がほとんどを占めるため、このままでは電池が長く持ちません。

そこで RP2350 の電源管理機能（POWMAN）を使い、コアや SRAM の電源を切って待機する `board_power` モジュールを追加しています。

## board_power モジュール

| API | 内容 |
| --- | --- |
| `board_power.dormant_ms(ms)` | 指定ミリ秒の間、スイッチドコア（SRAM / XIP キャッシュを含む）の電源を切り、常時オンタイマーで復帰する |

- Pico SDK の `hardware_powman` を使用しています。
- 復帰時はチップ全体が再起動し、MicroPython が起動して `main.py` が最初から実行されます（`machine.deepsleep()` と同じ動作で、待機電流は大幅に小さくなります）。
- 関数は戻らないため、呼び出す前に必要なデータはフラッシュに保存しておきます（制御コードは `session.json` に LoRaWAN のセッションを保存しています）。

使用例:

```python
import board_power

# 10 秒間スリープ → 再起動して main.py を実行
board_power.dormant_ms(10_000)
```

制御コードでは `hal_hardware.go_deepsleep_ms()` がこの関数を呼び出します。モジュールがない場合は `machine.deepsleep()` で代替します。

## 書き込み方法

1. `firmware/pico2/release/` から `ecoconnect-pico2.uf2` をダウンロードする
2. メインボードの USB ケーブルを外す
3. Pico 2 の **BOOTSEL** ボタンを押しながら、USB ケーブルで PC と接続し、ボタンを離す
4. PC に `RP2350` という名前のドライブが表示される
5. `ecoconnect-pico2.uf2` をドライブにドラッグ＆ドロップする
6. 書き込みが終わると自動で再起動する（PC に「USB デバイスの取り外し」の警告が出ても問題ありません）

書き込みが成功したかは、REPL で確認できます。

```bash
pip install mpremote
mpremote
```

```python
>>> import board_power
>>> board_power
<module 'board_power'>
```

続けて [制御コード](./firmware-main#インストール) をインストールします。

## 自分でビルドするには

ソースからビルドしたり、独自の C モジュールを追加したりする手順は [Pico 2 用カスタムファームウェアを作る](../hack/custom-firmware) を参照してください。
