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

<a id="board-espressif32-vintlabs-devkit-v1"></a>

# VintLabs ESP32 Devkit

> ##### Contents
> 
> * [VintLabs ESP32 Devkit](#vintlabs-esp32-devkit)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Espressif 32](../../platforms/espressif32.md#platform-espressif32): ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.

| **Microcontroller**   | ESP32                                                                                                                                                                       |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 240MHz                                                                                                                                                                      |
| **Flash**             | 4MB                                                                                                                                                                         |
| **RAM**               | 320KB                                                                                                                                                                       |
| **Vendor**            | [VintLabs](https://www.vintlabs.com/product/vintlabs-esp32-wroom32-iot-8x2a-pwm-driver-development-kit-4mb-flash-wifi-bluetooth/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `vintlabs-devkit-v1` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:vintlabs-devkit-v1]
platform = espressif32
board = vintlabs-devkit-v1
```

You can override default VintLabs ESP32 Devkit settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [vintlabs-devkit-v1.json](https://github.com/platformio/platform-espressif32/blob/master/boards/vintlabs-devkit-v1.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:vintlabs-devkit-v1]
platform = espressif32
board = vintlabs-devkit-v1

; change microcontroller
board_build.mcu = esp32

; change MCU frequency
board_build.f_cpu = 240000000L
```

## Uploading

VintLabs ESP32 Devkit supports the following uploading protocols:

* `cmsis-dap`
* `esp-bridge`
* `esp-prog`
* `espota`
* `esptool`
* `iot-bus-jtag`
* `jlink`
* `minimodule`
* `olimex-arm-usb-ocd`
* `olimex-arm-usb-ocd-h`
* `olimex-arm-usb-tiny-h`
* `olimex-jtag-tiny`
* `tumpa`

Default protocol is `esptool`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:vintlabs-devkit-v1]
platform = espressif32
board = vintlabs-devkit-v1

upload_protocol = esptool
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

VintLabs ESP32 Devkit does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                                                              | On-board   | Default   |
|---------------------------------------------------------------------------------------------------------------|------------|-----------|
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap)                                     |            | Yes       |
| `esp-bridge`                                                                                                  |            |           |
| [ESP-Prog](../../plus/debug-tools/esp-prog.md#debugging-tool-esp-prog)                                        |            |           |
| [oddWires IOT-Bus JTAG](../../plus/debug-tools/iot-bus-jtag.md#debugging-tool-iot-bus-jtag)                   |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                                                |            |           |
| [Mini-Module FT2232H](../../plus/debug-tools/minimodule.md#debugging-tool-minimodule)                         |            |           |
| [Olimex ARM-USB-OCD](../../plus/debug-tools/olimex-arm-usb-ocd.md#debugging-tool-olimex-arm-usb-ocd)          |            |           |
| [Olimex ARM-USB-OCD-H](../../plus/debug-tools/olimex-arm-usb-ocd-h.md#debugging-tool-olimex-arm-usb-ocd-h)    |            |           |
| [Olimex ARM-USB-TINY-H](../../plus/debug-tools/olimex-arm-usb-tiny-h.md#debugging-tool-olimex-arm-usb-tiny-h) |            |           |
| [Olimex ARM-USB-TINY](../../plus/debug-tools/olimex-jtag-tiny.md#debugging-tool-olimex-jtag-tiny)             |            |           |
| [TIAO USB Multi-Protocol Adapter (TUMPA)](../../plus/debug-tools/tumpa.md#debugging-tool-tumpa)               |            |           |

## Frameworks

| Name                                                                               | Description                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |
