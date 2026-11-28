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

<a id="board-nordicnrf51-redbearlabblenano"></a>

# RedBearLab BLE Nano 1.5

> ##### Contents
> 
> * [RedBearLab BLE Nano 1.5](#redbearlab-ble-nano-1-5)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Nordic nRF51](../../platforms/nordicnrf51.md#platform-nordicnrf51): The Nordic nRF51 Series is a family of highly flexible, multi-protocol, system-on-chip (SoC) devices for ultra-low power wireless applications. nRF51 Series devices support a range of protocol stacks including Bluetooth Smart (previously called Bluetooth low energy), ANT and proprietary 2.4GHz protocols such as Gazell.

| **Microcontroller**   | NRF51822                                                                                                |
|-----------------------|---------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                   |
| **Flash**             | 256KB                                                                                                   |
| **RAM**               | 32KB                                                                                                    |
| **Vendor**            | [RedBearLab](https://www.sparkfun.com/products/retired/13730?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `redBearLabBLENano` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:redBearLabBLENano]
platform = nordicnrf51
board = redBearLabBLENano
```

You can override default RedBearLab BLE Nano 1.5 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [redBearLabBLENano.json](https://github.com/platformio/platform-nordicnrf51/blob/master/boards/redBearLabBLENano.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:redBearLabBLENano]
platform = nordicnrf51
board = redBearLabBLENano

; change microcontroller
board_build.mcu = nrf51822

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Uploading

RedBearLab BLE Nano 1.5 supports the following uploading protocols:

* `blackmagic`
* `cmsis-dap`
* `jlink`
* `nrfjprog`
* `stlink`

Default protocol is `cmsis-dap`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:redBearLabBLENano]
platform = nordicnrf51
board = redBearLabBLENano

upload_protocol = cmsis-dap
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

RedBearLab BLE Nano 1.5 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap)           | Yes        | Yes       |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      |            |           |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)                   |            |           |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |
