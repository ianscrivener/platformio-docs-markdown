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

<a id="board-shakti-artix7-100t"></a>

# Arty A7-100: Artix-7 FPGA Development Board

> ##### Contents
> 
> * [Arty A7-100: Artix-7 FPGA Development Board](#arty-a7-100-artix-7-fpga-development-board)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Shakti](../../platforms/shakti.md#platform-shakti): Shakti is an open-source initiative by the RISE group at IIT-Madras, which is not only building open source, production grade processors, but also associated components like interconnect fabrics, verification tools, storage controllers, peripheral IPs and SOC tools.

| **Microcontroller**   | C-CLASS                                                                                                           |
|-----------------------|-------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 50MHz                                                                                                             |
| **Flash**             | 0B                                                                                                                |
| **RAM**               | 128MB                                                                                                             |
| **Vendor**            | [Xilinx](https://www.xilinx.com/products/boards-and-kits/1-w51quh.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `artix7_100t` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:artix7_100t]
platform = shakti
board = artix7_100t
```

You can override default Arty A7-100: Artix-7 FPGA Development Board settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [artix7_100t.json](https://github.com/platformio/platform-shakti/blob/master/boards/artix7_100t.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:artix7_100t]
platform = shakti
board = artix7_100t

; change microcontroller
board_build.mcu = C-Class

; change MCU frequency
board_build.f_cpu = 50000000L
```

## Uploading

Arty A7-100: Artix-7 FPGA Development Board supports the following uploading protocols:

* `ftdi`
* `ftdi`
* `jlink`
* `jlink`

Default protocol is `ftdi`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:artix7_100t]
platform = shakti
board = artix7_100t

upload_protocol = ftdi
```

## Debugging

[Debugging](../../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further
instructions and configuration information.

You can switch between debugging [Tools & Debug Probes](../../plus/debugging.md#debugging-tools) using
[debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

Arty A7-100: Artix-7 FPGA Development Board has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                | On-board   | Default   |
|-----------------------------------------------------------------|------------|-----------|
| [FTDI Chip](../../plus/debug-tools/ftdi.md#debugging-tool-ftdi) | Yes        | Yes       |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)  |            |           |

## Frameworks

| Name                                                              | Description                                                                          |
|-------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [Shakti SDK](../../frameworks/shakti-sdk.md#framework-shakti-sdk) | A software development kit for developing applications on Shakti class of processors |
