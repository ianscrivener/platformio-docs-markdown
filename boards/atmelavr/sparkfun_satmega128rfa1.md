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

<a id="board-atmelavr-sparkfun-satmega128rfa1"></a>

# SparkFun ATmega128RFA1 Dev Board

> ##### Contents
> 
> * [SparkFun ATmega128RFA1 Dev Board](#sparkfun-atmega128rfa1-dev-board)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATMEGA128RFA1                                                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                         |
| **Flash**             | 124KB                                                                                         |
| **RAM**               | 16KB                                                                                          |
| **Vendor**            | [SparkFun](https://www.sparkfun.com/products/11197?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `sparkfun_satmega128rfa1` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:sparkfun_satmega128rfa1]
platform = atmelavr
board = sparkfun_satmega128rfa1
```

You can override default SparkFun ATmega128RFA1 Dev Board settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [sparkfun_satmega128rfa1.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/sparkfun_satmega128rfa1.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:sparkfun_satmega128rfa1]
platform = atmelavr
board = sparkfun_satmega128rfa1

; change microcontroller
board_build.mcu = atmega128rfa1

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

SparkFun ATmega128RFA1 Dev Board does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                 | On-board   | Default   |
|------------------------------------------------------------------|------------|-----------|
| [simavr](../../plus/debug-tools/simavr.md#debugging-tool-simavr) |            | Yes       |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
