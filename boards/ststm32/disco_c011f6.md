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

<a id="board-ststm32-disco-c011f6"></a>

# ST STM32C0116-DK Discovery Kit

> ##### Contents
> 
> * [ST STM32C0116-DK Discovery Kit](#st-stm32c0116-dk-discovery-kit)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [ST STM32](../../platforms/ststm32.md#platform-ststm32): The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development.

| **Microcontroller**   | STM32C011F6U6                                                                                             |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| **Frequency**         | 48MHz                                                                                                     |
| **Flash**             | 32KB                                                                                                      |
| **RAM**               | 6KB                                                                                                       |
| **Vendor**            | [ST](https://www.st.com/en/evaluation-tools/stm32c0116-dk.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `disco_c011f6` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:disco_c011f6]
platform = ststm32
board = disco_c011f6
```

You can override default ST STM32C0116-DK Discovery Kit settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [disco_c011f6.json](https://github.com/platformio/platform-ststm32/blob/master/boards/disco_c011f6.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:disco_c011f6]
platform = ststm32
board = disco_c011f6

; change microcontroller
board_build.mcu = stm32c011f6u6

; change MCU frequency
board_build.f_cpu = 48000000L
```

## Uploading

ST STM32C0116-DK Discovery Kit supports the following uploading protocols:

* `cmsis-dap`
* `jlink`
* `stlink`

Default protocol is `stlink`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:disco_c011f6]
platform = ststm32
board = disco_c011f6

upload_protocol = stlink
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

ST STM32C0116-DK Discovery Kit has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                          | On-board   | Default   |
|---------------------------------------------------------------------------|------------|-----------|
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap) |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)            |            |           |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)         | Yes        | Yes       |

## Frameworks

| Name                                                           | Description                                                                                                                                                                                                                                                                                                 |
|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)       | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences.                                                                            |
| [STM32Cube](../../frameworks/stm32cube.md#framework-stm32cube) | STM32Cube embedded software libraries, including: The HAL hardware abstraction layer, enabling portability between different STM32 devices via standardized API calls; The Low-Layer (LL) APIs, a light-weight, optimized, expert oriented set of APIs designed for both performance and runtime efficiency |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)          | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                                                                                            |
