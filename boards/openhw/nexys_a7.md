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

<a id="board-openhw-nexys-a7"></a>

# Digilent Nexys A7

> ##### Contents
> 
> * [Digilent Nexys A7](#digilent-nexys-a7)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [OpenHW Group](../../platforms/openhw.md#platform-openhw): OpenHW Group is a not-for-profit, global organization that provides an infrastructure for hosting high quality open-source HW developments in line with industry best practices. The OpenHW CV32E40P RISC-V core is the first open-source core for high-volume chips verified with the state-of-the-art process required for high-integrity, commercial SoCs.

| **Microcontroller**   |                                                                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 320MHz                                                                                                                              |
| **Flash**             | 16MB                                                                                                                                |
| **RAM**               | 1.16MB                                                                                                                              |
| **Vendor**            | [Digilent](https://reference.digilentinc.com/reference/programmable-logic/nexys-a7/start?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `nexys_a7` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:nexys_a7]
platform = openhw
board = nexys_a7
```

You can override default Digilent Nexys A7 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [nexys_a7.json](https://github.com/platformio/platform-openhw/blob/master/boards/nexys_a7.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:nexys_a7]
platform = openhw
board = nexys_a7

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

Digilent Nexys A7 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                                              | On-board   | Default   |
|---------------------------------------------------------------------------------------------------------------|------------|-----------|
| [JTAG-HS1](../../plus/debug-tools/digilent-hs1.md#debugging-tool-digilent-hs1)                                | Yes        | Yes       |
| [JTAG-HS2](../../plus/debug-tools/digilent-hs2.md#debugging-tool-digilent-hs2)                                |            |           |
| [Olimex ARM-USB-OCD](../../plus/debug-tools/olimex-arm-usb-ocd.md#debugging-tool-olimex-arm-usb-ocd)          |            |           |
| [Olimex ARM-USB-OCD-H](../../plus/debug-tools/olimex-arm-usb-ocd-h.md#debugging-tool-olimex-arm-usb-ocd-h)    |            |           |
| [Olimex ARM-USB-TINY-H](../../plus/debug-tools/olimex-arm-usb-tiny-h.md#debugging-tool-olimex-arm-usb-tiny-h) |            |           |
| [Olimex ARM-USB-TINY](../../plus/debug-tools/olimex-jtag-tiny.md#debugging-tool-olimex-jtag-tiny)             |            |           |
| [OVPsim](../../plus/debug-tools/ovpsim.md#debugging-tool-ovpsim)                                              | Yes        |           |
| [Renode](../../plus/debug-tools/renode.md#debugging-tool-renode)                                              | Yes        |           |

## Frameworks

| Name                                                                                | Description                                                    |
|-------------------------------------------------------------------------------------|----------------------------------------------------------------|
| [PULP Runtime Environment](../../frameworks/pulp-runtime.md#framework-pulp-runtime) | Runtime Environment for Parallel Ultra Low Power platform      |
| [PULP SDK](../../frameworks/pulp-sdk.md#framework-pulp-sdk)                         | Software Development Kit for Parallel Ultra Low Power platform |
