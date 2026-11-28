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

<a id="board-ststm32-elektor-f072cb"></a>

# Elektor LoRa Node Core F072C8 (128 kB)

> ##### Contents
> 
> * [Elektor LoRa Node Core F072C8 (128 kB)](#elektor-lora-node-core-f072c8-128-kb)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [ST STM32](../../platforms/ststm32.md#platform-ststm32): The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development.

| **Microcontroller**   | STM32F072C8T6                                                                                                                |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 48MHz                                                                                                                        |
| **Flash**             | 128KB                                                                                                                        |
| **RAM**               | 16KB                                                                                                                         |
| **Vendor**            | [Elektor](https://www.elektormagazine.com/labs/lorawan-node-experimental-platform?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `elektor_f072cb` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:elektor_f072cb]
platform = ststm32
board = elektor_f072cb
```

You can override default Elektor LoRa Node Core F072C8 (128 kB) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [elektor_f072cb.json](https://github.com/platformio/platform-ststm32/blob/master/boards/elektor_f072cb.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:elektor_f072cb]
platform = ststm32
board = elektor_f072cb

; change microcontroller
board_build.mcu = stm32f072c8t6

; change MCU frequency
board_build.f_cpu = 48000000L
```

## Uploading

Elektor LoRa Node Core F072C8 (128 kB) supports the following uploading protocols:

* `blackmagic`
* `cmsis-dap`
* `dfu`
* `jlink`
* `serial`
* `stlink`

Default protocol is `serial`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:elektor_f072cb]
platform = ststm32
board = elektor_f072cb

upload_protocol = serial
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

Elektor LoRa Node Core F072C8 (128 kB) does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            | Yes       |
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap)           |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      |            |           |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)                   |            |           |

## Frameworks

| Name                                                              | Description                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)          | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences.                                                                            |
| [CMSIS](../../frameworks/cmsis.md#framework-cmsis)                | Vendor-independent hardware abstraction layer for the Cortex-M processor series                                                                                                                                                                                                                             |
| [LibOpenCM3](../../frameworks/libopencm3.md#framework-libopencm3) | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers.                                                                                                                                                                                            |
| [STM32Cube](../../frameworks/stm32cube.md#framework-stm32cube)    | STM32Cube embedded software libraries, including: The HAL hardware abstraction layer, enabling portability between different STM32 devices via standardized API calls; The Low-Layer (LL) APIs, a light-weight, optimized, expert oriented set of APIs designed for both performance and runtime efficiency |
