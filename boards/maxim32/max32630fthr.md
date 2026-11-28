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

<a id="board-maxim32-max32630fthr"></a>

# Maxim MAX32630FTHR Application Platform

> ##### Contents
> 
> * [Maxim MAX32630FTHR Application Platform](#maxim-max32630fthr-application-platform)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Maxim 32](../../platforms/maxim32.md#platform-maxim32): Maxim’s microcontrollers provide low-power, efficient, and secure solutions for challenging embedded applications. Maxim’s processors embed cutting-edge technologies to secure data and intellectual property, proven analog circuitry for real-world applications, and battery-conserving low power operation.

| **Microcontroller**   | MAX32630                                                                                              |
|-----------------------|-------------------------------------------------------------------------------------------------------|
| **Frequency**         | 96MHz                                                                                                 |
| **Flash**             | 2MB                                                                                                   |
| **RAM**               | 512KB                                                                                                 |
| **Vendor**            | [Maxim](https://developer.mbed.org/platforms/MAX32630FTHR/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `max32630fthr` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:max32630fthr]
platform = maxim32
board = max32630fthr
```

You can override default Maxim MAX32630FTHR Application Platform settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [max32630fthr.json](https://github.com/platformio/platform-maxim32/blob/master/boards/max32630fthr.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:max32630fthr]
platform = maxim32
board = max32630fthr

; change microcontroller
board_build.mcu = max32630

; change MCU frequency
board_build.f_cpu = 96000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Maxim MAX32630FTHR Application Platform board.

## Frameworks

| Name                                            | Description                                                                    |
|-------------------------------------------------|--------------------------------------------------------------------------------|
| [Mbed](../../frameworks/mbed.md#framework-mbed) | Arm Mbed OS is a platform operating system designed for the internet of things |
