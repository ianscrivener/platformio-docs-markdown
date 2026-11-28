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

<a id="board-teensy-teensy41"></a>

# Teensy 4.1

> ##### Contents
> 
> * [Teensy 4.1](#teensy-4-1)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Teensy](../../platforms/teensy.md#platform-teensy): Teensy is a complete USB-based microcontroller development system, in a very small footprint, capable of implementing many types of projects. All programming is done via the USB port. No special programmer is needed, only a standard USB cable and a PC or Macintosh with a USB port.

| **Microcontroller**   | IMXRT1062                                                                                    |
|-----------------------|----------------------------------------------------------------------------------------------|
| **Frequency**         | 600MHz                                                                                       |
| **Flash**             | 7.75MB                                                                                       |
| **RAM**               | 512KB                                                                                        |
| **Vendor**            | [Teensy](https://www.pjrc.com/store/teensy41.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `teensy41` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:teensy41]
platform = teensy
board = teensy41
```

You can override default Teensy 4.1 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [teensy41.json](https://github.com/platformio/platform-teensy/blob/master/boards/teensy41.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:teensy41]
platform = teensy
board = teensy41

; change microcontroller
board_build.mcu = imxrt1062

; change MCU frequency
board_build.f_cpu = 600000000L
```

## Uploading

Teensy 4.1 supports the following uploading protocols:

* `jlink`
* `teensy-cli`
* `teensy-gui`

Default protocol is `teensy-gui`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:teensy41]
platform = teensy
board = teensy41

upload_protocol = teensy-gui
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

Teensy 4.1 does not have on-board debug probe and **IS NOT READY** for debugging. You will need to use/buy one of external probe listed below.

| Compatible Tools                                               | On-board   | Default   |
|----------------------------------------------------------------|------------|-----------|
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink) |            | Yes       |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |
