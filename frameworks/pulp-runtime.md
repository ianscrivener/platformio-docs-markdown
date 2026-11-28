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

<a id="framework-pulp-runtime"></a>

# PULP Runtime Environment

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `pulp-runtime`

Runtime Environment for Parallel Ultra Low Power platform

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Boards](#boards)

## Platforms

| Name                                                   | Description                                                                                                                                                                                                                                                                                                                                                   |
|--------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [OpenHW Group](../platforms/openhw.md#platform-openhw) | OpenHW Group is a not-for-profit, global organization that provides an infrastructure for hosting high quality open-source HW developments in line with industry best practices. The OpenHW CV32E40P RISC-V core is the first open-source core for high-volume chips verified with the state-of-the-art process required for high-integrity, commercial SoCs. |

## Examples

* [PULP Runtime Environment for OpenHW Group](https://github.com/platformio/platform-openhw/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                    | Platform                                               | MCU   | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------|--------------------------------------------------------|-------|-------------|---------|--------|
| [Digilent Nexys A7](../boards/openhw/nexys_a7.md#board-openhw-nexys-a7) | [OpenHW Group](../platforms/openhw.md#platform-openhw) |       | 320MHz      | 16MB    | 1.16MB |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Digilent

| Name                                                                    | Platform                                               | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------|--------------------------------------------------------|----------|-------|-------------|---------|--------|
| [Digilent Nexys A7](../boards/openhw/nexys_a7.md#board-openhw-nexys-a7) | [OpenHW Group](../platforms/openhw.md#platform-openhw) | On-board |       | 320MHz      | 16MB    | 1.16MB |
