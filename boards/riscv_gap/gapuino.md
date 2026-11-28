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

<a id="board-riscv-gap-gapuino"></a>

# GAPuino GAP8

> ##### Contents
> 
> * [GAPuino GAP8](#gapuino-gap8)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [RISC-V GAP](../../platforms/riscv_gap.md#platform-riscv-gap): GreenWaves GAP8 IoT application processor enables the cost-effective development, deployment and autonomous operation of intelligent sensing devices that capture, analyze, classify and act on the fusion of rich data sources such as images, sounds or vibrations.

| **Microcontroller**   | GAP8                                                                                                                       |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 250MHz                                                                                                                     |
| **Flash**             | 64MB                                                                                                                       |
| **RAM**               | 8MB                                                                                                                        |
| **Vendor**            | [GreenWaves Technologies](https://greenwaves-technologies.com/product/gapduino/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `gapuino` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:gapuino]
platform = riscv_gap
board = gapuino
```

You can override default GAPuino GAP8 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [gapuino.json](https://github.com/platformio/platform-riscv_gap/blob/master/boards/gapuino.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:gapuino]
platform = riscv_gap
board = gapuino

; change microcontroller
board_build.mcu = gap8

; change MCU frequency
board_build.f_cpu = 250000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

GAPuino GAP8 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                | On-board   | Default   |
|-----------------------------------------------------------------|------------|-----------|
| [FTDI Chip](../../plus/debug-tools/ftdi.md#debugging-tool-ftdi) | Yes        | Yes       |

## Frameworks

| Name                                                     | Description                                                                    |
|----------------------------------------------------------|--------------------------------------------------------------------------------|
| [Mbed](../../frameworks/mbed.md#framework-mbed)          | Arm Mbed OS is a platform operating system designed for the internet of things |
| [PULP OS](../../frameworks/pulp-os.md#framework-pulp-os) | SDK for Greenwaves Technologies’ GAP8 IoT Application Processor                |
