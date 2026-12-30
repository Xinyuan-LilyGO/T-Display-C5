# T-Display-C5

The LilyGO T-Display-C5 is a development board based on the **ESP32-C5**, featuring a 1.9-inch ST7789 LCD, an AXP2602 power management chip, and a CST816S capacitive touch controller. It supports wake-up from deep sleep via button (IO0) and I2C (IO2, IO3).

## 🛠️ Hardware Specifications

| Item             | Spec                             |
| ---------------- | -------------------------------- |
| SoC              | ESP32-C5 (RISC-V 32-bit, 240MHz) |
| Flash            | 16MB (Quad QIO)                  |
| PSRAM            | 8MB (Quad QIO)                   |
| Display          | 1.9" ST7789, 170×320 RGB565, SPI |
| Touch (optional) | CST816S Capacitive Touch (I2C)   |
| BMU              | AXP2602 Power voltameter         |
| Wireless         | Wi-Fi + Bluetooth                |
| USB              | USB Type-C (USB-Serial-JTAG)     |

## 🔌 Pin Mapping

| Function             | Pin     | Description       |
| -------------------- | ------- | ----------------- |
| **LCD**              |         |                   |
| LCD_CS               | GPIO 26 | SPI Chip Select   |
| LCD_SCK              | GPIO 7  | SPI Clock         |
| LCD_MOSI             | GPIO 9  | SPI Data          |
| LCD_DC               | GPIO 8  | Data/Command      |
| LCD_RST              | GPIO 23 | Reset             |
| LCD_BLK              | GPIO 25 | Backlight PWM     |
| **I2C**              |         |                   |
| I2C_SDA              | GPIO 2  | I2C Data          |
| I2C_SCL              | GPIO 3  | I2C Clock         |
| **Touch (Optional)** |         |                   |
| TP_INT               | GPIO 27 | Touch Interrupt   |
| TP_RST               | GPIO 24 | Touch Reset       |
| **Buttons**          |         |                   |
| BUTTON (GPIO0)       | GPIO 0  | User Button       |
| BOOT                 | GPIO 28 | BOOT Button       |
| **BMU**              |         |                   |
| AXP2602_INT          | GPIO 10 | AXP2602 Interrupt |
>- In DeepSleep mode, the ESP32C5 can be woken up by IO0-IO6 pins; for detailed information, please refer to the datasheet.

## 📦 Software Requirements

| Component     | Version / Notes                              |
| ------------- | -------------------------------------------- |
| ESP-IDF       | v5.3 (ESP32-C5 support required)            |
| Arduino ESP32 | Based on ESP-IDF v5.3+                       |
| LVGL          | v9.2.0 (included)                            |
| PlatformIO    | Use `develop` branch of platform-espressif32 |

## 📝 Examples

| Example                             | Description                                                                                         |
| ----------------------------------- | --------------------------------------------------------------------------------------------------- |
| 🏭 [factory](examples/factory)       | Factory demo firmware — LVGL dashboard with battery info, WiFi, NTP, touch, buttons, and deep sleep |
| 🖥️ [lcd](examples/lcd)               | LCD basic test — initialize ST7789 and fill screen with red                                         |
| 🎨 [lvgl](examples/lvgl)             | LVGL GUI example — demonstrates button widgets                                                      |
| 🔗 [spi_test](examples/spi_test)     | SPI bus communication test                                                                          |
| 👆 [touch](examples/touch)           | Touch screen test — CST816S touch coordinate reading                                                |
| 🔋 [voltameter](examples/voltameter) | Voltmeter — AXP2602 battery voltage/current/temperature/SOC monitoring                              |
| 📡 [wifi_sat](examples/wifi_sat)     | Wi-Fi SoftAP — ESP32-C5 as a wireless access point                                                  |

## 🚀 Quick Start

### 🤖 PlatformIO IDE

1. Install [VS Code](https://code.visualstudio.com/) with the [PlatformIO extension](https://platformio.org/install/ide/install-vs-code)
2. Clone or download this repository
3. Open the project folder in VS Code
4. In `platformio.ini`, uncomment the `default_envs` line for your target example and comment out others:
```ini
[platformio]
default_envs = factory   ; change to your desired example name
```
5. Hold down both the `rst` and `boot` buttons simultaneously, then release the `rst` button first, followed by releasing the `boot` button to enter programming mode.
6. Connect the board and click the **Upload** button (→)

### 📟 Arduino IDE

1. Install [Arduino IDE](https://www.arduino.cc/en/software)
2. Add ESP32 board support:
   - Go to **File → Preferences**, add the following URL to "Additional Boards Manager URLs":
     `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
   - Open **Tools → Board → Boards Manager**, search for and install **esp32** (v3.x+)
3. Move the libraries from this repository into the Arduino library directory:
   - In Arduino IDE, open **File → Preferences** and note the **Sketchbook location**.
   - Close Arduino IDE. Create `<Sketchbook>/libraries/` first if it does not exist.
   - Copy the files under the repository's `lib` folder into `<Sketchbook>/libraries/`.
4. Select the board: **Tools → Board → esp32c5 dev module**
5. Configure the Arduino board options:

![Arduino board configuration](image/arduino_config.png)

6. Open `examples/<example_name>/<example_name>.ino`
7. Copy `include/board_config.h` into the same folder as the `.ino` file. Keep the folder name and `.ino` filename the same.
8. Click the Arduino IDE **Verify** button and wait for compilation to finish.
9. Hold down both the `rst` and `boot` buttons, then release `rst` first and `boot` second to enter programming mode.
10. Click **Upload** and wait for the upload to finish.

> **Note**
> The ESP32-C5 requires a recent Arduino ESP32 version. If you encounter issues, PlatformIO is recommended.
> If no serial log appears on the USB port, set **USB CDC On Boot** to **Enabled** in the Arduino board options.

## 📁 Project Structure

```
T-Display-C5/
├── board/              # PlatformIO board definition
├── doc/                # Documentation & schematics
├── examples/           # Example sketches
│   ├── factory/
│   ├── lcd/
│   ├── lvgl/
│   ├── spi_test/
│   ├── touch/          # A touch-enabled version is required to run
│   ├── voltameter/
│   └── wifi_sat/
├── include/            # Header files (board_config.h)
├── lib/                # Libraries
│   ├── AXP2602/        # Power management library
│   ├── Button/         # Button library
│   ├── CST816S/        # Touch library
│   ├── esp_lcd_st7789/ # ST7789 LCD driver
│   └── lvgl-9.2.0/    # LVGL graphics library
├── firmware/           # Build output (.bin)
├── platformio.ini      # PlatformIO configuration
└── extra_script.py     # Post-build script
```
