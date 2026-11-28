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

<a id="framework-shakti-sdk"></a>

# Shakti SDK

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `shakti-sdk`

A software development kit for developing applications on Shakti class of processors

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Boards](#boards)

## Platforms

| Name                                             | Description                                                                                                                                                                                                                                                                |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Shakti](../platforms/shakti.md#platform-shakti) | Shakti is an open-source initiative by the RISE group at IIT-Madras, which is not only building open source, production grade processors, but also associated components like interconnect fabrics, verification tools, storage controllers, peripheral IPs and SOC tools. |

## Examples

* [Shakti SDK for Shakti](https://github.com/platformio/platform-shakti/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                    | Platform                                         | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------|---------|-------------|---------|-------|
| [Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/artix7_35t.md#board-shakti-artix7-35t)          | [Shakti](../platforms/shakti.md#platform-shakti) | E-CLASS | 50MHz       | 0B      | 128KB |
| [Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/artix7_100t.md#board-shakti-artix7-100t) | [Shakti](../platforms/shakti.md#platform-shakti) | C-CLASS | 50MHz       | 0B      | 128MB |
| [Parashu on Artix-7 100T Arty FPGA Evaluation Kit](../boards/shakti/parashu.md#board-shakti-parashu)    | [Shakti](../platforms/shakti.md#platform-shakti) | E-CLASS | 50MHz       | 0B      | 128KB |
| [Pinaka on Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/pinaka.md#board-shakti-pinaka)        | [Shakti](../platforms/shakti.md#platform-shakti) | E-CLASS | 50MHz       | 0B      | 128KB |
| [Vajra on Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/vajra.md#board-shakti-vajra)    | [Shakti](../platforms/shakti.md#platform-shakti) | C-CLASS | 50MHz       | 0B      | 128MB |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Xilinx

| Name                                                                                                    | Platform                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|---------|-------------|---------|-------|
| [Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/artix7_35t.md#board-shakti-artix7-35t)          | [Shakti](../platforms/shakti.md#platform-shakti) | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/artix7_100t.md#board-shakti-artix7-100t) | [Shakti](../platforms/shakti.md#platform-shakti) | On-board | C-CLASS | 50MHz       | 0B      | 128MB |
| [Parashu on Artix-7 100T Arty FPGA Evaluation Kit](../boards/shakti/parashu.md#board-shakti-parashu)    | [Shakti](../platforms/shakti.md#platform-shakti) | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Pinaka on Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/pinaka.md#board-shakti-pinaka)        | [Shakti](../platforms/shakti.md#platform-shakti) | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Vajra on Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/vajra.md#board-shakti-vajra)    | [Shakti](../platforms/shakti.md#platform-shakti) | On-board | C-CLASS | 50MHz       | 0B      | 128MB |
