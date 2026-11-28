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

<a id="platform-ststm8"></a>

# ST STM8

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/ststm8](https://registry.platformio.org/platforms/platformio/ststm8)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/ststm8`

The STM8 is an 8-bit microcontroller family by STMicroelectronics an extended variant of the ST7 microcontroller architecture. STM8 microcontrollers are particularly low cost for a full-featured 8-bit microcontroller.

For more detailed information please visit [vendor site](https://www.st.com/en/microcontrollers/stm8-8-bit-mcus.html?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [ST STM8 development platform repository](https://github.com/platformio/platform-ststm8/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [spl-uart-loopback](https://github.com/platformio/platform-ststm8/tree/master/examples/spl-uart-loopback?utm_source=platformio.org&utm_medium=docs)
* [spl-blink](https://github.com/platformio/platform-ststm8/tree/master/examples/spl-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-fade-all-pins](https://github.com/platformio/platform-ststm8/tree/master/examples/arduino-fade-all-pins?utm_source=platformio.org&utm_medium=docs)
* [native-blink](https://github.com/platformio/platform-ststm8/tree/master/examples/native-blink?utm_source=platformio.org&utm_medium=docs)
* [spl-uart-simple-printf](https://github.com/platformio/platform-ststm8/tree/master/examples/spl-uart-simple-printf?utm_source=platformio.org&utm_medium=docs)
* [spl-flash](https://github.com/platformio/platform-ststm8/tree/master/examples/spl-flash?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-lib](https://github.com/platformio/platform-ststm8/tree/master/examples/arduino-internal-lib?utm_source=platformio.org&utm_medium=docs)
* [arduino-ping-hc04](https://github.com/platformio/platform-ststm8/tree/master/examples/arduino-ping-hc04?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                             | MCU          | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|--------------|-------------|---------|-------|
| [NUCLEO-8S207K8](../boards/ststm8/nucleo_8s207k8.md#board-ststm8-nucleo-8s207k8) | STM8S207K8T6 | 16MHz       | 64KB    | 6KB   |
| [NUCLEO-8S208RB](../boards/ststm8/nucleo_8s208rb.md#board-ststm8-nucleo-8s208rb) | STM8S208RBT6 | 16MHz       | 128KB   | 6KB   |
| [ST STM8S-DISCOVERY](../boards/ststm8/stm8sdisco.md#board-ststm8-stm8sdisco)     | STM8S105C6T6 | 16MHz       | 32KB    | 2KB   |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                     | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|--------------|-------------|---------|-------|
| [ST STM8S003F3 chip](../boards/ststm8/stm8s003f3.md#board-ststm8-stm8s003f3)             | STM8S003F3P6 | 16MHz       | 8KB     | 1KB   |
| [ST STM8S103F3 Breakout Board](../boards/ststm8/stm8sblue.md#board-ststm8-stm8sblue)     | STM8S103F3P6 | 16MHz       | 8KB     | 1KB   |
| [ST STM8S105K4T6 Breakout Board](../boards/ststm8/stm8sblack.md#board-ststm8-stm8sblack) | STM8S105K4T6 | 16MHz       | 16KB    | 2KB   |
| [sduino MB (STM8S208MBT6B)](../boards/ststm8/mb208.md#board-ststm8-mb208)                | STM8S208MBT6 | 16MHz       | 128KB   | 6KB   |
| [sduino UNO (STM8S105K6)](../boards/ststm8/s8uno.md#board-ststm8-s8uno)                  | STM8S105K6T6 | 16MHz       | 32KB    | 2KB   |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-ststm8/releases)
of ST STM8 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = ststm8
board = ...

; Specific version
[env:custom_stable]
platform = ststm8@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-ststm8.git
board = ...
```

## Packages

| Name                                                                                                | Description                                                                                                                            |
|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| [framework-arduinoststm8](https://registry.platformio.org/tools/platformio/framework-arduinoststm8) | An Arduino-like programming API for the STM8 microcontrollers                                                                          |
| [framework-ststm8spl](https://registry.platformio.org/tools/platformio/framework-ststm8spl)         | Standard peripheral library for ST STM8S/A microcontrollers                                                                            |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                       | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing                                |
| [tool-stm8binutils](https://registry.platformio.org/tools/platformio/tool-stm8binutils)             | STM8 toolchain with GDB debugger                                                                                                       |
| [tool-stm8flash](https://registry.platformio.org/tools/platformio/tool-stm8flash)                   | stm8flash is an application for programming stm8 devices with SWIM/stlinkv(1,2).                                                       |
| [tool-stm8gal](https://registry.platformio.org/tools/platformio/tool-stm8gal)                       | stm8gal is an application for programming or reading out STM8 memory using the built-in ROM bootloader (BSL) via UART or SPI interface |
| [toolchain-sdcc](https://registry.platformio.org/tools/platformio/toolchain-sdcc)                   | Small Device C compiler suite                                                                                                          |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                              | Description                                                                                                                                                                                                                      |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../frameworks/arduino.md#framework-arduino)             | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Standard Peripheral Library](../frameworks/spl.md#framework-spl) | Standard Peripheral Library for ST STM32 microcontrollers                                                                                                                                                                        |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### ST

| Name                                                                                     | Debug    | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [ST STM8S-DISCOVERY](../boards/ststm8/stm8sdisco.md#board-ststm8-stm8sdisco)             | On-board | STM8S105C6T6 | 16MHz       | 32KB    | 2KB   |
| [ST STM8S003F3 chip](../boards/ststm8/stm8s003f3.md#board-ststm8-stm8s003f3)             | External | STM8S003F3P6 | 16MHz       | 8KB     | 1KB   |
| [ST STM8S103F3 Breakout Board](../boards/ststm8/stm8sblue.md#board-ststm8-stm8sblue)     | External | STM8S103F3P6 | 16MHz       | 8KB     | 1KB   |
| [ST STM8S105K4T6 Breakout Board](../boards/ststm8/stm8sblack.md#board-ststm8-stm8sblack) | External | STM8S105K4T6 | 16MHz       | 16KB    | 2KB   |

### STMicroelectronics

| Name                                                                             | Debug    | MCU          | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [NUCLEO-8S207K8](../boards/ststm8/nucleo_8s207k8.md#board-ststm8-nucleo-8s207k8) | On-board | STM8S207K8T6 | 16MHz       | 64KB    | 6KB   |
| [NUCLEO-8S208RB](../boards/ststm8/nucleo_8s208rb.md#board-ststm8-nucleo-8s208rb) | On-board | STM8S208RBT6 | 16MHz       | 128KB   | 6KB   |

### sduino

| Name                                                                      | Debug    | MCU          | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [sduino MB (STM8S208MBT6B)](../boards/ststm8/mb208.md#board-ststm8-mb208) | External | STM8S208MBT6 | 16MHz       | 128KB   | 6KB   |
| [sduino UNO (STM8S105K6)](../boards/ststm8/s8uno.md#board-ststm8-s8uno)   | External | STM8S105K6T6 | 16MHz       | 32KB    | 2KB   |
