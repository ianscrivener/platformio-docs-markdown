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

<a id="board-espressif8266-espinotee"></a>

# ThaiEasyElec ESPino

> ##### Contents
> 
> * [ThaiEasyElec ESPino](#thaieasyelec-espino)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Espressif 8266](../../platforms/espressif8266.md#platform-espressif8266): ESP8266 is a cost-effective and highly integrated Wi-Fi MCU with built-in TCP/IP networking software for IoT applications. ESP8266 integrates an enhanced version of Tensilica’s L106 Diamond series 32-bit processor and on-chip SRAM.

| **Microcontroller**   | ESP8266                                                                                                                                                                |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 80MHz                                                                                                                                                                  |
| **Flash**             | 4MB                                                                                                                                                                    |
| **RAM**               | 80KB                                                                                                                                                                   |
| **Vendor**            | [ThaiEasyElec](http://www.thaieasyelec.com/products/wireless-modules/wifi-modules/espino-wifi-development-board-detail.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `espinotee` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:espinotee]
platform = espressif8266
board = espinotee
```

You can override default ThaiEasyElec ESPino settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [espinotee.json](https://github.com/platformio/platform-espressif8266/blob/master/boards/espinotee.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:espinotee]
platform = espressif8266
board = espinotee

; change microcontroller
board_build.mcu = esp8266

; change MCU frequency
board_build.f_cpu = 80000000L
```

## Uploading

ThaiEasyElec ESPino supports the following uploading protocols:

* `espota`
* `esptool`

Default protocol is `esptool`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:espinotee]
platform = espressif8266
board = espinotee

upload_protocol = esptool
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support ThaiEasyElec ESPino board.

## Frameworks

| Name                                                                                    | Description                                                                                                                                                                                                                      |
|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                                | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [ESP8266 Non-OS SDK](../../frameworks/esp8266-nonos-sdk.md#framework-esp8266-nonos-sdk) | Espressif ESP8266 Non-OS SDK                                                                                                                                                                                                     |
| [ESP8266 RTOS SDK](../../frameworks/esp8266-rtos-sdk.md#framework-esp8266-rtos-sdk)     | Espressif ESP8266 SDK based on FreeRTOS                                                                                                                                                                                          |
