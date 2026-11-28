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

<a id="board-intel-arc32-genuino101"></a>

# Arduino/Genuino 101

> ##### Contents
> 
> * [Arduino/Genuino 101](#arduino-genuino-101)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Intel ARC32](../../platforms/intel_arc32.md#platform-intel-arc32): ARC embedded processors are a family of 32-bit CPUs that are widely used in SoC devices for storage, home, mobile, automotive, and Internet of Things applications.

| **Microcontroller**   | ARCV2EM                                                                                           |
|-----------------------|---------------------------------------------------------------------------------------------------|
| **Frequency**         | 32MHz                                                                                             |
| **Flash**             | 152KB                                                                                             |
| **RAM**               | 80KB                                                                                              |
| **Vendor**            | [Intel](https://www.arduino.cc/en/Main/ArduinoBoard101?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `genuino101` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:genuino101]
platform = intel_arc32
board = genuino101
```

You can override default Arduino/Genuino 101 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [genuino101.json](https://github.com/platformio/platform-intel_arc32/blob/master/boards/genuino101.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:genuino101]
platform = intel_arc32
board = genuino101

; change microcontroller
board_build.mcu = ARCv2EM

; change MCU frequency
board_build.f_cpu = 32000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Arduino/Genuino 101 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
