# idf_template

Starting point for ESP-IDF projects in C++ on the ESP32-S3 N16R8.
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
sudo chmod 666 /dev/ttyACM0        # until the dialout group is active
```

## Commands

| Command | What it does |
|---|---|
| `idf.py set-target esp32s3` | Once per new project: pick the chip |
| `idf.py build` | Compile |
| `idf.py -p /dev/ttyACM0 flash` | Upload |
| `idf.py -p /dev/ttyACM0 monitor` | Serial monitor (exit: `Ctrl+]`) |
| `idf.py -p /dev/ttyACM0 flash monitor` | Upload, then watch output |
| `idf.py menuconfig` | Settings menu (Wi-Fi, logging, partitions, ...) |
| `idf.py fullclean` | Delete the build to start fresh |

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

- I2C: SDA = GPIO 8, SCL = GPIO 9 (our convention)
- Onboard RGB LED: WS2812 on GPIO 48
- Avoid GPIO 0, 3, 45, 46 (boot strapping) and 19, 20 (USB)
