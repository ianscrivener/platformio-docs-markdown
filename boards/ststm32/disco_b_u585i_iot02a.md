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

<a id="board-ststm32-disco-b-u585i-iot02a"></a>

# ST B-U585I-IOT02A Discovery

> ##### Contents
> 
> * [ST B-U585I-IOT02A Discovery](#st-b-u585i-iot02a-discovery)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [ST STM32](../../platforms/ststm32.md#platform-ststm32): The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development.

| **Microcontroller**   | STM32U585AII6Q                                                                                             |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 160MHz                                                                                                     |
| **Flash**             | 2MB                                                                                                        |
| **RAM**               | 256KB                                                                                                      |
| **Vendor**            | [ST](https://www.st.com/en/evaluation-tools/b-u585i-iot02a.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `disco_b_u585i_iot02a` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:disco_b_u585i_iot02a]
platform = ststm32
board = disco_b_u585i_iot02a
```

You can override default ST B-U585I-IOT02A Discovery settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [disco_b_u585i_iot02a.json](https://github.com/platformio/platform-ststm32/blob/master/boards/disco_b_u585i_iot02a.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:disco_b_u585i_iot02a]
platform = ststm32
board = disco_b_u585i_iot02a

; change microcontroller
board_build.mcu = stm32u585aii6q

; change MCU frequency
board_build.f_cpu = 160000000L
```

## Uploading

ST B-U585I-IOT02A Discovery supports the following uploading protocols:

* `blackmagic`
* `cmsis-dap`
* `jlink`
* `mbed`
* `stlink`

Default protocol is `stlink`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:disco_b_u585i_iot02a]
platform = ststm32
board = disco_b_u585i_iot02a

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

ST B-U585I-IOT02A Discovery has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap)           |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      |            |           |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)                   | Yes        | Yes       |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
