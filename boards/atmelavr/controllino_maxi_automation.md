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

<a id="board-atmelavr-controllino-maxi-automation"></a>

# Controllino Maxi Automation

> ##### Contents
> 
> * [Controllino Maxi Automation](#controllino-maxi-automation)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr): Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

| **Microcontroller**   | ATMEGA2560                                                                                                                |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                                     |
| **Flash**             | 248KB                                                                                                                     |
| **RAM**               | 8KB                                                                                                                       |
| **Vendor**            | [Controllino](https://www.controllino.com/product/controllino-maxi-automation/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `controllino_maxi_automation` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:controllino_maxi_automation]
platform = atmelavr
board = controllino_maxi_automation
```

You can override default Controllino Maxi Automation settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [controllino_maxi_automation.json](https://github.com/platformio/platform-atmelavr/blob/master/boards/controllino_maxi_automation.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:controllino_maxi_automation]
platform = atmelavr
board = controllino_maxi_automation

; change microcontroller
board_build.mcu = atmega2560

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

Controllino Maxi Automation does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                       | On-board   | Default   |
|------------------------------------------------------------------------|------------|-----------|
| [avr-stub](../../plus/debug-tools/avr-stub.md#debugging-tool-avr-stub) |            | Yes       |
| [simavr](../../plus/debug-tools/simavr.md#debugging-tool-simavr)       |            |           |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
