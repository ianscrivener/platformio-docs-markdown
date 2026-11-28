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

<a id="platform-nxpimxrt"></a>

# NXP i.MX RT

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/nxpimxrt](https://registry.platformio.org/platforms/platformio/nxpimxrt)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/nxpimxrt`

The i.MX RT series of crossover processors features the Arm Cortex-M core, real-time functionality and MCU usability at a cost-effective price.

For more detailed information please visit [vendor site](https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/i.mx-rt-crossover-mcus:IMX-RT-SERIES?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [NXP i.MX RT development platform repository](https://github.com/platformio/platform-nxpimxrt/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [zephyr-blink](https://github.com/platformio/platform-nxpimxrt/tree/master/examples/zephyr-blink?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-blink-baremetal](https://github.com/platformio/platform-nxpimxrt/tree/master/examples/mbed-rtos-blink-baremetal?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-cellular](https://github.com/platformio/platform-nxpimxrt/tree/master/examples/mbed-rtos-cellular?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-ethernet-tls](https://github.com/platformio/platform-nxpimxrt/tree/master/examples/mbed-rtos-ethernet-tls?utm_source=platformio.org&utm_medium=docs)
* [zephyr-synchronization](https://github.com/platformio/platform-nxpimxrt/tree/master/examples/zephyr-synchronization?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                 | MCU             | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|-----------------|-------------|---------|-------|
| [NXP i.MX RT1010 Evaluation Kit](../boards/nxpimxrt/mimxrt1010_evk.md#board-nxpimxrt-mimxrt1010-evk) | MIMXRT1011DAE5A | 500MHz      | 64KB    | 128KB |
| [NXP i.MX RT1015 Evaluation Kit](../boards/nxpimxrt/mimxrt1015_evk.md#board-nxpimxrt-mimxrt1015-evk) | MIMXRT1015DAF5A | 500MHz      | 96KB    | 128KB |
| [NXP i.MX RT1020 Evaluation Kit](../boards/nxpimxrt/mimxrt1020_evk.md#board-nxpimxrt-mimxrt1020-evk) | MIMXRT1021DAG5A | 500MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1050 Evaluation Kit](../boards/nxpimxrt/mimxrt1050_evk.md#board-nxpimxrt-mimxrt1050-evk) | MIMXRT1052DVL6B | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1060 Evaluation Kit](../boards/nxpimxrt/mimxrt1060_evk.md#board-nxpimxrt-mimxrt1060-evk) | MIMXRT1062DVL6A | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1064 Evaluation Kit](../boards/nxpimxrt/mimxrt1064_evk.md#board-nxpimxrt-mimxrt1064-evk) | MIMXRT1064DVL6A | 600MHz      | 8MB     | 32MB  |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-nxpimxrt/releases)
of NXP i.MX RT development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = nxpimxrt
board = ...

; Specific version
[env:custom_stable]
platform = nxpimxrt@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-nxpimxrt.git
board = ...
```

## Packages

| Name                                                                                                  | Description                                                                                             |
|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [framework-mbed](https://registry.platformio.org/tools/platformio/framework-mbed)                     | Arm Mbed OS is a platform operating system designed for the internet of things                          |
| [framework-zephyr](https://registry.platformio.org/tools/platformio/framework-zephyr)                 | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures        |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                             | CMake is an open-source, cross-platform family of tools designed to build, test and package software    |
| [tool-dtc](https://registry.platformio.org/tools/platformio/tool-dtc)                                 | Device tree compiler                                                                                    |
| [tool-gperf](https://registry.platformio.org/tools/platformio/tool-gperf)                             | GNU gperf is a perfect hash function generator                                                          |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                             | Software and Documentation Pack for SEGGER J-Link debug probes                                          |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                             | Ninja is a small build system with a focus on speed                                                     |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                         | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing |
| [tool-pyocd](https://registry.platformio.org/tools/platformio/tool-pyocd)                             | Open source python library for programming and debugging ARM Cortex-M microcontrollers using CMSIS-DAP  |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi) | GNU toolchain for Arm Cortex-M and Cortex-R processors                                                  |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                               | Description                                                                                      |
|----------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [Mbed](../frameworks/mbed.md#framework-mbed)       | Arm Mbed OS is a platform operating system designed for the internet of things                   |
| [Zephyr](../frameworks/zephyr.md#framework-zephyr) | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### NXP

| Name                                                                                                 | Debug    | MCU             | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|----------|-----------------|-------------|---------|-------|
| [NXP i.MX RT1010 Evaluation Kit](../boards/nxpimxrt/mimxrt1010_evk.md#board-nxpimxrt-mimxrt1010-evk) | On-board | MIMXRT1011DAE5A | 500MHz      | 64KB    | 128KB |
| [NXP i.MX RT1015 Evaluation Kit](../boards/nxpimxrt/mimxrt1015_evk.md#board-nxpimxrt-mimxrt1015-evk) | On-board | MIMXRT1015DAF5A | 500MHz      | 96KB    | 128KB |
| [NXP i.MX RT1020 Evaluation Kit](../boards/nxpimxrt/mimxrt1020_evk.md#board-nxpimxrt-mimxrt1020-evk) | On-board | MIMXRT1021DAG5A | 500MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1050 Evaluation Kit](../boards/nxpimxrt/mimxrt1050_evk.md#board-nxpimxrt-mimxrt1050-evk) | On-board | MIMXRT1052DVL6B | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1060 Evaluation Kit](../boards/nxpimxrt/mimxrt1060_evk.md#board-nxpimxrt-mimxrt1060-evk) | On-board | MIMXRT1062DVL6A | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1064 Evaluation Kit](../boards/nxpimxrt/mimxrt1064_evk.md#board-nxpimxrt-mimxrt1064-evk) | On-board | MIMXRT1064DVL6A | 600MHz      | 8MB     | 32MB  |
