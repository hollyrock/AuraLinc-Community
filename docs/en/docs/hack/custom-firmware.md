# Build custom firmware for Pico 2

How to build MicroPython for EcoCONNECT from source and add your own C module.

If you just want to get going, use the prebuilt image (`firmware/pico2/release/ecoconnect-pico2.uf2`).
For how to flash it, see [Pico 2 custom firmware](../tech/firmware-pico2#flashing).

## What you can do

- Build MicroPython with AuraLinc's low-power module `board_power`
- Add your own module written in C and call it from MicroPython (handy for fast processing or hardware control)

## Step 1: Install the development tools

### macOS

Use [Homebrew](https://brew.sh/) to install the build tools and the ARM compiler.

```bash
brew update
brew install cmake git python3
brew install --cask gcc-arm-embedded
```

### Linux (Ubuntu / Debian)

```bash
sudo apt update
sudo apt install -y build-essential cmake git python3 gcc-arm-none-eabi libnewlib-arm-none-eabi
```

## Step 2: Get the sources

Clone the official MicroPython repository and the AuraLinc Community repository.

```bash
mkdir ~/ecoconnect-build && cd ~/ecoconnect-build
git clone https://github.com/micropython/micropython.git
git clone https://github.com/hollyrock/AuraLinc-Community.git
```

Build the MicroPython cross-compiler (`mpy-cross`) and fetch the rp2 port submodules.

```bash
cd micropython
make -C mpy-cross
cd ports/rp2
make BOARD=RPI_PICO2 submodules
```

## Step 3: Build the AuraLinc firmware

Pass the **absolute path** of `auralinc_c_modules/micropython.cmake` to `USER_C_MODULES`.

```bash
make BOARD=RPI_PICO2 \
  USER_C_MODULES=$HOME/ecoconnect-build/AuraLinc-Community/firmware/pico2/auralinc_c_modules/micropython.cmake \
  -j4
```

When the build finishes, `build-RPI_PICO2/firmware.uf2` is generated.
This is the same firmware as `release/ecoconnect-pico2.uf2`.

## Step 4: Add your own C module

As an example, we create a module `my_module` that returns the given integer doubled.

### Folder layout

Create a folder for the module inside `auralinc_c_modules/`.

```text
auralinc_c_modules/
├── micropython.cmake        # Entry file that includes every module
├── board_power/
└── my_module/               # New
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
Older MicroPython samples use the `STATIC` macro, but it was removed in v1.23, so use `static`.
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

### Add it to auralinc_c_modules/micropython.cmake

Add one line to the entry file to include the new module.

```cmake
include(${CMAKE_CURRENT_LIST_DIR}/board_power/micropython.cmake)
include(${CMAKE_CURRENT_LIST_DIR}/my_module/micropython.cmake)
```

Then rebuild with the same command as in step 3.
If the build fails after changing the layout, delete the `build-RPI_PICO2` folder and build again.

## Step 5: Flash and test

1. Hold the **BOOTSEL** button on the main board's Pico 2 and connect it to your PC with a USB cable
2. Drag and drop `build-RPI_PICO2/firmware.uf2` onto the `RP2350` drive that appears (the board reboots automatically)
3. Connect to the REPL with `mpremote`

```bash
pip install mpremote
mpremote
```

Run the following in the REPL. If it returns `84`, it worked.

```python
>>> import my_module
>>> my_module.double_val(42)
84
>>> import board_power   # the AuraLinc module is still available
```

You can now `import my_module` from the [control code](../tech/firmware-main).

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `arm-none-eabi-gcc: not found` | The ARM compiler is installed and on your PATH |
| Modules in `USER_C_MODULES` are not found | The path is absolute and points all the way to `micropython.cmake` |
| `ImportError: no module named 'my_module'` | The `include` was added to the entry `micropython.cmake`, and `target_link_libraries(usermod ...)` is present |
| The `RP2350` drive does not appear | You are holding BOOTSEL while plugging in USB, and the cable supports data |
