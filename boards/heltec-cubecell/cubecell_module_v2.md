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

<a id="board-heltec-cubecell-cubecell-module-v2"></a>

# Heltec CubeCell-Module-V2 (HTCC-AM01-V2)

> ##### Contents
> 
> * [Heltec CubeCell-Module-V2 (HTCC-AM01-V2)](#heltec-cubecell-module-v2-htcc-am01-v2)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Heltec CubeCell](../../platforms/heltec-cubecell.md#platform-heltec-cubecell): Heltec CubeCell is an easy-to-use LoRa Node series brand based on a highly integrated and ultra low power SoC and the LoRa SX1262 transceiver.

| **Microcontroller**   | ASR6501                                                                                      |
|-----------------------|----------------------------------------------------------------------------------------------|
| **Frequency**         | 48MHz                                                                                        |
| **Flash**             | 128KB                                                                                        |
| **RAM**               | 16KB                                                                                         |
| **Vendor**            | [Heltec](https://heltec.org/project/htcc-am01-v2/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `cubecell_module_v2` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:cubecell_module_v2]
platform = heltec-cubecell
board = cubecell_module_v2
```

You can override default Heltec CubeCell-Module-V2 (HTCC-AM01-V2) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [cubecell_module_v2.json](https://github.com/HelTecAutomation/platform-heltec-cubecell/blob/master/boards/cubecell_module_v2.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:cubecell_module_v2]
platform = heltec-cubecell
board = cubecell_module_v2

; change microcontroller
board_build.mcu = asr6501

; change MCU frequency
board_build.f_cpu = 48000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Heltec CubeCell-Module-V2 (HTCC-AM01-V2) board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
