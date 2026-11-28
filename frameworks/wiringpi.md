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

<a id="framework-wiringpi"></a>

# WiringPi

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `wiringpi`

WiringPi is a PIN based GPIO access library written in C for the BCM2835, BCM2836 and BCM2837 SoC devices used in all Raspberry Pi

> ##### Contents
> 
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Boards](#boards)

## Platforms

| Name                                                      | Description                                                                                                                                                                                                                                                              |
|-----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Linux ARM](../platforms/linux_arm.md#platform-linux-arm) | Linux ARM is a Unix-like and mostly POSIX-compliant computer operating system (OS) assembled under the model of free and open-source software development and distribution. Using host OS (Mac OS X, Linux ARM) you can build native application for Linux ARM platform. |

## Examples

* [WiringPi for Linux ARM](https://github.com/platformio/platform-linux_arm/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Raspberry Pi

| Name                                                                                           | Platform                                                  | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|-----------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Raspberry Pi 1 Model B](../boards/linux_arm/raspberrypi_1b.md#board-linux-arm-raspberrypi-1b) | [Linux ARM](../platforms/linux_arm.md#platform-linux-arm) | No      | BCM2835 | 700MHz      | 512MB   | 512MB |
| [Raspberry Pi 2 Model B](../boards/linux_arm/raspberrypi_2b.md#board-linux-arm-raspberrypi-2b) | [Linux ARM](../platforms/linux_arm.md#platform-linux-arm) | No      | BCM2836 | 900MHz      | 1GB     | 1GB   |
| [Raspberry Pi 3 Model B](../boards/linux_arm/raspberrypi_3b.md#board-linux-arm-raspberrypi-3b) | [Linux ARM](../platforms/linux_arm.md#platform-linux-arm) | No      | BCM2837 | 1200MHz     | 1GB     | 1GB   |
| [Raspberry Pi Zero](../boards/linux_arm/raspberrypi_zero.md#board-linux-arm-raspberrypi-zero)  | [Linux ARM](../platforms/linux_arm.md#platform-linux-arm) | No      | BCM2835 | 1000MHz     | 512MB   | 512MB |
