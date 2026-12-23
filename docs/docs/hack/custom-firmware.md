# Pico 2 用カスタムファームウェアを作る

EcoCONNECT 用の MicroPython をソースからビルドし、独自の C モジュールを追加する手順です。

すぐに使いたいだけなら、ビルド済みのイメージ（`firmware/pico2/release/ecoconnect-pico2.uf2`）を使えます。
書き込み方法は [Pico 2 カスタムファームウェア](../tech/firmware-pico2#書き込み方法) を参照してください。

## できること

- AuraLinc の低消費電力モジュール `board_power` 入りの MicroPython をビルドする
- C で書いた独自モジュールを追加し、MicroPython から呼び出す（高速な処理やハードウェア制御に便利です）

## 手順 1: 開発ツールをインストールする

### macOS

[Homebrew](https://brew.sh/) を使って、ビルドに必要なツールと ARM 用コンパイラをインストールします。

```bash
brew update
brew install cmake git python3
brew install --cask gcc-arm-embedded
```

### Linux（Ubuntu / Debian）

```bash
sudo apt update
sudo apt install -y build-essential cmake git python3 gcc-arm-none-eabi libnewlib-arm-none-eabi
```

## 手順 2: ソースを取得する

MicroPython の公式リポジトリと、AuraLinc Community のリポジトリをクローンします。

```bash
mkdir ~/ecoconnect-build && cd ~/ecoconnect-build
git clone https://github.com/micropython/micropython.git
git clone https://github.com/hollyrock/AuraLinc-Community.git
```

MicroPython のクロスコンパイラ（`mpy-cross`）をビルドし、rp2 ポートのサブモジュールを取得します。

```bash
cd micropython
make -C mpy-cross
cd ports/rp2
make BOARD=RPI_PICO2 submodules
```

## 手順 3: AuraLinc のファームウェアをビルドする

`USER_C_MODULES` に `auralinc_c_modules/micropython.cmake` の **絶対パス** を指定してビルドします。

```bash
make BOARD=RPI_PICO2 \
  USER_C_MODULES=$HOME/ecoconnect-build/AuraLinc-Community/firmware/pico2/auralinc_c_modules/micropython.cmake \
  -j4
```

ビルドが終わると `build-RPI_PICO2/firmware.uf2` が生成されます。
これが `release/ecoconnect-pico2.uf2` と同じ内容のファームウェアです。

## 手順 4: 独自の C モジュールを追加する

例として、与えられた整数を 2 倍にして返すモジュール `my_module` を作ります。

### フォルダ構成

`auralinc_c_modules/` の中にモジュール用のフォルダを作ります。

```text
auralinc_c_modules/
├── micropython.cmake        # すべてのモジュールを読み込むエントリ
├── board_power/
└── my_module/               # 追加
    ├── my_module.c
    └── micropython.cmake
```

### my_module/my_module.c

```c
#include "py/runtime.h"

static mp_obj_t my_module_double_val(mp_obj_t val_in) {
    mp_int_t val = mp_obj_get_int(val_in);
    return mp_obj_new_int(val * 2);
}
static MP_DEFINE_CONST_FUN_OBJ_1(my_module_double_val_obj, my_module_double_val);

static const mp_rom_map_elem_t my_module_globals_table[] = {
    { MP_ROM_QSTR(MP_QSTR___name__), MP_ROM_QSTR(MP_QSTR_my_module) },
    { MP_ROM_QSTR(MP_QSTR_double_val), MP_ROM_PTR(&my_module_double_val_obj) },
};
static MP_DEFINE_CONST_DICT(my_module_globals, my_module_globals_table);

const mp_obj_module_t my_module_user_cmodule = {
    .base = { &mp_type_module },
    .globals = (mp_obj_dict_t *)&my_module_globals,
};

MP_REGISTER_MODULE(MP_QSTR_my_module, my_module_user_cmodule);
```

::: info
古い MicroPython のサンプルでは `STATIC` マクロが使われていますが、v1.23 以降は削除されたため `static` を使います。
:::

### my_module/micropython.cmake

```cmake
add_library(usermod_my_module INTERFACE)

target_sources(usermod_my_module INTERFACE
    ${CMAKE_CURRENT_LIST_DIR}/my_module.c
)

target_include_directories(usermod_my_module INTERFACE
    ${CMAKE_CURRENT_LIST_DIR}
)

target_link_libraries(usermod INTERFACE usermod_my_module)
```

### auralinc_c_modules/micropython.cmake に追加

エントリファイルに 1 行追加して、新しいモジュールを読み込みます。

```cmake
include(${CMAKE_CURRENT_LIST_DIR}/board_power/micropython.cmake)
include(${CMAKE_CURRENT_LIST_DIR}/my_module/micropython.cmake)
```

追加したら、手順 3 と同じコマンドで再ビルドします。
構成を変えたあとにうまくビルドできない場合は、`build-RPI_PICO2` フォルダを削除してからビルドし直してください。

## 手順 5: 書き込んで確認する

1. メインボードの Pico 2 にある **BOOTSEL** ボタンを押しながら、USB ケーブルで PC と接続する
2. 表示された `RP2350` ドライブに `build-RPI_PICO2/firmware.uf2` をドラッグ＆ドロップする（自動で再起動します）
3. `mpremote` で REPL に接続する

```bash
pip install mpremote
mpremote
```

REPL で次を実行し、`84` が返れば成功です。

```python
>>> import my_module
>>> my_module.double_val(42)
84
>>> import board_power   # AuraLinc のモジュールも引き続き使える
```

あとは [制御コード](../tech/firmware-main) から `import my_module` して使えます。

## うまくいかないときは

| 症状 | 確認すること |
| --- | --- |
| `arm-none-eabi-gcc: not found` | ARM 用コンパイラがインストールされ、PATH が通っているか |
| `USER_C_MODULES` のモジュールが見つからない | パスが絶対パスになっているか、`micropython.cmake` まで指定しているか |
| `ImportError: no module named 'my_module'` | エントリの `micropython.cmake` に `include` を追加したか、`target_link_libraries(usermod ...)` があるか |
| `RP2350` ドライブが表示されない | BOOTSEL を押したまま USB を接続しているか、データ通信対応のケーブルか |
