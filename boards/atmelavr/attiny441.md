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

<a id="board-atmelavr-attiny441"></a>

# Generic ATtiny441

> ##### Contents
> 
> * [Generic ATtiny441](#generic-attiny441)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATTINY441                                                                                      |
|-----------------------|------------------------------------------------------------------------------------------------|
| **Frequency**         | 8MHz                                                                                           |
| **Flash**             | 4KB                                                                                            |
| **RAM**               | 256B                                                                                           |
| **Vendor**            | [Atmel](http://www.atmel.com/devices/ATTINY441.aspx?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `attiny441` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:attiny441]
platform = atmelavr
board = attiny441
```

You can override default Generic ATtiny441 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [attiny441.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/attiny441.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:attiny441]
platform = atmelavr
board = attiny441

; change microcontroller
board_build.mcu = attiny441

; change MCU frequency
board_build.f_cpu = 8000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Generic ATtiny441 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
