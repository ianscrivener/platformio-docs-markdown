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

<a id="platform-shakti"></a>

# Shakti

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/shakti](https://registry.platformio.org/platforms/platformio/shakti)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/shakti`

Shakti is an open-source initiative by the RISE group at IIT-Madras, which is not only building open source, production grade processors, but also associated components like interconnect fabrics, verification tools, storage controllers, peripheral IPs and SOC tools.

For more detailed information please visit [vendor site](https://shakti.org.in/?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [Shakti development platform repository](https://github.com/platformio/platform-shakti/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [shakti-sdk_gpio-keypad](https://github.com/platformio/platform-shakti/tree/master/examples/shakti-sdk_gpio-keypad?utm_source=platformio.org&utm_medium=docs)
* [shakti-sdk_i2c-lm75](https://github.com/platformio/platform-shakti/tree/master/examples/shakti-sdk_i2c-lm75?utm_source=platformio.org&utm_medium=docs)
* [shakti-sdk_uart-hello](https://github.com/platformio/platform-shakti/tree/master/examples/shakti-sdk_uart-hello?utm_source=platformio.org&utm_medium=docs)
* [shakti-sdk_weatherstation](https://github.com/platformio/platform-shakti/tree/master/examples/shakti-sdk_weatherstation?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|---------|-------------|---------|-------|
| [Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/artix7_35t.md#board-shakti-artix7-35t)          | E-CLASS | 50MHz       | 0B      | 128KB |
| [Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/artix7_100t.md#board-shakti-artix7-100t) | C-CLASS | 50MHz       | 0B      | 128MB |
| [Parashu on Artix-7 100T Arty FPGA Evaluation Kit](../boards/shakti/parashu.md#board-shakti-parashu)    | E-CLASS | 50MHz       | 0B      | 128KB |
| [Pinaka on Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/pinaka.md#board-shakti-pinaka)        | E-CLASS | 50MHz       | 0B      | 128KB |
| [Vajra on Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/vajra.md#board-shakti-vajra)    | C-CLASS | 50MHz       | 0B      | 128MB |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-shakti/releases)
of Shakti development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = shakti
board = ...

; Specific version
[env:custom_stable]
platform = shakti@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-shakti.git
board = ...
```

## Packages

| Name                                                                                          | Description                                                                          |
|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [framework-shakti-sdk](https://registry.platformio.org/tools/platformio/framework-shakti-sdk) | A software development kit for developing applications on Shakti class of processors |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                     | Software and Documentation Pack for SEGGER J-Link debug probes                       |
| [tool-openocd-riscv](https://registry.platformio.org/tools/platformio/tool-openocd-riscv)     | Fork of Open On-Chip Debugger that has RISC-V support                                |
| [tool-qemu-riscv](https://registry.platformio.org/tools/platformio/tool-qemu-riscv)           | QEMU is a generic and open source machine emulator and virtualizer                   |
| [toolchain-riscv](https://registry.platformio.org/tools/platformio/toolchain-riscv)           | GNU toolchain for RISC-V, including GCC                                              |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                           | Description                                                                          |
|----------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [Shakti SDK](../frameworks/shakti-sdk.md#framework-shakti-sdk) | A software development kit for developing applications on Shakti class of processors |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### Xilinx

| Name                                                                                                    | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/artix7_35t.md#board-shakti-artix7-35t)          | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/artix7_100t.md#board-shakti-artix7-100t) | On-board | C-CLASS | 50MHz       | 0B      | 128MB |
| [Parashu on Artix-7 100T Arty FPGA Evaluation Kit](../boards/shakti/parashu.md#board-shakti-parashu)    | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Pinaka on Artix-7 35T Arty FPGA Evaluation Kit](../boards/shakti/pinaka.md#board-shakti-pinaka)        | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Vajra on Arty A7-100: Artix-7 FPGA Development Board](../boards/shakti/vajra.md#board-shakti-vajra)    | On-board | C-CLASS | 50MHz       | 0B      | 128MB |
