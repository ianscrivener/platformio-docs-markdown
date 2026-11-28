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

<a id="debugging-tool-qemu"></a>

# QEMU

[![image](_static/images/debug_probes/qemu.png)](https://www.qemu.org/?utm_source=platformio&utm_medium=docs)

QEMU is a free and open-source emulator that performs hardware virtualization.
Official reference can be found [here](https://www.qemu.org/?utm_source=platformio&utm_medium=docs).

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
debug_tool = qemu
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)

<!-- begin_platforms -->

## Platforms

| Name                                                | Description                                                                                                                                                                           |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [SiFive](../../platforms/sifive.md#platform-sifive) | SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before. |

## Frameworks

| Name                                                                       | Description                                                                                                                |
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| [Freedom E SDK](../../frameworks/freedom-e-sdk.md#framework-freedom-e-sdk) | Open Source Software for Developing on the SiFive Freedom E Platform                                                       |
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)                | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms. |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)                      | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                           |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                      | Platform                                            | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|-----------------------------------------------------|----------|-------|-------------|---------|-------|
| [Arty FPGA Dev Kit](../../boards/sifive/e310-arty.md#board-sifive-e310-arty)              | [SiFive](../../platforms/sifive.md#platform-sifive) | On-board | FE310 | 450MHz      | 16MB    | 256MB |
| [HiFive Unleashed](../../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed) | [SiFive](../../platforms/sifive.md#platform-sifive) | On-board | FU540 | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../../boards/sifive/hifive1.md#board-sifive-hifive1)                            | [SiFive](../../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
