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

<a id="board-sifive-e310-arty"></a>

# Arty FPGA Dev Kit

> ##### Contents
> 
> * [Arty FPGA Dev Kit](#arty-fpga-dev-kit)
>   * [Hardware](#hardware)
>   * [Configuration](#configuration)
>   * [Uploading](#uploading)
>   * [Debugging](#debugging)
>   * [Frameworks](#frameworks)

## Hardware

Platform [SiFive](../../platforms/sifive.md#platform-sifive): SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before.

| **Microcontroller**   | FE310                                                                                                                                              |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Frequency**         | 450MHz                                                                                                                                             |
| **Flash**             | 16MB                                                                                                                                               |
| **RAM**               | 256MB                                                                                                                                              |
| **Vendor**            | [Xilinx](https://store.digilentinc.com/arty-a7-artix-7-fpga-development-board-for-makers-and-hobbyists/?utm_source=platformio.org&utm_medium=docs) |

## Configuration

Please use `e310-arty` ID for [board](../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) option in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:e310-arty]
platform = sifive
board = e310-arty
```

You can override default Arty FPGA Dev Kit settings per build environment using
`board_***` option, where `***` is a JSON object path from
board manifest [e310-arty.json](https://github.com/platformio/platform-sifive/blob/master/boards/e310-arty.json). For example,
`board_build.mcu`, `board_build.f_cpu`, etc.

```ini
[env:e310-arty]
platform = sifive
board = e310-arty

; change microcontroller
board_build.mcu = fe310

; change MCU frequency
board_build.f_cpu = 450000000L
```

## Uploading

Arty FPGA Dev Kit supports the following uploading protocols:

* `ftdi`
* `jlink`
* `minimodule`
* `olimex-arm-usb-ocd`
* `olimex-arm-usb-ocd-h`
* `olimex-arm-usb-tiny-h`
* `olimex-jtag-tiny`
* `tumpa`

Default protocol is `ftdi`

You can change upload protocol using [upload_protocol](../../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) option:

```ini
[env:e310-arty]
platform = sifive
board = e310-arty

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

Arty FPGA Dev Kit has on-board debug probe and **IS READY** for debugging. You don’t need to use/buy external debug probe.

| Compatible Tools                                                                                              | On-board   | Default   |
|---------------------------------------------------------------------------------------------------------------|------------|-----------|
| [FTDI Chip](../../plus/debug-tools/ftdi.md#debugging-tool-ftdi)                                               | Yes        | Yes       |
| [J-LINK](../../plus/debug-tools/jlink.md#debugging-tool-jlink)                                                |            |           |
| [Mini-Module FT2232H](../../plus/debug-tools/minimodule.md#debugging-tool-minimodule)                         |            |           |
| [Olimex ARM-USB-OCD](../../plus/debug-tools/olimex-arm-usb-ocd.md#debugging-tool-olimex-arm-usb-ocd)          |            |           |
| [Olimex ARM-USB-OCD-H](../../plus/debug-tools/olimex-arm-usb-ocd-h.md#debugging-tool-olimex-arm-usb-ocd-h)    |            |           |
| [Olimex ARM-USB-TINY-H](../../plus/debug-tools/olimex-arm-usb-tiny-h.md#debugging-tool-olimex-arm-usb-tiny-h) |            |           |
| [Olimex ARM-USB-TINY](../../plus/debug-tools/olimex-jtag-tiny.md#debugging-tool-olimex-jtag-tiny)             |            |           |
| [QEMU](../../plus/debug-tools/qemu.md#debugging-tool-qemu)                                                    | Yes        |           |
| [Renode](../../plus/debug-tools/renode.md#debugging-tool-renode)                                              | Yes        |           |
| [TIAO USB Multi-Protocol Adapter (TUMPA)](../../plus/debug-tools/tumpa.md#debugging-tool-tumpa)               |            |           |

## Frameworks

| Name                                                                       | Description                                                                                                                |
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| [Freedom E SDK](../../frameworks/freedom-e-sdk.md#framework-freedom-e-sdk) | Open Source Software for Developing on the SiFive Freedom E Platform                                                       |
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)                | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms. |
