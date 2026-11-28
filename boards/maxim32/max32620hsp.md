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

<a id="board-maxim32-max32620hsp"></a>

# Maxim Health Sensor Platform

> ##### Contents
> 
> * [Maxim Health Sensor Platform](#maxim-health-sensor-platform)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Maxim 32](../../platforms/maxim32.md#platform-maxim32): Maxim’s microcontrollers provide low-power, efficient, and secure solutions for challenging embedded applications. Maxim’s processors embed cutting-edge technologies to secure data and intellectual property, proven analog circuitry for real-world applications, and battery-conserving low power operation.

| **Microcontroller**   | MAX32620                                                                                             |
|-----------------------|------------------------------------------------------------------------------------------------------|
| **Frequency**         | 96MHz                                                                                                |
| **Flash**             | 2MB                                                                                                  |
| **RAM**               | 256KB                                                                                                |
| **Vendor**            | [Maxim](https://developer.mbed.org/platforms/MAX32620HSP/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `max32620hsp` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:max32620hsp]
platform = maxim32
board = max32620hsp
```

You can override default Maxim Health Sensor Platform settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [max32620hsp.json](https://github.com/platformio/platform-maxim32/blob/master/boards/max32620hsp.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:max32620hsp]
platform = maxim32
board = max32620hsp

; change microcontroller
board_build.mcu = max32620

; change MCU frequency
board_build.f_cpu = 96000000L
```

## Uploading

Maxim Health Sensor Platform supports the following uploading protocols:

* `jlink`
* `mbed`

Default protocol is `mbed`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:max32620hsp]
platform = maxim32
board = max32620hsp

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

Maxim Health Sensor Platform does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                               | On-board   | Default   |
|----------------------------------------------------------------|------------|-----------|
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink) |            | Yes       |

## Frameworks

| Name                                            | Description                                                                    |
|-------------------------------------------------|--------------------------------------------------------------------------------|
| [Mbed](../../frameworks/mbed.md#framework-mbed) | Arm Mbed OS is a platform operating system designed for the internet of things |
