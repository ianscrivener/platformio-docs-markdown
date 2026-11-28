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

<a id="framework-wd-riscv-sdk"></a>

# WD-Firmware

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `wd-riscv-sdk`

The WD Firmware package contains Firmware applications and Processor Support Package (PSP) for various cores, alongside demos which support all features.

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Boards](#boards)

## Platforms

| Name                                                                   | Description                                                                                                   |
|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [CHIPS Alliance](../platforms/chipsalliance.md#platform-chipsalliance) | The CHIPS Alliance develops high-quality, open source hardware designs relevant to silicon devices and FPGAs. |

## Examples

* [WD-Firmware for CHIPS Alliance](https://github.com/platformio/platform-chipsalliance/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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
| [RVfpga: Digilent Nexys A7](../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) | [CHIPS Alliance](../platforms/chipsalliance.md#platform-chipsalliance) |       | 320MHz      | 16MB    | 1.16MB |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Digilent

| Name                                                                                                      | Platform                                                               | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [RVfpga: Digilent Nexys A7](../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) | [CHIPS Alliance](../platforms/chipsalliance.md#platform-chipsalliance) | On-board |       | 320MHz      | 16MB    | 1.16MB |
