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

<a id="platform-teensy"></a>

# Teensy

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/teensy](https://registry.platformio.org/platforms/platformio/teensy)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/teensy`

Teensy is a complete USB-based microcontroller development system, in a very small footprint, capable of implementing many types of projects. All programming is done via the USB port. No special programmer is needed, only a standard USB cable and a PC or Macintosh with a USB port.

For more detailed information please visit [vendor site](https://www.pjrc.com/teensy?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)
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

## Configuration

> * [Optimization](#optimization)
> * [USB Features](#usb-features)
> * [Uploading using CLI](#uploading-using-cli)

### Optimization

(valid only for Teensy LC, Teensy 3.0-3.6)

You can control firmware optimization via special macro/define
using [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf):

* `-D TEENSY_OPT_FASTER`, **default**
* `-D TEENSY_OPT_FASTER_LTO`
* `-D TEENSY_OPT_FAST`
* `-D TEENSY_OPT_FAST_LTO`
* `-D TEENSY_OPT_FASTEST`
* `-D TEENSY_OPT_FASTEST_LTO`
* `-D TEENSY_OPT_FASTEST_PURE_CODE`, valid only for Teensy 3.5-3.6
* `-D TEENSY_OPT_FASTEST_PURE_CODE_LTO`, valid only for Teensy 3.5-3.6
* `-D TEENSY_OPT_DEBUG`
* `-D TEENSY_OPT_DEBUG_LTO`
* `-D TEENSY_OPT_SMALLEST_CODE`
* `-D TEENSY_OPT_SMALLEST_CODE_LTO`

The only one macro can be used in per one build environment. Also, you can see
verbose build using `-v, --verbose` option for [pio run](../core/userguide/cmd_run.md#cmd-run) command.

Example:

Let’s set optimization for the smallest code

```ini
[env:teensy_hid_device]
platform = teensy
framework = arduino
board = teensy36
build_flags = -D TEENSY_OPT_SMALLEST_CODE
```

### USB Features

If you want to use Teensy USB Features, you need to add special macro/define
using [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags):

* `-D USB_SERIAL`
* `-D USB_DUAL_SERIAL`
* `-D USB_TRIPLE_SERIAL`
* `-D USB_KEYBOARDONLY`
* `-D USB_TOUCHSCREEN`
* `-D USB_HID_TOUCHSCREEN`
* `-D USB_HID`
* `-D USB_SERIAL_HID`
* `-D USB_MIDI`
* `-D USB_MIDI4`
* `-D USB_MIDI16`
* `-D USB_MIDI_SERIAL`
* `-D USB_MIDI4_SERIAL`
* `-D USB_MIDI16_SERIAL`
* `-D USB_AUDIO`
* `-D USB_MIDI_AUDIO_SERIAL`
* `-D USB_MIDI16_AUDIO_SERIAL`
* `-D USB_MTPDISK`
* `-D USB_RAWHID`
* `-D USB_FLIGHTSIM`
* `-D USB_FLIGHTSIM_JOYSTICK`
* `-D USB_EVERYTHING`
* `-D USB_DISABLED`

A default macro is set to `-D USB_SERIAL` if no one is specified.

#### WARNING
`USB_EVERYTHING` is only available on the Teensy 3.1, 3.5, and 3.6.

Example:

```ini
[env:teensy_hid_device]
platform = teensy
framework = arduino
board = teensy20
build_flags = -D USB_RAWHID
```

See [Teensy USB Examples](https://www.pjrc.com/teensy/usb_debug_only.html).

### Uploading using CLI

By default the Teensy platform uses the graphical version of the Teensy upload tools.
For cases where the GUI tools cannot be used (e.g. headless OS) the native Teensy
Loader tool is also available in a command line version which can be enabled directly
in your project configuration, for example:

```ini
[env:teensy36]
platform = teensy
framework = arduino
board = teensy36
upload_protocol = teensy-cli
```

## Examples

Examples are listed from [Teensy development platform repository](https://github.com/platformio/platform-teensy/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [zephyr-blink](https://github.com/platformio/platform-teensy/tree/master/examples/zephyr-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-teensy/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-hid-usb-mouse](https://github.com/platformio/platform-teensy/tree/master/examples/arduino-hid-usb-mouse?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-teensy/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)
* [zephyr-synchronization](https://github.com/platformio/platform-teensy/tree/master/examples/zephyr-synchronization?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                           | MCU       | Frequency   | Flash   | RAM      |
|--------------------------------------------------------------------------------|-----------|-------------|---------|----------|
| [SparkFun MicroMod Teensy](../boards/teensy/teensymm.md#board-teensy-teensymm) | IMXRT1062 | 600MHz      | 7.75MB  | 512KB    |
| [Teensy 3.1 / 3.2](../boards/teensy/teensy31.md#board-teensy-teensy31)         | MK20DX256 | 72MHz       | 256KB   | 64KB     |
| [Teensy 3.5](../boards/teensy/teensy35.md#board-teensy-teensy35)               | MK64FX512 | 120MHz      | 512KB   | 255.99KB |
| [Teensy 3.6](../boards/teensy/teensy36.md#board-teensy-teensy36)               | MK66FX1M0 | 180MHz      | 1MB     | 256KB    |
| [Teensy 4.0](../boards/teensy/teensy40.md#board-teensy-teensy40)               | IMXRT1062 | 600MHz      | 1.94MB  | 512KB    |
| [Teensy 4.1](../boards/teensy/teensy41.md#board-teensy-teensy41)               | IMXRT1062 | 600MHz      | 7.75MB  | 512KB    |
| [Teensy LC](../boards/teensy/teensylc.md#board-teensy-teensylc)                | MKL26Z64  | 48MHz       | 62KB    | 8KB      |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-teensy/releases)
of Teensy development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = teensy
board = ...

; Specific version
[env:custom_stable]
platform = teensy@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-teensy.git
board = ...
```

## Packages

| Name                                                                                                                | Description                                                                                          |
|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [framework-arduinoteensy](https://registry.platformio.org/tools/platformio/framework-arduinoteensy)                 | Arduino Wiring-based Framework for Teensy boards                                                     |
| [framework-zephyr](https://registry.platformio.org/tools/platformio/framework-zephyr)                               | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures     |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                                           | CMake is an open-source, cross-platform family of tools designed to build, test and package software |
| [tool-dtc](https://registry.platformio.org/tools/platformio/tool-dtc)                                               | Device tree compiler                                                                                 |
| [tool-gperf](https://registry.platformio.org/tools/platformio/tool-gperf)                                           | GNU gperf is a perfect hash function generator                                                       |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                                           | Software and Documentation Pack for SEGGER J-Link debug probes                                       |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                                           | Ninja is a small build system with a focus on speed                                                  |
| [tool-teensy](https://registry.platformio.org/tools/platformio/tool-teensy)                                         | Upload tools for Teensy boards                                                                       |
| [toolchain-atmelavr](https://registry.platformio.org/tools/platformio/toolchain-atmelavr)                           | GCC Toolchain for Microchip AVR microcontrollers                                                     |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi)               | GNU toolchain for Arm Cortex-M and Cortex-R processors                                               |
| [toolchain-gccarmnoneeabi-teensy](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi-teensy) | GNU toolchain for Teensy boards based on Arm Cortex-M                                                |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Teensy programming uses only Windows built-in HID
> drivers. When Teensy is programmed to act as a USB Serial device,
> Windows XP, Vista, 7 and 8 require [this serial driver](http://www.pjrc.com/teensy/serial_install.exe)
> is needed to access the COM port your program uses. No special driver
> installation is necessary on Windows 10.

## Frameworks

| Name                                                  | Description                                                                                                                                                                                                                      |
|-------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Zephyr](../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### SparkFun

| Name                                                                           | Debug    | MCU       | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|-----------|-------------|---------|-------|
| [SparkFun MicroMod Teensy](../boards/teensy/teensymm.md#board-teensy-teensymm) | External | IMXRT1062 | 600MHz      | 7.75MB  | 512KB |

### Teensy

| Name                                                                   | Debug    | MCU         | Frequency   | Flash   | RAM      |
|------------------------------------------------------------------------|----------|-------------|-------------|---------|----------|
| [Teensy 2.0](../boards/teensy/teensy2.md#board-teensy-teensy2)         | No       | ATMEGA32U4  | 16MHz       | 31.50KB | 2.50KB   |
| [Teensy 3.0](../boards/teensy/teensy30.md#board-teensy-teensy30)       | No       | MK20DX128   | 48MHz       | 128KB   | 16KB     |
| [Teensy 3.1 / 3.2](../boards/teensy/teensy31.md#board-teensy-teensy31) | External | MK20DX256   | 72MHz       | 256KB   | 64KB     |
| [Teensy 3.5](../boards/teensy/teensy35.md#board-teensy-teensy35)       | External | MK64FX512   | 120MHz      | 512KB   | 255.99KB |
| [Teensy 3.6](../boards/teensy/teensy36.md#board-teensy-teensy36)       | External | MK66FX1M0   | 180MHz      | 1MB     | 256KB    |
| [Teensy 4.0](../boards/teensy/teensy40.md#board-teensy-teensy40)       | External | IMXRT1062   | 600MHz      | 1.94MB  | 512KB    |
| [Teensy 4.1](../boards/teensy/teensy41.md#board-teensy-teensy41)       | External | IMXRT1062   | 600MHz      | 7.75MB  | 512KB    |
| [Teensy LC](../boards/teensy/teensylc.md#board-teensy-teensylc)        | External | MKL26Z64    | 48MHz       | 62KB    | 8KB      |
| [Teensy++ 2.0](../boards/teensy/teensy2pp.md#board-teensy-teensy2pp)   | No       | AT90USB1286 | 16MHz       | 127KB   | 8KB      |
