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

<a id="platform-ststm32"></a>

# ST STM32

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/ststm32](https://registry.platformio.org/platforms/platformio/ststm32)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/ststm32`

The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development.

For more detailed information please visit [vendor site](http://www.st.com/web/en/catalog/mmc/FM141/SC1169?sc=stm32&utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Tutorials](#tutorials)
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

## Tutorials

* [STM32Cube HAL and Nucleo-F401RE: debugging and unit testing](../tutorials/ststm32/stm32cube_debugging_unit_testing.md#tutorial-stm32cube-debugging-unit-testing)

## Configuration

### Switching between Arduino cores

There are three different Arduino cores for STM32 microcontrollers: STM32Duino,
Arduino STM32 (maple) and STM32L0. All of them have been developed independently,
therefore, have different functionality and set of internal libraries. By default,
official STM32Duino core is used (except cases when a board supports only one specific
core). Some of the boards support all three cores. To change the core you can use a
`board_build.core` option that needs be added to [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags):

An example of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) with `maple` core

```ini
[env:hy_tinystm103tb]
platform = ststm32
framework = arduino
board = hy_tinystm103tb
board_build.core = maple
```

### STM32Duino configuration system

STM32Duino core has several options that can be configured using the next
configuration flags in [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) section of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf):

#### C/C++ standard library configuration

| Name                                         | Description                        |
|----------------------------------------------|------------------------------------|
| `PIO_FRAMEWORK_ARDUINO_STANDARD_LIB`         | Disable Newlib Nano library        |
| `PIO_FRAMEWORK_ARDUINO_NANOLIB_FLOAT_PRINTF` | Newlib Nano + float printf support |
| `PIO_FRAMEWORK_ARDUINO_NANOLIB_FLOAT_SCANF`  | Newlib Nano + float scanf support  |

#### USART Configuration

| Name                                           | Description                  |
|------------------------------------------------|------------------------------|
| `PIO_FRAMEWORK_ARDUINO_SERIAL_WITHOUT_GENERIC` | Enabled (no generic Serial)  |
| `PIO_FRAMEWORK_ARDUINO_SERIAL_DISABLED`        | Disabled (no Serial support) |

#### USB Configuration

| Name                                              | Description                            |
|---------------------------------------------------|----------------------------------------|
| `PIO_FRAMEWORK_ARDUINO_ENABLE_CDC`                | CDC (generic Serial supersede U(S)ART) |
| `PIO_FRAMEWORK_ARDUINO_ENABLE_CDC_WITHOUT_SERIAL` | CDC (no generic Serial)                |
| `PIO_FRAMEWORK_ARDUINO_ENABLE_HID`                | HID (keyboard and mouse)               |

#### USB Speed Configuration

| Name                                           | Description                   |
|------------------------------------------------|-------------------------------|
| `PIO_FRAMEWORK_ARDUINO_USB_HIGHSPEED`          | High Speed mode               |
| `PIO_FRAMEWORK_ARDUINO_USB_HIGHSPEED_FULLMODE` | High Speed in Full Speed mode |

Example:

```ini
[env:nucleo_f401re]
platform = ststm32
framework = arduino
board = nucleo_f401re
build_flags =
  -D PIO_FRAMEWORK_ARDUINO_ENABLE_CDC
  -D PIO_FRAMEWORK_ARDUINO_NANOLIB_FLOAT_PRINTF
  -D PIO_FRAMEWORK_ARDUINO_USB_HIGHSPEED_FULLMODE
```

### Maple STM32 configuration system

In this core the USB peripheral (STM32F4 boards only) can be configured using the next
configuration flags in [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) section of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf):

#### USB Configuration for STM32F4 boards

| Name                      | Description            |
|---------------------------|------------------------|
| `ENABLE_USB_SERIAL`       | USB serial (CDC)       |
| `ENABLE_USB_MASS_STORAGE` | USB Mass Storage (MSC) |

Example:

```ini
[env:disco_f407vg]
platform = ststm32
framework = arduino
board = disco_f407vg
board_build.core = maple
build_flags = -D ENABLE_USB_MASS_STORAGE
```

### Arduino STM32L0 configuration system

Arduino STM32L0 core has several options that can be configured using the next
configuration flags in [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) section of [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf):

#### USB Configuration

| Name                                            | Description                              |
|-------------------------------------------------|------------------------------------------|
| `PIO_FRAMEWORK_ARDUINO_ENABLE_MASS_STORAGE`     | Serial + Mass Storage                    |
| `PIO_FRAMEWORK_ARDUINO_ENABLE_HID`              | Serial + Keyboard + Mouse                |
| `PIO_FRAMEWORK_ARDUINO_ENABLE_MASS_STORAGE_HID` | Serial + Mass Storage + Keyboard + Mouse |
| `PIO_FRAMEWORK_ARDUINO_NO_USB`                  | No USB                                   |

#### FS Configuration

| Name                              | Description   |
|-----------------------------------|---------------|
| `PIO_FRAMEWORK_ARDUINO_FS_SDCARD` | SDCARD (SPI)  |
| `PIO_FRAMEWORK_ARDUINO_FS_SFLASH` | SFLASH (SPI)  |

Example:

```ini
[env:cricket_l082cz]
platform = ststm32
framework = arduino
board = cricket_l082cz
build_flags =
  -D PIO_FRAMEWORK_ARDUINO_ENABLE_MASS_STORAGE
```

## Examples

