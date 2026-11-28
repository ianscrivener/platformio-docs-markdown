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

<a id="board-atmelmegaavr-attiny3217"></a>

# ATtiny3217

> ##### Contents
> 
> * [ATtiny3217](#attiny3217)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel megaAVR](../../platforms/atmelmegaavr.md#platform-atmelmegaavr): 8-bit MCUs Built for Real-time Control with Core Independent Peripherals combining intelligent hardware peripherals along with the low-power capability of an AVR core, megaAVR microcontrollers (MCUs) broaden the effectiveness of your real-time control systems.

| **Microcontroller**   | ATTINY3217                                                                                                 |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                      |
| **Flash**             | 32KB                                                                                                       |
| **RAM**               | 2KB                                                                                                        |
| **Vendor**            | [Microchip](https://www.microchip.com/wwwproducts/en/ATTINY3217?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `ATtiny3217` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:ATtiny3217]
platform = atmelmegaavr
board = ATtiny3217
```

You can override default ATtiny3217 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [ATtiny3217.json](https://github.com/platformio/platform-atmelmegaavr/blob/master/boards/ATtiny3217.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:ATtiny3217]
platform = atmelmegaavr
board = ATtiny3217

; change microcontroller
board_build.mcu = attiny3217

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support ATtiny3217 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
