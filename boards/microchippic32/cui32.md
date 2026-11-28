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

<a id="board-microchippic32-cui32"></a>

# Pic32 CUI32-Development Stick

> ##### Contents
> 
> * [Pic32 CUI32-Development Stick](#pic32-cui32-development-stick)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Microchip PIC32](../../platforms/microchippic32.md#platform-microchippic32): Microchip’s 32-bit portfolio with the MIPS microAptiv or M4K core offer high performance microcontrollers, and all the tools needed to develop your embedded projects. PIC32 MCUs gives your application the processing power, memory and peripherals your design needs!

| **Microcontroller**   | 32MX440F512H                                                                                         |
|-----------------------|------------------------------------------------------------------------------------------------------|
| **Frequency**         | 80MHz                                                                                                |
| **Flash**             | 508KB                                                                                                |
| **RAM**               | 32KB                                                                                                 |
| **Vendor**            | [SparkFun](https://www.sparkfun.com/products/retired/9645?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `cui32` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:cui32]
platform = microchippic32
board = cui32
```

You can override default Pic32 CUI32-Development Stick settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [cui32.json](https://github.com/platformio/platform-microchippic32/blob/master/boards/cui32.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:cui32]
platform = microchippic32
board = cui32

; change microcontroller
board_build.mcu = 32MX440F512H

; change MCU frequency
board_build.f_cpu = 80000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Pic32 CUI32-Development Stick board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
