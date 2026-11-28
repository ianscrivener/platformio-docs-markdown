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

<a id="board-sifive-hifive-unleashed"></a>

# HiFive Unleashed

> ##### Contents
> 
> * [HiFive Unleashed](#hifive-unleashed)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [SiFive](../../platforms/sifive.md#platform-sifive): SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before.

| **Microcontroller**   | FU540                                                                                              |
|-----------------------|----------------------------------------------------------------------------------------------------|
| **Frequency**         | 1500MHz                                                                                            |
| **Flash**             | 32MB                                                                                               |
| **RAM**               | 8GB                                                                                                |
| **Vendor**            | [SiFive](https://www.sifive.com/boards/hifive-unleashed?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `hifive-unleashed` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:hifive-unleashed]
platform = sifive
board = hifive-unleashed
```

You can override default HiFive Unleashed settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [hifive-unleashed.json](https://github.com/platformio/platform-sifive/blob/master/boards/hifive-unleashed.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:hifive-unleashed]
platform = sifive
board = hifive-unleashed

; change microcontroller
board_build.mcu = fu540

; change MCU frequency
board_build.f_cpu = 1500000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

HiFive Unleashed has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                 | On-board   | Default   |
|------------------------------------------------------------------|------------|-----------|
| [FTDI Chip](../../plus/debug-tools/ftdi.md#debugging-tool-ftdi)  | Yes        | Yes       |
| [QEMU](../../plus/debug-tools/qemu.md#debugging-tool-qemu)       | Yes        |           |
| [Renode](../../plus/debug-tools/renode.md#debugging-tool-renode) | Yes        |           |

## Frameworks

| Name                                                                       | Description                                                                                                                |
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| [Freedom E SDK](../../frameworks/freedom-e-sdk.md#framework-freedom-e-sdk) | Open Source Software for Developing on the SiFive Freedom E Platform                                                       |
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)                | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms. |
