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

<a id="board-nordicnrf51-vbluno51"></a>

# VNG VBLUNO51

> ##### Contents
> 
> * [VNG VBLUNO51](#vng-vbluno51)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Nordic nRF51](../../platforms/nordicnrf51.md#platform-nordicnrf51): The Nordic nRF51 Series is a family of highly flexible, multi-protocol, system-on-chip (SoC) devices for ultra-low power wireless applications. nRF51 Series devices support a range of protocol stacks including Bluetooth Smart (previously called Bluetooth low energy), ANT and proprietary 2.4GHz protocols such as Gazell.

| **Microcontroller**   | NRF51822                                                                                                    |
|-----------------------|-------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 16MHz                                                                                                       |
| **Flash**             | 128KB                                                                                                       |
| **RAM**               | 32KB                                                                                                        |
| **Vendor**            | [VNG](https://vngiotlab.github.io/vbluno/mydoc_introduction.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `vbluno51` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:vbluno51]
platform = nordicnrf51
board = vbluno51
```

You can override default VNG VBLUNO51 settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [vbluno51.json](https://github.com/platformio/platform-nordicnrf51/blob/master/boards/vbluno51.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:vbluno51]
platform = nordicnrf51
board = vbluno51

; change microcontroller
board_build.mcu = nrf51822

; change MCU frequency
board_build.f_cpu = 16000000L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

VNG VBLUNO51 has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                          | On-board   | Default   |
|---------------------------------------------------------------------------|------------|-----------|
| [CMSIS-DAP](../../plus/debug-tools/cmsis-dap.md#debugging-tool-cmsis-dap) | Yes        | Yes       |

## Frameworks

| Name                                                  | Description                                                                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |
