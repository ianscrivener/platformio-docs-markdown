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

<a id="board-microchippic32-chipkit-wifire-revc"></a>

# chipKIT WiFire rev. C

> ##### Contents
> 
> * [chipKIT WiFire rev. C](#chipkit-wifire-rev-c)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Microchip PIC32](../../platforms/microchippic32.md#platform-microchippic32): Microchip’s 32-bit portfolio with the MIPS microAptiv or M4K core offer high performance microcontrollers, and all the tools needed to develop your embedded projects. PIC32 MCUs gives your application the processing power, memory and peripherals your design needs!

| **Microcontroller**   | 32MZ2048EFG100                                                                                                                            |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 200MHz                                                                                                                                    |
| **Flash**             | 1.98MB                                                                                                                                    |
| **RAM**               | 512KB                                                                                                                                     |
| **Vendor**            | [Digilent](http://store.digilentinc.com/chipkit-wi-fire-wifi-enabled-mz-microcontroller-board/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `chipkit_wifire_revc` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:chipkit_wifire_revc]
platform = microchippic32
board = chipkit_wifire_revc
```

You can override default chipKIT WiFire rev. C settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [chipkit_wifire_revc.json](https://github.com/platformio/platform-microchippic32/blob/master/boards/chipkit_wifire_revc.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:chipkit_wifire_revc]
platform = microchippic32
board = chipkit_wifire_revc

; change microcontroller
board_build.mcu = 32MZ2048EFG100

; change MCU frequency
board_build.f_cpu = 200000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support chipKIT WiFire rev. C board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
