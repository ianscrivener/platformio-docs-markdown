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

<a id="board-teensy-teensy2pp"></a>

# Teensy++ 2.0

> ##### Contents
> 
> * [Teensy++ 2.0](#teensy-2-0)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Teensy](../../platforms/teensy.md#platform-teensy): Teensy is a complete USB-based microcontroller development system, in a very small footprint, capable of implementing many types of projects. All programming is done via the USB port. No special programmer is needed, only a standard USB cable and a PC or Macintosh with a USB port.

| **Microcontroller**   | AT90USB1286                                                                                  |
|-----------------------|----------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                        |
| **Flash**             | 127KB                                                                                        |
| **RAM**               | 8KB                                                                                          |
| **Vendor**            | [Teensy](https://www.pjrc.com/store/teensypp.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `teensy2pp` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:teensy2pp]
platform = teensy
board = teensy2pp
```

You can override default Teensy++ 2.0 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [teensy2pp.json](https://github.com/platformio/platform-teensy/blob/master/boards/teensy2pp.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:teensy2pp]
platform = teensy
board = teensy2pp

; change microcontroller
board_build.mcu = at90usb1286

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Uploading

Teensy++ 2.0 supports the following uploading protocols:

* `teensy-cli`
* `teensy-gui`

Default protocol is `teensy-gui`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:teensy2pp]
platform = teensy
board = teensy2pp

upload_protocol = teensy-gui
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Teensy++ 2.0 board.

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
