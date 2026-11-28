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

<a id="platform-sifive"></a>

# SiFive

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/sifive](https://registry.platformio.org/platforms/platformio/sifive)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/sifive`

SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before.

For more detailed information please visit [vendor site](https://sifive.com?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [SiFive development platform repository](https://github.com/platformio/platform-sifive/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [freedom-e-sdk_freertos-blinky-system-view](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_freertos-blinky-system-view?utm_source=platformio.org&utm_medium=docs)
* [zephyr-blink](https://github.com/platformio/platform-sifive/tree/master/examples/zephyr-blink?utm_source=platformio.org&utm_medium=docs)
* [native-blink_asm](https://github.com/platformio/platform-sifive/tree/master/examples/native-blink_asm?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_hello](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_hello?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_test-coreip](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_test-coreip?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_sifive-welcome](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_sifive-welcome?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_timer-interrupt](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_timer-interrupt?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_freertos-blinky](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_freertos-blinky?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_multicore-hello](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_multicore-hello?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_user-syscall](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_user-syscall?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_spi](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_spi?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_freertos-pmp-blinky](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_freertos-pmp-blinky?utm_source=platformio.org&utm_medium=docs)
* [freedom-e-sdk_user-mode](https://github.com/platformio/platform-sifive/tree/master/examples/freedom-e-sdk_user-mode?utm_source=platformio.org&utm_medium=docs)
* [zephyr-synchronization](https://github.com/platformio/platform-sifive/tree/master/examples/zephyr-synchronization?utm_source=platformio.org&utm_medium=docs)
* [zephyr-hello-world](https://github.com/platformio/platform-sifive/tree/master/examples/zephyr-hello-world?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                      | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|-------|-------------|---------|-------|
| [Arty FPGA Dev Kit](../boards/sifive/e310-arty.md#board-sifive-e310-arty)                                 | FE310 | 450MHz      | 16MB    | 256MB |
| [HiFive Unleashed](../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed)                    | FU540 | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                                               | FE310 | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)                               | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)       | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v) | FE310 | 320MHz      | 16MB    | 16KB  |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-sifive/releases)
of SiFive development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = sifive
board = ...

; Specific version
[env:custom_stable]
platform = sifive@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-sifive.git
board = ...
```

## Packages

| Name                                                                                                | Description                                                                                                                                |
|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| [framework-freedom-e-sdk](https://registry.platformio.org/tools/platformio/framework-freedom-e-sdk) | Open Source Software for Developing on the SiFive Freedom E Platform                                                                       |
| [framework-zephyr](https://registry.platformio.org/tools/platformio/framework-zephyr)               | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                           |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                           | CMake is an open-source, cross-platform family of tools designed to build, test and package software                                       |
| [tool-dtc](https://registry.platformio.org/tools/platformio/tool-dtc)                               | Device tree compiler                                                                                                                       |
| [tool-gperf](https://registry.platformio.org/tools/platformio/tool-gperf)                           | GNU gperf is a perfect hash function generator                                                                                             |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                           | Software and Documentation Pack for SEGGER J-Link debug probes                                                                             |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                           | Ninja is a small build system with a focus on speed                                                                                        |
| [tool-openocd-riscv](https://registry.platformio.org/tools/platformio/tool-openocd-riscv)           | Fork of Open On-Chip Debugger that has RISC-V support                                                                                      |
| [tool-qemu-riscv](https://registry.platformio.org/tools/platformio/tool-qemu-riscv)                 | QEMU is a generic and open source machine emulator and virtualizer                                                                         |
| [tool-renode](https://registry.platformio.org/tools/platformio/tool-renode)                         | Renode is a development framework which accelerates IoT and embedded systems development by letting you simulate physical hardware systems |
| [toolchain-riscv](https://registry.platformio.org/tools/platformio/toolchain-riscv)                 | GNU toolchain for RISC-V, including GCC                                                                                                    |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                                    | Description                                                                                                                |
|-------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| [Freedom E SDK](../frameworks/freedom-e-sdk.md#framework-freedom-e-sdk) | Open Source Software for Developing on the SiFive Freedom E Platform                                                       |
| [FreeRTOS](../frameworks/freertos.md#framework-freertos)                | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms. |
| [Zephyr](../frameworks/zephyr.md#framework-zephyr)                      | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                           |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### SiFive

| Name                                                                                   | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [HiFive Unleashed](../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed) | On-board | FU540 | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                            | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)            | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### SparkFun

| Name                                                                                                      | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)       | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### Xilinx

| Name                                                                      | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Arty FPGA Dev Kit](../boards/sifive/e310-arty.md#board-sifive-e310-arty) | On-board | FE310 | 450MHz      | 16MB    | 256MB |
