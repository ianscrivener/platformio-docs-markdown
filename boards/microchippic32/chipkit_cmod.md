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

<a id="board-microchippic32-chipkit-cmod"></a>

# Digilent chipKIT Cmod

> ##### Contents
> 
> * [Digilent chipKIT Cmod](#digilent-chipkit-cmod)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Microchip PIC32](../../platforms/microchippic32.md#platform-microchippic32): Microchip’s 32-bit portfolio with the MIPS microAptiv or M4K core offer high performance microcontrollers, and all the tools needed to develop your embedded projects. PIC32 MCUs gives your application the processing power, memory and peripherals your design needs!

| **Microcontroller**   | 32MX150F128D                                                                                                                             |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 40MHz                                                                                                                                    |
| **Flash**             | 124KB                                                                                                                                    |
| **RAM**               | 32KB                                                                                                                                     |
| **Vendor**            | [Digilent](http://store.digilentinc.com/chipkit-cmod-breadboardable-mz-microcontroller-board/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `chipkit_cmod` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:chipkit_cmod]
platform = microchippic32
board = chipkit_cmod
```

You can override default Digilent chipKIT Cmod settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [chipkit_cmod.json](https://github.com/platformio/platform-microchippic32/blob/master/boards/chipkit_cmod.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:chipkit_cmod]
platform = microchippic32
board = chipkit_cmod

; change microcontroller
board_build.mcu = 32MX150F128D

; change MCU frequency
board_build.f_cpu = 40000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Digilent chipKIT Cmod board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
