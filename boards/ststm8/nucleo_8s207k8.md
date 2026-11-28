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

<a id="board-ststm8-nucleo-8s207k8"></a>

# NUCLEO-8S207K8

> ##### Contents
> 
> * [NUCLEO-8S207K8](#nucleo-8s207k8)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [ST STM8](../../platforms/ststm8.md#platform-ststm8): The STM8 is an 8-bit microcontroller family by STMicroelectronics an extended variant of the ST7 microcontroller architecture. STM8 microcontrollers are particularly low cost for a full-featured 8-bit microcontroller.

| **Microcontroller**   | STM8S207K8T6                                                                                                               |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                                      |
| **Flash**             | 64KB                                                                                                                       |
| **RAM**               | 6KB                                                                                                                        |
| **Vendor**            | [STMicroelectronics](https://www.st.com/en/evaluation-tools/nucleo-8s207k8.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `nucleo_8s207k8` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:nucleo_8s207k8]
platform = ststm8
board = nucleo_8s207k8
```

You can override default NUCLEO-8S207K8 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [nucleo_8s207k8.json](https://github.com/platformio/platform-ststm8/blob/master/boards/nucleo_8s207k8.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:nucleo_8s207k8]
platform = ststm8
board = nucleo_8s207k8

; change microcontroller
board_build.mcu = stm8s207k8t6

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Uploading

NUCLEO-8S207K8 supports the following uploading protocols:

* `serial`
* `stlinkv21`

Default protocol is `stlinkv21`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:nucleo_8s207k8]
platform = ststm8
board = nucleo_8s207k8

upload_protocol = stlinkv21
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

NUCLEO-8S207K8 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                  | On-board   | Default   |
|-------------------------------------------------------------------|------------|-----------|
| [ST-LINK](../../plus/debug-tools/stlink.md#debugging-tool-stlink) | Yes        | Yes       |

## Frameworks

| Name                                                                 | Description                                               |
|----------------------------------------------------------------------|-----------------------------------------------------------|
| [Standard Peripheral Library](../../frameworks/spl.md#framework-spl) | Standard Peripheral Library for ST STM32 microcontrollers |
