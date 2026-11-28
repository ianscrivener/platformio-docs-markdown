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

<a id="framework-freertos"></a>

# FreeRTOS

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `freertos`

FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms.

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Boards](#boards)

## Platforms

| Name                                                                   | Description                                                                                                                                                                           |
|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [CHIPS Alliance](../platforms/chipsalliance.md#platform-chipsalliance) | The CHIPS Alliance develops high-quality, open source hardware designs relevant to silicon devices and FPGAs.                                                                         |
| [SiFive](../platforms/sifive.md#platform-sifive)                       | SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before. |

## Examples

* [FreeRTOS for CHIPS Alliance](https://github.com/platformio/platform-chipsalliance/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [FreeRTOS for SiFive](https://github.com/platformio/platform-sifive/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [On-Board Debug Tools](#on-board-debug-tools)

### Tools & Debug Probes

Supported debugging tools are listed in “Debug” column. For more detailed
information, please scroll table by horizontal.
You can switch between debugging [Tools & Debug Probes](../plus/debugging.md#debugging-tools) using
[debug_tool](../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further instructions.

#### On-Board Debug Tools

Boards listed below have on-board debug probe and **ARE READY** for debugging!
You do not need to use/buy external debug probe.

| Name                                                                                                      | Platform                                                               | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|-------|-------------|---------|--------|
| [Arty FPGA Dev Kit](../boards/sifive/e310-arty.md#board-sifive-e310-arty)                                 | [SiFive](../platforms/sifive.md#platform-sifive)                       | FE310 | 450MHz      | 16MB    | 256MB  |
| [HiFive Unleashed](../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed)                    | [SiFive](../platforms/sifive.md#platform-sifive)                       | FU540 | 1500MHz     | 32MB    | 8GB    |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                                               | [SiFive](../platforms/sifive.md#platform-sifive)                       | FE310 | 320MHz      | 16MB    | 16KB   |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)                               | [SiFive](../platforms/sifive.md#platform-sifive)                       | FE310 | 320MHz      | 16MB    | 16KB   |
| [RVfpga: Digilent Nexys A7](../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) | [CHIPS Alliance](../platforms/chipsalliance.md#platform-chipsalliance) |       | 320MHz      | 16MB    | 1.16MB |
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)       | [SiFive](../platforms/sifive.md#platform-sifive)                       | FE310 | 320MHz      | 16MB    | 16KB   |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v) | [SiFive](../platforms/sifive.md#platform-sifive)                       | FE310 | 320MHz      | 16MB    | 16KB   |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Digilent

| Name                                                                                                      | Platform                                                               | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [RVfpga: Digilent Nexys A7](../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) | [CHIPS Alliance](../platforms/chipsalliance.md#platform-chipsalliance) | On-board |       | 320MHz      | 16MB    | 1.16MB |

### SiFive

| Name                                                                                   | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [HiFive Unleashed](../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FU540 | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                            | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)            | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### SparkFun

| Name                                                                                                      | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)       | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### Xilinx

| Name                                                                      | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [Arty FPGA Dev Kit](../boards/sifive/e310-arty.md#board-sifive-e310-arty) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 450MHz      | 16MB    | 256MB |
