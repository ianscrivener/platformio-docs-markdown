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

<a id="board-microchippic32-picadillo-35t"></a>

# 4D Systems PICadillo 35T

> ##### Contents
> 
> * [4D Systems PICadillo 35T](#d-systems-picadillo-35t)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Microchip PIC32](../../platforms/microchippic32.md#platform-microchippic32): Microchip’s 32-bit portfolio with the MIPS microAptiv or M4K core offer high performance microcontrollers, and all the tools needed to develop your embedded projects. PIC32 MCUs gives your application the processing power, memory and peripherals your design needs!

| **Microcontroller**   | 32MX795F512L                                                                                               |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 80MHz                                                                                                      |
| **Flash**             | 508KB                                                                                                      |
| **RAM**               | 128KB                                                                                                      |
| **Vendor**            | [4D Systems](http://www.4dsystems.com.au/product/Picadillo_35T/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `picadillo_35t` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:picadillo_35t]
platform = microchippic32
board = picadillo_35t
```

You can override default 4D Systems PICadillo 35T settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [picadillo_35t.json](https://github.com/platformio/platform-microchippic32/blob/master/boards/picadillo_35t.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:picadillo_35t]
platform = microchippic32
board = picadillo_35t

; change microcontroller
board_build.mcu = 32MX795F512L

; change MCU frequency
board_build.f_cpu = 80000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support 4D Systems PICadillo 35T board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
