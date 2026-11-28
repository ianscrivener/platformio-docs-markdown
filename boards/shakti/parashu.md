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

<a id="board-shakti-parashu"></a>

# Parashu on Artix-7 100T Arty FPGA Evaluation Kit

> ##### Contents
> 
> * [Parashu on Artix-7 100T Arty FPGA Evaluation Kit](#parashu-on-artix-7-100t-arty-fpga-evaluation-kit)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [Shakti](../../platforms/shakti.md#platform-shakti): Shakti is an open-source initiative by the RISE group at IIT-Madras, which is not only building open source, production grade processors, but also associated components like interconnect fabrics, verification tools, storage controllers, peripheral IPs and SOC tools.

| **Microcontroller**   | E-CLASS                                                                                                       |
|-----------------------|---------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 50MHz                                                                                                         |
| **Flash**             | 0B                                                                                                            |
| **RAM**               | 128KB                                                                                                         |
| **Vendor**            | [Xilinx](https://www.xilinx.com/products/boards-and-kits/arty.html?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `parashu` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:parashu]
platform = shakti
board = parashu
```

You can override default Parashu on Artix-7 100T Arty FPGA Evaluation Kit settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [parashu.json](https://github.com/platformio/platform-shakti/blob/master/boards/parashu.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:parashu]
platform = shakti
board = parashu

; change microcontroller
board_build.mcu = E-Class

; change MCU frequency
board_build.f_cpu = 50000000L
```

## Uploading

Parashu on Artix-7 100T Arty FPGA Evaluation Kit supports the following uploading protocols:

* `ftdi`
* `ftdi`
* `jlink`
* `jlink`

Default protocol is `ftdi`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:parashu]
platform = shakti
board = parashu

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

Parashu on Artix-7 100T Arty FPGA Evaluation Kit has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                | On-board   | Default   |
|-----------------------------------------------------------------|------------|-----------|
| [FTDI Chip](../../plus/debug-tools/ftdi.md#debugging-tool-ftdi) | Yes        | Yes       |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)  |            |           |

## Frameworks

| Name                                                              | Description                                                                          |
|-------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [Shakti SDK](../../frameworks/shakti-sdk.md#framework-shakti-sdk) | A software development kit for developing applications on Shakti class of processors |
