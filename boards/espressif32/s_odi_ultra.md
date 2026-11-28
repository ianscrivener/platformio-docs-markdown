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

<a id="board-espressif32-s-odi-ultra"></a>

# S.ODI Ultra v1

> ##### Contents
> 
> * [S.ODI Ultra v1](#s-odi-ultra-v1)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Espressif 32](../../platforms/espressif32.md#platform-espressif32): ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.

| **Microcontroller**   | ESP32                                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------------------|
| **Frequency**         | 240MHz                                                                                              |
| **Flash**             | 4MB                                                                                                 |
| **RAM**               | 320KB                                                                                               |
| **Vendor**            | [S.ODI](https://www.espressif.com/en/products/socs/esp32?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `s_odi_ultra` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:s_odi_ultra]
platform = espressif32
board = s_odi_ultra
```

You can override default S.ODI Ultra v1 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [s_odi_ultra.json](https://github.com/platformio/platform-espressif32/blob/master/boards/s_odi_ultra.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:s_odi_ultra]
platform = espressif32
board = s_odi_ultra

; change microcontroller
board_build.mcu = esp32

; change MCU frequency
board_build.f_cpu = 240000000L
```

## Uploading

S.ODI Ultra v1 supports the following uploading protocols:

* `espota`
* `esptool`

Default protocol is `esptool`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:s_odi_ultra]
platform = espressif32
board = s_odi_ultra

upload_protocol = esptool
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support S.ODI Ultra v1 board.

## Frameworks

| Name                                                                               | Description                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |
