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

<a id="board-atmelavr-atmega8515"></a>

# ATmega8515

> ##### Contents
> 
> * [ATmega8515](#atmega8515)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATMEGA8515                                                                                                 |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                      |
| **Flash**             | 8KB                                                                                                        |
| **RAM**               | 512B                                                                                                       |
| **Vendor**            | [Microchip](https://www.microchip.com/wwwproducts/en/ATmega8515?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `ATmega8515` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:ATmega8515]
platform = atmelavr
board = ATmega8515
```

You can override default ATmega8515 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [ATmega8515.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/ATmega8515.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:ATmega8515]
platform = atmelavr
board = ATmega8515

; change microcontroller
board_build.mcu = atmega8515

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support ATmega8515 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
