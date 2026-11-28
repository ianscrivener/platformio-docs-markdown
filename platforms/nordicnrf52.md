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

<a id="platform-nordicnrf52"></a>

# Nordic nRF52

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/nordicnrf52](https://registry.platformio.org/platforms/platformio/nordicnrf52)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/nordicnrf52`

The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.

For more detailed information please visit [vendor site](https://www.nordicsemi.com/Products/nRF52-Series-SoC?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Tutorials](#tutorials)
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

## Tutorials

* [Arduino and Nordic nRF52-DK: debugging and unit testing](../tutorials/nordicnrf52/arduino_debugging_unit_testing.md#tutorial-nordicnrf52-arduino-debugging-unit-testing)
* [Zephyr and Nordic nRF52-DK: debugging, unit testing, project analysis](../tutorials/nordicnrf52/zephyr_debugging_unit_testing_inspect.md#tutorial-nordicnrf52-zephyr-debugging-unit-testing-analysis)

## Examples

Examples are listed from [Nordic nRF52 development platform repository](https://github.com/platformio/platform-nordicnrf52/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [zephyr-blink](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/zephyr-blink?utm_source=platformio.org&utm_medium=docs)
* [zephyr-net-echo-client](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/zephyr-net-echo-client?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-ble-battery](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/mbed-rtos-ble-battery?utm_source=platformio.org&utm_medium=docs)
* [arduino-ble-led](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/arduino-ble-led?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-blink-baremetal](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/mbed-rtos-blink-baremetal?utm_source=platformio.org&utm_medium=docs)
* [zephyr-ble-beacon](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/zephyr-ble-beacon?utm_source=platformio.org&utm_medium=docs)
* [zephyr-subsys-nvs](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/zephyr-subsys-nvs?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-nfc](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/mbed-rtos-nfc?utm_source=platformio.org&utm_medium=docs)
* [arduino-nina-b1-generic-example](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/arduino-nina-b1-generic-example?utm_source=platformio.org&utm_medium=docs)
* [arduino-bluefruit-bleuart](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/arduino-bluefruit-bleuart?utm_source=platformio.org&utm_medium=docs)
* [arduino-serial-plotter](https://github.com/platformio/platform-nordicnrf52/tree/master/examples/arduino-serial-plotter?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                                      | MCU      | Frequency   | Flash    | RAM     |
|---------------------------------------------------------------------------------------------------------------------------|----------|-------------|----------|---------|
| [Arduino Nicla Sense ME](../boards/nordicnrf52/nicla_sense_me.md#board-nordicnrf52-nicla-sense-me)                        | NRF52832 | 64MHz       | 515.25KB | 62.78KB |
| [BBC micro:bit V2](../boards/nordicnrf52/bbcmicrobit_v2.md#board-nordicnrf52-bbcmicrobit-v2)                              | NRF52833 | 64MHz       | 512KB    | 128KB   |
| [BL652 Development Kit](../boards/nordicnrf52/laird_bl652_dvk.md#board-nordicnrf52-laird-bl652-dvk)                       | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [BL653 Development Kit](../boards/nordicnrf52/laird_bl653_dvk.md#board-nordicnrf52-laird-bl653-dvk)                       | NRF52833 | 64MHz       | 512KB    | 128KB   |
| [BL654 Development Kit](../boards/nordicnrf52/laird_bl654_dvk.md#board-nordicnrf52-laird-bl654-dvk)                       | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [Delta DFBM-NQ620](../boards/nordicnrf52/delta_dfbm_nq620.md#board-nordicnrf52-delta-dfbm-nq620)                          | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [ElectronutLabs Blip](../boards/nordicnrf52/electronut_blip.md#board-nordicnrf52-electronut-blip)                         | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [ElectronutLabs Papyr](../boards/nordicnrf52/electronut_papyr.md#board-nordicnrf52-electronut-papyr)                      | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [Makerdiary nRF52832-MDK](../boards/nordicnrf52/nrf52832_mdk.md#board-nordicnrf52-nrf52832-mdk)                           | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [Makerdiary nRF52840-MDK](../boards/nordicnrf52/nrf52840_mdk.md#board-nordicnrf52-nrf52840-mdk)                           | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                                           | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [Nordic nRF52833-DK](../boards/nordicnrf52/nrf52833_dk.md#board-nordicnrf52-nrf52833-dk)                                  | NRF52833 | 64MHz       | 512KB    | 128KB   |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                                  | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [Nordic nRF52840-DK (Adafruit BSP)](../boards/nordicnrf52/nrf52840_dk_adafruit.md#board-nordicnrf52-nrf52840-dk-adafruit) | NRF52840 | 64MHz       | 796KB    | 243KB   |
| [PHYTEC reel board](../boards/nordicnrf52/reel_board.md#board-nordicnrf52-reel-board)                                     | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [PHYTEC reel board v2](../boards/nordicnrf52/reel_board_v2.md#board-nordicnrf52-reel-board-v2)                            | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [RedBearLab BLE Nano 2](../boards/nordicnrf52/redbear_blenano2.md#board-nordicnrf52-redbear-blenano2)                     | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [RedBearLab Blend 2](../boards/nordicnrf52/redbear_blend2.md#board-nordicnrf52-redbear-blend2)                            | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [VNG VBLUno52](../boards/nordicnrf52/vbluno52.md#board-nordicnrf52-vbluno52)                                              | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [decaWave DWM1001 Module Development Board](../boards/nordicnrf52/dwm1001_dev.md#board-nordicnrf52-dwm1001-dev)           | NRF52832 | 64MHz       | 512KB    | 64KB    |
| [u-blox BMD-345-EVAL](../boards/nordicnrf52/ublox_bmd345eval_nrf52840.md#board-nordicnrf52-ublox-bmd345eval-nrf52840)     | NRF52840 | 64MHz       | 1MB      | 256KB   |
| [u-blox EVK-NINA-B1](../boards/nordicnrf52/ublox_evk_nina_b1.md#board-nordicnrf52-ublox-evk-nina-b1)                      | NRF52832 | 64MHz       | 512KB    | 64KB    |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                                           | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------------|---------|-------|
| [96Boards Nitrogen](../boards/nordicnrf52/96b_nitrogen.md#board-nordicnrf52-96b-nitrogen)                                                      | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Adafruit Bluefruit nRF52832 Feather](../boards/nordicnrf52/adafruit_feather_nrf52832.md#board-nordicnrf52-adafruit-feather-nrf52832)          | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Adafruit CLUE nRF52840](../boards/nordicnrf52/adafruit_clue_nrf52840.md#board-nordicnrf52-adafruit-clue-nrf52840)                             | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Adafruit Feather Bluefruit Sense](../boards/nordicnrf52/adafruit_feather_nrf52840_sense.md#board-nordicnrf52-adafruit-feather-nrf52840-sense) | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Adafruit Feather nRF52840 Express](../boards/nordicnrf52/adafruit_feather_nrf52840.md#board-nordicnrf52-adafruit-feather-nrf52840)            | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Adafruit LED Glasses Driver nRF52840](../boards/nordicnrf52/adafruit_ledglasses_nrf52840.md#board-nordicnrf52-adafruit-ledglasses-nrf52840)   | NRF52840 | 64MHz       | 796KB   | 232KB |
| [Arduino Nano 33 BLE](../boards/nordicnrf52/nano33ble.md#board-nordicnrf52-nano33ble)                                                          | NRF52840 | 64MHz       | 960KB   | 256KB |
| [Bluey nRF52832 IoT](../boards/nordicnrf52/bluey.md#board-nordicnrf52-bluey)                                                                   | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Calliope Mini v3](../boards/nordicnrf52/calliopemini_v3.md#board-nordicnrf52-calliopemini-v3)                                                 | NRF52833 | 64MHz       | 512KB   | 128KB |
| [Circuit Playground Bluefruit](../boards/nordicnrf52/adafruit_cplaynrf52840.md#board-nordicnrf52-adafruit-cplaynrf52840)                       | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Holyiot YJ-16019](../boards/nordicnrf52/holyiot_yj16019.md#board-nordicnrf52-holyiot-yj16019)                                                 | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [ItsyBitsy nRF52840 Express](../boards/nordicnrf52/adafruit_itsybitsy_nrf52840.md#board-nordicnrf52-adafruit-itsybitsy-nrf52840)               | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Laird Connectivity Pinnacle 100 DVK](../boards/nordicnrf52/laird_pinnacle_100_dvk.md#board-nordicnrf52-laird-pinnacle-100-dvk)                | NRF52840 | 64MHz       | 1MB     | 256KB |
| [Metro nRF52840 Express](../boards/nordicnrf52/adafruit_metro_nrf52840.md#board-nordicnrf52-adafruit-metro-nrf52840)                           | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Nordic Thingy:52 (nRF52-PCA20020)](../boards/nordicnrf52/thingy_52.md#board-nordicnrf52-thingy-52)                                            | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Particle Argon](../boards/nordicnrf52/particle_argon.md#board-nordicnrf52-particle-argon)                                                     | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Particle Boron](../boards/nordicnrf52/particle_boron.md#board-nordicnrf52-particle-boron)                                                     | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Particle Xenon](../boards/nordicnrf52/particle_xenon.md#board-nordicnrf52-particle-xenon)                                                     | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Raytac MDBT50Q-RX Dongle](../boards/nordicnrf52/raytac_mdbt50q_rx.md#board-nordicnrf52-raytac-mdbt50q-rx)                                     | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Ruuvi Tag](../boards/nordicnrf52/ruuvitag.md#board-nordicnrf52-ruuvitag)                                                                      | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [SDT52832B](../boards/nordicnrf52/sdt52832b.md#board-nordicnrf52-sdt52832b)                                                                    | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Taida Century nRF52 mini board](../boards/nordicnrf52/stct_nrf52_minidev.md#board-nordicnrf52-stct-nrf52-minidev)                             | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [hackaBLE](../boards/nordicnrf52/hackaBLE.md#board-nordicnrf52-hackable)                                                                       | NRF52832 | 64MHz       | 512KB   | 64KB  |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-nordicnrf52/releases)
of Nordic nRF52 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = nordicnrf52
board = ...

; Specific version
[env:custom_stable]
platform = nordicnrf52@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-nordicnrf52.git
board = ...
```

## Packages

| Name                                                                                                              | Description                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| [framework-arduino-mbed](https://registry.platformio.org/tools/platformio/framework-arduino-mbed)                 | Arduino framework supporting mbed-enabled boards                                                                         |
| [framework-arduinoadafruitnrf52](https://registry.platformio.org/tools/platformio/framework-arduinoadafruitnrf52) | Arduino Wiring-based Framework for Nordic Semiconductor nRF52 BLE SoC                                                    |
| [framework-arduinonordicnrf5](https://registry.platformio.org/tools/platformio/framework-arduinonordicnrf5)       | Arduino Wiring-based Framework for Nordic Semiconductor nRF5 based boards                                                |
| [framework-cmsis](https://registry.platformio.org/tools/platformio/framework-cmsis)                               | Vendor-independent hardware abstraction layer for the Cortex-M processor series                                          |
| [framework-mbed](https://registry.platformio.org/tools/platformio/framework-mbed)                                 | Arm Mbed OS is a platform operating system designed for the internet of things                                           |
| [framework-zephyr](https://registry.platformio.org/tools/platformio/framework-zephyr)                             | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                         |
| [tool-adafruit-nrfutil](https://registry.platformio.org/tools/platformio/tool-adafruit-nrfutil)                   | adafruit-nrfutil is a Python package that includes the adafruit-nrfutil command line utility and the nordicsemi library. |
| [tool-bossac-nordicnrf52](https://registry.platformio.org/tools/platformio/tool-bossac-nordicnrf52)               | Basic Open Source SAM-BA Application (BOSSA) for Nordic nRF52 microcontrollers                                           |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                                         | CMake is an open-source, cross-platform family of tools designed to build, test and package software                     |
| [tool-dtc](https://registry.platformio.org/tools/platformio/tool-dtc)                                             | Device tree compiler                                                                                                     |
| [tool-gperf](https://registry.platformio.org/tools/platformio/tool-gperf)                                         | GNU gperf is a perfect hash function generator                                                                           |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                                         | Software and Documentation Pack for SEGGER J-Link debug probes                                                           |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                                         | Ninja is a small build system with a focus on speed                                                                      |
| [tool-nrfjprog](https://registry.platformio.org/tools/platformio/tool-nrfjprog)                                   | nRFx command line tools                                                                                                  |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                                     | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing                  |
| [tool-sreccat](https://registry.platformio.org/tools/platformio/tool-sreccat)                                     | Collection of powerful tools for manipulating EPROM load files                                                           |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi)             | GNU toolchain for Arm Cortex-M and Cortex-R processors                                                                   |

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
| [Mbed](../frameworks/mbed.md#framework-mbed)          | Arm Mbed OS is a platform operating system designed for the internet of things                                                                                                                                                   |
| [Zephyr](../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### 96Boards

| Name                                                                                      | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [96Boards Nitrogen](../boards/nordicnrf52/96b_nitrogen.md#board-nordicnrf52-96b-nitrogen) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Adafruit

| Name                                                                                                                                           | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Adafruit Bluefruit nRF52832 Feather](../boards/nordicnrf52/adafruit_feather_nrf52832.md#board-nordicnrf52-adafruit-feather-nrf52832)          | External | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Adafruit CLUE nRF52840](../boards/nordicnrf52/adafruit_clue_nrf52840.md#board-nordicnrf52-adafruit-clue-nrf52840)                             | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Adafruit Feather Bluefruit Sense](../boards/nordicnrf52/adafruit_feather_nrf52840_sense.md#board-nordicnrf52-adafruit-feather-nrf52840-sense) | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Adafruit Feather nRF52840 Express](../boards/nordicnrf52/adafruit_feather_nrf52840.md#board-nordicnrf52-adafruit-feather-nrf52840)            | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Adafruit LED Glasses Driver nRF52840](../boards/nordicnrf52/adafruit_ledglasses_nrf52840.md#board-nordicnrf52-adafruit-ledglasses-nrf52840)   | External | NRF52840 | 64MHz       | 796KB   | 232KB |
| [Circuit Playground Bluefruit](../boards/nordicnrf52/adafruit_cplaynrf52840.md#board-nordicnrf52-adafruit-cplaynrf52840)                       | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [ItsyBitsy nRF52840 Express](../boards/nordicnrf52/adafruit_itsybitsy_nrf52840.md#board-nordicnrf52-adafruit-itsybitsy-nrf52840)               | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Metro nRF52840 Express](../boards/nordicnrf52/adafruit_metro_nrf52840.md#board-nordicnrf52-adafruit-metro-nrf52840)                           | External | NRF52840 | 64MHz       | 796KB   | 243KB |

### Arduino

| Name                                                                                               | Debug    | MCU      | Frequency   | Flash    | RAM     |
|----------------------------------------------------------------------------------------------------|----------|----------|-------------|----------|---------|
| [Arduino Nano 33 BLE](../boards/nordicnrf52/nano33ble.md#board-nordicnrf52-nano33ble)              | External | NRF52840 | 64MHz       | 960KB    | 256KB   |
| [Arduino Nicla Sense ME](../boards/nordicnrf52/nicla_sense_me.md#board-nordicnrf52-nicla-sense-me) | On-board | NRF52832 | 64MHz       | 515.25KB | 62.78KB |

### BBC

| Name                                                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [BBC micro:bit V2](../boards/nordicnrf52/bbcmicrobit_v2.md#board-nordicnrf52-bbcmicrobit-v2) | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |

### Calliope

| Name                                                                                           | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Calliope Mini v3](../boards/nordicnrf52/calliopemini_v3.md#board-nordicnrf52-calliopemini-v3) | External | NRF52833 | 64MHz       | 512KB   | 128KB |

### Delta

| Name                                                                                             | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Delta DFBM-NQ620](../boards/nordicnrf52/delta_dfbm_nq620.md#board-nordicnrf52-delta-dfbm-nq620) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Electronut Labs

| Name                                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Bluey nRF52832 IoT](../boards/nordicnrf52/bluey.md#board-nordicnrf52-bluey) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [hackaBLE](../boards/nordicnrf52/hackaBLE.md#board-nordicnrf52-hackable)     | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### ElectronutLabs

| Name                                                                                                 | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [ElectronutLabs Blip](../boards/nordicnrf52/electronut_blip.md#board-nordicnrf52-electronut-blip)    | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [ElectronutLabs Papyr](../boards/nordicnrf52/electronut_papyr.md#board-nordicnrf52-electronut-papyr) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Holyiot

| Name                                                                                           | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Holyiot YJ-16019](../boards/nordicnrf52/holyiot_yj16019.md#board-nordicnrf52-holyiot-yj16019) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Laird Connectivity

| Name                                                                                                                            | Debug    | MCU      | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [BL652 Development Kit](../boards/nordicnrf52/laird_bl652_dvk.md#board-nordicnrf52-laird-bl652-dvk)                             | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [BL653 Development Kit](../boards/nordicnrf52/laird_bl653_dvk.md#board-nordicnrf52-laird-bl653-dvk)                             | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |
| [BL654 Development Kit](../boards/nordicnrf52/laird_bl654_dvk.md#board-nordicnrf52-laird-bl654-dvk)                             | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [Laird Connectivity Pinnacle 100 DVK](../boards/nordicnrf52/laird_pinnacle_100_dvk.md#board-nordicnrf52-laird-pinnacle-100-dvk) | External | NRF52840 | 64MHz       | 1MB     | 256KB |

### Makerdiary

| Name                                                                                            | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Makerdiary nRF52832-MDK](../boards/nordicnrf52/nrf52832_mdk.md#board-nordicnrf52-nrf52832-mdk) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Makerdiary nRF52840-MDK](../boards/nordicnrf52/nrf52840_mdk.md#board-nordicnrf52-nrf52840-mdk) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Nordic

| Name                                                                                                                      | Debug    | MCU      | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Nordic Thingy:52 (nRF52-PCA20020)](../boards/nordicnrf52/thingy_52.md#board-nordicnrf52-thingy-52)                       | External | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                                           | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52833-DK](../boards/nordicnrf52/nrf52833_dk.md#board-nordicnrf52-nrf52833-dk)                                  | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                                  | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [Nordic nRF52840-DK (Adafruit BSP)](../boards/nordicnrf52/nrf52840_dk_adafruit.md#board-nordicnrf52-nrf52840-dk-adafruit) | On-board | NRF52840 | 64MHz       | 796KB   | 243KB |

### PHYTEC

| Name                                                                                           | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [PHYTEC reel board](../boards/nordicnrf52/reel_board.md#board-nordicnrf52-reel-board)          | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [PHYTEC reel board v2](../boards/nordicnrf52/reel_board_v2.md#board-nordicnrf52-reel-board-v2) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |

### Particle

| Name                                                                                       | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Particle Argon](../boards/nordicnrf52/particle_argon.md#board-nordicnrf52-particle-argon) | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Particle Boron](../boards/nordicnrf52/particle_boron.md#board-nordicnrf52-particle-boron) | External | NRF52840 | 64MHz       | 796KB   | 243KB |
| [Particle Xenon](../boards/nordicnrf52/particle_xenon.md#board-nordicnrf52-particle-xenon) | External | NRF52840 | 64MHz       | 796KB   | 243KB |

### Raytac

| Name                                                                                                       | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Raytac MDBT50Q-RX Dongle](../boards/nordicnrf52/raytac_mdbt50q_rx.md#board-nordicnrf52-raytac-mdbt50q-rx) | External | NRF52840 | 64MHz       | 796KB   | 243KB |

### RedBearLab

| Name                                                                                                  | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [RedBearLab BLE Nano 2](../boards/nordicnrf52/redbear_blenano2.md#board-nordicnrf52-redbear-blenano2) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [RedBearLab Blend 2](../boards/nordicnrf52/redbear_blend2.md#board-nordicnrf52-redbear-blend2)        | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Ruuvi

| Name                                                                      | Debug    | MCU      | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Ruuvi Tag](../boards/nordicnrf52/ruuvitag.md#board-nordicnrf52-ruuvitag) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Sigma Delta Technologies

| Name                                                                        | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [SDT52832B](../boards/nordicnrf52/sdt52832b.md#board-nordicnrf52-sdt52832b) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Taida Century

| Name                                                                                                               | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Taida Century nRF52 mini board](../boards/nordicnrf52/stct_nrf52_minidev.md#board-nordicnrf52-stct-nrf52-minidev) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### VNG

| Name                                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [VNG VBLUno52](../boards/nordicnrf52/vbluno52.md#board-nordicnrf52-vbluno52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### decaWave

| Name                                                                                                            | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [decaWave DWM1001 Module Development Board](../boards/nordicnrf52/dwm1001_dev.md#board-nordicnrf52-dwm1001-dev) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### u-blox

| Name                                                                                                                  | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [u-blox BMD-345-EVAL](../boards/nordicnrf52/ublox_bmd345eval_nrf52840.md#board-nordicnrf52-ublox-bmd345eval-nrf52840) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [u-blox EVK-NINA-B1](../boards/nordicnrf52/ublox_evk_nina_b1.md#board-nordicnrf52-ublox-evk-nina-b1)                  | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
