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

<a id="board-ststm8-s8uno"></a>

# sduino UNO (STM8S105K6)

> ##### Contents
> 
> * [sduino UNO (STM8S105K6)](#sduino-uno-stm8s105k6)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [ST STM8](../../platforms/ststm8.md#platform-ststm8): The STM8 is an 8-bit microcontroller family by STMicroelectronics an extended variant of the ST7 microcontroller architecture. STM8 microcontrollers are particularly low cost for a full-featured 8-bit microcontroller.

| **Microcontroller**   | STM8S105K6T6                                                                              |
|-----------------------|-------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                     |
| **Flash**             | 32KB                                                                                      |
| **RAM**               | 2KB                                                                                       |
| **Vendor**            | [sduino](https://github.com/roybaer/sduino_uno?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `s8uno` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:s8uno]
platform = ststm8
board = s8uno
```

You can override default sduino UNO (STM8S105K6) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [s8uno.json](https://github.com/platformio/platform-ststm8/blob/master/boards/s8uno.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:s8uno]
platform = ststm8
board = s8uno

; change microcontroller
board_build.mcu = stm8s105k6t6

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Uploading

sduino UNO (STM8S105K6) supports the following uploading protocols:

* `serial`
* `stlinkv2`

Default protocol is `serial`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:s8uno]
platform = ststm8
board = s8uno

upload_protocol = serial
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

sduino UNO (STM8S105K6) does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                  | On-board   | Default   |
|-------------------------------------------------------------------|------------|-----------|
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink) |            | Yes       |

## Frameworks

| Name                                                                 | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)             | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Standard Peripheral Library](../../frameworks/spl.md#framework-spl) | Standard Peripheral Library for ST STM32 microcontrollers                                                                                                                                                                        |
