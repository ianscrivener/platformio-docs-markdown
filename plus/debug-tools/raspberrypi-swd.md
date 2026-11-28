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

<a id="debugging-tool-raspberrypi-swd"></a>

# Raspberry Pi SWD

[![image](_static/images/debug_probes/raspberrypi-swd.jpg)](https://www.electronicshub.org/programming-raspberry-pi-pico-with-swd?utm_source=platformio&utm_medium=docs)

[Learn how to Program and Debug Raspberry Pi Pico with SWD](https://www.electronicshub.org/programming-raspberry-pi-pico-with-swd/).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Platforms](#platforms)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Configuration

You can configure debugging tool using [debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in
[“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = raspberrypi-swd
```

If you would like to use this tool for firmware uploading, please change
upload protocol:

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = raspberrypi-swd
upload_protocol = raspberrypi-swd
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)
* [Upload options](../../projectconf/sections/env/options/upload/index.md#projectconf-section-env-upload)

<!-- begin_platforms -->

## Platforms

| Name                                                                       | Description                                                                                                                                            |
|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Raspberry Pi RP2040](../../platforms/raspberrypi.md#platform-raspberrypi) | RP2040 is a low-cost, high-performance microcontroller device with a large on-chip memory, symmetric dual-core processor complex, and rich peripheral. |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                             | Platform                                                                   | Debug    | MCU    | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|----------|--------|-------------|---------|-------|
| [Arduino Nano RP2040 Connect](../../boards/raspberrypi/nanorp2040connect.md#board-raspberrypi-nanorp2040connect) | [Raspberry Pi RP2040](../../platforms/raspberrypi.md#platform-raspberrypi) | External | RP2040 | 133MHz      | 2MB     | 264KB |
| [Raspberry Pi Pico](../../boards/raspberrypi/pico.md#board-raspberrypi-pico)                                     | [Raspberry Pi RP2040](../../platforms/raspberrypi.md#platform-raspberrypi) | External | RP2040 | 133MHz      | 2MB     | 264KB |
