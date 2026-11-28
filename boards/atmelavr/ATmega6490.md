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

<a id="board-atmelavr-atmega6490"></a>

# ATmega6490/A

> ##### Contents
> 
> * [ATmega6490/A](#atmega6490-a)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATMEGA6490                                                                                                 |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                      |
| **Flash**             | 64KB                                                                                                       |
| **RAM**               | 4KB                                                                                                        |
| **Vendor**            | [Microchip](https://www.microchip.com/wwwproducts/en/ATmega6490?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `ATmega6490` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:ATmega6490]
platform = atmelavr
board = ATmega6490
```

You can override default ATmega6490/A settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [ATmega6490.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/ATmega6490.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:ATmega6490]
platform = atmelavr
board = ATmega6490

; change microcontroller
board_build.mcu = atmega6490

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support ATmega6490/A board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
