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

<a id="board-nordicnrf52-laird-bl653-dvk"></a>

# BL653 Development Kit

> ##### Contents
> 
> * [BL653 Development Kit](#bl653-development-kit)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Nordic nRF52](../../platforms/nordicnrf52.md#platform-nordicnrf52): The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.

| **Microcontroller**   | NRF52833                                                                                                                                                                                        |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 64MHz                                                                                                                                                                                           |
| **Flash**             | 512KB                                                                                                                                                                                           |
| **RAM**               | 128KB                                                                                                                                                                                           |
| **Vendor**            | [Laird Connectivity](https://www.lairdconnect.com/wireless-modules/bluetooth-modules/bluetooth-5-modules/bl653-series-bluetooth-51-802154-nfc-module?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `laird_bl653_dvk` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:laird_bl653_dvk]
platform = nordicnrf52
board = laird_bl653_dvk
```

You can override default BL653 Development Kit settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [laird_bl653_dvk.json](https://github.com/platformio/platform-nordicnrf52/blob/master/boards/laird_bl653_dvk.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:laird_bl653_dvk]
platform = nordicnrf52
board = laird_bl653_dvk

; change microcontroller
board_build.mcu = nrf52833

; change MCU frequency
board_build.f_cpu = 64000000L
```

## Uploading

BL653 Development Kit supports the following uploading protocols:

* `blackmagic`
* `cmsis-dap`
* `jlink`
* `mbed`
* `nrfjprog`
* `stlink`

Default protocol is `jlink`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:laird_bl653_dvk]
platform = nordicnrf52
board = laird_bl653_dvk

upload_protocol = jlink
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

BL653 Development Kit has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap)           | Yes        |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      | Yes        | Yes       |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)                   |            |           |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
