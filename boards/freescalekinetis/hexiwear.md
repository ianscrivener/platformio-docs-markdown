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

<a id="board-freescalekinetis-hexiwear"></a>

# Hexiwear

> ##### Contents
> 
> * [Hexiwear](#hexiwear)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Freescale Kinetis](../../platforms/freescalekinetis.md#platform-freescalekinetis): Freescale Kinetis Microcontrollers is family of multiple hardware- and software-compatible ARM Cortex-M0+, Cortex-M4 and Cortex-M7-based MCU series. Kinetis MCUs offer exceptional low-power performance, scalability and feature integration.

| **Microcontroller**   | MK64FN1M0VDC12                                                                                               |
|-----------------------|--------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 120MHz                                                                                                       |
| **Flash**             | 1MB                                                                                                          |
| **RAM**               | 256KB                                                                                                        |
| **Vendor**            | [MikroElektronika](https://developer.mbed.org/platforms/Hexiwear/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `hexiwear` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:hexiwear]
platform = freescalekinetis
board = hexiwear
```

You can override default Hexiwear settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [hexiwear.json](https://github.com/platformio/platform-freescalekinetis/blob/master/boards/hexiwear.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:hexiwear]
platform = freescalekinetis
board = hexiwear

; change microcontroller
board_build.mcu = mk64fn1m0vdc12

; change MCU frequency
board_build.f_cpu = 120000000L
```

## Uploading

Hexiwear supports the following uploading protocols:

* `cmsis-dap`
* `jlink`
* `mbed`

Default protocol is `mbed`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:hexiwear]
platform = freescalekinetis
board = hexiwear

upload_protocol = mbed
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

Hexiwear does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                          | On-board   | Default   |
|---------------------------------------------------------------------------|------------|-----------|
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap) |            | Yes       |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)            |            |           |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Mbed](../../frameworks/mbed.md#framework-mbed)       | Arm Mbed OS is a platform operating system designed for the internet of things                   |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
