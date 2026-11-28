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

<a id="framework-mbed"></a>

# Mbed

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `mbed`

Arm Mbed OS is a platform operating system designed for the internet of things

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

> * [Configuration system](#configuration-system)
>   * [Using Bare Metal profile](#using-bare-metal-profile)
>   * [Ignoring particular components](#ignoring-particular-components)
>   * [Custom Targets](#custom-targets)

### Configuration system

#### WARNING
In Mbed OS 6 the list of supported boards was heavily reduced, only officially
supported and well maintained targets left. More information in
[the official explanation](https://os.mbed.com/blog/entry/Increase-the-quality-of-platform-support/).

PlatformIO allows you to customize Mbed OS compile time configuration
parameters using `mbed_app.json` manifest. It should be placed into the root
of your project and located on the same level as [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

Configuration is defined using [JSON](https://en.wikipedia.org/wiki/JSON).
Some examples of configuration parameters:

* The sampling period for a data acquisition application.
* The default stack size for a newly created OS thread.
* The receive buffer size of a serial communication library.
* The flash and RAM memory size of a target board.

See more details in the official [ARM Mbed OS Configuration System](https://os.mbed.com/docs/mbed-os/v6.16/program-setup/advanced-configuration.html).

A few PlatformIO-ready projects based on ARM Mbed OS which use `mbed_app.json`:

* [Freescale Kinetis: mbed-rtos-kvstore](https://github.com/platformio/platform-freescalekinetis/tree/develop/examples/mbed-rtos-kvstore)
* [ST STM32: mbed-rtos-mesh-minimal](https://github.com/platformio/platform-ststm32/tree/develop/examples/mbed-rtos-mesh-minimal)

#### WARNING
On Windows the maximum length for a path (file name and directory route, also
known as `MAX_PATH`) — has been defined by 260 characters which can lead to
compilation error for some targets. It’s possible to shorten these paths is to
install packages in root of any logical disk by specifying [core_dir](../projectconf/sections/platformio/options/directory/core_dir.md#projectconf-pio-core-dir).

#### Using Bare Metal profile

The bare metal profile implements a subset of Mbed OS’s RTOS APIs that are useful in
non-threaded applications, such as semaphores (calling the release API from interrupts)
and tickers (to set up a recurring interrupt). It does not include an RTX, and is
therefore suitable for applications that do not require complex thread management.
Instead of the RTOS’s scheduler, all activities are polled or interrupt-driven.

Useful links:

* [Detailed description of bare metal profile](https://os.mbed.com/docs/mbed-os/v6.2/bare-metal/index.html)
* [Porting a target from Mbed OS 2 to Mbed OS 6 bare metal](https://os.mbed.com/docs/mbed-os/v6.2/bare-metal/porting-a-target-from-mbed-os-2-to-mbed-os-6-bare-metal.html)

##### Build profiles

By default, PlatformIO builds your project using `develop profile` which provides
optimized firmware size with full error information and allows MCU to go to sleep mode.
In the case when default build profile is not suitable for your project there two other
profiles `release` and `debug` that can be enabled using special macro definitions.
You can change build profile [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf):

| Name                         | Description                                             |
|------------------------------|---------------------------------------------------------|
| `MBED_BUILD_PROFILE_RELEASE` | Release profile (smallest firmware, minimal error info) |
| `MBED_BUILD_PROFILE_DEBUG`   | Debug profile (largest firmware, disabled sleep mode)   |

More information about differences between build profiles can be found on the
official page [ARM Mbed OS Build Profiles](https://os.mbed.com/docs/mbed-os/v6.16/program-setup/build-profiles-and-rules.html).

#### Ignoring particular components

In case you don’t need all parts of the framework or you want to reduce the compilation
time, you can explicitly exclude folders with redundant sources. For example, to remove
`cellular`, `kvstore` and `nanostack` features from the build process, navigate
to the root of your project and create a new file `.mbedignore` with the following
contents:

```ini
mbed-os/connectivity/cellular/*
mbed-os/connectivity/nanostack/*
mbed-os/storage/kvstore/*
```

#### Custom Targets

In case when your board is not officially supported by [Mbed](#framework-mbed) you can
manually add custom board definitions to your project. First of all, you need to create
a special file `custom_targets.json` in the root folder of your project where you
describe your board, for example here is the configuration for `NUCLEO-F401RE` board:

```json
{
  "NUCLEO_F401RE": {
    "inherits": [
        "MCU_STM32"
    ],
    "supported_form_factors": [
        "ARDUINO",
        "MORPHO"
    ],
    "core": "Cortex-M4F",
    "extra_labels_add": [
        "STM32F4",
        "STM32F401xE"
    ],
    "macros_add": [
        "STM32F401xE"
    ],
    "config": {
        "clock_source": {
            "help": "Mask value : USE_PLL_HSE_EXTC | USE_PLL_HSE_XTAL (need HW patch) | USE_PLL_HSI",
            "value": "USE_PLL_HSE_EXTC|USE_PLL_HSI",
            "macro_name": "CLOCK_SOURCE"
        }
    },
    "detect_code": [
        "0720"
    ],
    "device_has_add": [
        "SERIAL_ASYNCH",
        "FLASH",
        "MPU"
    ],
    "device_name": "STM32F401RE"
  }
}
```

Secondly, you need to add code specific to your target to the `src` folder of your project.
Usually, it’s a good idea to isolate this code in a separate folder and add the path to this folder
to [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf):

```ini
[env:my_custom_board]
platform = nxplpc
framework = mbed
board = my_custom_board
build_flags = -I$PROJECT_SRC_DIR/MY_CUSTOM_BOARD_TARGET
```

Next, you need to inform PlatformIO that there is a new custom board. To do this, you can create
`boards` directory in the root folder of your project and add a board manifest file with your
board name, e.g. `my_custom_board.json` as described here [Custom Embedded Boards](../platforms/creating_board.md#board-creating)

After these steps, your project structure should look like this:

```bash
project_dir
├── include
├── boards
│    └── my_custom_board.json
├── src
│    ├── main.cpp
│    └── MY_CUSTOM_BOARD_TARGET
│         ├── pinNames.h
│         └── pinNames.c
├── custom_targets.json
└── platformio.ini
```

More information about adding custom targets can be found on the official page
: [Adding and configuring targets](https://os.mbed.com/docs/mbed-os/v6.2/porting/porting-custom-boards.html).

See full examples with a custom board:

- [https://github.com/platformio/platform-ststm32/tree/develop/examples/mbed-rtos-custom-target](https://github.com/platformio/platform-ststm32/tree/develop/examples/mbed-rtos-custom-target)

## Platforms

| Name                                                                             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | Freescale Kinetis Microcontrollers is family of multiple hardware- and software-compatible ARM Cortex-M0+, Cortex-M4 and Cortex-M7-based MCU series. Kinetis MCUs offer exceptional low-power performance, scalability and feature integration.                                                                                                                                                                                                                                               |
| [Maxim 32](../platforms/maxim32.md#platform-maxim32)                             | Maxim’s microcontrollers provide low-power, efficient, and secure solutions for challenging embedded applications. Maxim’s processors embed cutting-edge technologies to secure data and intellectual property, proven analog circuitry for real-world applications, and battery-conserving low power operation.                                                                                                                                                                              |
| [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.                                                                                                                                                                                                                                      |
| [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | The i.MX RT series of crossover processors features the Arm Cortex-M core, real-time functionality and MCU usability at a cost-effective price.                                                                                                                                                                                                                                                                                                                                               |
| [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | The NXP LPC is a family of 32-bit microcontroller integrated circuits by NXP Semiconductors. The LPC chips are grouped into related series that are based around the same 32-bit ARM processor core, such as the Cortex-M4F, Cortex-M3, Cortex-M0+, or Cortex-M0. Internally, each microcontroller consists of the processor core, static RAM memory, flash memory, debugging interface, and various peripherals.                                                                             |
| [RISC-V GAP](../platforms/riscv_gap.md#platform-riscv-gap)                       | GreenWaves GAP8 IoT application processor enables the cost-effective development, deployment and autonomous operation of intelligent sensing devices that capture, analyze, classify and act on the fusion of rich data sources such as images, sounds or vibrations.                                                                                                                                                                                                                         |
| [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | Silicon Labs EFM32 Gecko 32-bit microcontroller (MCU) family includes devices that offer flash memory configurations up to 256 kB, 32 kB of RAM and CPU speeds up to 48 MHz. Based on the powerful ARM Cortex-M core, the Gecko family features innovative low energy techniques, short wake-up time from energy saving modes and a wide selection of peripherals, making it ideal for battery operated applications and other systems requiring high performance and low-energy consumption. |
| [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development.                                                                                                                                |

## Examples

* [Mbed for Freescale Kinetis](https://github.com/platformio/platform-freescalekinetis/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for Maxim 32](https://github.com/platformio/platform-maxim32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for Nordic nRF52](https://github.com/platformio/platform-nordicnrf52/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for NXP i.MX RT](https://github.com/platformio/platform-nxpimxrt/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for NXP LPC](https://github.com/platformio/platform-nxplpc/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for RISC-V GAP](https://github.com/platformio/platform-riscv_gap/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for Silicon Labs EFM32](https://github.com/platformio/platform-siliconlabsefm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Mbed for ST STM32](https://github.com/platformio/platform-ststm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                                              | Platform                                                                         | MCU                     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|-------------------------|-------------|---------|-------|
| [EFM32GG-STK3700 Giant Gecko](../boards/siliconlabsefm32/efm32gg_stk3700.md#board-siliconlabsefm32-efm32gg-stk3700)               | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | EFM32GG990F1024         | 48MHz       | 1MB     | 128KB |
| [Ethernet IoT Starter Kit](../boards/freescalekinetis/IBMEthernetKit.md#board-freescalekinetis-ibmethernetkit)                    | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK64FN1M0VLL12          | 120MHz      | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K22F](../boards/freescalekinetis/frdm_k22f.md#board-freescalekinetis-frdm-k22f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK22FN512VLH12          | 120MHz      | 512KB   | 128KB |
| [Freescale Kinetis FRDM-K64F](../boards/freescalekinetis/frdm_k64f.md#board-freescalekinetis-frdm-k64f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK64FN1M0VLL12          | 120MHz      | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K66F](../boards/freescalekinetis/frdm_k66f.md#board-freescalekinetis-frdm-k66f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK66FN2M0VMD18          | 180MHz      | 2MB     | 256KB |
| [Freescale Kinetis FRDM-K82F](../boards/freescalekinetis/frdm_k82f.md#board-freescalekinetis-frdm-k82f)                           | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MK82FN256VLL15          | 150MHz      | 256KB   | 256KB |
| [Freescale Kinetis FRDM-KL25Z](../boards/freescalekinetis/frdm_kl25z.md#board-freescalekinetis-frdm-kl25z)                        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MKL25Z128VLK4           | 48MHz       | 128KB   | 16KB  |
| [Freescale Kinetis FRDM-KL43Z](../boards/freescalekinetis/frdm_kl43z.md#board-freescalekinetis-frdm-kl43z)                        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MKL43Z256VLH4           | 48MHz       | 256KB   | 32KB  |
| [Freescale Kinetis FRDM-KL46Z](../boards/freescalekinetis/frdm_kl46z.md#board-freescalekinetis-frdm-kl46z)                        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MKL46Z256VLL4           | 48MHz       | 256KB   | 32KB  |
| [Freescale Kinetis FRDM-KW41Z](../boards/freescalekinetis/frdm_kw41z.md#board-freescalekinetis-frdm-kw41z)                        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis)  | MKW41Z512VHT4           | 48MHz       | 512KB   | 128KB |
| [GAPuino GAP8](../boards/riscv_gap/gapuino.md#board-riscv-gap-gapuino)                                                            | [RISC-V GAP](../platforms/riscv_gap.md#platform-riscv-gap)                       | GAP8                    | 250MHz      | 64MB    | 8MB   |
| [L476DMW1K](../boards/ststm32/rhombio_l476dmw1k.md#board-ststm32-rhombio-l476dmw1k)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L476VGT6           | 80MHz       | 1MB     | 128KB |
| [Maxim ARM mbed Enabled Development Platform for MAX32600](../boards/maxim32/max32600mbed.md#board-maxim32-max32600mbed)          | [Maxim 32](../platforms/maxim32.md#platform-maxim32)                             | MAX32600                | 24MHz       | 256KB   | 32KB  |
| [NXP LPCXpresso54114](../boards/nxplpc/lpc54114.md#board-nxplpc-lpc54114)                                                         | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC54114J256BD64        | 100MHz      | 256KB   | 192KB |
| [NXP LPCXpresso54608](../boards/nxplpc/lpc546xx.md#board-nxplpc-lpc546xx)                                                         | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC54608ET512           | 180MHz      | 512KB   | 200KB |
| [NXP i.MX RT1050 Evaluation Kit](../boards/nxpimxrt/mimxrt1050_evk.md#board-nxpimxrt-mimxrt1050-evk)                              | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt)                        | MIMXRT1052DVL6B         | 600MHz      | 8MB     | 32MB  |
| [NXP mbed LPC1768](../boards/nxplpc/lpc1768.md#board-nxplpc-lpc1768)                                                              | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC1768                 | 96MHz       | 512KB   | 64KB  |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52832                | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                 | NRF52840                | 64MHz       | 1MB     | 256KB |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32G474RET6           | 170MHz      | 512KB   | 128KB |
| [RushUp Cloud-JAM](../boards/ststm32/cloud_jam.md#board-ststm32-cloud-jam)                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F401RET6           | 84MHz       | 512KB   | 96KB  |
| [RushUp Cloud-JAM L4](../boards/ststm32/cloud_jam_l4.md#board-ststm32-cloud-jam-l4)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L476RGT6           | 80MHz       | 1MB     | 128KB |
| [SLSTK3701A Giant Gecko S1](../boards/siliconlabsefm32/efm32gg11_stk3701.md#board-siliconlabsefm32-efm32gg11-stk3701)             | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | EFM32GG11B820F2048GL192 | 48MHz       | 2MB     | 512KB |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F413ZHT6           | 100MHz      | 1.50MB  | 320KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F429ZIT6           | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F469NIH6           | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F746NGH6           | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F769NIH6           | 216MHz      | 2MB     | 512KB |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L476VGT6           | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L496AGI6           | 80MHz       | 1MB     | 320KB |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L475VGT6           | 80MHz       | 1MB     | 96KB  |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L072CZ             | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F070RBT6           | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F072RBT6           | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F091RCT6           | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F103RBT6           | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F207ZGT6           | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F303K8T6           | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F303RET6           | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F303ZE](../boards/ststm32/nucleo_f303ze.md#board-ststm32-nucleo-f303ze)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F303ZET6           | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F401RET6           | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F411RET6           | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F412ZGT6           | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F413ZHT6           | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F429ZIT6           | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F439ZIT6           | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F446RET6           | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F446ZET6           | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F746ZGT6           | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F756ZG             | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F767ZIT6           | 216MHz      | 2MB     | 512KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H723ZGT6           | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H743ZIT6           | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L073RZ             | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L152RET6           | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L432KCU6           | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L433RC             | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L476RGT6           | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L486RG](../boards/ststm32/nucleo_l486rg.md#board-ststm32-nucleo-l486rg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L486RGT6           | 80MHz       | 1MB     | 128KB |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L496ZGT6           | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L496ZGT6P          | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32L4R5ZIT6           | 120MHz      | 2MB     | 640KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32U575ZIT6Q          | 160MHz      | 2MB     | 768KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32H747XIH6           | 400MHz      | 2MB     | 512KB |
| [Seeed Arch Max](../boards/ststm32/seeedArchMax.md#board-ststm32-seeedarchmax)                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F407VET6           | 168MHz      | 512KB   | 192KB |
| [Seeed Arch Pro](../boards/nxplpc/seeedArchPro.md#board-nxplpc-seeedarchpro)                                                      | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)                                | LPC1768                 | 96MHz       | 512KB   | 64KB  |
| [Seeed Wio 3G](../boards/ststm32/wio_3g.md#board-ststm32-wio-3g)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                             | STM32F439VI             | 180MHz      | 2MB     | 256KB |
| [Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT](../boards/siliconlabsefm32/tb_sense_12.md#board-siliconlabsefm32-tb-sense-12) | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | EFR32MG12P432F1024      | 40MHz       | 1MB     | 256KB |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                          | Platform                                                                        | MCU            | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------------|-------------|---------|-------|
| [Hexiwear](../boards/freescalekinetis/hexiwear.md#board-freescalekinetis-hexiwear)                            | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | MK64FN1M0VDC12 | 120MHz      | 1MB     | 256KB |
| [MAX32620FTHR](../boards/maxim32/max32620fthr.md#board-maxim32-max32620fthr)                                  | [Maxim 32](../platforms/maxim32.md#platform-maxim32)                            | MAX32620FTHR   | 96MHz       | 2MB     | 256KB |
| [MTS Dragonfly](../boards/ststm32/mts_dragonfly_f411re.md#board-ststm32-mts-dragonfly-f411re)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [Maxim Health Sensor Platform](../boards/maxim32/max32620hsp.md#board-maxim32-max32620hsp)                    | [Maxim 32](../platforms/maxim32.md#platform-maxim32)                            | MAX32620       | 96MHz       | 2MB     | 256KB |
| [Maxim Wireless Sensor Node Demonstrator](../boards/maxim32/maxwsnenv.md#board-maxim32-maxwsnenv)             | [Maxim 32](../platforms/maxim32.md#platform-maxim32)                            | MAX32610       | 24MHz       | 256KB   | 32KB  |
| [MultiTech xDot](../boards/ststm32/xdot_l151cc.md#board-ststm32-xdot-l151cc)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32L151CCU6  | 32MHz       | 256KB   | 32KB  |
| [NAMote72](../boards/ststm32/mote_l152rc.md#board-ststm32-mote-l152rc)                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32L152RC    | 32MHz       | 256KB   | 32KB  |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [SDT52832B](../boards/nordicnrf52/sdt52832b.md#board-nordicnrf52-sdt52832b)                                   | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)                | NRF52832       | 64MHz       | 512KB   | 64KB  |
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb) | [ST STM32](../platforms/ststm32.md#platform-ststm32)                            | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### Freescale

| Name                                                                                                           | Platform                                                                        | Debug    | MCU            | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [Ethernet IoT Starter Kit](../boards/freescalekinetis/IBMEthernetKit.md#board-freescalekinetis-ibmethernetkit) | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK64FN1M0VLL12 | 120MHz      | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K22F](../boards/freescalekinetis/frdm_k22f.md#board-freescalekinetis-frdm-k22f)        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK22FN512VLH12 | 120MHz      | 512KB   | 128KB |
| [Freescale Kinetis FRDM-K64F](../boards/freescalekinetis/frdm_k64f.md#board-freescalekinetis-frdm-k64f)        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK64FN1M0VLL12 | 120MHz      | 1MB     | 256KB |
| [Freescale Kinetis FRDM-K66F](../boards/freescalekinetis/frdm_k66f.md#board-freescalekinetis-frdm-k66f)        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK66FN2M0VMD18 | 180MHz      | 2MB     | 256KB |
| [Freescale Kinetis FRDM-K82F](../boards/freescalekinetis/frdm_k82f.md#board-freescalekinetis-frdm-k82f)        | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MK82FN256VLL15 | 150MHz      | 256KB   | 256KB |
| [Freescale Kinetis FRDM-KL25Z](../boards/freescalekinetis/frdm_kl25z.md#board-freescalekinetis-frdm-kl25z)     | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MKL25Z128VLK4  | 48MHz       | 128KB   | 16KB  |
| [Freescale Kinetis FRDM-KL43Z](../boards/freescalekinetis/frdm_kl43z.md#board-freescalekinetis-frdm-kl43z)     | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MKL43Z256VLH4  | 48MHz       | 256KB   | 32KB  |
| [Freescale Kinetis FRDM-KL46Z](../boards/freescalekinetis/frdm_kl46z.md#board-freescalekinetis-frdm-kl46z)     | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MKL46Z256VLL4  | 48MHz       | 256KB   | 32KB  |
| [Freescale Kinetis FRDM-KW41Z](../boards/freescalekinetis/frdm_kw41z.md#board-freescalekinetis-frdm-kw41z)     | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | On-board | MKW41Z512VHT4  | 48MHz       | 512KB   | 128KB |

### Generic

| Name                                                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |

### GreenWaves Technologies

| Name                                                                   | Platform                                                   | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [GAPuino GAP8](../boards/riscv_gap/gapuino.md#board-riscv-gap-gapuino) | [RISC-V GAP](../platforms/riscv_gap.md#platform-riscv-gap) | On-board | GAP8  | 250MHz      | 64MB    | 8MB   |

### Maxim

| Name                                                                                                                     | Platform                                             | Debug    | MCU          | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [MAX32620FTHR](../boards/maxim32/max32620fthr.md#board-maxim32-max32620fthr)                                             | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | External | MAX32620FTHR | 96MHz       | 2MB     | 256KB |
| [MAX32625MBED](../boards/maxim32/max32625mbed.md#board-maxim32-max32625mbed)                                             | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | No       | MAX32625     | 96MHz       | 512KB   | 160KB |
| [MAX32625PICO](../boards/maxim32/max32625pico.md#board-maxim32-max32625pico)                                             | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | No       | MAX32625     | 96MHz       | 512KB   | 160KB |
| [Maxim ARM mbed Enabled Development Platform for MAX32600](../boards/maxim32/max32600mbed.md#board-maxim32-max32600mbed) | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | On-board | MAX32600     | 24MHz       | 256KB   | 32KB  |
| [Maxim Health Sensor Platform](../boards/maxim32/max32620hsp.md#board-maxim32-max32620hsp)                               | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | External | MAX32620     | 96MHz       | 2MB     | 256KB |
| [Maxim MAX32630FTHR Application Platform](../boards/maxim32/max32630fthr.md#board-maxim32-max32630fthr)                  | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | No       | MAX32630     | 96MHz       | 2MB     | 512KB |
| [Maxim Wireless Sensor Node Demonstrator](../boards/maxim32/maxwsnenv.md#board-maxim32-maxwsnenv)                        | [Maxim 32](../platforms/maxim32.md#platform-maxim32) | External | MAX32610     | 24MHz       | 256KB   | 32KB  |

### MikroElektronika

| Name                                                                               | Platform                                                                        | Debug    | MCU            | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [Hexiwear](../boards/freescalekinetis/hexiwear.md#board-freescalekinetis-hexiwear) | [Freescale Kinetis](../platforms/freescalekinetis.md#platform-freescalekinetis) | External | MK64FN1M0VDC12 | 120MHz      | 1MB     | 256KB |

### MultiTech

| Name                                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [MTS Dragonfly](../boards/ststm32/mts_dragonfly_f411re.md#board-ststm32-mts-dragonfly-f411re) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech xDot](../boards/ststm32/xdot_l151cc.md#board-ststm32-xdot-l151cc)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L151CCU6 | 32MHz       | 256KB   | 32KB  |

### NXP

| Name                                                                                                 | Platform                                                  | Debug    | MCU              | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|----------|------------------|-------------|---------|-------|
| [NXP LPCXpresso54114](../boards/nxplpc/lpc54114.md#board-nxplpc-lpc54114)                            | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)         | On-board | LPC54114J256BD64 | 100MHz      | 256KB   | 192KB |
| [NXP LPCXpresso54608](../boards/nxplpc/lpc546xx.md#board-nxplpc-lpc546xx)                            | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)         | On-board | LPC54608ET512    | 180MHz      | 512KB   | 200KB |
| [NXP i.MX RT1050 Evaluation Kit](../boards/nxpimxrt/mimxrt1050_evk.md#board-nxpimxrt-mimxrt1050-evk) | [NXP i.MX RT](../platforms/nxpimxrt.md#platform-nxpimxrt) | On-board | MIMXRT1052DVL6B  | 600MHz      | 8MB     | 32MB  |
| [NXP mbed LPC1768](../boards/nxplpc/lpc1768.md#board-nxplpc-lpc1768)                                 | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)         | On-board | LPC1768          | 96MHz       | 512KB   | 64KB  |

### Nordic

| Name                                                                                     | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Olimex

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |

### RushUp

| Name                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [RushUp Cloud-JAM](../boards/ststm32/cloud_jam.md#board-ststm32-cloud-jam)          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401RET6 | 84MHz       | 512KB   | 96KB  |
| [RushUp Cloud-JAM L4](../boards/ststm32/cloud_jam_l4.md#board-ststm32-cloud-jam-l4) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476RGT6 | 80MHz       | 1MB     | 128KB |

### ST

| Name                                                                                                          | Platform                                             | Debug    | MCU            | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F469NIH6  | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F769NIH6  | 216MHz      | 2MB     | 512KB |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496AGI6  | 80MHz       | 1MB     | 320KB |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F070RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F303ZE](../boards/ststm32/nucleo_f303ze.md#board-ststm32-nucleo-f303ze)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303ZET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L152RET6  | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L486RG](../boards/ststm32/nucleo_l486rg.md#board-ststm32-nucleo-l486rg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L486RGT6  | 80MHz       | 1MB     | 128KB |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6P | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32U575ZIT6Q | 160MHz      | 2MB     | 768KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H747XIH6  | 400MHz      | 2MB     | 512KB |

### SeeedStudio

| Name                                                                           | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Seeed Arch Max](../boards/ststm32/seeedArchMax.md#board-ststm32-seeedarchmax) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F407VET6 | 168MHz      | 512KB   | 192KB |
| [Seeed Arch Pro](../boards/nxplpc/seeedArchPro.md#board-nxplpc-seeedarchpro)   | [NXP LPC](../platforms/nxplpc.md#platform-nxplpc)    | On-board | LPC1768       | 96MHz       | 512KB   | 64KB  |
| [Seeed Wio 3G](../boards/ststm32/wio_3g.md#board-ststm32-wio-3g)               | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439VI   | 180MHz      | 2MB     | 256KB |

### Semtech

| Name                                                                   | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [NAMote72](../boards/ststm32/mote_l152rc.md#board-ststm32-mote-l152rc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L152RC | 32MHz       | 256KB   | 32KB  |

### Sigma Delta Technologies

| Name                                                                        | Platform                                                         | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [SDT32620B](../boards/maxim32/sdt32620b.md#board-maxim32-sdt32620b)         | [Maxim 32](../platforms/maxim32.md#platform-maxim32)             | No       | MAX32620IWG | 96MHz       | 2MB     | 256KB |
| [SDT32625B](../boards/maxim32/sdt32625b.md#board-maxim32-sdt32625b)         | [Maxim 32](../platforms/maxim32.md#platform-maxim32)             | No       | MAX32625ITK | 96MHz       | 512KB   | 160KB |
| [SDT52832B](../boards/nordicnrf52/sdt52832b.md#board-nordicnrf52-sdt52832b) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832    | 64MHz       | 512KB   | 64KB  |

### Silicon Labs

| Name                                                                                                                              | Platform                                                                         | Debug    | MCU                     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------|-------------------------|-------------|---------|-------|
| [EFM32GG-STK3700 Giant Gecko](../boards/siliconlabsefm32/efm32gg_stk3700.md#board-siliconlabsefm32-efm32gg-stk3700)               | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | On-board | EFM32GG990F1024         | 48MHz       | 1MB     | 128KB |
| [SLSTK3701A Giant Gecko S1](../boards/siliconlabsefm32/efm32gg11_stk3701.md#board-siliconlabsefm32-efm32gg11-stk3701)             | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | On-board | EFM32GG11B820F2048GL192 | 48MHz       | 2MB     | 512KB |
| [Thunderboard Sense 2 Sensor-to-Cloud Advanced IoT](../boards/siliconlabsefm32/tb_sense_12.md#board-siliconlabsefm32-tb-sense-12) | [Silicon Labs EFM32](../platforms/siliconlabsefm32.md#platform-siliconlabsefm32) | On-board | EFR32MG12P432F1024      | 40MHz       | 1MB     | 256KB |

### rhomb.io

| Name                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [L476DMW1K](../boards/ststm32/rhombio_l476dmw1k.md#board-ststm32-rhombio-l476dmw1k) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476VGT6 | 80MHz       | 1MB     | 128KB |
