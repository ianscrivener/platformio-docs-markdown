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

<a id="framework-zephyr"></a>

# Zephyr

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `zephyr`

Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures

> ##### Contents
> 
> * [Tutorials](#tutorials)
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

## Tutorials

* [Zephyr and Nordic nRF52-DK: debugging, unit testing, project analysis](../tutorials/nordicnrf52/zephyr_debugging_unit_testing_inspect.md#tutorial-nordicnrf52-zephyr-debugging-unit-testing-analysis)
* [Enabling PlatformIO and Zephyr on custom hardware](https://piolabs.com/blog/engineering/platformio-zephyr-custom-hardware.html)

## Configuration

> * [Project Structure](#project-structure)
> * [Devicetree overlays](#devicetree-overlays)
> * [Embedding files at compile time](#embedding-files-at-compile-time)
> * [Zephyr modules](#zephyr-modules)
> * [Limitations](#limitations)

### Project Structure

[Zephyr](https://www.zephyrproject.org) framework requires an unusual project structure because most of the framework
configuration is performed by the native for Zephyr build system called `CMake`.

#### NOTE
Since PlatformIO is able to generate CMake-based projects for certain IDEs, Zephyr-related
files are moved to a separate folder in order to avoid conflicts between project files.
That requires users to specify relative paths to source files in `CMakeLists.txt`.

A typical PlatformIO project for Zephyr framework must have the following structure:

```bash
project_dir
├── include
├── src
│    └── main.c
├── zephyr
│    ├── prj.conf
│    └── CMakeLists.txt
└── platformio.ini
```

Besides files related to PlatformIO project, there is an additional folder `zephyr`
that contains Zephyr-specific files `CMakeLists.txt` and `prj.conf`:

`CMakeLists.txt` file enables features supported by Zephyr’s build system, e.g.
board-specific kernel configuration files. A typical `CMakeLists.txt` file has the
following content:

```bash
# Boilerplate code, which pulls in the Zephyr build system.
cmake_minimum_required(VERSION 3.13.1)
include($ENV{ZEPHYR_BASE}/cmake/app/boilerplate.cmake NO_POLICY_SCOPE)
project(my_zephyr_app)

# Add your source file to the "app" target. This must come after the boilerplate
# code, which defines the target. Note relative path to source file
target_sources(app PRIVATE ../src/main.c)
```

The files specified in `target_sources` are used **ONLY** for generating build
configurations, but it’s highly recommended to specify all application source files in
order to keep the project compatible with the usual Zephyr workflow.

Due to the current limitations of CMake file-based API, there is no way to generate build
configuration for source files written in various programming languages if they are not
specified in  `target_sources` command. If your project contains libraries written
in languages that differ from the language used for the main application you need to
create an empty file with desired extension (e.g. `*.cpp` for `C++`) in order to
force CMake generate build configuration for this language.

#### NOTE
Build configuration generated for source files specified in `target_sources` is
also used as the base build environment for project sources (including libraries).

`prj.conf` file sets application-specific values for one or more kernel configuration
options. These application settings are merged with board-specific settings to produce a
kernel configuration.

### Devicetree overlays

Zephyr applications can use overlay files to enable a peripheral that is disabled by
default, select a sensor on the board for an application specific purpose, etc. This
makes it possible to reconfigure the kernel and device drivers without modifying source
code. There are several ways to set `.overlay` files:

* Using `DTC_OVERLAY_FILE` variable in the `CMakeLists.txt` file,
  before including Zephyr’s `boilerplate.cmake` file. (Recommended)
* Using a `boards/<BOARD>.overlay` file in the `zephyr` folder, for the current
  board
* Using a `<BOARD>.overlay` file in the  `zephyr` folder.

#### WARNING
PlatformIO board names may differ from Zephyr targets, which means that to help
the build system automatically pick up `.overlay` file, the `<BOARD>` name in
`<BOARD>.overlay` file must have the same name as specified in
[the official Zephyr board list](https://docs.zephyrproject.org/latest/boards/index.html).

### Embedding files at compile time

In case your `CMakeLists.txt` relies on using `generate_inc_*` functions that are
used for generating and compressing individual files (for example certificates for secure
connections) you need to configure your PlatformIO project accordingly using the
following structure:

```ini
[env:myenv]
platform = ...
board = ...
framework = zephyr
board_build.embed_files =
    # files to be embedded
    src/apps-cert.der
    src/apps-key.der
```

Where `apps-cert.der` and `apps-key.der` are the files you want to embed to your
project at the compile time.

### Zephyr modules

#### NOTE
PlatformIO automatically installs several default modules used with Zephyr framework
including modules that implement silicon vendor Hardware Abstraction Layers (HALs).

Zephyr modules are externally maintained packages that allow using well-established
and mature code created by third party developers.

These modules contain either a single `module.yml` file or `CMakeLists.txt` and
`Kconfig` files that describe how to build and configure them. You can specify paths
to additional directories with source code, Kconfig, etc. using `ZEPHYR_EXTRA_MODULES`
at the top of your project’s  `CMakeLists.txt` file, for example:

```bash
# Additional modules
set(ZEPHYR_EXTRA_MODULES "path/to-zephyr-custom-module"  [...])

# Boilerplate code, which pulls in the Zephyr build system.
cmake_minimum_required(VERSION 3.13.1)
include($ENV{ZEPHYR_BASE}/cmake/app/boilerplate.cmake NO_POLICY_SCOPE)
project(my_zephyr_app)

# Add your source file to the "app" target. This must come after
# the boilerplate code, which defines the target.
target_sources(app PRIVATE ../src/main.c)
```

Since the build may not work correctly if the full path to sources is greater than 250
characters (see `CMAKE_OBJECT_PATH_MAX`) it might be a good idea to keep modules close
to the project configuration files (e.g. in `zephyr` folder) in form of a git submodule.

#### WARNING
Make sure the `ZEPHYR_EXTRA_MODULES` variable is set before including the boilerplate
file, as shown above.

### Limitations

At the moment several limitations are present:

* The minimum supported version of Python is `3.4`
* No whitespace characters allowed in project paths.
* The `Trusted Firmware M` module is not supported

## Platforms

| Name                                                                             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                          | Atmel | SMART offers Flash- based ARM products based on the ARM Cortex-M0+, Cortex-M3 and Cortex-M4 architectures, ranging from 8KB to 2MB of Flash including a rich peripheral and feature mix.                                                                                                                                                                                                                                                                                              |
| [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | Freescale Kinetis Microcontrollers is family of multiple hardware- and software-compatible ARM Cortex-M0+, Cortex-M4 and Cortex-M7-based MCU series. Kinetis MCUs offer exceptional low-power performance, scalability and feature integration.                                                                                                                                                                                                                                               |
| [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                 | The Nordic nRF51 Series is a family of highly flexible, multi-protocol, system-on-chip (SoC) devices for ultra-low power wireless applications. nRF51 Series devices support a range of protocol stacks including Bluetooth Smart (previously called Bluetooth low energy), ANT and proprietary 2.4GHz protocols such as Gazell.                                                                                                                                                              |
| [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.                                                                                                                                                                                                                                      |
| [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | The i.MX RT series of crossover processors features the Arm Cortex-M core, real-time functionality and MCU usability at a cost-effective price.                                                                                                                                                                                                                                                                                                                                               |
| [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | The NXP LPC is a family of 32-bit microcontroller integrated circuits by NXP Semiconductors. The LPC chips are grouped into related series that are based around the same 32-bit ARM processor core, such as the Cortex-M4F, Cortex-M3, Cortex-M0+, or Cortex-M0. Internally, each microcontroller consists of the processor core, static RAM memory, flash memory, debugging interface, and various peripherals.                                                                             |
| [SiFive](../platforms/sifive.md#platform-sifive)                                 | SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before.                                                                                                                                                                                                                                                                                                         |
| [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | Silicon Labs EFM32 Gecko 32-bit microcontroller (MCU) family includes devices that offer flash memory configurations up to 256 kB, 32 kB of RAM and CPU speeds up to 48 MHz. Based on the powerful ARM Cortex-M core, the Gecko family features innovative low energy techniques, short wake-up time from energy saving modes and a wide selection of peripherals, making it ideal for battery operated applications and other systems requiring high performance and low-energy consumption. |
| [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development.                                                                                                                                |
| [Teensy](../platforms/teensy.md#platform-teensy)                                 | Teensy is a complete USB-based microcontroller development system, in a very small footprint, capable of implementing many types of projects. All programming is done via the USB port. No special programmer is needed, only a standard USB cable and a PC or Macintosh with a USB port.                                                                                                                                                                                                     |

## Examples

* [Zephyr for Atmel SAM](https://github.com/platformio/platform-atmelsam/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for Freescale Kinetis](https://github.com/platformio/platform-freescalekinetis/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for Nordic nRF51](https://github.com/platformio/platform-nordicnrf51/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for Nordic nRF52](https://github.com/platformio/platform-nordicnrf52/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for NXP i.MX RT](https://github.com/platformio/platform-nxpimxrt/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for NXP LPC](https://github.com/platformio/platform-nxplpc/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for SiFive](https://github.com/platformio/platform-sifive/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for Silicon Labs EFM32](https://github.com/platformio/platform-siliconlabsefm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for ST STM32](https://github.com/platformio/platform-ststm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Zephyr for Teensy](https://github.com/platformio/platform-teensy/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                                              | Platform                                                                         | MCU                | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------|-------------|---------|-------|
| [32F412GDISCOVERY](../boards/ststm32/disco_f412zg.md#board-ststm32-disco-f412zg)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F412ZGT6      | 100MHz      | 1MB     | 256KB |
| [32F723EDISCOVERY](../boards/ststm32/disco_f723ie.md#board-ststm32-disco-f723ie)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F723IEK6      | 216MHz      | 512KB   | 192KB |
| [96Boards B96B-F446VE](../boards/ststm32/b96b_f446ve.md#board-ststm32-b96b-f446ve)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F446VET6      | 168MHz      | 512KB   | 128KB |
| [Arduino Zero (Programming/Debug Port)](../boards/atmelsam/zero.md#board-atmelsam-zero)                                           | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                          | SAMD21G18A         | 48MHz       | 256KB   | 32KB  |
| [Atmel ATSAMR21-XPRO](../boards/atmelsam/samr21_xpro.md#board-atmelsam-samr21-xpro)                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                          | SAMR21G18A         | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMD21-XPRO](../boards/atmelsam/samd21_xpro.md#board-atmelsam-samd21-xpro)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                          | SAMD21J18A         | 48MHz       | 256KB   | 32KB  |
| [BBC micro:bit](../boards/nordicnrf51/bbcmicrobit.md#board-nordicnrf51-bbcmicrobit)                                               | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                 | NRF51822           | 16MHz       | 256KB   | 16KB  |
| [BBC micro:bit V2](../boards/nordicnrf52/bbcmicrobit_v2.md#board-nordicnrf52-bbcmicrobit-v2)                                      | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52833           | 64MHz       | 512KB   | 128KB |
| [BL652 Development Kit](../boards/nordicnrf52/laird_bl652_dvk.md#board-nordicnrf52-laird-bl652-dvk)                               | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52832           | 64MHz       | 512KB   | 64KB  |
| [BL653 Development Kit](../boards/nordicnrf52/laird_bl653_dvk.md#board-nordicnrf52-laird-bl653-dvk)                               | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52833           | 64MHz       | 512KB   | 128KB |
| [BL654 Development Kit](../boards/nordicnrf52/laird_bl654_dvk.md#board-nordicnrf52-laird-bl654-dvk)                               | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [EFM32WG-STK3800 Wonder Gecko](../boards/siliconlabsefm32/efm32wg_stk3800.md#board-siliconlabsefm32-efm32wg-stk3800)              | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | EFM32WG990F256     | 48MHz       | 256KB   | 32KB  |
| [ElectronutLabs Blip](../boards/nordicnrf52/electronut_blip.md#board-nordicnrf52-electronut-blip)                                 | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [ElectronutLabs Papyr](../boards/nordicnrf52/electronut_papyr.md#board-nordicnrf52-electronut-papyr)                              | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K22F](../boards/freescalekinetis/frdm_k22f.md#board-freescalekinetis-frdm-k22f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK22FN512VLH12     | 120MHz      | 512KB   | 128KB |
| [Freescale Kinetis FRDM-K64F](../boards/freescalekinetis/frdm_k64f.md#board-freescalekinetis-frdm-k64f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK64FN1M0VLL12     | 120MHz      | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K82F](../boards/freescalekinetis/frdm_k82f.md#board-freescalekinetis-frdm-k82f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK82FN256VLL15     | 150MHz      | 256KB   | 256KB |
| [Freescale Kinetis FRDM-KL25Z](../boards/freescalekinetis/frdm_kl25z.md#board-freescalekinetis-frdm-kl25z)                        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MKL25Z128VLK4      | 48MHz       | 128KB   | 16KB  |
| [Freescale Kinetis FRDM-KW41Z](../boards/freescalekinetis/frdm_kw41z.md#board-freescalekinetis-frdm-kw41z)                        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MKW41Z512VHT4      | 48MHz       | 512KB   | 128KB |
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                                                                       | [SiFive](../platforms/sifive.md#platform-sifive)                                 | FE310              | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb)                                                       | [SiFive](../platforms/sifive.md#platform-sifive)                                 | FE310              | 320MHz      | 16MB    | 16KB  |
| [LPCXpresso11U68](../boards/nxplpc/lpc11u68.md#board-nxplpc-lpc11u68)                                                             | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC11U68           | 50MHz       | 256KB   | 36KB  |
| [Makerdiary nRF52832-MDK](../boards/nordicnrf52/nrf52832_mdk.md#board-nordicnrf52-nrf52832-mdk)                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52832           | 64MHz       | 512KB   | 64KB  |
| [Makerdiary nRF52840-MDK](../boards/nordicnrf52/nrf52840_mdk.md#board-nordicnrf52-nrf52840-mdk)                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [NXP LPCXpresso54114](../boards/nxplpc/lpc54114.md#board-nxplpc-lpc54114)                                                         | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC54114J256BD64   | 100MHz      | 256KB   | 192KB |
| [NXP LPCXpresso55S16](../boards/nxplpc/lpcxpresso55s16.md#board-nxplpc-lpcxpresso55s16)                                           | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC55S16           | 150MHz      | 256KB   | 96KB  |
| [NXP i.MX RT1010 Evaluation Kit](../boards/nxpimxrt/mimxrt1010_evk.md#board-nxpimxrt-mimxrt1010-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1011DAE5A    | 500MHz      | 64KB    | 128KB |
| [NXP i.MX RT1015 Evaluation Kit](../boards/nxpimxrt/mimxrt1015_evk.md#board-nxpimxrt-mimxrt1015-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1015DAF5A    | 500MHz      | 96KB    | 128KB |
| [NXP i.MX RT1020 Evaluation Kit](../boards/nxpimxrt/mimxrt1020_evk.md#board-nxpimxrt-mimxrt1020-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1021DAG5A    | 500MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1050 Evaluation Kit](../boards/nxpimxrt/mimxrt1050_evk.md#board-nxpimxrt-mimxrt1050-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1052DVL6B    | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1060 Evaluation Kit](../boards/nxpimxrt/mimxrt1060_evk.md#board-nxpimxrt-mimxrt1060-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1062DVL6A    | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1064 Evaluation Kit](../boards/nxpimxrt/mimxrt1064_evk.md#board-nxpimxrt-mimxrt1064-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1064DVL6A    | 600MHz      | 8MB     | 32MB  |
| [Nordic nRF51 Dongle (PCA10031)](../boards/nordicnrf51/nrf51_dongle.md#board-nordicnrf51-nrf51-dongle)                            | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                 | NRF51822           | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF51X22 Development Kit(PCA1000X)](../boards/nordicnrf51/nrf51_dk.md#board-nordicnrf51-nrf51-dk)                         | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                 | NRF51822           | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52832           | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52833-DK](../boards/nordicnrf52/nrf52833_dk.md#board-nordicnrf52-nrf52833-dk)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52833           | 64MHz       | 512KB   | 128KB |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32G070RBT6      | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32G071RBT6      | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32G431RBT6      | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32G474RET6      | 170MHz      | 512KB   | 128KB |
| [PHYTEC reel board](../boards/nordicnrf52/reel_board.md#board-nordicnrf52-reel-board)                                             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [PHYTEC reel board v2](../boards/nordicnrf52/reel_board_v2.md#board-nordicnrf52-reel-board-v2)                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |
| [RedBearLab BLE Nano 1.5](../boards/nordicnrf51/redBearLabBLENano.md#board-nordicnrf51-redbearlabblenano)                         | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                 | NRF51822           | 16MHz       | 256KB   | 32KB  |
| [RedBearLab BLE Nano 2](../boards/nordicnrf52/redbear_blenano2.md#board-nordicnrf52-redbear-blenano2)                             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52832           | 64MHz       | 512KB   | 64KB  |
| [SLSTK3400A USB-enabled Happy Gecko](../boards/siliconlabsefm32/efm32hg_stk3400.md#board-siliconlabsefm32-efm32hg-stk3400)        | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | EFM32HG322F64      | 25MHz       | 64KB    | 8KB   |
| [ST 32F411EDISCOVERY](../boards/ststm32/disco_f411ve.md#board-ststm32-disco-f411ve)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F411VET6      | 100MHz      | 512KB   | 128KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F429ZIT6      | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F469NIH6      | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F746NGH6      | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F769NIH6      | 216MHz      | 2MB     | 512KB |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L476VGT6      | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L496AGI6      | 80MHz       | 1MB     | 320KB |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L475VGT6      | 80MHz       | 1MB     | 96KB  |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L072CZ        | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F072RBT6      | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32C031C6T6      | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32C071RBT6      | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32C092RCT6      | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F030R8T6      | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F031K6T6      | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F070RBT6      | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F091RCT6      | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F103RBT6      | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F207ZGT6      | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F302R8T6      | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F303K8T6      | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F303RET6      | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F334R8](../boards/ststm32/nucleo_f334r8.md#board-ststm32-nucleo-f334r8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F334R8T6      | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F401RET6      | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F410RBT6      | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F411RET6      | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F412ZGT6      | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F413ZHT6      | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F429ZIT6      | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F446RET6      | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F446ZET6      | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F746ZGT6      | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F756ZG        | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F767ZIT6      | 216MHz      | 2MB     | 512KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H723ZGT6      | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H743ZIT6      | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H745ZI-Q](../boards/ststm32/nucleo_h745zi_q.md#board-ststm32-nucleo-h745zi-q)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H745ZIT6      | 480MHz      | 1MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H753ZIT6      | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L011K4](../boards/ststm32/nucleo_l011k4.md#board-ststm32-nucleo-l011k4)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L011K4T6      | 32MHz       | 16KB    | 2KB   |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L031K6T6      | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L053R8T6      | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L073RZ        | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L412RBT6P     | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L432KCU6      | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L433RC        | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L476RGT6      | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L496ZGT6      | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L4R5ZIT6      | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L552ZET6      | 80MHz       | 512KB   | 192KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32U575ZIT6Q     | 160MHz      | 2MB     | 768KB |
| [ST Nucleo WL55JC](../boards/ststm32/nucleo_wl55jc.md#board-ststm32-nucleo-wl55jc)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32WL55JC        | 48MHz       | 256KB   | 64KB  |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32C011F6U6      | 48MHz       | 32KB    | 6KB   |
| [ST STM32F0DISCOVERY](../boards/ststm32/disco_f051r8.md#board-ststm32-disco-f051r8)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F051R8T6      | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F303VCT6      | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F407VGT6      | 168MHz      | 1MB     | 128KB |
| [ST STM32G071B Discovery](../boards/ststm32/disco_g071rb.md#board-ststm32-disco-g071rb)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32G071RBT6      | 64MHz       | 128KB   | 36KB  |
| [STM32H735G-DK Discovery kit](../boards/ststm32/disco_h735ig.md#board-ststm32-disco-h735ig)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H735IGK6      | 550MHz      | 1MB     | 432KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H747XIH6      | 400MHz      | 2MB     | 512KB |
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)                               | [SiFive](../platforms/sifive.md#platform-sifive)                                 | FE310              | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v)                         | [SiFive](../platforms/sifive.md#platform-sifive)                                 | FE310              | 320MHz      | 16MB    | 16KB  |
| [Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT](../boards/siliconlabsefm32/tb_sense_12.md#board-siliconlabsefm32-tb-sense-12) | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | EFR32MG12P432F1024 | 40MHz       | 1MB     | 256KB |
| [VNG VBLUNO51](../boards/nordicnrf51/vbluno51.md#board-nordicnrf51-vbluno51)                                                      | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                 | NRF51822           | 16MHz       | 128KB   | 32KB  |
| [VNG VBLUno52](../boards/nordicnrf52/vbluno52.md#board-nordicnrf52-vbluno52)                                                      | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52832           | 64MHz       | 512KB   | 64KB  |
| [u-blox BMD-345-EVAL](../boards/nordicnrf52/ublox_bmd345eval_nrf52840.md#board-nordicnrf52-ublox-bmd345eval-nrf52840)             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840           | 64MHz       | 1MB     | 256KB |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                                         | Platform                                                                        | MCU            | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------------|-------------|---------|-------|
| [96Boards Argonkey (STEVAL-MKI187V1)](../boards/ststm32/b96b_argonkey.md#board-ststm32-b96b-argonkey)                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F412CG    | 100MHz      | 1MB     | 256KB |
| [96Boards Neonkey](../boards/ststm32/b96b_aerocore2.md#board-ststm32-b96b-aerocore2)                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F427VIT6  | 168MHz      | 1.99MB  | 256KB |
| [96Boards Neonkey](../boards/ststm32/b96b_neonkey.md#board-ststm32-b96b-neonkey)                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F411CE    | 100MHz      | 512KB   | 128KB |
| [96Boards Nitrogen](../boards/nordicnrf52/96b_nitrogen.md#board-nordicnrf52-96b-nitrogen)                                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52832       | 64MHz       | 512KB   | 64KB  |
| [Adafruit Bluefruit nRF52832 Feather](../boards/nordicnrf52/adafruit_feather_nrf52832.md#board-nordicnrf52-adafruit-feather-nrf52832)        | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52832       | 64MHz       | 512KB   | 64KB  |
| [Adafruit Feather M0](../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                         | SAMD21G18A     | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405)                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F405RGT6  | 168MHz      | 1MB     | 128KB |
| [Adafruit Feather nRF52840 Express](../boards/nordicnrf52/adafruit_feather_nrf52840.md#board-nordicnrf52-adafruit-feather-nrf52840)          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52840       | 64MHz       | 796KB   | 243KB |
| [Adafruit ItsyBitsy M4](../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                         | SAMD51G19A     | 120MHz      | 512KB   | 192KB |
| [Adafruit LED Glasses Driver nRF52840](../boards/nordicnrf52/adafruit_ledglasses_nrf52840.md#board-nordicnrf52-adafruit-ledglasses-nrf52840) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52840       | 64MHz       | 796KB   | 232KB |
| [Adafruit Trinket M0](../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                         | SAMD21E18A     | 48MHz       | 256KB   | 32KB  |
| [Arduino Due (Programming Port)](../boards/atmelsam/due.md#board-atmelsam-due)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                         | AT91SAM3X8E    | 84MHz       | 512KB   | 96KB  |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103C8T6  | 72MHz       | 64KB    | 20KB  |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103C8T6  | 72MHz       | 128KB   | 20KB  |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103C8T6  | 72MHz       | 64KB    | 20KB  |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103C8T6  | 72MHz       | 128KB   | 20KB  |
| [Ebyte E77 Dev Board](../boards/ststm32/ebyte_e77_dev.md#board-ststm32-ebyte-e77-dev)                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32WLE5CC    | 48MHz       | 256KB   | 64KB  |
| [Freescale Kinetis FRDM-KW24D512](../boards/freescalekinetis/frdm_kw24d.md#board-freescalekinetis-frdm-kw24d)                                | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | MKW24D512      | 50MHz       | 512KB   | 64KB  |
| [Hexiwear](../boards/freescalekinetis/hexiwear.md#board-freescalekinetis-hexiwear)                                                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | MK64FN1M0VDC12 | 120MHz      | 1MB     | 256KB |
| [Holyiot YJ-16019](../boards/nordicnrf52/holyiot_yj16019.md#board-nordicnrf52-holyiot-yj16019)                                               | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52832       | 64MHz       | 512KB   | 64KB  |
| [Laird Connectivity Pinnacle 100 DVK](../boards/nordicnrf52/laird_pinnacle_100_dvk.md#board-nordicnrf52-laird-pinnacle-100-dvk)              | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52840       | 64MHz       | 1MB     | 256KB |
| [NANO 33 IoT](../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)                                                                  | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                         | SAMD21G18A     | 48MHz       | 256KB   | 32KB  |
| [Nordic Thingy:52 (nRF52-PCA20020)](../boards/nordicnrf52/thingy_52.md#board-nordicnrf52-thingy-52)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52832       | 64MHz       | 512KB   | 64KB  |
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F405RGT6  | 168MHz      | 1MB     | 128KB |
| [Particle Argon](../boards/nordicnrf52/particle_argon.md#board-nordicnrf52-particle-argon)                                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52840       | 64MHz       | 796KB   | 243KB |
| [Particle Boron](../boards/nordicnrf52/particle_boron.md#board-nordicnrf52-particle-boron)                                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52840       | 64MHz       | 796KB   | 243KB |
| [Particle Xenon](../boards/nordicnrf52/particle_xenon.md#board-nordicnrf52-particle-xenon)                                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52840       | 64MHz       | 796KB   | 243KB |
| [Ruuvi Tag](../boards/nordicnrf52/ruuvitag.md#board-nordicnrf52-ruuvitag)                                                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52832       | 64MHz       | 512KB   | 64KB  |
| [SEGGER IP Switch Board](../boards/freescalekinetis/segger_ip_switch.md#board-freescalekinetis-segger-ip-switch)                             | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | MK66FN2M0VMD18 | 180MHz      | 2MB     | 256KB |
| [ST Nucleo H563ZI](../boards/ststm32/nucleo_h563zi.md#board-ststm32-nucleo-h563zi)                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32H563ZIT6U | 250MHz      | 2MB     | 640KB |
| [STEVAL-FCU001V1 Flight controller unit evaluation board](../boards/ststm32/steval_fcu001v1.md#board-ststm32-steval-fcu001v1)                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F401CCU6  | 84MHz       | 256KB   | 64KB  |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [STM3210C-EVAL](../boards/ststm32/eval_f107vc.md#board-ststm32-eval-f107vc)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F107VCT6  | 72MHz       | 256KB   | 64KB  |
| [STM32373C-EVAL](../boards/ststm32/eval_f373vc.md#board-ststm32-eval-f373vc)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F373VCT6  | 72MHz       | 256KB   | 32KB  |
| [STM32F072-EVAL](../boards/ststm32/eval_f072vb.md#board-ststm32-eval-f072vb)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F072VBT6  | 48MHz       | 128KB   | 16KB  |
| [SeeedStudio LoRa E5 Dev Board](../boards/ststm32/lora_e5_dev_board.md#board-ststm32-lora-e5-dev-board)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32WLE5JC    | 48MHz       | 256KB   | 64KB  |
| [Seeeduino XIAO](../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao)                                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                         | SAMD21G18A     | 48MHz       | 256KB   | 32KB  |
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F405RGT6  | 168MHz      | 1MB     | 128KB |
| [Teensy 4.0](../boards/teensy/teensy40.md#board-teensy-teensy40)                                                                             | [Teensy](../platforms/teensy.md#platform-teensy)                                | IMXRT1062      | 600MHz      | 1.94MB  | 512KB |
| [Teensy 4.1](../boards/teensy/teensy41.md#board-teensy-teensy41)                                                                             | [Teensy](../platforms/teensy.md#platform-teensy)                                | IMXRT1062      | 600MHz      | 7.75MB  | 512KB |
| [WE Oceanus-I EV](../boards/ststm32/we_oceanus1_ev.md#board-ststm32-we-oceanus1-ev)                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32WLE5CCU6  | 48MHz       | 256KB   | 64KB  |
| [WE Oceanus-I Module](../boards/ststm32/we_oceanus1.md#board-ststm32-we-oceanus1)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32WLE5CCU6  | 48MHz       | 256KB   | 64KB  |
| [Waveshare BLE400](../boards/nordicnrf51/waveshare_ble400.md#board-nordicnrf51-waveshare-ble400)                                             | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)                | NRF51822       | 32MHz       | 256KB   | 32KB  |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F411CEU6  | 100MHz      | 512KB   | 128KB |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F401CEU6  | 84MHz       | 512KB   | 96KB  |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### 96Boards

| Name                                                                                                  | Platform                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [96Boards Argonkey (STEVAL-MKI187V1)](../boards/ststm32/b96b_argonkey.md#board-ststm32-b96b-argonkey) | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F412CG   | 100MHz      | 1MB     | 256KB |
| [96Boards B96B-F446VE](../boards/ststm32/b96b_f446ve.md#board-ststm32-b96b-f446ve)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | On-board | STM32F446VET6 | 168MHz      | 512KB   | 128KB |
| [96Boards Neonkey](../boards/ststm32/b96b_aerocore2.md#board-ststm32-b96b-aerocore2)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F427VIT6 | 168MHz      | 1.99MB  | 256KB |
| [96Boards Neonkey](../boards/ststm32/b96b_neonkey.md#board-ststm32-b96b-neonkey)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F411CE   | 100MHz      | 512KB   | 128KB |
| [96Boards Nitrogen](../boards/nordicnrf52/96b_nitrogen.md#board-nordicnrf52-96b-nitrogen)             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832      | 64MHz       | 512KB   | 64KB  |

### Adafruit

| Name                                                                                                                                         | Platform                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Adafruit Bluefruit nRF52832 Feather](../boards/nordicnrf52/adafruit_feather_nrf52832.md#board-nordicnrf52-adafruit-feather-nrf52832)        | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832      | 64MHz       | 512KB   | 64KB  |
| [Adafruit Feather M0](../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)          | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405)                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |
| [Adafruit Feather nRF52840 Express](../boards/nordicnrf52/adafruit_feather_nrf52840.md#board-nordicnrf52-adafruit-feather-nrf52840)          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840      | 64MHz       | 796KB   | 243KB |
| [Adafruit ItsyBitsy M4](../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)          | External | SAMD51G19A    | 120MHz      | 512KB   | 192KB |
| [Adafruit LED Glasses Driver nRF52840](../boards/nordicnrf52/adafruit_ledglasses_nrf52840.md#board-nordicnrf52-adafruit-ledglasses-nrf52840) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840      | 64MHz       | 796KB   | 232KB |
| [Adafruit Trinket M0](../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)          | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB  |

### Arduino

| Name                                                                                    | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Arduino Due (Programming Port)](../boards/atmelsam/due.md#board-atmelsam-due)          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino Zero (Programming/Debug Port)](../boards/atmelsam/zero.md#board-atmelsam-zero) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [NANO 33 IoT](../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |

### Atmel

| Name                                                                                | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Atmel ATSAMR21-XPRO](../boards/atmelsam/samr21_xpro.md#board-atmelsam-samr21-xpro) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMR21G18A | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMD21-XPRO](../boards/atmelsam/samd21_xpro.md#board-atmelsam-samd21-xpro)   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21J18A | 48MHz       | 256KB   | 32KB  |

### BBC

| Name                                                                                         | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [BBC micro:bit](../boards/nordicnrf51/bbcmicrobit.md#board-nordicnrf51-bbcmicrobit)          | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 16MHz       | 256KB   | 16KB  |
| [BBC micro:bit V2](../boards/nordicnrf52/bbcmicrobit_v2.md#board-nordicnrf52-bbcmicrobit-v2) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |

### Ebyte

| Name                                                                                  | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Ebyte E77 Dev Board](../boards/ststm32/ebyte_e77_dev.md#board-ststm32-ebyte-e77-dev) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5CC | 48MHz       | 256KB   | 64KB  |

### ElectronutLabs

| Name                                                                                                 | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [ElectronutLabs Blip](../boards/nordicnrf52/electronut_blip.md#board-nordicnrf52-electronut-blip)    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [ElectronutLabs Papyr](../boards/nordicnrf52/electronut_papyr.md#board-nordicnrf52-electronut-papyr) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Freescale

| Name                                                                                                          | Platform                                                                        | Debug    | MCU            | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [Freescale Kinetis FRDM-K22F](../boards/freescalekinetis/frdm_k22f.md#board-freescalekinetis-frdm-k22f)       | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK22FN512VLH12 | 120MHz      | 512KB   | 128KB |
| [Freescale Kinetis FRDM-K64F](../boards/freescalekinetis/frdm_k64f.md#board-freescalekinetis-frdm-k64f)       | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK64FN1M0VLL12 | 120MHz      | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K82F](../boards/freescalekinetis/frdm_k82f.md#board-freescalekinetis-frdm-k82f)       | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK82FN256VLL15 | 150MHz      | 256KB   | 256KB |
| [Freescale Kinetis FRDM-KL25Z](../boards/freescalekinetis/frdm_kl25z.md#board-freescalekinetis-frdm-kl25z)    | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MKL25Z128VLK4  | 48MHz       | 128KB   | 16KB  |
| [Freescale Kinetis FRDM-KW24D512](../boards/freescalekinetis/frdm_kw24d.md#board-freescalekinetis-frdm-kw24d) | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | External | MKW24D512      | 50MHz       | 512KB   | 64KB  |
| [Freescale Kinetis FRDM-KW41Z](../boards/freescalekinetis/frdm_kw41z.md#board-freescalekinetis-frdm-kw41z)    | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MKW41Z512VHT4  | 48MHz       | 512KB   | 128KB |

### Generic

| Name                                                                                                    | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 64KB    | 20KB  |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 128KB   | 20KB  |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 64KB    | 20KB  |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103C8T6 | 72MHz       | 128KB   | 20KB  |

### Holyiot

| Name                                                                                           | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Holyiot YJ-16019](../boards/nordicnrf52/holyiot_yj16019.md#board-nordicnrf52-holyiot-yj16019) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Laird Connectivity

| Name                                                                                                                            | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [BL652 Development Kit](../boards/nordicnrf52/laird_bl652_dvk.md#board-nordicnrf52-laird-bl652-dvk)                             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [BL653 Development Kit](../boards/nordicnrf52/laird_bl653_dvk.md#board-nordicnrf52-laird-bl653-dvk)                             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |
| [BL654 Development Kit](../boards/nordicnrf52/laird_bl654_dvk.md#board-nordicnrf52-laird-bl654-dvk)                             | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [Laird Connectivity Pinnacle 100 DVK](../boards/nordicnrf52/laird_pinnacle_100_dvk.md#board-nordicnrf52-laird-pinnacle-100-dvk) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840 | 64MHz       | 1MB     | 256KB |

### Makerdiary

| Name                                                                                            | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Makerdiary nRF52832-MDK](../boards/nordicnrf52/nrf52832_mdk.md#board-nordicnrf52-nrf52832-mdk) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Makerdiary nRF52840-MDK](../boards/nordicnrf52/nrf52840_mdk.md#board-nordicnrf52-nrf52840-mdk) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### MikroElektronika

| Name                                                                               | Platform                                                                        | Debug    | MCU            | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [Hexiwear](../boards/freescalekinetis/hexiwear.md#board-freescalekinetis-hexiwear) | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | External | MK64FN1M0VDC12 | 120MHz      | 1MB     | 256KB |

### NXP

| Name                                                                                                 | Platform                                                  | Debug    | MCU              | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|----------|------------------|-------------|---------|-------|
| [LPCXpresso11U68](../boards/nxplpc/lpc11u68.md#board-nxplpc-lpc11u68)                                | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)         | On-board | LPC11U68         | 50MHz       | 256KB   | 36KB  |
| [NXP LPCXpresso54114](../boards/nxplpc/lpc54114.md#board-nxplpc-lpc54114)                            | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)         | On-board | LPC54114J256BD64 | 100MHz      | 256KB   | 192KB |
| [NXP LPCXpresso55S16](../boards/nxplpc/lpcxpresso55s16.md#board-nxplpc-lpcxpresso55s16)              | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)         | On-board | LPC55S16         | 150MHz      | 256KB   | 96KB  |
| [NXP i.MX RT1010 Evaluation Kit](../boards/nxpimxrt/mimxrt1010_evk.md#board-nxpimxrt-mimxrt1010-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1011DAE5A  | 500MHz      | 64KB    | 128KB |
| [NXP i.MX RT1015 Evaluation Kit](../boards/nxpimxrt/mimxrt1015_evk.md#board-nxpimxrt-mimxrt1015-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1015DAF5A  | 500MHz      | 96KB    | 128KB |
| [NXP i.MX RT1020 Evaluation Kit](../boards/nxpimxrt/mimxrt1020_evk.md#board-nxpimxrt-mimxrt1020-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1021DAG5A  | 500MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1050 Evaluation Kit](../boards/nxpimxrt/mimxrt1050_evk.md#board-nxpimxrt-mimxrt1050-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1052DVL6B  | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1060 Evaluation Kit](../boards/nxpimxrt/mimxrt1060_evk.md#board-nxpimxrt-mimxrt1060-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1062DVL6A  | 600MHz      | 8MB     | 32MB  |
| [NXP i.MX RT1064 Evaluation Kit](../boards/nxpimxrt/mimxrt1064_evk.md#board-nxpimxrt-mimxrt1064-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1064DVL6A  | 600MHz      | 8MB     | 32MB  |

### Nordic

| Name                                                                                                      | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Nordic Thingy:52 (nRF52-PCA20020)](../boards/nordicnrf52/thingy_52.md#board-nordicnrf52-thingy-52)       | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF51 Dongle (PCA10031)](../boards/nordicnrf51/nrf51_dongle.md#board-nordicnrf51-nrf51-dongle)    | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF51X22 Development Kit(PCA1000X)](../boards/nordicnrf51/nrf51_dk.md#board-nordicnrf51-nrf51-dk) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                           | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52833-DK](../boards/nordicnrf52/nrf52833_dk.md#board-nordicnrf52-nrf52833-dk)                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Olimex

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### PHYTEC

| Name                                                                                           | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [PHYTEC reel board](../boards/nordicnrf52/reel_board.md#board-nordicnrf52-reel-board)          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [PHYTEC reel board v2](../boards/nordicnrf52/reel_board_v2.md#board-nordicnrf52-reel-board-v2) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Particle

| Name                                                                                       | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Particle Argon](../boards/nordicnrf52/particle_argon.md#board-nordicnrf52-particle-argon) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Particle Boron](../boards/nordicnrf52/particle_boron.md#board-nordicnrf52-particle-boron) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Particle Xenon](../boards/nordicnrf52/particle_xenon.md#board-nordicnrf52-particle-xenon) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840 | 64MHz       | 796KB   | 243KB |

### RedBearLab

| Name                                                                                                      | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [RedBearLab BLE Nano 1.5](../boards/nordicnrf51/redBearLabBLENano.md#board-nordicnrf51-redbearlabblenano) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 16MHz       | 256KB   | 32KB  |
| [RedBearLab BLE Nano 2](../boards/nordicnrf52/redbear_blenano2.md#board-nordicnrf52-redbear-blenano2)     | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Ruuvi

| Name                                                                      | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Ruuvi Tag](../boards/nordicnrf52/ruuvitag.md#board-nordicnrf52-ruuvitag) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### SEGGER

| Name                                                                                                             | Platform                                                                        | Debug    | MCU            | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [SEGGER IP Switch Board](../boards/freescalekinetis/segger_ip_switch.md#board-freescalekinetis-segger-ip-switch) | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | External | MK66FN2M0VMD18 | 180MHz      | 2MB     | 256KB |

### ST

| Name                                                                                                                          | Platform                                             | Debug    | MCU            | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [32F412GDISCOVERY](../boards/ststm32/disco_f412zg.md#board-ststm32-disco-f412zg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [32F723EDISCOVERY](../boards/ststm32/disco_f723ie.md#board-ststm32-disco-f723ie)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F723IEK6  | 216MHz      | 512KB   | 192KB |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G070RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431RBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [ST 32F411EDISCOVERY](../boards/ststm32/disco_f411ve.md#board-ststm32-disco-f411ve)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411VET6  | 100MHz      | 512KB   | 128KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F469NIH6  | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F769NIH6  | 216MHz      | 2MB     | 512KB |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496AGI6  | 80MHz       | 1MB     | 320KB |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C071RBT6  | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C092RCT6  | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F031K6T6  | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F070RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F302R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F334R8](../boards/ststm32/nucleo_f334r8.md#board-ststm32-nucleo-f334r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F334R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F410RBT6  | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo H563ZI](../boards/ststm32/nucleo_h563zi.md#board-ststm32-nucleo-h563zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H563ZIT6U | 250MHz      | 2MB     | 640KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H745ZI-Q](../boards/ststm32/nucleo_h745zi_q.md#board-ststm32-nucleo-h745zi-q)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H745ZIT6  | 480MHz      | 1MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H753ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L011K4](../boards/ststm32/nucleo_l011k4.md#board-ststm32-nucleo-l011k4)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L011K4T6  | 32MHz       | 16KB    | 2KB   |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L031K6T6  | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L053R8T6  | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L412RBT6P | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L552ZET6  | 80MHz       | 512KB   | 192KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32U575ZIT6Q | 160MHz      | 2MB     | 768KB |
| [ST Nucleo WL55JC](../boards/ststm32/nucleo_wl55jc.md#board-ststm32-nucleo-wl55jc)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32WL55JC    | 48MHz       | 256KB   | 64KB  |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C011F6U6  | 48MHz       | 32KB    | 6KB   |
| [ST STM32F0DISCOVERY](../boards/ststm32/disco_f051r8.md#board-ststm32-disco-f051r8)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F051R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303VCT6  | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F407VGT6  | 168MHz      | 1MB     | 128KB |
| [ST STM32G071B Discovery](../boards/ststm32/disco_g071rb.md#board-ststm32-disco-g071rb)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [STEVAL-FCU001V1 Flight controller unit evaluation board](../boards/ststm32/steval_fcu001v1.md#board-ststm32-steval-fcu001v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CCU6  | 84MHz       | 256KB   | 64KB  |
| [STM3210C-EVAL](../boards/ststm32/eval_f107vc.md#board-ststm32-eval-f107vc)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F107VCT6  | 72MHz       | 256KB   | 64KB  |
| [STM32373C-EVAL](../boards/ststm32/eval_f373vc.md#board-ststm32-eval-f373vc)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F373VCT6  | 72MHz       | 256KB   | 32KB  |
| [STM32F072-EVAL](../boards/ststm32/eval_f072vb.md#board-ststm32-eval-f072vb)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F072VBT6  | 48MHz       | 128KB   | 16KB  |
| [STM32H735G-DK Discovery kit](../boards/ststm32/disco_h735ig.md#board-ststm32-disco-h735ig)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H735IGK6  | 550MHz      | 1MB     | 432KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H747XIH6  | 400MHz      | 2MB     | 512KB |

### Seeed

| Name                                                                         | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Seeeduino XIAO](../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### SeeedStudio

| Name                                                                                                    | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [SeeedStudio LoRa E5 Dev Board](../boards/ststm32/lora_e5_dev_board.md#board-ststm32-lora-e5-dev-board) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5JC | 48MHz       | 256KB   | 64KB  |

### SiFive

| Name                                                                        | Platform                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------|--------------------------------------------------|----------|-------|-------------|---------|-------|
| [HiFive1](../boards/sifive/hifive1.md#board-sifive-hifive1)                 | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |
| [HiFive1 Rev B](../boards/sifive/hifive1-revb.md#board-sifive-hifive1-revb) | [SiFive](../platforms/sifive.md#platform-sifive) | On-board | FE310 | 320MHz      | 16MB    | 16KB  |

### Silicon Labs

| Name                                                                                                                              | Platform                                                                         | Debug    | MCU                | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------|--------------------|-------------|---------|-------|
| [EFM32WG-STK3800 Wonder Gecko](../boards/siliconlabsefm32/efm32wg_stk3800.md#board-siliconlabsefm32-efm32wg-stk3800)              | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | On-board | EFM32WG990F256     | 48MHz       | 256KB   | 32KB  |
| [SLSTK3400A USB-enabled Happy Gecko](../boards/siliconlabsefm32/efm32hg_stk3400.md#board-siliconlabsefm32-efm32hg-stk3400)        | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | On-board | EFM32HG322F64      | 25MHz       | 64KB    | 8KB   |
| [Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT](../boards/siliconlabsefm32/tb_sense_12.md#board-siliconlabsefm32-tb-sense-12) | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | On-board | EFR32MG12P432F1024 | 40MHz       | 1MB     | 256KB |

### SparkFun

| Name                                                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |
| [SparkFun RED-V RedBoard](../boards/sifive/sparkfun_redboard_v.md#board-sifive-sparkfun-redboard-v)             | [SiFive](../platforms/sifive.md#platform-sifive)     | On-board | FE310         | 320MHz      | 16MB    | 16KB  |
| [SparkFun RED-V Thing Plus](../boards/sifive/sparkfun_thing_plus_v.md#board-sifive-sparkfun-thing-plus-v)       | [SiFive](../platforms/sifive.md#platform-sifive)     | On-board | FE310         | 320MHz      | 16MB    | 16KB  |

### Teensy

| Name                                                             | Platform                                         | Debug    | MCU       | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------|--------------------------------------------------|----------|-----------|-------------|---------|-------|
| [Teensy 4.0](../boards/teensy/teensy40.md#board-teensy-teensy40) | [Teensy](../platforms/teensy.md#platform-teensy) | External | IMXRT1062 | 600MHz      | 1.94MB  | 512KB |
| [Teensy 4.1](../boards/teensy/teensy41.md#board-teensy-teensy41) | [Teensy](../platforms/teensy.md#platform-teensy) | External | IMXRT1062 | 600MHz      | 7.75MB  | 512KB |

### VNG

| Name                                                                         | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [VNG VBLUNO51](../boards/nordicnrf51/vbluno51.md#board-nordicnrf51-vbluno51) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 16MHz       | 128KB   | 32KB  |
| [VNG VBLUno52](../boards/nordicnrf52/vbluno52.md#board-nordicnrf52-vbluno52) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### WE

| Name                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WE Oceanus-I EV](../boards/ststm32/we_oceanus1_ev.md#board-ststm32-we-oceanus1-ev) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5CCU6 | 48MHz       | 256KB   | 64KB  |
| [WE Oceanus-I Module](../boards/ststm32/we_oceanus1.md#board-ststm32-we-oceanus1)   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5CCU6 | 48MHz       | 256KB   | 64KB  |

### Waveshare

| Name                                                                                             | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Waveshare BLE400](../boards/nordicnrf51/waveshare_ble400.md#board-nordicnrf51-waveshare-ble400) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | External | NRF51822 | 32MHz       | 256KB   | 32KB  |

### WeAct Studio

| Name                                                                                                              | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |

### u-blox

| Name                                                                                                                  | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [u-blox BMD-345-EVAL](../boards/nordicnrf52/ublox_bmd345eval_nrf52840.md#board-nordicnrf52-ublox-bmd345eval-nrf52840) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
