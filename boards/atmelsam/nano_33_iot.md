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

<a id="board-atmelsam-nano-33-iot"></a>

# NANO 33 IoT

> ##### Contents
> 
> * [NANO 33 IoT](#nano-33-iot)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam): Atmel | SMART offers Flash- based ARM products based on the ARM Cortex-M0+, Cortex-M3 and Cortex-M4 architectures, ranging from 8KB to 2MB of Flash including a rich peripheral and feature mix.

| **Microcontroller**   | SAMD21G18A                                                                                |
|-----------------------|-------------------------------------------------------------------------------------------|
| **Frequency**         | 48MHz                                                                                     |
| **Flash**             | 256KB                                                                                     |
| **RAM**               | 32KB                                                                                      |
| **Vendor**            | [Arduino](https://store.arduino.cc/nano-33-iot?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `nano_33_iot` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:nano_33_iot]
platform = atmelsam
board = nano_33_iot
```

You can override default NANO 33 IoT settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [nano_33_iot.json](https://github.com/platformio/platform-atmelsam/blob/master/boards/nano_33_iot.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:nano_33_iot]
platform = atmelsam
board = nano_33_iot

; change microcontroller
board_build.mcu = samd21g18a

; change MCU frequency
board_build.f_cpu = 48000000L
```

## Uploading

NANO 33 IoT supports the following uploading protocols:

* `atmel-ice`
* `blackmagic`
* `jlink`
* `sam-ba`

Default protocol is `sam-ba`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:nano_33_iot]
platform = atmelsam
board = nano_33_iot

upload_protocol = sam-ba
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

NANO 33 IoT does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Atmel-ICE](../../plus/debug-tools/atmel-ice.md#debugging-tool-atmel-ice)           |            | Yes       |
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      |            |           |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |
