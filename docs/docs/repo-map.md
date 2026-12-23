# リポジトリ案内

公開コミュニティリポジトリ [AuraLinc-Community](https://github.com/hollyrock/AuraLinc-Community) にあるファイルの場所です。

## フォルダ構成

```text
AuraLinc-Community/
├── firmware/
│   ├── main/                      # EcoCONNECT 制御コード（MicroPython）
│   │   ├── main.py
│   │   ├── hal_hardware.py
│   │   └── device.json.example
│   ├── pico2/                     # Pico 2 カスタムファームウェア
│   │   ├── auralinc_c_modules/    # カスタム C モジュールのソース
│   │   │   └── board_power/
│   │   └── release/               # 書き込み用イメージ（ecoconnect-pico2.uf2）
│   └── LICENSE-MIT.txt
├── hardware/
│   ├── main-board/                # メインボード設計ファイル（KiCad）
│   │   └── libs/                  # シンボル・フットプリント
│   ├── steam-board/               # STEAM センサーボード設計ファイル（KiCad）
│   │   └── libs/
│   └── LICENSE-CERN-OHL-P.txt
├── docs/                          # このドキュメントサイトのソース（VitePress）
│   └── LICENSE-CC-BY.txt
└── scripts/                       # サイトのビルドや公開前チェック用スクリプト
```

## 各フォルダの内容

| フォルダ | 内容 | ライセンス |
| --- | --- | --- |
| `firmware/main/` | 計測・送信・スリープを行う制御コード | MIT |
| `firmware/pico2/auralinc_c_modules/` | 低消費電力モジュール `board_power` の C ソース | MIT |
| `firmware/pico2/release/` | すぐに書き込めるファームウェア（`.uf2`） | MIT |
| `hardware/main-board/` | メインボードの回路図・基板データ | CERN-OHL-P |
| `hardware/steam-board/` | STEAM センサーボードの回路図・基板データ | CERN-OHL-P |
| `docs/` | ドキュメント・ワークショップ資料 | CC BY |
| `scripts/` | ドキュメントのビルドや公開前チェック | — |

回路図の PDF はドキュメントからも参照できます。

- [メインボード回路図](/pdf/Schematic-EcoCONNECT.pdf)
- [STEAM センサーボード回路図](/pdf/sch-steam-board.pdf)

## すすめ方

1. [EcoCONNECT とは？](./what-is-ecoconnect) で全体像をつかむ
2. [技術情報](./tech/) でハードウェアと制御コードを理解する
3. 設計を見たくなったら `hardware/main-board/` や `hardware/steam-board/` を KiCad で開く
4. [Maker's Space](./hack/) でカスタムファームウェアや LoRaWAN 環境づくりに挑戦する
