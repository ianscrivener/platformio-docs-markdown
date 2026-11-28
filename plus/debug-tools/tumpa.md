<!-- Copyright (c) 2014-present PlatformIO <contact@platformio.org>
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
   http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License. -->

<a id="debugging-tool-tumpa"></a>

# TIAO USB Multi-Protocol Adapter (TUMPA)

[![image](_static/images/debug_probes/tumpa.jpg)](https://www.diygadget.com/jtag-cables-and-microcontroller-programmers/114-tiao-usb-multi-protocol-adapter-jtag-spi-i2c-serial.html?utm_source=platformio&utm_medium=docs)

The TIAO USB Multi Protocol Adapter (TUMPA) is a multi-functional USB
communication adapter for hobbyists or engineers. The adapter is based on
FDTI’s flagship communication chip FT2232H, a USB 2.0 Hi-Speed (480Mb/s) to
UART/FIFO IC. It has two multi-protocol synchronous serial engines (MPSSEs)
which allow for communication using JTAG, I2C and SPI on two channels
simultaneously.
Official reference can be found [here](https://www.diygadget.com/jtag-cables-and-microcontroller-programmers/114-tiao-usb-multi-protocol-adapter-jtag-spi-i2c-serial.html?utm_source=platformio&utm_medium=docs).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Drivers](#drivers)
> * [Wiring Connections](#wiring-connections)
>   * [JTAG Interface](#jtag-interface)
>   * [Serial Wire Mode Interface (SWD)](#serial-wire-mode-interface-swd)
> * [Platforms](#platforms)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Configuration

You can configure debugging tool using [debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in
[“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = tumpa
```

If you would like to use this tool for firmware uploading, please change
upload protocol:

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = tumpa
upload_protocol = tumpa
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)
* [Upload options](../../projectconf/sections/env/options/upload/index.md#projectconf-section-env-upload)

<!-- Copyright (c) 2014-present PlatformIO <contact@platformio.org>
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
   http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License. -->

## Drivers

* **Windows:**
  * [Step-by-step guide: Drivers, Zadig, Wiring](https://community.platformio.org/t/esp32-pio-unified-debugger/4541/20)
  * [Video tutorial](https://www.hackster.io/brian-lough/use-the-platformio-debugger-on-the-esp32-using-an-esp-prog-f633b6)
* **Mac:**
  macOS contains default FTDIUSBSerialDriver driver which conflicts with
  debug tools which are based on this chip. FTDI Chip company recommends
  removing this default driver from a system. Everything should work after
  system rebooting. See detailed instruction in official application note
  (Page 16, Section 4: Uninstalling FTDI Drivers on OS X)
  [AN134: FTDI Drivers Installation guide for MAC OS X](http://www.ftdichip.com/Support/Documents/AppNotes/AN_134_FTDI_Drivers_Installation_Guide_for_MAC_OSX.pdf)
* **Linux:**
  Please install “udev” rules [99-platformio-udev.rules](../../core/installation/udev-rules.md#platformio-udev-rules). If you already installed
  them before, please check that your rules are up-to-date or repeat steps.

## Wiring Connections

![image](_static/images/debug_probes/generic_jtag_swd_connector.jpg)

### JTAG Interface

|   TUMPA JTAG 20-Pin Connector | Board JTAG Pin   | Description                                                                       |
|-------------------------------|------------------|-----------------------------------------------------------------------------------|
|                             1 | VCC              | Positive Supply Voltage — Power supply for JTAG interface drivers                 |
|                             4 | GND              | Digital ground                                                                    |
|                             5 | TDI              | Test Data In pin                                                                  |
|                             7 | TMS              | Test Mode State pin                                                               |
|                             9 | TCK              | JTAG Return Test Clock                                                            |
|                            13 | TDO              | Test Data Out pin                                                                 |
|                            15 | RESET            | Connect this pin to the (active low) reset input of the target CPU (EN for ESP32) |

### Serial Wire Mode Interface (SWD)

|   TUMPA SWD 20-Pin Connector | Board SWD Pin   | Description                                                        |
|------------------------------|-----------------|--------------------------------------------------------------------|
|                            1 | VCC             | Positive Supply Voltage — Power supply for JTAG interface drivers  |
|                            4 | GND             | Digital ground                                                     |
|                            7 | SWDIO           | Data I/O                                                           |
|                            9 | SWCLK           | Clock                                                              |
|                           15 | RESET           | Connect this pin to the (active low) reset input of the target CPU |
<!-- begin_platforms -->

## Platforms

| Name                                                                | Description                                                                                                                                                                                                                                        |
|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules. |
| [SiFive](../../platforms/sifive.md#platform-sifive)                 | SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before.                                                              |

## Frameworks

| Name                                                                               | Description                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |
| [Freedom E SDK](../../frameworks/freedom-e-sdk.md#framework-freedom-e-sdk)         | Open Source Software for Developing on the SiFive Freedom E Platform                                                                                                                                                             |
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)                        | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms.                                                                                                       |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)                              | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                                                                           | Platform                                                            | Debug    | MCU     | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16)        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [AI Thinker ESP32-CAM](../../boards/espressif32/esp32cam.md#board-espressif32-esp32cam)                                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ALKS ESP32](../../boards/espressif32/alksesp32.md#board-espressif32-alksesp32)                                                                                | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [AZ-Delivery ESP-32 Dev Kit C V4](../../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4)                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 520KB  |
| [Adafruit ESP32 Feather](../../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Adafruit ESP32-S2 Feather Development Board](../../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32 V2](../../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S2](../../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 Reverse TFT](../../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 TFT](../../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 No PSRAM](../../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S3 Reverse TFT](../../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 TFT](../../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit FunHouse](../../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit ItsyBitsy ESP32](../../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit MagTag 2.9](../../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit MatrixPortal ESP32-S3](../../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Metro ESP32-S2](../../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Metro ESP32-S3](../../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Adafruit QT Py ESP32](../../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit QT Py ESP32-C3](../../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S2](../../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 No PSRAM](../../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Qualia ESP32-S3 RGB666](../../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Adafruit pyCamera S3](../../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Ai-Thinker ESP-C3-M1-I-Kit](../../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [AirM2M CORE ESP32C3](../../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Arduino Nano ESP32](../../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32)                                                      | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [ArtronShop ATD1.47-S3](../../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)                                                                     | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ArtronShop IOXESP32](../../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)                                                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ArtronShop IOXESP32PS](../../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Arty FPGA Dev Kit](../../boards/sifive/e310-arty.md#board-sifive-e310-arty)                                                                                   | [SiFive](../../platforms/sifive.md#platform-sifive)                 | On-board | FE310   | 450MHz      | 16MB    | 256MB  |
| [Aventen S3 Sync](../../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [BPI-Leaf-S3](../../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3)                                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Blinker WiFiduino32S3](../../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)                                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Blinker WiFiduinoV2 (ESP32-C3)](../../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3)                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Connaxio’s Espoir](../../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir)                                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Cytron Maker Feather AIoT S3](../../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3)                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [D-duino-32](../../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32)                                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DFRobot Beetle ESP32-C3](../../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [DFRobot Firebeetle 2 ESP32-E](../../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DFRobot Firebeetle 2 ESP32-S3](../../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3)                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [DFRobot Romeo ESP32-S3](../../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [DOIT ESP32 DEVKIT V1](../../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DOIT ESPduino32](../../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)                                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart](../../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)                                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart 1A](../../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart 1A v2](../../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2)                                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart G](../../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)                                                                      | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Deneyap Mini](../../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)                                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Deneyap Mini v2](../../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Department of Alchemy MiniMain ESP32-S2](../../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2)                                     | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Dongsen Tech Pocket 32](../../boards/espressif32/pocket_32.md#board-espressif32-pocket-32)                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32 FM DevKit](../../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit)                                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32 Pico Kit](../../boards/espressif32/pico32.md#board-espressif32-pico32)                                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32-S3 PowerFeather](../../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather)                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ESP32S3 CAM LCD](../../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ESP32vn IoT Uno](../../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESPectro32](../../boards/espressif32/espectro32.md#board-espressif32-espectro32)                                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESPino32](../../boards/espressif32/espino32.md#board-espressif32-espino32)                                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [EspinalLab ATMegaZero ESP32-S2](../../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2)                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [Espressif ESP-WROVER-KIT](../../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32 Dev Module](../../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C3-DevKitC-02](../../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C3-DevKitM-1](../../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C6-DevKitM-1](../../boards/espressif32/esp32-c6-devkitm-1.md#board-espressif32-esp32-c6-devkitm-1)                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S2-Kaluga-1 Kit](../../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S2-Saola-1](../../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S3-Box](../../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1)                     | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Espressif ESP32-S3-DevKitM-1](../../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Espressif ESP32-S3-USB-OTG](../../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [FireBeetle-ESP32](../../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 16MB    | 520KB  |
| [Franzininho WiFi](../../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Franzininho WiFi Board](../../boards/espressif32/esp32-s2-franzininho.md#board-espressif32-esp32-s2-franzininho)                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Franzininho WiFi MSC](../../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2)                                | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom)          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Freenove ESP32-Wrover](../../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Frog Board ESP32](../../boards/espressif32/frogboard.md#board-espressif32-frogboard)                                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [HONEYLemon](../../boards/espressif32/honeylemon.md#board-espressif32-honeylemon)                                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Heltec WiFi Kit 32 (V3)](../../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Heltec WiFi LoRa 32](../../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Heltec WiFi LoRa 32 (V2)](../../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Heltec WiFi LoRa 32 (V3)](../../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3)                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Heltec Wireless Stick](../../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Hornbill ESP32 Dev](../../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)                                                                | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Hornbill ESP32 Minima](../../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima)                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [IoTaaP Magnolia](../../boards/espressif32/iotaap_magnolia.md#board-espressif32-iotaap-magnolia)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Kinetic Dynamics Nebula S3](../../boards/espressif32/nebulas3.md#board-espressif32-nebulas3)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [LOGISENSES Senses Weizen](../../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen)                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Lilka v2](../../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2)                                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [LilyGo T-Display-S3](../../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [LilyGo T3-S3](../../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Lion:Bit Dev Board](../../boards/espressif32/lionbit.md#board-espressif32-lionbit)                                                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Lion:Bit S3 STEM Dev Board](../../boards/espressif32/lionbits3.md#board-espressif32-lionbits3)                                                                | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [M5Stack AtomS3](../../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack CoreS3](../../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [M5Stack StampS3](../../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [MH ET LIVE ESP32DevKIT](../../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MH ET LIVE ESP32MiniKit](../../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit)                                                     | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MakerAsia KB32-FT](../../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft)                                                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MotorGo Mini 1 (ESP32-S3)](../../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1)                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Munich Labs RedPill ESP32-S3](../../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Namino Arancio](../../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Namino Rosso](../../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)                                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Node32s](../../boards/espressif32/node32s.md#board-espressif32-node32s)                                                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [NodeMCU-32S](../../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s)                                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-DevKit-LiPo](../../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo)                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-EVB](../../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-GATEWAY](../../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy](../../boards/espressif32/lopy.md#board-espressif32-lopy)                                                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy4](../../boards/espressif32/lopy4.md#board-espressif32-lopy4)                                                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [Pycom WiPy3](../../boards/espressif32/wipy3.md#board-espressif32-wipy3)                                                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [RYMCU ESP32-C3-DevKitM-1](../../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [RYMCU ESP32-DevKitC](../../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1)         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [SG-O AirMon](../../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon)                                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SQFMI Watchy v2.0](../../boards/espressif32/watchy.md#board-espressif32-watchy)                                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Seeed Studio Edgebox-ESP-100](../../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Seeed Studio XIAO ESP32C3](../../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3)                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Seeed Studio XIAO ESP32C6](../../boards/espressif32/seeed_xiao_esp32c6.md#board-espressif32-seeed-xiao-esp32c6)                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [Seeed Studio XIAO ESP32S3](../../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3)                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Silicognition wESP32](../../boards/espressif32/wesp32.md#board-espressif32-wesp32)                                                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Smart Bee Data Logger](../../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger)                                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Smart Bee Motion](../../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Smart Bee Motion Mini](../../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini)                                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Smart Bee Motion S3](../../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Smart Bee S3](../../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [SparkFun ESP32 IoT RedBoard](../../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing](../../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing Plus](../../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus)                                                     | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32 Thing Plus C](../../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32-S2 Thing Plus](../../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [SparkFun LoRa Gateway 1-Channel](../../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel)               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TAMC DPU ESP32](../../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)                                                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB  |
| [TAMC Termod S3](../../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [TTGO LoRa32-OLED V1](../../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)                                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED V2](../../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)                                                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED v2.1.6](../../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T-Beam](../../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus)                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [TTGO T1](../../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T7 V1.4 Mini32](../../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)                                                     | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [Trueverit ESP32 Universal IoT Driver](../../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                                | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Trueverit ESP32 Universal IoT Driver MK II](../../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Trueverit ESP32 Universal IoT Driver MK III](../../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3)                 | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker FeatherS2](../../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker FeatherS2 Neo](../../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo)                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker FeatherS3](../../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker NanoS3](../../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Unexpected Maker PROS3](../../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                                                                      | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker RMP](../../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                                                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker TinyS2](../../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker TinyS3](../../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Valetron Systems VALTRACK-V4MVF](../../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3)                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Valetron Systems VALTRACK-V4VTS](../../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3)                             | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [VintLabs ESP32 Devkit](../../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS D1 MINI ESP32](../../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32)                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS D1 R32](../../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)                                                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN C3 Mini](../../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN D32](../../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN D32 PRO](../../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S2 Mini](../../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S2 PICO](../../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S3](../../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [WEMOS LOLIN S3 Mini](../../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)                                                               | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S3 PRO](../../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [WEMOS LOLIN32](../../boards/espressif32/lolin32.md#board-espressif32-lolin32)                                                                                 | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN32 Lite](../../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)                                                                  | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WeAct Studio ESP32C3CoreBoard](../../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard)                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 384KB   | 400KB  |
| [WeMos WiFi and Bluetooth Battery](../../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)                                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Wireless-Tag WT32-ETH01 Ethernet Module](../../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01)                                                 | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [XinaBox CW02](../../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02)                                                                        | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [cezerio dev ESP32C6](../../boards/espressif32/cezerio_dev_esp32c6.md#board-espressif32-cezerio-dev-esp32c6)                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [cezerio mini dev ESP32C6](../../boards/espressif32/cezerio_mini_dev_esp32c6.md#board-espressif32-cezerio-mini-dev-esp32c6)                                    | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [microS2](../../boards/espressif32/micros2.md#board-espressif32-micros2)                                                                                       | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [oddWires IoT-Bus Io](../../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                                                                         | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [oddWires IoT-Bus Proteus](../../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus)                                                          | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [senseBox MCU-S2 ESP32-S2](../../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2)                                            | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [uPesy ESP32 Wroom DevKit](../../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)                                                              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [uPesy ESP32 Wrover DevKit](../../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover)                                                           | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 7](../../boards/espressif32/unphone7.md#board-espressif32-unphone7)                                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 8](../../boards/espressif32/unphone8.md#board-espressif32-unphone8)                                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 7.94MB  | 2.31MB |
| [unPhone 9](../../boards/espressif32/unphone9.md#board-espressif32-unphone9)                                                                                   | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 7.94MB  | 8.31MB |
