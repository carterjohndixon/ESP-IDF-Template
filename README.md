# idf_template

Starting point for ESP-IDF projects in C++, set up for ESP32-S3 N16R8 boards
(16 MB flash, 8 MB PSRAM). For other boards, adjust `sdkconfig.defaults`.
Don't build in here: copy it with `../new_idf_project.sh <name>`.

## Layout

```
CMakeLists.txt       project name; rarely touched otherwise
sdkconfig.defaults   board settings (flash size, PSRAM, USB console)
main/CMakeLists.txt  source files and IDF components to use
main/main.cpp        app_main() and your tasks
```

## Every session

```bash
. ~/esp/esp-idf/export.sh          # load ESP-IDF into this terminal
```

On Linux, your user needs serial port access: `sudo usermod -aG dialout $USER`,
then log out and back in.

## Commands

| Command | What it does |
|---|---|
| `idf.py set-target esp32s3` | Once per new project: pick the chip |
| `idf.py build` | Compile |
| `idf.py flash` | Upload |
| `idf.py monitor` | Serial monitor (exit: `Ctrl+]`) |
| `idf.py flash monitor` | Upload, then watch output |
| `idf.py menuconfig` | Settings menu (Wi-Fi, logging, partitions, ...) |
| `idf.py fullclean` | Delete the build to start fresh |

`idf.py` finds the board's serial port automatically. If you have several
boards plugged in, pick one with `-p`, e.g. `idf.py -p /dev/ttyACM0 flash`
(Linux), `-p /dev/cu.usbmodem1101` (macOS) or `-p COM3` (Windows).

## Adding things

- **A new source file:** create `main/foo.cpp` and `main/foo.h`, then add
  `"foo.cpp"` to `SRCS` in `main/CMakeLists.txt`.
- **A built-in IDF driver:** add it to `REQUIRES`, e.g. `esp_driver_i2c`,
  `esp_wifi`, `nvs_flash`, `esp_http_server`.
- **A library from the component registry** (components.espressif.com):
  `idf.py add-dependency "espressif/led_strip"`.
- **Changing a board setting:** edit `sdkconfig.defaults`, delete
  `sdkconfig`, then rebuild.

## Board notes

- I2C: any free GPIOs work; 8 (SDA) and 9 (SCL) are a common choice
- Onboard RGB LED: WS2812, usually GPIO 48 (GPIO 38 on DevKitC-1 v1.1)
- Avoid GPIO 0, 3, 45, 46 (boot strapping) and 19, 20 (USB)
