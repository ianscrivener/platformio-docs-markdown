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

<a id="board-titiva-lptm4c1294ncpdt"></a>

# TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)

> ##### Contents
> 
> * [TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)](#ti-launchpad-tiva-c-w-tm4c129-120mhz)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [TI TIVA](../../platforms/titiva.md#platform-titiva): Texas Instruments TM4C12x MCUs offer the industrys most popular ARM Cortex-M4 core with scalable memory and package options, unparalleled connectivity peripherals, advanced application functions, industry-leading analog integration, and extensive software solutions.

| **Microcontroller**   | LPTM4C1294NCPDT                                                                                                           |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 120MHz                                                                                                                    |
| **Flash**             | 1MB                                                                                                                       |
| **RAM**               | 256KB                                                                                                                     |
| **Vendor**            | [TI](http://www.ti.com/ww/en/launchpad/launchpads-connected-ek-tm4c1294xl.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `lptm4c1294ncpdt` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:lptm4c1294ncpdt]
platform = titiva
board = lptm4c1294ncpdt
```

You can override default TI LaunchPad (Tiva C) w/ tm4c129 (120MHz) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [lptm4c1294ncpdt.json](https://github.com/platformio/platform-titiva/blob/master/boards/lptm4c1294ncpdt.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:lptm4c1294ncpdt]
platform = titiva
board = lptm4c1294ncpdt

; change microcontroller
board_build.mcu = lptm4c1294ncpdt

; change MCU frequency
board_build.f_cpu = 120000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

TI LaunchPad (Tiva C) w/ tm4c129 (120MHz) has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                    | On-board   | Default   |
|---------------------------------------------------------------------|------------|-----------|
| [TI-ICDI](../../plus/debug-tools/ti-icdi.md#debugging-tool-ti-icdi) | Yes        | Yes       |

## Frameworks

| Name                                                              | Description                                                                                                                                                                                                                      |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)          | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [LibOpenCM3](../../frameworks/libopencm3.md#framework-libopencm3) | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers.                                                                                                                 |
