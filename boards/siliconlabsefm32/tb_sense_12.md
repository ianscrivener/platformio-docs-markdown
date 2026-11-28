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

<a id="board-siliconlabsefm32-tb-sense-12"></a>

# Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT

> ##### Contents
> 
> * [Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT](#thunderboard-sense-2-sensor-to-cloud-advanced-iot)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Silicon Labs EFM32](../../platforms/siliconlabsefm32.md#platform-siliconlabsefm32): Silicon Labs EFM32 Gecko 32-bit microcontroller (MCU) family includes devices that offer flash memory configurations up to 256 kB, 32 kB of RAM and CPU speeds up to 48 MHz. Based on the powerful ARM Cortex-M core, the Gecko family features innovative low energy techniques, short wake-up time from energy saving modes and a wide selection of peripherals, making it ideal for battery operated applications and other systems requiring high performance and low-energy consumption.

| **Microcontroller**   | EFR32MG12P432F1024                                                                                                                                  |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 40MHz                                                                                                                                               |
| **Flash**             | 1MB                                                                                                                                                 |
| **RAM**               | 256KB                                                                                                                                               |
| **Vendor**            | [Silicon Labs](https://www.silabs.com/products/development-tools/thunderboard/thunderboard-sense-two-kit?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `tb_sense_12` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:tb_sense_12]
platform = siliconlabsefm32
board = tb_sense_12
```

You can override default Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [tb_sense_12.json](https://github.com/platformio/platform-siliconlabsefm32/blob/master/boards/tb_sense_12.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:tb_sense_12]
platform = siliconlabsefm32
board = tb_sense_12

; change microcontroller
board_build.mcu = EFR32MG12P432F1024

; change MCU frequency
board_build.f_cpu = 40000000L
```

## Uploading

Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT supports the following uploading protocols:

* `blackmagic`
* `jlink`
* `mbed`

Default protocol is `mbed`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:tb_sense_12]
platform = siliconlabsefm32
board = tb_sense_12

upload_protocol = mbed
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                    | On-board   | Default   |
|-------------------------------------------------------------------------------------|------------|-----------|
| [Black Magic Probe](../../plus/debug-tools/blackmagic.md#debugging-tool-blackmagic) |            |           |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                      | Yes        | Yes       |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Mbed](../../frameworks/mbed.md#framework-mbed)       | Arm Mbed OS is a platform operating system designed for the internet of things                   |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