Examples are listed from [ST STM32 development platform repository](https://github.com/platformio/platform-ststm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [zephyr-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/zephyr-blink?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-ll-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-ll-blink?utm_source=platformio.org&utm_medium=docs)
* [libopencm3-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/libopencm3-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-mbed-doom](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-mbed-doom?utm_source=platformio.org&utm_medium=docs)
* [arduino-mbed-rpc](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-mbed-rpc?utm_source=platformio.org&utm_medium=docs)
* [libopencm3-usb-cdcacm](https://github.com/platformio/platform-ststm32/tree/master/examples/libopencm3-usb-cdcacm?utm_source=platformio.org&utm_medium=docs)
* [cmsis-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/cmsis-blink?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-iap](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-iap?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-extmem-boot](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-extmem-boot?utm_source=platformio.org&utm_medium=docs)
* [spl-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/spl-blink?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-lcd](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-lcd?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-mesh-minimal](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-mesh-minimal?utm_source=platformio.org&utm_medium=docs)
* [arduino-mxchip-sensors](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-mxchip-sensors?utm_source=platformio.org&utm_medium=docs)
* [zephyr-cpp-synchronization](https://github.com/platformio/platform-ststm32/tree/master/examples/zephyr-cpp-synchronization?utm_source=platformio.org&utm_medium=docs)
* [zephyr-net-https-client](https://github.com/platformio/platform-ststm32/tree/master/examples/zephyr-net-https-client?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-blink-baremetal](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-blink-baremetal?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-filesystem](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-filesystem?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-sockets](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-sockets?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-wifi-client](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-wifi-client?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-usb-keyboard](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-usb-keyboard?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-ethernet-tls](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-ethernet-tls?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-blink](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-blink?utm_source=platformio.org&utm_medium=docs)
* [zephyr-drivers-can](https://github.com/platformio/platform-ststm32/tree/master/examples/zephyr-drivers-can?utm_source=platformio.org&utm_medium=docs)
* [arduino-mxchip-azureiot](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-mxchip-azureiot?utm_source=platformio.org&utm_medium=docs)
* [arduino-mxchip-filesystem](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-mxchip-filesystem?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-usb-device-dfu](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-usb-device-dfu?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)
* [arduino-external-libs](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-external-libs?utm_source=platformio.org&utm_medium=docs)
* [arduino-mxchip-wifiscan](https://github.com/platformio/platform-ststm32/tree/master/examples/arduino-mxchip-wifiscan?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-events](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-events?utm_source=platformio.org&utm_medium=docs)
* [libopencm3-1bitsy](https://github.com/platformio/platform-ststm32/tree/master/examples/libopencm3-1bitsy?utm_source=platformio.org&utm_medium=docs)
* [zephyr-subsys-usb-hid-mouse](https://github.com/platformio/platform-ststm32/tree/master/examples/zephyr-subsys-usb-hid-mouse?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-serial](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-serial?utm_source=platformio.org&utm_medium=docs)
* [mbed-rtos-custom-target](https://github.com/platformio/platform-ststm32/tree/master/examples/mbed-rtos-custom-target?utm_source=platformio.org&utm_medium=docs)
* [stm32cube-hal-eeprom-emulation](https://github.com/platformio/platform-ststm32/tree/master/examples/stm32cube-hal-eeprom-emulation?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                                  | MCU            | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|----------------|-------------|---------|-------|
| [32F412GDISCOVERY](../boards/ststm32/disco_f412zg.md#board-ststm32-disco-f412zg)                                      | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [32F723EDISCOVERY](../boards/ststm32/disco_f723ie.md#board-ststm32-disco-f723ie)                                      | STM32F723IEK6  | 216MHz      | 512KB   | 192KB |
| [3D printer controller](../boards/ststm32/remram_v1.md#board-ststm32-remram-v1)                                       | STM32F765VIT6  | 216MHz      | 2MB     | 512KB |
| [3DP001V1 Evaluation board for 3D printer](../boards/ststm32/st3dp001_eval.md#board-ststm32-st3dp001-eval)            | STM32F401VET6  | 84MHz       | 512KB   | 96KB  |
| [96Boards B96B-F446VE](../boards/ststm32/b96b_f446ve.md#board-ststm32-b96b-f446ve)                                    | STM32F446VET6  | 168MHz      | 512KB   | 128KB |
| [Armstrap Eagle 1024](../boards/ststm32/armstrap_eagle1024.md#board-ststm32-armstrap-eagle1024)                       | STM32F417VGT6  | 168MHz      | 1MB     | 192KB |
| [Armstrap Eagle 2048](../boards/ststm32/armstrap_eagle2048.md#board-ststm32-armstrap-eagle2048)                       | STM32F427VIT6  | 168MHz      | 1.99MB  | 256KB |
| [Armstrap Eagle 512](../boards/ststm32/armstrap_eagle512.md#board-ststm32-armstrap-eagle512)                          | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Big Tree Tech EBB42 V1.1](../boards/ststm32/btt_ebb42_v1_1.md#board-ststm32-btt-ebb42-v1-1)                          | STM32G0B1RET6  | 64MHz       | 128KB   | 144KB |
| [L476DMW1K](../boards/ststm32/rhombio_l476dmw1k.md#board-ststm32-rhombio-l476dmw1k)                                   | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [Leafony Systems AP03](../boards/ststm32/leafony_ap03.md#board-ststm32-leafony-ap03)                                  | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [Mbed Connect Cloud](../boards/ststm32/mbed_connect_odin.md#board-ststm32-mbed-connect-odin)                          | STM32F439ZIY6  | 168MHz      | 2MB     | 256KB |
| [Microsoft Azure IoT Development Kit (MXChip AZ3166)](../boards/ststm32/mxchip_az3166.md#board-ststm32-mxchip-az3166) | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                       | STM32G070RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                       | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431KB](../boards/ststm32/nucleo_g431kb.md#board-ststm32-nucleo-g431kb)                                       | STM32G431KBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                       | STM32G431RBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                       | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [Nucleo G491RE](../boards/ststm32/nucleo_g491re.md#board-ststm32-nucleo-g491re)                                       | STM32G491RET6  | 170MHz      | 512KB   | 112KB |
| [P-Nucleo WB55RG](../boards/ststm32/nucleo_wb55rg_p.md#board-ststm32-nucleo-wb55rg-p)                                 | STM32WB55RG    | 64MHz       | 512KB   | 192KB |
| [RushUp Cloud-JAM](../boards/ststm32/cloud_jam.md#board-ststm32-cloud-jam)                                            | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [RushUp Cloud-JAM L4](../boards/ststm32/cloud_jam_l4.md#board-ststm32-cloud-jam-l4)                                   | STM32L476RGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32F3348DISCOVERY](../boards/ststm32/disco_f334c8.md#board-ststm32-disco-f334c8)                                   | STM32F334C8T6  | 72MHz       | 64KB    | 12KB  |
| [ST 32F401CDISCOVERY](../boards/ststm32/disco_f401vc.md#board-ststm32-disco-f401vc)                                   | STM32F401VCT6  | 84MHz       | 256KB   | 64KB  |
| [ST 32F411EDISCOVERY](../boards/ststm32/disco_f411ve.md#board-ststm32-disco-f411ve)                                   | STM32F411VET6  | 100MHz      | 512KB   | 128KB |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                                   | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                   | STM32F429ZIT6  | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                   | STM32F469NIH6  | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                   | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                   | STM32F769NIH6  | 216MHz      | 2MB     | 512KB |
| [ST 32L0538DISCOVERY](../boards/ststm32/disco_l053c8.md#board-ststm32-disco-l053c8)                                   | STM32L053C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32L100DISCOVERY](../boards/ststm32/disco_l100rc.md#board-ststm32-disco-l100rc)                                    | STM32L100RCT6  | 32MHz       | 256KB   | 16KB  |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                   | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                   | STM32L496AGI6  | 80MHz       | 1MB     | 320KB |
| [ST B-G431B-ESC1 Discovery](../boards/ststm32/disco_b_g431b_esc1.md#board-ststm32-disco-b-g431b-esc1)                 | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)         | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST B-U585I-IOT02A Discovery](../boards/ststm32/disco_b_u585i_iot02a.md#board-ststm32-disco-b-u585i-iot02a)           | STM32U585AII6Q | 160MHz      | 2MB     | 256KB |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                  | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                   | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST NUCLEO-G031K8](../boards/ststm32/nucleo_g031k8.md#board-ststm32-nucleo-g031k8)                                    | STM32G031K8    | 64MHz       | 64KB    | 8KB   |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                    | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                    | STM32C071RBT6  | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                    | STM32C092RCT6  | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                    | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                    | STM32F031K6T6  | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F042K6](../boards/ststm32/nucleo_f042k6.md#board-ststm32-nucleo-f042k6)                                    | STM32F042K6T6  | 48MHz       | 32KB    | 6KB   |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                    | STM32F070RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                                    | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                    | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                    | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                    | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                    | STM32F302R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                    | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                    | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F303ZE](../boards/ststm32/nucleo_f303ze.md#board-ststm32-nucleo-f303ze)                                    | STM32F303ZET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F334R8](../boards/ststm32/nucleo_f334r8.md#board-ststm32-nucleo-f334r8)                                    | STM32F334R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                    | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                    | STM32F410RBT6  | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                    | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                    | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                    | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                    | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                                    | STM32F439ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                    | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                    | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F722ZE](../boards/ststm32/nucleo_f722ze.md#board-ststm32-nucleo-f722ze)                                    | STM32F722ZET6  | 216MHz      | 512KB   | 256KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                    | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                    | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                    | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo G0B1RE](../boards/ststm32/nucleo_g0b1re.md#board-ststm32-nucleo-g0b1re)                                    | STM32G0B1RET6  | 64MHz       | 512KB   | 144KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                    | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                    | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H745ZI-Q](../boards/ststm32/nucleo_h745zi_q.md#board-ststm32-nucleo-h745zi-q)                              | STM32H745ZIT6  | 480MHz      | 1MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                    | STM32H753ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L010RB](../boards/ststm32/nucleo_l010rb.md#board-ststm32-nucleo-l010rb)                                    | STM32L010RBT6  | 32MHz       | 128KB   | 20KB  |
| [ST Nucleo L011K4](../boards/ststm32/nucleo_l011k4.md#board-ststm32-nucleo-l011k4)                                    | STM32L011K4T6  | 32MHz       | 16KB    | 2KB   |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                    | STM32L031K6T6  | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                    | STM32L053R8T6  | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                    | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                                    | STM32L152RET6  | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L412KB](../boards/ststm32/nucleo_l412kb.md#board-ststm32-nucleo-l412kb)                                    | STM32L412KBU6  | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                              | STM32L412RBT6P | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                    | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                              | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L452RE](../boards/ststm32/nucleo_l452re.md#board-ststm32-nucleo-l452re)                                    | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                    | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L486RG](../boards/ststm32/nucleo_l486rg.md#board-ststm32-nucleo-l486rg)                                    | STM32L486RGT6  | 80MHz       | 1MB     | 128KB |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                    | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                              | STM32L496ZGT6P | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                    | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                              | STM32L552ZET6  | 80MHz       | 512KB   | 192KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                              | STM32U575ZIT6Q | 160MHz      | 2MB     | 768KB |
| [ST Nucleo WL55JC](../boards/ststm32/nucleo_wl55jc.md#board-ststm32-nucleo-wl55jc)                                    | STM32WL55JC    | 48MHz       | 256KB   | 64KB  |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                        | STM32C011F6U6  | 48MHz       | 32KB    | 6KB   |
| [ST STM32C0316-DK Discovery Kit](../boards/ststm32/disco_c031c6.md#board-ststm32-disco-c031c6)                        | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST STM32F0308DISCOVERY](../boards/ststm32/disco_f030r8.md#board-ststm32-disco-f030r8)                                | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F0DISCOVERY](../boards/ststm32/disco_f051r8.md#board-ststm32-disco-f051r8)                                   | STM32F051R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                   | STM32F303VCT6  | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                   | STM32F407VGT6  | 168MHz      | 1MB     | 128KB |
| [ST STM32G071B Discovery](../boards/ststm32/disco_g071rb.md#board-ststm32-disco-g071rb)                               | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [ST STM32L073Z-EVAL](../boards/ststm32/eval_l073z.md#board-ststm32-eval-l073z)                                        | STM32L073VZT6  | 32MHz       | 192KB   | 20KB  |
| [ST STM32L4+ Discovery kit IoT node](../boards/ststm32/disco_l4s5i_iot01a.md#board-ststm32-disco-l4s5i-iot01a)        | STM32L4S5VIT6  | 80MHz       | 2MB     | 640KB |
| [ST STM32LDISCOVERY](../boards/ststm32/disco_l152rb.md#board-ststm32-disco-l152rb)                                    | STM32L152RBT6  | 32MHz       | 128KB   | 16KB  |
| [ST STM32VLDISCOVERY](../boards/ststm32/disco_f100rb.md#board-ststm32-disco-f100rb)                                   | STM32F100RBT6  | 24MHz       | 128KB   | 8KB   |
| [ST Sensor Node](../boards/ststm32/silica_sensor_node.md#board-ststm32-silica-sensor-node)                            | STM32L476JG    | 80MHz       | 1MB     | 128KB |
| [STM32F7508-DK](../boards/ststm32/disco_f750n8.md#board-ststm32-disco-f750n8)                                         | STM32F750N8H6  | 216MHz      | 64KB    | 340KB |
| [STM32H735G-DK Discovery kit](../boards/ststm32/disco_h735ig.md#board-ststm32-disco-h735ig)                           | STM32H735IGK6  | 550MHz      | 1MB     | 432KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                      | STM32H747XIH6  | 400MHz      | 2MB     | 512KB |
| [Seeed Arch Max](../boards/ststm32/seeedArchMax.md#board-ststm32-seeedarchmax)                                        | STM32F407VET6  | 168MHz      | 512KB   | 192KB |
| [Seeed Wio 3G](../boards/ststm32/wio_3g.md#board-ststm32-wio-3g)                                                      | STM32F439VI    | 180MHz      | 2MB     | 256KB |
| [sakura.io Evaluation Board](../boards/ststm32/sakuraio_evb_01.md#board-ststm32-sakuraio-evb-01)                      | STM32F411RET6  | 100MHz      | 1MB     | 128KB |
| [u-blox C030-R410M IoT](../boards/ststm32/ublox_c030_r410m.md#board-ststm32-ublox-c030-r410m)                         | STM32F437VG    | 180MHz      | 1MB     | 256KB |
| [u-blox ODIN-W2](../boards/ststm32/mtb_ublox_odin_w2.md#board-ststm32-mtb-ublox-odin-w2)                              | STM32F439ZIY6  | 168MHz      | 2MB     | 256KB |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                           | MCU            | Frequency   | Flash    | RAM      |
|--------------------------------------------------------------------------------------------------------------------------------|----------------|-------------|----------|----------|
| [1Bitsy](../boards/ststm32/1bitsy_stm32f415rgt.md#board-ststm32-1bitsy-stm32f415rgt)                                           | STM32F415RGT   | 168MHz      | 1MB      | 128KB    |
| [3D Printer Controller](../boards/ststm32/armed_v1.md#board-ststm32-armed-v1)                                                  | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [3D Printer control board](../boards/ststm32/rumba32_f446ve.md#board-ststm32-rumba32-f446ve)                                   | STM32F446RET6  | 180MHz      | 512KB    | 128KB    |
| [96Boards Argonkey (STEVAL-MKI187V1)](../boards/ststm32/b96b_argonkey.md#board-ststm32-b96b-argonkey)                          | STM32F412CG    | 100MHz      | 1MB      | 256KB    |
| [96Boards Neonkey](../boards/ststm32/b96b_aerocore2.md#board-ststm32-b96b-aerocore2)                                           | STM32F427VIT6  | 168MHz      | 1.99MB   | 256KB    |
| [96Boards Neonkey](../boards/ststm32/b96b_neonkey.md#board-ststm32-b96b-neonkey)                                               | STM32F411CE    | 100MHz      | 512KB    | 128KB    |
| [ACSIP S76S](../boards/ststm32/acsip_s76s.md#board-ststm32-acsip-s76s)                                                         | STM32L073RZ    | 32MHz       | 192KB    | 20KB     |
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405)                   | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [AfroFlight Rev5 (8MHz)](../boards/ststm32/afroflight_f103cb.md#board-ststm32-afroflight-f103cb)                               | STM32F103CBT6  | 72MHz       | 128KB    | 20KB     |
| [Arduino Giga R1 (M4 core)](../boards/ststm32/giga_r1_m4.md#board-ststm32-giga-r1-m4)                                          | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Giga R1 (M7 core)](../boards/ststm32/giga_r1_m7.md#board-ststm32-giga-r1-m7)                                          | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Nicla Vision](../boards/ststm32/nicla_vision.md#board-ststm32-nicla-vision)                                           | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Nicla Vision (M4 core)](../boards/ststm32/nicla_vision_m4.md#board-ststm32-nicla-vision-m4)                           | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Opta](../boards/ststm32/opta.md#board-ststm32-opta)                                                                   | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Opta (M4 core)](../boards/ststm32/opta_m4.md#board-ststm32-opta-m4)                                                   | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Portenta H7 (M4 core)](../boards/ststm32/portenta_h7_m4.md#board-ststm32-portenta-h7-m4)                              | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Portenta H7 (M7 core)](../boards/ststm32/portenta_h7_m7.md#board-ststm32-portenta-h7-m7)                              | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                              | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [Black STM32F407VG](../boards/ststm32/black_f407vg.md#board-ststm32-black-f407vg)                                              | STM32F407VGT6  | 168MHz      | 512KB    | 128KB    |
| [Black STM32F407ZE](../boards/ststm32/black_f407ze.md#board-ststm32-black-f407ze)                                              | STM32F407ZET6  | 168MHz      | 512KB    | 128KB    |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                              | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                                       | STM32F103C8T6  | 72MHz       | 64KB     | 20KB     |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128)                        | STM32F103C8T6  | 72MHz       | 128KB    | 20KB     |
| [BlackPill F303CC](../boards/ststm32/robotdyn_blackpill_f303cc.md#board-ststm32-robotdyn-blackpill-f303cc)                     | STM32F303CCT6  | 72MHz       | 256KB    | 40KB     |
| [Blue STM32F407VE Mini](../boards/ststm32/blue_f407ve_mini.md#board-ststm32-blue-f407ve-mini)                                  | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [BluePill F103C6](../boards/ststm32/bluepill_f103c6.md#board-ststm32-bluepill-f103c6)                                          | STM32F103C6T6  | 72MHz       | 32KB     | 10KB     |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                                          | STM32F103C8T6  | 72MHz       | 64KB     | 20KB     |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)                         | STM32F103C8T6  | 72MHz       | 128KB    | 20KB     |
| [Blues Cygnet](../boards/ststm32/blues_cygnet.md#board-ststm32-blues-cygnet)                                                   | STM32L433CCT6  | 80MHz       | 256KB    | 64KB     |
| [Blues Swan R5](../boards/ststm32/blues_swan_r5.md#board-ststm32-blues-swan-r5)                                                | STM32L4R5ZIY6  | 120MHz      | 2MB      | 640KB    |
| [BluesWireless Swan R5](../boards/ststm32/bw_swan_r5.md#board-ststm32-bw-swan-r5)                                              | STM32L4R5ZIY6  | 120MHz      | 2MB      | 640KB    |
| [Cicada-L082CZ](../boards/ststm32/cicada_l082cz.md#board-ststm32-cicada-l082cz)                                                | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Core board F401RCT6](../boards/ststm32/coreboard_f401rc.md#board-ststm32-coreboard-f401rc)                                    | STM32F401RCT6  | 84MHz       | 256KB    | 64KB     |
| [Cricket-L082CZ](../boards/ststm32/cricket_l082cz.md#board-ststm32-cricket-l082cz)                                             | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Demo F030F4](../boards/ststm32/demo_f030f4.md#board-ststm32-demo-f030f4)                                                      | STM32F030F4P6  | 48MHz       | 16KB     | 4KB      |
| [DevEBox H743VITX](../boards/ststm32/devebox_h743vitx.md#board-ststm32-devebox-h743vitx)                                       | STM32H743VIT6  | 480MHz      | 2MB      | 512KB    |
| [DevEBox H750VBTX](../boards/ststm32/devebox_h750vbtx.md#board-ststm32-devebox-h750vbtx)                                       | STM32H750VBT6  | 480MHz      | 512KB    | 128KB    |
| [Ebyte E77 Dev Board](../boards/ststm32/ebyte_e77_dev.md#board-ststm32-ebyte-e77-dev)                                          | STM32WLE5CC    | 48MHz       | 256KB    | 64KB     |
| [Econode-L082CZ](../boards/ststm32/econode_l082cz.md#board-ststm32-econode-l082cz)                                             | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Electrosmith Daisy](../boards/ststm32/electrosmith_daisy.md#board-ststm32-electrosmith-daisy)                                 | STM32H750IBK6  | 400MHz      | 128KB    | 512KB    |
| [Electrosmith Daisy Patch SM](../boards/ststm32/electrosmith_daisy_patch_sm.md#board-ststm32-electrosmith-daisy-patch-sm)      | STM32H750IBK6  | 400MHz      | 128KB    | 512KB    |
| [Electrosmith Daisy Petal SM](../boards/ststm32/electrosmith_daisy_petal_sm.md#board-ststm32-electrosmith-daisy-petal-sm)      | STM32H750IBK6  | 400MHz      | 128KB    | 512KB    |
| [Elektor LoRa Node Core F072C8 (128 kB)](../boards/ststm32/elektor_f072cb.md#board-ststm32-elektor-f072cb)                     | STM32F072C8T6  | 48MHz       | 128KB    | 16KB     |
| [Elektor LoRa Node Core F072C8 (64 kB)](../boards/ststm32/elektor_f072c8.md#board-ststm32-elektor-f072c8)                      | STM32F072C8T6  | 48MHz       | 64KB     | 16KB     |
| [Espotel LoRa Module](../boards/ststm32/elmo_f411re.md#board-ststm32-elmo-f411re)                                              | STM32F411RET6  | 100MHz      | 512KB    | 128KB    |
| [F407VG](../boards/ststm32/diymore_f407vgt.md#board-ststm32-diymore-f407vgt)                                                   | STM32F407VGT6  | 168MHz      | 1MB      | 128KB    |
| [FK407M1](../boards/ststm32/fk407m1.md#board-ststm32-fk407m1)                                                                  | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [FYSETC S6](../boards/ststm32/fysetc_s6.md#board-ststm32-fysetc-s6)                                                            | STM32F446VET6  | 168MHz      | 512KB    | 128KB    |
| [Gnat-L082CZ](../boards/ststm32/gnat_l082cz.md#board-ststm32-gnat-l082cz)                                                      | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Grasshopper-L082CZ](../boards/ststm32/grasshopper_l082cz.md#board-ststm32-grasshopper-l082cz)                                 | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [LilyGo T3-STM32](../boards/ststm32/lilygo_t3_stm32_v1.md#board-ststm32-lilygo-t3-stm32-v1)                                    | STM32WLE5CCU7  | 48MHz       | 256KB    | 64KB     |
| [M200 V2](../boards/ststm32/malyanm200_f070cb.md#board-ststm32-malyanm200-f070cb)                                              | STM32F070CBT6  | 48MHz       | 120KB    | 14.81KB  |
| [M300](../boards/ststm32/malyanm300_f070cb.md#board-ststm32-malyanm300-f070cb)                                                 | STM32F070CBT6  | 48MHz       | 120KB    | 14.81KB  |
| [MKR Sharky](../boards/ststm32/mkr_sharky.md#board-ststm32-mkr-sharky)                                                         | STM32WB55CG    | 64MHz       | 512KB    | 192KB    |
| [MTS Dragonfly](../boards/ststm32/mts_dragonfly_f411re.md#board-ststm32-mts-dragonfly-f411re)                                  | STM32F411RET6  | 100MHz      | 512KB    | 128KB    |
| [Malyan M200 V1](../boards/ststm32/malyanm200_f103cb.md#board-ststm32-malyanm200-f103cb)                                       | STM32F103CBT6  | 72MHz       | 120KB    | 20KB     |
| [Maple](../boards/ststm32/maple.md#board-ststm32-maple)                                                                        | STM32F103RBT6  | 72MHz       | 108KB    | 17KB     |
| [Maple (RET6)](../boards/ststm32/maple_ret6.md#board-ststm32-maple-ret6)                                                       | STM32F103RET6  | 72MHz       | 256KB    | 48KB     |
| [Maple Mini Bootloader 2.0](../boards/ststm32/maple_mini_b20.md#board-ststm32-maple-mini-b20)                                  | STM32F103CBT6  | 72MHz       | 120KB    | 20KB     |
| [Maple Mini Original](../boards/ststm32/maple_mini_origin.md#board-ststm32-maple-mini-origin)                                  | STM32F103CBT6  | 72MHz       | 108KB    | 20KB     |
| [Microduino Core STM32 to Flash](../boards/ststm32/microduino32_flash.md#board-ststm32-microduino32-flash)                     | STM32F103CBT6  | 72MHz       | 105.47KB | 20KB     |
| [MultiTech mDot](../boards/ststm32/mts_mdot_f405rg.md#board-ststm32-mts-mdot-f405rg)                                           | STM32F411RET6  | 100MHz      | 512KB    | 128KB    |
| [MultiTech mDot F411](../boards/ststm32/mts_mdot_f411re.md#board-ststm32-mts-mdot-f411re)                                      | STM32F411RET6  | 100MHz      | 512KB    | 128KB    |
| [MultiTech xDot](../boards/ststm32/xdot_l151cc.md#board-ststm32-xdot-l151cc)                                                   | STM32L151CCU6  | 32MHz       | 256KB    | 32KB     |
| [N2+](../boards/ststm32/netduino2plus.md#board-ststm32-netduino2plus)                                                          | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [NAMote72](../boards/ststm32/mote_l152rc.md#board-ststm32-mote-l152rc)                                                         | STM32L152RC    | 32MHz       | 256KB    | 32KB     |
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                                                      | STM32F103RBT6  | 72MHz       | 128KB    | 20KB     |
| [Olimex OLIMEXINO-STM32F3](../boards/ststm32/olimexino_stm32f3.md#board-ststm32-olimexino-stm32f3)                             | STM32F303RCT6  | 72MHz       | 256KB    | 40KB     |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                                                | STM32F103RBT6  | 72MHz       | 128KB    | 20KB     |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                                                | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [PYBSTICK26 Duino](../boards/ststm32/pybstick26_duino.md#board-ststm32-pybstick26-duino)                                       | STM32F072RB    | 48MHz       | 128KB    | 16KB     |
| [PYBStick 26 Pro](../boards/ststm32/pybstick26_pro.md#board-ststm32-pybstick26-pro)                                            | STM32F412RE    | 100MHz      | 512KB    | 256KB    |
| [PYBStick Lite 26](../boards/ststm32/pybstick26_lite.md#board-ststm32-pybstick26-lite)                                         | STM32F401CEU6  | 84MHz       | 512KB    | 96KB     |
| [PYBStick Standard 26](../boards/ststm32/pybstick26_std.md#board-ststm32-pybstick26-std)                                       | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [Piconomix PX-HER0](../boards/ststm32/piconomix_px_her0.md#board-ststm32-piconomix-px-her0)                                    | STM32L072RB    | 32MHz       | 128KB    | 20KB     |
| [PrntrBoard V2](../boards/ststm32/prntr_v2.md#board-ststm32-prntr-v2)                                                          | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker.md#board-ststm32-rak811-tracker)                                        | STM32L151RBT6  | 32MHz       | 128KB    | 16KB     |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker_32.md#board-ststm32-rak811-tracker-32)                                  | STM32L151RBT6  | 32MHz       | 128KB    | 32KB     |
| [RHF76 052](../boards/ststm32/rhf76_052.md#board-ststm32-rhf76-052)                                                            | STM32L051C8T6  | 32MHz       | 64KB     | 8KB      |
| [RYMCU Nebula Pi F103VE (64k RAM. 512k Flash)](../boards/ststm32/rymcu_nebulapi_f103ve.md#board-ststm32-rymcu-nebulapi-f103ve) | STM32F103VET6  | 72MHz       | 512KB    | 64KB     |
| [RYMCU STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/rymcu_f407ve.md#board-ststm32-rymcu-f407ve)                       | STM32F407VET6  | 168MHz      | 502.23KB | 128KB    |
| [ST Nucleo H563ZI](../boards/ststm32/nucleo_h563zi.md#board-ststm32-nucleo-h563zi)                                             | STM32H563ZIT6U | 250MHz      | 2MB      | 640KB    |
| [ST STM32G0316-DISCO](../boards/ststm32/disco_g031j6.md#board-ststm32-disco-g031j6)                                            | STM32G031J6    | 64MHz       | 32KB     | 8KB      |
| [STEVAL-FCU001V1 Flight controller unit evaluation board](../boards/ststm32/steval_fcu001v1.md#board-ststm32-steval-fcu001v1)  | STM32F401CCU6  | 84MHz       | 256KB    | 64KB     |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                                                       | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                                                       | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [STM3210C-EVAL](../boards/ststm32/eval_f107vc.md#board-ststm32-eval-f107vc)                                                    | STM32F107VCT6  | 72MHz       | 256KB    | 64KB     |
| [STM32373C-EVAL](../boards/ststm32/eval_f373vc.md#board-ststm32-eval-f373vc)                                                   | STM32F373VCT6  | 72MHz       | 256KB    | 32KB     |
| [STM32F072-EVAL](../boards/ststm32/eval_f072vb.md#board-ststm32-eval-f072vb)                                                   | STM32F072VBT6  | 48MHz       | 128KB    | 16KB     |
| [STM32F103C4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103C4.md#board-ststm32-genericstm32f103c4)                    | STM32F103C4T6  | 72MHz       | 16KB     | 6KB      |
| [STM32F103C6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103C6.md#board-ststm32-genericstm32f103c6)                   | STM32F103C6T6  | 72MHz       | 32KB     | 10KB     |
| [STM32F103C8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103C8.md#board-ststm32-genericstm32f103c8)                   | STM32F103C8T6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103CB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103CB.md#board-ststm32-genericstm32f103cb)                  | STM32F103CBT6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103R4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103R4.md#board-ststm32-genericstm32f103r4)                    | STM32F103R4T6  | 72MHz       | 16KB     | 6KB      |
| [STM32F103R6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103R6.md#board-ststm32-genericstm32f103r6)                   | STM32F103R6T6  | 72MHz       | 32KB     | 10KB     |
| [STM32F103R8 (20k RAM. 64 Flash)](../boards/ststm32/genericSTM32F103R8.md#board-ststm32-genericstm32f103r8)                    | STM32F103R8T6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb)                  | STM32F103RBT6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103RC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103RC.md#board-ststm32-genericstm32f103rc)                  | STM32F103RCT6  | 72MHz       | 256KB    | 48KB     |
| [STM32F103RD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103RD.md#board-ststm32-genericstm32f103rd)                  | STM32F103RDT6  | 72MHz       | 384KB    | 64KB     |
| [STM32F103RE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103RE.md#board-ststm32-genericstm32f103re)                  | STM32F103RET6  | 72MHz       | 512KB    | 64KB     |
| [STM32F103RF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103RF.md#board-ststm32-genericstm32f103rf)                  | STM32F103RFT6  | 72MHz       | 768KB    | 96KB     |
| [STM32F103RG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103RG.md#board-ststm32-genericstm32f103rg)                 | STM32F103RGT6  | 72MHz       | 1MB      | 96KB     |
| [STM32F103T4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103T4.md#board-ststm32-genericstm32f103t4)                    | STM32F103T4U6  | 72MHz       | 16KB     | 6KB      |
| [STM32F103T6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103T6.md#board-ststm32-genericstm32f103t6)                   | STM32F103T6U6  | 72MHz       | 32KB     | 10KB     |
| [STM32F103T8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103T8.md#board-ststm32-genericstm32f103t8)                   | STM32F103T8U6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103TB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103TB.md#board-ststm32-genericstm32f103tb)                  | STM32F103TBU6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103V8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103V8.md#board-ststm32-genericstm32f103v8)                   | STM32F103V8T6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103VB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103VB.md#board-ststm32-genericstm32f103vb)                  | STM32F103VBT6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103VC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103VC.md#board-ststm32-genericstm32f103vc)                  | STM32F103VCT6  | 72MHz       | 256KB    | 48KB     |
| [STM32F103VD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103VD.md#board-ststm32-genericstm32f103vd)                  | STM32F103VDT6  | 72MHz       | 384KB    | 64KB     |
| [STM32F103VE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103VE.md#board-ststm32-genericstm32f103ve)                  | STM32F103VET6  | 72MHz       | 512KB    | 64KB     |
| [STM32F103VF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103VF.md#board-ststm32-genericstm32f103vf)                  | STM32F103VFT6  | 72MHz       | 768KB    | 96KB     |
| [STM32F103VG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103VG.md#board-ststm32-genericstm32f103vg)                 | STM32F103VGT6  | 72MHz       | 1MB      | 96KB     |
| [STM32F103ZC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103ZC.md#board-ststm32-genericstm32f103zc)                  | STM32F103ZCT6  | 72MHz       | 256KB    | 48KB     |
| [STM32F103ZD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103ZD.md#board-ststm32-genericstm32f103zd)                  | STM32F103ZDT6  | 72MHz       | 384KB    | 64KB     |
| [STM32F103ZE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103ZE.md#board-ststm32-genericstm32f103ze)                  | STM32F103ZET6  | 72MHz       | 512KB    | 64KB     |
| [STM32F103ZF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103ZF.md#board-ststm32-genericstm32f103zf)                  | STM32F103ZFT6  | 72MHz       | 768KB    | 96KB     |
| [STM32F103ZG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103ZG.md#board-ststm32-genericstm32f103zg)                 | STM32F103ZGT6  | 72MHz       | 1MB      | 96KB     |
| [STM32F303CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F303CB.md#board-ststm32-genericstm32f303cb)                  | STM32F303CBT6  | 72MHz       | 128KB    | 32KB     |
| [STM32F373RC (32k RAM. 256k Flash)](../boards/ststm32/genericSTM32F373RC.md#board-ststm32-genericstm32f373rc)                  | STM32F373RCT6  | 72MHz       | 256KB    | 32KB     |
| [STM32F401CB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401CB.md#board-ststm32-genericstm32f401cb)                  | STM32F401CBU6  | 84MHz       | 128KB    | 64KB     |
| [STM32F401CC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401CC.md#board-ststm32-genericstm32f401cc)                  | STM32F401CCU6  | 84MHz       | 256KB    | 64KB     |
| [STM32F401CD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401CD.md#board-ststm32-genericstm32f401cd)                  | STM32F401CDU6  | 84MHz       | 384KB    | 96KB     |
| [STM32F401CE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401CE.md#board-ststm32-genericstm32f401ce)                  | STM32F401CEU6  | 84MHz       | 512KB    | 96KB     |
| [STM32F401RB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401RB.md#board-ststm32-genericstm32f401rb)                  | STM32F401RBT6  | 84MHz       | 128KB    | 64KB     |
| [STM32F401RC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401RC.md#board-ststm32-genericstm32f401rc)                  | STM32F401RCT6  | 84MHz       | 256KB    | 64KB     |
| [STM32F401RD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401RD.md#board-ststm32-genericstm32f401rd)                  | STM32F401RDT6  | 84MHz       | 384KB    | 96KB     |
| [STM32F401RE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401RE.md#board-ststm32-genericstm32f401re)                  | STM32F401RET6  | 84MHz       | 512KB    | 96KB     |
| [STM32F405RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F405RG.md#board-ststm32-genericstm32f405rg)                | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F407IG (192k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407IGT6.md#board-ststm32-genericstm32f407igt6)            | STM32F407IGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/genericSTM32F407VET6.md#board-ststm32-genericstm32f407vet6)             | STM32F407VET6  | 168MHz      | 502.23KB | 128KB    |
| [STM32F407VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407VGT6.md#board-ststm32-genericstm32f407vgt6)            | STM32F407VGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F410C8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410C8.md#board-ststm32-genericstm32f410c8)                   | STM32F410C8T6  | 100MHz      | 64KB     | 32KB     |
| [STM32F410CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410CB.md#board-ststm32-genericstm32f410cb)                  | STM32F410CBT6  | 100MHz      | 128KB    | 32KB     |
| [STM32F410R8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410R8.md#board-ststm32-genericstm32f410r8)                   | STM32F410R8T6  | 100MHz      | 64KB     | 32KB     |
| [STM32F410RB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410RB.md#board-ststm32-genericstm32f410rb)                  | STM32F410RBT6  | 100MHz      | 128KB    | 32KB     |
| [STM32F411CC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411CC.md#board-ststm32-genericstm32f411cc)                 | STM32F411CCU6  | 100MHz      | 256KB    | 128KB    |
| [STM32F411CE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411CE.md#board-ststm32-genericstm32f411ce)                 | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [STM32F411RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411RC.md#board-ststm32-genericstm32f411rc)                 | STM32F411RCT6  | 100MHz      | 256KB    | 128KB    |
| [STM32F411RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411RE.md#board-ststm32-genericstm32f411re)                 | STM32F411RET6  | 100MHz      | 512KB    | 128KB    |
| [STM32F412CE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412CE.md#board-ststm32-genericstm32f412ce)                 | STM32F412CEU6  | 100MHz      | 512KB    | 256KB    |
| [STM32F412CG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412CG.md#board-ststm32-genericstm32f412cg)                | STM32F412CGU6  | 100MHz      | 1MB      | 256KB    |
| [STM32F412RE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412RE.md#board-ststm32-genericstm32f412re)                 | STM32F412RET6  | 100MHz      | 512KB    | 256KB    |
| [STM32F412RG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412RG.md#board-ststm32-genericstm32f412rg)                | STM32F412RGT6  | 100MHz      | 1MB      | 256KB    |
| [STM32F413CG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413CG.md#board-ststm32-genericstm32f413cg)                | STM32F413CGU6  | 100MHz      | 1MB      | 320KB    |
| [STM32F413CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413CH.md#board-ststm32-genericstm32f413ch)                | STM32F413CHU6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F413RG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413RG.md#board-ststm32-genericstm32f413rg)                | STM32F413RGT6  | 100MHz      | 1MB      | 320KB    |
| [STM32F413RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413RH.md#board-ststm32-genericstm32f413rh)                | STM32F413RHT6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F415RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F415RG.md#board-ststm32-genericstm32f415rg)                | STM32F415RGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F417VE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F417VE.md#board-ststm32-genericstm32f417ve)                 | STM32F417VET6  | 168MHz      | 512KB    | 128KB    |
| [STM32F417VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F417VG.md#board-ststm32-genericstm32f417vg)                | STM32F417VGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F423CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423CH.md#board-ststm32-genericstm32f423ch)                | STM32F423CHU6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F423RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423RH.md#board-ststm32-genericstm32f423rh)                | STM32F423RHT6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F446RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F446RC.md#board-ststm32-genericstm32f446rc)                 | STM32F446RCT6  | 180MHz      | 256KB    | 128KB    |
| [STM32F446RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F446RE.md#board-ststm32-genericstm32f446re)                 | STM32F446RET6  | 180MHz      | 512KB    | 128KB    |
| [STM32F4Stamp F405](../boards/ststm32/stm32f4stamp.md#board-ststm32-stm32f4stamp)                                              | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32G431CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32G431CB.md#board-ststm32-genericstm32g431cb)                  | STM32G431CBU6  | 170MHz      | 128KB    | 32KB     |
| [STM32H750VBT6 (1024k RAM. 128k Flash)](../boards/ststm32/genericSTM32H750VB.md#board-ststm32-genericstm32h750vb)              | STM32H750VBT6  | 480MHz      | 128KB    | 512KB    |
| [STorM32 BGC v1.31 RC](../boards/ststm32/storm32_v1_31_rc.md#board-ststm32-storm32-v1-31-rc)                                   | STM32F103RCT6  | 72MHz       | 256KB    | 48KB     |
| [SeeedStudio LoRa E5 Dev Board](../boards/ststm32/lora_e5_dev_board.md#board-ststm32-lora-e5-dev-board)                        | STM32WLE5JC    | 48MHz       | 256KB    | 64KB     |
| [SeeedStudio LoRa-E5 mini](../boards/ststm32/lora_e5_mini.md#board-ststm32-lora-e5-mini)                                       | STM32WLE5JC    | 48MHz       | 256KB    | 64KB     |
| [SensorTile.box](../boards/ststm32/steval_mksboxv1.md#board-ststm32-steval-mksboxv1)                                           | STM32L4R9ZI    | 120MHz      | 2MB      | 640KB    |
| [Sigma IC AGAFIA SG0](../boards/ststm32/agafia_sg0.md#board-ststm32-agafia-sg0)                                                | STM32G071RBT6  | 64MHz       | 128KB    | 36KB     |
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405)                | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [Sparky V1 F303](../boards/ststm32/sparky_v1.md#board-ststm32-sparky-v1)                                                       | STM32F303CCT6  | 72MHz       | 256KB    | 40KB     |
| [ThunderPack v1.0](../boards/ststm32/thunder_pack.md#board-ststm32-thunder-pack)                                               | STM32L072KZ    | 32MHz       | 192KB    | 20KB     |
| [ThunderPack v1.1+](../boards/ststm32/thunder_pack_f411.md#board-ststm32-thunder-pack-f411)                                    | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [Tiny STM103T](../boards/ststm32/hy_tinystm103tb.md#board-ststm32-hy-tinystm103tb)                                             | STM32F103TBU6  | 72MHz       | 128KB    | 20KB     |
| [VAkE v1.0](../boards/ststm32/vake_v1.md#board-ststm32-vake-v1)                                                                | STM32F446RET6  | 180MHz      | 512KB    | 128KB    |
| [VCCGND F103ZET6 Mini](../boards/ststm32/vccgnd_f103zet6.md#board-ststm32-vccgnd-f103zet6)                                     | STM32F103ZET6  | 72MHz       | 512KB    | 64KB     |
| [VCCGND F407ZGT6 Mini](../boards/ststm32/vccgnd_f407zg_mini.md#board-ststm32-vccgnd-f407zg-mini)                               | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [WE Oceanus-I EV](../boards/ststm32/we_oceanus1_ev.md#board-ststm32-we-oceanus1-ev)                                            | STM32WLE5CCU6  | 48MHz       | 256KB    | 64KB     |
| [WE Oceanus-I Module](../boards/ststm32/we_oceanus1.md#board-ststm32-we-oceanus1)                                              | STM32WLE5CCU6  | 48MHz       | 256KB    | 64KB     |
| [Waveshare Open103Z](../boards/ststm32/waveshare_open103z.md#board-ststm32-waveshare-open103z)                                 | STM32F103ZET6  | 72MHz       | 512KB    | 64KB     |
| [WeAct Studio BlackPill V2.0 (STM32F401CC)](../boards/ststm32/blackpill_f401cc.md#board-ststm32-blackpill-f401cc)              | STM32F401CCU6  | 84MHz       | 256KB    | 64KB     |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce)              | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce)              | STM32F401CEU6  | 84MHz       | 512KB    | 96KB     |
| [WeAct Studio MiniSTM32H743VITX](../boards/ststm32/weact_mini_h743vitx.md#board-ststm32-weact-mini-h743vitx)                   | STM32H743VIT6  | 480MHz      | 2MB      | 512KB    |
| [WeAct Studio MiniSTM32H750VBTX](../boards/ststm32/weact_mini_h750vbtx.md#board-ststm32-weact-mini-h750vbtx)                   | STM32H750VBT6  | 480MHz      | 512KB    | 128KB    |
| [WeAct Studio STM32G474 CoreBoard](../boards/ststm32/weact_g474ceu6.md#board-ststm32-weact-g474ceu6)                           | STM32G474CEU6  | 170MHz      | 512KB    | 128KB    |
| [Wraith V1 ESC](../boards/ststm32/wraith32_v1.md#board-ststm32-wraith32-v1)                                                    | STM32F051K6    | 48MHz       | 32KB     | 7.75KB   |
| [u-blox C030-N211 IoT Starter Kit](../boards/ststm32/ublox_c030_n211.md#board-ststm32-ublox-c030-n211)                         | STM32F437VG    | 180MHz      | 1MB      | 256KB    |
| [u-blox C030-U201 IoT Starter Kit](../boards/ststm32/ublox_c030_u201.md#board-ststm32-ublox-c030-u201)                         | STM32F437VG    | 180MHz      | 1MB      | 256KB    |
| [u-blox EVK-ODIN-W2](../boards/ststm32/ublox_evk_odin_w2.md#board-ststm32-ublox-evk-odin-w2)                                   | STM32F439ZIY6  | 168MHz      | 2MB      | 256KB    |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-ststm32/releases)
of ST STM32 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = ststm32
board = ...

; Specific version
[env:custom_stable]
platform = ststm32@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-ststm32.git
board = ...
```

## Packages

| Name                                                                                                              | Description                                                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [framework-arduino-mbed](https://registry.platformio.org/tools/platformio/framework-arduino-mbed)                 | Arduino framework supporting mbed-enabled boards                                                                                                                               |
| [framework-arduinostm32mxchip](https://registry.platformio.org/tools/platformio/framework-arduinostm32mxchip)     | Arduino Wiring-based Framework for the Azure MXChip IoT DevKit                                                                                                                 |
| [framework-arduinoststm32](https://registry.platformio.org/tools/platformio/framework-arduinoststm32)             | Arduino Wiring-based Framework for ST STM32 microcontrollers                                                                                                                   |
| [framework-arduinoststm32-maple](https://registry.platformio.org/tools/platformio/framework-arduinoststm32-maple) | Arduino Wiring-based Framework for ST STM32 microcontrollers (Maple Core)                                                                                                      |
| [framework-arduinoststm32l0](https://registry.platformio.org/tools/platformio/framework-arduinoststm32l0)         | Arduino Wiring-based Framework for ST STM32 microcontrollers (ST STM32L0 Core)                                                                                                 |
| [framework-cmsis](https://registry.platformio.org/tools/platformio/framework-cmsis)                               | Vendor-independent hardware abstraction layer for the Cortex-M processor series                                                                                                |
| [framework-cmsis-dsp](https://registry.platformio.org/tools/platformio/framework-cmsis-dsp)                       | CMSIS-DSP is an optimized compute library for embedded systems                                                                                                                 |
| [framework-cmsis-stm32f0](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32f0)               | CMSIS component for the STMicroelectronics STM32F0 series                                                                                                                      |
| [framework-cmsis-stm32f1](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32f1)               | CMSIS component for the STMicroelectronics STM32F1 series                                                                                                                      |
| [framework-cmsis-stm32f2](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32f2)               | CMSIS component for the STMicroelectronics STM32F2 series                                                                                                                      |
| [framework-cmsis-stm32f3](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32f3)               | CMSIS component for the STMicroelectronics STM32F3 series                                                                                                                      |
| [framework-cmsis-stm32f4](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32f4)               | CMSIS component for the STMicroelectronics STM32F4 series                                                                                                                      |
| [framework-cmsis-stm32f7](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32f7)               | CMSIS component for the STMicroelectronics STM32F7 series                                                                                                                      |
| [framework-cmsis-stm32g0](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32g0)               | CMSIS component for the STMicroelectronics STM32G0 series                                                                                                                      |
| [framework-cmsis-stm32g4](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32g4)               | CMSIS component for the STMicroelectronics STM32G4 series                                                                                                                      |
| [framework-cmsis-stm32h7](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32h7)               | CMSIS component for the STMicroelectronics STM32H7 series                                                                                                                      |
| [framework-cmsis-stm32l0](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32l0)               | CMSIS component for the STMicroelectronics STM32L0 series                                                                                                                      |
| [framework-cmsis-stm32l1](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32l1)               | CMSIS component for the STMicroelectronics STM32L1 series                                                                                                                      |
| [framework-cmsis-stm32l4](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32l4)               | CMSIS component for the STMicroelectronics STM32L4 series                                                                                                                      |
| [framework-cmsis-stm32l5](https://registry.platformio.org/tools/platformio/framework-cmsis-stm32l5)               | CMSIS component for the STMicroelectronics STM32L5 series                                                                                                                      |
| [framework-libopencm3](https://registry.platformio.org/tools/platformio/framework-libopencm3)                     | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers.                                                               |
| [framework-mbed](https://registry.platformio.org/tools/platformio/framework-mbed)                                 | Arm Mbed OS is a platform operating system designed for the internet of things                                                                                                 |
| [framework-spl](https://registry.platformio.org/tools/platformio/framework-spl)                                   | Standard Peripheral Library for ST STM32 microcontrollers                                                                                                                      |
| [framework-stm32cubec0](https://registry.platformio.org/tools/platformio/framework-stm32cubec0)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeC0 MCU Firmware Package) |
| [framework-stm32cubef0](https://registry.platformio.org/tools/platformio/framework-stm32cubef0)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeF0 MCU Firmware Package) |
| [framework-stm32cubef1](https://registry.platformio.org/tools/platformio/framework-stm32cubef1)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeF1 MCU Firmware Package) |
| [framework-stm32cubef2](https://registry.platformio.org/tools/platformio/framework-stm32cubef2)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeF2 MCU Firmware Package) |
| [framework-stm32cubef3](https://registry.platformio.org/tools/platformio/framework-stm32cubef3)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeF3 MCU Firmware Package) |
| [framework-stm32cubef4](https://registry.platformio.org/tools/platformio/framework-stm32cubef4)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeF4 MCU Firmware Package) |
| [framework-stm32cubef7](https://registry.platformio.org/tools/platformio/framework-stm32cubef7)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeF7 MCU Firmware Package) |
| [framework-stm32cubeg0](https://registry.platformio.org/tools/platformio/framework-stm32cubeg0)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeG0 MCU Firmware Package) |
| [framework-stm32cubeg4](https://registry.platformio.org/tools/platformio/framework-stm32cubeg4)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeG4 MCU Firmware Package) |
| [framework-stm32cubeh7](https://registry.platformio.org/tools/platformio/framework-stm32cubeh7)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeH7 MCU Firmware Package) |
| [framework-stm32cubel0](https://registry.platformio.org/tools/platformio/framework-stm32cubel0)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeL0 MCU Firmware Package) |
| [framework-stm32cubel1](https://registry.platformio.org/tools/platformio/framework-stm32cubel1)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeL1 MCU Firmware Package) |
| [framework-stm32cubel4](https://registry.platformio.org/tools/platformio/framework-stm32cubel4)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeL4 MCU Firmware Package) |
| [framework-stm32cubel5](https://registry.platformio.org/tools/platformio/framework-stm32cubel5)                   | STM32Cube is a set of tools and embedded software bricks available free of charge to enable fast and easy development on the STM32 platform (STM32CubeL5 MCU Firmware Package) |
| [framework-zephyr](https://registry.platformio.org/tools/platformio/framework-zephyr)                             | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                               |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                                         | CMake is an open-source, cross-platform family of tools designed to build, test and package software                                                                           |
| [tool-dfuutil](https://registry.platformio.org/tools/platformio/tool-dfuutil)                                     | Device Firmware Upgrade Utilities                                                                                                                                              |
| [tool-dfuutil-arduino](https://registry.platformio.org/tools/platformio/tool-dfuutil-arduino)                     | Device Firmware Upgrade Utilities                                                                                                                                              |
| [tool-dtc](https://registry.platformio.org/tools/platformio/tool-dtc)                                             | Device tree compiler                                                                                                                                                           |
| [tool-gperf](https://registry.platformio.org/tools/platformio/tool-gperf)                                         | GNU gperf is a perfect hash function generator                                                                                                                                 |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                                         | Software and Documentation Pack for SEGGER J-Link debug probes                                                                                                                 |
| [tool-ldscripts-ststm32](https://registry.platformio.org/tools/platformio/tool-ldscripts-ststm32)                 | Linker scripts pack for STMicroelectronics STM32 platform                                                                                                                      |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                                         | Ninja is a small build system with a focus on speed                                                                                                                            |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                                     | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing                                                                        |
| [tool-stm32duino](https://registry.platformio.org/tools/platformio/tool-stm32duino)                               | STM32Duino Tools                                                                                                                                                               |
| [tool-stm32flash](https://registry.platformio.org/tools/platformio/tool-stm32flash)                               | Open source cross platform flash program for the STM32 ARM microcontrollers using the built-in ST serial bootloader over UART or I2C                                           |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi)             | GNU toolchain for Arm Cortex-M and Cortex-R processors                                                                                                                         |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                              | Description                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../frameworks/arduino.md#framework-arduino)             | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences.                                                                            |
| [CMSIS](../frameworks/cmsis.md#framework-cmsis)                   | Vendor-independent hardware abstraction layer for the Cortex-M processor series                                                                                                                                                                                                                             |
| [LibOpenCM3](../frameworks/libopencm3.md#framework-libopencm3)    | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers.                                                                                                                                                                                            |
| [Mbed](../frameworks/mbed.md#framework-mbed)                      | Arm Mbed OS is a platform operating system designed for the internet of things                                                                                                                                                                                                                              |
| [Standard Peripheral Library](../frameworks/spl.md#framework-spl) | Standard Peripheral Library for ST STM32 microcontrollers                                                                                                                                                                                                                                                   |
| [STM32Cube](../frameworks/stm32cube.md#framework-stm32cube)       | STM32Cube embedded software libraries, including: The HAL hardware abstraction layer, enabling portability between different STM32 devices via standardized API calls; The Low-Layer (LL) APIs, a light-weight, optimized, expert oriented set of APIs designed for both performance and runtime efficiency |
| [Zephyr](../frameworks/zephyr.md#framework-zephyr)                | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                                                                                            |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### 1BitSquared

| Name                                                                                 | Debug    | MCU          | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [1Bitsy](../boards/ststm32/1bitsy_stm32f415rgt.md#board-ststm32-1bitsy-stm32f415rgt) | External | STM32F415RGT | 168MHz      | 1MB     | 128KB |

### 96Boards

| Name                                                                                                  | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [96Boards Argonkey (STEVAL-MKI187V1)](../boards/ststm32/b96b_argonkey.md#board-ststm32-b96b-argonkey) | External | STM32F412CG   | 100MHz      | 1MB     | 256KB |
| [96Boards B96B-F446VE](../boards/ststm32/b96b_f446ve.md#board-ststm32-b96b-f446ve)                    | On-board | STM32F446VET6 | 168MHz      | 512KB   | 128KB |
| [96Boards Neonkey](../boards/ststm32/b96b_aerocore2.md#board-ststm32-b96b-aerocore2)                  | External | STM32F427VIT6 | 168MHz      | 1.99MB  | 256KB |
| [96Boards Neonkey](../boards/ststm32/b96b_neonkey.md#board-ststm32-b96b-neonkey)                      | External | STM32F411CE   | 100MHz      | 512KB   | 128KB |

### ACSIP

| Name                                                                   | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [ACSIP S76S](../boards/ststm32/acsip_s76s.md#board-ststm32-acsip-s76s) | External | STM32L073RZ | 32MHz       | 192KB   | 20KB  |

### Adafruit

| Name                                                                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### AfroFlight

| Name                                                                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [AfroFlight Rev5 (8MHz)](../boards/ststm32/afroflight_f103cb.md#board-ststm32-afroflight-f103cb) | External | STM32F103CBT6 | 72MHz       | 128KB   | 20KB  |

### Airbot

| Name                                                                        | Debug    | MCU         | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------|----------|-------------|-------------|---------|--------|
| [Wraith V1 ESC](../boards/ststm32/wraith32_v1.md#board-ststm32-wraith32-v1) | External | STM32F051K6 | 48MHz       | 32KB    | 7.75KB |

### Arduino

| Name                                                                                                 | Debug    | MCU           | Frequency   | Flash   | RAM      |
|------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|----------|
| [Arduino Giga R1 (M4 core)](../boards/ststm32/giga_r1_m4.md#board-ststm32-giga-r1-m4)                | External | STM32H747XIH6 | 480MHz      | 1MB     | 287.35KB |
| [Arduino Giga R1 (M7 core)](../boards/ststm32/giga_r1_m7.md#board-ststm32-giga-r1-m7)                | External | STM32H747XIH6 | 480MHz      | 768KB   | 511.35KB |
| [Arduino Nicla Vision](../boards/ststm32/nicla_vision.md#board-ststm32-nicla-vision)                 | External | STM32H747XIH6 | 480MHz      | 768KB   | 511.35KB |
| [Arduino Nicla Vision (M4 core)](../boards/ststm32/nicla_vision_m4.md#board-ststm32-nicla-vision-m4) | External | STM32H747XIH6 | 480MHz      | 1MB     | 287.35KB |
| [Arduino Opta](../boards/ststm32/opta.md#board-ststm32-opta)                                         | External | STM32H747XIH6 | 480MHz      | 768KB   | 511.35KB |
| [Arduino Opta (M4 core)](../boards/ststm32/opta_m4.md#board-ststm32-opta-m4)                         | External | STM32H747XIH6 | 480MHz      | 1MB     | 287.35KB |
| [Arduino Portenta H7 (M4 core)](../boards/ststm32/portenta_h7_m4.md#board-ststm32-portenta-h7-m4)    | External | STM32H747XIH6 | 480MHz      | 1MB     | 287.35KB |
| [Arduino Portenta H7 (M7 core)](../boards/ststm32/portenta_h7_m7.md#board-ststm32-portenta-h7-m7)    | External | STM32H747XIH6 | 480MHz      | 768KB   | 511.35KB |

### Armed

| Name                                                                          | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D Printer Controller](../boards/ststm32/armed_v1.md#board-ststm32-armed-v1) | External | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### Armstrap

| Name                                                                                            | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Armstrap Eagle 1024](../boards/ststm32/armstrap_eagle1024.md#board-ststm32-armstrap-eagle1024) | On-board | STM32F417VGT6 | 168MHz      | 1MB     | 192KB |
| [Armstrap Eagle 2048](../boards/ststm32/armstrap_eagle2048.md#board-ststm32-armstrap-eagle2048) | On-board | STM32F427VIT6 | 168MHz      | 1.99MB  | 256KB |
| [Armstrap Eagle 512](../boards/ststm32/armstrap_eagle512.md#board-ststm32-armstrap-eagle512)    | On-board | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### Avnet Silica

| Name                                                                                       | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [ST Sensor Node](../boards/ststm32/silica_sensor_node.md#board-ststm32-silica-sensor-node) | On-board | STM32L476JG | 80MHz       | 1MB     | 128KB |

### Big Tree Tech

| Name                                                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Big Tree Tech EBB42 V1.1](../boards/ststm32/btt_ebb42_v1_1.md#board-ststm32-btt-ebb42-v1-1) | On-board | STM32G0B1RET6 | 64MHz       | 128KB   | 144KB |

### Blues

| Name                                                                            | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Blues Cygnet](../boards/ststm32/blues_cygnet.md#board-ststm32-blues-cygnet)    | External | STM32L433CCT6 | 80MHz       | 256KB   | 64KB  |
| [Blues Swan R5](../boards/ststm32/blues_swan_r5.md#board-ststm32-blues-swan-r5) | External | STM32L4R5ZIY6 | 120MHz      | 2MB     | 640KB |

### BluesWireless

| Name                                                                              | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BluesWireless Swan R5](../boards/ststm32/bw_swan_r5.md#board-ststm32-bw-swan-r5) | External | STM32L4R5ZIY6 | 120MHz      | 2MB     | 640KB |

### DevEBox

| Name                                                                                     | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [DevEBox H743VITX](../boards/ststm32/devebox_h743vitx.md#board-ststm32-devebox-h743vitx) | External | STM32H743VIT6 | 480MHz      | 2MB     | 512KB |
| [DevEBox H750VBTX](../boards/ststm32/devebox_h750vbtx.md#board-ststm32-devebox-h750vbtx) | External | STM32H750VBT6 | 480MHz      | 512KB   | 128KB |

### Diymore

| Name                                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [F407VG](../boards/ststm32/diymore_f407vgt.md#board-ststm32-diymore-f407vgt) | External | STM32F407VGT6 | 168MHz      | 1MB     | 128KB |

### Ebyte

| Name                                                                                  | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Ebyte E77 Dev Board](../boards/ststm32/ebyte_e77_dev.md#board-ststm32-ebyte-e77-dev) | External | STM32WLE5CC | 48MHz       | 256KB   | 64KB  |

### Econode

| Name                                                                               | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Econode-L082CZ](../boards/ststm32/econode_l082cz.md#board-ststm32-econode-l082cz) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |

### Electrosmith

| Name                                                                                                                      | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Electrosmith Daisy](../boards/ststm32/electrosmith_daisy.md#board-ststm32-electrosmith-daisy)                            | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |
| [Electrosmith Daisy Patch SM](../boards/ststm32/electrosmith_daisy_patch_sm.md#board-ststm32-electrosmith-daisy-patch-sm) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |
| [Electrosmith Daisy Petal SM](../boards/ststm32/electrosmith_daisy_petal_sm.md#board-ststm32-electrosmith-daisy-petal-sm) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |

### Elektor

| Name                                                                                                       | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Elektor LoRa Node Core F072C8 (128 kB)](../boards/ststm32/elektor_f072cb.md#board-ststm32-elektor-f072cb) | External | STM32F072C8T6 | 48MHz       | 128KB   | 16KB  |
| [Elektor LoRa Node Core F072C8 (64 kB)](../boards/ststm32/elektor_f072c8.md#board-ststm32-elektor-f072c8)  | External | STM32F072C8T6 | 48MHz       | 64KB    | 16KB  |

### Espotel

| Name                                                                              | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Espotel LoRa Module](../boards/ststm32/elmo_f411re.md#board-ststm32-elmo-f411re) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |

### FYSETC

| Name                                                                | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [FYSETC S6](../boards/ststm32/fysetc_s6.md#board-ststm32-fysetc-s6) | External | STM32F446VET6 | 168MHz      | 512KB   | 128KB |

### Generic

| Name                                                                                                                | Debug    | MCU           | Frequency   | Flash    | RAM   |
|---------------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                            | External | STM32F103C8T6 | 72MHz       | 64KB     | 20KB  |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128)             | External | STM32F103C8T6 | 72MHz       | 128KB    | 20KB  |
| [BluePill F103C6](../boards/ststm32/bluepill_f103c6.md#board-ststm32-bluepill-f103c6)                               | External | STM32F103C6T6 | 72MHz       | 32KB     | 10KB  |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                               | External | STM32F103C8T6 | 72MHz       | 64KB     | 20KB  |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)              | External | STM32F103C8T6 | 72MHz       | 128KB    | 20KB  |
| [Demo F030F4](../boards/ststm32/demo_f030f4.md#board-ststm32-demo-f030f4)                                           | External | STM32F030F4P6 | 48MHz       | 16KB     | 4KB   |
| [FK407M1](../boards/ststm32/fk407m1.md#board-ststm32-fk407m1)                                                       | External | STM32F407VET6 | 168MHz      | 512KB    | 128KB |
| [STM32F103C4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103C4.md#board-ststm32-genericstm32f103c4)         | External | STM32F103C4T6 | 72MHz       | 16KB     | 6KB   |
| [STM32F103C6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103C6.md#board-ststm32-genericstm32f103c6)        | External | STM32F103C6T6 | 72MHz       | 32KB     | 10KB  |
| [STM32F103C8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103C8.md#board-ststm32-genericstm32f103c8)        | External | STM32F103C8T6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103CB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103CB.md#board-ststm32-genericstm32f103cb)       | External | STM32F103CBT6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103R4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103R4.md#board-ststm32-genericstm32f103r4)         | External | STM32F103R4T6 | 72MHz       | 16KB     | 6KB   |
| [STM32F103R6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103R6.md#board-ststm32-genericstm32f103r6)        | External | STM32F103R6T6 | 72MHz       | 32KB     | 10KB  |
| [STM32F103R8 (20k RAM. 64 Flash)](../boards/ststm32/genericSTM32F103R8.md#board-ststm32-genericstm32f103r8)         | External | STM32F103R8T6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb)       | External | STM32F103RBT6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103RC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103RC.md#board-ststm32-genericstm32f103rc)       | External | STM32F103RCT6 | 72MHz       | 256KB    | 48KB  |
| [STM32F103RD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103RD.md#board-ststm32-genericstm32f103rd)       | External | STM32F103RDT6 | 72MHz       | 384KB    | 64KB  |
| [STM32F103RE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103RE.md#board-ststm32-genericstm32f103re)       | External | STM32F103RET6 | 72MHz       | 512KB    | 64KB  |
| [STM32F103RF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103RF.md#board-ststm32-genericstm32f103rf)       | External | STM32F103RFT6 | 72MHz       | 768KB    | 96KB  |
| [STM32F103RG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103RG.md#board-ststm32-genericstm32f103rg)      | External | STM32F103RGT6 | 72MHz       | 1MB      | 96KB  |
| [STM32F103T4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103T4.md#board-ststm32-genericstm32f103t4)         | External | STM32F103T4U6 | 72MHz       | 16KB     | 6KB   |
| [STM32F103T6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103T6.md#board-ststm32-genericstm32f103t6)        | External | STM32F103T6U6 | 72MHz       | 32KB     | 10KB  |
| [STM32F103T8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103T8.md#board-ststm32-genericstm32f103t8)        | External | STM32F103T8U6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103TB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103TB.md#board-ststm32-genericstm32f103tb)       | External | STM32F103TBU6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103V8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103V8.md#board-ststm32-genericstm32f103v8)        | External | STM32F103V8T6 | 72MHz       | 64KB     | 20KB  |
| [STM32F103VB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103VB.md#board-ststm32-genericstm32f103vb)       | External | STM32F103VBT6 | 72MHz       | 128KB    | 20KB  |
| [STM32F103VC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103VC.md#board-ststm32-genericstm32f103vc)       | External | STM32F103VCT6 | 72MHz       | 256KB    | 48KB  |
| [STM32F103VD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103VD.md#board-ststm32-genericstm32f103vd)       | External | STM32F103VDT6 | 72MHz       | 384KB    | 64KB  |
| [STM32F103VE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103VE.md#board-ststm32-genericstm32f103ve)       | External | STM32F103VET6 | 72MHz       | 512KB    | 64KB  |
| [STM32F103VF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103VF.md#board-ststm32-genericstm32f103vf)       | External | STM32F103VFT6 | 72MHz       | 768KB    | 96KB  |
| [STM32F103VG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103VG.md#board-ststm32-genericstm32f103vg)      | External | STM32F103VGT6 | 72MHz       | 1MB      | 96KB  |
| [STM32F103ZC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103ZC.md#board-ststm32-genericstm32f103zc)       | External | STM32F103ZCT6 | 72MHz       | 256KB    | 48KB  |
| [STM32F103ZD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103ZD.md#board-ststm32-genericstm32f103zd)       | External | STM32F103ZDT6 | 72MHz       | 384KB    | 64KB  |
| [STM32F103ZE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103ZE.md#board-ststm32-genericstm32f103ze)       | External | STM32F103ZET6 | 72MHz       | 512KB    | 64KB  |
| [STM32F103ZF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103ZF.md#board-ststm32-genericstm32f103zf)       | External | STM32F103ZFT6 | 72MHz       | 768KB    | 96KB  |
| [STM32F103ZG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103ZG.md#board-ststm32-genericstm32f103zg)      | External | STM32F103ZGT6 | 72MHz       | 1MB      | 96KB  |
| [STM32F303CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F303CB.md#board-ststm32-genericstm32f303cb)       | External | STM32F303CBT6 | 72MHz       | 128KB    | 32KB  |
| [STM32F373RC (32k RAM. 256k Flash)](../boards/ststm32/genericSTM32F373RC.md#board-ststm32-genericstm32f373rc)       | External | STM32F373RCT6 | 72MHz       | 256KB    | 32KB  |
| [STM32F401CB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401CB.md#board-ststm32-genericstm32f401cb)       | External | STM32F401CBU6 | 84MHz       | 128KB    | 64KB  |
| [STM32F401CC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401CC.md#board-ststm32-genericstm32f401cc)       | External | STM32F401CCU6 | 84MHz       | 256KB    | 64KB  |
| [STM32F401CD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401CD.md#board-ststm32-genericstm32f401cd)       | External | STM32F401CDU6 | 84MHz       | 384KB    | 96KB  |
| [STM32F401CE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401CE.md#board-ststm32-genericstm32f401ce)       | External | STM32F401CEU6 | 84MHz       | 512KB    | 96KB  |
| [STM32F401RB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401RB.md#board-ststm32-genericstm32f401rb)       | External | STM32F401RBT6 | 84MHz       | 128KB    | 64KB  |
| [STM32F401RC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401RC.md#board-ststm32-genericstm32f401rc)       | External | STM32F401RCT6 | 84MHz       | 256KB    | 64KB  |
| [STM32F401RD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401RD.md#board-ststm32-genericstm32f401rd)       | External | STM32F401RDT6 | 84MHz       | 384KB    | 96KB  |
| [STM32F401RE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401RE.md#board-ststm32-genericstm32f401re)       | External | STM32F401RET6 | 84MHz       | 512KB    | 96KB  |
| [STM32F405RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F405RG.md#board-ststm32-genericstm32f405rg)     | External | STM32F405RGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F407IG (192k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407IGT6.md#board-ststm32-genericstm32f407igt6) | External | STM32F407IGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/genericSTM32F407VET6.md#board-ststm32-genericstm32f407vet6)  | External | STM32F407VET6 | 168MHz      | 502.23KB | 128KB |
| [STM32F407VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407VGT6.md#board-ststm32-genericstm32f407vgt6) | External | STM32F407VGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F410C8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410C8.md#board-ststm32-genericstm32f410c8)        | External | STM32F410C8T6 | 100MHz      | 64KB     | 32KB  |
| [STM32F410CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410CB.md#board-ststm32-genericstm32f410cb)       | External | STM32F410CBT6 | 100MHz      | 128KB    | 32KB  |
| [STM32F410R8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410R8.md#board-ststm32-genericstm32f410r8)        | External | STM32F410R8T6 | 100MHz      | 64KB     | 32KB  |
| [STM32F410RB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410RB.md#board-ststm32-genericstm32f410rb)       | External | STM32F410RBT6 | 100MHz      | 128KB    | 32KB  |
| [STM32F411CC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411CC.md#board-ststm32-genericstm32f411cc)      | External | STM32F411CCU6 | 100MHz      | 256KB    | 128KB |
| [STM32F411CE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411CE.md#board-ststm32-genericstm32f411ce)      | External | STM32F411CEU6 | 100MHz      | 512KB    | 128KB |
| [STM32F411RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411RC.md#board-ststm32-genericstm32f411rc)      | External | STM32F411RCT6 | 100MHz      | 256KB    | 128KB |
| [STM32F411RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411RE.md#board-ststm32-genericstm32f411re)      | External | STM32F411RET6 | 100MHz      | 512KB    | 128KB |
| [STM32F412CE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412CE.md#board-ststm32-genericstm32f412ce)      | External | STM32F412CEU6 | 100MHz      | 512KB    | 256KB |
| [STM32F412CG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412CG.md#board-ststm32-genericstm32f412cg)     | External | STM32F412CGU6 | 100MHz      | 1MB      | 256KB |
| [STM32F412RE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412RE.md#board-ststm32-genericstm32f412re)      | External | STM32F412RET6 | 100MHz      | 512KB    | 256KB |
| [STM32F412RG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412RG.md#board-ststm32-genericstm32f412rg)     | External | STM32F412RGT6 | 100MHz      | 1MB      | 256KB |
| [STM32F413CG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413CG.md#board-ststm32-genericstm32f413cg)     | External | STM32F413CGU6 | 100MHz      | 1MB      | 320KB |
| [STM32F413CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413CH.md#board-ststm32-genericstm32f413ch)     | External | STM32F413CHU6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F413RG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413RG.md#board-ststm32-genericstm32f413rg)     | External | STM32F413RGT6 | 100MHz      | 1MB      | 320KB |
| [STM32F413RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413RH.md#board-ststm32-genericstm32f413rh)     | External | STM32F413RHT6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F415RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F415RG.md#board-ststm32-genericstm32f415rg)     | External | STM32F415RGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F417VE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F417VE.md#board-ststm32-genericstm32f417ve)      | External | STM32F417VET6 | 168MHz      | 512KB    | 128KB |
| [STM32F417VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F417VG.md#board-ststm32-genericstm32f417vg)     | External | STM32F417VGT6 | 168MHz      | 1MB      | 128KB |
| [STM32F423CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423CH.md#board-ststm32-genericstm32f423ch)     | External | STM32F423CHU6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F423RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423RH.md#board-ststm32-genericstm32f423rh)     | External | STM32F423RHT6 | 100MHz      | 1.50MB   | 320KB |
| [STM32F446RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F446RC.md#board-ststm32-genericstm32f446rc)      | External | STM32F446RCT6 | 180MHz      | 256KB    | 128KB |
| [STM32F446RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F446RE.md#board-ststm32-genericstm32f446re)      | External | STM32F446RET6 | 180MHz      | 512KB    | 128KB |
| [STM32F4Stamp F405](../boards/ststm32/stm32f4stamp.md#board-ststm32-stm32f4stamp)                                   | External | STM32F405RGT6 | 168MHz      | 1MB      | 128KB |
| [STM32H750VBT6 (1024k RAM. 128k Flash)](../boards/ststm32/genericSTM32H750VB.md#board-ststm32-genericstm32h750vb)   | External | STM32H750VBT6 | 480MHz      | 128KB    | 512KB |

### HY

| Name                                                                               | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Tiny STM103T](../boards/ststm32/hy_tinystm103tb.md#board-ststm32-hy-tinystm103tb) | External | STM32F103TBU6 | 72MHz       | 128KB   | 20KB  |

### LeafLabs

| Name                                                                                          | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Maple](../boards/ststm32/maple.md#board-ststm32-maple)                                       | External | STM32F103RBT6 | 72MHz       | 108KB   | 17KB  |
| [Maple (RET6)](../boards/ststm32/maple_ret6.md#board-ststm32-maple-ret6)                      | External | STM32F103RET6 | 72MHz       | 256KB   | 48KB  |
| [Maple Mini Bootloader 2.0](../boards/ststm32/maple_mini_b20.md#board-ststm32-maple-mini-b20) | External | STM32F103CBT6 | 72MHz       | 120KB   | 20KB  |
| [Maple Mini Original](../boards/ststm32/maple_mini_origin.md#board-ststm32-maple-mini-origin) | External | STM32F103CBT6 | 72MHz       | 108KB   | 20KB  |

### Leafony Systems

| Name                                                                                 | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Leafony Systems AP03](../boards/ststm32/leafony_ap03.md#board-ststm32-leafony-ap03) | On-board | STM32L452RET6 | 80MHz       | 512KB   | 160KB |

### LilyGo

| Name                                                                                        | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [LilyGo T3-STM32](../boards/ststm32/lilygo_t3_stm32_v1.md#board-ststm32-lilygo-t3-stm32-v1) | External | STM32WLE5CCU7 | 48MHz       | 256KB   | 64KB  |

### MXChip

| Name                                                                                                                  | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Microsoft Azure IoT Development Kit (MXChip AZ3166)](../boards/ststm32/mxchip_az3166.md#board-ststm32-mxchip-az3166) | On-board | STM32F412ZGT6 | 100MHz      | 1MB     | 256KB |

### Malyan

| Name                                                                                     | Debug    | MCU           | Frequency   | Flash   | RAM     |
|------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|---------|
| [M200 V2](../boards/ststm32/malyanm200_f070cb.md#board-ststm32-malyanm200-f070cb)        | External | STM32F070CBT6 | 48MHz       | 120KB   | 14.81KB |
| [M300](../boards/ststm32/malyanm300_f070cb.md#board-ststm32-malyanm300-f070cb)           | External | STM32F070CBT6 | 48MHz       | 120KB   | 14.81KB |
| [Malyan M200 V1](../boards/ststm32/malyanm200_f103cb.md#board-ststm32-malyanm200-f103cb) | External | STM32F103CBT6 | 72MHz       | 120KB   | 20KB    |

### Microduino

| Name                                                                                                       | Debug    | MCU           | Frequency   | Flash    | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [Microduino Core STM32 to Flash](../boards/ststm32/microduino32_flash.md#board-ststm32-microduino32-flash) | External | STM32F103CBT6 | 72MHz       | 105.47KB | 20KB  |

### Midatronics

| Name                                                                   | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [MKR Sharky](../boards/ststm32/mkr_sharky.md#board-ststm32-mkr-sharky) | External | STM32WB55CG | 64MHz       | 512KB   | 192KB |

### MultiTech

| Name                                                                                          | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [MTS Dragonfly](../boards/ststm32/mts_dragonfly_f411re.md#board-ststm32-mts-dragonfly-f411re) | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech mDot](../boards/ststm32/mts_mdot_f405rg.md#board-ststm32-mts-mdot-f405rg)          | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech mDot F411](../boards/ststm32/mts_mdot_f411re.md#board-ststm32-mts-mdot-f411re)     | External | STM32F411RET6 | 100MHz      | 512KB   | 128KB |
| [MultiTech xDot](../boards/ststm32/xdot_l151cc.md#board-ststm32-xdot-l151cc)                  | External | STM32L151CCU6 | 32MHz       | 256KB   | 32KB  |

### Netduino

| Name                                                                  | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [N2+](../boards/ststm32/netduino2plus.md#board-ststm32-netduino2plus) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### Olimex

| Name                                                                                               | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                          | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex OLIMEXINO-STM32F3](../boards/ststm32/olimexino_stm32f3.md#board-ststm32-olimexino-stm32f3) | External | STM32F303RCT6 | 72MHz       | 256KB   | 40KB  |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                    | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                    | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                           | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                           | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### PYBStick

| Name                                                                                     | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [PYBSTICK26 Duino](../boards/ststm32/pybstick26_duino.md#board-ststm32-pybstick26-duino) | External | STM32F072RB   | 48MHz       | 128KB   | 16KB  |
| [PYBStick 26 Pro](../boards/ststm32/pybstick26_pro.md#board-ststm32-pybstick26-pro)      | External | STM32F412RE   | 100MHz      | 512KB   | 256KB |
| [PYBStick Lite 26](../boards/ststm32/pybstick26_lite.md#board-ststm32-pybstick26-lite)   | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |
| [PYBStick Standard 26](../boards/ststm32/pybstick26_std.md#board-ststm32-pybstick26-std) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |

### Piconomix

| Name                                                                                        | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Piconomix PX-HER0](../boards/ststm32/piconomix_px_her0.md#board-ststm32-piconomix-px-her0) | External | STM32L072RB | 32MHz       | 128KB   | 20KB  |

### PrntrBoard

| Name                                                                  | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [PrntrBoard V2](../boards/ststm32/prntr_v2.md#board-ststm32-prntr-v2) | External | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### RAK

| Name                                                                                          | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker.md#board-ststm32-rak811-tracker)       | External | STM32L151RBT6 | 32MHz       | 128KB   | 16KB  |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker_32.md#board-ststm32-rak811-tracker-32) | External | STM32L151RBT6 | 32MHz       | 128KB   | 32KB  |

### RUMBA

| Name                                                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D Printer control board](../boards/ststm32/rumba32_f446ve.md#board-ststm32-rumba32-f446ve) | External | STM32F446RET6 | 180MHz      | 512KB   | 128KB |

### RYMCU

| Name                                                                                                                           | Debug    | MCU           | Frequency   | Flash    | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [RYMCU Nebula Pi F103VE (64k RAM. 512k Flash)](../boards/ststm32/rymcu_nebulapi_f103ve.md#board-ststm32-rymcu-nebulapi-f103ve) | External | STM32F103VET6 | 72MHz       | 512KB    | 64KB  |
| [RYMCU STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/rymcu_f407ve.md#board-ststm32-rymcu-f407ve)                       | External | STM32F407VET6 | 168MHz      | 502.23KB | 128KB |

### RemRam

| Name                                                                            | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D printer controller](../boards/ststm32/remram_v1.md#board-ststm32-remram-v1) | On-board | STM32F765VIT6 | 216MHz      | 2MB     | 512KB |

### RobotDyn

| Name                                                                                                       | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BlackPill F303CC](../boards/ststm32/robotdyn_blackpill_f303cc.md#board-ststm32-robotdyn-blackpill-f303cc) | External | STM32F303CCT6 | 72MHz       | 256KB   | 40KB  |

### RushUp

| Name                                                                                | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [RushUp Cloud-JAM](../boards/ststm32/cloud_jam.md#board-ststm32-cloud-jam)          | On-board | STM32F401RET6 | 84MHz       | 512KB   | 96KB  |
| [RushUp Cloud-JAM L4](../boards/ststm32/cloud_jam_l4.md#board-ststm32-cloud-jam-l4) | On-board | STM32L476RGT6 | 80MHz       | 1MB     | 128KB |

### ST

| Name                                                                                                                          | Debug    | MCU            | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [32F412GDISCOVERY](../boards/ststm32/disco_f412zg.md#board-ststm32-disco-f412zg)                                              | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [32F723EDISCOVERY](../boards/ststm32/disco_f723ie.md#board-ststm32-disco-f723ie)                                              | On-board | STM32F723IEK6  | 216MHz      | 512KB   | 192KB |
| [3DP001V1 Evaluation board for 3D printer](../boards/ststm32/st3dp001_eval.md#board-ststm32-st3dp001-eval)                    | On-board | STM32F401VET6  | 84MHz       | 512KB   | 96KB  |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                             | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407VG](../boards/ststm32/black_f407vg.md#board-ststm32-black-f407vg)                                             | External | STM32F407VGT6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZE](../boards/ststm32/black_f407ze.md#board-ststm32-black-f407ze)                                             | External | STM32F407ZET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                             | External | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [Blue STM32F407VE Mini](../boards/ststm32/blue_f407ve_mini.md#board-ststm32-blue-f407ve-mini)                                 | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Core board F401RCT6](../boards/ststm32/coreboard_f401rc.md#board-ststm32-coreboard-f401rc)                                   | External | STM32F401RCT6  | 84MHz       | 256KB   | 64KB  |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                               | On-board | STM32G070RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                               | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431KB](../boards/ststm32/nucleo_g431kb.md#board-ststm32-nucleo-g431kb)                                               | On-board | STM32G431KBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                               | On-board | STM32G431RBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                               | On-board | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [Nucleo G491RE](../boards/ststm32/nucleo_g491re.md#board-ststm32-nucleo-g491re)                                               | On-board | STM32G491RET6  | 170MHz      | 512KB   | 112KB |
| [P-Nucleo WB55RG](../boards/ststm32/nucleo_wb55rg_p.md#board-ststm32-nucleo-wb55rg-p)                                         | On-board | STM32WB55RG    | 64MHz       | 512KB   | 192KB |
| [RHF76 052](../boards/ststm32/rhf76_052.md#board-ststm32-rhf76-052)                                                           | External | STM32L051C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32F3348DISCOVERY](../boards/ststm32/disco_f334c8.md#board-ststm32-disco-f334c8)                                           | On-board | STM32F334C8T6  | 72MHz       | 64KB    | 12KB  |
| [ST 32F401CDISCOVERY](../boards/ststm32/disco_f401vc.md#board-ststm32-disco-f401vc)                                           | On-board | STM32F401VCT6  | 84MHz       | 256KB   | 64KB  |
| [ST 32F411EDISCOVERY](../boards/ststm32/disco_f411ve.md#board-ststm32-disco-f411ve)                                           | On-board | STM32F411VET6  | 100MHz      | 512KB   | 128KB |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                                           | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST 32F429IDISCOVERY](../boards/ststm32/disco_f429zi.md#board-ststm32-disco-f429zi)                                           | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 256KB |
| [ST 32F469IDISCOVERY](../boards/ststm32/disco_f469ni.md#board-ststm32-disco-f469ni)                                           | On-board | STM32F469NIH6  | 180MHz      | 2MB     | 384KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                           | On-board | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST 32F769IDISCOVERY](../boards/ststm32/disco_f769ni.md#board-ststm32-disco-f769ni)                                           | On-board | STM32F769NIH6  | 216MHz      | 2MB     | 512KB |
| [ST 32L0538DISCOVERY](../boards/ststm32/disco_l053c8.md#board-ststm32-disco-l053c8)                                           | On-board | STM32L053C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32L100DISCOVERY](../boards/ststm32/disco_l100rc.md#board-ststm32-disco-l100rc)                                            | On-board | STM32L100RCT6  | 32MHz       | 256KB   | 16KB  |
| [ST 32L476GDISCOVERY](../boards/ststm32/disco_l476vg.md#board-ststm32-disco-l476vg)                                           | On-board | STM32L476VGT6  | 80MHz       | 1MB     | 128KB |
| [ST 32L496GDISCOVERY](../boards/ststm32/disco_l496ag.md#board-ststm32-disco-l496ag)                                           | On-board | STM32L496AGI6  | 80MHz       | 1MB     | 320KB |
| [ST B-G431B-ESC1 Discovery](../boards/ststm32/disco_b_g431b_esc1.md#board-ststm32-disco-b-g431b-esc1)                         | On-board | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)                 | On-board | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST B-U585I-IOT02A Discovery](../boards/ststm32/disco_b_u585i_iot02a.md#board-ststm32-disco-b-u585i-iot02a)                   | On-board | STM32U585AII6Q | 160MHz      | 2MB     | 256KB |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                          | On-board | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                           | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST NUCLEO-G031K8](../boards/ststm32/nucleo_g031k8.md#board-ststm32-nucleo-g031k8)                                            | On-board | STM32G031K8    | 64MHz       | 64KB    | 8KB   |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                            | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                            | On-board | STM32C071RBT6  | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                            | On-board | STM32C092RCT6  | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                            | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                            | On-board | STM32F031K6T6  | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F042K6](../boards/ststm32/nucleo_f042k6.md#board-ststm32-nucleo-f042k6)                                            | On-board | STM32F042K6T6  | 48MHz       | 32KB    | 6KB   |
| [ST Nucleo F070RB](../boards/ststm32/nucleo_f070rb.md#board-ststm32-nucleo-f070rb)                                            | On-board | STM32F070RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                                            | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                            | On-board | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                            | On-board | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                            | On-board | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                            | On-board | STM32F302R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                            | On-board | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                            | On-board | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F303ZE](../boards/ststm32/nucleo_f303ze.md#board-ststm32-nucleo-f303ze)                                            | On-board | STM32F303ZET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F334R8](../boards/ststm32/nucleo_f334r8.md#board-ststm32-nucleo-f334r8)                                            | On-board | STM32F334R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                            | On-board | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                            | On-board | STM32F410RBT6  | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                            | On-board | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F412ZG](../boards/ststm32/nucleo_f412zg.md#board-ststm32-nucleo-f412zg)                                            | On-board | STM32F412ZGT6  | 100MHz      | 1MB     | 256KB |
| [ST Nucleo F413ZH](../boards/ststm32/nucleo_f413zh.md#board-ststm32-nucleo-f413zh)                                            | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                            | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                                            | On-board | STM32F439ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                            | On-board | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                            | On-board | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F722ZE](../boards/ststm32/nucleo_f722ze.md#board-ststm32-nucleo-f722ze)                                            | On-board | STM32F722ZET6  | 216MHz      | 512KB   | 256KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                            | On-board | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                            | On-board | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                            | On-board | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo G0B1RE](../boards/ststm32/nucleo_g0b1re.md#board-ststm32-nucleo-g0b1re)                                            | On-board | STM32G0B1RET6  | 64MHz       | 512KB   | 144KB |
| [ST Nucleo H563ZI](../boards/ststm32/nucleo_h563zi.md#board-ststm32-nucleo-h563zi)                                            | External | STM32H563ZIT6U | 250MHz      | 2MB     | 640KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                            | On-board | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                            | On-board | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H745ZI-Q](../boards/ststm32/nucleo_h745zi_q.md#board-ststm32-nucleo-h745zi-q)                                      | On-board | STM32H745ZIT6  | 480MHz      | 1MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                            | On-board | STM32H753ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L010RB](../boards/ststm32/nucleo_l010rb.md#board-ststm32-nucleo-l010rb)                                            | On-board | STM32L010RBT6  | 32MHz       | 128KB   | 20KB  |
| [ST Nucleo L011K4](../boards/ststm32/nucleo_l011k4.md#board-ststm32-nucleo-l011k4)                                            | On-board | STM32L011K4T6  | 32MHz       | 16KB    | 2KB   |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                            | On-board | STM32L031K6T6  | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                            | On-board | STM32L053R8T6  | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                            | On-board | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                                            | On-board | STM32L152RET6  | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L412KB](../boards/ststm32/nucleo_l412kb.md#board-ststm32-nucleo-l412kb)                                            | On-board | STM32L412KBU6  | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                                      | On-board | STM32L412RBT6P | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                            | On-board | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                                      | On-board | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L452RE](../boards/ststm32/nucleo_l452re.md#board-ststm32-nucleo-l452re)                                            | On-board | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                            | On-board | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L486RG](../boards/ststm32/nucleo_l486rg.md#board-ststm32-nucleo-l486rg)                                            | On-board | STM32L486RGT6  | 80MHz       | 1MB     | 128KB |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                            | On-board | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                                      | On-board | STM32L496ZGT6P | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                            | On-board | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                                      | On-board | STM32L552ZET6  | 80MHz       | 512KB   | 192KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                                      | On-board | STM32U575ZIT6Q | 160MHz      | 2MB     | 768KB |
| [ST Nucleo WL55JC](../boards/ststm32/nucleo_wl55jc.md#board-ststm32-nucleo-wl55jc)                                            | On-board | STM32WL55JC    | 48MHz       | 256KB   | 64KB  |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                                | On-board | STM32C011F6U6  | 48MHz       | 32KB    | 6KB   |
| [ST STM32C0316-DK Discovery Kit](../boards/ststm32/disco_c031c6.md#board-ststm32-disco-c031c6)                                | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST STM32F0308DISCOVERY](../boards/ststm32/disco_f030r8.md#board-ststm32-disco-f030r8)                                        | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F0DISCOVERY](../boards/ststm32/disco_f051r8.md#board-ststm32-disco-f051r8)                                           | On-board | STM32F051R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                           | On-board | STM32F303VCT6  | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                           | On-board | STM32F407VGT6  | 168MHz      | 1MB     | 128KB |
| [ST STM32G0316-DISCO](../boards/ststm32/disco_g031j6.md#board-ststm32-disco-g031j6)                                           | External | STM32G031J6    | 64MHz       | 32KB    | 8KB   |
| [ST STM32G071B Discovery](../boards/ststm32/disco_g071rb.md#board-ststm32-disco-g071rb)                                       | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [ST STM32L073Z-EVAL](../boards/ststm32/eval_l073z.md#board-ststm32-eval-l073z)                                                | On-board | STM32L073VZT6  | 32MHz       | 192KB   | 20KB  |
| [ST STM32L4+ Discovery kit IoT node](../boards/ststm32/disco_l4s5i_iot01a.md#board-ststm32-disco-l4s5i-iot01a)                | On-board | STM32L4S5VIT6  | 80MHz       | 2MB     | 640KB |
| [ST STM32LDISCOVERY](../boards/ststm32/disco_l152rb.md#board-ststm32-disco-l152rb)                                            | On-board | STM32L152RBT6  | 32MHz       | 128KB   | 16KB  |
| [ST STM32VLDISCOVERY](../boards/ststm32/disco_f100rb.md#board-ststm32-disco-f100rb)                                           | On-board | STM32F100RBT6  | 24MHz       | 128KB   | 8KB   |
| [STEVAL-FCU001V1 Flight controller unit evaluation board](../boards/ststm32/steval_fcu001v1.md#board-ststm32-steval-fcu001v1) | External | STM32F401CCU6  | 84MHz       | 256KB   | 64KB  |
| [STM3210C-EVAL](../boards/ststm32/eval_f107vc.md#board-ststm32-eval-f107vc)                                                   | External | STM32F107VCT6  | 72MHz       | 256KB   | 64KB  |
| [STM32373C-EVAL](../boards/ststm32/eval_f373vc.md#board-ststm32-eval-f373vc)                                                  | External | STM32F373VCT6  | 72MHz       | 256KB   | 32KB  |
| [STM32F072-EVAL](../boards/ststm32/eval_f072vb.md#board-ststm32-eval-f072vb)                                                  | External | STM32F072VBT6  | 48MHz       | 128KB   | 16KB  |
| [STM32F7508-DK](../boards/ststm32/disco_f750n8.md#board-ststm32-disco-f750n8)                                                 | On-board | STM32F750N8H6  | 216MHz      | 64KB    | 340KB |
| [STM32G431CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32G431CB.md#board-ststm32-genericstm32g431cb)                 | External | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [STM32H735G-DK Discovery kit](../boards/ststm32/disco_h735ig.md#board-ststm32-disco-h735ig)                                   | On-board | STM32H735IGK6  | 550MHz      | 1MB     | 432KB |
| [STM32H747I-DISCO](../boards/ststm32/disco_h747xi.md#board-ststm32-disco-h747xi)                                              | On-board | STM32H747XIH6  | 400MHz      | 2MB     | 512KB |
| [SensorTile.box](../boards/ststm32/steval_mksboxv1.md#board-ststm32-steval-mksboxv1)                                          | External | STM32L4R9ZI    | 120MHz      | 2MB     | 640KB |

### STorM32

| Name                                                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [STorM32 BGC v1.31 RC](../boards/ststm32/storm32_v1_31_rc.md#board-ststm32-storm32-v1-31-rc) | External | STM32F103RCT6 | 72MHz       | 256KB   | 48KB  |

### SeeedStudio

| Name                                                                                                    | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Seeed Arch Max](../boards/ststm32/seeedArchMax.md#board-ststm32-seeedarchmax)                          | On-board | STM32F407VET6 | 168MHz      | 512KB   | 192KB |
| [Seeed Wio 3G](../boards/ststm32/wio_3g.md#board-ststm32-wio-3g)                                        | On-board | STM32F439VI   | 180MHz      | 2MB     | 256KB |
| [SeeedStudio LoRa E5 Dev Board](../boards/ststm32/lora_e5_dev_board.md#board-ststm32-lora-e5-dev-board) | External | STM32WLE5JC   | 48MHz       | 256KB   | 64KB  |
| [SeeedStudio LoRa-E5 mini](../boards/ststm32/lora_e5_mini.md#board-ststm32-lora-e5-mini)                | External | STM32WLE5JC   | 48MHz       | 256KB   | 64KB  |

### Semtech

| Name                                                                   | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [NAMote72](../boards/ststm32/mote_l152rc.md#board-ststm32-mote-l152rc) | External | STM32L152RC | 32MHz       | 256KB   | 32KB  |

### Sigma IC

| Name                                                                            | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Sigma IC AGAFIA SG0](../boards/ststm32/agafia_sg0.md#board-ststm32-agafia-sg0) | External | STM32G071RBT6 | 64MHz       | 128KB   | 36KB  |

### SparkFun

| Name                                                                                                            | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### TauLabs

| Name                                                                     | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Sparky V1 F303](../boards/ststm32/sparky_v1.md#board-ststm32-sparky-v1) | External | STM32F303CCT6 | 72MHz       | 256KB   | 40KB  |

### ThunderPack

| Name                                                                                        | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [ThunderPack v1.0](../boards/ststm32/thunder_pack.md#board-ststm32-thunder-pack)            | External | STM32L072KZ   | 32MHz       | 192KB   | 20KB  |
| [ThunderPack v1.1+](../boards/ststm32/thunder_pack_f411.md#board-ststm32-thunder-pack-f411) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |

### Tlera Corporation

| Name                                                                                           | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Cicada-L082CZ](../boards/ststm32/cicada_l082cz.md#board-ststm32-cicada-l082cz)                | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Cricket-L082CZ](../boards/ststm32/cricket_l082cz.md#board-ststm32-cricket-l082cz)             | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Gnat-L082CZ](../boards/ststm32/gnat_l082cz.md#board-ststm32-gnat-l082cz)                      | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Grasshopper-L082CZ](../boards/ststm32/grasshopper_l082cz.md#board-ststm32-grasshopper-l082cz) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |

### VAE

| Name                                                            | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [VAkE v1.0](../boards/ststm32/vake_v1.md#board-ststm32-vake-v1) | External | STM32F446RET6 | 180MHz      | 512KB   | 128KB |

### VCCGND

| Name                                                                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [VCCGND F103ZET6 Mini](../boards/ststm32/vccgnd_f103zet6.md#board-ststm32-vccgnd-f103zet6)       | External | STM32F103ZET6 | 72MHz       | 512KB   | 64KB  |
| [VCCGND F407ZGT6 Mini](../boards/ststm32/vccgnd_f407zg_mini.md#board-ststm32-vccgnd-f407zg-mini) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### WE

| Name                                                                                | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WE Oceanus-I EV](../boards/ststm32/we_oceanus1_ev.md#board-ststm32-we-oceanus1-ev) | External | STM32WLE5CCU6 | 48MHz       | 256KB   | 64KB  |
| [WE Oceanus-I Module](../boards/ststm32/we_oceanus1.md#board-ststm32-we-oceanus1)   | External | STM32WLE5CCU6 | 48MHz       | 256KB   | 64KB  |

### Waveshare

| Name                                                                                           | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Waveshare Open103Z](../boards/ststm32/waveshare_open103z.md#board-ststm32-waveshare-open103z) | External | STM32F103ZET6 | 72MHz       | 512KB   | 64KB  |

### WeAct Studio

| Name                                                                                                              | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WeAct Studio BlackPill V2.0 (STM32F401CC)](../boards/ststm32/blackpill_f401cc.md#board-ststm32-blackpill-f401cc) | External | STM32F401CCU6 | 84MHz       | 256KB   | 64KB  |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce) | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |
| [WeAct Studio MiniSTM32H743VITX](../boards/ststm32/weact_mini_h743vitx.md#board-ststm32-weact-mini-h743vitx)      | External | STM32H743VIT6 | 480MHz      | 2MB     | 512KB |
| [WeAct Studio MiniSTM32H750VBTX](../boards/ststm32/weact_mini_h750vbtx.md#board-ststm32-weact-mini-h750vbtx)      | External | STM32H750VBT6 | 480MHz      | 512KB   | 128KB |
| [WeAct Studio STM32G474 CoreBoard](../boards/ststm32/weact_g474ceu6.md#board-ststm32-weact-g474ceu6)              | External | STM32G474CEU6 | 170MHz      | 512KB   | 128KB |

### rhomb.io

| Name                                                                                | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [L476DMW1K](../boards/ststm32/rhombio_l476dmw1k.md#board-ststm32-rhombio-l476dmw1k) | On-board | STM32L476VGT6 | 80MHz       | 1MB     | 128KB |

### sakura.io

| Name                                                                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [sakura.io Evaluation Board](../boards/ststm32/sakuraio_evb_01.md#board-ststm32-sakuraio-evb-01) | On-board | STM32F411RET6 | 100MHz      | 1MB     | 128KB |

### u-blox

| Name                                                                                                   | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Mbed Connect Cloud](../boards/ststm32/mbed_connect_odin.md#board-ststm32-mbed-connect-odin)           | On-board | STM32F439ZIY6 | 168MHz      | 2MB     | 256KB |
| [u-blox C030-N211 IoT Starter Kit](../boards/ststm32/ublox_c030_n211.md#board-ststm32-ublox-c030-n211) | External | STM32F437VG   | 180MHz      | 1MB     | 256KB |
| [u-blox C030-R410M IoT](../boards/ststm32/ublox_c030_r410m.md#board-ststm32-ublox-c030-r410m)          | On-board | STM32F437VG   | 180MHz      | 1MB     | 256KB |
| [u-blox C030-U201 IoT Starter Kit](../boards/ststm32/ublox_c030_u201.md#board-ststm32-ublox-c030-u201) | External | STM32F437VG   | 180MHz      | 1MB     | 256KB |
| [u-blox EVK-ODIN-W2](../boards/ststm32/ublox_evk_odin_w2.md#board-ststm32-ublox-evk-odin-w2)           | External | STM32F439ZIY6 | 168MHz      | 2MB     | 256KB |
| [u-blox ODIN-W2](../boards/ststm32/mtb_ublox_odin_w2.md#board-ststm32-mtb-ublox-odin-w2)               | On-board | STM32F439ZIY6 | 168MHz      | 2MB     | 256KB |
