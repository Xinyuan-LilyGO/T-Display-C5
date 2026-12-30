# T-Display-C5

LilyGO T-Display-C5 是一款基于 **ESP32-C5** 的开发板，配备 1.9 英寸 ST7789 LCD屏、AXP2602 电源管理芯片和 CST816S 电容触摸控制器，支持按键（IO0）、I2C(IO2、IO3)深度睡眠唤醒。

## 🛠️ 硬件规格

| 项目       | 参数                             |
| ---------- | -------------------------------- |
| SoC        | ESP32-C5 (RISC-V 32-bit, 240MHz) |
| Flash      | 16MB (Quad QIO)                  |
| PSRAM      | 8MB (Quad QIO)                   |
| 屏幕       | 1.9" ST7789, 170320 RGB565, SPI  |
| 触摸(可选) | CST816S 电容触摸 (I2C)           |
| BMU        | AXP2602 电量计                   |
| 无线       | Wi-Fi + Bluetooth                |
| USB        | USB Type-C (USB-Serial-JTAG)     |

## 🔌 引脚映射

| 功能            | 引脚    | 说明         |
| --------------- | ------- | ------------ |
| **LCD**         |         |              |
| LCD_CS          | GPIO 26 | SPI 片选     |
| LCD_SCK         | GPIO 7  | SPI 时钟     |
| LCD_MOSI        | GPIO 9  | SPI 数据     |
| LCD_DC          | GPIO 8  | 数据/命令    |
| LCD_RST         | GPIO 23 | 复位         |
| LCD_BLK         | GPIO 25 | 背光 PWM     |
| **I2C**         |         |              |
| I2C_SDA         | GPIO 2  | I2C 数据     |
| I2C_SCL         | GPIO 3  | I2C 时钟     |
| **触摸 (可选)** |         |              |
| TP_INT          | GPIO 27 | 触摸中断     |
| TP_RST          | GPIO 24 | 触摸复位     |
| **按键**        |         |              |
| BUTTON (GPIO0)  | GPIO 0  | 用户按键     |
| BOOT            | GPIO 28 | BOOT 按键    |
| **BMU**         |         |              |
| AXP2602_INT     | GPIO 10 | AXP2602 中断 |

>- ESP32C5在DeepSleep模式，IO0-IO6引脚可唤醒ESP32C5，详细说明请查看数据手册。

## 📦 软件要求

| 组件          | 版本/说明                                  |
| ------------- | ------------------------------------------ |
| ESP-IDF       | v5.3 (需支持 ESP32-C5)                     |
| Arduino ESP32 | 基于 ESP-IDF v5.3+                         |
| LVGL          | v9.2.0 (内置)                              |
| PlatformIO    | 需使用 develop 分支的 platform-espressif32 |

## 📝 例程

| 例程                                | 说明                                                                                    |
| ----------------------------------- | --------------------------------------------------------------------------------------- |
| 🏭 [factory](examples/factory)       | 工厂演示固件 - LVGL 仪表盘，含电池信息、WiFi 连接、NTP 校时、触摸显示、按键控制、深睡眠 |
| 🖥️ [lcd](examples/lcd)               | LCD 基本测试 - 初始化 ST7789 并填充红色                                                 |
| 🎨 [lvgl](examples/lvgl)             | LVGL GUI 示例 - 演示按钮控件                                                            |
| 🔗 [spi_test](examples/spi_test)     | SPI 总线通信测试                                                                        |
| 👆 [touch](examples/touch)           | 触摸屏测试 - CST816S 触控坐标读取                                                       |
| 🔋 [voltameter](examples/voltameter) | 电压计 - AXP2602 电池电压/电流/温度/SOC 检测                                            |
| 📡 [wifi_sat](examples/wifi_sat)     | Wi-Fi 热点 - ESP32-C5 作为软 AP                                                         |

## 🚀 快速开始

### 🤖 PlatformIO IDE

1. 安装 [VS Code](https://code.visualstudio.com/) 和 [PlatformIO 扩展](https://platformio.org/install/ide/install-vs-code)
2. 克隆或下载本仓库
3. 打开项目文件夹
4. 在 `platformio.ini` 中取消注释所需例程的 `default_envs`，然后注释掉其他行：

```ini
[platformio]
default_envs = factory   ; 改为你想运行的例程名
```
5. 同时按住rst和boot按键，先松开rst按键，在松开boot按键，进入烧录模式
6. 连接开发板，点击 **Upload** 按钮

### 📟 Arduino IDE

1. 安装 [Arduino IDE](https://www.arduino.cc/en/software)
2. 添加 ESP32 板支持：
   - 打开 **文件 > 首选项**，在附加开发板管理器网址中添加：
     `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
   - 打开 **工具 > 开发板 > 开发板管理器**，搜索并安装 **esp32** (v3.x+)
3. 将本仓库中的库移植到 Arduino 的库目录：
   - 在 Arduino IDE 中打开 **文件 → 首选项**，记下 **项目文件夹位置（Sketchbook location）**。
   - 关闭 Arduino IDE。如果目录不存在，先创建 `<Sketchbook>/libraries/`。
   - 将 `lib`文件夹下的文件复制到 `<Sketchbook>/libraries/` 下。
4. 选择开发板：**Tools > Board > esp32c5 dev module**
5. 配置Arduino 板卡选项：
![alt text](image/arduino_config.png)
6. 打开 `examples/<example_name>/<example_name>.ino`
7. 将 `include/board_config.h` 复制到 `.ino` 文件所在的同一目录。文件夹名称和 `.ino` 文件名保持一致。
8. 点击arduino ide的验证（编译）按钮，等待编译完成。
9. 同时按住 rst 和 boot 按键，先松开 rst 按键，再松开 boot 按键，进入烧录模式
10.  点击 **Upload**，等待烧录完成。

> **注意**：
> ESP32-C5 在 Arduino 中需要较新的支持版本。如遇问题，建议优先使用 PlatformIO。
> 如果USB端口没有串口日志，请把Arduino 板卡选项的 **USB CDC On Boot** 修改为 **Enable**

## 📁 项目结构

```
T-Display-C5/
├── board/              # PlatformIO board definition
├── doc/                # Documentation & schematics
├── examples/           # Example sketches
│   ├── factory/
│   ├── lcd/
│   ├── lvgl/
│   ├── spi_test/
│   ├── touch/          # 需要带触摸的版本才能运行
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

