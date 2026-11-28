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

<a id="debugging-tool-verilator"></a>

# Verilator

[![image](_static/images/debug_probes/verilator.png)](https://www.veripool.org/wiki/verilator/?utm_source=platformio&utm_medium=docs)

Verilator is a free and open-source software tool which converts Verilog to a cycle-accurate behavioral model in C++ or SystemC.
Official reference can be found [here](https://www.veripool.org/wiki/verilator/?utm_source=platformio&utm_medium=docs).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Platforms](#platforms)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Configuration

You can configure debugging tool using [debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in
[“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = verilator
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)

<!-- begin_platforms -->

## Platforms

| Name                                                                      | Description                                                                                                   |
|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [CHIPS Alliance](../../platforms/chipsalliance.md#platform-chipsalliance) | The CHIPS Alliance develops high-quality, open source hardware designs relevant to silicon devices and FPGAs. |

## Frameworks

| Name                                                                   | Description                                                                                                                                               |
|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)            | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms.                                |
| [WD-Firmware](../../frameworks/wd-riscv-sdk.md#framework-wd-riscv-sdk) | The WD Firmware package contains Firmware applications and Processor Support Package (PSP) for various cores, alongside demos which support all features. |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                         | Platform                                                                  | Debug    | MCU   | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [RVfpga: Digilent Nexys A7](../../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) | [CHIPS Alliance](../../platforms/chipsalliance.md#platform-chipsalliance) | On-board |       | 320MHz      | 16MB    | 1.16MB |
