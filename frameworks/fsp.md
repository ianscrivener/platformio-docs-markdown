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

<a id="framework-fsp"></a>

# Renesas Flexible Software Package

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `fsp`

The Renesas Flexible Software Package (FSP) is an enhanced software package designed to provide easy-to-use, scalable, high-quality software for embedded system designs using Renesas RA family of Arm Microcontrollers.

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Boards](#boards)

## Platforms

| Name                                                         | Description                                                                                                                                                                                                                                                                |
|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | Renesas Advanced (RA) 32-bit microcontrollers with the Arm Cortex-M33, -M23 and -M4 processor cores deliver key advantages compared to competitive Arm Cortex-M MCUs by providing stronger embedded security, superior CoreMark performance and ultra-low power operation. |

## Examples

* [Renesas Flexible Software Package for Renesas RA](https://github.com/platformio/platform-renesas-ra/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [On-Board Debug Tools](#on-board-debug-tools)
>   * [External Debug Tools](#external-debug-tools)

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

| Name                                                                                    | Platform                                                     | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|--------------------------------------------------------------|-------|-------------|---------|-------|
| [Arduino Uno R4 WiFi](../boards/renesas-ra/uno_r4_wifi.md#board-renesas-ra-uno-r4-wifi) | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | RA4M1 | 48MHz       | 256KB   | 32KB  |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                          | Platform                                                     | MCU           | Frequency   | Flash   | RAM      |
|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------|---------------|-------------|---------|----------|
| [Arduino Nano R4](../boards/renesas-ra/nano_r4.md#board-renesas-ra-nano-r4)                   | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | RA4M1         | 48MHz       | 256KB   | 32KB     |
| [Arduino Portenta C33](../boards/renesas-ra/portenta_c33.md#board-renesas-ra-portenta-c33)    | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | R7FA6M5BH2CBG | 200MHz      | 2MB     | 511.35KB |
| [Arduino Uno R4 Minima](../boards/renesas-ra/uno_r4_minima.md#board-renesas-ra-uno-r4-minima) | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | RA4M1         | 48MHz       | 256KB   | 32KB     |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Arduino

| Name                                                                                          | Platform                                                     | Debug    | MCU           | Frequency   | Flash   | RAM      |
|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------|----------|---------------|-------------|---------|----------|
| [Arduino Nano R4](../boards/renesas-ra/nano_r4.md#board-renesas-ra-nano-r4)                   | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | External | RA4M1         | 48MHz       | 256KB   | 32KB     |
| [Arduino Portenta C33](../boards/renesas-ra/portenta_c33.md#board-renesas-ra-portenta-c33)    | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | External | R7FA6M5BH2CBG | 200MHz      | 2MB     | 511.35KB |
| [Arduino Uno R4 Minima](../boards/renesas-ra/uno_r4_minima.md#board-renesas-ra-uno-r4-minima) | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | External | RA4M1         | 48MHz       | 256KB   | 32KB     |
| [Arduino Uno R4 WiFi](../boards/renesas-ra/uno_r4_wifi.md#board-renesas-ra-uno-r4-wifi)       | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra) | On-board | RA4M1         | 48MHz       | 256KB   | 32KB     |
