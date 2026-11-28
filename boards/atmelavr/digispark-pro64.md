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

<a id="board-atmelavr-digispark-pro64"></a>

# Digispark Pro (16 MHz) (64 byte buffer)

> ##### Contents
> 
> * [Digispark Pro (16 MHz) (64 byte buffer)](#digispark-pro-16-mhz-64-byte-buffer)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATTINY167                                                                                |
|-----------------------|------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                    |
| **Flash**             | 14.50KB                                                                                  |
| **RAM**               | 512B                                                                                     |
| **Vendor**            | [Digistump](http://digistump.com/products/109?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `digispark-pro64` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:digispark-pro64]
platform = atmelavr
board = digispark-pro64
```

You can override default Digispark Pro (16 MHz) (64 byte buffer) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [digispark-pro64.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/digispark-pro64.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:digispark-pro64]
platform = atmelavr
board = digispark-pro64

; change microcontroller
board_build.mcu = attiny167

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Digispark Pro (16 MHz) (64 byte buffer) board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
