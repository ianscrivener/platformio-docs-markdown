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

<a id="framework-stm32cube"></a>

# STM32Cube

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `stm32cube`

STM32Cube embedded software libraries, including: The HAL hardware abstraction layer, enabling portability between different STM32 devices via standardized API calls; The Low-Layer (LL) APIs, a light-weight, optimized, expert oriented set of APIs designed for both performance and runtime efficiency

> ##### Contents
> 
> * [Tutorials](#tutorials)
> * [Configuration Options](#configuration-options)
> * [Using with STM32CubeMX](#using-with-stm32cubemx)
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

## Tutorials

* [STM32Cube HAL and Nucleo-F401RE: debugging and unit testing](../tutorials/ststm32/stm32cube_debugging_unit_testing.md#tutorial-stm32cube-debugging-unit-testing)

## Configuration Options

### Custom Configuration Header

Type: `Bool (yes or no)` | Multiple: `No` | Default: `no`

STM32Cube-based projects require a special configuration header file that contains
several essential macros (oscillator adaptations, caching settings, etc.) and controls
what framework modules (ADC, DMA, etc.) are enabled.

By default, PlatformIO uses a template header file shipped with the framework package
`stm32YYxx_hal_conf_template.h` and renames it to `stm32YYxx_hal_conf.h` expected by
the internal framework implementation. This behavior can be disabled via a special
option `custom_config_header` set in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf), for example:

```ini
[env:nucleo_f401re]
platform = ststm32
framework = stm32cube
board = nucleo_f401re
board_build.stm32cube.custom_config_header = yes
```

Note that the location for the custom configuration header is not strictly limited as
long as the path to this file is visible to the build system.

### Custom System Setup Implementation

Type: `Bool (yes or no)` | Multiple: `No` | Default: `no`

Besides project source files, STM32Cube requires additional code to properly startup
the MCU and prepare a runtime environment. By default, PlatformIO is capable of compiling
default implementations shipped with the framework according to the MCU field specified
in a board manifest. If this functionality is already implemented as part of your project,
you can force PlatformIO to skip adding default implementations via the `custom_system_setup`
option, for example:

```ini
[env:nucleo_f401re]
platform = ststm32
framework = stm32cube
board = nucleo_f401re
board_build.stm32cube.custom_system_setup = yes
```

### Selecting System File

Type: `String` | Multiple: `No` | Default: `Dynamically selected`

This file (e.g. `system_stm32f0xx.c`) is responsible for basic system initialization
that is called after the reset routine and before jumping to the `main` function.
In most cases, this option won’t be needed as the STM32Cube framework provides
only one default implementation. It’s mostly used with dual-core targets (e.g. `STM32H7`)
which can have several implementations for different boot settings of available CPU cores.
The desired implementation can be selected via a special option `system_file`
in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf), for example:

```ini
[env:disco_h747xi]
platform = ststm32
framework = stm32cube
board = disco_h747xi
board_build.stm32cube.system_file = system_stm32h7xx_dualcore_bootcm7_cm4gated.c
```

### Custom Startup File

Type: `String` | Multiple: `No` | Default: `Dynamically selected`

The Startup File (e.g. `startup_stm32f205xx.s`) is responsible for preparing a proper
runtime environment before calling the `main` function. It contains a minimal
interrupt vector table (including `ResetHanlder` implementation), sets stack pointer
and program counter, initializes memory, etc. In most cases, PlatformIO is capable of
automatically selecting a proper startup file according to the MCU field specified in a
board manifest. In case this feature fails, it’s possible to manually specify the desired
startup file, for example:

```ini
[env:custom_board_name]
platform = ststm32
framework = stm32cube
board = custom_board_name
board_build.stm32cube.startup_file = startup_stm32l152xca.s
```

### Disabling Bundled Components

Type: `Bool (yes or no)` | Multiple: `No` | Default: `no`

By default, PlatformIO adds dynamic library manifests to STM32Cube components (BSPs,
middleware, etc.), so [Library Dependency Finder (LDF)](../librarymanager/ldf.md#ldf) can be used to resolve project dependencies and
suitable components will be added to the build process as standalone libraries.
If your project doesn’t require this feature, it can be disabled via the
`disable_embedded_libs` option, for example:

```ini
[env:disco_f303vc]
platform = ststm32
framework = stm32cube
board = disco_f303vc
board_build.stm32cube.disable_embedded_libs = yes
```

### Custom Build Variant

Type: `String` | Multiple: `No` | Default: `None`

The STM32Cube framework for each MCU family may contain Board Support Packages (BSPs)
for various development kits. These BSPs mostly contain drivers for on-board hardware
modules (displays, sensors, etc.). The `variant` option is used to select what
target-specific macros should be used when compiling BSP components, for example:

```ini
[env:nucleo_g474re]
platform = ststm32
framework = stm32cube
board = nucleo_g474re
board_build.stm32cube.variant = STM32G4xx_Nucleo
```

### Custom DSP Library

Type: `Bool (yes or no)` | Multiple: `No` | Default: `no`

The STM32Cube contains header files and precompiled static archives for commonly used
DSP functions. By default, PlatformIO adds paths to these headers and archives to each
STM32Cube-based project. If a project already has its own implementation of the DSP
library and to avoid possible conflicts with the default DSP library shipped with the
framework, the `custom_dsp_library` can be used:

```ini
[env:nucleo_f401re]
platform = ststm32
framework = stm32cube
board = nucleo_f401re
board_build.stm32cube.custom_dsp_library = yes
```

## Using with STM32CubeMX

At the moment there is no seamless integration with projects generated by *STM32CubeMX*
tool. Instead, a small cross-platform Python application called `stm32pio`
can be used to create and update PlatformIO projects from *STM32CubeMX* `.ioc` files.
It uses *STM32CubeMX* to generate a HAL-framework-based code and alongside creates
PlatformIO project with compatible parameters to stick them both together.

More details about `stm32pio` tool can be found in [the official repository](https://github.com/ussserrr/stm32pio).

## Platforms

| Name                                                 | Description                                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ST STM32](../platforms/ststm32.md#platform-ststm32) | The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development. |

## Examples

* [STM32Cube for ST STM32](https://github.com/platformio/platform-ststm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                                  | Platform                                             | MCU            | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------------|-------------|---------|-------|
| [32F412GDISCOVERY](../boards/ststm32/disco_f412zg.md#board-ststm32-disco-f412zg)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [32F723EDISCOVERY](../boards/ststm32/disco_f723ie.md#board-ststm32-disco-f723ie)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F723IEK6  | 216MHz      | 512KB   | 192KB |
| [3D printer controller](../boards/ststm32/remram_v1.md#board-ststm32-remram-v1)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F765VIT6  | 216MHz      | 2MB     | 512KB |
| [3DP001V1 Evaluation board for 3D printer](../boards/ststm32/st3dp001_eval.md#board-ststm32-st3dp001-eval)            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401VET6  | 84MHz       | 512KB   | 96KB  |
| [96Boards B96B-F446VE](../boards/ststm32/b96b_f446ve.md#board-ststm32-b96b-f446ve)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446VET6  | 168MHz      | 512KB   | 128KB |
| [Armstrap Eagle 1024](../boards/ststm32/armstrap_eagle1024.md#board-ststm32-armstrap-eagle1024)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F417VGT6  | 168MHz      | 1MB     | 192KB |
| [Armstrap Eagle 2048](../boards/ststm32/armstrap_eagle2048.md#board-ststm32-armstrap-eagle2048)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F427VIT6  | 168MHz      | 1.99MB  | 256KB |
| [Armstrap Eagle 512](../boards/ststm32/armstrap_eagle512.md#board-ststm32-armstrap-eagle512)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Big Tree Tech EBB42 V1.1](../boards/ststm32/btt_ebb42_v1_1.md#board-ststm32-btt-ebb42-v1-1)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G0B1RET6  | 64MHz       | 128KB   | 144KB |
| [L476DMW1K](../boards/ststm32/rhombio_l476dmw1k.md#board-ststm32-rhombio-l476dmw1k)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [Leafony Systems AP03](../boards/ststm32/leafony_ap03.md#board-ststm32-leafony-ap03)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [Mbed Connect Cloud](../boards/ststm32/mbed_connect_odin.md#board-ststm32-mbed-connect-odin)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F439ZIY6  | 168MHz      | 2MB     | 256KB |
| [Microsoft Azure IoT Development Kit (MXChip AZ3166)](../boards/ststm32/mxchip_az3166.md#board-ststm32-mxchip-az3166) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G070RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431KB](../boards/ststm32/nucleo_g431kb.md#board-ststm32-nucleo-g431kb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G431KBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G431RBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [Nucleo G491RE](../boards/ststm32/nucleo_g491re.md#board-ststm32-nucleo-g491re)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G491RET6  | 170MHz      | 512KB   | 112KB |
| [RushUp Cloud-JAM](../boards/ststm32/cloud_jam.md#board-ststm32-cloud-jam)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [RushUp Cloud-JAM L4](../boards/ststm32/cloud_jam_l4.md#board-ststm32-cloud-jam-l4)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L476RGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32F3348DISCOVERY](../boards/ststm32/disco_f334c8.md#board-ststm32-disco-f334c8)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F334C8T6  | 72MHz       | 64KB    | 12KB  |
| [ST 32F401CDISCOVERY](../boards/ststm32/disco_f401vc.md#board-ststm32-disco-f401vc)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401VCT6  | 84MHz       | 256KB   | 64KB  |
| [ST 32F411EDISCOVERY](../boards/ststm32/disco_f411ve.md#board-ststm32-disco-f411ve)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411VET6  | 100MHz      | 512KB   | 128KB |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F429ZIT6  | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F469NIH6  | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F769NIH6  | 216MHz      | 2MB     | 512KB |
| [ST 32L0538DISCOVERY](../boards/ststm32/disco_l053c8.md#board-ststm32-disco-l053c8)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L053C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32L100DISCOVERY](../boards/ststm32/disco_l100rc.md#board-ststm32-disco-l100rc)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L100RCT6  | 32MHz       | 256KB   | 16KB  |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L496AGI6  | 80MHz       | 1MB     | 320KB |
| [ST B-G431B-ESC1 Discovery](../boards/ststm32/disco_b_g431b_esc1.md#board-ststm32-disco-b-g431b-esc1)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST NUCLEO-G031K8](../boards/ststm32/nucleo_g031k8.md#board-ststm32-nucleo-g031k8)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G031K8    | 64MHz       | 64KB    | 8KB   |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32C071RBT6  | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32C092RCT6  | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F031K6T6  | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F042K6](../boards/ststm32/nucleo_f042k6.md#board-ststm32-nucleo-f042k6)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F042K6T6  | 48MHz       | 32KB    | 6KB   |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F070RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F302R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F303ZE](../boards/ststm32/nucleo_f303ze.md#board-ststm32-nucleo-f303ze)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303ZET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F334R8](../boards/ststm32/nucleo_f334r8.md#board-ststm32-nucleo-f334r8)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F334R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F410RBT6  | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F439ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F722ZE](../boards/ststm32/nucleo_f722ze.md#board-ststm32-nucleo-f722ze)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F722ZET6  | 216MHz      | 512KB   | 256KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo G0B1RE](../boards/ststm32/nucleo_g0b1re.md#board-ststm32-nucleo-g0b1re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G0B1RET6  | 64MHz       | 512KB   | 144KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H745ZI-Q](../boards/ststm32/nucleo_h745zi_q.md#board-ststm32-nucleo-h745zi-q)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H745ZIT6  | 480MHz      | 1MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H753ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L010RB](../boards/ststm32/nucleo_l010rb.md#board-ststm32-nucleo-l010rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L010RBT6  | 32MHz       | 128KB   | 20KB  |
| [ST Nucleo L011K4](../boards/ststm32/nucleo_l011k4.md#board-ststm32-nucleo-l011k4)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L011K4T6  | 32MHz       | 16KB    | 2KB   |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L031K6T6  | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L053R8T6  | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L152RET6  | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L412KB](../boards/ststm32/nucleo_l412kb.md#board-ststm32-nucleo-l412kb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L412KBU6  | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L412RBT6P | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L452RE](../boards/ststm32/nucleo_l452re.md#board-ststm32-nucleo-l452re)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L486RG](../boards/ststm32/nucleo_l486rg.md#board-ststm32-nucleo-l486rg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L486RGT6  | 80MHz       | 1MB     | 128KB |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L496ZGT6P | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L552ZET6  | 80MHz       | 512KB   | 192KB |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32C011F6U6  | 48MHz       | 32KB    | 6KB   |
| [ST STM32C0316-DK Discovery Kit](../boards/ststm32/disco_c031c6.md#board-ststm32-disco-c031c6)                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST STM32F0308DISCOVERY](../boards/ststm32/disco_f030r8.md#board-ststm32-disco-f030r8)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F0DISCOVERY](../boards/ststm32/disco_f051r8.md#board-ststm32-disco-f051r8)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F051R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303VCT6  | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VGT6  | 168MHz      | 1MB     | 128KB |
| [ST STM32G071B Discovery](../boards/ststm32/disco_g071rb.md#board-ststm32-disco-g071rb)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [ST STM32L073Z-EVAL](../boards/ststm32/eval_l073z.md#board-ststm32-eval-l073z)                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L073VZT6  | 32MHz       | 192KB   | 20KB  |
| [ST STM32L4+ Discovery kit IoT node](../boards/ststm32/disco_l4s5i_iot01a.md#board-ststm32-disco-l4s5i-iot01a)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L4S5VIT6  | 80MHz       | 2MB     | 640KB |
| [ST STM32LDISCOVERY](../boards/ststm32/disco_l152rb.md#board-ststm32-disco-l152rb)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L152RBT6  | 32MHz       | 128KB   | 16KB  |
| [ST STM32VLDISCOVERY](../boards/ststm32/disco_f100rb.md#board-ststm32-disco-f100rb)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F100RBT6  | 24MHz       | 128KB   | 8KB   |
| [ST Sensor Node](../boards/ststm32/silica_sensor_node.md#board-ststm32-silica-sensor-node)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L476JG    | 80MHz       | 1MB     | 128KB |
| [STM32F7508-DK](../boards/ststm32/disco_f750n8.md#board-ststm32-disco-f750n8)                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F750N8H6  | 216MHz      | 64KB    | 340KB |
| [STM32H735G-DK Discovery kit](../boards/ststm32/disco_h735ig.md#board-ststm32-disco-h735ig)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H735IGK6  | 550MHz      | 1MB     | 432KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H747XIH6  | 400MHz      | 2MB     | 512KB |
| [Seeed Arch Max](../boards/ststm32/seeedArchMax.md#board-ststm32-seeedarchmax)                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6  | 168MHz      | 512KB   | 192KB |
| [Seeed Wio 3G](../boards/ststm32/wio_3g.md#board-ststm32-wio-3g)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F439VI    | 180MHz      | 2MB     | 256KB |
| [sakura.io Evaluation Board](../boards/ststm32/sakuraio_evb_01.md#board-ststm32-sakuraio-evb-01)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6  | 100MHz      | 1MB     | 128KB |
| [u-blox C030-R410M IoT](../boards/ststm32/ublox_c030_r410m.md#board-ststm32-ublox-c030-r410m)                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F437VG    | 180MHz      | 1MB     | 256KB |
| [u-blox ODIN-W2](../boards/ststm32/mtb_ublox_odin_w2.md#board-ststm32-mtb-ublox-odin-w2)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F439ZIY6  | 168MHz      | 2MB     | 256KB |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                           | Platform                                             | MCU           | Frequency   | Flash    | RAM     |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|---------------|-------------|----------|---------|
| [1Bitsy](../boards/ststm32/1bitsy_stm32f415rgt.md#board-ststm32-1bitsy-stm32f415rgt)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F415RGT  | 168MHz      | 1MB      | 128KB   |
| [3D Printer Controller](../boards/ststm32/armed_v1.md#board-ststm32-armed-v1)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 512KB    | 128KB   |
| [3D Printer control board](../boards/ststm32/rumba32_f446ve.md#board-ststm32-rumba32-f446ve)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446RET6 | 180MHz      | 512KB    | 128KB   |
| [96Boards Argonkey (STEVAL-MKI187V1)](../boards/ststm32/b96b_argonkey.md#board-ststm32-b96b-argonkey)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412CG   | 100MHz      | 1MB      | 256KB   |
| [96Boards Neonkey](../boards/ststm32/b96b_aerocore2.md#board-ststm32-b96b-aerocore2)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F427VIT6 | 168MHz      | 1.99MB   | 256KB   |
| [96Boards Neonkey](../boards/ststm32/b96b_neonkey.md#board-ststm32-b96b-neonkey)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411CE   | 100MHz      | 512KB    | 128KB   |
| [ACSIP S76S](../boards/ststm32/acsip_s76s.md#board-ststm32-acsip-s76s)                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L073RZ   | 32MHz       | 192KB    | 20KB    |
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F405RGT6 | 168MHz      | 1MB      | 128KB   |
| [AfroFlight Rev5 (8MHz)](../boards/ststm32/afroflight_f103cb.md#board-ststm32-afroflight-f103cb)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103CBT6 | 72MHz       | 128KB    | 20KB    |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 512KB    | 128KB   |
| [Black STM32F407VG](../boards/ststm32/black_f407vg.md#board-ststm32-black-f407vg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VGT6 | 168MHz      | 512KB    | 128KB   |
| [Black STM32F407ZE](../boards/ststm32/black_f407ze.md#board-ststm32-black-f407ze)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407ZET6 | 168MHz      | 512KB    | 128KB   |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407ZGT6 | 168MHz      | 1MB      | 128KB   |
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C8T6 | 72MHz       | 64KB     | 20KB    |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128)                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C8T6 | 72MHz       | 128KB    | 20KB    |
| [BlackPill F303CC](../boards/ststm32/robotdyn_blackpill_f303cc.md#board-ststm32-robotdyn-blackpill-f303cc)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303CCT6 | 72MHz       | 256KB    | 40KB    |
| [Blue STM32F407VE Mini](../boards/ststm32/blue_f407ve_mini.md#board-ststm32-blue-f407ve-mini)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 512KB    | 128KB   |
| [BluePill F103C6](../boards/ststm32/bluepill_f103c6.md#board-ststm32-bluepill-f103c6)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C6T6 | 72MHz       | 32KB     | 10KB    |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C8T6 | 72MHz       | 64KB     | 20KB    |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C8T6 | 72MHz       | 128KB    | 20KB    |
| [Blues Cygnet](../boards/ststm32/blues_cygnet.md#board-ststm32-blues-cygnet)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L433CCT6 | 80MHz       | 256KB    | 64KB    |
| [Blues Swan R5](../boards/ststm32/blues_swan_r5.md#board-ststm32-blues-swan-r5)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L4R5ZIY6 | 120MHz      | 2MB      | 640KB   |
| [BluesWireless Swan R5](../boards/ststm32/bw_swan_r5.md#board-ststm32-bw-swan-r5)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L4R5ZIY6 | 120MHz      | 2MB      | 640KB   |
| [Cicada-L082CZ](../boards/ststm32/cicada_l082cz.md#board-ststm32-cicada-l082cz)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L082CZY6 | 32MHz       | 192KB    | 20KB    |
| [Core board F401RCT6](../boards/ststm32/coreboard_f401rc.md#board-ststm32-coreboard-f401rc)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RCT6 | 84MHz       | 256KB    | 64KB    |
| [Cricket-L082CZ](../boards/ststm32/cricket_l082cz.md#board-ststm32-cricket-l082cz)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L082CZY6 | 32MHz       | 192KB    | 20KB    |
| [Demo F030F4](../boards/ststm32/demo_f030f4.md#board-ststm32-demo-f030f4)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F030F4P6 | 48MHz       | 16KB     | 4KB     |
| [DevEBox H743VITX](../boards/ststm32/devebox_h743vitx.md#board-ststm32-devebox-h743vitx)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H743VIT6 | 480MHz      | 2MB      | 512KB   |
| [DevEBox H750VBTX](../boards/ststm32/devebox_h750vbtx.md#board-ststm32-devebox-h750vbtx)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H750VBT6 | 480MHz      | 512KB    | 128KB   |
| [Econode-L082CZ](../boards/ststm32/econode_l082cz.md#board-ststm32-econode-l082cz)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L082CZY6 | 32MHz       | 192KB    | 20KB    |
| [Electrosmith Daisy](../boards/ststm32/electrosmith_daisy.md#board-ststm32-electrosmith-daisy)                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H750IBK6 | 400MHz      | 128KB    | 512KB   |
| [Electrosmith Daisy Patch SM](../boards/ststm32/electrosmith_daisy_patch_sm.md#board-ststm32-electrosmith-daisy-patch-sm)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H750IBK6 | 400MHz      | 128KB    | 512KB   |
| [Electrosmith Daisy Petal SM](../boards/ststm32/electrosmith_daisy_petal_sm.md#board-ststm32-electrosmith-daisy-petal-sm)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H750IBK6 | 400MHz      | 128KB    | 512KB   |
| [Elektor LoRa Node Core F072C8 (128 kB)](../boards/ststm32/elektor_f072cb.md#board-ststm32-elektor-f072cb)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F072C8T6 | 48MHz       | 128KB    | 16KB    |
| [Elektor LoRa Node Core F072C8 (64 kB)](../boards/ststm32/elektor_f072c8.md#board-ststm32-elektor-f072c8)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F072C8T6 | 48MHz       | 64KB     | 16KB    |
| [Espotel LoRa Module](../boards/ststm32/elmo_f411re.md#board-ststm32-elmo-f411re)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6 | 100MHz      | 512KB    | 128KB   |
| [F407VG](../boards/ststm32/diymore_f407vgt.md#board-ststm32-diymore-f407vgt)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VGT6 | 168MHz      | 1MB      | 128KB   |
| [FK407M1](../boards/ststm32/fk407m1.md#board-ststm32-fk407m1)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 512KB    | 128KB   |
| [FYSETC S6](../boards/ststm32/fysetc_s6.md#board-ststm32-fysetc-s6)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446VET6 | 168MHz      | 512KB    | 128KB   |
| [Gnat-L082CZ](../boards/ststm32/gnat_l082cz.md#board-ststm32-gnat-l082cz)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L082CZY6 | 32MHz       | 192KB    | 20KB    |
| [Grasshopper-L082CZ](../boards/ststm32/grasshopper_l082cz.md#board-ststm32-grasshopper-l082cz)                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L082CZY6 | 32MHz       | 192KB    | 20KB    |
| [M200 V2](../boards/ststm32/malyanm200_f070cb.md#board-ststm32-malyanm200-f070cb)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F070CBT6 | 48MHz       | 120KB    | 14.81KB |
| [M300](../boards/ststm32/malyanm300_f070cb.md#board-ststm32-malyanm300-f070cb)                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F070CBT6 | 48MHz       | 120KB    | 14.81KB |
| [MTS Dragonfly](../boards/ststm32/mts_dragonfly_f411re.md#board-ststm32-mts-dragonfly-f411re)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6 | 100MHz      | 512KB    | 128KB   |
| [Malyan M200 V1](../boards/ststm32/malyanm200_f103cb.md#board-ststm32-malyanm200-f103cb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103CBT6 | 72MHz       | 120KB    | 20KB    |
| [Maple](../boards/ststm32/maple.md#board-ststm32-maple)                                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RBT6 | 72MHz       | 108KB    | 17KB    |
| [Maple (RET6)](../boards/ststm32/maple_ret6.md#board-ststm32-maple-ret6)                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RET6 | 72MHz       | 256KB    | 48KB    |
| [Maple Mini Bootloader 2.0](../boards/ststm32/maple_mini_b20.md#board-ststm32-maple-mini-b20)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103CBT6 | 72MHz       | 120KB    | 20KB    |
| [Maple Mini Original](../boards/ststm32/maple_mini_origin.md#board-ststm32-maple-mini-origin)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103CBT6 | 72MHz       | 108KB    | 20KB    |
| [Microduino Core STM32 to Flash](../boards/ststm32/microduino32_flash.md#board-ststm32-microduino32-flash)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103CBT6 | 72MHz       | 105.47KB | 20KB    |
| [MultiTech mDot](../boards/ststm32/mts_mdot_f405rg.md#board-ststm32-mts-mdot-f405rg)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6 | 100MHz      | 512KB    | 128KB   |
| [MultiTech mDot F411](../boards/ststm32/mts_mdot_f411re.md#board-ststm32-mts-mdot-f411re)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6 | 100MHz      | 512KB    | 128KB   |
| [MultiTech xDot](../boards/ststm32/xdot_l151cc.md#board-ststm32-xdot-l151cc)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L151CCU6 | 32MHz       | 256KB    | 32KB    |
| [N2+](../boards/ststm32/netduino2plus.md#board-ststm32-netduino2plus)                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F405RGT6 | 168MHz      | 1MB      | 128KB   |
| [NAMote72](../boards/ststm32/mote_l152rc.md#board-ststm32-mote-l152rc)                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L152RC   | 32MHz       | 256KB    | 32KB    |
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RBT6 | 72MHz       | 128KB    | 20KB    |
| [Olimex OLIMEXINO-STM32F3](../boards/ststm32/olimexino_stm32f3.md#board-ststm32-olimexino-stm32f3)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303RCT6 | 72MHz       | 256KB    | 40KB    |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RBT6 | 72MHz       | 128KB    | 20KB    |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F405RGT6 | 168MHz      | 1MB      | 128KB   |
| [PYBSTICK26 Duino](../boards/ststm32/pybstick26_duino.md#board-ststm32-pybstick26-duino)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F072RB   | 48MHz       | 128KB    | 16KB    |
| [PYBStick 26 Pro](../boards/ststm32/pybstick26_pro.md#board-ststm32-pybstick26-pro)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412RE   | 100MHz      | 512KB    | 256KB   |
| [PYBStick Lite 26](../boards/ststm32/pybstick26_lite.md#board-ststm32-pybstick26-lite)                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CEU6 | 84MHz       | 512KB    | 96KB    |
| [PYBStick Standard 26](../boards/ststm32/pybstick26_std.md#board-ststm32-pybstick26-std)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411CEU6 | 100MHz      | 512KB    | 128KB   |
| [Piconomix PX-HER0](../boards/ststm32/piconomix_px_her0.md#board-ststm32-piconomix-px-her0)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L072RB   | 32MHz       | 128KB    | 20KB    |
| [PrntrBoard V2](../boards/ststm32/prntr_v2.md#board-ststm32-prntr-v2)                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 512KB    | 128KB   |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker.md#board-ststm32-rak811-tracker)                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L151RBT6 | 32MHz       | 128KB    | 16KB    |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker_32.md#board-ststm32-rak811-tracker-32)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L151RBT6 | 32MHz       | 128KB    | 32KB    |
| [RHF76 052](../boards/ststm32/rhf76_052.md#board-ststm32-rhf76-052)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L051C8T6 | 32MHz       | 64KB     | 8KB     |
| [RYMCU Nebula Pi F103VE (64k RAM. 512k Flash)](../boards/ststm32/rymcu_nebulapi_f103ve.md#board-ststm32-rymcu-nebulapi-f103ve) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VET6 | 72MHz       | 512KB    | 64KB    |
| [RYMCU STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/rymcu_f407ve.md#board-ststm32-rymcu-f407ve)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 502.23KB | 128KB   |
| [ST STM32G0316-DISCO](../boards/ststm32/disco_g031j6.md#board-ststm32-disco-g031j6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G031J6   | 64MHz       | 32KB     | 8KB     |
| [STEVAL-FCU001V1 Flight controller unit evaluation board](../boards/ststm32/steval_fcu001v1.md#board-ststm32-steval-fcu001v1)  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CCU6 | 84MHz       | 256KB    | 64KB    |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407ZGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407ZGT6 | 168MHz      | 1MB      | 128KB   |
| [STM3210C-EVAL](../boards/ststm32/eval_f107vc.md#board-ststm32-eval-f107vc)                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F107VCT6 | 72MHz       | 256KB    | 64KB    |
| [STM32373C-EVAL](../boards/ststm32/eval_f373vc.md#board-ststm32-eval-f373vc)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F373VCT6 | 72MHz       | 256KB    | 32KB    |
| [STM32F072-EVAL](../boards/ststm32/eval_f072vb.md#board-ststm32-eval-f072vb)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F072VBT6 | 48MHz       | 128KB    | 16KB    |
| [STM32F103C4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103C4.md#board-ststm32-genericstm32f103c4)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C4T6 | 72MHz       | 16KB     | 6KB     |
| [STM32F103C6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103C6.md#board-ststm32-genericstm32f103c6)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C6T6 | 72MHz       | 32KB     | 10KB    |
| [STM32F103C8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103C8.md#board-ststm32-genericstm32f103c8)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103C8T6 | 72MHz       | 64KB     | 20KB    |
| [STM32F103CB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103CB.md#board-ststm32-genericstm32f103cb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103CBT6 | 72MHz       | 128KB    | 20KB    |
| [STM32F103R4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103R4.md#board-ststm32-genericstm32f103r4)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103R4T6 | 72MHz       | 16KB     | 6KB     |
| [STM32F103R6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103R6.md#board-ststm32-genericstm32f103r6)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103R6T6 | 72MHz       | 32KB     | 10KB    |
| [STM32F103R8 (20k RAM. 64 Flash)](../boards/ststm32/genericSTM32F103R8.md#board-ststm32-genericstm32f103r8)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103R8T6 | 72MHz       | 64KB     | 20KB    |
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RBT6 | 72MHz       | 128KB    | 20KB    |
| [STM32F103RC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103RC.md#board-ststm32-genericstm32f103rc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RCT6 | 72MHz       | 256KB    | 48KB    |
| [STM32F103RD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103RD.md#board-ststm32-genericstm32f103rd)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RDT6 | 72MHz       | 384KB    | 64KB    |
| [STM32F103RE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103RE.md#board-ststm32-genericstm32f103re)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RET6 | 72MHz       | 512KB    | 64KB    |
| [STM32F103RF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103RF.md#board-ststm32-genericstm32f103rf)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RFT6 | 72MHz       | 768KB    | 96KB    |
| [STM32F103RG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103RG.md#board-ststm32-genericstm32f103rg)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RGT6 | 72MHz       | 1MB      | 96KB    |
| [STM32F103T4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103T4.md#board-ststm32-genericstm32f103t4)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103T4U6 | 72MHz       | 16KB     | 6KB     |
| [STM32F103T6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103T6.md#board-ststm32-genericstm32f103t6)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103T6U6 | 72MHz       | 32KB     | 10KB    |
| [STM32F103T8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103T8.md#board-ststm32-genericstm32f103t8)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103T8U6 | 72MHz       | 64KB     | 20KB    |
| [STM32F103TB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103TB.md#board-ststm32-genericstm32f103tb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103TBU6 | 72MHz       | 128KB    | 20KB    |
| [STM32F103V8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103V8.md#board-ststm32-genericstm32f103v8)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103V8T6 | 72MHz       | 64KB     | 20KB    |
| [STM32F103VB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103VB.md#board-ststm32-genericstm32f103vb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VBT6 | 72MHz       | 128KB    | 20KB    |
| [STM32F103VC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103VC.md#board-ststm32-genericstm32f103vc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VCT6 | 72MHz       | 256KB    | 48KB    |
| [STM32F103VD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103VD.md#board-ststm32-genericstm32f103vd)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VDT6 | 72MHz       | 384KB    | 64KB    |
| [STM32F103VE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103VE.md#board-ststm32-genericstm32f103ve)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VET6 | 72MHz       | 512KB    | 64KB    |
| [STM32F103VF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103VF.md#board-ststm32-genericstm32f103vf)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VFT6 | 72MHz       | 768KB    | 96KB    |
| [STM32F103VG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103VG.md#board-ststm32-genericstm32f103vg)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103VGT6 | 72MHz       | 1MB      | 96KB    |
| [STM32F103ZC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103ZC.md#board-ststm32-genericstm32f103zc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZCT6 | 72MHz       | 256KB    | 48KB    |
| [STM32F103ZD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103ZD.md#board-ststm32-genericstm32f103zd)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZDT6 | 72MHz       | 384KB    | 64KB    |
| [STM32F103ZE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103ZE.md#board-ststm32-genericstm32f103ze)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZET6 | 72MHz       | 512KB    | 64KB    |
| [STM32F103ZF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103ZF.md#board-ststm32-genericstm32f103zf)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZFT6 | 72MHz       | 768KB    | 96KB    |
| [STM32F103ZG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103ZG.md#board-ststm32-genericstm32f103zg)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZGT6 | 72MHz       | 1MB      | 96KB    |
| [STM32F303CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F303CB.md#board-ststm32-genericstm32f303cb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303CBT6 | 72MHz       | 128KB    | 32KB    |
| [STM32F373RC (32k RAM. 256k Flash)](../boards/ststm32/genericSTM32F373RC.md#board-ststm32-genericstm32f373rc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F373RCT6 | 72MHz       | 256KB    | 32KB    |
| [STM32F401CB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401CB.md#board-ststm32-genericstm32f401cb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CBU6 | 84MHz       | 128KB    | 64KB    |
| [STM32F401CC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401CC.md#board-ststm32-genericstm32f401cc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CCU6 | 84MHz       | 256KB    | 64KB    |
| [STM32F401CD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401CD.md#board-ststm32-genericstm32f401cd)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CDU6 | 84MHz       | 384KB    | 96KB    |
| [STM32F401CE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401CE.md#board-ststm32-genericstm32f401ce)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CEU6 | 84MHz       | 512KB    | 96KB    |
| [STM32F401RB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401RB.md#board-ststm32-genericstm32f401rb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RBT6 | 84MHz       | 128KB    | 64KB    |
| [STM32F401RC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401RC.md#board-ststm32-genericstm32f401rc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RCT6 | 84MHz       | 256KB    | 64KB    |
| [STM32F401RD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401RD.md#board-ststm32-genericstm32f401rd)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RDT6 | 84MHz       | 384KB    | 96KB    |
| [STM32F401RE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401RE.md#board-ststm32-genericstm32f401re)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401RET6 | 84MHz       | 512KB    | 96KB    |
| [STM32F405RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F405RG.md#board-ststm32-genericstm32f405rg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F405RGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32F407IG (192k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407IGT6.md#board-ststm32-genericstm32f407igt6)            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407IGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/genericSTM32F407VET6.md#board-ststm32-genericstm32f407vet6)             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VET6 | 168MHz      | 502.23KB | 128KB   |
| [STM32F407VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407VGT6.md#board-ststm32-genericstm32f407vgt6)            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407VGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32F410C8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410C8.md#board-ststm32-genericstm32f410c8)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F410C8T6 | 100MHz      | 64KB     | 32KB    |
| [STM32F410CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410CB.md#board-ststm32-genericstm32f410cb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F410CBT6 | 100MHz      | 128KB    | 32KB    |
| [STM32F410R8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410R8.md#board-ststm32-genericstm32f410r8)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F410R8T6 | 100MHz      | 64KB     | 32KB    |
| [STM32F410RB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410RB.md#board-ststm32-genericstm32f410rb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F410RBT6 | 100MHz      | 128KB    | 32KB    |
| [STM32F411CC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411CC.md#board-ststm32-genericstm32f411cc)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411CCU6 | 100MHz      | 256KB    | 128KB   |
| [STM32F411CE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411CE.md#board-ststm32-genericstm32f411ce)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411CEU6 | 100MHz      | 512KB    | 128KB   |
| [STM32F411RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411RC.md#board-ststm32-genericstm32f411rc)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RCT6 | 100MHz      | 256KB    | 128KB   |
| [STM32F411RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411RE.md#board-ststm32-genericstm32f411re)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411RET6 | 100MHz      | 512KB    | 128KB   |
| [STM32F412CE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412CE.md#board-ststm32-genericstm32f412ce)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412CEU6 | 100MHz      | 512KB    | 256KB   |
| [STM32F412CG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412CG.md#board-ststm32-genericstm32f412cg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412CGU6 | 100MHz      | 1MB      | 256KB   |
| [STM32F412RE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412RE.md#board-ststm32-genericstm32f412re)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412RET6 | 100MHz      | 512KB    | 256KB   |
| [STM32F412RG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412RG.md#board-ststm32-genericstm32f412rg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F412RGT6 | 100MHz      | 1MB      | 256KB   |
| [STM32F413CG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413CG.md#board-ststm32-genericstm32f413cg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F413CGU6 | 100MHz      | 1MB      | 320KB   |
| [STM32F413CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413CH.md#board-ststm32-genericstm32f413ch)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F413CHU6 | 100MHz      | 1.50MB   | 320KB   |
| [STM32F413RG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413RG.md#board-ststm32-genericstm32f413rg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F413RGT6 | 100MHz      | 1MB      | 320KB   |
| [STM32F413RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413RH.md#board-ststm32-genericstm32f413rh)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F413RHT6 | 100MHz      | 1.50MB   | 320KB   |
| [STM32F415RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F415RG.md#board-ststm32-genericstm32f415rg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F415RGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32F417VE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F417VE.md#board-ststm32-genericstm32f417ve)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F417VET6 | 168MHz      | 512KB    | 128KB   |
| [STM32F417VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F417VG.md#board-ststm32-genericstm32f417vg)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F417VGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32F423CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423CH.md#board-ststm32-genericstm32f423ch)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F423CHU6 | 100MHz      | 1.50MB   | 320KB   |
| [STM32F423RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423RH.md#board-ststm32-genericstm32f423rh)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F423RHT6 | 100MHz      | 1.50MB   | 320KB   |
| [STM32F446RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F446RC.md#board-ststm32-genericstm32f446rc)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446RCT6 | 180MHz      | 256KB    | 128KB   |
| [STM32F446RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F446RE.md#board-ststm32-genericstm32f446re)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446RET6 | 180MHz      | 512KB    | 128KB   |
| [STM32F4Stamp F405](../boards/ststm32/stm32f4stamp.md#board-ststm32-stm32f4stamp)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F405RGT6 | 168MHz      | 1MB      | 128KB   |
| [STM32G431CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32G431CB.md#board-ststm32-genericstm32g431cb)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G431CBU6 | 170MHz      | 128KB    | 32KB    |
| [STM32H750VBT6 (1024k RAM. 128k Flash)](../boards/ststm32/genericSTM32H750VB.md#board-ststm32-genericstm32h750vb)              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H750VBT6 | 480MHz      | 128KB    | 512KB   |
| [STorM32 BGC v1.31 RC](../boards/ststm32/storm32_v1_31_rc.md#board-ststm32-storm32-v1-31-rc)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103RCT6 | 72MHz       | 256KB    | 48KB    |
| [SensorTile.box](../boards/ststm32/steval_mksboxv1.md#board-ststm32-steval-mksboxv1)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L4R9ZI   | 120MHz      | 2MB      | 640KB   |
| [Sigma IC AGAFIA SG0](../boards/ststm32/agafia_sg0.md#board-ststm32-agafia-sg0)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G071RBT6 | 64MHz       | 128KB    | 36KB    |
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F405RGT6 | 168MHz      | 1MB      | 128KB   |
| [Sparky V1 F303](../boards/ststm32/sparky_v1.md#board-ststm32-sparky-v1)                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F303CCT6 | 72MHz       | 256KB    | 40KB    |
| [ThunderPack v1.0](../boards/ststm32/thunder_pack.md#board-ststm32-thunder-pack)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32L072KZ   | 32MHz       | 192KB    | 20KB    |
| [ThunderPack v1.1+](../boards/ststm32/thunder_pack_f411.md#board-ststm32-thunder-pack-f411)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411CEU6 | 100MHz      | 512KB    | 128KB   |
| [Tiny STM103T](../boards/ststm32/hy_tinystm103tb.md#board-ststm32-hy-tinystm103tb)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103TBU6 | 72MHz       | 128KB    | 20KB    |
| [VAkE v1.0](../boards/ststm32/vake_v1.md#board-ststm32-vake-v1)                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F446RET6 | 180MHz      | 512KB    | 128KB   |
| [VCCGND F103ZET6 Mini](../boards/ststm32/vccgnd_f103zet6.md#board-ststm32-vccgnd-f103zet6)                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZET6 | 72MHz       | 512KB    | 64KB    |
| [VCCGND F407ZGT6 Mini](../boards/ststm32/vccgnd_f407zg_mini.md#board-ststm32-vccgnd-f407zg-mini)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F407ZGT6 | 168MHz      | 1MB      | 128KB   |
| [Waveshare Open103Z](../boards/ststm32/waveshare_open103z.md#board-ststm32-waveshare-open103z)                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F103ZET6 | 72MHz       | 512KB    | 64KB    |
| [WeAct Studio BlackPill V2.0 (STM32F401CC)](../boards/ststm32/blackpill_f401cc.md#board-ststm32-blackpill-f401cc)              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CCU6 | 84MHz       | 256KB    | 64KB    |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce)              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F411CEU6 | 100MHz      | 512KB    | 128KB   |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce)              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F401CEU6 | 84MHz       | 512KB    | 96KB    |
| [WeAct Studio MiniSTM32H743VITX](../boards/ststm32/weact_mini_h743vitx.md#board-ststm32-weact-mini-h743vitx)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H743VIT6 | 480MHz      | 2MB      | 512KB   |
| [WeAct Studio MiniSTM32H750VBTX](../boards/ststm32/weact_mini_h750vbtx.md#board-ststm32-weact-mini-h750vbtx)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32H750VBT6 | 480MHz      | 512KB    | 128KB   |
| [WeAct Studio STM32G474 CoreBoard](../boards/ststm32/weact_g474ceu6.md#board-ststm32-weact-g474ceu6)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32G474CEU6 | 170MHz      | 512KB    | 128KB   |
| [Wraith V1 ESC](../boards/ststm32/wraith32_v1.md#board-ststm32-wraith32-v1)                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F051K6   | 48MHz       | 32KB     | 7.75KB  |
| [u-blox C030-N211 IoT Starter Kit](../boards/ststm32/ublox_c030_n211.md#board-ststm32-ublox-c030-n211)                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F437VG   | 180MHz      | 1MB      | 256KB   |
| [u-blox C030-U201 IoT Starter Kit](../boards/ststm32/ublox_c030_u201.md#board-ststm32-ublox-c030-u201)                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F437VG   | 180MHz      | 1MB      | 256KB   |
| [u-blox EVK-ODIN-W2](../boards/ststm32/ublox_evk_odin_w2.md#board-ststm32-ublox-evk-odin-w2)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | STM32F439ZIY6 | 168MHz      | 2MB      | 256KB   |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### 1BitSquared

| Name                                                                                 | Platform                                             | Debug    | MCU          | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [1Bitsy](../boards/ststm32/1bitsy_stm32f415rgt.md#board-ststm32-1bitsy-stm32f415rgt) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F415RGT | 168MHz      | 1MB     | 128KB |

### 96Boards

| Name                                                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [96Boards Argonkey (STEVAL-MKI187V1)](../boards/ststm32/b96b_argonkey.md#board-ststm32-b96b-argonkey) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412CG   | 100MHz      | 1MB     | 256KB |
| [96Boards B96B-F446VE](../boards/ststm32/b96b_f446ve.md#board-ststm32-b96b-f446ve)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446VET6 | 168MHz      | 512KB   | 128KB |
| [96Boards Neonkey](../boards/ststm32/b96b_aerocore2.md#board-ststm32-b96b-aerocore2)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F427VIT6 | 168MHz      | 1.99MB  | 256KB |
| [96Boards Neonkey](../boards/ststm32/b96b_neonkey.md#board-ststm32-b96b-neonkey)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CE   | 100MHz      | 512KB   | 128KB |

### ACSIP

| Name                                                                   | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [ACSIP S76S](../boards/ststm32/acsip_s76s.md#board-ststm32-acsip-s76s) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L073RZ | 32MHz       | 192KB   | 20KB  |

### Adafruit

| Name                                                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### AfroFlight

| Name                                                                                             | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [AfroFlight Rev5 (8MHz)](../boards/ststm32/afroflight_f103cb.md#board-ststm32-afroflight-f103cb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 128KB   | 20KB  |

### Airbot

| Name                                                                        | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|--------|
| [Wraith V1 ESC](../boards/ststm32/wraith32_v1.md#board-ststm32-wraith32-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F051K6 | 48MHz       | 32KB    | 7.75KB |

### Armed

| Name                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D Printer Controller](../boards/ststm32/armed_v1.md#board-ststm32-armed-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### Armstrap

| Name                                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Armstrap Eagle 1024](../boards/ststm32/armstrap_eagle1024.md#board-ststm32-armstrap-eagle1024) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F417VGT6 | 168MHz      | 1MB     | 192KB |
| [Armstrap Eagle 2048](../boards/ststm32/armstrap_eagle2048.md#board-ststm32-armstrap-eagle2048) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F427VIT6 | 168MHz      | 1.99MB  | 256KB |
| [Armstrap Eagle 512](../boards/ststm32/armstrap_eagle512.md#board-ststm32-armstrap-eagle512)    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### Avnet Silica

| Name                                                                                       | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [ST Sensor Node](../boards/ststm32/silica_sensor_node.md#board-ststm32-silica-sensor-node) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476JG | 80MHz       | 1MB     | 128KB |

### Big Tree Tech

| Name                                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Big Tree Tech EBB42 V1.1](../boards/ststm32/btt_ebb42_v1_1.md#board-ststm32-btt-ebb42-v1-1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G0B1RET6 | 64MHz       | 128KB   | 144KB |

### Blues

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Blues Cygnet](../boards/ststm32/blues_cygnet.md#board-ststm32-blues-cygnet)    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L433CCT6 | 80MHz       | 256KB   | 64KB  |
| [Blues Swan R5](../boards/ststm32/blues_swan_r5.md#board-ststm32-blues-swan-r5) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L4R5ZIY6 | 120MHz      | 2MB     | 640KB |

### BluesWireless

| Name                                                                              | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BluesWireless Swan R5](../boards/ststm32/bw_swan_r5.md#board-ststm32-bw-swan-r5) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L4R5ZIY6 | 120MHz      | 2MB     | 640KB |

### DevEBox

| Name                                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [DevEBox H743VITX](../boards/ststm32/devebox_h743vitx.md#board-ststm32-devebox-h743vitx) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H743VIT6 | 480MHz      | 2MB     | 512KB |
| [DevEBox H750VBTX](../boards/ststm32/devebox_h750vbtx.md#board-ststm32-devebox-h750vbtx) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750VBT6 | 480MHz      | 512KB   | 128KB |

### Diymore

| Name                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [F407VG](../boards/ststm32/diymore_f407vgt.md#board-ststm32-diymore-f407vgt) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VGT6 | 168MHz      | 1MB     | 128KB |

### Econode

| Name                                                                               | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Econode-L082CZ](../boards/ststm32/econode_l082cz.md#board-ststm32-econode-l082cz) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |

### Electrosmith

| Name                                                                                                                      | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Electrosmith Daisy](../boards/ststm32/electrosmith_daisy.md#board-ststm32-electrosmith-daisy)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |
| [Electrosmith Daisy Patch SM](../boards/ststm32/electrosmith_daisy_patch_sm.md#board-ststm32-electrosmith-daisy-patch-sm) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |
| [Electrosmith Daisy Petal SM](../boards/ststm32/electrosmith_daisy_petal_sm.md#board-ststm32-electrosmith-daisy-petal-sm) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |

### Elektor

| Name                                                                                                       | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Elektor LoRa Node Core F072C8 (128 kB)](../boards/ststm32/elektor_f072cb.md#board-ststm32-elektor-f072cb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F072C8T6 | 48MHz       | 128KB   | 16KB  |
| [Elektor LoRa Node Core F072C8 (64 kB)](../boards/ststm32/elektor_f072c8.md#board-ststm32-elektor-f072c8)  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F072C8T6 | 48MHz       | 64KB    | 16KB  |

### Espotel

| Name                                                                              | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Espotel LoRa Module](../boards/ststm32/elmo_f411re.md#board-ststm32-elmo-f411re) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |

### FYSETC

| Name                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [FYSETC S6](../boards/ststm32/fysetc_s6.md#board-ststm32-fysetc-s6) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F446VET6 | 168MHz      | 512KB   | 128KB |

### Generic

| Name                                                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash    | RAM   |
|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 64KB     | 20KB  |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128)             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 128KB    | 20KB  |
| [BluePill F103C6](../boards/ststm32/bluepill_f103c6.md#board-ststm32-bluepill-f103c6)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C6T6 | 72MHz       | 32KB     | 10KB  |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 64KB     | 20KB  |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 128KB    | 20KB  |
| [Demo F030F4](../boards/ststm32/demo_f030f4.md#board-ststm32-demo-f030f4)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F030F4P6 | 48MHz       | 16KB     | 4KB   |
| [FK407M1](../boards/ststm32/fk407m1.md#board-ststm32-fk407m1)                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 512KB    | 128KB |
| [STM32F103C4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103C4.md#board-ststm32-genericstm32f103c4)         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C4T6 | 72MHz       | 16KB     | 6KB   |
| [STM32F103C6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103C6.md#board-ststm32-genericstm32f103c6)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C6T6 | 72MHz       | 32KB     | 10KB  |
| [STM32F103C8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103C8.md#board-ststm32-genericstm32f103c8)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103CB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103CB.md#board-ststm32-genericstm32f103cb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103R4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103R4.md#board-ststm32-genericstm32f103r4)         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103R4T6 | 72MHz       | 16KB     | 6KB   |
| [STM32F103R6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103R6.md#board-ststm32-genericstm32f103r6)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103R6T6 | 72MHz       | 32KB     | 10KB  |
| [STM32F103R8 (20k RAM. 64 Flash)](../boards/ststm32/genericSTM32F103R8.md#board-ststm32-genericstm32f103r8)         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103R8T6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103RC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103RC.md#board-ststm32-genericstm32f103rc)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RCT6 | 72MHz       | 256KB    | 48KB  |
| [STM32F103RD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103RD.md#board-ststm32-genericstm32f103rd)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RDT6 | 72MHz       | 384KB    | 64KB  |
| [STM32F103RE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103RE.md#board-ststm32-genericstm32f103re)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RET6 | 72MHz       | 512KB    | 64KB  |
| [STM32F103RF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103RF.md#board-ststm32-genericstm32f103rf)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RFT6 | 72MHz       | 768KB    | 96KB  |
| [STM32F103RG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103RG.md#board-ststm32-genericstm32f103rg)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RGT6 | 72MHz       | 1MB      | 96KB  |
| [STM32F103T4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103T4.md#board-ststm32-genericstm32f103t4)         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103T4U6 | 72MHz       | 16KB     | 6KB   |
| [STM32F103T6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103T6.md#board-ststm32-genericstm32f103t6)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103T6U6 | 72MHz       | 32KB     | 10KB  |
| [STM32F103T8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103T8.md#board-ststm32-genericstm32f103t8)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103T8U6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103TB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103TB.md#board-ststm32-genericstm32f103tb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103TBU6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103V8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103V8.md#board-ststm32-genericstm32f103v8)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103V8T6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103VB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103VB.md#board-ststm32-genericstm32f103vb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VBT6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103VC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103VC.md#board-ststm32-genericstm32f103vc)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VCT6 | 72MHz       | 256KB    | 48KB  |
| [STM32F103VD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103VD.md#board-ststm32-genericstm32f103vd)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VDT6 | 72MHz       | 384KB    | 64KB  |
| [STM32F103VE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103VE.md#board-ststm32-genericstm32f103ve)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VET6 | 72MHz       | 512KB    | 64KB  |
| [STM32F103VF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103VF.md#board-ststm32-genericstm32f103vf)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VFT6 | 72MHz       | 768KB    | 96KB  |
| [STM32F103VG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103VG.md#board-ststm32-genericstm32f103vg)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VGT6 | 72MHz       | 1MB      | 96KB  |
| [STM32F103ZC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103ZC.md#board-ststm32-genericstm32f103zc)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZCT6 | 72MHz       | 256KB    | 48KB  |
| [STM32F103ZD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103ZD.md#board-ststm32-genericstm32f103zd)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZDT6 | 72MHz       | 384KB    | 64KB  |
| [STM32F103ZE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103ZE.md#board-ststm32-genericstm32f103ze)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZET6 | 72MHz       | 512KB    | 64KB  |
| [STM32F103ZF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103ZF.md#board-ststm32-genericstm32f103zf)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZFT6 | 72MHz       | 768KB    | 96KB  |
| [STM32F103ZG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103ZG.md#board-ststm32-genericstm32f103zg)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZGT6 | 72MHz       | 1MB      | 96KB  |
| [STM32F303CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F303CB.md#board-ststm32-genericstm32f303cb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F303CBT6 | 72MHz       | 128KB    | 32KB  |
| [STM32F373RC (32k RAM. 256k Flash)](../boards/ststm32/genericSTM32F373RC.md#board-ststm32-genericstm32f373rc)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F373RCT6 | 72MHz       | 256KB    | 32KB  |
| [STM32F401CB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401CB.md#board-ststm32-genericstm32f401cb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CBU6 | 84MHz       | 128KB    | 64KB  |
| [STM32F401CC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401CC.md#board-ststm32-genericstm32f401cc)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CCU6 | 84MHz       | 256KB    | 64KB  |
| [STM32F401CD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401CD.md#board-ststm32-genericstm32f401cd)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CDU6 | 84MHz       | 384KB    | 96KB  |
| [STM32F401CE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401CE.md#board-ststm32-genericstm32f401ce)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CEU6 | 84MHz       | 512KB    | 96KB  |
| [STM32F401RB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401RB.md#board-ststm32-genericstm32f401rb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401RBT6 | 84MHz       | 128KB    | 64KB  |
| [STM32F401RC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401RC.md#board-ststm32-genericstm32f401rc)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401RCT6 | 84MHz       | 256KB    | 64KB  |
| [STM32F401RD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401RD.md#board-ststm32-genericstm32f401rd)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401RDT6 | 84MHz       | 384KB    | 96KB  |
| [STM32F401RE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401RE.md#board-ststm32-genericstm32f401re)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401RET6 | 84MHz       | 512KB    | 96KB  |
| [STM32F405RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F405RG.md#board-ststm32-genericstm32f405rg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F407IG (192k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407IGT6.md#board-ststm32-genericstm32f407igt6) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407IGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/genericSTM32F407VET6.md#board-ststm32-genericstm32f407vet6)  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 502.23KB | 128KB |
| [STM32F407VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407VGT6.md#board-ststm32-genericstm32f407vgt6) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F410C8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410C8.md#board-ststm32-genericstm32f410c8)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F410C8T6 | 100MHz      | 64KB     | 32KB  |
| [STM32F410CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410CB.md#board-ststm32-genericstm32f410cb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F410CBT6 | 100MHz      | 128KB    | 32KB  |
| [STM32F410R8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410R8.md#board-ststm32-genericstm32f410r8)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F410R8T6 | 100MHz      | 64KB     | 32KB  |
| [STM32F410RB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410RB.md#board-ststm32-genericstm32f410rb)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F410RBT6 | 100MHz      | 128KB    | 32KB  |
| [STM32F411CC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411CC.md#board-ststm32-genericstm32f411cc)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CCU6 | 100MHz      | 256KB    | 128KB |
| [STM32F411CE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411CE.md#board-ststm32-genericstm32f411ce)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB    | 128KB |
| [STM32F411RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411RC.md#board-ststm32-genericstm32f411rc)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RCT6 | 100MHz      | 256KB    | 128KB |
| [STM32F411RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411RE.md#board-ststm32-genericstm32f411re)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RET6 | 100MHz      | 512KB    | 128KB |
| [STM32F412CE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412CE.md#board-ststm32-genericstm32f412ce)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412CEU6 | 100MHz      | 512KB    | 256KB |
| [STM32F412CG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412CG.md#board-ststm32-genericstm32f412cg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412CGU6 | 100MHz      | 1MB      | 256KB |
| [STM32F412RE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412RE.md#board-ststm32-genericstm32f412re)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412RET6 | 100MHz      | 512KB    | 256KB |
| [STM32F412RG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412RG.md#board-ststm32-genericstm32f412rg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412RGT6 | 100MHz      | 1MB      | 256KB |
| [STM32F413CG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413CG.md#board-ststm32-genericstm32f413cg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F413CGU6 | 100MHz      | 1MB      | 320KB |
| [STM32F413CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413CH.md#board-ststm32-genericstm32f413ch)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F413CHU6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F413RG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413RG.md#board-ststm32-genericstm32f413rg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F413RGT6 | 100MHz      | 1MB      | 320KB |
| [STM32F413RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413RH.md#board-ststm32-genericstm32f413rh)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F413RHT6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F415RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F415RG.md#board-ststm32-genericstm32f415rg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F415RGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F417VE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F417VE.md#board-ststm32-genericstm32f417ve)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F417VET6 | 168MHz      | 512KB    | 128KB |
| [STM32F417VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F417VG.md#board-ststm32-genericstm32f417vg)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F417VGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F423CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423CH.md#board-ststm32-genericstm32f423ch)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F423CHU6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F423RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423RH.md#board-ststm32-genericstm32f423rh)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F423RHT6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F446RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F446RC.md#board-ststm32-genericstm32f446rc)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F446RCT6 | 180MHz      | 256KB    | 128KB |
| [STM32F446RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F446RE.md#board-ststm32-genericstm32f446re)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F446RET6 | 180MHz      | 512KB    | 128KB |
| [STM32F4Stamp F405](../boards/ststm32/stm32f4stamp.md#board-ststm32-stm32f4stamp)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB      | 128KB |
| [STM32H750VBT6 (1024k RAM. 128k Flash)](../boards/ststm32/genericSTM32H750VB.md#board-ststm32-genericstm32h750vb)   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750VBT6 | 480MHz      | 128KB    | 512KB |

### HY

| Name                                                                               | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Tiny STM103T](../boards/ststm32/hy_tinystm103tb.md#board-ststm32-hy-tinystm103tb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103TBU6 | 72MHz       | 128KB   | 20KB  |

### LeafLabs

| Name                                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Maple](../boards/ststm32/maple.md#board-ststm32-maple)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 108KB   | 17KB  |
| [Maple (RET6)](../boards/ststm32/maple_ret6.md#board-ststm32-maple-ret6)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RET6 | 72MHz       | 256KB   | 48KB  |
| [Maple Mini Bootloader 2.0](../boards/ststm32/maple_mini_b20.md#board-ststm32-maple-mini-b20) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 120KB   | 20KB  |
| [Maple Mini Original](../boards/ststm32/maple_mini_origin.md#board-ststm32-maple-mini-origin) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 108KB   | 20KB  |

### Leafony Systems

| Name                                                                                 | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Leafony Systems AP03](../boards/ststm32/leafony_ap03.md#board-ststm32-leafony-ap03) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L452RET6 | 80MHz       | 512KB   | 160KB |

### MXChip

| Name                                                                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Microsoft Azure IoT Development Kit (MXChip AZ3166)](../boards/ststm32/mxchip_az3166.md#board-ststm32-mxchip-az3166) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6 | 100MHz      | 1MB     | 256KB |

### Malyan

| Name                                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM     |
|------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|---------|
| [M200 V2](../boards/ststm32/malyanm200_f070cb.md#board-ststm32-malyanm200-f070cb)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F070CBT6 | 48MHz       | 120KB   | 14.81KB |
| [M300](../boards/ststm32/malyanm300_f070cb.md#board-ststm32-malyanm300-f070cb)           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F070CBT6 | 48MHz       | 120KB   | 14.81KB |
| [Malyan M200 V1](../boards/ststm32/malyanm200_f103cb.md#board-ststm32-malyanm200-f103cb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 120KB   | 20KB    |

### Microduino

| Name                                                                                                       | Platform                                             | Debug    | MCU           | Frequency   | Flash    | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [Microduino Core STM32 to Flash](../boards/ststm32/microduino32_flash.md#board-ststm32-microduino32-flash) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 105.47KB | 20KB  |

### MultiTech

| Name                                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [MTS Dragonfly](../boards/ststm32/mts_dragonfly_f411re.md#board-ststm32-mts-dragonfly-f411re) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech mDot](../boards/ststm32/mts_mdot_f405rg.md#board-ststm32-mts-mdot-f405rg)          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech mDot F411](../boards/ststm32/mts_mdot_f411re.md#board-ststm32-mts-mdot-f411re)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech xDot](../boards/ststm32/xdot_l151cc.md#board-ststm32-xdot-l151cc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L151CCU6 | 32MHz       | 256KB   | 32KB  |

### Netduino

| Name                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [N2+](../boards/ststm32/netduino2plus.md#board-ststm32-netduino2plus) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### Olimex

| Name                                                                                               | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex OLIMEXINO-STM32F3](../boards/ststm32/olimexino_stm32f3.md#board-ststm32-olimexino-stm32f3) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F303RCT6 | 72MHz       | 256KB   | 40KB  |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### PYBStick

| Name                                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [PYBSTICK26 Duino](../boards/ststm32/pybstick26_duino.md#board-ststm32-pybstick26-duino) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F072RB   | 48MHz       | 128KB   | 16KB  |
| [PYBStick 26 Pro](../boards/ststm32/pybstick26_pro.md#board-ststm32-pybstick26-pro)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412RE   | 100MHz      | 512KB   | 256KB |
| [PYBStick Lite 26](../boards/ststm32/pybstick26_lite.md#board-ststm32-pybstick26-lite)   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |
| [PYBStick Standard 26](../boards/ststm32/pybstick26_std.md#board-ststm32-pybstick26-std) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |

### Piconomix

| Name                                                                                        | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Piconomix PX-HER0](../boards/ststm32/piconomix_px_her0.md#board-ststm32-piconomix-px-her0) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L072RB | 32MHz       | 128KB   | 20KB  |

### PrntrBoard

| Name                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [PrntrBoard V2](../boards/ststm32/prntr_v2.md#board-ststm32-prntr-v2) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### RAK

| Name                                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker.md#board-ststm32-rak811-tracker)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L151RBT6 | 32MHz       | 128KB   | 16KB  |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker_32.md#board-ststm32-rak811-tracker-32) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L151RBT6 | 32MHz       | 128KB   | 32KB  |

### RUMBA

| Name                                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D Printer control board](../boards/ststm32/rumba32_f446ve.md#board-ststm32-rumba32-f446ve) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F446RET6 | 180MHz      | 512KB   | 128KB |

### RYMCU

| Name                                                                                                                           | Platform                                             | Debug    | MCU           | Frequency   | Flash    | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [RYMCU Nebula Pi F103VE (64k RAM. 512k Flash)](../boards/ststm32/rymcu_nebulapi_f103ve.md#board-ststm32-rymcu-nebulapi-f103ve) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103VET6 | 72MHz       | 512KB    | 64KB  |
| [RYMCU STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/rymcu_f407ve.md#board-ststm32-rymcu-f407ve)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 502.23KB | 128KB |

### RemRam

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D printer controller](../boards/ststm32/remram_v1.md#board-ststm32-remram-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F765VIT6 | 216MHz      | 2MB     | 512KB |

### RobotDyn

| Name                                                                                                       | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BlackPill F303CC](../boards/ststm32/robotdyn_blackpill_f303cc.md#board-ststm32-robotdyn-blackpill-f303cc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F303CCT6 | 72MHz       | 256KB   | 40KB  |

### RushUp

| Name                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [RushUp Cloud-JAM](../boards/ststm32/cloud_jam.md#board-ststm32-cloud-jam)          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401RET6 | 84MHz       | 512KB   | 96KB  |
| [RushUp Cloud-JAM L4](../boards/ststm32/cloud_jam_l4.md#board-ststm32-cloud-jam-l4) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476RGT6 | 80MHz       | 1MB     | 128KB |

### ST

| Name                                                                                                                          | Platform                                             | Debug    | MCU            | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [32F412GDISCOVERY](../boards/ststm32/disco_f412zg.md#board-ststm32-disco-f412zg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [32F723EDISCOVERY](../boards/ststm32/disco_f723ie.md#board-ststm32-disco-f723ie)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F723IEK6  | 216MHz      | 512KB   | 192KB |
| [3DP001V1 Evaluation board for 3D printer](../boards/ststm32/st3dp001_eval.md#board-ststm32-st3dp001-eval)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401VET6  | 84MHz       | 512KB   | 96KB  |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407VG](../boards/ststm32/black_f407vg.md#board-ststm32-black-f407vg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VGT6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZE](../boards/ststm32/black_f407ze.md#board-ststm32-black-f407ze)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [Blue STM32F407VE Mini](../boards/ststm32/blue_f407ve_mini.md#board-ststm32-blue-f407ve-mini)                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Core board F401RCT6](../boards/ststm32/coreboard_f401rc.md#board-ststm32-coreboard-f401rc)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401RCT6  | 84MHz       | 256KB   | 64KB  |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G070RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431KB](../boards/ststm32/nucleo_g431kb.md#board-ststm32-nucleo-g431kb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431KBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431RBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [Nucleo G491RE](../boards/ststm32/nucleo_g491re.md#board-ststm32-nucleo-g491re)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G491RET6  | 170MHz      | 512KB   | 112KB |
| [RHF76 052](../boards/ststm32/rhf76_052.md#board-ststm32-rhf76-052)                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L051C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32F3348DISCOVERY](../boards/ststm32/disco_f334c8.md#board-ststm32-disco-f334c8)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F334C8T6  | 72MHz       | 64KB    | 12KB  |
| [ST 32F401CDISCOVERY](../boards/ststm32/disco_f401vc.md#board-ststm32-disco-f401vc)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401VCT6  | 84MHz       | 256KB   | 64KB  |
| [ST 32F411EDISCOVERY](../boards/ststm32/disco_f411ve.md#board-ststm32-disco-f411ve)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411VET6  | 100MHz      | 512KB   | 128KB |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F469NIH6  | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F769NIH6  | 216MHz      | 2MB     | 512KB |
| [ST 32L0538DISCOVERY](../boards/ststm32/disco_l053c8.md#board-ststm32-disco-l053c8)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L053C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32L100DISCOVERY](../boards/ststm32/disco_l100rc.md#board-ststm32-disco-l100rc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L100RCT6  | 32MHz       | 256KB   | 16KB  |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496AGI6  | 80MHz       | 1MB     | 320KB |
| [ST B-G431B-ESC1 Discovery](../boards/ststm32/disco_b_g431b_esc1.md#board-ststm32-disco-b-g431b-esc1)                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST NUCLEO-G031K8](../boards/ststm32/nucleo_g031k8.md#board-ststm32-nucleo-g031k8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G031K8    | 64MHz       | 64KB    | 8KB   |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C071RBT6  | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C092RCT6  | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F031K6T6  | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F042K6](../boards/ststm32/nucleo_f042k6.md#board-ststm32-nucleo-f042k6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F042K6T6  | 48MHz       | 32KB    | 6KB   |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F070RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F302R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F303ZE](../boards/ststm32/nucleo_f303ze.md#board-ststm32-nucleo-f303ze)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303ZET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F334R8](../boards/ststm32/nucleo_f334r8.md#board-ststm32-nucleo-f334r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F334R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F410RBT6  | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F722ZE](../boards/ststm32/nucleo_f722ze.md#board-ststm32-nucleo-f722ze)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F722ZET6  | 216MHz      | 512KB   | 256KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo G0B1RE](../boards/ststm32/nucleo_g0b1re.md#board-ststm32-nucleo-g0b1re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G0B1RET6  | 64MHz       | 512KB   | 144KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H745ZI-Q](../boards/ststm32/nucleo_h745zi_q.md#board-ststm32-nucleo-h745zi-q)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H745ZIT6  | 480MHz      | 1MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H753ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L010RB](../boards/ststm32/nucleo_l010rb.md#board-ststm32-nucleo-l010rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L010RBT6  | 32MHz       | 128KB   | 20KB  |
| [ST Nucleo L011K4](../boards/ststm32/nucleo_l011k4.md#board-ststm32-nucleo-l011k4)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L011K4T6  | 32MHz       | 16KB    | 2KB   |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L031K6T6  | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L053R8T6  | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L152RET6  | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L412KB](../boards/ststm32/nucleo_l412kb.md#board-ststm32-nucleo-l412kb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L412KBU6  | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L412RBT6P | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L452RE](../boards/ststm32/nucleo_l452re.md#board-ststm32-nucleo-l452re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L486RG](../boards/ststm32/nucleo_l486rg.md#board-ststm32-nucleo-l486rg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L486RGT6  | 80MHz       | 1MB     | 128KB |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6P | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L552ZET6  | 80MHz       | 512KB   | 192KB |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C011F6U6  | 48MHz       | 32KB    | 6KB   |
| [ST STM32C0316-DK Discovery Kit](../boards/ststm32/disco_c031c6.md#board-ststm32-disco-c031c6)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST STM32F0308DISCOVERY](../boards/ststm32/disco_f030r8.md#board-ststm32-disco-f030r8)                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F0DISCOVERY](../boards/ststm32/disco_f051r8.md#board-ststm32-disco-f051r8)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F051R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303VCT6  | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F407VGT6  | 168MHz      | 1MB     | 128KB |
| [ST STM32G0316-DISCO](../boards/ststm32/disco_g031j6.md#board-ststm32-disco-g031j6)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G031J6    | 64MHz       | 32KB    | 8KB   |
| [ST STM32G071B Discovery](../boards/ststm32/disco_g071rb.md#board-ststm32-disco-g071rb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [ST STM32L073Z-EVAL](../boards/ststm32/eval_l073z.md#board-ststm32-eval-l073z)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L073VZT6  | 32MHz       | 192KB   | 20KB  |
| [ST STM32L4+ Discovery kit IoT node](../boards/ststm32/disco_l4s5i_iot01a.md#board-ststm32-disco-l4s5i-iot01a)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L4S5VIT6  | 80MHz       | 2MB     | 640KB |
| [ST STM32LDISCOVERY](../boards/ststm32/disco_l152rb.md#board-ststm32-disco-l152rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L152RBT6  | 32MHz       | 128KB   | 16KB  |
| [ST STM32VLDISCOVERY](../boards/ststm32/disco_f100rb.md#board-ststm32-disco-f100rb)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F100RBT6  | 24MHz       | 128KB   | 8KB   |
| [STEVAL-FCU001V1 Flight controller unit evaluation board](../boards/ststm32/steval_fcu001v1.md#board-ststm32-steval-fcu001v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CCU6  | 84MHz       | 256KB   | 64KB  |
| [STM3210C-EVAL](../boards/ststm32/eval_f107vc.md#board-ststm32-eval-f107vc)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F107VCT6  | 72MHz       | 256KB   | 64KB  |
| [STM32373C-EVAL](../boards/ststm32/eval_f373vc.md#board-ststm32-eval-f373vc)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F373VCT6  | 72MHz       | 256KB   | 32KB  |
| [STM32F072-EVAL](../boards/ststm32/eval_f072vb.md#board-ststm32-eval-f072vb)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F072VBT6  | 48MHz       | 128KB   | 16KB  |
| [STM32F7508-DK](../boards/ststm32/disco_f750n8.md#board-ststm32-disco-f750n8)                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F750N8H6  | 216MHz      | 64KB    | 340KB |
| [STM32G431CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32G431CB.md#board-ststm32-genericstm32g431cb)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [STM32H735G-DK Discovery kit](../boards/ststm32/disco_h735ig.md#board-ststm32-disco-h735ig)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H735IGK6  | 550MHz      | 1MB     | 432KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H747XIH6  | 400MHz      | 2MB     | 512KB |
| [SensorTile.box](../boards/ststm32/steval_mksboxv1.md#board-ststm32-steval-mksboxv1)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L4R9ZI    | 120MHz      | 2MB     | 640KB |

### STorM32

| Name                                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [STorM32 BGC v1.31 RC](../boards/ststm32/storm32_v1_31_rc.md#board-ststm32-storm32-v1-31-rc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RCT6 | 72MHz       | 256KB   | 48KB  |

### SeeedStudio

| Name                                                                           | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Seeed Arch Max](../boards/ststm32/seeedArchMax.md#board-ststm32-seeedarchmax) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F407VET6 | 168MHz      | 512KB   | 192KB |
| [Seeed Wio 3G](../boards/ststm32/wio_3g.md#board-ststm32-wio-3g)               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439VI   | 180MHz      | 2MB     | 256KB |

### Semtech

| Name                                                                   | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [NAMote72](../boards/ststm32/mote_l152rc.md#board-ststm32-mote-l152rc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L152RC | 32MHz       | 256KB   | 32KB  |

### Sigma IC

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Sigma IC AGAFIA SG0](../boards/ststm32/agafia_sg0.md#board-ststm32-agafia-sg0) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G071RBT6 | 64MHz       | 128KB   | 36KB  |

### SparkFun

| Name                                                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### TauLabs

| Name                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Sparky V1 F303](../boards/ststm32/sparky_v1.md#board-ststm32-sparky-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F303CCT6 | 72MHz       | 256KB   | 40KB  |

### ThunderPack

| Name                                                                                        | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [ThunderPack v1.0](../boards/ststm32/thunder_pack.md#board-ststm32-thunder-pack)            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L072KZ   | 32MHz       | 192KB   | 20KB  |
| [ThunderPack v1.1+](../boards/ststm32/thunder_pack_f411.md#board-ststm32-thunder-pack-f411) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |

### Tlera Corporation

| Name                                                                                           | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Cicada-L082CZ](../boards/ststm32/cicada_l082cz.md#board-ststm32-cicada-l082cz)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Cricket-L082CZ](../boards/ststm32/cricket_l082cz.md#board-ststm32-cricket-l082cz)             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Gnat-L082CZ](../boards/ststm32/gnat_l082cz.md#board-ststm32-gnat-l082cz)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Grasshopper-L082CZ](../boards/ststm32/grasshopper_l082cz.md#board-ststm32-grasshopper-l082cz) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |

### VAE

| Name                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [VAkE v1.0](../boards/ststm32/vake_v1.md#board-ststm32-vake-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F446RET6 | 180MHz      | 512KB   | 128KB |

### VCCGND

| Name                                                                                             | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [VCCGND F103ZET6 Mini](../boards/ststm32/vccgnd_f103zet6.md#board-ststm32-vccgnd-f103zet6)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZET6 | 72MHz       | 512KB   | 64KB  |
| [VCCGND F407ZGT6 Mini](../boards/ststm32/vccgnd_f407zg_mini.md#board-ststm32-vccgnd-f407zg-mini) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### Waveshare

| Name                                                                                           | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Waveshare Open103Z](../boards/ststm32/waveshare_open103z.md#board-ststm32-waveshare-open103z) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZET6 | 72MHz       | 512KB   | 64KB  |

### WeAct Studio

| Name                                                                                                              | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WeAct Studio BlackPill V2.0 (STM32F401CC)](../boards/ststm32/blackpill_f401cc.md#board-ststm32-blackpill-f401cc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CCU6 | 84MHz       | 256KB   | 64KB  |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |
| [WeAct Studio MiniSTM32H743VITX](../boards/ststm32/weact_mini_h743vitx.md#board-ststm32-weact-mini-h743vitx)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H743VIT6 | 480MHz      | 2MB     | 512KB |
| [WeAct Studio MiniSTM32H750VBTX](../boards/ststm32/weact_mini_h750vbtx.md#board-ststm32-weact-mini-h750vbtx)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750VBT6 | 480MHz      | 512KB   | 128KB |
| [WeAct Studio STM32G474 CoreBoard](../boards/ststm32/weact_g474ceu6.md#board-ststm32-weact-g474ceu6)              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G474CEU6 | 170MHz      | 512KB   | 128KB |

### rhomb.io

| Name                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [L476DMW1K](../boards/ststm32/rhombio_l476dmw1k.md#board-ststm32-rhombio-l476dmw1k) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476VGT6 | 80MHz       | 1MB     | 128KB |

### sakura.io

| Name                                                                                             | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [sakura.io Evaluation Board](../boards/ststm32/sakuraio_evb_01.md#board-ststm32-sakuraio-evb-01) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411RET6 | 100MHz      | 1MB     | 128KB |

### u-blox

| Name                                                                                                   | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Mbed Connect Cloud](../boards/ststm32/mbed_connect_odin.md#board-ststm32-mbed-connect-odin)           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439ZIY6 | 168MHz      | 2MB     | 256KB |
| [u-blox C030-N211 IoT Starter Kit](../boards/ststm32/ublox_c030_n211.md#board-ststm32-ublox-c030-n211) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F437VG   | 180MHz      | 1MB     | 256KB |
| [u-blox C030-R410M IoT](../boards/ststm32/ublox_c030_r410m.md#board-ststm32-ublox-c030-r410m)          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F437VG   | 180MHz      | 1MB     | 256KB |
| [u-blox C030-U201 IoT Starter Kit](../boards/ststm32/ublox_c030_u201.md#board-ststm32-ublox-c030-u201) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F437VG   | 180MHz      | 1MB     | 256KB |
| [u-blox EVK-ODIN-W2](../boards/ststm32/ublox_evk_odin_w2.md#board-ststm32-ublox-evk-odin-w2)           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F439ZIY6 | 168MHz      | 2MB     | 256KB |
| [u-blox ODIN-W2](../boards/ststm32/mtb_ublox_odin_w2.md#board-ststm32-mtb-ublox-odin-w2)               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439ZIY6 | 168MHz      | 2MB     | 256KB |
