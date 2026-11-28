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

<a id="board-espressif32-denky-d4"></a>

# Denky D4 (PICO-V3-02)

> ##### Contents
> 
> * [Denky D4 (PICO-V3-02)](#denky-d4-pico-v3-02)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Espressif 32](../../platforms/espressif32.md#platform-espressif32): ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.

| **Microcontroller**   | ESP32                                                                                  |
|-----------------------|----------------------------------------------------------------------------------------|
| **Frequency**         | 240MHz                                                                                 |
| **Flash**             | 8MB                                                                                    |
| **RAM**               | 320KB                                                                                  |
| **Vendor**            | [Denky](https://en.wikipedia.org/wiki/ESP32?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `denky_d4` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:denky_d4]
platform = espressif32
board = denky_d4
```

You can override default Denky D4 (PICO-V3-02) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [denky_d4.json](https://github.com/platformio/platform-espressif32/blob/master/boards/denky_d4.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:denky_d4]
platform = espressif32
board = denky_d4

; change microcontroller
board_build.mcu = esp32

; change MCU frequency
board_build.f_cpu = 240000000L
```

## Uploading

Denky D4 (PICO-V3-02) supports the following uploading protocols:

* `espota`
* `esptool`

Default protocol is `esptool`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:denky_d4]
platform = espressif32
board = denky_d4

upload_protocol = esptool
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Denky D4 (PICO-V3-02) board.

## Frameworks

| Name                                                                               | Description                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |
