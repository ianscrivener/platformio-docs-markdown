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

<a id="board-atmelavr-attiny1634"></a>

# Generic ATtiny1634

> ##### Contents
> 
> * [Generic ATtiny1634](#generic-attiny1634)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATTINY1634                                                                                      |
|-----------------------|-------------------------------------------------------------------------------------------------|
| **Frequency**         | 8MHz                                                                                            |
| **Flash**             | 16KB                                                                                            |
| **RAM**               | 1KB                                                                                             |
| **Vendor**            | [Atmel](http://www.atmel.com/devices/ATTINY1634.aspx?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `attiny1634` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:attiny1634]
platform = atmelavr
board = attiny1634
```

You can override default Generic ATtiny1634 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [attiny1634.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/attiny1634.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:attiny1634]
platform = atmelavr
board = attiny1634

; change microcontroller
board_build.mcu = attiny1634

; change MCU frequency
board_build.f_cpu = 8000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Generic ATtiny1634 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
