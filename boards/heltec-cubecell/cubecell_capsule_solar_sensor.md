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

<a id="board-heltec-cubecell-cubecell-capsule-solar-sensor"></a>

# Heltec CubeCell Capsule Solar Sensor (HTCC-AC02)

> ##### Contents
> 
> * [Heltec CubeCell Capsule Solar Sensor (HTCC-AC02)](#heltec-cubecell-capsule-solar-sensor-htcc-ac02)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Heltec CubeCell](../../platforms/heltec-cubecell.md#platform-heltec-cubecell): Heltec CubeCell is an easy-to-use LoRa Node series brand based on a highly integrated and ultra low power SoC and the LoRa SX1262 transceiver.

| **Microcontroller**   | ASR6051                                                                                   |
|-----------------------|-------------------------------------------------------------------------------------------|
| **Frequency**         | 48MHz                                                                                     |
| **Flash**             | 128KB                                                                                     |
| **RAM**               | 16KB                                                                                      |
| **Vendor**            | [Heltec](https://heltec.org/project/htcc-ac02/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `cubecell_capsule_solar_sensor` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:cubecell_capsule_solar_sensor]
platform = heltec-cubecell
board = cubecell_capsule_solar_sensor
```

You can override default Heltec CubeCell Capsule Solar Sensor (HTCC-AC02) settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [cubecell_capsule_solar_sensor.json](https://github.com/HelTecAutomation/platform-heltec-cubecell/blob/master/boards/cubecell_capsule_solar_sensor.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:cubecell_capsule_solar_sensor]
platform = heltec-cubecell
board = cubecell_capsule_solar_sensor

; change microcontroller
board_build.mcu = asr6051

; change MCU frequency
board_build.f_cpu = 48000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Heltec CubeCell Capsule Solar Sensor (HTCC-AC02) board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
