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

<a id="platform-titiva"></a>

# TI TIVA

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/titiva](https://registry.platformio.org/platforms/platformio/titiva)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/titiva`

Texas Instruments TM4C12x MCUs offer the industrys most popular ARM Cortex-M4 core with scalable memory and package options, unparalleled connectivity peripherals, advanced application functions, industry-leading analog integration, and extensive software solutions.

For more detailed information please visit [vendor site](http://www.ti.com/lsds/ti/microcontrollers_16-bit_32-bit/c2000_performance/control_automation/tm4c12x/overview.page?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [TI TIVA development platform repository](https://github.com/platformio/platform-titiva/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [libopencm3-blink](https://github.com/platformio/platform-titiva/tree/master/examples/libopencm3-blink?utm_source=platformio.org&utm_medium=docs)
* [libopencm3-usb-cdcacm](https://github.com/platformio/platform-titiva/tree/master/examples/libopencm3-usb-cdcacm?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-titiva/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [native-blink](https://github.com/platformio/platform-titiva/tree/master/examples/native-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-titiva/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                          | MCU             | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|-----------------|-------------|---------|-------|
| [TI LaunchPad (Stellaris) w/ lm4f120 (80MHz)](../boards/titiva/lplm4f120h5qr.md#board-titiva-lplm4f120h5qr)   | LPLM4F120H5QR   | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c123 (80MHz)](../boards/titiva/lptm4c123gh6pm.md#board-titiva-lptm4c123gh6pm)    | LPTM4C123GH6PM  | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)](../boards/titiva/lptm4c1294ncpdt.md#board-titiva-lptm4c1294ncpdt) | LPTM4C1294NCPDT | 120MHz      | 1MB     | 256KB |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-titiva/releases)
of TI TIVA development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = titiva
board = ...

; Specific version
[env:custom_stable]
platform = titiva@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-titiva.git
board = ...
```

## Packages

| Name                                                                                                  | Description                                                                                                      |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [framework-energiativa](https://registry.platformio.org/tools/platformio/framework-energiativa)       | Energia Wiring-based Framework for Texas Instruments TIVA C Series                                               |
| [framework-libopencm3](https://registry.platformio.org/tools/platformio/framework-libopencm3)         | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers. |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                         | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing          |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi) | GNU toolchain for Arm Cortex-M and Cortex-R processors                                                           |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                           | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../frameworks/arduino.md#framework-arduino)          | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Energia](../frameworks/energia.md#framework-energia)          | Energia Wiring-based Framework for Texas Instruments MSP430 microcontrollers                                                                                                                                                     |
| [LibOpenCM3](../frameworks/libopencm3.md#framework-libopencm3) | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers.                                                                                                                 |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### TI

| Name                                                                                                          | Debug    | MCU             | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|----------|-----------------|-------------|---------|-------|
| [TI LaunchPad (Stellaris) w/ lm4f120 (80MHz)](../boards/titiva/lplm4f120h5qr.md#board-titiva-lplm4f120h5qr)   | On-board | LPLM4F120H5QR   | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c123 (80MHz)](../boards/titiva/lptm4c123gh6pm.md#board-titiva-lptm4c123gh6pm)    | On-board | LPTM4C123GH6PM  | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)](../boards/titiva/lptm4c1294ncpdt.md#board-titiva-lptm4c1294ncpdt) | On-board | LPTM4C1294NCPDT | 120MHz      | 1MB     | 256KB |
