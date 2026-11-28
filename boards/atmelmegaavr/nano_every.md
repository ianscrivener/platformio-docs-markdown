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

<a id="board-atmelmegaavr-nano-every"></a>

# Arduino Nano Every

> ##### Contents
> 
> * [Arduino Nano Every](#arduino-nano-every)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel megaAVR](../../platforms/atmelmegaavr.md#platform-atmelmegaavr): 8-bit MCUs Built for Real-time Control with Core Independent Peripherals combining intelligent hardware peripherals along with the low-power capability of an AVR core, megaAVR microcontrollers (MCUs) broaden the effectiveness of your real-time control systems.

| **Microcontroller**   | ATMEGA4809                                                                                     |
|-----------------------|------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                          |
| **Flash**             | 47.50KB                                                                                        |
| **RAM**               | 6KB                                                                                            |
| **Vendor**            | [Arduino](https://www.arduino.cc/en/Guide/NANOEvery?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `nano_every` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:nano_every]
platform = atmelmegaavr
board = nano_every
```

You can override default Arduino Nano Every settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [nano_every.json](https://github.com/platformio/platform-atmelmegaavr/blob/master/boards/nano_every.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:nano_every]
platform = atmelmegaavr
board = nano_every

; change microcontroller
board_build.mcu = atmega4809

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Arduino Nano Every board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
