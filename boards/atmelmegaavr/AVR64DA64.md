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

<a id="board-atmelmegaavr-avr64da64"></a>

# AVR64DA64

> ##### Contents
> 
> * [AVR64DA64](#avr64da64)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Atmel megaAVR](../../platforms/atmelmegaavr.md#platform-atmelmegaavr): 8-bit MCUs Built for Real-time Control with Core Independent Peripherals combining intelligent hardware peripherals along with the low-power capability of an AVR core, megaAVR microcontrollers (MCUs) broaden the effectiveness of your real-time control systems.

| **Microcontroller**   | AVR64DA64                                                                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| **Frequency**         | 24MHz                                                                                                     |
| **Flash**             | 64KB                                                                                                      |
| **RAM**               | 8KB                                                                                                       |
| **Vendor**            | [Microchip](https://www.microchip.com/wwwproducts/en/AVR64DA64?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `AVR64DA64` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:AVR64DA64]
platform = atmelmegaavr
board = AVR64DA64
```

You can override default AVR64DA64 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [AVR64DA64.json](https://github.com/platformio/platform-atmelmegaavr/blob/master/boards/AVR64DA64.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:AVR64DA64]
platform = atmelmegaavr
board = AVR64DA64

; change microcontroller
board_build.mcu = avr64da64

; change MCU frequency
board_build.f_cpu = 24000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support AVR64DA64 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
