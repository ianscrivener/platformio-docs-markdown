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

<a id="platform-chipsalliance"></a>

# CHIPS Alliance

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/chipsalliance](https://registry.platformio.org/platforms/platformio/chipsalliance)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/chipsalliance`

The CHIPS Alliance develops high-quality, open source hardware designs relevant to silicon devices and FPGAs.

For more detailed information please visit [vendor site](https://chipsalliance.org?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [CHIPS Alliance development platform repository](https://github.com/platformio/platform-chipsalliance/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [native-bare_c](https://github.com/platformio/platform-chipsalliance/tree/master/examples/native-bare_c?utm_source=platformio.org&utm_medium=docs)
* [rtosal-freertos](https://github.com/platformio/platform-chipsalliance/tree/master/examples/rtosal-freertos?utm_source=platformio.org&utm_medium=docs)
* [native-asm](https://github.com/platformio/platform-chipsalliance/tree/master/examples/native-asm?utm_source=platformio.org&utm_medium=docs)
* [psp-hello-world](https://github.com/platformio/platform-chipsalliance/tree/master/examples/psp-hello-world?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [On-Board Debug Tools](#on-board-debug-tools)

### Tools & Debug Probes

Supported debugging tools are listed in “Debug” column. For more detailed
information, please scroll table by horizontal.
You can switch between debugging [Tools & Debug Probes](../plus/debugging.md#debugging-tools) using
[debug_tool](../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further instructions.

#### On-Board Debug Tools

Boards listed below have on-board debug probe and **ARE READY** for debugging!
You do not need to use/buy external debug probe.

| Name                                                                                                      | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------|-------|-------------|---------|--------|
| [RVfpga: Digilent Nexys A7](../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) |       | 320MHz      | 16MB    | 1.16MB |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-chipsalliance/releases)
of CHIPS Alliance development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = chipsalliance
board = ...

; Specific version
[env:custom_stable]
platform = chipsalliance@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-chipsalliance.git
board = ...
```

## Packages

| Name                                                                                                                  | Description                                                                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [framework-wd-riscv-sdk](https://registry.platformio.org/tools/platformio/framework-wd-riscv-sdk)                     | The WD Firmware package contains Firmware applications and Processor Support Package (PSP) for various cores, alongside demos which support all features.                      |
| [tool-openocd-riscv-chipsalliance](https://registry.platformio.org/tools/platformio/tool-openocd-riscv-chipsalliance) | Fork of Open On-Chip Debugger that has RISC-V support and enabled VPI JTAG                                                                                                     |
| [tool-verilator-swervolf](https://registry.platformio.org/tools/platformio/tool-verilator-swervolf)                   | Verilator is an open-source SystemVerilog simulator and lint system                                                                                                            |
| [tool-whisper](https://registry.platformio.org/tools/platformio/tool-whisper)                                         | Whisper is a RISCV instruction set simulator (ISS) developed for the verification of the Swerv micro-controller. It allows the user to run RISC-V code without RISC-V hardware |
| [toolchain-riscv](https://registry.platformio.org/tools/platformio/toolchain-riscv)                                   | GNU toolchain for RISC-V, including GCC                                                                                                                                        |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                                | Description                                                                                                                                               |
|---------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [FreeRTOS](../frameworks/freertos.md#framework-freertos)            | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms.                                |
| [WD-Firmware](../frameworks/wd-riscv-sdk.md#framework-wd-riscv-sdk) | The WD Firmware package contains Firmware applications and Processor Support Package (PSP) for various cores, alongside demos which support all features. |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### Digilent

| Name                                                                                                      | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [RVfpga: Digilent Nexys A7](../boards/chipsalliance/swervolf_nexys.md#board-chipsalliance-swervolf-nexys) | On-board |       | 320MHz      | 16MB    | 1.16MB |
