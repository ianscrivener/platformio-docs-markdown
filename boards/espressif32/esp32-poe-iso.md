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

<a id="board-espressif32-esp32-poe-iso"></a>

# OLIMEX ESP32-PoE-ISO

> ##### Contents
> 
> * [OLIMEX ESP32-PoE-ISO](#olimex-esp32-poe-iso)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Espressif 32](../../platforms/espressif32.md#platform-espressif32): ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.

| **Microcontroller**   | ESP32                                                                                                                            |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 240MHz                                                                                                                           |
| **Flash**             | 4MB                                                                                                                              |
| **RAM**               | 320KB                                                                                                                            |
| **Vendor**            | [OLIMEX](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `esp32-poe-iso` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:esp32-poe-iso]
platform = espressif32
board = esp32-poe-iso
```

You can override default OLIMEX ESP32-PoE-ISO settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [esp32-poe-iso.json](https://github.com/platformio/platform-espressif32/blob/master/boards/esp32-poe-iso.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:esp32-poe-iso]
platform = espressif32
board = esp32-poe-iso

; change microcontroller
board_build.mcu = esp32

; change MCU frequency
board_build.f_cpu = 240000000L
```

## Uploading

OLIMEX ESP32-PoE-ISO supports the following uploading protocols:

* `espota`
* `esptool`

Default protocol is `esptool`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:esp32-poe-iso]
platform = espressif32
board = esp32-poe-iso

upload_protocol = esptool
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support OLIMEX ESP32-PoE-ISO board.

## Frameworks

| Name                                                                               | Description                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |
