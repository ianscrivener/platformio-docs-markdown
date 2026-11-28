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

<a id="board-aceinna-imu-openrtk330l"></a>

# Aceinna OpenRTK330L

> ##### Contents
> 
> * [Aceinna OpenRTK330L](#aceinna-openrtk330l)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)

## Hardware

Platform [Aceinna IMU](../../platforms/aceinna_imu.md#platform-aceinna-imu): Open-source, embedded development platform for Aceinna IMU hardware. Run custom algorithms and navigation code on Aceinna IMU/INS hardware.

| **Microcontroller**   | STM32F469IG                                                                                    |
|-----------------------|------------------------------------------------------------------------------------------------|
| **Frequency**         | 180MHz                                                                                         |
| **Flash**             | 1MB                                                                                            |
| **RAM**               | 384KB                                                                                          |
| **Vendor**            | [Aceinna](https://www.aceinna.com/inertial-systems/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `OpenRTK330L` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:OpenRTK330L]
platform = aceinna_imu
board = OpenRTK330L
```

You can override default Aceinna OpenRTK330L settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [OpenRTK330L.json](https://github.com/aceinna/platform-aceinna_imu/blob/master/boards/OpenRTK330L.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:OpenRTK330L]
platform = aceinna_imu
board = OpenRTK330L

; change microcontroller
board_build.mcu = stm32f469IG

; change MCU frequency
board_build.f_cpu = 180000000L
```

## Uploading

Aceinna OpenRTK330L supports the following uploading protocols:

* `blackmagic`
* `jlink`
* `stlink`

Default protocol is `stlink`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:OpenRTK330L]
platform = aceinna_imu
board = OpenRTK330L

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

Aceinna OpenRTK330L does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      |            |           |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)                   |            | Yes       |
