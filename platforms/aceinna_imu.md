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

<a id="platform-aceinna-imu"></a>

# Aceinna IMU

* **Registry:**
  [https://registry.platformio.org/platforms/aceinna/aceinna_imu](https://registry.platformio.org/platforms/aceinna/aceinna_imu)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `aceinna/aceinna_imu`

Open-source, embedded development platform for Aceinna IMU hardware. Run custom algorithms and navigation code on Aceinna IMU/INS hardware.

For more detailed information please visit [vendor site](https://www.aceinna.com?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Boards](#boards)

## Examples

Examples are listed from [Aceinna IMU development platform repository](https://github.com/aceinna/platform-aceinna_imu/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [OpenIMU300RI](https://github.com/aceinna/platform-aceinna_imu/tree/master/examples/OpenIMU300RI?utm_source=platformio.org&utm_medium=docs)
* [OpenIMU330BI](https://github.com/aceinna/platform-aceinna_imu/tree/master/examples/OpenIMU330BI?utm_source=platformio.org&utm_medium=docs)
* [OpenRTK330LI](https://github.com/aceinna/platform-aceinna_imu/tree/master/examples/OpenRTK330LI?utm_source=platformio.org&utm_medium=docs)
* [OpenIMU300ZI](https://github.com/aceinna/platform-aceinna_imu/tree/master/examples/OpenIMU300ZI?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [On-Board Debug Tools](#on-board-debug-tools)
>   * [External Debug Tools](#external-debug-tools)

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

| Name                                                                                     | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|---------------|-------------|---------|-------|
| [Aceinna Low Cost RTK](../boards/aceinna_imu/LowCostRTK.md#board-aceinna-imu-lowcostrtk) | STM32F469NIH6 | 180MHz      | 1MB     | 384KB |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                          | MCU         | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|-------------|-------------|---------|-------|
| [Aceinna MTLT335](../boards/aceinna_imu/OpenIMU335.md#board-aceinna-imu-openimu335)           | STM32F405RG | 120MHz      | 1MB     | 128KB |
| [Aceinna OpenIMU 300](../boards/aceinna_imu/OpenIMU300.md#board-aceinna-imu-openimu300)       | STM32F405RG | 120MHz      | 1MB     | 128KB |
| [Aceinna OpenIMU 300ZA](../boards/aceinna_imu/OpenIMU300ZA.md#board-aceinna-imu-openimu300za) | STM32F405RG | 120MHz      | 1MB     | 128KB |
| [Aceinna OpenIMU 330](../boards/aceinna_imu/OpenIMU330.md#board-aceinna-imu-openimu330)       | STM32L431CB | 80MHz       | 128KB   | 64KB  |
| [Aceinna OpenIMU 330ZA](../boards/aceinna_imu/OpenRTK.md#board-aceinna-imu-openrtk)           | STM32F469IG | 180MHz      | 1MB     | 384KB |
| [Aceinna OpenRTK330L](../boards/aceinna_imu/OpenRTK330L.md#board-aceinna-imu-openrtk330l)     | STM32F469IG | 180MHz      | 1MB     | 384KB |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/aceinna/platform-aceinna_imu/releases)
of Aceinna IMU development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = aceinna_imu
board = ...

; Specific version
[env:custom_stable]
platform = aceinna_imu@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/aceinna/platform-aceinna_imu.git
board = ...
```

## Packages

| Name                                                                                                  | Description                                                                                             |
|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                             | Software and Documentation Pack for SEGGER J-Link debug probes                                          |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                         | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi) | GNU toolchain for Arm Cortex-M and Cortex-R processors                                                  |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### Aceinna

| Name                                                                                          | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Aceinna Low Cost RTK](../boards/aceinna_imu/LowCostRTK.md#board-aceinna-imu-lowcostrtk)      | On-board | STM32F469NIH6 | 180MHz      | 1MB     | 384KB |
| [Aceinna MTLT335](../boards/aceinna_imu/OpenIMU335.md#board-aceinna-imu-openimu335)           | External | STM32F405RG   | 120MHz      | 1MB     | 128KB |
| [Aceinna OpenIMU 300](../boards/aceinna_imu/OpenIMU300.md#board-aceinna-imu-openimu300)       | External | STM32F405RG   | 120MHz      | 1MB     | 128KB |
| [Aceinna OpenIMU 300ZA](../boards/aceinna_imu/OpenIMU300ZA.md#board-aceinna-imu-openimu300za) | External | STM32F405RG   | 120MHz      | 1MB     | 128KB |
| [Aceinna OpenIMU 330](../boards/aceinna_imu/OpenIMU330.md#board-aceinna-imu-openimu330)       | External | STM32L431CB   | 80MHz       | 128KB   | 64KB  |
| [Aceinna OpenIMU 330ZA](../boards/aceinna_imu/OpenRTK.md#board-aceinna-imu-openrtk)           | External | STM32F469IG   | 180MHz      | 1MB     | 384KB |
| [Aceinna OpenRTK330L](../boards/aceinna_imu/OpenRTK330L.md#board-aceinna-imu-openrtk330l)     | External | STM32F469IG   | 180MHz      | 1MB     | 384KB |
