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

<a id="board-nxpimxrt-mimxrt1050-evk"></a>

# NXP i.MX RT1050 Evaluation Kit

> ##### Contents
> 
> * [NXP i.MX RT1050 Evaluation Kit](#nxp-i-mx-rt1050-evaluation-kit)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [NXP i.MX RT](../../platforms/nxpimxrt.md#platform-nxpimxrt): The i.MX RT series of crossover processors features the Arm Cortex-M core, real-time functionality and MCU usability at a cost-effective price.

| **Microcontroller**   | MIMXRT1052DVL6B                                                                                                                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 600MHz                                                                                                                                                                          |
| **Flash**             | 8MB                                                                                                                                                                             |
| **RAM**               | 32MB                                                                                                                                                                            |
| **Vendor**            | [NXP](https://www.nxp.com/design/development-boards/i.mx-evaluation-and-development-boards/i.mx-rt1050-evaluation-kit:MIMXRT1050-EVK?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `mimxrt1050_evk` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:mimxrt1050_evk]
platform = nxpimxrt
board = mimxrt1050_evk
```

You can override default NXP i.MX RT1050 Evaluation Kit settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [mimxrt1050_evk.json](https://github.com/platformio/platform-nxpimxrt/blob/master/boards/mimxrt1050_evk.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:mimxrt1050_evk]
platform = nxpimxrt
board = mimxrt1050_evk

; change microcontroller
board_build.mcu = mimxrt1052dvl6b

; change MCU frequency
board_build.f_cpu = 600000000L
```

## Uploading

NXP i.MX RT1050 Evaluation Kit supports the following uploading protocols:

* `blackmagic`
* `jlink`
* `mbed`

Default protocol is `mbed`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:mimxrt1050_evk]
platform = nxpimxrt
board = mimxrt1050_evk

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

NXP i.MX RT1050 Evaluation Kit has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      | Yes        | Yes       |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Mbed](../../frameworks/mbed.md#framework-mbed)       | Arm Mbed OS is a platform operating system designed for the internet of things                   |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
