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

<a id="board-nordicnrf52-electronut-blip"></a>

# ElectronutLabs Blip

> ##### Contents
> 
> * [ElectronutLabs Blip](#electronutlabs-blip)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Nordic nRF52](../../platforms/nordicnrf52.md#platform-nordicnrf52): The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.

| **Microcontroller**   | NRF52840                                                                                                      |
|-----------------------|---------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 64MHz                                                                                                         |
| **Flash**             | 1MB                                                                                                           |
| **RAM**               | 256KB                                                                                                         |
| **Vendor**            | [ElectronutLabs](https://github.com/electronut/ElectronutLabs-blip?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `electronut_blip` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:electronut_blip]
platform = nordicnrf52
board = electronut_blip
```

You can override default ElectronutLabs Blip settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [electronut_blip.json](https://github.com/platformio/platform-nordicnrf52/blob/master/boards/electronut_blip.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:electronut_blip]
platform = nordicnrf52
board = electronut_blip

; change microcontroller
board_build.mcu = nrf52840

; change MCU frequency
board_build.f_cpu = 64000000L
```

## Uploading

ElectronutLabs Blip supports the following uploading protocols:

* `blackmagic`
* `cmsis-dap`
* `jlink`
* `nrfjprog`
* `stlink`

Default protocol is `blackmagic`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:electronut_blip]
platform = nordicnrf52
board = electronut_blip

upload_protocol = blackmagic
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

ElectronutLabs Blip has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) | Yes        | Yes       |
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap)           |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      |            |           |
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink)                   |            |           |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
