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

<a id="board-intel-mcs51-stc15w404as"></a>

# Generic STC15W404AS

> ##### Contents
> 
> * [Generic STC15W404AS](#generic-stc15w404as)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Debugging](#debugging)

## Hardware

Platform [Intel MCS-51 (8051)](../../platforms/intel_mcs51.md#platform-intel-mcs51): The Intel MCS-51 (commonly termed 8051) is an internally Harvard architecture, complex instruction set computer (CISC) instruction set, single chip microcontroller (uC) series developed by Intel in 1980 for use in embedded systems.

| **Microcontroller**   | STC15W404AS                                                                                    |
|-----------------------|------------------------------------------------------------------------------------------------|
| **Frequency**         | 11MHz                                                                                          |
| **Flash**             | 4KB                                                                                            |
| **RAM**               | 512B                                                                                           |
| **Vendor**            | [STC](https://www.stcmicro.com/STC/STC15W408AS.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `STC15W404AS` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:STC15W404AS]
platform = intel_mcs51
board = STC15W404AS
```

You can override default Generic STC15W404AS settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [STC15W404AS.json](https://github.com/platformio/platform-intel_mcs51/blob/master/boards/STC15W404AS.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:STC15W404AS]
platform = intel_mcs51
board = STC15W404AS

; change microcontroller
board_build.mcu = stc15w404as

; change MCU frequency
board_build.f_cpu = 11059200L
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) currently does not support Generic STC15W404AS board.
