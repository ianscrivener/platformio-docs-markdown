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

<a id="board-atmelmegaavr-atmega1609"></a>

# ATmega1609

> ##### Contents
> 
> * [ATmega1609](#atmega1609)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel megaAVR](../../platforms/atmelmegaavr.md#platform-atmelmegaavr): 8-bit MCUs Built for Real-time Control with Core Independent Peripherals combining intelligent hardware peripherals along with the low-power capability of an AVR core, megaAVR microcontrollers (MCUs) broaden the effectiveness of your real-time control systems.

| **Microcontroller**   | ATMEGA1609                                                                                                 |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                      |
| **Flash**             | 16KB                                                                                                       |
| **RAM**               | 2KB                                                                                                        |
| **Vendor**            | [Microchip](https://www.microchip.com/wwwproducts/en/ATMEGA1609?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `ATmega1609` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:ATmega1609]
platform = atmelmegaavr
board = ATmega1609
```

You can override default ATmega1609 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [ATmega1609.json](https://github.com/platformio/platform-atmelmegaavr/blob/master/boards/ATmega1609.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:ATmega1609]
platform = atmelmegaavr
board = ATmega1609

; change microcontroller
board_build.mcu = atmega1609

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support ATmega1609 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
