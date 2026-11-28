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

<a id="board-atmelsam-current-ranger"></a>

# LowPowerLab CurrentRanger

> ##### Contents
> 
> * [LowPowerLab CurrentRanger](#lowpowerlab-currentranger)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam): Atmel | SMART offers Flash- based ARM products based on the ARM Cortex-M0+, Cortex-M3 and Cortex-M4 architectures, ranging from 8KB to 2MB of Flash including a rich peripheral and feature mix.

| **Microcontroller**   | SAMD21G18A                                                                                                             |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 48MHz                                                                                                                  |
| **Flash**             | 256KB                                                                                                                  |
| **RAM**               | 32KB                                                                                                                   |
| **Vendor**            | [LowPowerLab](https://lowpowerlab.com/shop/product/152?search=CurrentRanger&utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `current_ranger` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:current_ranger]
platform = atmelsam
board = current_ranger
```

You can override default LowPowerLab CurrentRanger settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [current_ranger.json](https://github.com/platformio/platform-atmelsam/blob/master/boards/current_ranger.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:current_ranger]
platform = atmelsam
board = current_ranger

; change microcontroller
board_build.mcu = samd21g18a

; change MCU frequency
board_build.f_cpu = 48000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support LowPowerLab CurrentRanger board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
