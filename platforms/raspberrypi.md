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

<a id="platform-raspberrypi"></a>

# Raspberry Pi RP2040

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/raspberrypi](https://registry.platformio.org/platforms/platformio/raspberrypi)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/raspberrypi`

RP2040 is a low-cost, high-performance microcontroller device with a large on-chip memory, symmetric dual-core processor complex, and rich peripheral.

For more detailed information please visit [vendor site](https://www.raspberrypi.org/documentation/rp2040/getting-started/?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [Raspberry Pi RP2040 development platform repository](https://github.com/platformio/platform-raspberrypi/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [arduino-blink](https://github.com/platformio/platform-raspberrypi/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-external-libs](https://github.com/platformio/platform-raspberrypi/tree/master/examples/arduino-external-libs?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [External Debug Tools](#external-debug-tools)

### Tools & Debug Probes

Supported debugging tools are listed in “Debug” column. For more detailed
information, please scroll table by horizontal.
You can switch between debugging [Tools & Debug Probes](../plus/debugging.md#debugging-tools) using
[debug_tool](../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further instructions.

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                          | MCU    | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|--------|-------------|---------|-------|
| [Arduino Nano RP2040 Connect](../boards/raspberrypi/nanorp2040connect.md#board-raspberrypi-nanorp2040connect) | RP2040 | 133MHz      | 2MB     | 264KB |
| [Raspberry Pi Pico](../boards/raspberrypi/pico.md#board-raspberrypi-pico)                                     | RP2040 | 133MHz      | 2MB     | 264KB |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-raspberrypi/releases)
of Raspberry Pi RP2040 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = raspberrypi
board = ...

; Specific version
[env:custom_stable]
platform = raspberrypi@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-raspberrypi.git
board = ...
```

## Packages

| Name                                                                                                  | Description                                                                        |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| [framework-arduino-mbed](https://registry.platformio.org/tools/platformio/framework-arduino-mbed)     | Arduino framework supporting mbed-enabled boards                                   |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                             | Software and Documentation Pack for SEGGER J-Link debug probes                     |
| [tool-openocd-raspberrypi](https://registry.platformio.org/tools/platformio/tool-openocd-raspberrypi) | Open On-Chip Debugger for Raspberry Pi MCUs                                        |
| [tool-rp2040tools](https://registry.platformio.org/tools/platformio/tool-rp2040tools)                 | Tools for interacting with a RP2040 device in BOOTSEL mode or with a RP2040 binary |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi) | GNU toolchain for Arm Cortex-M and Cortex-R processors                             |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                  | Description                                                                                                                                                                                                                      |
|-------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### Arduino

| Name                                                                                                          | Debug    | MCU    | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|----------|--------|-------------|---------|-------|
| [Arduino Nano RP2040 Connect](../boards/raspberrypi/nanorp2040connect.md#board-raspberrypi-nanorp2040connect) | External | RP2040 | 133MHz      | 2MB     | 264KB |

### Raspberry Pi

| Name                                                                      | Debug    | MCU    | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|----------|--------|-------------|---------|-------|
| [Raspberry Pi Pico](../boards/raspberrypi/pico.md#board-raspberrypi-pico) | External | RP2040 | 133MHz      | 2MB     | 264KB |
