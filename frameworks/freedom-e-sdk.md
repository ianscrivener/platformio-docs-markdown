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

<a id="framework-freedom-e-sdk"></a>

# Freedom E SDK

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `freedom-e-sdk`

Open Source Software for Developing on the SiFive Freedom E Platform

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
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

### Using with FreeRTOS

In order to add FreeRTOS to your project, it must be explicitly specified as an
additional framework in the `framework` field of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf), for example:

```ini
[env:freertos]
platform = sifive
framework = freedom-e-sdk, freertos
board = ...
```

#### NOTE
FreeRTOS RISC-V port for the [SiFive](../platforms/sifive.md#platform-sifive) development platform is
distributed as part of `Freedom E SDK` and cannot be used as a standalone
framework

Most of the application specific configuration is done in a special file called
`FreeRTOSConfig.h` which must be present in each FreeRTOS-based project. Additional
settings for build configuration are set in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) using the following
syntax `board_build.freertos.*` where `*` is an option from the following list:

#### FreeRTOS settings

* **heap_model:**

Available values: `heap_1, heap_2, heap_3, heap_4, heap_5` | Default: `heap_4`

FreeRTOS offers several heap management schemes that range in complexity and features:

- `heap_1` – the very simplest, does not permit memory to be freed.
- `heap_2` – permits memory to be freed, but does not coalescence adjacent free blocks.
- `heap_3` – simply wraps the standard `malloc()` and `free()` for thread safety.
- `heap_4` – coalescences adjacent free blocks to avoid fragmentation. Includes
  absolute address placement option.
- `heap_5` – as per `heap_4`, with the ability to span the heap across multiple
  non-adjacent memory areas.

More information about FreeRTOS Memory Management can be found in
[the official documentation](https://www.freertos.org/a00111.html).

* **interrupt_handler:**

Default: `FreedomMetal_InterruptHandler`

The name of a function to be called to handle interrupts

* **exception_handler:**

Default: `FreedomMetal_ExceptionHandler`

The name of a function to be called to handle exceptions

* **mtime_ctrl_addr:**

Default: `0x2000000`

The address of Machine Timer Register `mtime`

* **mpu_wrappers:**

Available values: `enable | disable` | Default: `disable`

Use Memory Protection Unit wrappers

#### Segger SystemView settings

SystemView is a real-time recording and visualization tool for embedded systems that
reveals the true runtime behavior of an application.

* **systemview:**

Available values: `enable | disable` | Default: `disable`

Compile and link Segger SystemView library

* **sysview_record_enter_isr:**

Default: `SEGGER_SYSVIEW_RecordEnterISR`

The name of a function to be called to record interrupt execution.

* **sysview_record_enter_isr:**

Default: `SEGGER_SYSVIEW_RecordExitISR`

The name of a function to be called to record finish of interrupt execution.

* **sysview_record_exit_isr_to_scheduler:**

Default: `SEGGER_SYSVIEW_RecordExitISRToScheduler`

The name of a function to be called to record finish of interrupt when it’s caused by
a context switch.

An example of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) with modified heap settings and enabled SystemView
feature:

```ini
[env:sifive-hifive1-revb]
platform = sifive
framework = freedom-e-sdk, freertos
board = hifive1-revb
monitor_speed = 115200
; Configure stack size
board_build.freedom-e-sdk.heap_size = 0x400
; Configure heap model and enable SystemView
board_build.freertos.heap_model = heap_1
board_build.freertos.systemview = enable
```

More information about FreeRTOS package for [SiFive](../platforms/sifive.md#platform-sifive) development platform
can be found in [the official repository](https://github.com/sifive/FreeRTOS-metal).

## Platforms

| Name                                             | Description                                                                                                                                                                           |
|--------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [SiFive](../platforms/sifive.md#platform-sifive) | SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before. |

## Examples

* [Freedom E SDK for SiFive](https://github.com/platformio/platform-sifive/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                      | Platform                                         | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------|-------|-------------|---------|-------|
| [Arty FPGA Dev Kit](../boards/sifive/e310-arty.md#board-sifive-e310-arty)                                 | [SiFive](../platforms/sifive.md#platform-sifive) | FE310 | 450MHz      | 16MB    | 256MB |
| [HiFive Unleashed](../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed)                    | [SiFive](../platforms/sifive.md#platform-sifive) | FU540 | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                                               | [SiFive](../platforms/sifive.md#platform-sifive) | FE310 | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)                               | [SiFive](../platforms/sifive.md#platform-sifive) | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)       | [SiFive](../platforms/sifive.md#platform-sifive) | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v) | [SiFive](../platforms/sifive.md#platform-sifive) | FE310 | 320MHz      | 16MB    | 16KB  |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### SiFive

| Name                                                                                   | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [HiFive Unleashed](../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FU540 | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                            | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)            | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### SparkFun

| Name                                                                                                      | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)       | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### Xilinx

| Name                                                                      | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [Arty FPGA Dev Kit](../boards/sifive/e310-arty.md#board-sifive-e310-arty) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 450MHz      | 16MB    | 256MB |
