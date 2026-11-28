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

<a id="board-nordicnrf52-redbear-blenano2"></a>

# RedBearLab BLE Nano 2

> ##### Contents
> 
> * [RedBearLab BLE Nano 2](#redbearlab-ble-nano-2)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Nordic nRF52](../../platforms/nordicnrf52.md#platform-nordicnrf52): The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.

| **Microcontroller**   | NRF52832                                                                                                    |
|-----------------------|-------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 64MHz                                                                                                       |
| **Flash**             | 512KB                                                                                                       |
| **RAM**               | 64KB                                                                                                        |
| **Vendor**            | [RedBearLab](https://redbear.cc/product/ble-nano-2-soldered.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `redbear_blenano2` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:redbear_blenano2]
platform = nordicnrf52
board = redbear_blenano2
```

You can override default RedBearLab BLE Nano 2 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [redbear_blenano2.json](https://github.com/platformio/platform-nordicnrf52/blob/master/boards/redbear_blenano2.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:redbear_blenano2]
platform = nordicnrf52
board = redbear_blenano2

; change microcontroller
board_build.mcu = nrf52832

; change MCU frequency
board_build.f_cpu = 64000000L
```

## Uploading

RedBearLab BLE Nano 2 supports the following uploading protocols:

* `blackmagic`
* `cmsis-dap`
* `jlink`
* `nrfjprog`
* `stlink`

Default protocol is `cmsis-dap`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:redbear_blenano2]
platform = nordicnrf52
board = redbear_blenano2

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

RedBearLab BLE Nano 2 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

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
