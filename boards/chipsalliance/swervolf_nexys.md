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

<a id="board-chipsalliance-swervolf-nexys"></a>

# RVfpga: Digilent Nexys A7

> ##### Contents
> 
> * [RVfpga: Digilent Nexys A7](#rvfpga-digilent-nexys-a7)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [CHIPS Alliance](../../platforms/chipsalliance.md#platform-chipsalliance): The CHIPS Alliance develops high-quality, open source hardware designs relevant to silicon devices and FPGAs.

| **Microcontroller**   |                                                                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 320MHz                                                                                                                              |
| **Flash**             | 16MB                                                                                                                                |
| **RAM**               | 1.16MB                                                                                                                              |
| **Vendor**            | [Digilent](https://reference.digilentinc.com/reference/programmable-logic/nexys-a7/start?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `swervolf_nexys` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:swervolf_nexys]
platform = chipsalliance
board = swervolf_nexys
```

You can override default RVfpga: Digilent Nexys A7 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [swervolf_nexys.json](https://github.com/platformio/platform-chipsalliance/blob/master/boards/swervolf_nexys.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:swervolf_nexys]
platform = chipsalliance
board = swervolf_nexys

; change microcontroller
board_build.mcu =

; change MCU frequency
board_build.f_cpu = 320000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

RVfpga: Digilent Nexys A7 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                                              | On-board   | Default   |
|---------------------------------------------------------------------------------------------------------------|------------|-----------|
| [JTAG-HS1](../../plus/debug-tools/digilent-hs1.md#debugging-tool-digilent-hs1)                                | Yes        | Yes       |
| [Olimex ARM-USB-OCD](../../plus/debug-tools/olimex-arm-usb-ocd.md#debugging-tool-olimex-arm-usb-ocd)          |            |           |
| [Olimex ARM-USB-OCD-H](../../plus/debug-tools/olimex-arm-usb-ocd-h.md#debugging-tool-olimex-arm-usb-ocd-h)    |            |           |
| [Olimex ARM-USB-TINY-H](../../plus/debug-tools/olimex-arm-usb-tiny-h.md#debugging-tool-olimex-arm-usb-tiny-h) |            |           |
| [Olimex ARM-USB-TINY](../../plus/debug-tools/olimex-jtag-tiny.md#debugging-tool-olimex-jtag-tiny)             |            |           |
| [Verilator](../../plus/debug-tools/verilator.md#debugging-tool-verilator)                                     |            |           |
| [Whisper](../../plus/debug-tools/whisper.md#debugging-tool-whisper)                                           |            |           |

## Frameworks

| Name                                                                   | Description                                                                                                                                               |
|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)            | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms.                                |
| [WD-Firmware](../../frameworks/wd-riscv-sdk.md#framework-wd-riscv-sdk) | The WD Firmware package contains Firmware applications and Processor Support Package (PSP) for various cores, alongside demos which support all features. |
