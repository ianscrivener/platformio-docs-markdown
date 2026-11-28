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

<a id="board-freescalekinetis-frdm-kw24d"></a>

# Freescale Kinetis FRDM-KW24D512

> ##### Contents
> 
> * [Freescale Kinetis FRDM-KW24D512](#freescale-kinetis-frdm-kw24d512)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Freescale Kinetis](../../platforms/freescalekinetis.md#platform-freescalekinetis): Freescale Kinetis Microcontrollers is family of multiple hardware- and software-compatible ARM Cortex-M0+, Cortex-M4 and Cortex-M7-based MCU series. Kinetis MCUs offer exceptional low-power performance, scalability and feature integration.

| **Microcontroller**   | MKW24D512                                                                                                                                                                                                                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 50MHz                                                                                                                                                                                                                                                                     |
| **Flash**             | 512KB                                                                                                                                                                                                                                                                     |
| **RAM**               | 64KB                                                                                                                                                                                                                                                                      |
| **Vendor**            | [Freescale](https://www.nxp.com/products/processors-and-microcontrollers/arm-based-processors-and-mcus/kinetis-cortex-m-mcus/w-serieswireless-conn.m0-plus-m4/freedom-development-platform-for-kinetis-kw2x-mcus:FRDM-KW24D512?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `frdm_kw24d` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:frdm_kw24d]
platform = freescalekinetis
board = frdm_kw24d
```

You can override default Freescale Kinetis FRDM-KW24D512 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [frdm_kw24d.json](https://github.com/platformio/platform-freescalekinetis/blob/master/boards/frdm_kw24d.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:frdm_kw24d]
platform = freescalekinetis
board = frdm_kw24d

; change microcontroller
board_build.mcu = mkw24d512

; change MCU frequency
board_build.f_cpu = 50000000L
```

## Uploading

Freescale Kinetis FRDM-KW24D512 supports the following uploading protocols:

* `jlink`
* `mbed`

Default protocol is `mbed`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:frdm_kw24d]
platform = freescalekinetis
board = frdm_kw24d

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

Freescale Kinetis FRDM-KW24D512 does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                               | On-board   | Default   |
|----------------------------------------------------------------|------------|-----------|
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink) |            | Yes       |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
