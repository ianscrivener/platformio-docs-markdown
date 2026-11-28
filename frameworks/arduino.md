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

<a id="framework-arduino"></a>

# Arduino

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `arduino`

Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences.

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

* [Get started with Arduino and ESP32-DevKitC: debugging and unit testing](../tutorials/espressif32/arduino_debugging_unit_testing.md#tutorial-espressif32-arduino-debugging-unit-testing)
* [Arduino and Nordic nRF52-DK: debugging and unit testing](../tutorials/nordicnrf52/arduino_debugging_unit_testing.md#tutorial-nordicnrf52-arduino-debugging-unit-testing)

## Configuration

### MiniCore, MightyCore, MegaCore, MajorCore and MicroCore

Please read official documentation how to configure MCUdude’s Cores:

* [Configure “MiniCore”](https://github.com/MCUdude/MiniCore/blob/master/PlatformIO.md)
* [Configure “MightyCore”](https://github.com/MCUdude/MightyCore/blob/master/PlatformIO.md)
* [Configure “MegaCore”](https://github.com/MCUdude/MegaCore/blob/master/PlatformIO.md)
* [Configure “MajorCore”](https://github.com/MCUdude/MajorCore/blob/master/PlatformIO.md)
* [Configure “MicroCore”](https://github.com/MCUdude/MicroCore/blob/master/PlatformIO.md)

## Platforms

| Name                                                                        | Description                                                                                                                                                                                                                                                                                                                                                    |
|-----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                     | Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming                                                                                     |
| [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr)         | 8-bit MCUs Built for Real-time Control with Core Independent Peripherals combining intelligent hardware peripherals along with the low-power capability of an AVR core, megaAVR microcontrollers (MCUs) broaden the effectiveness of your real-time control systems.                                                                                           |
| [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                     | Atmel | SMART offers Flash- based ARM products based on the ARM Cortex-M0+, Cortex-M3 and Cortex-M4 architectures, ranging from 8KB to 2MB of Flash including a rich peripheral and feature mix.                                                                                                                                                               |
| [Espressif 32](../platforms/espressif32.md#platform-espressif32)            | ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.                                                                                                             |
| [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)      | ESP8266 is a cost-effective and highly integrated Wi-Fi MCU with built-in TCP/IP networking software for IoT applications. ESP8266 integrates an enhanced version of Tensilica’s L106 Diamond series 32-bit processor and on-chip SRAM.                                                                                                                        |
| [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | Heltec CubeCell is an easy-to-use LoRa Node series brand based on a highly integrated and ultra low power SoC and the LoRa SX1262 transceiver.                                                                                                                                                                                                                 |
| [Intel ARC32](../platforms/intel_arc32.md#platform-intel-arc32)             | ARC embedded processors are a family of 32-bit CPUs that are widely used in SoC devices for storage, home, mobile, automotive, and Internet of Things applications.                                                                                                                                                                                            |
| [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32)   | Microchip’s 32-bit portfolio with the MIPS microAptiv or M4K core offer high performance microcontrollers, and all the tools needed to develop your embedded projects. PIC32 MCUs gives your application the processing power, memory and peripherals your design needs!                                                                                       |
| [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)            | The Nordic nRF51 Series is a family of highly flexible, multi-protocol, system-on-chip (SoC) devices for ultra-low power wireless applications. nRF51 Series devices support a range of protocol stacks including Bluetooth Smart (previously called Bluetooth low energy), ANT and proprietary 2.4GHz protocols such as Gazell.                               |
| [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)            | The nRF52 Series are built for speed to carry out increasingly complex tasks in the shortest possible time and return to sleep, conserving precious battery power. They have a Cortex-M4F processor which makes them quite capable Bluetooth Smart SoCs.                                                                                                       |
| [Raspberry Pi RP2040](../platforms/raspberrypi.md#platform-raspberrypi)     | RP2040 is a low-cost, high-performance microcontroller device with a large on-chip memory, symmetric dual-core processor complex, and rich peripheral.                                                                                                                                                                                                         |
| [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)                | Renesas Advanced (RA) 32-bit microcontrollers with the Arm Cortex-M33, -M23 and -M4 processor cores deliver key advantages compared to competitive Arm Cortex-M MCUs by providing stronger embedded security, superior CoreMark performance and ultra-low power operation.                                                                                     |
| [ST STM32](../platforms/ststm32.md#platform-ststm32)                        | The STM32 family of 32-bit Flash MCUs based on the ARM Cortex-M processor is designed to offer new degrees of freedom to MCU users. It offers a 32-bit product range that combines very high performance, real-time capabilities, digital signal processing, and low-power, low-voltage operation, while maintaining full integration and ease of development. |
| [ST STM8](../platforms/ststm8.md#platform-ststm8)                           | The STM8 is an 8-bit microcontroller family by STMicroelectronics an extended variant of the ST7 microcontroller architecture. STM8 microcontrollers are particularly low cost for a full-featured 8-bit microcontroller.                                                                                                                                      |
| [Teensy](../platforms/teensy.md#platform-teensy)                            | Teensy is a complete USB-based microcontroller development system, in a very small footprint, capable of implementing many types of projects. All programming is done via the USB port. No special programmer is needed, only a standard USB cable and a PC or Macintosh with a USB port.                                                                      |
| [TI MSP430](../platforms/timsp430.md#platform-timsp430)                     | MSP430 microcontrollers (MCUs) from Texas Instruments (TI) are 16-bit, RISC-based, mixed-signal processors designed for ultra-low power. These MCUs offer the lowest power consumption and the perfect mix of integrated peripherals for thousands of applications.                                                                                            |
| [TI TIVA](../platforms/titiva.md#platform-titiva)                           | Texas Instruments TM4C12x MCUs offer the industrys most popular ARM Cortex-M4 core with scalable memory and package options, unparalleled connectivity peripherals, advanced application functions, industry-leading analog integration, and extensive software solutions.                                                                                     |

## Examples

* [Arduino for Atmel AVR](https://github.com/platformio/platform-atmelavr/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Atmel megaAVR](https://github.com/platformio/platform-atmelmegaavr/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Atmel SAM](https://github.com/platformio/platform-atmelsam/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Espressif 32](https://github.com/platformio/platform-espressif32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Espressif 8266](https://github.com/platformio/platform-espressif8266/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Heltec CubeCell](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Intel ARC32](https://github.com/platformio/platform-intel_arc32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Microchip PIC32](https://github.com/platformio/platform-microchippic32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Nordic nRF51](https://github.com/platformio/platform-nordicnrf51/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Nordic nRF52](https://github.com/platformio/platform-nordicnrf52/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Raspberry Pi RP2040](https://github.com/platformio/platform-raspberrypi/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Renesas RA](https://github.com/platformio/platform-renesas-ra/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for ST STM32](https://github.com/platformio/platform-ststm32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for ST STM8](https://github.com/platformio/platform-ststm8/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for Teensy](https://github.com/platformio/platform-teensy/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for TI MSP430](https://github.com/platformio/platform-timsp430/tree/master/examples?utm_source=platformio.org&utm_medium=docs)
* [Arduino for TI TIVA](https://github.com/platformio/platform-titiva/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                                                                                | Platform                                                         | MCU             | Frequency   | Flash    | RAM     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|-----------------|-------------|----------|---------|
| [3D printer controller](../boards/ststm32/remram_v1.md#board-ststm32-remram-v1)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F765VIT6   | 216MHz      | 2MB      | 512KB   |
| [3DP001V1 Evaluation board for 3D printer](../boards/ststm32/st3dp001_eval.md#board-ststm32-st3dp001-eval)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F401VET6   | 84MHz       | 512KB    | 96KB    |
| [Arduino M0 Pro (Programming/Debug Port)](../boards/atmelsam/mzeropro.md#board-atmelsam-mzeropro)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)          | SAMD21G18A      | 48MHz       | 256KB    | 32KB    |
| [Arduino Nicla Sense ME](../boards/nordicnrf52/nicla_sense_me.md#board-nordicnrf52-nicla-sense-me)                                                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 515.25KB | 62.78KB |
| [Arduino Uno R4 WiFi](../boards/renesas-ra/uno_r4_wifi.md#board-renesas-ra-uno-r4-wifi)                                                             | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)     | RA4M1           | 48MHz       | 256KB    | 32KB    |
| [Arduino Zero (Programming/Debug Port)](../boards/atmelsam/zero.md#board-atmelsam-zero)                                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)          | SAMD21G18A      | 48MHz       | 256KB    | 32KB    |
| [Atmel ATSAMW25-XPRO](../boards/atmelsam/samd21g18a.md#board-atmelsam-samd21g18a)                                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)          | SAMD21G18A      | 48MHz       | 256KB    | 32KB    |
| [BBC micro:bit](../boards/nordicnrf51/bbcmicrobit.md#board-nordicnrf51-bbcmicrobit)                                                                 | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 16MHz       | 256KB    | 16KB    |
| [BBC micro:bit V2](../boards/nordicnrf52/bbcmicrobit_v2.md#board-nordicnrf52-bbcmicrobit-v2)                                                        | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52833        | 64MHz       | 512KB    | 128KB   |
| [Big Tree Tech EBB42 V1.1](../boards/ststm32/btt_ebb42_v1_1.md#board-ststm32-btt-ebb42-v1-1)                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G0B1RET6   | 64MHz       | 128KB    | 144KB   |
| [Calliope mini](../boards/nordicnrf51/calliope_mini.md#board-nordicnrf51-calliope-mini)                                                             | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 16MHz       | 256KB    | 16KB    |
| [Delta DFBM-NQ620](../boards/nordicnrf52/delta_dfbm_nq620.md#board-nordicnrf52-delta-dfbm-nq620)                                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 512KB    | 64KB    |
| [Espressif ESP-WROVER-KIT](../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32           | 240MHz      | 4MB      | 320KB   |
| [Espressif ESP32-S2-Kaluga-1 Kit](../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2         | 240MHz      | 4MB      | 320KB   |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3         | 240MHz      | 8MB      | 320KB   |
| [Espressif ESP32-S3-DevKitM-1](../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3         | 240MHz      | 8MB      | 320KB   |
| [Espressif ESP32-S3-USB-OTG](../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3         | 240MHz      | 8MB      | 320KB   |
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3         | 240MHz      | 8MB      | 320KB   |
| [Leafony Systems AP03](../boards/ststm32/leafony_ap03.md#board-ststm32-leafony-ap03)                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L452RET6   | 80MHz       | 512KB    | 160KB   |
| [Lion:Bit S3 STEM Dev Board](../boards/espressif32/lionbits3.md#board-espressif32-lionbits3)                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3         | 240MHz      | 4MB      | 320KB   |
| [Microsoft Azure IoT Development Kit (MXChip AZ3166)](../boards/ststm32/mxchip_az3166.md#board-ststm32-mxchip-az3166)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F412ZGT6   | 100MHz      | 1MB      | 256KB   |
| [Nordic Beacon Kit (PCA20006)](../boards/nordicnrf51/nrf51_beacon.md#board-nordicnrf51-nrf51-beacon)                                                | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 32MHz       | 256KB    | 32KB    |
| [Nordic nRF51 Dongle (PCA10031)](../boards/nordicnrf51/nrf51_dongle.md#board-nordicnrf51-nrf51-dongle)                                              | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 32MHz       | 256KB    | 32KB    |
| [Nordic nRF51X22 Development Kit(PCA1000X)](../boards/nordicnrf51/nrf51_dk.md#board-nordicnrf51-nrf51-dk)                                           | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 32MHz       | 256KB    | 32KB    |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                                                                     | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 512KB    | 64KB    |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                                                            | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52840        | 64MHz       | 1MB      | 256KB   |
| [Nordic nRF52840-DK (Adafruit BSP)](../boards/nordicnrf52/nrf52840_dk_adafruit.md#board-nordicnrf52-nrf52840-dk-adafruit)                           | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52840        | 64MHz       | 796KB    | 243KB   |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G070RBT6   | 64MHz       | 128KB    | 36KB    |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G071RBT6   | 64MHz       | 128KB    | 36KB    |
| [Nucleo G431KB](../boards/ststm32/nucleo_g431kb.md#board-ststm32-nucleo-g431kb)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G431KBT6   | 170MHz      | 128KB    | 32KB    |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G431RBT6   | 170MHz      | 128KB    | 32KB    |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G474RET6   | 170MHz      | 512KB    | 128KB   |
| [P-Nucleo WB55RG](../boards/ststm32/nucleo_wb55rg_p.md#board-ststm32-nucleo-wb55rg-p)                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32WB55RG     | 64MHz       | 512KB    | 192KB   |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3         | 240MHz      | 8MB      | 320KB   |
| [RedBearLab BLE Nano 1.5](../boards/nordicnrf51/redBearLabBLENano.md#board-nordicnrf51-redbearlabblenano)                                           | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 16MHz       | 256KB    | 32KB    |
| [RedBearLab BLE Nano 2](../boards/nordicnrf52/redbear_blenano2.md#board-nordicnrf52-redbear-blenano2)                                               | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 512KB    | 64KB    |
| [RedBearLab Blend 2](../boards/nordicnrf52/redbear_blend2.md#board-nordicnrf52-redbear-blend2)                                                      | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 512KB    | 64KB    |
| [RedBearLab nRF51822](../boards/nordicnrf51/redBearLab.md#board-nordicnrf51-redbearlab)                                                             | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 16MHz       | 256KB    | 16KB    |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F413ZHT6   | 100MHz      | 1.50MB   | 320KB   |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F746NGH6   | 216MHz      | 1MB      | 320KB   |
| [ST B-G431B-ESC1 Discovery](../boards/ststm32/disco_b_g431b_esc1.md#board-ststm32-disco-b-g431b-esc1)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G431CBU6   | 170MHz      | 128KB    | 32KB    |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L475VGT6   | 80MHz       | 1MB      | 96KB    |
| [ST B-U585I-IOT02A Discovery](../boards/ststm32/disco_b_u585i_iot02a.md#board-ststm32-disco-b-u585i-iot02a)                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32U585AII6Q  | 160MHz      | 2MB      | 256KB   |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L072CZ     | 32MHz       | 192KB    | 20KB    |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F072RBT6   | 48MHz       | 128KB    | 16KB    |
| [ST NUCLEO-G031K8](../boards/ststm32/nucleo_g031k8.md#board-ststm32-nucleo-g031k8)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G031K8     | 64MHz       | 64KB     | 8KB     |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32C031C6T6   | 48MHz       | 32KB     | 12KB    |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32C071RBT6   | 48MHz       | 128KB    | 24KB    |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32C092RCT6   | 48MHz       | 256KB    | 30KB    |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F030R8T6   | 48MHz       | 64KB     | 8KB     |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F031K6T6   | 48MHz       | 32KB     | 4KB     |
| [ST Nucleo F042K6](../boards/ststm32/nucleo_f042k6.md#board-ststm32-nucleo-f042k6)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F042K6T6   | 48MHz       | 32KB     | 6KB     |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F072RBT6   | 48MHz       | 128KB    | 16KB    |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F091RCT6   | 48MHz       | 256KB    | 32KB    |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F103RBT6   | 72MHz       | 128KB    | 20KB    |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F207ZGT6   | 120MHz      | 1MB      | 128KB   |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F302R8T6   | 72MHz       | 64KB     | 16KB    |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F303K8T6   | 72MHz       | 64KB     | 12KB    |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F303RET6   | 72MHz       | 512KB    | 64KB    |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F401RET6   | 84MHz       | 512KB    | 96KB    |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F410RBT6   | 100MHz      | 128KB    | 32KB    |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F411RET6   | 100MHz      | 512KB    | 128KB   |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F429ZIT6   | 180MHz      | 2MB      | 192KB   |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F439ZIT6   | 180MHz      | 2MB      | 192KB   |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F446RET6   | 180MHz      | 512KB    | 128KB   |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F446ZET6   | 180MHz      | 512KB    | 128KB   |
| [ST Nucleo F722ZE](../boards/ststm32/nucleo_f722ze.md#board-ststm32-nucleo-f722ze)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F722ZET6   | 216MHz      | 512KB    | 256KB   |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F746ZGT6   | 216MHz      | 1MB      | 320KB   |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F756ZG     | 216MHz      | 1MB      | 320KB   |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F767ZIT6   | 216MHz      | 2MB      | 512KB   |
| [ST Nucleo G0B1RE](../boards/ststm32/nucleo_g0b1re.md#board-ststm32-nucleo-g0b1re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32G0B1RET6   | 64MHz       | 512KB    | 144KB   |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32H723ZGT6   | 550MHz      | 1MB      | 320KB   |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32H743ZIT6   | 400MHz      | 2MB      | 512KB   |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32H753ZIT6   | 400MHz      | 2MB      | 512KB   |
| [ST Nucleo L010RB](../boards/ststm32/nucleo_l010rb.md#board-ststm32-nucleo-l010rb)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L010RBT6   | 32MHz       | 128KB    | 20KB    |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L031K6T6   | 32MHz       | 32KB     | 8KB     |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L053R8T6   | 32MHz       | 64KB     | 8KB     |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L073RZ     | 32MHz       | 192KB    | 20KB    |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L152RET6   | 32MHz       | 512KB    | 80KB    |
| [ST Nucleo L412KB](../boards/ststm32/nucleo_l412kb.md#board-ststm32-nucleo-l412kb)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L412KBU6   | 80MHz       | 128KB    | 40KB    |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L412RBT6P  | 80MHz       | 128KB    | 40KB    |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L432KCU6   | 80MHz       | 256KB    | 64KB    |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L433RC     | 80MHz       | 256KB    | 64KB    |
| [ST Nucleo L452RE](../boards/ststm32/nucleo_l452re.md#board-ststm32-nucleo-l452re)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L452RET6   | 80MHz       | 512KB    | 160KB   |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L476RGT6   | 80MHz       | 1MB      | 96KB    |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L496ZGT6   | 80MHz       | 1MB      | 320KB   |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L496ZGT6P  | 80MHz       | 1MB      | 320KB   |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L4R5ZIT6   | 120MHz      | 2MB      | 640KB   |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L552ZET6   | 80MHz       | 512KB    | 192KB   |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32U575ZIT6Q  | 160MHz      | 2MB      | 768KB   |
| [ST Nucleo WL55JC](../boards/ststm32/nucleo_wl55jc.md#board-ststm32-nucleo-wl55jc)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32WL55JC     | 48MHz       | 256KB    | 64KB    |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32C011F6U6   | 48MHz       | 32KB     | 6KB     |
| [ST STM32C0316-DK Discovery Kit](../boards/ststm32/disco_c031c6.md#board-ststm32-disco-c031c6)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32C031C6T6   | 48MHz       | 32KB     | 12KB    |
| [ST STM32F0308DISCOVERY](../boards/ststm32/disco_f030r8.md#board-ststm32-disco-f030r8)                                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F030R8T6   | 48MHz       | 64KB     | 8KB     |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F303VCT6   | 72MHz       | 256KB    | 40KB    |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F407VGT6   | 168MHz      | 1MB      | 128KB   |
| [ST STM32L4+ Discovery kit IoT node](../boards/ststm32/disco_l4s5i_iot01a.md#board-ststm32-disco-l4s5i-iot01a)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32L4S5VIT6   | 80MHz       | 2MB      | 640KB   |
| [ST STM32VLDISCOVERY](../boards/ststm32/disco_f100rb.md#board-ststm32-disco-f100rb)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | STM32F100RBT6   | 24MHz       | 128KB    | 8KB     |
| [ST STM8S-DISCOVERY](../boards/ststm8/stm8sdisco.md#board-ststm8-stm8sdisco)                                                                        | [ST STM8](../platforms/ststm8.md#platform-ststm8)                | STM8S105C6T6    | 16MHz       | 32KB     | 2KB     |
| [Seeed Tiny BLE](../boards/nordicnrf51/seeedTinyBLE.md#board-nordicnrf51-seeedtinyble)                                                              | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | NRF51822        | 16MHz       | 256KB    | 16KB    |
| [TI FraunchPad MSP-EXP430FR5739LP](../boards/timsp430/lpmsp430fr5739.md#board-timsp430-lpmsp430fr5739)                                              | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR5739    | 16MHz       | 15.37KB  | 1KB     |
| [TI LaunchPad (Stellaris) w/ lm4f120 (80MHz)](../boards/titiva/lplm4f120h5qr.md#board-titiva-lplm4f120h5qr)                                         | [TI TIVA](../platforms/titiva.md#platform-titiva)                | LPLM4F120H5QR   | 80MHz       | 256KB    | 32KB    |
| [TI LaunchPad (Tiva C) w/ tm4c123 (80MHz)](../boards/titiva/lptm4c123gh6pm.md#board-titiva-lptm4c123gh6pm)                                          | [TI TIVA](../platforms/titiva.md#platform-titiva)                | LPTM4C123GH6PM  | 80MHz       | 256KB    | 32KB    |
| [TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)](../boards/titiva/lptm4c1294ncpdt.md#board-titiva-lptm4c1294ncpdt)                                       | [TI TIVA](../platforms/titiva.md#platform-titiva)                | LPTM4C1294NCPDT | 120MHz      | 1MB      | 256KB   |
| [TI LaunchPad MSP-EXP430F5529LP](../boards/timsp430/lpmsp430f5529.md#board-timsp430-lpmsp430f5529)                                                  | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430F5529     | 25MHz       | 47KB     | 8KB     |
| [TI LaunchPad MSP-EXP430FR2311LP](../boards/timsp430/lpmsp430fr2311.md#board-timsp430-lpmsp430fr2311)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR2311    | 16MHz       | 3.75KB   | 1KB     |
| [TI LaunchPad MSP-EXP430FR2355LP](../boards/timsp430/lpmsp430fr2355.md#board-timsp430-lpmsp430fr2355)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR2355    | 16MHz       | 32KB     | 4KB     |
| [TI LaunchPad MSP-EXP430FR2433LP](../boards/timsp430/lpmsp430fr2433.md#board-timsp430-lpmsp430fr2433)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR2433    | 8MHz        | 15KB     | 4KB     |
| [TI LaunchPad MSP-EXP430FR2476LP](../boards/timsp430/lpmsp430fr2476.md#board-timsp430-lpmsp430fr2476)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR2476    | 16MHz       | 64KB     | 8KB     |
| [TI LaunchPad MSP-EXP430FR4133LP](../boards/timsp430/lpmsp430fr4133.md#board-timsp430-lpmsp430fr4133)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR4133    | 8MHz        | 15KB     | 2KB     |
| [TI LaunchPad MSP-EXP430FR5969LP](../boards/timsp430/lpmsp430fr5969.md#board-timsp430-lpmsp430fr5969)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR5969    | 8MHz        | 47KB     | 2KB     |
| [TI LaunchPad MSP-EXP430FR5994LP](../boards/timsp430/lpmsp430fr5994.md#board-timsp430-lpmsp430fr5994)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR5994    | 16MHz       | 256KB    | 4KB     |
| [TI LaunchPad MSP-EXP430FR6989LP](../boards/timsp430/lpmsp430fr6989.md#board-timsp430-lpmsp430fr6989)                                               | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430FR6989    | 8MHz        | 47KB     | 2KB     |
| [TI LaunchPad MSP-EXP430G2 w/ MSP430G2231](../boards/timsp430/lpmsp430g2231.md#board-timsp430-lpmsp430g2231)                                        | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430G2231     | 1MHz        | 2KB      | 256B    |
| [TI LaunchPad MSP-EXP430G2 w/ MSP430G2452](../boards/timsp430/lpmsp430g2452.md#board-timsp430-lpmsp430g2452)                                        | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430G2452     | 16MHz       | 8KB      | 256B    |
| [TI LaunchPad MSP-EXP430G2553LP](../boards/timsp430/lpmsp430g2553.md#board-timsp430-lpmsp430g2553)                                                  | [TI MSP430](../platforms/timsp430.md#platform-timsp430)          | MSP430G2553     | 16MHz       | 16KB     | 512B    |
| [decaWave DWM1001 Module Development Board](../boards/nordicnrf52/dwm1001_dev.md#board-nordicnrf52-dwm1001-dev)                                     | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 512KB    | 64KB    |
| [u-blox EVK-NINA-B1](../boards/nordicnrf52/ublox_evk_nina_b1.md#board-nordicnrf52-ublox-evk-nina-b1)                                                | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | NRF52832        | 64MHz       | 512KB    | 64KB    |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                                                        | Platform                                                                | MCU            | Frequency   | Flash    | RAM      |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|----------------|-------------|----------|----------|
| [3D Printer Controller](../boards/ststm32/armed_v1.md#board-ststm32-armed-v1)                                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [3D Printer control board](../boards/ststm32/rumba32_f446ve.md#board-ststm32-rumba32-f446ve)                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F446RET6  | 180MHz      | 512KB    | 128KB    |
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [ACSIP S76S](../boards/ststm32/acsip_s76s.md#board-ststm32-acsip-s76s)                                                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L073RZ    | 32MHz       | 192KB    | 20KB     |
| [AI Thinker ESP32-CAM](../boards/espressif32/esp32cam.md#board-espressif32-esp32cam)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ALKS ESP32](../boards/espressif32/alksesp32.md#board-espressif32-alksesp32)                                                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ATmega128/A](../boards/atmelavr/ATmega128.md#board-atmelavr-atmega128)                                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA128      | 16MHz       | 128KB    | 4KB      |
| [ATmega1280](../boards/atmelavr/ATmega1280.md#board-atmelavr-atmega1280)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1280     | 16MHz       | 128KB    | 8KB      |
| [ATmega1281](../boards/atmelavr/ATmega1281.md#board-atmelavr-atmega1281)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1281     | 16MHz       | 128KB    | 8KB      |
| [ATmega1284](../boards/atmelavr/ATmega1284.md#board-atmelavr-atmega1284)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284     | 16MHz       | 128KB    | 16KB     |
| [ATmega1284P](../boards/atmelavr/ATmega1284P.md#board-atmelavr-atmega1284p)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 16MHz       | 128KB    | 16KB     |
| [ATmega16](../boards/atmelavr/ATmega16.md#board-atmelavr-atmega16)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA16       | 16MHz       | 16KB     | 1KB      |
| [ATmega164P/PA](../boards/atmelavr/ATmega164P.md#board-atmelavr-atmega164p)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA164P     | 16MHz       | 16KB     | 1KB      |
| [ATmega168/A](../boards/atmelavr/ATmega168.md#board-atmelavr-atmega168)                                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 16KB     | 1KB      |
| [ATmega168P/PA](../boards/atmelavr/ATmega168P.md#board-atmelavr-atmega168p)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168P     | 16MHz       | 16KB     | 1KB      |
| [ATmega2560](../boards/atmelavr/ATmega2560.md#board-atmelavr-atmega2560)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 256KB    | 8KB      |
| [ATmega324A](../boards/atmelavr/ATmega324A.md#board-atmelavr-atmega324a)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA324A     | 16MHz       | 32KB     | 2KB      |
| [ATmega324P](../boards/atmelavr/ATmega324P.md#board-atmelavr-atmega324p)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA324P     | 16MHz       | 32KB     | 2KB      |
| [ATmega324PA](../boards/atmelavr/ATmega324PA.md#board-atmelavr-atmega324pa)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA324PA    | 16MHz       | 32KB     | 2KB      |
| [ATmega328](../boards/atmelavr/ATmega328.md#board-atmelavr-atmega328)                                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328      | 16MHz       | 32KB     | 2KB      |
| [ATmega328P/PA](../boards/atmelavr/ATmega328P.md#board-atmelavr-atmega328p)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 32KB     | 2KB      |
| [ATmega48/A](../boards/atmelavr/ATmega48.md#board-atmelavr-atmega48)                                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA48       | 16MHz       | 4KB      | 512B     |
| [ATmega48P/PA](../boards/atmelavr/ATmega48P.md#board-atmelavr-atmega48p)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA48P      | 16MHz       | 4KB      | 512B     |
| [ATmega644P/PA](../boards/atmelavr/ATmega644P.md#board-atmelavr-atmega644p)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644P     | 16MHz       | 64KB     | 4KB      |
| [ATmega8/A](../boards/atmelavr/ATmega8.md#board-atmelavr-atmega8)                                                                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA8        | 16MHz       | 8KB      | 1KB      |
| [ATmega88/A](../boards/atmelavr/ATmega88.md#board-atmelavr-atmega88)                                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA88       | 16MHz       | 8KB      | 1KB      |
| [ATmega88P/PA](../boards/atmelavr/ATmega88P.md#board-atmelavr-atmega88p)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA88P      | 16MHz       | 8KB      | 1KB      |
| [ATtiny13](../boards/atmelavr/attiny13.md#board-atmelavr-attiny13)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY13       | 9MHz        | 1KB      | 64B      |
| [ATtiny13A](../boards/atmelavr/attiny13a.md#board-atmelavr-attiny13a)                                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY13A      | 9MHz        | 1KB      | 64B      |
| [AZ-Delivery ESP-32 Dev Kit C V4](../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 520KB    |
| [Adafruit BLM Badge](../boards/atmelsam/adafruit_blm_badge.md#board-atmelsam-adafruit-blm-badge)                                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Bluefruit Micro](../boards/atmelavr/bluefruitmicro.md#board-atmelavr-bluefruitmicro)                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Adafruit Bluefruit nRF52832 Feather](../boards/nordicnrf52/adafruit_feather_nrf52832.md#board-nordicnrf52-adafruit-feather-nrf52832)                       | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52832       | 64MHz       | 512KB    | 64KB     |
| [Adafruit CLUE nRF52840](../boards/nordicnrf52/adafruit_clue_nrf52840.md#board-nordicnrf52-adafruit-clue-nrf52840)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Adafruit Circuit Playground Classic](../boards/atmelavr/circuitplay_classic.md#board-atmelavr-circuitplay-classic)                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Adafruit Circuit Playground Express](../boards/atmelsam/adafruit_circuitplayground_m0.md#board-atmelsam-adafruit-circuitplayground-m0)                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Crickit M0](../boards/atmelsam/adafruit_crickit_m0.md#board-atmelsam-adafruit-crickit-m0)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit ESP32 Feather](../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Adafruit ESP32-S2 Feather Development Board](../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather 328P](../boards/atmelavr/feather328p.md#board-atmelavr-feather328p)                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [Adafruit Feather 32u4](../boards/atmelavr/feather32u4.md#board-atmelavr-feather32u4)                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Adafruit Feather Bluefruit Sense](../boards/nordicnrf52/adafruit_feather_nrf52840_sense.md#board-nordicnrf52-adafruit-feather-nrf52840-sense)              | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Adafruit Feather ESP32 V2](../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 8MB      | 320KB    |
| [Adafruit Feather ESP32-S2](../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather ESP32-S2 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather ESP32-S2 TFT](../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather ESP32-S3 No PSRAM](../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Adafruit Feather ESP32-S3 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather ESP32-S3 TFT](../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Feather M0](../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Feather M0 Express](../boards/atmelsam/adafruit_feather_m0_express.md#board-atmelsam-adafruit-feather-m0-express)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Feather M4 CAN](../boards/atmelsam/adafruit_feather_m4_can.md#board-atmelsam-adafruit-feather-m4-can)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAME51J19A     | 120MHz      | 496KB    | 192KB    |
| [Adafruit Feather M4 Express](../boards/atmelsam/adafruit_feather_m4.md#board-atmelsam-adafruit-feather-m4)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [Adafruit Feather nRF52840 Express](../boards/nordicnrf52/adafruit_feather_nrf52840.md#board-nordicnrf52-adafruit-feather-nrf52840)                         | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Adafruit Flora](../boards/atmelavr/flora8.md#board-atmelavr-flora8)                                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Adafruit FunHouse](../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Gemma](../boards/atmelavr/gemma.md#board-atmelavr-gemma)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY85       | 8MHz        | 8KB      | 512B     |
| [Adafruit Gemma M0](../boards/atmelsam/adafruit_gemma_m0.md#board-atmelsam-adafruit-gemma-m0)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Grand Central M4](../boards/atmelsam/adafruit_grandcentral_m4.md#board-atmelsam-adafruit-grandcentral-m4)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51P20A     | 120MHz      | 1MB      | 256KB    |
| [Adafruit Hallowing M0](../boards/atmelsam/adafruit_hallowing.md#board-atmelsam-adafruit-hallowing)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Hallowing M4](../boards/atmelsam/adafruit_hallowing_m4.md#board-atmelsam-adafruit-hallowing-m4)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 496KB    | 192KB    |
| [Adafruit ItsyBitsy 3V/8MHz](../boards/atmelavr/itsybitsy32u4_3V.md#board-atmelavr-itsybitsy32u4-3v)                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Adafruit ItsyBitsy 5V/16MHz](../boards/atmelavr/itsybitsy32u4_5V.md#board-atmelavr-itsybitsy32u4-5v)                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Adafruit ItsyBitsy ESP32](../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 8MB      | 320KB    |
| [Adafruit ItsyBitsy M0](../boards/atmelsam/adafruit_itsybitsy_m0.md#board-atmelsam-adafruit-itsybitsy-m0)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit ItsyBitsy M4](../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51G19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit LED Glasses Driver nRF52840](../boards/nordicnrf52/adafruit_ledglasses_nrf52840.md#board-nordicnrf52-adafruit-ledglasses-nrf52840)                | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 232KB    |
| [Adafruit MONSTER M4SK](../boards/atmelsam/adafruit_monster_m4sk.md#board-atmelsam-adafruit-monster-m4sk)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51G19A     | 120MHz      | 496KB    | 192KB    |
| [Adafruit MagTag 2.9](../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Matrix Portal M4](../boards/atmelsam/adafruit_matrix_portal_m4.md#board-atmelsam-adafruit-matrix-portal-m4)                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 496KB    | 192KB    |
| [Adafruit MatrixPortal ESP32-S3](../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Adafruit Metro](../boards/atmelavr/metro.md#board-atmelavr-metro)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Adafruit Metro ESP32-S2](../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit Metro ESP32-S3](../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [Adafruit Metro M0 Express](../boards/atmelsam/adafruit_metro_m0.md#board-atmelsam-adafruit-metro-m0)                                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Metro M4](../boards/atmelsam/adafruit_metro_m4.md#board-atmelsam-adafruit-metro-m4)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit Metro M4 AirLift Lite](../boards/atmelsam/adafruit_metro_m4_airliftlite.md#board-atmelsam-adafruit-metro-m4-airliftlite)                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit NeoKey Trinkey](../boards/atmelsam/adafruit_neokeytrinkey_m0.md#board-atmelsam-adafruit-neokeytrinkey-m0)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit NeoPixel Trinkey](../boards/atmelsam/adafruit_neotrinkey_m0.md#board-atmelsam-adafruit-neotrinkey-m0)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Pro Trinket 3V/12MHz (FTDI)](../boards/atmelavr/protrinket3ftdi.md#board-atmelavr-protrinket3ftdi)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 12MHz       | 28KB     | 2KB      |
| [Adafruit Pro Trinket 3V/12MHz (USB)](../boards/atmelavr/protrinket3.md#board-atmelavr-protrinket3)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 12MHz       | 28KB     | 2KB      |
| [Adafruit Pro Trinket 5V/16MHz (FTDI)](../boards/atmelavr/protrinket5ftdi.md#board-atmelavr-protrinket5ftdi)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 28KB     | 2KB      |
| [Adafruit Pro Trinket 5V/16MHz (USB)](../boards/atmelavr/protrinket5.md#board-atmelavr-protrinket5)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 28KB     | 2KB      |
| [Adafruit ProxLight Trinkey](../boards/atmelsam/adafruit_proxlighttrinkey_m0.md#board-atmelsam-adafruit-proxlighttrinkey-m0)                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit PyGamer Advance M4](../boards/atmelsam/adafruit_pygamer_advance_m4.md#board-atmelsam-adafruit-pygamer-advance-m4)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J20A     | 120MHz      | 1MB      | 256KB    |
| [Adafruit PyGamer M4 Express](../boards/atmelsam/adafruit_pygamer_m4.md#board-atmelsam-adafruit-pygamer-m4)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit PyPortal M4](../boards/atmelsam/adafruit_pyportal_m4.md#board-atmelsam-adafruit-pyportal-m4)                                                      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J20A     | 120MHz      | 1MB      | 256KB    |
| [Adafruit PyPortal M4 Titano](../boards/atmelsam/adafruit_pyportal_m4_titano.md#board-atmelsam-adafruit-pyportal-m4-titano)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J20A     | 120MHz      | 1MB      | 256KB    |
| [Adafruit QT Py ESP32](../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 8MB      | 320KB    |
| [Adafruit QT Py ESP32-C3](../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Adafruit QT Py ESP32-S2](../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Adafruit QT Py ESP32-S3 No PSRAM](../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Adafruit QT Py M0](../boards/atmelsam/adafruit_qt_py_m0.md#board-atmelsam-adafruit-qt-py-m0)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Qualia ESP32-S3 RGB666](../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [Adafruit Rotary Trinkey](../boards/atmelsam/adafruit_rotarytrinkey_m0.md#board-atmelsam-adafruit-rotarytrinkey-m0)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Slide Trinkey](../boards/atmelsam/adafruit_slidetrinkey_m0.md#board-atmelsam-adafruit-slidetrinkey-m0)                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit Trellis M4](../boards/atmelsam/adafruit_trellis_m4.md#board-atmelsam-adafruit-trellis-m4)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit Trinket 3V/8MHz](../boards/atmelavr/trinket3.md#board-atmelavr-trinket3)                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY85       | 8MHz        | 8KB      | 512B     |
| [Adafruit Trinket 5V/16MHz](../boards/atmelavr/trinket5.md#board-atmelavr-trinket5)                                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY85       | 16MHz       | 8KB      | 512B     |
| [Adafruit Trinket M0](../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit pIRkey](../boards/atmelsam/adafruit_pirkey.md#board-atmelsam-adafruit-pirkey)                                                                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [Adafruit pyBadge AirLift M4](../boards/atmelsam/adafruit_pybadge_airlift_m4.md#board-atmelsam-adafruit-pybadge-airlift-m4)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J20A     | 120MHz      | 1008KB   | 192KB    |
| [Adafruit pyBadge M4 Express](../boards/atmelsam/adafruit_pybadge_m4.md#board-atmelsam-adafruit-pybadge-m4)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J19A     | 120MHz      | 512KB    | 192KB    |
| [Adafruit pyCamera S3](../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [AfroFlight Rev5 (8MHz)](../boards/ststm32/afroflight_f103cb.md#board-ststm32-afroflight-f103cb)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103CBT6  | 72MHz       | 128KB    | 20KB     |
| [Ai-Thinker ESP-C3-M1-I-Kit](../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [AirM2M CORE ESP32C3](../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Alorium Hinj](../boards/atmelavr/alorium_hinj.md#board-atmelavr-alorium-hinj)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Alorium Sno](../boards/atmelavr/alorium_sno.md#board-atmelavr-alorium-sno)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Alorium XLR8](../boards/atmelavr/alorium_xlr8.md#board-atmelavr-alorium-xlr8)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Anarduino MiniWireless](../boards/atmelavr/miniwireless.md#board-atmelavr-miniwireless)                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Arduboy](../boards/atmelavr/arduboy.md#board-atmelavr-arduboy)                                                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduboy DevKit](../boards/atmelavr/arduboy_devkit.md#board-atmelavr-arduboy-devkit)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino BT ATmega168](../boards/atmelavr/btatmega168.md#board-atmelavr-btatmega168)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 14KB     | 1KB      |
| [Arduino BT ATmega328](../boards/atmelavr/btatmega328.md#board-atmelavr-btatmega328)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 28KB     | 2KB      |
| [Arduino Due (Programming Port)](../boards/atmelsam/due.md#board-atmelsam-due)                                                                              | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | AT91SAM3X8E    | 84MHz       | 512KB    | 96KB     |
| [Arduino Due (USB Native Port)](../boards/atmelsam/dueUSB.md#board-atmelsam-dueusb)                                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | AT91SAM3X8E    | 84MHz       | 512KB    | 96KB     |
| [Arduino Duemilanove or Diecimila ATmega168](../boards/atmelavr/diecimilaatmega168.md#board-atmelavr-diecimilaatmega168)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 14KB     | 1KB      |
| [Arduino Duemilanove or Diecimila ATmega328](../boards/atmelavr/diecimilaatmega328.md#board-atmelavr-diecimilaatmega328)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 30KB     | 2KB      |
| [Arduino Esplora](../boards/atmelavr/esplora.md#board-atmelavr-esplora)                                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Ethernet](../boards/atmelavr/ethernet.md#board-atmelavr-ethernet)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Arduino Fio](../boards/atmelavr/fio.md#board-atmelavr-fio)                                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 30KB     | 2KB      |
| [Arduino Giga R1 (M4 core)](../boards/ststm32/giga_r1_m4.md#board-ststm32-giga-r1-m4)                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Giga R1 (M7 core)](../boards/ststm32/giga_r1_m7.md#board-ststm32-giga-r1-m7)                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Industrial 101](../boards/atmelavr/chiwawa.md#board-atmelavr-chiwawa)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Leonardo](../boards/atmelavr/leonardo.md#board-atmelavr-leonardo)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Leonardo ETH](../boards/atmelavr/leonardoeth.md#board-atmelavr-leonardoeth)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino LilyPad ATmega168](../boards/atmelavr/lilypadatmega168.md#board-atmelavr-lilypadatmega168)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 8MHz        | 14KB     | 1KB      |
| [Arduino LilyPad ATmega328](../boards/atmelavr/lilypadatmega328.md#board-atmelavr-lilypadatmega328)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 30KB     | 2KB      |
| [Arduino LilyPad USB](../boards/atmelavr/LilyPadUSB.md#board-atmelavr-lilypadusb)                                                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Arduino M0](../boards/atmelsam/mzeroUSB.md#board-atmelsam-mzerousb)                                                                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino M0 Pro (Native USB Port)](../boards/atmelsam/mzeroproUSB.md#board-atmelsam-mzeroprousb)                                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR FOX 1200](../boards/atmelsam/mkrfox1200.md#board-atmelsam-mkrfox1200)                                                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR GSM 1400](../boards/atmelsam/mkrgsm1400.md#board-atmelsam-mkrgsm1400)                                                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR NB 1500](../boards/atmelsam/mkrnb1500.md#board-atmelsam-mkrnb1500)                                                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR WAN 1300](../boards/atmelsam/mkrwan1300.md#board-atmelsam-mkrwan1300)                                                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR WAN 1310](../boards/atmelsam/mkrwan1310.md#board-atmelsam-mkrwan1310)                                                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR WiFi 1010](../boards/atmelsam/mkrwifi1010.md#board-atmelsam-mkrwifi1010)                                                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR1000](../boards/atmelsam/mkr1000USB.md#board-atmelsam-mkr1000usb)                                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino MKRZERO](../boards/atmelsam/mkrzero.md#board-atmelsam-mkrzero)                                                                                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino Mega ADK](../boards/atmelavr/megaADK.md#board-atmelavr-megaadk)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 248KB    | 8KB      |
| [Arduino Mega or Mega 2560 ATmega1280](../boards/atmelavr/megaatmega1280.md#board-atmelavr-megaatmega1280)                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1280     | 16MHz       | 124KB    | 8KB      |
| [Arduino Mega or Mega 2560 ATmega2560 (Mega 2560)](../boards/atmelavr/megaatmega2560.md#board-atmelavr-megaatmega2560)                                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 248KB    | 8KB      |
| [Arduino Micro](../boards/atmelavr/micro.md#board-atmelavr-micro)                                                                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Mini ATmega168](../boards/atmelavr/miniatmega168.md#board-atmelavr-miniatmega168)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 14KB     | 1KB      |
| [Arduino Mini ATmega328](../boards/atmelavr/miniatmega328.md#board-atmelavr-miniatmega328)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 28KB     | 2KB      |
| [Arduino NG or older ATmega168](../boards/atmelavr/atmegangatmega168.md#board-atmelavr-atmegangatmega168)                                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 14KB     | 1KB      |
| [Arduino NG or older ATmega8](../boards/atmelavr/atmegangatmega8.md#board-atmelavr-atmegangatmega8)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA8        | 16MHz       | 7KB      | 1KB      |
| [Arduino Nano 33 BLE](../boards/nordicnrf52/nano33ble.md#board-nordicnrf52-nano33ble)                                                                       | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 960KB    | 256KB    |
| [Arduino Nano ATmega168](../boards/atmelavr/nanoatmega168.md#board-atmelavr-nanoatmega168)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 14KB     | 1KB      |
| [Arduino Nano ATmega328](../boards/atmelavr/nanoatmega328.md#board-atmelavr-nanoatmega328)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 30KB     | 2KB      |
| [Arduino Nano ATmega328 (New Bootloader)](../boards/atmelavr/nanoatmega328new.md#board-atmelavr-nanoatmega328new)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 30KB     | 2KB      |
| [Arduino Nano ESP32](../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32)                                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [Arduino Nano R4](../boards/renesas-ra/nano_r4.md#board-renesas-ra-nano-r4)                                                                                 | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | RA4M1          | 48MHz       | 256KB    | 32KB     |
| [Arduino Nano RP2040 Connect](../boards/raspberrypi/nanorp2040connect.md#board-raspberrypi-nanorp2040connect)                                               | [Raspberry Pi RP2040](../platforms/raspberrypi.md#platform-raspberrypi) | RP2040         | 133MHz      | 2MB      | 264KB    |
| [Arduino Nicla Vision](../boards/ststm32/nicla_vision.md#board-ststm32-nicla-vision)                                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Nicla Vision (M4 core)](../boards/ststm32/nicla_vision_m4.md#board-ststm32-nicla-vision-m4)                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Opta](../boards/ststm32/opta.md#board-ststm32-opta)                                                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Opta (M4 core)](../boards/ststm32/opta_m4.md#board-ststm32-opta-m4)                                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Portenta C33](../boards/renesas-ra/portenta_c33.md#board-renesas-ra-portenta-c33)                                                                  | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | R7FA6M5BH2CBG  | 200MHz      | 2MB      | 511.35KB |
| [Arduino Portenta H7 (M4 core)](../boards/ststm32/portenta_h7_m4.md#board-ststm32-portenta-h7-m4)                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 1MB      | 287.35KB |
| [Arduino Portenta H7 (M7 core)](../boards/ststm32/portenta_h7_m7.md#board-ststm32-portenta-h7-m7)                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H747XIH6  | 480MHz      | 768KB    | 511.35KB |
| [Arduino Pro or Pro Mini ATmega168 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega168.md#board-atmelavr-pro8mhzatmega168)                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 8MHz        | 14KB     | 1KB      |
| [Arduino Pro or Pro Mini ATmega168 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega168.md#board-atmelavr-pro16mhzatmega168)                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168      | 16MHz       | 14KB     | 1KB      |
| [Arduino Pro or Pro Mini ATmega328 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega328.md#board-atmelavr-pro8mhzatmega328)                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 30KB     | 2KB      |
| [Arduino Pro or Pro Mini ATmega328 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega328.md#board-atmelavr-pro16mhzatmega328)                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 30KB     | 2KB      |
| [Arduino Robot Control](../boards/atmelavr/robotControl.md#board-atmelavr-robotcontrol)                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Robot Motor](../boards/atmelavr/robotMotor.md#board-atmelavr-robotmotor)                                                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Tian](../boards/atmelsam/tian.md#board-atmelsam-tian)                                                                                              | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Arduino Uno](../boards/atmelavr/uno.md#board-atmelavr-uno)                                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Arduino Uno Mini](../boards/atmelavr/uno_mini.md#board-atmelavr-uno-mini)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Arduino Uno R4 Minima](../boards/renesas-ra/uno_r4_minima.md#board-renesas-ra-uno-r4-minima)                                                               | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | RA4M1          | 48MHz       | 256KB    | 32KB     |
| [Arduino Yun](../boards/atmelavr/yun.md#board-atmelavr-yun)                                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Yun Mini](../boards/atmelavr/yunmini.md#board-atmelavr-yunmini)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Zero (USB Native Port)](../boards/atmelsam/zeroUSB.md#board-atmelsam-zerousb)                                                                      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [ArtronShop ATD1.47-S3](../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)                                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [ArtronShop IOXESP32](../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)                                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ArtronShop IOXESP32PS](../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Aventen S3 Sync](../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [BPI-Leaf-S3](../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [BQ ZUM BT-328](../boards/atmelavr/zumbt328.md#board-atmelavr-zumbt328)                                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 28KB     | 2KB      |
| [BitWizard Raspduino](../boards/atmelavr/raspduino.md#board-atmelavr-raspduino)                                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 30KB     | 2KB      |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [Black STM32F407VG](../boards/ststm32/black_f407vg.md#board-ststm32-black-f407vg)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VGT6  | 168MHz      | 512KB    | 128KB    |
| [Black STM32F407ZE](../boards/ststm32/black_f407ze.md#board-ststm32-black-f407ze)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407ZET6  | 168MHz      | 512KB    | 128KB    |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [BlackPill F103C8](../boards/ststm32/blackpill_f103c8.md#board-ststm32-blackpill-f103c8)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C8T6  | 72MHz       | 64KB     | 20KB     |
| [BlackPill F103C8 (128k)](../boards/ststm32/blackpill_f103c8_128.md#board-ststm32-blackpill-f103c8-128)                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C8T6  | 72MHz       | 128KB    | 20KB     |
| [BlackPill F303CC](../boards/ststm32/robotdyn_blackpill_f303cc.md#board-ststm32-robotdyn-blackpill-f303cc)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F303CCT6  | 72MHz       | 256KB    | 40KB     |
| [Blinker WiFiduino32S3](../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Blinker WiFiduinoV2 (ESP32-C3)](../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3)                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Blue STM32F407VE Mini](../boards/ststm32/blue_f407ve_mini.md#board-ststm32-blue-f407ve-mini)                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [BluePill F103C6](../boards/ststm32/bluepill_f103c6.md#board-ststm32-bluepill-f103c6)                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C6T6  | 72MHz       | 32KB     | 10KB     |
| [BluePill F103C8](../boards/ststm32/bluepill_f103c8.md#board-ststm32-bluepill-f103c8)                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C8T6  | 72MHz       | 64KB     | 20KB     |
| [BluePill F103C8 (128k)](../boards/ststm32/bluepill_f103c8_128k.md#board-ststm32-bluepill-f103c8-128k)                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C8T6  | 72MHz       | 128KB    | 20KB     |
| [Blues Cygnet](../boards/ststm32/blues_cygnet.md#board-ststm32-blues-cygnet)                                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L433CCT6  | 80MHz       | 256KB    | 64KB     |
| [Blues Swan R5](../boards/ststm32/blues_swan_r5.md#board-ststm32-blues-swan-r5)                                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L4R5ZIY6  | 120MHz      | 2MB      | 640KB    |
| [BluesWireless Swan R5](../boards/ststm32/bw_swan_r5.md#board-ststm32-bw-swan-r5)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L4R5ZIY6  | 120MHz      | 2MB      | 640KB    |
| [Bluey nRF52832 IoT](../boards/nordicnrf52/bluey.md#board-nordicnrf52-bluey)                                                                                | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52832       | 64MHz       | 512KB    | 64KB     |
| [BluzDK](../boards/nordicnrf51/bluz_dk.md#board-nordicnrf51-bluz-dk)                                                                                        | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)        | NRF51822       | 32MHz       | 256KB    | 32KB     |
| [Calliope Mini v3](../boards/nordicnrf52/calliopemini_v3.md#board-nordicnrf52-calliopemini-v3)                                                              | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52833       | 64MHz       | 512KB    | 128KB    |
| [Cicada-L082CZ](../boards/ststm32/cicada_l082cz.md#board-ststm32-cicada-l082cz)                                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Circuit Playground Bluefruit](../boards/nordicnrf52/adafruit_cplaynrf52840.md#board-nordicnrf52-adafruit-cplaynrf52840)                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Connaxio’s Espoir](../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Controllino Maxi](../boards/atmelavr/controllino_maxi.md#board-atmelavr-controllino-maxi)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 248KB    | 8KB      |
| [Controllino Maxi Automation](../boards/atmelavr/controllino_maxi_automation.md#board-atmelavr-controllino-maxi-automation)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 248KB    | 8KB      |
| [Controllino Mega](../boards/atmelavr/controllino_mega.md#board-atmelavr-controllino-mega)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 248KB    | 8KB      |
| [Controllino Mini](../boards/atmelavr/controllino_mini.md#board-atmelavr-controllino-mini)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Core board F401RCT6](../boards/ststm32/coreboard_f401rc.md#board-ststm32-coreboard-f401rc)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401RCT6  | 84MHz       | 256KB    | 64KB     |
| [Cricket-L082CZ](../boards/ststm32/cricket_l082cz.md#board-ststm32-cricket-l082cz)                                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Cytron Maker Feather AIoT S3](../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [D-duino-32](../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [DFRobot Beetle ESP32-C3](../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [DFRobot Firebeetle 2 ESP32-E](../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [DFRobot Firebeetle 2 ESP32-S3](../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [DFRobot Romeo ESP32-S3](../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [DOIT ESP32 DEVKIT V1](../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [DOIT ESPduino32](../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Demo F030F4](../boards/ststm32/demo_f030f4.md#board-ststm32-demo-f030f4)                                                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F030F4P6  | 48MHz       | 16KB     | 4KB      |
| [Deneyap Kart](../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Deneyap Kart 1A](../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Deneyap Kart 1A v2](../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2)                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Deneyap Kart G](../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)                                                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Deneyap Mini](../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Deneyap Mini v2](../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Department of Alchemy MiniMain ESP32-S2](../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2)                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [DevEBox H743VITX](../boards/ststm32/devebox_h743vitx.md#board-ststm32-devebox-h743vitx)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H743VIT6  | 480MHz      | 2MB      | 512KB    |
| [DevEBox H750VBTX](../boards/ststm32/devebox_h750vbtx.md#board-ststm32-devebox-h750vbtx)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H750VBT6  | 480MHz      | 512KB    | 128KB    |
| [Digispark USB](../boards/atmelavr/digispark-tiny.md#board-atmelavr-digispark-tiny)                                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY85       | 16MHz       | 5.87KB   | 512B     |
| [Digistump DigiX](../boards/atmelsam/digix.md#board-atmelsam-digix)                                                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | AT91SAM3X8E    | 84MHz       | 512KB    | 96KB     |
| [Dongsen Tech Pocket 32](../boards/espressif32/pocket_32.md#board-espressif32-pocket-32)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ESP32 FM DevKit](../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ESP32 Pico Kit](../boards/espressif32/pico32.md#board-espressif32-pico32)                                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ESP32-S3 PowerFeather](../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [ESP32S3 CAM LCD](../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [ESP32vn IoT Uno](../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ESPectro32](../boards/espressif32/espectro32.md#board-espressif32-espectro32)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ESPino32](../boards/espressif32/espino32.md#board-espressif32-espino32)                                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Ebyte E77 Dev Board](../boards/ststm32/ebyte_e77_dev.md#board-ststm32-ebyte-e77-dev)                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WLE5CC    | 48MHz       | 256KB    | 64KB     |
| [Econode-L082CZ](../boards/ststm32/econode_l082cz.md#board-ststm32-econode-l082cz)                                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Electrosmith Daisy](../boards/ststm32/electrosmith_daisy.md#board-ststm32-electrosmith-daisy)                                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H750IBK6  | 400MHz      | 128KB    | 512KB    |
| [Electrosmith Daisy Patch SM](../boards/ststm32/electrosmith_daisy_patch_sm.md#board-ststm32-electrosmith-daisy-patch-sm)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H750IBK6  | 400MHz      | 128KB    | 512KB    |
| [Electrosmith Daisy Petal SM](../boards/ststm32/electrosmith_daisy_petal_sm.md#board-ststm32-electrosmith-daisy-petal-sm)                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H750IBK6  | 400MHz      | 128KB    | 512KB    |
| [Elektor LoRa Node Core F072C8 (128 kB)](../boards/ststm32/elektor_f072cb.md#board-ststm32-elektor-f072cb)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F072C8T6  | 48MHz       | 128KB    | 16KB     |
| [Elektor LoRa Node Core F072C8 (64 kB)](../boards/ststm32/elektor_f072c8.md#board-ststm32-elektor-f072c8)                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F072C8T6  | 48MHz       | 64KB     | 16KB     |
| [Engduino 3](../boards/atmelavr/engduinov3.md#board-atmelavr-engduinov3)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [EnviroDIY Mayfly](../boards/atmelavr/mayfly.md#board-atmelavr-mayfly)                                                                                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [EspinalLab ATMegaZero ESP32-S2](../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2)                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 16MB     | 320KB    |
| [Espressif ESP32 Dev Module](../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Espressif ESP32-C3-DevKitC-02](../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Espressif ESP32-C3-DevKitM-1](../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Espressif ESP32-S2-Saola-1](../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Espressif ESP32-S3-Box](../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [F407VG](../boards/ststm32/diymore_f407vgt.md#board-ststm32-diymore-f407vgt)                                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VGT6  | 168MHz      | 1MB      | 128KB    |
| [FK407M1](../boards/ststm32/fk407m1.md#board-ststm32-fk407m1)                                                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [FYSETC F6 V1.3](../boards/atmelavr/fysetc_f6_13.md#board-atmelavr-fysetc-f6-13)                                                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 252KB    | 8KB      |
| [FYSETC S6](../boards/ststm32/fysetc_s6.md#board-ststm32-fysetc-s6)                                                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F446VET6  | 168MHz      | 512KB    | 128KB    |
| [FireBeetle-ESP32](../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 16MB     | 520KB    |
| [Franzininho WiFi](../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Franzininho WiFi MSC](../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2)                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Freenove ESP32-Wrover](../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Frog Board ESP32](../boards/espressif32/frogboard.md#board-espressif32-frogboard)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Generic ATtiny2313](../boards/atmelavr/attiny2313.md#board-atmelavr-attiny2313)                                                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY2313     | 8MHz        | 2KB      | 128B     |
| [Generic ATtiny24](../boards/atmelavr/attiny24.md#board-atmelavr-attiny24)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY24       | 8MHz        | 2KB      | 128B     |
| [Generic ATtiny25](../boards/atmelavr/attiny25.md#board-atmelavr-attiny25)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY25       | 8MHz        | 2KB      | 128B     |
| [Generic ATtiny4313](../boards/atmelavr/attiny4313.md#board-atmelavr-attiny4313)                                                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY4313     | 8MHz        | 4KB      | 256B     |
| [Generic ATtiny44](../boards/atmelavr/attiny44.md#board-atmelavr-attiny44)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY44       | 8MHz        | 4KB      | 256B     |
| [Generic ATtiny45](../boards/atmelavr/attiny45.md#board-atmelavr-attiny45)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY45       | 8MHz        | 4KB      | 256B     |
| [Generic ATtiny84](../boards/atmelavr/attiny84.md#board-atmelavr-attiny84)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY84       | 8MHz        | 8KB      | 512B     |
| [Generic ATtiny85](../boards/atmelavr/attiny85.md#board-atmelavr-attiny85)                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATTINY85       | 8MHz        | 8KB      | 512B     |
| [Gnat-L082CZ](../boards/ststm32/gnat_l082cz.md#board-ststm32-gnat-l082cz)                                                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [Grasshopper-L082CZ](../boards/ststm32/grasshopper_l082cz.md#board-ststm32-grasshopper-l082cz)                                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L082CZY6  | 32MHz       | 192KB    | 20KB     |
| [HONEYLemon](../boards/espressif32/honeylemon.md#board-espressif32-honeylemon)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Heltec WiFi Kit 32 (V3)](../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Heltec WiFi LoRa 32](../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Heltec WiFi LoRa 32 (V2)](../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 8MB      | 320KB    |
| [Heltec WiFi LoRa 32 (V3)](../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3)                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Heltec Wireless Stick](../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 8MB      | 320KB    |
| [Hornbill ESP32 Dev](../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)                                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Hornbill ESP32 Minima](../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima)                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [IoTaaP Magnolia](../boards/espressif32/iotaap_magnolia.md#board-espressif32-iotaap-magnolia)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ItsyBitsy nRF52840 Express](../boards/nordicnrf52/adafruit_itsybitsy_nrf52840.md#board-nordicnrf52-adafruit-itsybitsy-nrf52840)                            | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Kinetic Dynamics Nebula S3](../boards/espressif32/nebulas3.md#board-espressif32-nebulas3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [LOGISENSES Senses Weizen](../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen)                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [LightBlue Bean](../boards/atmelavr/lightblue-bean.md#board-atmelavr-lightblue-bean)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [LightBlue Bean+](../boards/atmelavr/lightblue-beanplus.md#board-atmelavr-lightblue-beanplus)                                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [LightUp](../boards/atmelavr/lightup.md#board-atmelavr-lightup)                                                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Lilka v2](../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2)                                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [LilyGo T-Display-S3](../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [LilyGo T3-S3](../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [LilyGo T3-STM32](../boards/ststm32/lilygo_t3_stm32_v1.md#board-ststm32-lilygo-t3-stm32-v1)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WLE5CCU7  | 48MHz       | 256KB    | 64KB     |
| [Linino One](../boards/atmelavr/one.md#board-atmelavr-one)                                                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [LinkIt Smart 7688 Duo](../boards/atmelavr/smart7688.md#board-atmelavr-smart7688)                                                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [Lion:Bit Dev Board](../boards/espressif32/lionbit.md#board-espressif32-lionbit)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [LoRa32u4II (868-915MHz)](../boards/atmelavr/lora32u4II.md#board-atmelavr-lora32u4ii)                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [LowPowerLab MightyHat](../boards/atmelavr/mightyhat.md#board-atmelavr-mightyhat)                                                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31KB     | 2KB      |
| [LowPowerLab Moteino](../boards/atmelavr/moteino.md#board-atmelavr-moteino)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [LowPowerLab Moteino (8Mhz)](../boards/atmelavr/moteino8mhz.md#board-atmelavr-moteino8mhz)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [LowPowerLab MoteinoMEGA](../boards/atmelavr/moteinomega.md#board-atmelavr-moteinomega)                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 16MHz       | 127KB    | 16KB     |
| [M200 V2](../boards/ststm32/malyanm200_f070cb.md#board-ststm32-malyanm200-f070cb)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F070CBT6  | 48MHz       | 120KB    | 14.81KB  |
| [M300](../boards/ststm32/malyanm300_f070cb.md#board-ststm32-malyanm300-f070cb)                                                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F070CBT6  | 48MHz       | 120KB    | 14.81KB  |
| [M5Stack AtomS3](../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [M5Stack CoreS3](../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [M5Stack StampS3](../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [MH ET LIVE ESP32DevKIT](../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [MH ET LIVE ESP32MiniKit](../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit)                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [MKR Sharky](../boards/ststm32/mkr_sharky.md#board-ststm32-mkr-sharky)                                                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WB55CG    | 64MHz       | 512KB    | 192KB    |
| [MKR Vidor 4000](../boards/atmelsam/mkrvidor4000.md#board-atmelsam-mkrvidor4000)                                                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [MakerAsia KB32-FT](../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft)                                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Malyan M200 V1](../boards/ststm32/malyanm200_f103cb.md#board-ststm32-malyanm200-f103cb)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103CBT6  | 72MHz       | 120KB    | 20KB     |
| [Maple](../boards/ststm32/maple.md#board-ststm32-maple)                                                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RBT6  | 72MHz       | 108KB    | 17KB     |
| [Maple (RET6)](../boards/ststm32/maple_ret6.md#board-ststm32-maple-ret6)                                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RET6  | 72MHz       | 256KB    | 48KB     |
| [Maple Mini Bootloader 2.0](../boards/ststm32/maple_mini_b20.md#board-ststm32-maple-mini-b20)                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103CBT6  | 72MHz       | 120KB    | 20KB     |
| [Maple Mini Original](../boards/ststm32/maple_mini_origin.md#board-ststm32-maple-mini-origin)                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103CBT6  | 72MHz       | 108KB    | 20KB     |
| [Metro nRF52840 Express](../boards/nordicnrf52/adafruit_metro_nrf52840.md#board-nordicnrf52-adafruit-metro-nrf52840)                                        | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Microduino Core (Atmega168PA@16M,5V)](../boards/atmelavr/168pa16m.md#board-atmelavr-168pa16m)                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168P     | 16MHz       | 15.50KB  | 1KB      |
| [Microduino Core (Atmega168PA@8M,3.3V)](../boards/atmelavr/168pa8m.md#board-atmelavr-168pa8m)                                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA168P     | 8MHz        | 15.50KB  | 1KB      |
| [Microduino Core (Atmega328P@16M,5V)](../boards/atmelavr/328p16m.md#board-atmelavr-328p16m)                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Microduino Core (Atmega328P@8M,3.3V)](../boards/atmelavr/328p8m.md#board-atmelavr-328p8m)                                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [Microduino Core STM32 to Flash](../boards/ststm32/microduino32_flash.md#board-ststm32-microduino32-flash)                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103CBT6  | 72MHz       | 105.47KB | 20KB     |
| [Microduino Core USB (ATmega32U4@16M,5V)](../boards/atmelavr/32u416m.md#board-atmelavr-32u416m)                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [Microduino Core+ (ATmega1284P@16M,5V)](../boards/atmelavr/1284p16m.md#board-atmelavr-1284p16m)                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 16MHz       | 127KB    | 16KB     |
| [Microduino Core+ (ATmega1284P@8M,3.3V)](../boards/atmelavr/1284p8m.md#board-atmelavr-1284p8m)                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [Microduino Core+ (Atmega644PA@16M,5V)](../boards/atmelavr/644pa16m.md#board-atmelavr-644pa16m)                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644P     | 16MHz       | 63KB     | 4KB      |
| [Microduino Core+ (Atmega644PA@8M,3.3V)](../boards/atmelavr/644pa8m.md#board-atmelavr-644pa8m)                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644P     | 8MHz        | 63KB     | 4KB      |
| [Minitronics v2.0](../boards/atmelsam/minitronics20.md#board-atmelsam-minitronics20)                                                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21J18A     | 48MHz       | 256KB    | 32KB     |
| [Moteino M0](../boards/atmelsam/moteino_zero.md#board-atmelsam-moteino-zero)                                                                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [MotorGo Mini 1 (ESP32-S3)](../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1)                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Munich Labs RedPill ESP32-S3](../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [N2+](../boards/ststm32/netduino2plus.md#board-ststm32-netduino2plus)                                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [NANO 33 IoT](../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)                                                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Namino Arancio](../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Namino Rosso](../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [Node32s](../boards/espressif32/node32s.md#board-espressif32-node32s)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [NodeMCU-32S](../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [OLIMEX ESP32-DevKit-LiPo](../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo)                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [OLIMEX ESP32-EVB](../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [OLIMEX ESP32-GATEWAY](../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                                                                                   | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RBT6  | 72MHz       | 128KB    | 20KB     |
| [OSHChip](../boards/nordicnrf51/oshchip.md#board-nordicnrf51-oshchip)                                                                                       | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)        | NRF51822       | 32MHz       | 256KB    | 32KB     |
| [Olimex OLIMEXINO-STM32F3](../boards/ststm32/olimexino_stm32f3.md#board-ststm32-olimexino-stm32f3)                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F303RCT6  | 72MHz       | 256KB    | 40KB     |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RBT6  | 72MHz       | 128KB    | 20KB     |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [OpenEnergyMonitor emonPi](../boards/atmelavr/emonpi.md#board-atmelavr-emonpi)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 30KB     | 2KB      |
| [Original Prusa i3 MK3 Multi Material 2.0 Upgrade](../boards/atmelavr/prusa_mm_control.md#board-atmelavr-prusa-mm-control)                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [PYBSTICK26 Duino](../boards/ststm32/pybstick26_duino.md#board-ststm32-pybstick26-duino)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F072RB    | 48MHz       | 128KB    | 16KB     |
| [PYBStick 26 Pro](../boards/ststm32/pybstick26_pro.md#board-ststm32-pybstick26-pro)                                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F412RE    | 100MHz      | 512KB    | 256KB    |
| [PYBStick Lite 26](../boards/ststm32/pybstick26_lite.md#board-ststm32-pybstick26-lite)                                                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CEU6  | 84MHz       | 512KB    | 96KB     |
| [PYBStick Standard 26](../boards/ststm32/pybstick26_std.md#board-ststm32-pybstick26-std)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [PanStamp AVR](../boards/atmelavr/panStampAVR.md#board-atmelavr-panstampavr)                                                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [Particle Xenon](../boards/nordicnrf52/particle_xenon.md#board-nordicnrf52-particle-xenon)                                                                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [Piconomix PX-HER0](../boards/ststm32/piconomix_px_her0.md#board-ststm32-piconomix-px-her0)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L072RB    | 32MHz       | 128KB    | 20KB     |
| [Pololu A-Star 32U4](../boards/atmelavr/a-star32U4.md#board-atmelavr-a-star32u4)                                                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [PrntrBoard V2](../boards/ststm32/prntr_v2.md#board-ststm32-prntr-v2)                                                                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 512KB    | 128KB    |
| [Prusa RAMBo](../boards/atmelavr/prusa_rambo.md#board-atmelavr-prusa-rambo)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 252KB    | 8KB      |
| [Pycom LoPy](../boards/espressif32/lopy.md#board-espressif32-lopy)                                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Pycom LoPy4](../boards/espressif32/lopy4.md#board-espressif32-lopy4)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 1.25MB   |
| [Pycom WiPy3](../boards/espressif32/wipy3.md#board-espressif32-wipy3)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 1.25MB   |
| [Quirkbot](../boards/atmelavr/quirkbot.md#board-atmelavr-quirkbot)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker.md#board-ststm32-rak811-tracker)                                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L151RBT6  | 32MHz       | 128KB    | 16KB     |
| [RAK811 LoRa Tracker](../boards/ststm32/rak811_tracker_32.md#board-ststm32-rak811-tracker-32)                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L151RBT6  | 32MHz       | 128KB    | 32KB     |
| [RHF76 052](../boards/ststm32/rhf76_052.md#board-ststm32-rhf76-052)                                                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L051C8T6  | 32MHz       | 64KB     | 8KB      |
| [RYMCU ESP32-C3-DevKitM-1](../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [RYMCU ESP32-DevKitC](../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [RYMCU Nebula Pi F103VE (64k RAM. 512k Flash)](../boards/ststm32/rymcu_nebulapi_f103ve.md#board-ststm32-rymcu-nebulapi-f103ve)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VET6  | 72MHz       | 512KB    | 64KB     |
| [RYMCU STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/rymcu_f407ve.md#board-ststm32-rymcu-f407ve)                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 502.23KB | 128KB    |
| [Raspberry Pi Pico](../boards/raspberrypi/pico.md#board-raspberrypi-pico)                                                                                   | [Raspberry Pi RP2040](../platforms/raspberrypi.md#platform-raspberrypi) | RP2040         | 133MHz      | 2MB      | 264KB    |
| [Raytac MDBT50Q-RX Dongle](../boards/nordicnrf52/raytac_mdbt50q_rx.md#board-nordicnrf52-raytac-mdbt50q-rx)                                                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52840       | 64MHz       | 796KB    | 243KB    |
| [RedBearLab Blend](../boards/atmelavr/blend.md#board-atmelavr-blend)                                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [RedBearLab Blend Micro 3.3V/16MHz (overclock)](../boards/atmelavr/blendmicro16.md#board-atmelavr-blendmicro16)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [RedBearLab Blend Micro 3.3V/8MHz](../boards/atmelavr/blendmicro8.md#board-atmelavr-blendmicro8)                                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [RepRap RAMBo](../boards/atmelavr/reprap_rambo.md#board-atmelavr-reprap-rambo)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 252KB    | 8KB      |
| [SG-O AirMon](../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [SODAQ Autonomo](../boards/atmelsam/sodaq_autonomo.md#board-atmelsam-sodaq-autonomo)                                                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21J18A     | 48MHz       | 256KB    | 32KB     |
| [SODAQ ExpLoRer](../boards/atmelsam/sodaq_explorer.md#board-atmelsam-sodaq-explorer)                                                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21J18A     | 48MHz       | 256KB    | 32KB     |
| [SODAQ GaLoRa](../boards/atmelavr/sodaq_galora.md#board-atmelavr-sodaq-galora)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [SODAQ Mbili](../boards/atmelavr/sodaq_mbili.md#board-atmelavr-sodaq-mbili)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [SODAQ Moja](../boards/atmelavr/sodaq_moja.md#board-atmelavr-sodaq-moja)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [SODAQ Ndogo](../boards/atmelavr/sodaq_ndogo.md#board-atmelavr-sodaq-ndogo)                                                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [SODAQ ONE](../boards/atmelsam/sodaq_one.md#board-atmelsam-sodaq-one)                                                                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SODAQ SARA](../boards/atmelsam/sodaq_sara.md#board-atmelsam-sodaq-sara)                                                                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21J18A     | 48MHz       | 256KB    | 32KB     |
| [SODAQ SFF](../boards/atmelsam/sodaq_sff.md#board-atmelsam-sodaq-sff)                                                                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SODAQ Tatu](../boards/atmelavr/sodaq_tatu.md#board-atmelavr-sodaq-tatu)                                                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [SQFMI Watchy v2.0](../boards/espressif32/watchy.md#board-espressif32-watchy)                                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ST Nucleo H563ZI](../boards/ststm32/nucleo_h563zi.md#board-ststm32-nucleo-h563zi)                                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H563ZIT6U | 250MHz      | 2MB      | 640KB    |
| [ST STM32G0316-DISCO](../boards/ststm32/disco_g031j6.md#board-ststm32-disco-g031j6)                                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32G031J6    | 64MHz       | 32KB     | 8KB      |
| [ST STM8S003F3 chip](../boards/ststm8/stm8s003f3.md#board-ststm8-stm8s003f3)                                                                                | [ST STM8](../platforms/ststm8.md#platform-ststm8)                       | STM8S003F3P6   | 16MHz       | 8KB      | 1KB      |
| [ST STM8S103F3 Breakout Board](../boards/ststm8/stm8sblue.md#board-ststm8-stm8sblue)                                                                        | [ST STM8](../platforms/ststm8.md#platform-ststm8)                       | STM8S103F3P6   | 16MHz       | 8KB      | 1KB      |
| [ST STM8S105K4T6 Breakout Board](../boards/ststm8/stm8sblack.md#board-ststm8-stm8sblack)                                                                    | [ST STM8](../platforms/ststm8.md#platform-ststm8)                       | STM8S105K4T6   | 16MHz       | 16KB     | 2KB      |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F103C4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103C4.md#board-ststm32-genericstm32f103c4)                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C4T6  | 72MHz       | 16KB     | 6KB      |
| [STM32F103C6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103C6.md#board-ststm32-genericstm32f103c6)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C6T6  | 72MHz       | 32KB     | 10KB     |
| [STM32F103C8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103C8.md#board-ststm32-genericstm32f103c8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103C8T6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103CB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103CB.md#board-ststm32-genericstm32f103cb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103CBT6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103R4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103R4.md#board-ststm32-genericstm32f103r4)                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103R4T6  | 72MHz       | 16KB     | 6KB      |
| [STM32F103R6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103R6.md#board-ststm32-genericstm32f103r6)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103R6T6  | 72MHz       | 32KB     | 10KB     |
| [STM32F103R8 (20k RAM. 64 Flash)](../boards/ststm32/genericSTM32F103R8.md#board-ststm32-genericstm32f103r8)                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103R8T6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103RB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103RB.md#board-ststm32-genericstm32f103rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RBT6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103RC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103RC.md#board-ststm32-genericstm32f103rc)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RCT6  | 72MHz       | 256KB    | 48KB     |
| [STM32F103RD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103RD.md#board-ststm32-genericstm32f103rd)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RDT6  | 72MHz       | 384KB    | 64KB     |
| [STM32F103RE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103RE.md#board-ststm32-genericstm32f103re)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RET6  | 72MHz       | 512KB    | 64KB     |
| [STM32F103RF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103RF.md#board-ststm32-genericstm32f103rf)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RFT6  | 72MHz       | 768KB    | 96KB     |
| [STM32F103RG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103RG.md#board-ststm32-genericstm32f103rg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RGT6  | 72MHz       | 1MB      | 96KB     |
| [STM32F103T4 (6k RAM. 16k Flash)](../boards/ststm32/genericSTM32F103T4.md#board-ststm32-genericstm32f103t4)                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103T4U6  | 72MHz       | 16KB     | 6KB      |
| [STM32F103T6 (10k RAM. 32k Flash)](../boards/ststm32/genericSTM32F103T6.md#board-ststm32-genericstm32f103t6)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103T6U6  | 72MHz       | 32KB     | 10KB     |
| [STM32F103T8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103T8.md#board-ststm32-genericstm32f103t8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103T8U6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103TB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103TB.md#board-ststm32-genericstm32f103tb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103TBU6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103V8 (20k RAM. 64k Flash)](../boards/ststm32/genericSTM32F103V8.md#board-ststm32-genericstm32f103v8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103V8T6  | 72MHz       | 64KB     | 20KB     |
| [STM32F103VB (20k RAM. 128k Flash)](../boards/ststm32/genericSTM32F103VB.md#board-ststm32-genericstm32f103vb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VBT6  | 72MHz       | 128KB    | 20KB     |
| [STM32F103VC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103VC.md#board-ststm32-genericstm32f103vc)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VCT6  | 72MHz       | 256KB    | 48KB     |
| [STM32F103VD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103VD.md#board-ststm32-genericstm32f103vd)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VDT6  | 72MHz       | 384KB    | 64KB     |
| [STM32F103VE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103VE.md#board-ststm32-genericstm32f103ve)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VET6  | 72MHz       | 512KB    | 64KB     |
| [STM32F103VF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103VF.md#board-ststm32-genericstm32f103vf)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VFT6  | 72MHz       | 768KB    | 96KB     |
| [STM32F103VG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103VG.md#board-ststm32-genericstm32f103vg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103VGT6  | 72MHz       | 1MB      | 96KB     |
| [STM32F103ZC (48k RAM. 256k Flash)](../boards/ststm32/genericSTM32F103ZC.md#board-ststm32-genericstm32f103zc)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZCT6  | 72MHz       | 256KB    | 48KB     |
| [STM32F103ZD (64k RAM. 384k Flash)](../boards/ststm32/genericSTM32F103ZD.md#board-ststm32-genericstm32f103zd)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZDT6  | 72MHz       | 384KB    | 64KB     |
| [STM32F103ZE (64k RAM. 512k Flash)](../boards/ststm32/genericSTM32F103ZE.md#board-ststm32-genericstm32f103ze)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZET6  | 72MHz       | 512KB    | 64KB     |
| [STM32F103ZF (96k RAM. 768k Flash)](../boards/ststm32/genericSTM32F103ZF.md#board-ststm32-genericstm32f103zf)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZFT6  | 72MHz       | 768KB    | 96KB     |
| [STM32F103ZG (96k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F103ZG.md#board-ststm32-genericstm32f103zg)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZGT6  | 72MHz       | 1MB      | 96KB     |
| [STM32F401CB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401CB.md#board-ststm32-genericstm32f401cb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CBU6  | 84MHz       | 128KB    | 64KB     |
| [STM32F401CC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401CC.md#board-ststm32-genericstm32f401cc)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CCU6  | 84MHz       | 256KB    | 64KB     |
| [STM32F401CD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401CD.md#board-ststm32-genericstm32f401cd)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CDU6  | 84MHz       | 384KB    | 96KB     |
| [STM32F401CE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401CE.md#board-ststm32-genericstm32f401ce)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CEU6  | 84MHz       | 512KB    | 96KB     |
| [STM32F401RB (64k RAM. 128k Flash)](../boards/ststm32/genericSTM32F401RB.md#board-ststm32-genericstm32f401rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401RBT6  | 84MHz       | 128KB    | 64KB     |
| [STM32F401RC (64k RAM. 256k Flash)](../boards/ststm32/genericSTM32F401RC.md#board-ststm32-genericstm32f401rc)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401RCT6  | 84MHz       | 256KB    | 64KB     |
| [STM32F401RD (96k RAM. 384k Flash)](../boards/ststm32/genericSTM32F401RD.md#board-ststm32-genericstm32f401rd)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401RDT6  | 84MHz       | 384KB    | 96KB     |
| [STM32F401RE (96k RAM. 512k Flash)](../boards/ststm32/genericSTM32F401RE.md#board-ststm32-genericstm32f401re)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401RET6  | 84MHz       | 512KB    | 96KB     |
| [STM32F405RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F405RG.md#board-ststm32-genericstm32f405rg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F407IG (192k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407IGT6.md#board-ststm32-genericstm32f407igt6)                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407IGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/genericSTM32F407VET6.md#board-ststm32-genericstm32f407vet6)                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VET6  | 168MHz      | 502.23KB | 128KB    |
| [STM32F407VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F407VGT6.md#board-ststm32-genericstm32f407vgt6)                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407VGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F410C8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410C8.md#board-ststm32-genericstm32f410c8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F410C8T6  | 100MHz      | 64KB     | 32KB     |
| [STM32F410CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410CB.md#board-ststm32-genericstm32f410cb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F410CBT6  | 100MHz      | 128KB    | 32KB     |
| [STM32F410R8 (32k RAM. 64k Flash)](../boards/ststm32/genericSTM32F410R8.md#board-ststm32-genericstm32f410r8)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F410R8T6  | 100MHz      | 64KB     | 32KB     |
| [STM32F410RB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32F410RB.md#board-ststm32-genericstm32f410rb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F410RBT6  | 100MHz      | 128KB    | 32KB     |
| [STM32F411CC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411CC.md#board-ststm32-genericstm32f411cc)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411CCU6  | 100MHz      | 256KB    | 128KB    |
| [STM32F411CE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411CE.md#board-ststm32-genericstm32f411ce)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [STM32F411RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F411RC.md#board-ststm32-genericstm32f411rc)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411RCT6  | 100MHz      | 256KB    | 128KB    |
| [STM32F411RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F411RE.md#board-ststm32-genericstm32f411re)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411RET6  | 100MHz      | 512KB    | 128KB    |
| [STM32F412CE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412CE.md#board-ststm32-genericstm32f412ce)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F412CEU6  | 100MHz      | 512KB    | 256KB    |
| [STM32F412CG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412CG.md#board-ststm32-genericstm32f412cg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F412CGU6  | 100MHz      | 1MB      | 256KB    |
| [STM32F412RE (256k RAM. 512k Flash)](../boards/ststm32/genericSTM32F412RE.md#board-ststm32-genericstm32f412re)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F412RET6  | 100MHz      | 512KB    | 256KB    |
| [STM32F412RG (256k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F412RG.md#board-ststm32-genericstm32f412rg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F412RGT6  | 100MHz      | 1MB      | 256KB    |
| [STM32F413CG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413CG.md#board-ststm32-genericstm32f413cg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F413CGU6  | 100MHz      | 1MB      | 320KB    |
| [STM32F413CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413CH.md#board-ststm32-genericstm32f413ch)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F413CHU6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F413RG (320k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F413RG.md#board-ststm32-genericstm32f413rg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F413RGT6  | 100MHz      | 1MB      | 320KB    |
| [STM32F413RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F413RH.md#board-ststm32-genericstm32f413rh)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F413RHT6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F415RG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F415RG.md#board-ststm32-genericstm32f415rg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F415RGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F417VE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F417VE.md#board-ststm32-genericstm32f417ve)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F417VET6  | 168MHz      | 512KB    | 128KB    |
| [STM32F417VG (128k RAM. 1024k Flash)](../boards/ststm32/genericSTM32F417VG.md#board-ststm32-genericstm32f417vg)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F417VGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32F423CH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423CH.md#board-ststm32-genericstm32f423ch)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F423CHU6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F423RH (320k RAM. 1536k Flash)](../boards/ststm32/genericSTM32F423RH.md#board-ststm32-genericstm32f423rh)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F423RHT6  | 100MHz      | 1.50MB   | 320KB    |
| [STM32F446RC (128k RAM. 256k Flash)](../boards/ststm32/genericSTM32F446RC.md#board-ststm32-genericstm32f446rc)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F446RCT6  | 180MHz      | 256KB    | 128KB    |
| [STM32F446RE (128k RAM. 512k Flash)](../boards/ststm32/genericSTM32F446RE.md#board-ststm32-genericstm32f446re)                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F446RET6  | 180MHz      | 512KB    | 128KB    |
| [STM32F4Stamp F405](../boards/ststm32/stm32f4stamp.md#board-ststm32-stm32f4stamp)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [STM32G431CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32G431CB.md#board-ststm32-genericstm32g431cb)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32G431CBU6  | 170MHz      | 128KB    | 32KB     |
| [STM32H750VBT6 (1024k RAM. 128k Flash)](../boards/ststm32/genericSTM32H750VB.md#board-ststm32-genericstm32h750vb)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H750VBT6  | 480MHz      | 128KB    | 512KB    |
| [STorM32 BGC v1.31 RC](../boards/ststm32/storm32_v1_31_rc.md#board-ststm32-storm32-v1-31-rc)                                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103RCT6  | 72MHz       | 256KB    | 48KB     |
| [SainSmart Due (Programming Port)](../boards/atmelsam/sainSmartDue.md#board-atmelsam-sainsmartdue)                                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | AT91SAM3X8E    | 84MHz       | 512KB    | 96KB     |
| [SainSmart Due (USB Native Port)](../boards/atmelsam/sainSmartDueUSB.md#board-atmelsam-sainsmartdueusb)                                                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | AT91SAM3X8E    | 84MHz       | 512KB    | 96KB     |
| [Sanguino ATmega1284p (16MHz)](../boards/atmelavr/sanguino_atmega1284p.md#board-atmelavr-sanguino-atmega1284p)                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 16MHz       | 127KB    | 16KB     |
| [Sanguino ATmega1284p (8MHz)](../boards/atmelavr/sanguino_atmega1284_8m.md#board-atmelavr-sanguino-atmega1284-8m)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 8MHz        | 127KB    | 16KB     |
| [Sanguino ATmega644 or ATmega644A (16 MHz)](../boards/atmelavr/sanguino_atmega644.md#board-atmelavr-sanguino-atmega644)                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644      | 16MHz       | 63KB     | 4KB      |
| [Sanguino ATmega644 or ATmega644A (8 MHz)](../boards/atmelavr/sanguino_atmega644_8m.md#board-atmelavr-sanguino-atmega644-8m)                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644      | 8MHz        | 63KB     | 4KB      |
| [Sanguino ATmega644P or ATmega644PA (16 MHz)](../boards/atmelavr/sanguino_atmega644p.md#board-atmelavr-sanguino-atmega644p)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644P     | 16MHz       | 63KB     | 4KB      |
| [Sanguino ATmega644P or ATmega644PA (8 MHz)](../boards/atmelavr/sanguino_atmega644p_8m.md#board-atmelavr-sanguino-atmega644p-8m)                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA644P     | 8MHz        | 63KB     | 4KB      |
| [Seeed Studio Edgebox-ESP-100](../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [Seeed Studio XIAO ESP32C3](../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Seeed Studio XIAO ESP32S3](../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [SeeedStudio LoRa E5 Dev Board](../boards/ststm32/lora_e5_dev_board.md#board-ststm32-lora-e5-dev-board)                                                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WLE5JC    | 48MHz       | 256KB    | 64KB     |
| [SeeedStudio LoRa-E5 mini](../boards/ststm32/lora_e5_mini.md#board-ststm32-lora-e5-mini)                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WLE5JC    | 48MHz       | 256KB    | 64KB     |
| [Seeeduino](../boards/atmelavr/seeeduino.md#board-atmelavr-seeeduino)                                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Seeeduino Femto M0](../boards/atmelsam/seeed_femto.md#board-atmelsam-seeed-femto)                                                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Seeeduino LoRaWAN](../boards/atmelsam/seeeduino_lorawan.md#board-atmelsam-seeeduino-lorawan)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Seeeduino Wio Lite MG126](../boards/atmelsam/seeed_wio_lite_mg126.md#board-atmelsam-seeed-wio-lite-mg126)                                                  | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Seeeduino Wio Terminal](../boards/atmelsam/seeed_wio_terminal.md#board-atmelsam-seeed-wio-terminal)                                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51P19A     | 120MHz      | 496KB    | 192KB    |
| [Seeeduino XIAO](../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao)                                                                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [Seeeduino Zero](../boards/atmelsam/seeed_zero.md#board-atmelsam-seeed-zero)                                                                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SensorTile.box](../boards/ststm32/steval_mksboxv1.md#board-ststm32-steval-mksboxv1)                                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L4R9ZI    | 120MHz      | 2MB      | 640KB    |
| [Sigma IC AGAFIA SG0](../boards/ststm32/agafia_sg0.md#board-ststm32-agafia-sg0)                                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32G071RBT6  | 64MHz       | 128KB    | 36KB     |
| [Silicognition wESP32](../boards/espressif32/wesp32.md#board-espressif32-wesp32)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Sino:Bit](../boards/nordicnrf51/Sinobit.md#board-nordicnrf51-sinobit)                                                                                      | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)        | NRF51822       | 32MHz       | 256KB    | 32KB     |
| [Smart Bee Data Logger](../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger)                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Smart Bee Motion](../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Smart Bee Motion Mini](../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini)                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Smart Bee Motion S3](../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Smart Bee S3](../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [SparkFun 9DoF Razor IMU M0](../boards/atmelsam/sparkfun_samd21_9dof.md#board-atmelsam-sparkfun-samd21-9dof)                                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SparkFun ATmega128RFA1 Dev Board](../boards/atmelavr/sparkfun_satmega128rfa1.md#board-atmelavr-sparkfun-satmega128rfa1)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA128RFA1  | 16MHz       | 124KB    | 16KB     |
| [SparkFun Digital Sandbox](../boards/atmelavr/sparkfun_digitalsandbox.md#board-atmelavr-sparkfun-digitalsandbox)                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [SparkFun ESP32 IoT RedBoard](../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [SparkFun ESP32 Thing](../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [SparkFun ESP32 Thing Plus](../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus)                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 16MB     | 320KB    |
| [SparkFun ESP32 Thing Plus C](../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 16MB     | 320KB    |
| [SparkFun ESP32-S2 Thing Plus](../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [SparkFun Fio V3 3.3V/8MHz](../boards/atmelavr/sparkfun_fiov3.md#board-atmelavr-sparkfun-fiov3)                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [SparkFun LoRa Gateway 1-Channel](../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [SparkFun Makey Makey](../boards/atmelavr/sparkfun_makeymakey.md#board-atmelavr-sparkfun-makeymakey)                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [SparkFun Mega Pro 3.3V/8MHz](../boards/atmelavr/sparkfun_megapro8MHz.md#board-atmelavr-sparkfun-megapro8mhz)                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 8MHz        | 252KB    | 8KB      |
| [SparkFun Mega Pro 5V/16MHz](../boards/atmelavr/sparkfun_megapro16MHz.md#board-atmelavr-sparkfun-megapro16mhz)                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 16MHz       | 248KB    | 8KB      |
| [SparkFun Mega Pro Mini 3.3V](../boards/atmelavr/sparkfun_megamini.md#board-atmelavr-sparkfun-megamini)                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA2560     | 8MHz        | 252KB    | 8KB      |
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405)                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F405RGT6  | 168MHz      | 1MB      | 128KB    |
| [SparkFun MicroMod Teensy](../boards/teensy/teensymm.md#board-teensy-teensymm)                                                                              | [Teensy](../platforms/teensy.md#platform-teensy)                        | IMXRT1062      | 600MHz      | 7.75MB   | 512KB    |
| [SparkFun MicroView](../boards/atmelavr/uview.md#board-atmelavr-uview)                                                                                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [SparkFun Pro Micro 3.3V/8MHz](../boards/atmelavr/sparkfun_promicro8.md#board-atmelavr-sparkfun-promicro8)                                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [SparkFun Pro Micro 5V/16MHz](../boards/atmelavr/sparkfun_promicro16.md#board-atmelavr-sparkfun-promicro16)                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [SparkFun Qduino Mini](../boards/atmelavr/sparkfun_qduinomini.md#board-atmelavr-sparkfun-qduinomini)                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 8MHz        | 28KB     | 2.50KB   |
| [SparkFun Qwiic Micro](../boards/atmelsam/sparkfun_qwiic_micro_samd21e.md#board-atmelsam-sparkfun-qwiic-micro-samd21e)                                      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21E18A     | 48MHz       | 256KB    | 32KB     |
| [SparkFun RedBoard](../boards/atmelavr/sparkfun_redboard.md#board-atmelavr-sparkfun-redboard)                                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [SparkFun RedBoard Turbo](../boards/atmelsam/sparkfun_redboard_turbo.md#board-atmelsam-sparkfun-redboard-turbo)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SparkFun SAMD21 Dev Breakout](../boards/atmelsam/sparkfun_samd21_dev_usb.md#board-atmelsam-sparkfun-samd21-dev-usb)                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SparkFun SAMD21 Mini Breakout](../boards/atmelsam/sparkfun_samd21_mini_usb.md#board-atmelsam-sparkfun-samd21-mini-usb)                                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SparkFun SAMD21 Pro RF](../boards/atmelsam/sparkfun_samd21_proRF.md#board-atmelsam-sparkfun-samd21-prorf)                                                  | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [SparkFun SAMD51 MicroMod](../boards/atmelsam/sparkfun_samd51_micromod.md#board-atmelsam-sparkfun-samd51-micromod)                                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J20A     | 120MHz      | 496KB    | 192KB    |
| [SparkFun SAMD51 Thing Plus](../boards/atmelsam/sparkfun_samd51_thing_plus.md#board-atmelsam-sparkfun-samd51-thing-plus)                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD51J20A     | 120MHz      | 496KB    | 192KB    |
| [SparkFun Serial 7-Segment Display](../boards/atmelavr/sparkfun_serial7seg.md#board-atmelavr-sparkfun-serial7seg)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 31.50KB  | 2KB      |
| [Sparky V1 F303](../boards/ststm32/sparky_v1.md#board-ststm32-sparky-v1)                                                                                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F303CCT6  | 72MHz       | 256KB    | 40KB     |
| [SpellFoundry Sleepy Pi 2](../boards/atmelavr/sleepypi.md#board-atmelavr-sleepypi)                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 30KB     | 2KB      |
| [TAMC DPU ESP32](../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 8MB      | 320KB    |
| [TAMC Termod S3](../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [TTGO LoRa32-OLED V1](../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [TTGO LoRa32-OLED V2](../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [TTGO LoRa32-OLED v2.1.6](../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [TTGO T-Beam](../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 1.25MB   |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [TTGO T1](../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [TTGO T7 V1.4 Mini32](../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 1.25MB   |
| [Taida Century nRF52 mini board](../boards/nordicnrf52/stct_nrf52_minidev.md#board-nordicnrf52-stct-nrf52-minidev)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52832       | 64MHz       | 512KB    | 64KB     |
| [Talk2 Whisper Node](../boards/atmelavr/whispernode.md#board-atmelavr-whispernode)                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [Teensy 3.1 / 3.2](../boards/teensy/teensy31.md#board-teensy-teensy31)                                                                                      | [Teensy](../platforms/teensy.md#platform-teensy)                        | MK20DX256      | 72MHz       | 256KB    | 64KB     |
| [Teensy 3.5](../boards/teensy/teensy35.md#board-teensy-teensy35)                                                                                            | [Teensy](../platforms/teensy.md#platform-teensy)                        | MK64FX512      | 120MHz      | 512KB    | 255.99KB |
| [Teensy 3.6](../boards/teensy/teensy36.md#board-teensy-teensy36)                                                                                            | [Teensy](../platforms/teensy.md#platform-teensy)                        | MK66FX1M0      | 180MHz      | 1MB      | 256KB    |
| [Teensy 4.0](../boards/teensy/teensy40.md#board-teensy-teensy40)                                                                                            | [Teensy](../platforms/teensy.md#platform-teensy)                        | IMXRT1062      | 600MHz      | 1.94MB   | 512KB    |
| [Teensy 4.1](../boards/teensy/teensy41.md#board-teensy-teensy41)                                                                                            | [Teensy](../platforms/teensy.md#platform-teensy)                        | IMXRT1062      | 600MHz      | 7.75MB   | 512KB    |
| [Teensy LC](../boards/teensy/teensylc.md#board-teensy-teensylc)                                                                                             | [Teensy](../platforms/teensy.md#platform-teensy)                        | MKL26Z64       | 48MHz       | 62KB     | 8KB      |
| [The Things Uno](../boards/atmelavr/the_things_uno.md#board-atmelavr-the-things-uno)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [ThunderPack v1.0](../boards/ststm32/thunder_pack.md#board-ststm32-thunder-pack)                                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32L072KZ    | 32MHz       | 192KB    | 20KB     |
| [ThunderPack v1.1+](../boards/ststm32/thunder_pack_f411.md#board-ststm32-thunder-pack-f411)                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [Tiny STM103T](../boards/ststm32/hy_tinystm103tb.md#board-ststm32-hy-tinystm103tb)                                                                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103TBU6  | 72MHz       | 128KB    | 20KB     |
| [TinyCircuits TinyDuino Processor Board](../boards/atmelavr/tinyduino.md#board-atmelavr-tinyduino)                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 30KB     | 2KB      |
| [TinyCircuits TinyLily Mini Processor](../boards/atmelavr/tinylily.md#board-atmelavr-tinylily)                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 8MHz        | 30KB     | 2KB      |
| [Trueverit ESP32 Universal IoT Driver](../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Trueverit ESP32 Universal IoT Driver MK II](../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Trueverit ESP32 Universal IoT Driver MK III](../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3)                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Tuino 096](../boards/atmelsam/tuinozero96.md#board-atmelsam-tuinozero96)                                                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | SAMD21G18A     | 48MHz       | 256KB    | 32KB     |
| [USBasp stick](../boards/atmelavr/usbasp.md#board-atmelavr-usbasp)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA8        | 12MHz       | 8KB      | 1KB      |
| [Unexpected Maker FeatherS2](../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 16MB     | 320KB    |
| [Unexpected Maker FeatherS2 Neo](../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Unexpected Maker FeatherS3](../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [Unexpected Maker NanoS3](../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [Unexpected Maker PROS3](../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                                                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [Unexpected Maker RMP](../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Unexpected Maker TinyS2](../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [Unexpected Maker TinyS3](../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 8MB      | 320KB    |
| [VAkE v1.0](../boards/ststm32/vake_v1.md#board-ststm32-vake-v1)                                                                                             | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F446RET6  | 180MHz      | 512KB    | 128KB    |
| [VCCGND F103ZET6 Mini](../boards/ststm32/vccgnd_f103zet6.md#board-ststm32-vccgnd-f103zet6)                                                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZET6  | 72MHz       | 512KB    | 64KB     |
| [VCCGND F407ZGT6 Mini](../boards/ststm32/vccgnd_f407zg_mini.md#board-ststm32-vccgnd-f407zg-mini)                                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F407ZGT6  | 168MHz      | 1MB      | 128KB    |
| [Valetron Systems VALTRACK-V4MVF](../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3)                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [Valetron Systems VALTRACK-V4VTS](../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3)                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [VintLabs ESP32 Devkit](../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [WE Oceanus-I EV](../boards/ststm32/we_oceanus1_ev.md#board-ststm32-we-oceanus1-ev)                                                                         | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WLE5CCU6  | 48MHz       | 256KB    | 64KB     |
| [WE Oceanus-I Module](../boards/ststm32/we_oceanus1.md#board-ststm32-we-oceanus1)                                                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32WLE5CCU6  | 48MHz       | 256KB    | 64KB     |
| [WEMOS D1 MINI ESP32](../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32)                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [WEMOS D1 R32](../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN C3 Mini](../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN D32](../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN D32 PRO](../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN S2 Mini](../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN S2 PICO](../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN S3](../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [WEMOS LOLIN S3 Mini](../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN S3 PRO](../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 16MB     | 320KB    |
| [WEMOS LOLIN32](../boards/espressif32/lolin32.md#board-espressif32-lolin32)                                                                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [WEMOS LOLIN32 Lite](../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Waveshare BLE400](../boards/nordicnrf51/waveshare_ble400.md#board-nordicnrf51-waveshare-ble400)                                                            | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)        | NRF51822       | 32MHz       | 256KB    | 32KB     |
| [Waveshare Open103Z](../boards/ststm32/waveshare_open103z.md#board-ststm32-waveshare-open103z)                                                              | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F103ZET6  | 72MHz       | 512KB    | 64KB     |
| [WeAct Studio BlackPill V2.0 (STM32F401CC)](../boards/ststm32/blackpill_f401cc.md#board-ststm32-blackpill-f401cc)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CCU6  | 84MHz       | 256KB    | 64KB     |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F411CEU6  | 100MHz      | 512KB    | 128KB    |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce)                                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F401CEU6  | 84MHz       | 512KB    | 96KB     |
| [WeAct Studio ESP32C3CoreBoard](../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32C3        | 160MHz      | 384KB    | 400KB    |
| [WeAct Studio MiniSTM32H743VITX](../boards/ststm32/weact_mini_h743vitx.md#board-ststm32-weact-mini-h743vitx)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H743VIT6  | 480MHz      | 2MB      | 512KB    |
| [WeAct Studio MiniSTM32H750VBTX](../boards/ststm32/weact_mini_h750vbtx.md#board-ststm32-weact-mini-h750vbtx)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32H750VBT6  | 480MHz      | 512KB    | 128KB    |
| [WeAct Studio STM32G474 CoreBoard](../boards/ststm32/weact_g474ceu6.md#board-ststm32-weact-g474ceu6)                                                        | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32G474CEU6  | 170MHz      | 512KB    | 128KB    |
| [WeMos WiFi and Bluetooth Battery](../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Wicked Device WildFire V2](../boards/atmelavr/wildfirev2.md#board-atmelavr-wildfirev2)                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 16MHz       | 120.00KB | 16KB     |
| [Wicked Device WildFire V3](../boards/atmelavr/wildfirev3.md#board-atmelavr-wildfirev3)                                                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 16MHz       | 127KB    | 16KB     |
| [Wireless-Tag WT32-ETH01 Ethernet Module](../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01)                                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [Wraith V1 ESC](../boards/ststm32/wraith32_v1.md#board-ststm32-wraith32-v1)                                                                                 | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | STM32F051K6    | 48MHz       | 32KB     | 7.75KB   |
| [XinaBox CW02](../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ftDuino](../boards/atmelavr/ftduino.md#board-atmelavr-ftduino)                                                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA32U4     | 16MHz       | 28KB     | 2.50KB   |
| [hackaBLE](../boards/nordicnrf52/hackaBLE.md#board-nordicnrf52-hackable)                                                                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | NRF52832       | 64MHz       | 512KB    | 64KB     |
| [microS2](../boards/espressif32/micros2.md#board-espressif32-micros2)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 16MB     | 320KB    |
| [ng-beacon](../boards/nordicnrf51/ng_beacon.md#board-nordicnrf51-ng-beacon)                                                                                 | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)        | NRF51822       | 16MHz       | 256KB    | 32KB     |
| [nicai-systems BOB3 coding bot](../boards/atmelavr/bob3.md#board-atmelavr-bob3)                                                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA88       | 8MHz        | 8KB      | 1KB      |
| [nicai-systems NIBO 2 robot](../boards/atmelavr/nibo2.md#board-atmelavr-nibo2)                                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA128      | 16MHz       | 128KB    | 4KB      |
| [nicai-systems NIBO burger robot](../boards/atmelavr/niboburger.md#board-atmelavr-niboburger)                                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA16       | 15MHz       | 16KB     | 1KB      |
| [nicai-systems NIBO burger robot with Tuning Kit](../boards/atmelavr/niboburger_1284.md#board-atmelavr-niboburger-1284)                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 20MHz       | 128KB    | 16KB     |
| [nicai-systems NIBObee robot](../boards/atmelavr/nibobee.md#board-atmelavr-nibobee)                                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA16       | 15MHz       | 16KB     | 1KB      |
| [nicai-systems NIBObee robot with Tuning Kit](../boards/atmelavr/nibobee_1284.md#board-atmelavr-nibobee-1284)                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA1284P    | 20MHz       | 128KB    | 16KB     |
| [oddWires IoT-Bus Io](../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [oddWires IoT-Bus Proteus](../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus)                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [sduino MB (STM8S208MBT6B)](../boards/ststm8/mb208.md#board-ststm8-mb208)                                                                                   | [ST STM8](../platforms/ststm8.md#platform-ststm8)                       | STM8S208MBT6   | 16MHz       | 128KB    | 6KB      |
| [sduino UNO (STM8S105K6)](../boards/ststm8/s8uno.md#board-ststm8-s8uno)                                                                                     | [ST STM8](../platforms/ststm8.md#platform-ststm8)                       | STM8S105K6T6   | 16MHz       | 32KB     | 2KB      |
| [senseBox MCU-S2 ESP32-S2](../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S2        | 240MHz      | 4MB      | 320KB    |
| [uPesy ESP32 Wroom DevKit](../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [uPesy ESP32 Wrover DevKit](../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover)                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [ubIQio Ardhat](../boards/atmelavr/ardhat.md#board-atmelavr-ardhat)                                                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | ATMEGA328P     | 16MHz       | 31.50KB  | 2KB      |
| [unPhone 7](../boards/espressif32/unphone7.md#board-espressif32-unphone7)                                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32          | 240MHz      | 4MB      | 320KB    |
| [unPhone 8](../boards/espressif32/unphone8.md#board-espressif32-unphone8)                                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 7.94MB   | 2.31MB   |
| [unPhone 9](../boards/espressif32/unphone9.md#board-espressif32-unphone9)                                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | ESP32S3        | 240MHz      | 7.94MB   | 8.31MB   |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### 4D Systems

| Name                                                                                                                                                 | Platform                                                                  | Debug    | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)          | External | ESP32S3      | 240MHz      | 16MB    | 320KB |
| [4D Systems PICadillo 35T](../boards/microchippic32/picadillo_35t.md#board-microchippic32-picadillo-35t)                                             | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No       | 32MX795F512L | 80MHz       | 508KB   | 128KB |
| [4D Systems gen4 IoD Range](../boards/espressif8266/gen4iod.md#board-espressif8266-gen4iod)                                                          | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266      | 80MHz       | 512KB   | 80KB  |

### ACSIP

| Name                                                                   | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [ACSIP S76S](../boards/ststm32/acsip_s76s.md#board-ststm32-acsip-s76s) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L073RZ | 32MHz       | 192KB   | 20KB  |

### AI Thinker

| Name                                                                                 | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [AI Thinker ESP32-CAM](../boards/espressif32/esp32cam.md#board-espressif32-esp32cam) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### AZ-Delivery

| Name                                                                                                                      | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [AZ-Delivery ESP-32 Dev Kit C V4](../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 520KB |

### Adafruit

| Name                                                                                                                                                        | Platform                                                               | Debug    | MCU           | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------------|-------------|---------|--------|
| [Adafruit BLM Badge](../boards/atmelsam/adafruit_blm_badge.md#board-atmelsam-adafruit-blm-badge)                                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Bluefruit Micro](../boards/atmelavr/bluefruitmicro.md#board-atmelavr-bluefruitmicro)                                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Bluefruit nRF52832 Feather](../boards/nordicnrf52/adafruit_feather_nrf52832.md#board-nordicnrf52-adafruit-feather-nrf52832)                       | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52832      | 64MHz       | 512KB   | 64KB   |
| [Adafruit CLUE nRF52840](../boards/nordicnrf52/adafruit_clue_nrf52840.md#board-nordicnrf52-adafruit-clue-nrf52840)                                          | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 243KB  |
| [Adafruit Circuit Playground Classic](../boards/atmelavr/circuitplay_classic.md#board-atmelavr-circuitplay-classic)                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Circuit Playground Express](../boards/atmelsam/adafruit_circuitplayground_m0.md#board-atmelsam-adafruit-circuitplayground-m0)                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Crickit M0](../boards/atmelsam/adafruit_crickit_m0.md#board-atmelsam-adafruit-crickit-m0)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit ESP32 Feather](../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32         | 240MHz      | 4MB     | 320KB  |
| [Adafruit ESP32-S2 Feather Development Board](../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather 328P](../boards/atmelavr/feather328p.md#board-atmelavr-feather328p)                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA328P    | 8MHz        | 31.50KB | 2KB    |
| [Adafruit Feather 32u4](../boards/atmelavr/feather32u4.md#board-atmelavr-feather32u4)                                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Feather Bluefruit Sense](../boards/nordicnrf52/adafruit_feather_nrf52840_sense.md#board-nordicnrf52-adafruit-feather-nrf52840-sense)              | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 243KB  |
| [Adafruit Feather ESP32 V2](../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32         | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S2](../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 TFT](../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 No PSRAM](../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S3 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 TFT](../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather M0](../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Feather M0 Express](../boards/atmelsam/adafruit_feather_m0_express.md#board-atmelsam-adafruit-feather-m0-express)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Feather M4 CAN](../boards/atmelsam/adafruit_feather_m4_can.md#board-atmelsam-adafruit-feather-m4-can)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAME51J19A    | 120MHz      | 496KB   | 192KB  |
| [Adafruit Feather M4 Express](../boards/atmelsam/adafruit_feather_m4.md#board-atmelsam-adafruit-feather-m4)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit Feather STM32F405](../boards/ststm32/adafruit_feather_f405.md#board-ststm32-adafruit-feather-f405)                                                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                   | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB  |
| [Adafruit Feather nRF52840 Express](../boards/nordicnrf52/adafruit_feather_nrf52840.md#board-nordicnrf52-adafruit-feather-nrf52840)                         | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 243KB  |
| [Adafruit Flora](../boards/atmelavr/flora8.md#board-atmelavr-flora8)                                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [Adafruit FunHouse](../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Gemma](../boards/atmelavr/gemma.md#board-atmelavr-gemma)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATTINY85      | 8MHz        | 8KB     | 512B   |
| [Adafruit Gemma M0](../boards/atmelsam/adafruit_gemma_m0.md#board-atmelsam-adafruit-gemma-m0)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Grand Central M4](../boards/atmelsam/adafruit_grandcentral_m4.md#board-atmelsam-adafruit-grandcentral-m4)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51P20A    | 120MHz      | 1MB     | 256KB  |
| [Adafruit HUZZAH ESP8266](../boards/espressif8266/huzzah.md#board-espressif8266-huzzah)                                                                     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266       | 80MHz       | 4MB     | 80KB   |
| [Adafruit Hallowing M0](../boards/atmelsam/adafruit_hallowing.md#board-atmelsam-adafruit-hallowing)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Hallowing M4](../boards/atmelsam/adafruit_hallowing_m4.md#board-atmelsam-adafruit-hallowing-m4)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 496KB   | 192KB  |
| [Adafruit ItsyBitsy 3V/8MHz](../boards/atmelavr/itsybitsy32u4_3V.md#board-atmelavr-itsybitsy32u4-3v)                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [Adafruit ItsyBitsy 5V/16MHz](../boards/atmelavr/itsybitsy32u4_5V.md#board-atmelavr-itsybitsy32u4-5v)                                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA32U4    | 16MHz       | 28KB    | 2.50KB |
| [Adafruit ItsyBitsy ESP32](../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32         | 240MHz      | 8MB     | 320KB  |
| [Adafruit ItsyBitsy M0](../boards/atmelsam/adafruit_itsybitsy_m0.md#board-atmelsam-adafruit-itsybitsy-m0)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit ItsyBitsy M4](../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51G19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit LED Glasses Driver nRF52840](../boards/nordicnrf52/adafruit_ledglasses_nrf52840.md#board-nordicnrf52-adafruit-ledglasses-nrf52840)                | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 232KB  |
| [Adafruit MONSTER M4SK](../boards/atmelsam/adafruit_monster_m4sk.md#board-atmelsam-adafruit-monster-m4sk)                                                   | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51G19A    | 120MHz      | 496KB   | 192KB  |
| [Adafruit MagTag 2.9](../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Matrix Portal M4](../boards/atmelsam/adafruit_matrix_portal_m4.md#board-atmelsam-adafruit-matrix-portal-m4)                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 496KB   | 192KB  |
| [Adafruit MatrixPortal ESP32-S3](../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 8MB     | 320KB  |
| [Adafruit Metro](../boards/atmelavr/metro.md#board-atmelavr-metro)                                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA328P    | 16MHz       | 31.50KB | 2KB    |
| [Adafruit Metro ESP32-S2](../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit Metro ESP32-S3](../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 16MB    | 320KB  |
| [Adafruit Metro M0 Express](../boards/atmelsam/adafruit_metro_m0.md#board-atmelsam-adafruit-metro-m0)                                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Metro M4](../boards/atmelsam/adafruit_metro_m4.md#board-atmelsam-adafruit-metro-m4)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit Metro M4 AirLift Lite](../boards/atmelsam/adafruit_metro_m4_airliftlite.md#board-atmelsam-adafruit-metro-m4-airliftlite)                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit NeoKey Trinkey](../boards/atmelsam/adafruit_neokeytrinkey_m0.md#board-atmelsam-adafruit-neokeytrinkey-m0)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit NeoPixel Trinkey](../boards/atmelsam/adafruit_neotrinkey_m0.md#board-atmelsam-adafruit-neotrinkey-m0)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Pro Trinket 3V/12MHz (FTDI)](../boards/atmelavr/protrinket3ftdi.md#board-atmelavr-protrinket3ftdi)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA328P    | 12MHz       | 28KB    | 2KB    |
| [Adafruit Pro Trinket 3V/12MHz (USB)](../boards/atmelavr/protrinket3.md#board-atmelavr-protrinket3)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA328P    | 12MHz       | 28KB    | 2KB    |
| [Adafruit Pro Trinket 5V/16MHz (FTDI)](../boards/atmelavr/protrinket5ftdi.md#board-atmelavr-protrinket5ftdi)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA328P    | 16MHz       | 28KB    | 2KB    |
| [Adafruit Pro Trinket 5V/16MHz (USB)](../boards/atmelavr/protrinket5.md#board-atmelavr-protrinket5)                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATMEGA328P    | 16MHz       | 28KB    | 2KB    |
| [Adafruit ProxLight Trinkey](../boards/atmelsam/adafruit_proxlighttrinkey_m0.md#board-atmelsam-adafruit-proxlighttrinkey-m0)                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit PyGamer Advance M4](../boards/atmelsam/adafruit_pygamer_advance_m4.md#board-atmelsam-adafruit-pygamer-advance-m4)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J20A    | 120MHz      | 1MB     | 256KB  |
| [Adafruit PyGamer M4 Express](../boards/atmelsam/adafruit_pygamer_m4.md#board-atmelsam-adafruit-pygamer-m4)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit PyPortal M4](../boards/atmelsam/adafruit_pyportal_m4.md#board-atmelsam-adafruit-pyportal-m4)                                                      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J20A    | 120MHz      | 1MB     | 256KB  |
| [Adafruit PyPortal M4 Titano](../boards/atmelsam/adafruit_pyportal_m4_titano.md#board-atmelsam-adafruit-pyportal-m4-titano)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J20A    | 120MHz      | 1MB     | 256KB  |
| [Adafruit QT Py ESP32](../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32         | 240MHz      | 8MB     | 320KB  |
| [Adafruit QT Py ESP32-C3](../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32C3       | 160MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S2](../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 No PSRAM](../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 8MB     | 320KB  |
| [Adafruit QT Py M0](../boards/atmelsam/adafruit_qt_py_m0.md#board-atmelsam-adafruit-qt-py-m0)                                                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Qualia ESP32-S3 RGB666](../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 16MB    | 320KB  |
| [Adafruit Rotary Trinkey](../boards/atmelsam/adafruit_rotarytrinkey_m0.md#board-atmelsam-adafruit-rotarytrinkey-m0)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Slide Trinkey](../boards/atmelsam/adafruit_slidetrinkey_m0.md#board-atmelsam-adafruit-slidetrinkey-m0)                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit Trellis M4](../boards/atmelsam/adafruit_trellis_m4.md#board-atmelsam-adafruit-trellis-m4)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit Trinket 3V/8MHz](../boards/atmelavr/trinket3.md#board-atmelavr-trinket3)                                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATTINY85      | 8MHz        | 8KB     | 512B   |
| [Adafruit Trinket 5V/16MHz](../boards/atmelavr/trinket5.md#board-atmelavr-trinket5)                                                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                | External | ATTINY85      | 16MHz       | 8KB     | 512B   |
| [Adafruit Trinket M0](../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit pIRkey](../boards/atmelsam/adafruit_pirkey.md#board-atmelsam-adafruit-pirkey)                                                                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [Adafruit pyBadge AirLift M4](../boards/atmelsam/adafruit_pybadge_airlift_m4.md#board-atmelsam-adafruit-pybadge-airlift-m4)                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J20A    | 120MHz      | 1008KB  | 192KB  |
| [Adafruit pyBadge M4 Express](../boards/atmelsam/adafruit_pybadge_m4.md#board-atmelsam-adafruit-pybadge-m4)                                                 | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                | External | SAMD51J19A    | 120MHz      | 512KB   | 192KB  |
| [Adafruit pyCamera S3](../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3       | 240MHz      | 4MB     | 320KB  |
| [Circuit Playground Bluefruit](../boards/nordicnrf52/adafruit_cplaynrf52840.md#board-nordicnrf52-adafruit-cplaynrf52840)                                    | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 243KB  |
| [ItsyBitsy nRF52840 Express](../boards/nordicnrf52/adafruit_itsybitsy_nrf52840.md#board-nordicnrf52-adafruit-itsybitsy-nrf52840)                            | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 243KB  |
| [Metro nRF52840 Express](../boards/nordicnrf52/adafruit_metro_nrf52840.md#board-nordicnrf52-adafruit-metro-nrf52840)                                        | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)       | External | NRF52840      | 64MHz       | 796KB   | 243KB  |

### AfroFlight

| Name                                                                                             | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [AfroFlight Rev5 (8MHz)](../boards/ststm32/afroflight_f103cb.md#board-ststm32-afroflight-f103cb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 128KB   | 20KB  |

### Ai-Thinker

| Name                                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Ai-Thinker ESP-C3-M1-I-Kit](../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### AirM2M

| Name                                                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [AirM2M CORE ESP32C3](../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### Airbot

| Name                                                                        | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|--------|
| [Wraith V1 ESC](../boards/ststm32/wraith32_v1.md#board-ststm32-wraith32-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F051K6 | 48MHz       | 32KB    | 7.75KB |

### Aiyarafun

| Name                                                                  | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Node32s](../boards/espressif32/node32s.md#board-espressif32-node32s) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Alorium Technology

| Name                                                                           | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Alorium Hinj](../boards/atmelavr/alorium_hinj.md#board-atmelavr-alorium-hinj) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Alorium Sno](../boards/atmelavr/alorium_sno.md#board-atmelavr-alorium-sno)    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Alorium XLR8](../boards/atmelavr/alorium_xlr8.md#board-atmelavr-alorium-xlr8) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Amperka

| Name                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WiFi Slot](../boards/espressif8266/wifi_slot.md#board-espressif8266-wifi-slot) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Anarduino

| Name                                                                                     | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Anarduino MiniWireless](../boards/atmelavr/miniwireless.md#board-atmelavr-miniwireless) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Anderson & friends

| Name                                                                     | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Lilka v2](../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### April Brother

| Name                                                                                | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [April Brother ESPea32](../boards/espressif32/espea32.md#board-espressif32-espea32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Arduboy

| Name                                                                                 | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Arduboy](../boards/atmelavr/arduboy.md#board-atmelavr-arduboy)                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduboy DevKit](../boards/atmelavr/arduboy_devkit.md#board-atmelavr-arduboy-devkit) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Arduino

| Name                                                                                                                       | Platform                                                                | Debug    | MCU           | Frequency   | Flash    | RAM      |
|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|----------|---------------|-------------|----------|----------|
| [Arduino BT ATmega168](../boards/atmelavr/btatmega168.md#board-atmelavr-btatmega168)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 16MHz       | 14KB     | 1KB      |
| [Arduino BT ATmega328](../boards/atmelavr/btatmega328.md#board-atmelavr-btatmega328)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 28KB     | 2KB      |
| [Arduino Due (Programming Port)](../boards/atmelsam/due.md#board-atmelsam-due)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | AT91SAM3X8E   | 84MHz       | 512KB    | 96KB     |
| [Arduino Due (USB Native Port)](../boards/atmelsam/dueUSB.md#board-atmelsam-dueusb)                                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | AT91SAM3X8E   | 84MHz       | 512KB    | 96KB     |
| [Arduino Duemilanove or Diecimila ATmega168](../boards/atmelavr/diecimilaatmega168.md#board-atmelavr-diecimilaatmega168)   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 16MHz       | 14KB     | 1KB      |
| [Arduino Duemilanove or Diecimila ATmega328](../boards/atmelavr/diecimilaatmega328.md#board-atmelavr-diecimilaatmega328)   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 30KB     | 2KB      |
| [Arduino Esplora](../boards/atmelavr/esplora.md#board-atmelavr-esplora)                                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Ethernet](../boards/atmelavr/ethernet.md#board-atmelavr-ethernet)                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB      |
| [Arduino Fio](../boards/atmelavr/fio.md#board-atmelavr-fio)                                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 8MHz        | 30KB     | 2KB      |
| [Arduino Giga R1 (M4 core)](../boards/ststm32/giga_r1_m4.md#board-ststm32-giga-r1-m4)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 1MB      | 287.35KB |
| [Arduino Giga R1 (M7 core)](../boards/ststm32/giga_r1_m7.md#board-ststm32-giga-r1-m7)                                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 768KB    | 511.35KB |
| [Arduino Industrial 101](../boards/atmelavr/chiwawa.md#board-atmelavr-chiwawa)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Leonardo](../boards/atmelavr/leonardo.md#board-atmelavr-leonardo)                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Leonardo ETH](../boards/atmelavr/leonardoeth.md#board-atmelavr-leonardoeth)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino LilyPad ATmega168](../boards/atmelavr/lilypadatmega168.md#board-atmelavr-lilypadatmega168)                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 8MHz        | 14KB     | 1KB      |
| [Arduino LilyPad ATmega328](../boards/atmelavr/lilypadatmega328.md#board-atmelavr-lilypadatmega328)                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 8MHz        | 30KB     | 2KB      |
| [Arduino LilyPad USB](../boards/atmelavr/LilyPadUSB.md#board-atmelavr-lilypadusb)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB   |
| [Arduino M0](../boards/atmelsam/mzeroUSB.md#board-atmelsam-mzerousb)                                                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino M0 Pro (Native USB Port)](../boards/atmelsam/mzeroproUSB.md#board-atmelsam-mzeroprousb)                           | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino M0 Pro (Programming/Debug Port)](../boards/atmelsam/mzeropro.md#board-atmelsam-mzeropro)                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | On-board | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR FOX 1200](../boards/atmelsam/mkrfox1200.md#board-atmelsam-mkrfox1200)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR GSM 1400](../boards/atmelsam/mkrgsm1400.md#board-atmelsam-mkrgsm1400)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR NB 1500](../boards/atmelsam/mkrnb1500.md#board-atmelsam-mkrnb1500)                                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR WAN 1300](../boards/atmelsam/mkrwan1300.md#board-atmelsam-mkrwan1300)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR WAN 1310](../boards/atmelsam/mkrwan1310.md#board-atmelsam-mkrwan1310)                                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR WiFi 1010](../boards/atmelsam/mkrwifi1010.md#board-atmelsam-mkrwifi1010)                                      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKR1000](../boards/atmelsam/mkr1000USB.md#board-atmelsam-mkr1000usb)                                              | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino MKRZERO](../boards/atmelsam/mkrzero.md#board-atmelsam-mkrzero)                                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino Mega ADK](../boards/atmelavr/megaADK.md#board-atmelavr-megaadk)                                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA2560    | 16MHz       | 248KB    | 8KB      |
| [Arduino Mega or Mega 2560 ATmega1280](../boards/atmelavr/megaatmega1280.md#board-atmelavr-megaatmega1280)                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA1280    | 16MHz       | 124KB    | 8KB      |
| [Arduino Mega or Mega 2560 ATmega2560 (Mega 2560)](../boards/atmelavr/megaatmega2560.md#board-atmelavr-megaatmega2560)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA2560    | 16MHz       | 248KB    | 8KB      |
| [Arduino Micro](../boards/atmelavr/micro.md#board-atmelavr-micro)                                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Mini ATmega168](../boards/atmelavr/miniatmega168.md#board-atmelavr-miniatmega168)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 16MHz       | 14KB     | 1KB      |
| [Arduino Mini ATmega328](../boards/atmelavr/miniatmega328.md#board-atmelavr-miniatmega328)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 28KB     | 2KB      |
| [Arduino NG or older ATmega168](../boards/atmelavr/atmegangatmega168.md#board-atmelavr-atmegangatmega168)                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 16MHz       | 14KB     | 1KB      |
| [Arduino NG or older ATmega8](../boards/atmelavr/atmegangatmega8.md#board-atmelavr-atmegangatmega8)                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA8       | 16MHz       | 7KB      | 1KB      |
| [Arduino Nano 33 BLE](../boards/nordicnrf52/nano33ble.md#board-nordicnrf52-nano33ble)                                      | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | External | NRF52840      | 64MHz       | 960KB    | 256KB    |
| [Arduino Nano ATmega168](../boards/atmelavr/nanoatmega168.md#board-atmelavr-nanoatmega168)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 16MHz       | 14KB     | 1KB      |
| [Arduino Nano ATmega328](../boards/atmelavr/nanoatmega328.md#board-atmelavr-nanoatmega328)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 30KB     | 2KB      |
| [Arduino Nano ATmega328 (New Bootloader)](../boards/atmelavr/nanoatmega328new.md#board-atmelavr-nanoatmega328new)          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 30KB     | 2KB      |
| [Arduino Nano ESP32](../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32)                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)        | External | ESP32S3       | 240MHz      | 16MB     | 320KB    |
| [Arduino Nano Every](../boards/atmelmegaavr/nano_every.md#board-atmelmegaavr-nano-every)                                   | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr)     | No       | ATMEGA4809    | 16MHz       | 47.50KB  | 6KB      |
| [Arduino Nano R4](../boards/renesas-ra/nano_r4.md#board-renesas-ra-nano-r4)                                                | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | External | RA4M1         | 48MHz       | 256KB    | 32KB     |
| [Arduino Nano RP2040 Connect](../boards/raspberrypi/nanorp2040connect.md#board-raspberrypi-nanorp2040connect)              | [Raspberry Pi RP2040](../platforms/raspberrypi.md#platform-raspberrypi) | External | RP2040        | 133MHz      | 2MB      | 264KB    |
| [Arduino Nicla Sense ME](../boards/nordicnrf52/nicla_sense_me.md#board-nordicnrf52-nicla-sense-me)                         | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52)        | On-board | NRF52832      | 64MHz       | 515.25KB | 62.78KB  |
| [Arduino Nicla Vision](../boards/ststm32/nicla_vision.md#board-ststm32-nicla-vision)                                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 768KB    | 511.35KB |
| [Arduino Nicla Vision (M4 core)](../boards/ststm32/nicla_vision_m4.md#board-ststm32-nicla-vision-m4)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 1MB      | 287.35KB |
| [Arduino Opta](../boards/ststm32/opta.md#board-ststm32-opta)                                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 768KB    | 511.35KB |
| [Arduino Opta (M4 core)](../boards/ststm32/opta_m4.md#board-ststm32-opta-m4)                                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 1MB      | 287.35KB |
| [Arduino Portenta C33](../boards/renesas-ra/portenta_c33.md#board-renesas-ra-portenta-c33)                                 | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | External | R7FA6M5BH2CBG | 200MHz      | 2MB      | 511.35KB |
| [Arduino Portenta H7 (M4 core)](../boards/ststm32/portenta_h7_m4.md#board-ststm32-portenta-h7-m4)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 1MB      | 287.35KB |
| [Arduino Portenta H7 (M7 core)](../boards/ststm32/portenta_h7_m7.md#board-ststm32-portenta-h7-m7)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                    | External | STM32H747XIH6 | 480MHz      | 768KB    | 511.35KB |
| [Arduino Pro or Pro Mini ATmega168 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega168.md#board-atmelavr-pro8mhzatmega168)  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 8MHz        | 14KB     | 1KB      |
| [Arduino Pro or Pro Mini ATmega168 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega168.md#board-atmelavr-pro16mhzatmega168) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA168     | 16MHz       | 14KB     | 1KB      |
| [Arduino Pro or Pro Mini ATmega328 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega328.md#board-atmelavr-pro8mhzatmega328)  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 8MHz        | 30KB     | 2KB      |
| [Arduino Pro or Pro Mini ATmega328 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega328.md#board-atmelavr-pro16mhzatmega328) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 30KB     | 2KB      |
| [Arduino Robot Control](../boards/atmelavr/robotControl.md#board-atmelavr-robotcontrol)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Robot Motor](../boards/atmelavr/robotMotor.md#board-atmelavr-robotmotor)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Tian](../boards/atmelsam/tian.md#board-atmelsam-tian)                                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino Uno](../boards/atmelavr/uno.md#board-atmelavr-uno)                                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB      |
| [Arduino Uno Mini](../boards/atmelavr/uno_mini.md#board-atmelavr-uno-mini)                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB      |
| [Arduino Uno R4 Minima](../boards/renesas-ra/uno_r4_minima.md#board-renesas-ra-uno-r4-minima)                              | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | External | RA4M1         | 48MHz       | 256KB    | 32KB     |
| [Arduino Uno R4 WiFi](../boards/renesas-ra/uno_r4_wifi.md#board-renesas-ra-uno-r4-wifi)                                    | [Renesas RA](../platforms/renesas-ra.md#platform-renesas-ra)            | On-board | RA4M1         | 48MHz       | 256KB    | 32KB     |
| [Arduino Uno WiFi Rev2](../boards/atmelmegaavr/uno_wifi_rev2.md#board-atmelmegaavr-uno-wifi-rev2)                          | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr)     | No       | ATMEGA4809    | 16MHz       | 47.50KB  | 6KB      |
| [Arduino Yun](../boards/atmelavr/yun.md#board-atmelavr-yun)                                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Yun Mini](../boards/atmelavr/yunmini.md#board-atmelavr-yunmini)                                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                 | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB   |
| [Arduino Zero (Programming/Debug Port)](../boards/atmelsam/zero.md#board-atmelsam-zero)                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | On-board | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [Arduino Zero (USB Native Port)](../boards/atmelsam/zeroUSB.md#board-atmelsam-zerousb)                                     | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [MKR Vidor 4000](../boards/atmelsam/mkrvidor4000.md#board-atmelsam-mkrvidor4000)                                           | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |
| [NANO 33 IoT](../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)                                                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                 | External | SAMD21G18A    | 48MHz       | 256KB    | 32KB     |

### Armed

| Name                                                                          | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D Printer Controller](../boards/ststm32/armed_v1.md#board-ststm32-armed-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### ArtronShop

| Name                                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ArtronShop ATD1.47-S3](../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [ArtronShop IOXESP32](../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ArtronShop IOXESP32PS](../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### Atmel

| Name                                                                              | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Atmel ATSAMW25-XPRO](../boards/atmelsam/samd21g18a.md#board-atmelsam-samd21g18a) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Generic ATtiny1634](../boards/atmelavr/attiny1634.md#board-atmelavr-attiny1634)  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY1634 | 8MHz        | 16KB    | 1KB   |
| [Generic ATtiny167](../boards/atmelavr/attiny167.md#board-atmelavr-attiny167)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY167  | 8MHz        | 16KB    | 512B  |
| [Generic ATtiny2313](../boards/atmelavr/attiny2313.md#board-atmelavr-attiny2313)  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY2313 | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny24](../boards/atmelavr/attiny24.md#board-atmelavr-attiny24)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY24   | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny25](../boards/atmelavr/attiny25.md#board-atmelavr-attiny25)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY25   | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny261](../boards/atmelavr/attiny261.md#board-atmelavr-attiny261)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY261  | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny4313](../boards/atmelavr/attiny4313.md#board-atmelavr-attiny4313)  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY4313 | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny43U](../boards/atmelavr/attiny43.md#board-atmelavr-attiny43)       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY43U  | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny44](../boards/atmelavr/attiny44.md#board-atmelavr-attiny44)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY44   | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny441](../boards/atmelavr/attiny441.md#board-atmelavr-attiny441)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY441  | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny45](../boards/atmelavr/attiny45.md#board-atmelavr-attiny45)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY45   | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny461](../boards/atmelavr/attiny461.md#board-atmelavr-attiny461)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY461  | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny48](../boards/atmelavr/attiny48.md#board-atmelavr-attiny48)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY48   | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny828](../boards/atmelavr/attiny828.md#board-atmelavr-attiny828)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY828  | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny84](../boards/atmelavr/attiny84.md#board-atmelavr-attiny84)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY84   | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny841](../boards/atmelavr/attiny841.md#board-atmelavr-attiny841)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY841  | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny85](../boards/atmelavr/attiny85.md#board-atmelavr-attiny85)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY85   | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny861](../boards/atmelavr/attiny861.md#board-atmelavr-attiny861)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY861  | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny87](../boards/atmelavr/attiny87.md#board-atmelavr-attiny87)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY87   | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny88](../boards/atmelavr/attiny88.md#board-atmelavr-attiny88)        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY88   | 8MHz        | 8KB     | 512B  |
| [USBasp stick](../boards/atmelavr/usbasp.md#board-atmelavr-usbasp)                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA8    | 12MHz       | 8KB     | 1KB   |

### Aventen

| Name                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Aventen S3 Sync](../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### BBC

| Name                                                                                         | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [BBC micro:bit](../boards/nordicnrf51/bbcmicrobit.md#board-nordicnrf51-bbcmicrobit)          | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 16MHz       | 256KB   | 16KB  |
| [BBC micro:bit V2](../boards/nordicnrf52/bbcmicrobit_v2.md#board-nordicnrf52-bbcmicrobit-v2) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52833 | 64MHz       | 512KB   | 128KB |

### BOXTEC

| Name                                                                                                               | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [HelvePic32](../boards/microchippic32/helvepic32.md#board-microchippic32-helvepic32)                               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128B | 48MHz       | 120KB   | 32KB  |
| [HelvePic32](../boards/microchippic32/helvepic32_breadboardside.md#board-microchippic32-helvepic32-breadboardside) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128B | 48MHz       | 120KB   | 32KB  |
| [HelvePic32](../boards/microchippic32/helvepic32_smd.md#board-microchippic32-helvepic32-smd)                       | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128D | 48MHz       | 120KB   | 32KB  |
| [HelvePic32 MX270](../boards/microchippic32/helvepic32_mx270.md#board-microchippic32-helvepic32-mx270)             | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX270F256B | 48MHz       | 244KB   | 62KB  |
| [HelvePic32 Robot](../boards/microchippic32/helvepic32_robot.md#board-microchippic32-helvepic32-robot)             | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX270F256D | 48MHz       | 244KB   | 62KB  |
| [HelvePic32 SMD MX270](../boards/microchippic32/helvepic32_smd_mx270.md#board-microchippic32-helvepic32-smd-mx270) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX270F256D | 48MHz       | 244KB   | 62KB  |

### BPI Tech

| Name                                                                              | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [BPI-Bit](../boards/espressif32/bpi-bit.md#board-espressif32-bpi-bit)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 160MHz      | 4MB     | 320KB |
| [BPI-Leaf-S3](../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### BQ

| Name                                                                    | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [BQ ZUM BT-328](../boards/atmelavr/zumbt328.md#board-atmelavr-zumbt328) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 28KB    | 2KB   |

### BSFrance

| Name                                                                                  | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|---------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [LoRa32u4II (868-915MHz)](../boards/atmelavr/lora32u4II.md#board-atmelavr-lora32u4ii) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### Big Tree Tech

| Name                                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Big Tree Tech EBB42 V1.1](../boards/ststm32/btt_ebb42_v1_1.md#board-ststm32-btt-ebb42-v1-1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G0B1RET6 | 64MHz       | 128KB   | 144KB |

### BitWizard

| Name                                                                            | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [BitWizard Raspduino](../boards/atmelavr/raspduino.md#board-atmelavr-raspduino) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |

### Blinker

| Name                                                                                                     | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Blinker WiFiduino32](../boards/espressif32/wifiduino32.md#board-espressif32-wifiduino32)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [Blinker WiFiduino32S3](../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Blinker WiFiduinoV2 (ESP32-C3)](../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### Blues

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Blues Cygnet](../boards/ststm32/blues_cygnet.md#board-ststm32-blues-cygnet)    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L433CCT6 | 80MHz       | 256KB   | 64KB  |
| [Blues Swan R5](../boards/ststm32/blues_swan_r5.md#board-ststm32-blues-swan-r5) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L4R5ZIY6 | 120MHz      | 2MB     | 640KB |

### BluesWireless

| Name                                                                              | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BluesWireless Swan R5](../boards/ststm32/bw_swan_r5.md#board-ststm32-bw-swan-r5) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L4R5ZIY6 | 120MHz      | 2MB     | 640KB |

### BluzDK

| Name                                                                 | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [BluzDK](../boards/nordicnrf51/bluz_dk.md#board-nordicnrf51-bluz-dk) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | External | NRF51822 | 32MHz       | 256KB   | 32KB  |

### CNRS

| Name                                                                              | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [CNRS AW2ETH](../boards/espressif32/cnrs_aw2eth.md#board-espressif32-cnrs-aw2eth) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Calliope

| Name                                                                                           | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Calliope Mini v3](../boards/nordicnrf52/calliopemini_v3.md#board-nordicnrf52-calliopemini-v3) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52833 | 64MHz       | 512KB   | 128KB |
| [Calliope mini](../boards/nordicnrf51/calliope_mini.md#board-nordicnrf51-calliope-mini)        | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 16MHz       | 256KB   | 16KB  |

### ChipKIT

| Name                                                                                    | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [RGB Station](../boards/microchippic32/rgb_station.md#board-microchippic32-rgb-station) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX270F256D | 48MHz       | 240KB   | 62KB  |

### Connaxio

| Name                                                                                            | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Connaxio’s Espoir](../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Controllino

| Name                                                                                                                        | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Controllino Maxi](../boards/atmelavr/controllino_maxi.md#board-atmelavr-controllino-maxi)                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Maxi Automation](../boards/atmelavr/controllino_maxi_automation.md#board-atmelavr-controllino-maxi-automation) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Mega](../boards/atmelavr/controllino_mega.md#board-atmelavr-controllino-mega)                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Mini](../boards/atmelavr/controllino_mini.md#board-atmelavr-controllino-mini)                                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Cytron Technologies

| Name                                                                                                                                 | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Cytron Maker Feather AIoT S3](../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### DFRobot

| Name                                                                                                                                | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [DFRobot Beetle ESP32-C3](../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [DFRobot Firebeetle 2 ESP32-E](../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [DFRobot Firebeetle 2 ESP32-S3](../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [DFRobot Romeo ESP32-S3](../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [FireBeetle-ESP32](../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 16MB    | 520KB |

### DOIT

| Name                                                                                                       | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [DOIT ESP32 DEVKIT V1](../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [DOIT ESPduino32](../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### DSTIKE

| Name                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [D-duino-32](../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Delta

| Name                                                                                             | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Delta DFBM-NQ620](../boards/nordicnrf52/delta_dfbm_nq620.md#board-nordicnrf52-delta-dfbm-nq620) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Denky

| Name                                                                                  | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Denky D4 (PICO-V3-02)](../boards/espressif32/denky_d4.md#board-espressif32-denky-d4) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 8MB     | 320KB |
| [Denky32 (WROOM32)](../boards/espressif32/denky32.md#board-espressif32-denky32)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Department of Alchemy

| Name                                                                                                                    | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Department of Alchemy MiniMain ESP32-S2](../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### DevEBox

| Name                                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [DevEBox H743VITX](../boards/ststm32/devebox_h743vitx.md#board-ststm32-devebox-h743vitx) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H743VIT6 | 480MHz      | 2MB     | 512KB |
| [DevEBox H750VBTX](../boards/ststm32/devebox_h750vbtx.md#board-ststm32-devebox-h750vbtx) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750VBT6 | 480MHz      | 512KB   | 128KB |

### DigiStump

| Name                                                                    | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [DigiStump Oak](../boards/espressif8266/oak.md#board-espressif8266-oak) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Digilent

| Name                                                                                                              | Platform                                                                  | Debug   | MCU            | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|----------------|-------------|---------|-------|
| [Digilent Cerebot 32MX4](../boards/microchippic32/cerebot32mx4.md#board-microchippic32-cerebot32mx4)              | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX460F512L   | 80MHz       | 508KB   | 32KB  |
| [Digilent Cerebot 32MX7](../boards/microchippic32/cerebot32mx7.md#board-microchippic32-cerebot32mx7)              | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent OpenScope](../boards/microchippic32/openscope.md#board-microchippic32-openscope)                        | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MZ2048EFG124 | 200MHz      | 1.98MB  | 512KB |
| [Digilent chipKIT Cmod](../boards/microchippic32/chipkit_cmod.md#board-microchippic32-chipkit-cmod)               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX150F128D   | 40MHz       | 124KB   | 32KB  |
| [Digilent chipKIT DP32](../boards/microchippic32/chipkit_dp32.md#board-microchippic32-chipkit-dp32)               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128B   | 40MHz       | 120KB   | 32KB  |
| [Digilent chipKIT MAX32](../boards/microchippic32/mega_pic32.md#board-microchippic32-mega-pic32)                  | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent chipKIT MX3](../boards/microchippic32/chipkit_mx3.md#board-microchippic32-chipkit-mx3)                  | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX320F128H   | 80MHz       | 124KB   | 16KB  |
| [Digilent chipKIT Pro MX4](../boards/microchippic32/chipkit_pro_mx4.md#board-microchippic32-chipkit-pro-mx4)      | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX460F512L   | 80MHz       | 508KB   | 32KB  |
| [Digilent chipKIT Pro MX7](../boards/microchippic32/chipkit_pro_mx7.md#board-microchippic32-chipkit-pro-mx7)      | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent chipKIT UNO32](../boards/microchippic32/uno_pic32.md#board-microchippic32-uno-pic32)                    | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX320F128H   | 80MHz       | 124KB   | 16KB  |
| [Digilent chipKIT WF32](../boards/microchippic32/chipkit_wf32.md#board-microchippic32-chipkit-wf32)               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX695F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent chipKIT WiFire](../boards/microchippic32/chipkit_wifire.md#board-microchippic32-chipkit-wifire)         | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MZ2048ECG100 | 200MHz      | 1.98MB  | 512KB |
| [Digilent chipKIT uC32](../boards/microchippic32/chipkit_uc32.md#board-microchippic32-chipkit-uc32)               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX340F512H   | 80MHz       | 508KB   | 32KB  |
| [chipKIT WiFire rev. C](../boards/microchippic32/chipkit_wifire_revc.md#board-microchippic32-chipkit-wifire-revc) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MZ2048EFG100 | 200MHz      | 1.98MB  | 512KB |

### Digistump

| Name                                                                                                            | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Digispark Pro](../boards/atmelavr/digispark-pro.md#board-atmelavr-digispark-pro)                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY167   | 16MHz       | 14.50KB | 512B  |
| [Digispark Pro (16 MHz) (64 byte buffer)](../boards/atmelavr/digispark-pro64.md#board-atmelavr-digispark-pro64) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY167   | 16MHz       | 14.50KB | 512B  |
| [Digispark Pro (32 byte buffer)](../boards/atmelavr/digispark-pro32.md#board-atmelavr-digispark-pro32)          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATTINY167   | 16MHz       | 14.50KB | 512B  |
| [Digispark USB](../boards/atmelavr/digispark-tiny.md#board-atmelavr-digispark-tiny)                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATTINY85    | 16MHz       | 5.87KB  | 512B  |
| [Digistump DigiX](../boards/atmelsam/digix.md#board-atmelsam-digix)                                             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |

### Diymore

| Name                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [F407VG](../boards/ststm32/diymore_f407vgt.md#board-ststm32-diymore-f407vgt) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VGT6 | 168MHz      | 1MB     | 128KB |

### Doit

| Name                                                                                              | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESP-Mx DevKit (ESP8285)](../boards/espressif8266/espmxdevkit.md#board-espressif8266-espmxdevkit) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [ESPDuino (ESP-13 Module)](../boards/espressif8266/espduino.md#board-espressif8266-espduino)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Dongsen Technology

| Name                                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Dongsen Tech Pocket 32](../boards/espressif32/pocket_32.md#board-espressif32-pocket-32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Dwengo

| Name                                                                  | Platform                                                | Debug   | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|---------------------------------------------------------|---------|------------|-------------|---------|-------|
| [Dwenguino](../boards/atmelavr/dwenguino.md#board-atmelavr-dwenguino) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No      | AT90USB646 | 16MHz       | 60KB    | 2KB   |

### DycodeX

| Name                                                                              | Platform                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESPectro Core](../boards/espressif8266/espectro.md#board-espressif8266-espectro) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [ESPectro32](../boards/espressif32/espectro32.md#board-espressif32-espectro32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |

### ESP32vn

| Name                                                                                          | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESP32vn IoT Uno](../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ESPert

| Name                                                                                                  | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESPresso Lite 1.0](../boards/espressif8266/espresso_lite_v1.md#board-espressif8266-espresso-lite-v1) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [ESPresso Lite 2.0](../boards/espressif8266/espresso_lite_v2.md#board-espressif8266-espresso-lite-v2) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### ESPino

| Name                                                                   | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [ESPino](../boards/espressif8266/espino.md#board-espressif8266-espino) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### ETBoard

| Name                                                                  | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ETBoard](../boards/espressif32/etboard.md#board-espressif32-etboard) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Ebyte

| Name                                                                                  | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Ebyte E77 Dev Board](../boards/ststm32/ebyte_e77_dev.md#board-ststm32-ebyte-e77-dev) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5CC | 48MHz       | 256KB   | 64KB  |

### Econode

| Name                                                                               | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Econode-L082CZ](../boards/ststm32/econode_l082cz.md#board-ststm32-econode-l082cz) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |

### Electronic SweetPeas

| Name                                                                                    | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Electronic SweetPeas ESP320](../boards/espressif32/esp320.md#board-espressif32-esp320) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Electronut Labs

| Name                                                                         | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Bluey nRF52832 IoT](../boards/nordicnrf52/bluey.md#board-nordicnrf52-bluey) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [hackaBLE](../boards/nordicnrf52/hackaBLE.md#board-nordicnrf52-hackable)     | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### Electrosmith

| Name                                                                                                                      | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Electrosmith Daisy](../boards/ststm32/electrosmith_daisy.md#board-ststm32-electrosmith-daisy)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |
| [Electrosmith Daisy Patch SM](../boards/ststm32/electrosmith_daisy_patch_sm.md#board-ststm32-electrosmith-daisy-patch-sm) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |
| [Electrosmith Daisy Petal SM](../boards/ststm32/electrosmith_daisy_petal_sm.md#board-ststm32-electrosmith-daisy-petal-sm) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H750IBK6 | 400MHz      | 128KB   | 512KB |

### Elektor

| Name                                                                                                       | Platform                                                | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Elektor LoRa Node Core F072C8 (128 kB)](../boards/ststm32/elektor_f072cb.md#board-ststm32-elektor-f072cb) | [ST STM32](../platforms/ststm32.md#platform-ststm32)    | External | STM32F072C8T6 | 48MHz       | 128KB   | 16KB  |
| [Elektor LoRa Node Core F072C8 (64 kB)](../boards/ststm32/elektor_f072c8.md#board-ststm32-elektor-f072c8)  | [ST STM32](../platforms/ststm32.md#platform-ststm32)    | External | STM32F072C8T6 | 48MHz       | 64KB    | 16KB  |
| [Elektor Uno R4](../boards/atmelavr/elektor_uno_r4.md#board-atmelavr-elektor-uno-r4)                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No       | ATMEGA328PB   | 16MHz       | 31.50KB | 2KB   |

### Engduino

| Name                                                                     | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Engduino 3](../boards/atmelavr/engduinov3.md#board-atmelavr-engduinov3) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### EnviroDIY

| Name                                                                   | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [EnviroDIY Mayfly](../boards/atmelavr/mayfly.md#board-atmelavr-mayfly) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |

### EspinalLab

| Name                                                                                                               | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [EspinalLab ATMegaZero ESP32-S2](../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |

### Espressif

| Name                                                                                                                                    | Platform                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESP32 Pico Kit](../boards/espressif32/pico32.md#board-espressif32-pico32)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ESP32S3 CAM LCD](../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP-WROOM-02](../boards/espressif8266/esp_wroom_02.md#board-espressif8266-esp-wroom-02)                                      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 2MB     | 80KB  |
| [Espressif ESP-WROVER-KIT](../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | On-board | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32 Dev Module](../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-C3-DevKitC-02](../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-C3-DevKitM-1](../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Kaluga-1 Kit](../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | On-board | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Saola-1](../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S3-Box](../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-DevKitM-1](../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-USB-OTG](../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP8266 ESP-12E](../boards/espressif8266/esp12e.md#board-espressif8266-esp12e)                                               | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Espressif Generic ESP8266 ESP-01 1M](../boards/espressif8266/esp01_1m.md#board-espressif8266-esp01-1m)                                 | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Espressif Generic ESP8266 ESP-01 512k](../boards/espressif8266/esp01.md#board-espressif8266-esp01)                                     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 512KB   | 80KB  |
| [Espressif Generic ESP8266 ESP-07 1MB](../boards/espressif8266/esp07.md#board-espressif8266-esp07)                                      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Espressif Generic ESP8266 ESP-07S](../boards/espressif8266/esp07s.md#board-espressif8266-esp07s)                                       | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Generic ESP8285 Module](../boards/espressif8266/esp8285.md#board-espressif8266-esp8285)                                                | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Phoenix 1.0](../boards/espressif8266/phoenix_v1.md#board-espressif8266-phoenix-v1)                                                     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [Phoenix 2.0](../boards/espressif8266/phoenix_v2.md#board-espressif8266-phoenix-v2)                                                     | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [WifInfo](../boards/espressif8266/wifinfo.md#board-espressif8266-wifinfo)                                                               | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 1MB     | 80KB  |

### Espressif Systems

| Name                                                                                                                   | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Espressif ESP32-PICO-DevKitM-2](../boards/espressif32/esp32-pico-devkitm-2.md#board-espressif32-esp32-pico-devkitm-2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 8MB     | 320KB |

### FYSETC

| Name                                                                             | Platform                                                | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|---------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [FYSETC F6 V1.3](../boards/atmelavr/fysetc_f6_13.md#board-atmelavr-fysetc-f6-13) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560    | 16MHz       | 252KB   | 8KB   |
| [FYSETC S6](../boards/ststm32/fysetc_s6.md#board-ststm32-fysetc-s6)              | [ST STM32](../platforms/ststm32.md#platform-ststm32)    | External | STM32F446VET6 | 168MHz      | 512KB   | 128KB |

### Fishino

| Name                                                                                             | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Fishino Piranha ESP-32](../boards/espressif32/piranha_esp32.md#board-espressif32-piranha-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Franzininho

| Name                                                                                                                         | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Franzininho WiFi](../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Franzininho WiFi MSC](../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### Fred

| Name                                                                               | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Frog Board ESP32](../boards/espressif32/frogboard.md#board-espressif32-frogboard) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Freenove

| Name                                                                                                                                               | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Freenove ESP32-Wrover](../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### Fubarino

| Name                                                                                           | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [Fubarino Mini](../boards/microchippic32/fubarino_mini.md#board-microchippic32-fubarino-mini)  | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128D | 48MHz       | 120KB   | 32KB  |
| [Fubarino SD (1.5)](../boards/microchippic32/fubarino_sd.md#board-microchippic32-fubarino-sd)  | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX795F512H | 80MHz       | 508KB   | 128KB |
| [Mini 2.0](../boards/microchippic32/fubarino_mini_20.md#board-microchippic32-fubarino-mini-20) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX270F256D | 48MHz       | 240KB   | 62KB  |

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

### Gimasi

| Name                                                                      | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Tuino 096](../boards/atmelsam/tuinozero96.md#board-atmelsam-tuinozero96) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### HONEYLemon

| Name                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [HONEYLemon](../boards/espressif32/honeylemon.md#board-espressif32-honeylemon) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### HY

| Name                                                                               | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Tiny STM103T](../boards/ststm32/hy_tinystm103tb.md#board-ststm32-hy-tinystm103tb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103TBU6 | 72MHz       | 128KB   | 20KB  |

### Hardkernel

| Name                                                                              | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ODROID-GO](../boards/espressif32/odroid_esp32.md#board-espressif32-odroid-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### Heltec

| Name                                                                                                                                                               | Platform                                                                    | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Heltec CubeCell Capsule Solar Sensor (HTCC-AC02)](../boards/heltec-cubecell/cubecell_capsule_solar_sensor.md#board-heltec-cubecell-cubecell-capsule-solar-sensor) | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6051 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-1/2AA Node (HTCC-AB02A)](../boards/heltec-cubecell/cubecell_node.md#board-heltec-cubecell-cubecell-node)                                          | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Board (HTCC-AB01)](../boards/heltec-cubecell/cubecell_board.md#board-heltec-cubecell-cubecell-board)                                              | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Board PRO (HTCC-AB03)](../boards/heltec-cubecell/cubecell_board_pro.md#board-heltec-cubecell-cubecell-board-pro)                                  | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6601 | 48MHz       | 224KB   | 224KB |
| [Heltec CubeCell-Board Plus (HTCC-AB02)](../boards/heltec-cubecell/cubecell_board_plus.md#board-heltec-cubecell-cubecell-board-plus)                               | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Board-V2 (HTCC-AB01-V2)](../boards/heltec-cubecell/cubecell_board_v2.md#board-heltec-cubecell-cubecell-board-v2)                                  | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Capsule (HTCC-AC01)](../boards/heltec-cubecell/cubecell_capsule.md#board-heltec-cubecell-cubecell-capsule)                                        | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-GPS (HTCC-AB02S)](../boards/heltec-cubecell/cubecell_gps.md#board-heltec-cubecell-cubecell-gps)                                                   | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Module (HTCC-AM01)](../boards/heltec-cubecell/cubecell_module.md#board-heltec-cubecell-cubecell-module)                                           | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Module Plus (HTCC-AM02)](../boards/heltec-cubecell/cubecell_module_plus.md#board-heltec-cubecell-cubecell-module-plus)                            | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Module-V2 (HTCC-AM01-V2)](../boards/heltec-cubecell/cubecell_module_v2.md#board-heltec-cubecell-cubecell-module-v2)                               | [Heltec CubeCell](../platforms/heltec-cubecell.md#platform-heltec-cubecell) | No       | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec WiFi Kit 32 (V3)](../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)            | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Heltec WiFi LoRa 32 (V3)](../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32)            | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Heltec Wifi kit 8](../boards/espressif8266/heltec_wifi_kit_8.md#board-espressif8266-heltec-wifi-kit-8)                                                            | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)      | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Heltec Automation

| Name                                                                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Heltec WiFi Kit 32](../boards/espressif32/heltec_wifi_kit_32.md#board-espressif32-heltec-wifi-kit-32)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [Heltec WiFi Kit 32 (V2)](../boards/espressif32/heltec_wifi_kit_32_v2.md#board-espressif32-heltec-wifi-kit-32-v2)              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec WiFi LoRa 32](../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Heltec WiFi LoRa 32 (V2)](../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec Wireless Stick](../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec Wireless Stick Lite](../boards/espressif32/heltec_wireless_stick_lite.md#board-espressif32-heltec-wireless-stick-lite) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### Hornbill

| Name                                                                                                  | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Hornbill ESP32 Dev](../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Hornbill ESP32 Minima](../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### INEX

| Name                                                                              | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [INEX OpenKB](../boards/espressif32/inex_openkb.md#board-espressif32-inex-openkb) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### ITEAD

| Name                                                                                     | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Sonoff Basic](../boards/espressif8266/sonoff_basic.md#board-espressif8266-sonoff-basic) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Sonoff S20](../boards/espressif8266/sonoff_s20.md#board-espressif8266-sonoff-s20)       | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Sonoff SV](../boards/espressif8266/sonoff_sv.md#board-espressif8266-sonoff-sv)          | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [Sonoff TH](../boards/espressif8266/sonoff_th.md#board-espressif8266-sonoff-th)          | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 1MB     | 80KB  |

### Imbrios

| Name                                                                                                         | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Imbrios LogSens V1P1](../boards/espressif32/imbrios-logsens-v1p1.md#board-espressif32-imbrios-logsens-v1p1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Intel

| Name                                                                                    | Platform                                                        | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|-----------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Arduino/Genuino 101](../boards/intel_arc32/genuino101.md#board-intel-arc32-genuino101) | [Intel ARC32](../platforms/intel_arc32.md#platform-intel-arc32) | No      | ARCV2EM | 32MHz       | 152KB   | 80KB  |

### IntoRobot

| Name                                                                            | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [IntoRobot Fig](../boards/espressif32/intorobot.md#board-espressif32-intorobot) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Invent One

| Name                                                                             | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Invent One](../boards/espressif8266/inventone.md#board-espressif8266-inventone) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### IoTaaP

| Name                                                                                          | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [IoTaaP Magnolia](../boards/espressif32/iotaap_magnolia.md#board-espressif32-iotaap-magnolia) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### KITS

| Name                                                                           | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [KITS ESP32 EDU](../boards/espressif32/kits-edu.md#board-espressif32-kits-edu) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Kinetic Dynamics

| Name                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Kinetic Dynamics Nebula S3](../boards/espressif32/nebulas3.md#board-espressif32-nebulas3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### LOGISENSES

| Name                                                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [LOGISENSES Senses Weizen](../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Labplus

| Name                                                                                          | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Labplus mPython](../boards/espressif32/labplus_mpython.md#board-espressif32-labplus-mpython) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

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

### Lifely.cc

| Name                                                                                                   | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Lifely Agrumino Lemon v4](../boards/espressif8266/agruminolemon.md#board-espressif8266-agruminolemon) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 2MB     | 80KB  |

### LightUp

| Name                                                            | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [LightUp](../boards/atmelavr/lightup.md#board-atmelavr-lightup) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### LilyGo

| Name                                                                                                      | Platform                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [LilyGo T-Display](../boards/espressif32/lilygo-t-display.md#board-espressif32-lilygo-t-display)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32         | 240MHz      | 4MB     | 320KB |
| [LilyGo T-Display-S3](../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3       | 240MHz      | 16MB    | 320KB |
| [LilyGo T3-S3](../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3       | 240MHz      | 4MB     | 320KB |
| [LilyGo T3-STM32](../boards/ststm32/lilygo_t3_stm32_v1.md#board-ststm32-lilygo-t3-stm32-v1)               | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32WLE5CCU7 | 48MHz       | 256KB   | 64KB  |

### Linino

| Name                                                       | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Linino One](../boards/atmelavr/one.md#board-atmelavr-one) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Lion:Bit

| Name                                                                                         | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Lion:Bit Dev Board](../boards/espressif32/lionbit.md#board-espressif32-lionbit)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Lion:Bit S3 STEM Dev Board](../boards/espressif32/lionbits3.md#board-espressif32-lionbits3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 4MB     | 320KB |

### LowPowerLab

| Name                                                                                            | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [LowPowerLab CurrentRanger](../boards/atmelsam/current_ranger.md#board-atmelsam-current-ranger) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | No       | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [LowPowerLab MightyHat](../boards/atmelavr/mightyhat.md#board-atmelavr-mightyhat)               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P  | 16MHz       | 31KB    | 2KB   |
| [LowPowerLab Moteino](../boards/atmelavr/moteino.md#board-atmelavr-moteino)                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P  | 16MHz       | 31.50KB | 2KB   |
| [LowPowerLab Moteino (8Mhz)](../boards/atmelavr/moteino8mhz.md#board-atmelavr-moteino8mhz)      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P  | 8MHz        | 31.50KB | 2KB   |
| [LowPowerLab MoteinoMEGA](../boards/atmelavr/moteinomega.md#board-atmelavr-moteinomega)         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 16MHz       | 127KB   | 16KB  |
| [Moteino M0](../boards/atmelsam/moteino_zero.md#board-atmelsam-moteino-zero)                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |

### M5Stack

| Name                                                                                                               | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [M5Stack AtomS3](../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack Core ESP32](../boards/espressif32/m5stack-core-esp32.md#board-espressif32-m5stack-core-esp32)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack Core ESP32 16M](../boards/espressif32/m5stack-core-esp32-16M.md#board-espressif32-m5stack-core-esp32-16m) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 520KB  |
| [M5Stack Core2](../boards/espressif32/m5stack-core2.md#board-espressif32-m5stack-core2)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack CoreS3](../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [M5Stack FIRE](../boards/espressif32/m5stack-fire.md#board-espressif32-m5stack-fire)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack GREY ESP32](../boards/espressif32/m5stack-grey.md#board-espressif32-m5stack-grey)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 520KB  |
| [M5Stack StampS3](../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack Station](../boards/espressif32/m5stack-station.md#board-espressif32-m5stack-station)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack Timer CAM](../boards/espressif32/m5stack-timer-cam.md#board-espressif32-m5stack-timer-cam)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack-ATOM](../boards/espressif32/m5stack-atom.md#board-espressif32-m5stack-atom)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack-Core Ink](../boards/espressif32/m5stack-coreink.md#board-espressif32-m5stack-coreink)                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stamp-Pico](../boards/espressif32/m5stamp-pico.md#board-espressif32-m5stamp-pico)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stick-C](../boards/espressif32/m5stick-c.md#board-espressif32-m5stick-c)                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |

### MECT SRL

| Name                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Namino Arancio](../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Namino Rosso](../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### MGBOT

| Name                                                                                        | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [MGBOT IOTIK 32A](../boards/espressif32/mgbot-iotik32a.md#board-espressif32-mgbot-iotik32a) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |
| [MGBOT IOTIK 32B](../boards/espressif32/mgbot-iotik32b.md#board-espressif32-mgbot-iotik32b) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MH-ET Live

| Name                                                                                                    | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [MH ET LIVE ESP32DevKIT](../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [MH ET LIVE ESP32MiniKit](../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### MXChip

| Name                                                                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Microsoft Azure IoT Development Kit (MXChip AZ3166)](../boards/ststm32/mxchip_az3166.md#board-ststm32-mxchip-az3166) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F412ZGT6 | 100MHz      | 1MB     | 256KB |

### Magicblocks.io

| Name                                                                     | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [MagicBit](../boards/espressif32/magicbit.md#board-espressif32-magicbit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MakerAsia

| Name                                                                            | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [MakerAsia KB32-FT](../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [MakerAsia Nano32](../boards/espressif32/nano32.md#board-espressif32-nano32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### Makerology

| Name                                                                               | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [DataStation Mini](../boards/microchippic32/dsmini.md#board-microchippic32-dsmini) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX150F128C | 40MHz       | 120KB   | 32KB  |

### Malyan

| Name                                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM     |
|------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|---------|
| [M200 V2](../boards/ststm32/malyanm200_f070cb.md#board-ststm32-malyanm200-f070cb)        | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F070CBT6 | 48MHz       | 120KB   | 14.81KB |
| [M300](../boards/ststm32/malyanm300_f070cb.md#board-ststm32-malyanm300-f070cb)           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F070CBT6 | 48MHz       | 120KB   | 14.81KB |
| [Malyan M200 V1](../boards/ststm32/malyanm200_f103cb.md#board-ststm32-malyanm200-f103cb) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103CBT6 | 72MHz       | 120KB   | 20KB    |

### MediaTek Labs

| Name                                                                              | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [LinkIt Smart 7688 Duo](../boards/atmelavr/smart7688.md#board-atmelavr-smart7688) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### Microchip

| Name                                                                                                              | Platform                                                            | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [AT90CAN128](../boards/atmelavr/AT90CAN128.md#board-atmelavr-at90can128)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | AT90CAN128  | 16MHz       | 128KB   | 4KB   |
| [AT90CAN32](../boards/atmelavr/AT90CAN32.md#board-atmelavr-at90can32)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | AT90CAN32   | 16MHz       | 32KB    | 2KB   |
| [AT90CAN64](../boards/atmelavr/AT90CAN64.md#board-atmelavr-at90can64)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | AT90CAN64   | 16MHz       | 64KB    | 4KB   |
| [ATmega128/A](../boards/atmelavr/ATmega128.md#board-atmelavr-atmega128)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA128   | 16MHz       | 128KB   | 4KB   |
| [ATmega1280](../boards/atmelavr/ATmega1280.md#board-atmelavr-atmega1280)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA1280  | 16MHz       | 128KB   | 8KB   |
| [ATmega1281](../boards/atmelavr/ATmega1281.md#board-atmelavr-atmega1281)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA1281  | 16MHz       | 128KB   | 8KB   |
| [ATmega1284](../boards/atmelavr/ATmega1284.md#board-atmelavr-atmega1284)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA1284  | 16MHz       | 128KB   | 16KB  |
| [ATmega1284P](../boards/atmelavr/ATmega1284P.md#board-atmelavr-atmega1284p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA1284P | 16MHz       | 128KB   | 16KB  |
| [ATmega16](../boards/atmelavr/ATmega16.md#board-atmelavr-atmega16)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA16    | 16MHz       | 16KB    | 1KB   |
| [ATmega1608](../boards/atmelmegaavr/ATmega1608.md#board-atmelmegaavr-atmega1608)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA1608  | 16MHz       | 16KB    | 2KB   |
| [ATmega1609](../boards/atmelmegaavr/ATmega1609.md#board-atmelmegaavr-atmega1609)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA1609  | 16MHz       | 16KB    | 2KB   |
| [ATmega162](../boards/atmelavr/ATmega162.md#board-atmelavr-atmega162)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA162   | 16MHz       | 16KB    | 1KB   |
| [ATmega164A](../boards/atmelavr/ATmega164A.md#board-atmelavr-atmega164a)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA164A  | 16MHz       | 16KB    | 1KB   |
| [ATmega164P/PA](../boards/atmelavr/ATmega164P.md#board-atmelavr-atmega164p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA164P  | 16MHz       | 16KB    | 1KB   |
| [ATmega165/A](../boards/atmelavr/ATmega165.md#board-atmelavr-atmega165)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA165A  | 16MHz       | 16KB    | 1KB   |
| [ATmega165P/PA](../boards/atmelavr/ATmega165P.md#board-atmelavr-atmega165p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA165P  | 16MHz       | 16KB    | 1KB   |
| [ATmega168/A](../boards/atmelavr/ATmega168.md#board-atmelavr-atmega168)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA168   | 16MHz       | 16KB    | 1KB   |
| [ATmega168P/PA](../boards/atmelavr/ATmega168P.md#board-atmelavr-atmega168p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA168P  | 16MHz       | 16KB    | 1KB   |
| [ATmega168PB](../boards/atmelavr/ATmega168PB.md#board-atmelavr-atmega168pb)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA168PB | 16MHz       | 16KB    | 1KB   |
| [ATmega169/P/PA](../boards/atmelavr/ATmega169P.md#board-atmelavr-atmega169p)                                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA169P  | 16MHz       | 16KB    | 1KB   |
| [ATmega169A](../boards/atmelavr/ATmega169A.md#board-atmelavr-atmega169a)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA169A  | 16MHz       | 16KB    | 1KB   |
| [ATmega2560](../boards/atmelavr/ATmega2560.md#board-atmelavr-atmega2560)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA2560  | 16MHz       | 256KB   | 8KB   |
| [ATmega2561](../boards/atmelavr/ATmega2561.md#board-atmelavr-atmega2561)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA2561  | 16MHz       | 256KB   | 8KB   |
| [ATmega32](../boards/atmelavr/ATmega32.md#board-atmelavr-atmega32)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA32    | 16MHz       | 32KB    | 2KB   |
| [ATmega3208](../boards/atmelmegaavr/ATmega3208.md#board-atmelmegaavr-atmega3208)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA3208  | 16MHz       | 32KB    | 4KB   |
| [ATmega3209](../boards/atmelmegaavr/ATmega3209.md#board-atmelmegaavr-atmega3209)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA3209  | 16MHz       | 32KB    | 4KB   |
| [ATmega324A](../boards/atmelavr/ATmega324A.md#board-atmelavr-atmega324a)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA324A  | 16MHz       | 32KB    | 2KB   |
| [ATmega324P](../boards/atmelavr/ATmega324P.md#board-atmelavr-atmega324p)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA324P  | 16MHz       | 32KB    | 2KB   |
| [ATmega324PA](../boards/atmelavr/ATmega324PA.md#board-atmelavr-atmega324pa)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA324PA | 16MHz       | 32KB    | 2KB   |
| [ATmega324PB](../boards/atmelavr/ATmega324PB.md#board-atmelavr-atmega324pb)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA324PB | 16MHz       | 32KB    | 2KB   |
| [ATmega325/A](../boards/atmelavr/ATmega325.md#board-atmelavr-atmega325)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA325   | 16MHz       | 32KB    | 2KB   |
| [ATmega3250/A](../boards/atmelavr/ATmega3250.md#board-atmelavr-atmega3250)                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA3250  | 16MHz       | 32KB    | 2KB   |
| [ATmega3250P/PA](../boards/atmelavr/ATmega3250P.md#board-atmelavr-atmega3250p)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA3250P | 16MHz       | 32KB    | 2KB   |
| [ATmega325P/PA](../boards/atmelavr/ATmega325P.md#board-atmelavr-atmega325p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA325P  | 16MHz       | 32KB    | 2KB   |
| [ATmega328](../boards/atmelavr/ATmega328.md#board-atmelavr-atmega328)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA328   | 16MHz       | 32KB    | 2KB   |
| [ATmega328P/PA](../boards/atmelavr/ATmega328P.md#board-atmelavr-atmega328p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA328P  | 16MHz       | 32KB    | 2KB   |
| [ATmega328PB](../boards/atmelavr/ATmega328PB.md#board-atmelavr-atmega328pb)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA328PB | 16MHz       | 32KB    | 2KB   |
| [ATmega329/A](../boards/atmelavr/ATmega329.md#board-atmelavr-atmega329)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA329   | 16MHz       | 32KB    | 2KB   |
| [ATmega3290/A](../boards/atmelavr/ATmega3290.md#board-atmelavr-atmega3290)                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA3290  | 16MHz       | 32KB    | 2KB   |
| [ATmega3290P/PA](../boards/atmelavr/ATmega3290P.md#board-atmelavr-atmega3290p)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA3290P | 16MHz       | 32KB    | 2KB   |
| [ATmega329P/PA](../boards/atmelavr/ATmega329P.md#board-atmelavr-atmega329p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA329P  | 16MHz       | 32KB    | 2KB   |
| [ATmega48/A](../boards/atmelavr/ATmega48.md#board-atmelavr-atmega48)                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA48    | 16MHz       | 4KB     | 512B  |
| [ATmega4808](../boards/atmelmegaavr/ATmega4808.md#board-atmelmegaavr-atmega4808)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA4808  | 16MHz       | 48KB    | 6KB   |
| [ATmega4809](../boards/atmelmegaavr/ATmega4809.md#board-atmelmegaavr-atmega4809)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA4809  | 16MHz       | 48KB    | 6KB   |
| [ATmega48P/PA](../boards/atmelavr/ATmega48P.md#board-atmelavr-atmega48p)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA48P   | 16MHz       | 4KB     | 512B  |
| [ATmega48PB](../boards/atmelavr/ATmega48PB.md#board-atmelavr-atmega48pb)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA48PB  | 16MHz       | 4KB     | 512B  |
| [ATmega64/A](../boards/atmelavr/ATmega64.md#board-atmelavr-atmega64)                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA64    | 16MHz       | 64KB    | 4KB   |
| [ATmega640](../boards/atmelavr/ATmega640.md#board-atmelavr-atmega640)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA640   | 16MHz       | 64KB    | 8KB   |
| [ATmega644/A](../boards/atmelavr/ATmega644A.md#board-atmelavr-atmega644a)                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA644A  | 16MHz       | 64KB    | 4KB   |
| [ATmega644P/PA](../boards/atmelavr/ATmega644P.md#board-atmelavr-atmega644p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA644P  | 16MHz       | 64KB    | 4KB   |
| [ATmega645/A](../boards/atmelavr/ATmega645.md#board-atmelavr-atmega645)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA645   | 16MHz       | 64KB    | 4KB   |
| [ATmega6450/A](../boards/atmelavr/ATmega6450.md#board-atmelavr-atmega6450)                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA6450  | 16MHz       | 64KB    | 4KB   |
| [ATmega6450P](../boards/atmelavr/ATmega6450P.md#board-atmelavr-atmega6450p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA6450P | 16MHz       | 64KB    | 4KB   |
| [ATmega645P](../boards/atmelavr/ATmega645P.md#board-atmelavr-atmega645p)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA645P  | 16MHz       | 64KB    | 4KB   |
| [ATmega649/A](../boards/atmelavr/ATmega649.md#board-atmelavr-atmega649)                                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA649   | 16MHz       | 64KB    | 4KB   |
| [ATmega6490/A](../boards/atmelavr/ATmega6490.md#board-atmelavr-atmega6490)                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA6490  | 16MHz       | 64KB    | 4KB   |
| [ATmega6490P](../boards/atmelavr/ATmega6490P.md#board-atmelavr-atmega6490p)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA6490P | 16MHz       | 64KB    | 4KB   |
| [ATmega649P](../boards/atmelavr/ATmega649P.md#board-atmelavr-atmega649p)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA649P  | 16MHz       | 64KB    | 4KB   |
| [ATmega8/A](../boards/atmelavr/ATmega8.md#board-atmelavr-atmega8)                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA8     | 16MHz       | 8KB     | 1KB   |
| [ATmega808](../boards/atmelmegaavr/ATmega808.md#board-atmelmegaavr-atmega808)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA808   | 16MHz       | 8KB     | 1KB   |
| [ATmega809](../boards/atmelmegaavr/ATmega809.md#board-atmelmegaavr-atmega809)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA809   | 16MHz       | 8KB     | 1KB   |
| [ATmega8515](../boards/atmelavr/ATmega8515.md#board-atmelavr-atmega8515)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA8515  | 16MHz       | 8KB     | 512B  |
| [ATmega8535](../boards/atmelavr/ATmega8535.md#board-atmelavr-atmega8535)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA8535  | 16MHz       | 8KB     | 512B  |
| [ATmega88/A](../boards/atmelavr/ATmega88.md#board-atmelavr-atmega88)                                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA88    | 16MHz       | 8KB     | 1KB   |
| [ATmega88P/PA](../boards/atmelavr/ATmega88P.md#board-atmelavr-atmega88p)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATMEGA88P   | 16MHz       | 8KB     | 1KB   |
| [ATmega88PB](../boards/atmelavr/ATmega88PB.md#board-atmelavr-atmega88pb)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | No       | ATMEGA88PB  | 16MHz       | 8KB     | 1KB   |
| [ATtiny13](../boards/atmelavr/attiny13.md#board-atmelavr-attiny13)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATTINY13    | 9MHz        | 1KB     | 64B   |
| [ATtiny13A](../boards/atmelavr/attiny13a.md#board-atmelavr-attiny13a)                                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)             | External | ATTINY13A   | 9MHz        | 1KB     | 64B   |
| [ATtiny1604](../boards/atmelmegaavr/ATtiny1604.md#board-atmelmegaavr-attiny1604)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1604  | 16MHz       | 16KB    | 1KB   |
| [ATtiny1606](../boards/atmelmegaavr/ATtiny1606.md#board-atmelmegaavr-attiny1606)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1606  | 16MHz       | 16KB    | 1KB   |
| [ATtiny1607](../boards/atmelmegaavr/ATtiny1607.md#board-atmelmegaavr-attiny1607)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1607  | 16MHz       | 16KB    | 1KB   |
| [ATtiny1614](../boards/atmelmegaavr/ATtiny1614.md#board-atmelmegaavr-attiny1614)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1614  | 16MHz       | 16KB    | 2KB   |
| [ATtiny1616](../boards/atmelmegaavr/ATtiny1616.md#board-atmelmegaavr-attiny1616)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1616  | 16MHz       | 16KB    | 2KB   |
| [ATtiny1617](../boards/atmelmegaavr/ATtiny1617.md#board-atmelmegaavr-attiny1617)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1617  | 16MHz       | 16KB    | 2KB   |
| [ATtiny1624](../boards/atmelmegaavr/ATtiny1624.md#board-atmelmegaavr-attiny1624)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1624  | 16MHz       | 16KB    | 2KB   |
| [ATtiny1626](../boards/atmelmegaavr/ATtiny1626.md#board-atmelmegaavr-attiny1626)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1626  | 16MHz       | 16KB    | 2KB   |
| [ATtiny1627](../boards/atmelmegaavr/ATtiny1627.md#board-atmelmegaavr-attiny1627)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY1627  | 16MHz       | 16KB    | 2KB   |
| [ATtiny202](../boards/atmelmegaavr/ATtiny202.md#board-atmelmegaavr-attiny202)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY202   | 16MHz       | 2KB     | 128B  |
| [ATtiny204](../boards/atmelmegaavr/ATtiny204.md#board-atmelmegaavr-attiny204)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY204   | 16MHz       | 2KB     | 128B  |
| [ATtiny212](../boards/atmelmegaavr/ATtiny212.md#board-atmelmegaavr-attiny212)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY212   | 16MHz       | 2KB     | 128B  |
| [ATtiny214](../boards/atmelmegaavr/ATtiny214.md#board-atmelmegaavr-attiny214)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY214   | 16MHz       | 2KB     | 128B  |
| [ATtiny3216](../boards/atmelmegaavr/ATtiny3216.md#board-atmelmegaavr-attiny3216)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY3216  | 16MHz       | 32KB    | 2KB   |
| [ATtiny3217](../boards/atmelmegaavr/ATtiny3217.md#board-atmelmegaavr-attiny3217)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY3217  | 16MHz       | 32KB    | 2KB   |
| [ATtiny3224](../boards/atmelmegaavr/ATtiny3224.md#board-atmelmegaavr-attiny3224)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY3224  | 16MHz       | 32KB    | 3KB   |
| [ATtiny3226](../boards/atmelmegaavr/ATtiny3226.md#board-atmelmegaavr-attiny3226)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY3226  | 16MHz       | 32KB    | 3KB   |
| [ATtiny3227](../boards/atmelmegaavr/ATtiny3227.md#board-atmelmegaavr-attiny3227)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY3227  | 16MHz       | 32KB    | 3KB   |
| [ATtiny402](../boards/atmelmegaavr/ATtiny402.md#board-atmelmegaavr-attiny402)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY402   | 16MHz       | 4KB     | 256B  |
| [ATtiny404](../boards/atmelmegaavr/ATtiny404.md#board-atmelmegaavr-attiny404)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY404   | 16MHz       | 4KB     | 256B  |
| [ATtiny406](../boards/atmelmegaavr/ATtiny406.md#board-atmelmegaavr-attiny406)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY406   | 16MHz       | 4KB     | 256B  |
| [ATtiny412](../boards/atmelmegaavr/ATtiny412.md#board-atmelmegaavr-attiny412)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY412   | 16MHz       | 4KB     | 256B  |
| [ATtiny414](../boards/atmelmegaavr/ATtiny414.md#board-atmelmegaavr-attiny414)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY414   | 16MHz       | 4KB     | 256B  |
| [ATtiny416](../boards/atmelmegaavr/ATtiny416.md#board-atmelmegaavr-attiny416)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY416   | 16MHz       | 4KB     | 256B  |
| [ATtiny416 Xplained Nano](../boards/atmelmegaavr/xplained_nano_416.md#board-atmelmegaavr-xplained-nano-416)       | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY416   | 20MHz       | 4KB     | 256B  |
| [ATtiny417](../boards/atmelmegaavr/ATtiny417.md#board-atmelmegaavr-attiny417)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY417   | 16MHz       | 4KB     | 256B  |
| [ATtiny424](../boards/atmelmegaavr/ATtiny424.md#board-atmelmegaavr-attiny424)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY424   | 16MHz       | 4KB     | 512B  |
| [ATtiny426](../boards/atmelmegaavr/ATtiny426.md#board-atmelmegaavr-attiny426)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY426   | 16MHz       | 4KB     | 512B  |
| [ATtiny427](../boards/atmelmegaavr/ATtiny427.md#board-atmelmegaavr-attiny427)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY427   | 16MHz       | 4KB     | 512B  |
| [ATtiny804](../boards/atmelmegaavr/ATtiny804.md#board-atmelmegaavr-attiny804)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY804   | 16MHz       | 8KB     | 512B  |
| [ATtiny806](../boards/atmelmegaavr/ATtiny806.md#board-atmelmegaavr-attiny806)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY806   | 16MHz       | 8KB     | 512B  |
| [ATtiny807](../boards/atmelmegaavr/ATtiny807.md#board-atmelmegaavr-attiny807)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY807   | 16MHz       | 8KB     | 512B  |
| [ATtiny814](../boards/atmelmegaavr/ATtiny814.md#board-atmelmegaavr-attiny814)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY814   | 16MHz       | 8KB     | 512B  |
| [ATtiny816](../boards/atmelmegaavr/ATtiny816.md#board-atmelmegaavr-attiny816)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY816   | 16MHz       | 8KB     | 512B  |
| [ATtiny817](../boards/atmelmegaavr/ATtiny817.md#board-atmelmegaavr-attiny817)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY817   | 16MHz       | 8KB     | 512B  |
| [ATtiny824](../boards/atmelmegaavr/ATtiny824.md#board-atmelmegaavr-attiny824)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY824   | 16MHz       | 8KB     | 1KB   |
| [ATtiny826](../boards/atmelmegaavr/ATtiny826.md#board-atmelmegaavr-attiny826)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY826   | 16MHz       | 8KB     | 1KB   |
| [ATtiny827](../boards/atmelmegaavr/ATtiny827.md#board-atmelmegaavr-attiny827)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATTINY827   | 16MHz       | 8KB     | 1KB   |
| [AVR-IoT WG Development Board](../boards/atmelmegaavr/avr_iot_wg.md#board-atmelmegaavr-avr-iot-wg)                | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA4808  | 16MHz       | 48KB    | 6KB   |
| [AVR128DA28](../boards/atmelmegaavr/AVR128DA28.md#board-atmelmegaavr-avr128da28)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DA28  | 24MHz       | 128KB   | 16KB  |
| [AVR128DA32](../boards/atmelmegaavr/AVR128DA32.md#board-atmelmegaavr-avr128da32)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DA32  | 24MHz       | 128KB   | 16KB  |
| [AVR128DA48](../boards/atmelmegaavr/AVR128DA48.md#board-atmelmegaavr-avr128da48)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DA48  | 24MHz       | 128KB   | 16KB  |
| [AVR128DA64](../boards/atmelmegaavr/AVR128DA64.md#board-atmelmegaavr-avr128da64)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DA64  | 24MHz       | 128KB   | 16KB  |
| [AVR128DB28](../boards/atmelmegaavr/AVR128DB28.md#board-atmelmegaavr-avr128db28)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DB28  | 24MHz       | 128KB   | 16KB  |
| [AVR128DB32](../boards/atmelmegaavr/AVR128DB32.md#board-atmelmegaavr-avr128db32)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DB32  | 24MHz       | 128KB   | 16KB  |
| [AVR128DB48](../boards/atmelmegaavr/AVR128DB48.md#board-atmelmegaavr-avr128db48)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DB48  | 24MHz       | 128KB   | 16KB  |
| [AVR128DB64](../boards/atmelmegaavr/AVR128DB64.md#board-atmelmegaavr-avr128db64)                                  | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DB64  | 24MHz       | 128KB   | 16KB  |
| [AVR32DA28](../boards/atmelmegaavr/AVR32DA28.md#board-atmelmegaavr-avr32da28)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR32DA28   | 24MHz       | 32KB    | 4KB   |
| [AVR32DA32](../boards/atmelmegaavr/AVR32DA32.md#board-atmelmegaavr-avr32da32)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR32DA32   | 24MHz       | 32KB    | 4KB   |
| [AVR32DA48](../boards/atmelmegaavr/AVR32DA48.md#board-atmelmegaavr-avr32da48)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR32DA48   | 24MHz       | 32KB    | 4KB   |
| [AVR32DB28](../boards/atmelmegaavr/AVR32DB28.md#board-atmelmegaavr-avr32db28)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR32DB28   | 24MHz       | 32KB    | 4KB   |
| [AVR32DB32](../boards/atmelmegaavr/AVR32DB32.md#board-atmelmegaavr-avr32db32)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR32DB32   | 24MHz       | 32KB    | 4KB   |
| [AVR32DB48](../boards/atmelmegaavr/AVR32DB48.md#board-atmelmegaavr-avr32db48)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR32DB48   | 24MHz       | 32KB    | 4KB   |
| [AVR64DA28](../boards/atmelmegaavr/AVR64DA28.md#board-atmelmegaavr-avr64da28)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DA28   | 24MHz       | 64KB    | 8KB   |
| [AVR64DA32](../boards/atmelmegaavr/AVR64DA32.md#board-atmelmegaavr-avr64da32)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DA32   | 24MHz       | 64KB    | 8KB   |
| [AVR64DA48](../boards/atmelmegaavr/AVR64DA48.md#board-atmelmegaavr-avr64da48)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DA48   | 24MHz       | 64KB    | 8KB   |
| [AVR64DA64](../boards/atmelmegaavr/AVR64DA64.md#board-atmelmegaavr-avr64da64)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DA64   | 24MHz       | 64KB    | 8KB   |
| [AVR64DB28](../boards/atmelmegaavr/AVR64DB28.md#board-atmelmegaavr-avr64db28)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DB28   | 24MHz       | 64KB    | 8KB   |
| [AVR64DB32](../boards/atmelmegaavr/AVR64DB32.md#board-atmelmegaavr-avr64db32)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DB32   | 24MHz       | 64KB    | 8KB   |
| [AVR64DB48](../boards/atmelmegaavr/AVR64DB48.md#board-atmelmegaavr-avr64db48)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DB48   | 24MHz       | 64KB    | 8KB   |
| [AVR64DB64](../boards/atmelmegaavr/AVR64DB64.md#board-atmelmegaavr-avr64db64)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DB64   | 24MHz       | 64KB    | 8KB   |
| [AVR64DD14](../boards/atmelmegaavr/AVR64DD14.md#board-atmelmegaavr-avr64dd14)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DD14   | 24MHz       | 64KB    | 8KB   |
| [AVR64DD20](../boards/atmelmegaavr/AVR64DD20.md#board-atmelmegaavr-avr64dd20)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DD20   | 24MHz       | 64KB    | 8KB   |
| [AVR64DD28](../boards/atmelmegaavr/AVR64DD28.md#board-atmelmegaavr-avr64dd28)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DD28   | 24MHz       | 64KB    | 8KB   |
| [AVR64DD32](../boards/atmelmegaavr/AVR64DD32.md#board-atmelmegaavr-avr64dd32)                                     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR64DD32   | 24MHz       | 64KB    | 8KB   |
| [Curiosity Nano ATmega4809](../boards/atmelmegaavr/curiosity_nano_4809.md#board-atmelmegaavr-curiosity-nano-4809) | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA4809  | 16MHz       | 48KB    | 6KB   |
| [Curiosity Nano AVR128DA48](../boards/atmelmegaavr/curiosity_nano_da.md#board-atmelmegaavr-curiosity-nano-da)     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DA48  | 24MHz       | 128KB   | 16KB  |
| [Curiosity Nano AVR128DB48](../boards/atmelmegaavr/curiosity_nano_db.md#board-atmelmegaavr-curiosity-nano-db)     | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | AVR128DB48  | 24MHz       | 128KB   | 16KB  |
| [Xplained Pro ATmega4809](../boards/atmelmegaavr/xplained_pro_4809.md#board-atmelmegaavr-xplained-pro-4809)       | [Atmel megaAVR](../platforms/atmelmegaavr.md#platform-atmelmegaavr) | No       | ATMEGA4809  | 16MHz       | 48KB    | 6KB   |

### Microduino

| Name                                                                                                            | Platform                                                         | Debug    | MCU           | Frequency   | Flash    | RAM    |
|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|----------|--------|
| [Microduino Core (Atmega168PA@16M,5V)](../boards/atmelavr/168pa16m.md#board-atmelavr-168pa16m)                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA168P    | 16MHz       | 15.50KB  | 1KB    |
| [Microduino Core (Atmega168PA@8M,3.3V)](../boards/atmelavr/168pa8m.md#board-atmelavr-168pa8m)                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA168P    | 8MHz        | 15.50KB  | 1KB    |
| [Microduino Core (Atmega328P@16M,5V)](../boards/atmelavr/328p16m.md#board-atmelavr-328p16m)                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Microduino Core (Atmega328P@8M,3.3V)](../boards/atmelavr/328p8m.md#board-atmelavr-328p8m)                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [Microduino Core ESP32](../boards/espressif32/microduino-core-esp32.md#board-espressif32-microduino-core-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32         | 240MHz      | 4MB      | 320KB  |
| [Microduino Core STM32 to Flash](../boards/ststm32/microduino32_flash.md#board-ststm32-microduino32-flash)      | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F103CBT6 | 72MHz       | 105.47KB | 20KB   |
| [Microduino Core USB (ATmega32U4@16M,5V)](../boards/atmelavr/32u416m.md#board-atmelavr-32u416m)                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Microduino Core+ (ATmega1284P@16M,5V)](../boards/atmelavr/1284p16m.md#board-atmelavr-1284p16m)                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA1284P   | 16MHz       | 127KB    | 16KB   |
| [Microduino Core+ (ATmega1284P@8M,3.3V)](../boards/atmelavr/1284p8m.md#board-atmelavr-1284p8m)                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [Microduino Core+ (Atmega644PA@16M,5V)](../boards/atmelavr/644pa16m.md#board-atmelavr-644pa16m)                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA644P    | 16MHz       | 63KB     | 4KB    |
| [Microduino Core+ (Atmega644PA@8M,3.3V)](../boards/atmelavr/644pa8m.md#board-atmelavr-644pa8m)                  | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA644P    | 8MHz        | 63KB     | 4KB    |

### Midatronics

| Name                                                                   | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [MKR Sharky](../boards/ststm32/mkr_sharky.md#board-ststm32-mkr-sharky) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WB55CG | 64MHz       | 512KB   | 192KB |

### MikroElektronika

| Name                                                                                                           | Platform                                                                  | Debug   | MCU            | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|----------------|-------------|---------|-------|
| [MikroElektronika Clicker 2](../boards/microchippic32/clicker2.md#board-microchippic32-clicker2)               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX460F512L   | 80MHz       | 508KB   | 32KB  |
| [MikroElektronika Flip N Click MZ](../boards/microchippic32/flipnclickmz.md#board-microchippic32-flipnclickmz) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MZ2048EFH100 | 252MHz      | 1.98MB  | 512KB |

### MotorGo

| Name                                                                                                  | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [MotorGo Mini 1 (ESP32-S3)](../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Munich Labs

| Name                                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Munich Labs RedPill ESP32-S3](../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Netduino

| Name                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [N2+](../boards/ststm32/netduino2plus.md#board-ststm32-netduino2plus) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |

### NodeMCU

| Name                                                                                               | Platform                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [NodeMCU 0.9 (ESP-12 Module)](../boards/espressif8266/nodemcu.md#board-espressif8266-nodemcu)      | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [NodeMCU 1.0 (ESP-12E Module)](../boards/espressif8266/nodemcuv2.md#board-espressif8266-nodemcuv2) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [NodeMCU-32S](../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |

### Noduino

| Name                                                                          | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Noduino Quantum](../boards/espressif32/quantum.md#board-espressif32-quantum) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### Nordic

| Name                                                                                                                      | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Nordic Beacon Kit (PCA20006)](../boards/nordicnrf51/nrf51_beacon.md#board-nordicnrf51-nrf51-beacon)                      | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF51 Dongle (PCA10031)](../boards/nordicnrf51/nrf51_dongle.md#board-nordicnrf51-nrf51-dongle)                    | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF51X22 Development Kit(PCA1000X)](../boards/nordicnrf51/nrf51_dk.md#board-nordicnrf51-nrf51-dk)                 | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822 | 32MHz       | 256KB   | 32KB  |
| [Nordic nRF52-DK](../boards/nordicnrf52/nrf52_dk.md#board-nordicnrf52-nrf52-dk)                                           | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [Nordic nRF52840-DK](../boards/nordicnrf52/nrf52840_dk.md#board-nordicnrf52-nrf52840-dk)                                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 1MB     | 256KB |
| [Nordic nRF52840-DK (Adafruit BSP)](../boards/nordicnrf52/nrf52840_dk_adafruit.md#board-nordicnrf52-nrf52840-dk-adafruit) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52840 | 64MHz       | 796KB   | 243KB |

### OLIMEX

| Name                                                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [OLIMEX ESP32-DevKit-LiPo](../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-EVB](../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-GATEWAY](../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PRO](../boards/espressif32/esp32-pro.md#board-espressif32-esp32-pro)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PoE](../boards/espressif32/esp32-poe.md#board-espressif32-esp32-poe)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PoE-ISO](../boards/espressif32/esp32-poe-iso.md#board-espressif32-esp32-poe-iso)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### OROCA

| Name                                                                                 | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [OROCA EduBot](../boards/espressif32/oroca_edubot.md#board-espressif32-oroca-edubot) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### OSHChip

| Name                                                                  | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [OSHChip](../boards/nordicnrf51/oshchip.md#board-nordicnrf51-oshchip) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | External | NRF51822 | 32MHz       | 256KB   | 32KB  |

### Olimex

| Name                                                                                               | Platform                                                                  | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [OLIMEXINO-STM32](../boards/ststm32/olimexino.md#board-ststm32-olimexino)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex MOD-WIFI-ESP8266(-DEV)](../boards/espressif8266/modwifi.md#board-espressif8266-modwifi)    | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266       | 80MHz       | 2MB     | 80KB  |
| [Olimex OLIMEXINO-STM32F3](../boards/ststm32/olimexino_stm32f3.md#board-ststm32-olimexino-stm32f3) | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F303RCT6 | 72MHz       | 256KB   | 40KB  |
| [Olimex PIC32-PINGUINO](../boards/microchippic32/pinguino32.md#board-microchippic32-pinguino32)    | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No       | 32MX440F256H  | 80MHz       | 252KB   | 32KB  |
| [Olimex STM32-H103](../boards/ststm32/olimex_f103.md#board-ststm32-olimex-f103)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F103RBT6 | 72MHz       | 128KB   | 20KB  |
| [Olimex STM32-P405](../boards/ststm32/olimex_p405.md#board-ststm32-olimex-p405)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-E407](../boards/ststm32/olimex_e407.md#board-ststm32-olimex-e407)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |
| [STM32-H407](../boards/ststm32/olimex_h407.md#board-ststm32-olimex-h407)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### Onehorse

| Name                                                                                                | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Onehorse ESP32 Dev Module](../boards/espressif32/onehorse32dev.md#board-espressif32-onehorse32dev) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### OpenBCI

| Name                                                                              | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [OpenBCI 32bit](../boards/microchippic32/openbci.md#board-microchippic32-openbci) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128B | 40MHz       | 120KB   | 32KB  |

### OpenEnergyMonitor

| Name                                                                           | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [OpenEnergyMonitor emonPi](../boards/atmelavr/emonpi.md#board-atmelavr-emonpi) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |

### PONTECH

| Name                                                                                         | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [PONTECH UAV100](../boards/microchippic32/usbono_pic32.md#board-microchippic32-usbono-pic32) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX440F512H | 80MHz       | 508KB   | 32KB  |

### PYBStick

| Name                                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [PYBSTICK26 Duino](../boards/ststm32/pybstick26_duino.md#board-ststm32-pybstick26-duino) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F072RB   | 48MHz       | 128KB   | 16KB  |
| [PYBStick 26 Pro](../boards/ststm32/pybstick26_pro.md#board-ststm32-pybstick26-pro)      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F412RE   | 100MHz      | 512KB   | 256KB |
| [PYBStick Lite 26](../boards/ststm32/pybstick26_lite.md#board-ststm32-pybstick26-lite)   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |
| [PYBStick Standard 26](../boards/ststm32/pybstick26_std.md#board-ststm32-pybstick26-std) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |

### PanStamp

| Name                                                                         | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [PanStamp AVR](../boards/atmelavr/panStampAVR.md#board-atmelavr-panstampavr) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |

### Particle

| Name                                                                                       | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Particle Xenon](../boards/nordicnrf52/particle_xenon.md#board-nordicnrf52-particle-xenon) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840 | 64MHz       | 796KB   | 243KB |

### Piconomix

| Name                                                                                        | Platform                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Piconomix PX-HER0](../boards/ststm32/piconomix_px_her0.md#board-ststm32-piconomix-px-her0) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L072RB | 32MHz       | 128KB   | 20KB  |

### Pinoccio

| Name                                                                     | Platform                                                | Debug   | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|---------------------------------------------------------|---------|---------------|-------------|---------|-------|
| [Pinoccio Scout](../boards/atmelavr/pinoccio.md#board-atmelavr-pinoccio) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No      | ATMEGA256RFR2 | 16MHz       | 248KB   | 32KB  |

### Pololu Corporation

| Name                                                                             | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Pololu A-Star 32U4](../boards/atmelavr/a-star32U4.md#board-atmelavr-a-star32u4) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Pontech

| Name                                                                                           | Platform                                                                  | Debug   | MCU            | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|----------------|-------------|---------|-------|
| [Pontech NoFire](../boards/microchippic32/nofire.md#board-microchippic32-nofire)               | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MZ2048EFG100 | 200MHz      | 1.98MB  | 512KB |
| [Pontech Quick240](../boards/microchippic32/quick240_usb.md#board-microchippic32-quick240-usb) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |

### PowerFeather

| Name                                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESP32-S3 PowerFeather](../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### PrntrBoard

| Name                                                                  | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [PrntrBoard V2](../boards/ststm32/prntr_v2.md#board-ststm32-prntr-v2) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6 | 168MHz      | 512KB   | 128KB |

### ProtoCentral

| Name                                                                                         | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ProtoCentral HealthyPi 4](../boards/espressif32/healthypi4.md#board-espressif32-healthypi4) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Prusa 3D

| Name                                                                                                                       | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Original Prusa i3 MK3 Multi Material 2.0 Upgrade](../boards/atmelavr/prusa_mm_control.md#board-atmelavr-prusa-mm-control) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Prusa RAMBo](../boards/atmelavr/prusa_rambo.md#board-atmelavr-prusa-rambo)                                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB    |

### Punch Through

| Name                                                                                          | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [LightBlue Bean](../boards/atmelavr/lightblue-bean.md#board-atmelavr-lightblue-bean)          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [LightBlue Bean+](../boards/atmelavr/lightblue-beanplus.md#board-atmelavr-lightblue-beanplus) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Pycom Ltd.

| Name                                                                        | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [Pycom GPy](../boards/espressif32/pycom_gpy.md#board-espressif32-pycom-gpy) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy](../boards/espressif32/lopy.md#board-espressif32-lopy)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy4](../boards/espressif32/lopy4.md#board-espressif32-lopy4)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 1.25MB |
| [Pycom WiPy3](../boards/espressif32/wipy3.md#board-espressif32-wipy3)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 1.25MB |

### Qmobot LLP

| Name                                                            | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Qchip](../boards/espressif32/qchip.md#board-espressif32-qchip) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Quirkbot

| Name                                                               | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Quirkbot](../boards/atmelavr/quirkbot.md#board-atmelavr-quirkbot) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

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

| Name                                                                                                                                                | Platform                                                         | Debug    | MCU           | Frequency   | Flash    | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|----------|-------|
| [RYMCU ESP32-C3-DevKitM-1](../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3       | 160MHz      | 4MB      | 320KB |
| [RYMCU ESP32-DevKitC](../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32         | 240MHz      | 4MB      | 320KB |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3       | 240MHz      | 8MB      | 320KB |
| [RYMCU Nebula Pi F103VE (64k RAM. 512k Flash)](../boards/ststm32/rymcu_nebulapi_f103ve.md#board-ststm32-rymcu-nebulapi-f103ve)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F103VET6 | 72MHz       | 512KB    | 64KB  |
| [RYMCU STM32F407VE (192k RAM. 512k Flash)](../boards/ststm32/rymcu_f407ve.md#board-ststm32-rymcu-f407ve)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F407VET6 | 168MHz      | 502.23KB | 128KB |

### Raspberry Pi

| Name                                                                      | Platform                                                                | Debug    | MCU    | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|-------------------------------------------------------------------------|----------|--------|-------------|---------|-------|
| [Raspberry Pi Pico](../boards/raspberrypi/pico.md#board-raspberrypi-pico) | [Raspberry Pi RP2040](../platforms/raspberrypi.md#platform-raspberrypi) | External | RP2040 | 133MHz      | 2MB     | 264KB |

### Raytac

| Name                                                                                                       | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Raytac MDBT50Q-RX Dongle](../boards/nordicnrf52/raytac_mdbt50q_rx.md#board-nordicnrf52-raytac-mdbt50q-rx) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52840 | 64MHz       | 796KB   | 243KB |

### RedBearLab

| Name                                                                                                            | Platform                                                         | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [RedBearLab BLE Nano 1.5](../boards/nordicnrf51/redBearLabBLENano.md#board-nordicnrf51-redbearlabblenano)       | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822   | 16MHz       | 256KB   | 32KB   |
| [RedBearLab BLE Nano 2](../boards/nordicnrf52/redbear_blenano2.md#board-nordicnrf52-redbear-blenano2)           | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832   | 64MHz       | 512KB   | 64KB   |
| [RedBearLab Blend](../boards/atmelavr/blend.md#board-atmelavr-blend)                                            | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [RedBearLab Blend 2](../boards/nordicnrf52/redbear_blend2.md#board-nordicnrf52-redbear-blend2)                  | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832   | 64MHz       | 512KB   | 64KB   |
| [RedBearLab Blend Micro 3.3V/16MHz (overclock)](../boards/atmelavr/blendmicro16.md#board-atmelavr-blendmicro16) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [RedBearLab Blend Micro 3.3V/8MHz](../boards/atmelavr/blendmicro8.md#board-atmelavr-blendmicro8)                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)          | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [RedBearLab nRF51822](../boards/nordicnrf51/redBearLab.md#board-nordicnrf51-redbearlab)                         | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | On-board | NRF51822   | 16MHz       | 256KB   | 16KB   |

### RemRam

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [3D printer controller](../boards/ststm32/remram_v1.md#board-ststm32-remram-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F765VIT6 | 216MHz      | 2MB     | 512KB |

### RepRap

| Name                                                                           | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [RepRap RAMBo](../boards/atmelavr/reprap_rambo.md#board-atmelavr-reprap-rambo) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB   |

### ReprapWorld

| Name                                                                                 | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Minitronics v2.0](../boards/atmelsam/minitronics20.md#board-atmelsam-minitronics20) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A | 48MHz       | 256KB   | 32KB  |

### RoboHeart

| Name                                                                                                   | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [RoboHeart Hercules](../boards/espressif32/roboheart_hercules.md#board-espressif32-roboheart-hercules) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### RobotDyn

| Name                                                                                                       | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [BlackPill F303CC](../boards/ststm32/robotdyn_blackpill_f303cc.md#board-ststm32-robotdyn-blackpill-f303cc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F303CCT6 | 72MHz       | 256KB   | 40KB  |

### RoboticsBrno

| Name                                                                         | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ALKS ESP32](../boards/espressif32/alksesp32.md#board-espressif32-alksesp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### S.ODI

| Name                                                                                 | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [S.ODI Ultra v1](../boards/espressif32/s_odi_ultra.md#board-espressif32-s-odi-ultra) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### SG-O

| Name                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SG-O AirMon](../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### SODAQ

| Name                                                                                 | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [SODAQ Autonomo](../boards/atmelsam/sodaq_autonomo.md#board-atmelsam-sodaq-autonomo) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ ExpLoRer](../boards/atmelsam/sodaq_explorer.md#board-atmelsam-sodaq-explorer) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ GaLoRa](../boards/atmelavr/sodaq_galora.md#board-atmelavr-sodaq-galora)       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [SODAQ Mbili](../boards/atmelavr/sodaq_mbili.md#board-atmelavr-sodaq-mbili)          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [SODAQ Moja](../boards/atmelavr/sodaq_moja.md#board-atmelavr-sodaq-moja)             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P  | 8MHz        | 31.50KB | 2KB   |
| [SODAQ Ndogo](../boards/atmelavr/sodaq_ndogo.md#board-atmelavr-sodaq-ndogo)          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [SODAQ ONE](../boards/atmelsam/sodaq_one.md#board-atmelsam-sodaq-one)                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ SARA](../boards/atmelsam/sodaq_sara.md#board-atmelsam-sodaq-sara)             | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ SFF](../boards/atmelsam/sodaq_sff.md#board-atmelsam-sodaq-sff)                | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ Tatu](../boards/atmelavr/sodaq_tatu.md#board-atmelavr-sodaq-tatu)             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |

### SQFMI

| Name                                                                          | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SQFMI Watchy v2.0](../boards/espressif32/watchy.md#board-espressif32-watchy) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ST

| Name                                                                                                           | Platform                                             | Debug    | MCU            | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|----------------|-------------|---------|-------|
| [3DP001V1 Evaluation board for 3D printer](../boards/ststm32/st3dp001_eval.md#board-ststm32-st3dp001-eval)     | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401VET6  | 84MHz       | 512KB   | 96KB  |
| [Black STM32F407VE](../boards/ststm32/black_f407ve.md#board-ststm32-black-f407ve)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407VG](../boards/ststm32/black_f407vg.md#board-ststm32-black-f407vg)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VGT6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZE](../boards/ststm32/black_f407ze.md#board-ststm32-black-f407ze)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZET6  | 168MHz      | 512KB   | 128KB |
| [Black STM32F407ZG](../boards/ststm32/black_f407zg.md#board-ststm32-black-f407zg)                              | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6  | 168MHz      | 1MB     | 128KB |
| [Blue STM32F407VE Mini](../boards/ststm32/blue_f407ve_mini.md#board-ststm32-blue-f407ve-mini)                  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407VET6  | 168MHz      | 512KB   | 128KB |
| [Core board F401RCT6](../boards/ststm32/coreboard_f401rc.md#board-ststm32-coreboard-f401rc)                    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F401RCT6  | 84MHz       | 256KB   | 64KB  |
| [Nucleo G070RB](../boards/ststm32/nucleo_g070rb.md#board-ststm32-nucleo-g070rb)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G070RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G071RB](../boards/ststm32/nucleo_g071rb.md#board-ststm32-nucleo-g071rb)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G071RBT6  | 64MHz       | 128KB   | 36KB  |
| [Nucleo G431KB](../boards/ststm32/nucleo_g431kb.md#board-ststm32-nucleo-g431kb)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431KBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G431RB](../boards/ststm32/nucleo_g431rb.md#board-ststm32-nucleo-g431rb)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431RBT6  | 170MHz      | 128KB   | 32KB  |
| [Nucleo G474RE](../boards/ststm32/nucleo_g474re.md#board-ststm32-nucleo-g474re)                                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G474RET6  | 170MHz      | 512KB   | 128KB |
| [P-Nucleo WB55RG](../boards/ststm32/nucleo_wb55rg_p.md#board-ststm32-nucleo-wb55rg-p)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32WB55RG    | 64MHz       | 512KB   | 192KB |
| [RHF76 052](../boards/ststm32/rhf76_052.md#board-ststm32-rhf76-052)                                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L051C8T6  | 32MHz       | 64KB    | 8KB   |
| [ST 32F413HDISCOVERY](../boards/ststm32/disco_f413zh.md#board-ststm32-disco-f413zh)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F413ZHT6  | 100MHz      | 1.50MB  | 320KB |
| [ST 32F746GDISCOVERY](../boards/ststm32/disco_f746ng.md#board-ststm32-disco-f746ng)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746NGH6  | 216MHz      | 1MB     | 320KB |
| [ST B-G431B-ESC1 Discovery](../boards/ststm32/disco_b_g431b_esc1.md#board-ststm32-disco-b-g431b-esc1)          | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [ST B-L475E-IOT01A Discovery kit](../boards/ststm32/disco_l475vg_iot01a.md#board-ststm32-disco-l475vg-iot01a)  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L475VGT6  | 80MHz       | 1MB     | 96KB  |
| [ST B-U585I-IOT02A Discovery](../boards/ststm32/disco_b_u585i_iot02a.md#board-ststm32-disco-b-u585i-iot02a)    | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32U585AII6Q | 160MHz      | 2MB     | 256KB |
| [ST DISCO-L072CZ-LRWAN1](../boards/ststm32/disco_l072cz_lrwan1.md#board-ststm32-disco-l072cz-lrwan1)           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L072CZ    | 32MHz       | 192KB   | 20KB  |
| [ST Discovery F072RB](../boards/ststm32/disco_f072rb.md#board-ststm32-disco-f072rb)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST NUCLEO-G031K8](../boards/ststm32/nucleo_g031k8.md#board-ststm32-nucleo-g031k8)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G031K8    | 64MHz       | 64KB    | 8KB   |
| [ST Nucleo C031C6](../boards/ststm32/nucleo_c031c6.md#board-ststm32-nucleo-c031c6)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST Nucleo C071RB](../boards/ststm32/nucleo_c071rb.md#board-ststm32-nucleo-c071rb)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C071RBT6  | 48MHz       | 128KB   | 24KB  |
| [ST Nucleo C092RC](../boards/ststm32/nucleo_c092rc.md#board-ststm32-nucleo-c092rc)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C092RCT6  | 48MHz       | 256KB   | 30KB  |
| [ST Nucleo F030R8](../boards/ststm32/nucleo_f030r8.md#board-ststm32-nucleo-f030r8)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST Nucleo F031K6](../boards/ststm32/nucleo_f031k6.md#board-ststm32-nucleo-f031k6)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F031K6T6  | 48MHz       | 32KB    | 4KB   |
| [ST Nucleo F042K6](../boards/ststm32/nucleo_f042k6.md#board-ststm32-nucleo-f042k6)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F042K6T6  | 48MHz       | 32KB    | 6KB   |
| [ST Nucleo F072RB](../boards/ststm32/nucleo_f072rb.md#board-ststm32-nucleo-f072rb)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F072RBT6  | 48MHz       | 128KB   | 16KB  |
| [ST Nucleo F091RC](../boards/ststm32/nucleo_f091rc.md#board-ststm32-nucleo-f091rc)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F091RCT6  | 48MHz       | 256KB   | 32KB  |
| [ST Nucleo F103RB](../boards/ststm32/nucleo_f103rb.md#board-ststm32-nucleo-f103rb)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F103RBT6  | 72MHz       | 128KB   | 20KB  |
| [ST Nucleo F207ZG](../boards/ststm32/nucleo_f207zg.md#board-ststm32-nucleo-f207zg)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F207ZGT6  | 120MHz      | 1MB     | 128KB |
| [ST Nucleo F302R8](../boards/ststm32/nucleo_f302r8.md#board-ststm32-nucleo-f302r8)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F302R8T6  | 72MHz       | 64KB    | 16KB  |
| [ST Nucleo F303K8](../boards/ststm32/nucleo_f303k8.md#board-ststm32-nucleo-f303k8)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303K8T6  | 72MHz       | 64KB    | 12KB  |
| [ST Nucleo F303RE](../boards/ststm32/nucleo_f303re.md#board-ststm32-nucleo-f303re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303RET6  | 72MHz       | 512KB   | 64KB  |
| [ST Nucleo F401RE](../boards/ststm32/nucleo_f401re.md#board-ststm32-nucleo-f401re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F401RET6  | 84MHz       | 512KB   | 96KB  |
| [ST Nucleo F410RB](../boards/ststm32/nucleo_f410rb.md#board-ststm32-nucleo-f410rb)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F410RBT6  | 100MHz      | 128KB   | 32KB  |
| [ST Nucleo F411RE](../boards/ststm32/nucleo_f411re.md#board-ststm32-nucleo-f411re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F411RET6  | 100MHz      | 512KB   | 128KB |
| [ST Nucleo F429ZI](../boards/ststm32/nucleo_f429zi.md#board-ststm32-nucleo-f429zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F429ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F439ZI](../boards/ststm32/nucleo_f439zi.md#board-ststm32-nucleo-f439zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F439ZIT6  | 180MHz      | 2MB     | 192KB |
| [ST Nucleo F446RE](../boards/ststm32/nucleo_f446re.md#board-ststm32-nucleo-f446re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446RET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F446ZE](../boards/ststm32/nucleo_f446ze.md#board-ststm32-nucleo-f446ze)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F446ZET6  | 180MHz      | 512KB   | 128KB |
| [ST Nucleo F722ZE](../boards/ststm32/nucleo_f722ze.md#board-ststm32-nucleo-f722ze)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F722ZET6  | 216MHz      | 512KB   | 256KB |
| [ST Nucleo F746ZG](../boards/ststm32/nucleo_f746zg.md#board-ststm32-nucleo-f746zg)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F746ZGT6  | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F756ZG](../boards/ststm32/nucleo_f756zg.md#board-ststm32-nucleo-f756zg)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F756ZG    | 216MHz      | 1MB     | 320KB |
| [ST Nucleo F767ZI](../boards/ststm32/nucleo_f767zi.md#board-ststm32-nucleo-f767zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F767ZIT6  | 216MHz      | 2MB     | 512KB |
| [ST Nucleo G0B1RE](../boards/ststm32/nucleo_g0b1re.md#board-ststm32-nucleo-g0b1re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32G0B1RET6  | 64MHz       | 512KB   | 144KB |
| [ST Nucleo H563ZI](../boards/ststm32/nucleo_h563zi.md#board-ststm32-nucleo-h563zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32H563ZIT6U | 250MHz      | 2MB     | 640KB |
| [ST Nucleo H723ZG](../boards/ststm32/nucleo_h723zg.md#board-ststm32-nucleo-h723zg)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H723ZGT6  | 550MHz      | 1MB     | 320KB |
| [ST Nucleo H743ZI](../boards/ststm32/nucleo_h743zi.md#board-ststm32-nucleo-h743zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H743ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo H753ZI](../boards/ststm32/nucleo_h753zi.md#board-ststm32-nucleo-h753zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32H753ZIT6  | 400MHz      | 2MB     | 512KB |
| [ST Nucleo L010RB](../boards/ststm32/nucleo_l010rb.md#board-ststm32-nucleo-l010rb)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L010RBT6  | 32MHz       | 128KB   | 20KB  |
| [ST Nucleo L031K6](../boards/ststm32/nucleo_l031k6.md#board-ststm32-nucleo-l031k6)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L031K6T6  | 32MHz       | 32KB    | 8KB   |
| [ST Nucleo L053R8](../boards/ststm32/nucleo_l053r8.md#board-ststm32-nucleo-l053r8)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L053R8T6  | 32MHz       | 64KB    | 8KB   |
| [ST Nucleo L073RZ](../boards/ststm32/nucleo_l073rz.md#board-ststm32-nucleo-l073rz)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L073RZ    | 32MHz       | 192KB   | 20KB  |
| [ST Nucleo L152RE](../boards/ststm32/nucleo_l152re.md#board-ststm32-nucleo-l152re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L152RET6  | 32MHz       | 512KB   | 80KB  |
| [ST Nucleo L412KB](../boards/ststm32/nucleo_l412kb.md#board-ststm32-nucleo-l412kb)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L412KBU6  | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L412RB-P](../boards/ststm32/nucleo_l412rb_p.md#board-ststm32-nucleo-l412rb-p)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L412RBT6P | 80MHz       | 128KB   | 40KB  |
| [ST Nucleo L432KC](../boards/ststm32/nucleo_l432kc.md#board-ststm32-nucleo-l432kc)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L432KCU6  | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L433RC-P](../boards/ststm32/nucleo_l433rc_p.md#board-ststm32-nucleo-l433rc-p)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L433RC    | 80MHz       | 256KB   | 64KB  |
| [ST Nucleo L452RE](../boards/ststm32/nucleo_l452re.md#board-ststm32-nucleo-l452re)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L452RET6  | 80MHz       | 512KB   | 160KB |
| [ST Nucleo L476RG](../boards/ststm32/nucleo_l476rg.md#board-ststm32-nucleo-l476rg)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L476RGT6  | 80MHz       | 1MB     | 96KB  |
| [ST Nucleo L496ZG](../boards/ststm32/nucleo_l496zg.md#board-ststm32-nucleo-l496zg)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6  | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L496ZG-P](../boards/ststm32/nucleo_l496zg_p.md#board-ststm32-nucleo-l496zg-p)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L496ZGT6P | 80MHz       | 1MB     | 320KB |
| [ST Nucleo L4R5ZI](../boards/ststm32/nucleo_l4r5zi.md#board-ststm32-nucleo-l4r5zi)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L4R5ZIT6  | 120MHz      | 2MB     | 640KB |
| [ST Nucleo L552ZE-Q](../boards/ststm32/nucleo_l552ze_q.md#board-ststm32-nucleo-l552ze-q)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L552ZET6  | 80MHz       | 512KB   | 192KB |
| [ST Nucleo U575ZI-Q](../boards/ststm32/nucleo_u575zi_q.md#board-ststm32-nucleo-u575zi-q)                       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32U575ZIT6Q | 160MHz      | 2MB     | 768KB |
| [ST Nucleo WL55JC](../boards/ststm32/nucleo_wl55jc.md#board-ststm32-nucleo-wl55jc)                             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32WL55JC    | 48MHz       | 256KB   | 64KB  |
| [ST STM32C0116-DK Discovery Kit](../boards/ststm32/disco_c011f6.md#board-ststm32-disco-c011f6)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C011F6U6  | 48MHz       | 32KB    | 6KB   |
| [ST STM32C0316-DK Discovery Kit](../boards/ststm32/disco_c031c6.md#board-ststm32-disco-c031c6)                 | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32C031C6T6  | 48MHz       | 32KB    | 12KB  |
| [ST STM32F0308DISCOVERY](../boards/ststm32/disco_f030r8.md#board-ststm32-disco-f030r8)                         | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F030R8T6  | 48MHz       | 64KB    | 8KB   |
| [ST STM32F3DISCOVERY](../boards/ststm32/disco_f303vc.md#board-ststm32-disco-f303vc)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F303VCT6  | 72MHz       | 256KB   | 40KB  |
| [ST STM32F4DISCOVERY](../boards/ststm32/disco_f407vg.md#board-ststm32-disco-f407vg)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F407VGT6  | 168MHz      | 1MB     | 128KB |
| [ST STM32G0316-DISCO](../boards/ststm32/disco_g031j6.md#board-ststm32-disco-g031j6)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G031J6    | 64MHz       | 32KB    | 8KB   |
| [ST STM32L4+ Discovery kit IoT node](../boards/ststm32/disco_l4s5i_iot01a.md#board-ststm32-disco-l4s5i-iot01a) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32L4S5VIT6  | 80MHz       | 2MB     | 640KB |
| [ST STM32VLDISCOVERY](../boards/ststm32/disco_f100rb.md#board-ststm32-disco-f100rb)                            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | On-board | STM32F100RBT6  | 24MHz       | 128KB   | 8KB   |
| [ST STM8S-DISCOVERY](../boards/ststm8/stm8sdisco.md#board-ststm8-stm8sdisco)                                   | [ST STM8](../platforms/ststm8.md#platform-ststm8)    | On-board | STM8S105C6T6   | 16MHz       | 32KB    | 2KB   |
| [ST STM8S003F3 chip](../boards/ststm8/stm8s003f3.md#board-ststm8-stm8s003f3)                                   | [ST STM8](../platforms/ststm8.md#platform-ststm8)    | External | STM8S003F3P6   | 16MHz       | 8KB     | 1KB   |
| [ST STM8S103F3 Breakout Board](../boards/ststm8/stm8sblue.md#board-ststm8-stm8sblue)                           | [ST STM8](../platforms/ststm8.md#platform-ststm8)    | External | STM8S103F3P6   | 16MHz       | 8KB     | 1KB   |
| [ST STM8S105K4T6 Breakout Board](../boards/ststm8/stm8sblack.md#board-ststm8-stm8sblack)                       | [ST STM8](../platforms/ststm8.md#platform-ststm8)    | External | STM8S105K4T6   | 16MHz       | 16KB    | 2KB   |
| [STM32G431CB (32k RAM. 128k Flash)](../boards/ststm32/genericSTM32G431CB.md#board-ststm32-genericstm32g431cb)  | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G431CBU6  | 170MHz      | 128KB   | 32KB  |
| [SensorTile.box](../boards/ststm32/steval_mksboxv1.md#board-ststm32-steval-mksboxv1)                           | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L4R9ZI    | 120MHz      | 2MB     | 640KB |

### STorM32

| Name                                                                                         | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [STorM32 BGC v1.31 RC](../boards/ststm32/storm32_v1_31_rc.md#board-ststm32-storm32-v1-31-rc) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103RCT6 | 72MHz       | 256KB   | 48KB  |

### SainSmart

| Name                                                                                                    | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [SainSmart Due (Programming Port)](../boards/atmelsam/sainSmartDue.md#board-atmelsam-sainsmartdue)      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [SainSmart Due (USB Native Port)](../boards/atmelsam/sainSmartDueUSB.md#board-atmelsam-sainsmartdueusb) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |

### Sanguino

| Name                                                                                                                             | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Sanguino ATmega1284p (16MHz)](../boards/atmelavr/sanguino_atmega1284p.md#board-atmelavr-sanguino-atmega1284p)                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 16MHz       | 127KB   | 16KB  |
| [Sanguino ATmega1284p (8MHz)](../boards/atmelavr/sanguino_atmega1284_8m.md#board-atmelavr-sanguino-atmega1284-8m)                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [Sanguino ATmega644 or ATmega644A (16 MHz)](../boards/atmelavr/sanguino_atmega644.md#board-atmelavr-sanguino-atmega644)          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA644   | 16MHz       | 63KB    | 4KB   |
| [Sanguino ATmega644 or ATmega644A (8 MHz)](../boards/atmelavr/sanguino_atmega644_8m.md#board-atmelavr-sanguino-atmega644-8m)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA644   | 8MHz        | 63KB    | 4KB   |
| [Sanguino ATmega644P or ATmega644PA (16 MHz)](../boards/atmelavr/sanguino_atmega644p.md#board-atmelavr-sanguino-atmega644p)      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA644P  | 16MHz       | 63KB    | 4KB   |
| [Sanguino ATmega644P or ATmega644PA (8 MHz)](../boards/atmelavr/sanguino_atmega644p_8m.md#board-atmelavr-sanguino-atmega644p-8m) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA644P  | 8MHz        | 63KB    | 4KB   |

### Schirmilabs

| Name                                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Schirmilabs Eduino WiFi](../boards/espressif8266/eduinowifi.md#board-espressif8266-eduinowifi) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Seeed

| Name                                                                                                       | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Seeeduino Femto M0](../boards/atmelsam/seeed_femto.md#board-atmelsam-seeed-femto)                         | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino LoRaWAN](../boards/atmelsam/seeeduino_lorawan.md#board-atmelsam-seeeduino-lorawan)              | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Lite MG126](../boards/atmelsam/seeed_wio_lite_mg126.md#board-atmelsam-seeed-wio-lite-mg126) | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Terminal](../boards/atmelsam/seeed_wio_terminal.md#board-atmelsam-seeed-wio-terminal)       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51P19A | 120MHz      | 496KB   | 192KB |
| [Seeeduino XIAO](../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao)                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Zero](../boards/atmelsam/seeed_zero.md#board-atmelsam-seeed-zero)                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### Seeed Studio

| Name                                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Seeed Studio Edgebox-ESP-100](../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Seeed Studio XIAO ESP32C3](../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Seeed Studio XIAO ESP32S3](../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### SeeedStudio

| Name                                                                                                    | Platform                                                                  | Debug    | MCU          | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|----------|--------------|-------------|---------|-------|
| [Seeed Tiny BLE](../boards/nordicnrf51/seeedTinyBLE.md#board-nordicnrf51-seeedtinyble)                  | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51)          | On-board | NRF51822     | 16MHz       | 256KB   | 16KB  |
| [SeeedStudio CUI32stem](../boards/microchippic32/cui32stem.md#board-microchippic32-cui32stem)           | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No       | 32MX795F512H | 80MHz       | 508KB   | 128KB |
| [SeeedStudio LoRa E5 Dev Board](../boards/ststm32/lora_e5_dev_board.md#board-ststm32-lora-e5-dev-board) | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32WLE5JC  | 48MHz       | 256KB   | 64KB  |
| [SeeedStudio LoRa-E5 mini](../boards/ststm32/lora_e5_mini.md#board-ststm32-lora-e5-mini)                | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32WLE5JC  | 48MHz       | 256KB   | 64KB  |
| [Seeeduino](../boards/atmelavr/seeeduino.md#board-atmelavr-seeeduino)                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA328P   | 16MHz       | 31.50KB | 2KB   |
| [Wio Link](../boards/espressif8266/wio_link.md#board-espressif8266-wio-link)                            | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266      | 80MHz       | 4MB     | 80KB  |
| [Wio Node](../boards/espressif8266/wio_node.md#board-espressif8266-wio-node)                            | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266      | 80MHz       | 4MB     | 80KB  |

### Sigma IC

| Name                                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Sigma IC AGAFIA SG0](../boards/ststm32/agafia_sg0.md#board-ststm32-agafia-sg0) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32G071RBT6 | 64MHz       | 128KB   | 36KB  |

### Silicognition

| Name                                                                             | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Silicognition wESP32](../boards/espressif32/wesp32.md#board-espressif32-wesp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Smart Bee

| Name                                                                                                | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Smart Bee Data Logger](../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Smart Bee Motion](../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Smart Bee Motion Mini](../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Smart Bee Motion S3](../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Smart Bee S3](../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### SparkFun

| Name                                                                                                                                          | Platform                                                                  | Debug    | MCU           | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|----------|---------------|-------------|---------|--------|
| [Pic32 CUI32-Development Stick](../boards/microchippic32/cui32.md#board-microchippic32-cui32)                                                 | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No       | 32MX440F512H  | 80MHz       | 508KB   | 32KB   |
| [SparkFun 9DoF Razor IMU M0](../boards/atmelsam/sparkfun_samd21_9dof.md#board-atmelsam-sparkfun-samd21-9dof)                                  | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [SparkFun ATmega128RFA1 Dev Board](../boards/atmelavr/sparkfun_satmega128rfa1.md#board-atmelavr-sparkfun-satmega128rfa1)                      | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA128RFA1 | 16MHz       | 124KB   | 16KB   |
| [SparkFun Blynk Board](../boards/espressif8266/sparkfunBlynk.md#board-espressif8266-sparkfunblynk)                                            | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266       | 80MHz       | 4MB     | 80KB   |
| [SparkFun Digital Sandbox](../boards/atmelavr/sparkfun_digitalsandbox.md#board-atmelavr-sparkfun-digitalsandbox)                              | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA328P    | 8MHz        | 31.50KB | 2KB    |
| [SparkFun ESP32 IoT RedBoard](../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32)          | External | ESP32         | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 MicroMod](../boards/espressif32/sparkfun_esp32micromod.md#board-espressif32-sparkfun-esp32micromod)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32)          | No       | ESP32         | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing Plus C](../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)         | [Espressif 32](../platforms/espressif32.md#platform-espressif32)          | External | ESP32         | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32-S2 Thing Plus](../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)            | [Espressif 32](../platforms/espressif32.md#platform-espressif32)          | External | ESP32S2       | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP8266 Thing](../boards/espressif8266/thing.md#board-espressif8266-thing)                                                          | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266       | 80MHz       | 512KB   | 80KB   |
| [SparkFun ESP8266 Thing Dev](../boards/espressif8266/thingdev.md#board-espressif8266-thingdev)                                                | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266)    | No       | ESP8266       | 80MHz       | 512KB   | 80KB   |
| [SparkFun Fio V3 3.3V/8MHz](../boards/atmelavr/sparkfun_fiov3.md#board-atmelavr-sparkfun-fiov3)                                               | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [SparkFun LoRa Gateway 1-Channel](../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)          | External | ESP32         | 240MHz      | 4MB     | 320KB  |
| [SparkFun Makey Makey](../boards/atmelavr/sparkfun_makeymakey.md#board-atmelavr-sparkfun-makeymakey)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA32U4    | 16MHz       | 28KB    | 2.50KB |
| [SparkFun Mega Pro 3.3V/8MHz](../boards/atmelavr/sparkfun_megapro8MHz.md#board-atmelavr-sparkfun-megapro8mhz)                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA2560    | 8MHz        | 252KB   | 8KB    |
| [SparkFun Mega Pro 5V/16MHz](../boards/atmelavr/sparkfun_megapro16MHz.md#board-atmelavr-sparkfun-megapro16mhz)                                | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA2560    | 16MHz       | 248KB   | 8KB    |
| [SparkFun Mega Pro Mini 3.3V](../boards/atmelavr/sparkfun_megamini.md#board-atmelavr-sparkfun-megamini)                                       | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA2560    | 8MHz        | 252KB   | 8KB    |
| [SparkFun MicroMod STM32F405](../boards/ststm32/sparkfun_micromod_f405.md#board-ststm32-sparkfun-micromod-f405)                               | [ST STM32](../platforms/ststm32.md#platform-ststm32)                      | External | STM32F405RGT6 | 168MHz      | 1MB     | 128KB  |
| [SparkFun MicroMod Teensy](../boards/teensy/teensymm.md#board-teensy-teensymm)                                                                | [Teensy](../platforms/teensy.md#platform-teensy)                          | External | IMXRT1062     | 600MHz      | 7.75MB  | 512KB  |
| [SparkFun MicroView](../boards/atmelavr/uview.md#board-atmelavr-uview)                                                                        | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA328P    | 16MHz       | 31.50KB | 2KB    |
| [SparkFun Pro Micro 3.3V/8MHz](../boards/atmelavr/sparkfun_promicro8.md#board-atmelavr-sparkfun-promicro8)                                    | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [SparkFun Pro Micro 5V/16MHz](../boards/atmelavr/sparkfun_promicro16.md#board-atmelavr-sparkfun-promicro16)                                   | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA32U4    | 16MHz       | 28KB    | 2.50KB |
| [SparkFun Qduino Mini](../boards/atmelavr/sparkfun_qduinomini.md#board-atmelavr-sparkfun-qduinomini)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [SparkFun Qwiic Micro](../boards/atmelsam/sparkfun_qwiic_micro_samd21e.md#board-atmelsam-sparkfun-qwiic-micro-samd21e)                        | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD21E18A    | 48MHz       | 256KB   | 32KB   |
| [SparkFun RedBoard](../boards/atmelavr/sparkfun_redboard.md#board-atmelavr-sparkfun-redboard)                                                 | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA328P    | 16MHz       | 31.50KB | 2KB    |
| [SparkFun RedBoard Turbo](../boards/atmelsam/sparkfun_redboard_turbo.md#board-atmelsam-sparkfun-redboard-turbo)                               | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [SparkFun SAMD21 Dev Breakout](../boards/atmelsam/sparkfun_samd21_dev_usb.md#board-atmelsam-sparkfun-samd21-dev-usb)                          | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [SparkFun SAMD21 Mini Breakout](../boards/atmelsam/sparkfun_samd21_mini_usb.md#board-atmelsam-sparkfun-samd21-mini-usb)                       | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [SparkFun SAMD21 Pro RF](../boards/atmelsam/sparkfun_samd21_proRF.md#board-atmelsam-sparkfun-samd21-prorf)                                    | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD21G18A    | 48MHz       | 256KB   | 32KB   |
| [SparkFun SAMD51 MicroMod](../boards/atmelsam/sparkfun_samd51_micromod.md#board-atmelsam-sparkfun-samd51-micromod)                            | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD51J20A    | 120MHz      | 496KB   | 192KB  |
| [SparkFun SAMD51 Thing Plus](../boards/atmelsam/sparkfun_samd51_thing_plus.md#board-atmelsam-sparkfun-samd51-thing-plus)                      | [Atmel SAM](../platforms/atmelsam.md#platform-atmelsam)                   | External | SAMD51J20A    | 120MHz      | 496KB   | 192KB  |
| [SparkFun Serial 7-Segment Display](../boards/atmelavr/sparkfun_serial7seg.md#board-atmelavr-sparkfun-serial7seg)                             | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr)                   | External | ATMEGA328P    | 8MHz        | 31.50KB | 2KB    |

### SparkFun Electronics

| Name                                                                                                    | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SparkFun ESP32 Thing](../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 Thing Plus](../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 16MB    | 320KB |

### SpellFoundry

| Name                                                                               | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [SpellFoundry Sleepy Pi 2](../boards/atmelavr/sleepypi.md#board-atmelavr-sleepypi) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |

### SweetPea

| Name                                                                             | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [SweetPea ESP-210](../boards/espressif8266/esp210.md#board-espressif8266-esp210) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### T3 Foundation

| Name                                                                                             | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Deneyap Kart](../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart 1A](../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart 1A v2](../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart G](../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Deneyap Mini](../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Deneyap Mini v2](../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### TAMC

| Name                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [TAMC DPU ESP32](../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [TAMC Termod S3](../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### TI

| Name                                                                                                          | Platform                                                | Debug    | MCU             | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-----------------|-------------|---------|-------|
| [TI FraunchPad MSP-EXP430FR5739LP](../boards/timsp430/lpmsp430fr5739.md#board-timsp430-lpmsp430fr5739)        | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR5739    | 16MHz       | 15.37KB | 1KB   |
| [TI LaunchPad (Stellaris) w/ lm4f120 (80MHz)](../boards/titiva/lplm4f120h5qr.md#board-titiva-lplm4f120h5qr)   | [TI TIVA](../platforms/titiva.md#platform-titiva)       | On-board | LPLM4F120H5QR   | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c123 (80MHz)](../boards/titiva/lptm4c123gh6pm.md#board-titiva-lptm4c123gh6pm)    | [TI TIVA](../platforms/titiva.md#platform-titiva)       | On-board | LPTM4C123GH6PM  | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)](../boards/titiva/lptm4c1294ncpdt.md#board-titiva-lptm4c1294ncpdt) | [TI TIVA](../platforms/titiva.md#platform-titiva)       | On-board | LPTM4C1294NCPDT | 120MHz      | 1MB     | 256KB |
| [TI LaunchPad MSP-EXP430F5529LP](../boards/timsp430/lpmsp430f5529.md#board-timsp430-lpmsp430f5529)            | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430F5529     | 25MHz       | 47KB    | 8KB   |
| [TI LaunchPad MSP-EXP430FR2311LP](../boards/timsp430/lpmsp430fr2311.md#board-timsp430-lpmsp430fr2311)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR2311    | 16MHz       | 3.75KB  | 1KB   |
| [TI LaunchPad MSP-EXP430FR2355LP](../boards/timsp430/lpmsp430fr2355.md#board-timsp430-lpmsp430fr2355)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR2355    | 16MHz       | 32KB    | 4KB   |
| [TI LaunchPad MSP-EXP430FR2433LP](../boards/timsp430/lpmsp430fr2433.md#board-timsp430-lpmsp430fr2433)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR2433    | 8MHz        | 15KB    | 4KB   |
| [TI LaunchPad MSP-EXP430FR2476LP](../boards/timsp430/lpmsp430fr2476.md#board-timsp430-lpmsp430fr2476)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR2476    | 16MHz       | 64KB    | 8KB   |
| [TI LaunchPad MSP-EXP430FR4133LP](../boards/timsp430/lpmsp430fr4133.md#board-timsp430-lpmsp430fr4133)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR4133    | 8MHz        | 15KB    | 2KB   |
| [TI LaunchPad MSP-EXP430FR5969LP](../boards/timsp430/lpmsp430fr5969.md#board-timsp430-lpmsp430fr5969)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR5969    | 8MHz        | 47KB    | 2KB   |
| [TI LaunchPad MSP-EXP430FR5994LP](../boards/timsp430/lpmsp430fr5994.md#board-timsp430-lpmsp430fr5994)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR5994    | 16MHz       | 256KB   | 4KB   |
| [TI LaunchPad MSP-EXP430FR6989LP](../boards/timsp430/lpmsp430fr6989.md#board-timsp430-lpmsp430fr6989)         | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430FR6989    | 8MHz        | 47KB    | 2KB   |
| [TI LaunchPad MSP-EXP430G2 w/ MSP430G2231](../boards/timsp430/lpmsp430g2231.md#board-timsp430-lpmsp430g2231)  | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430G2231     | 1MHz        | 2KB     | 256B  |
| [TI LaunchPad MSP-EXP430G2 w/ MSP430G2452](../boards/timsp430/lpmsp430g2452.md#board-timsp430-lpmsp430g2452)  | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430G2452     | 16MHz       | 8KB     | 256B  |
| [TI LaunchPad MSP-EXP430G2553LP](../boards/timsp430/lpmsp430g2553.md#board-timsp430-lpmsp430g2553)            | [TI MSP430](../platforms/timsp430.md#platform-timsp430) | On-board | MSP430G2553     | 16MHz       | 16KB    | 512B  |

### TTGO

| Name                                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM    |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [TTGO LoRa32-OLED V1](../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED V2](../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED v2.1.6](../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T-Beam](../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [TTGO T-Watch](../boards/espressif32/ttgo-t-watch.md#board-espressif32-ttgo-t-watch)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 320KB  |
| [TTGO T1](../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T7 V1.3 Mini32](../boards/espressif32/ttgo-t7-v13-mini32.md#board-espressif32-ttgo-t7-v13-mini32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T7 V1.4 Mini32](../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |

### Taida Century

| Name                                                                                                               | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Taida Century nRF52 mini board](../boards/nordicnrf52/stct_nrf52_minidev.md#board-nordicnrf52-stct-nrf52-minidev) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | External | NRF52832 | 64MHz       | 512KB   | 64KB  |

### TauLabs

| Name                                                                     | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Sparky V1 F303](../boards/ststm32/sparky_v1.md#board-ststm32-sparky-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F303CCT6 | 72MHz       | 256KB   | 40KB  |

### Teensy

| Name                                                                   | Platform                                         | Debug    | MCU         | Frequency   | Flash   | RAM      |
|------------------------------------------------------------------------|--------------------------------------------------|----------|-------------|-------------|---------|----------|
| [Teensy 2.0](../boards/teensy/teensy2.md#board-teensy-teensy2)         | [Teensy](../platforms/teensy.md#platform-teensy) | No       | ATMEGA32U4  | 16MHz       | 31.50KB | 2.50KB   |
| [Teensy 3.0](../boards/teensy/teensy30.md#board-teensy-teensy30)       | [Teensy](../platforms/teensy.md#platform-teensy) | No       | MK20DX128   | 48MHz       | 128KB   | 16KB     |
| [Teensy 3.1 / 3.2](../boards/teensy/teensy31.md#board-teensy-teensy31) | [Teensy](../platforms/teensy.md#platform-teensy) | External | MK20DX256   | 72MHz       | 256KB   | 64KB     |
| [Teensy 3.5](../boards/teensy/teensy35.md#board-teensy-teensy35)       | [Teensy](../platforms/teensy.md#platform-teensy) | External | MK64FX512   | 120MHz      | 512KB   | 255.99KB |
| [Teensy 3.6](../boards/teensy/teensy36.md#board-teensy-teensy36)       | [Teensy](../platforms/teensy.md#platform-teensy) | External | MK66FX1M0   | 180MHz      | 1MB     | 256KB    |
| [Teensy 4.0](../boards/teensy/teensy40.md#board-teensy-teensy40)       | [Teensy](../platforms/teensy.md#platform-teensy) | External | IMXRT1062   | 600MHz      | 1.94MB  | 512KB    |
| [Teensy 4.1](../boards/teensy/teensy41.md#board-teensy-teensy41)       | [Teensy](../platforms/teensy.md#platform-teensy) | External | IMXRT1062   | 600MHz      | 7.75MB  | 512KB    |
| [Teensy LC](../boards/teensy/teensylc.md#board-teensy-teensylc)        | [Teensy](../platforms/teensy.md#platform-teensy) | External | MKL26Z64    | 48MHz       | 62KB    | 8KB      |
| [Teensy++ 2.0](../boards/teensy/teensy2pp.md#board-teensy-teensy2pp)   | [Teensy](../platforms/teensy.md#platform-teensy) | No       | AT90USB1286 | 16MHz       | 127KB   | 8KB      |

### ThaiEasyElec

| Name                                                                                      | Platform                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESPino32](../boards/espressif32/espino32.md#board-espressif32-espino32)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ThaiEasyElec ESPino](../boards/espressif8266/espinotee.md#board-espressif8266-espinotee) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |

### The Things Network

| Name                                                                                 | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [The Things Uno](../boards/atmelavr/the_things_uno.md#board-atmelavr-the-things-uno) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### ThunderPack

| Name                                                                                        | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [ThunderPack v1.0](../boards/ststm32/thunder_pack.md#board-ststm32-thunder-pack)            | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L072KZ   | 32MHz       | 192KB   | 20KB  |
| [ThunderPack v1.1+](../boards/ststm32/thunder_pack_f411.md#board-ststm32-thunder-pack-f411) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |

### Till Harbaum

| Name                                                            | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|--------|
| [ftDuino](../boards/atmelavr/ftduino.md#board-atmelavr-ftduino) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### TinyCircuits

| Name                                                                                               | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [TinyCircuits TinyDuino Processor Board](../boards/atmelavr/tinyduino.md#board-atmelavr-tinyduino) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [TinyCircuits TinyLily Mini Processor](../boards/atmelavr/tinylily.md#board-atmelavr-tinylily)     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |

### Tlera Corporation

| Name                                                                                           | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Cicada-L082CZ](../boards/ststm32/cicada_l082cz.md#board-ststm32-cicada-l082cz)                | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Cricket-L082CZ](../boards/ststm32/cricket_l082cz.md#board-ststm32-cricket-l082cz)             | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Gnat-L082CZ](../boards/ststm32/gnat_l082cz.md#board-ststm32-gnat-l082cz)                      | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |
| [Grasshopper-L082CZ](../boards/ststm32/grasshopper_l082cz.md#board-ststm32-grasshopper-l082cz) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32L082CZY6 | 32MHz       | 192KB   | 20KB  |

### Trueverit

| Name                                                                                                                                        | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Trueverit ESP32 Universal IoT Driver](../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Trueverit ESP32 Universal IoT Driver MK II](../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Trueverit ESP32 Universal IoT Driver MK III](../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Turta

| Name                                                                                       | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Turta IoT Node](../boards/espressif32/turta_iot_node.md#board-espressif32-turta-iot-node) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### UBW32

| Name                                                                                    | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [UBW32 MX460](../boards/microchippic32/ubw32_mx460.md#board-microchippic32-ubw32-mx460) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX460F512L | 80MHz       | 508KB   | 32KB  |
| [UBW32 MX795](../boards/microchippic32/ubw32_mx795.md#board-microchippic32-ubw32-mx795) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX795F512L | 80MHz       | 508KB   | 128KB |

### Unexpected Maker

| Name                                                                                                           | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Unexpected Maker FeatherS2](../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker FeatherS2 Neo](../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker FeatherS3](../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker NanoS3](../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Unexpected Maker PROS3](../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker RMP](../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyPICO](../boards/espressif32/tinypico.md#board-espressif32-tinypico)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyS2](../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyS3](../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### University of Sheffield

| Name                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM    |
|---------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [unPhone 7](../boards/espressif32/unphone7.md#board-espressif32-unphone7) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 8](../boards/espressif32/unphone8.md#board-espressif32-unphone8) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 7.94MB  | 2.31MB |
| [unPhone 9](../boards/espressif32/unphone9.md#board-espressif32-unphone9) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 7.94MB  | 8.31MB |

### Unknown

| Name                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESP32 FM DevKit](../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### VAE

| Name                                                            | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [VAkE v1.0](../boards/ststm32/vake_v1.md#board-ststm32-vake-v1) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F446RET6 | 180MHz      | 512KB   | 128KB |

### VCCGND

| Name                                                                                             | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [VCCGND F103ZET6 Mini](../boards/ststm32/vccgnd_f103zet6.md#board-ststm32-vccgnd-f103zet6)       | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F103ZET6 | 72MHz       | 512KB   | 64KB  |
| [VCCGND F407ZGT6 Mini](../boards/ststm32/vccgnd_f407zg_mini.md#board-ststm32-vccgnd-f407zg-mini) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32F407ZGT6 | 168MHz      | 1MB     | 128KB |

### Valetron Systems

| Name                                                                                                                            | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Valetron Systems VALTRACK-V4MVF](../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Valetron Systems VALTRACK-V4VTS](../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### VintLabs

| Name                                                                                                      | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [VintLabs ESP32 Devkit](../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### WE

| Name                                                                                | Platform                                             | Debug    | MCU           | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WE Oceanus-I EV](../boards/ststm32/we_oceanus1_ev.md#board-ststm32-we-oceanus1-ev) | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5CCU6 | 48MHz       | 256KB   | 64KB  |
| [WE Oceanus-I Module](../boards/ststm32/we_oceanus1.md#board-ststm32-we-oceanus1)   | [ST STM32](../platforms/ststm32.md#platform-ststm32) | External | STM32WLE5CCU6 | 48MHz       | 256KB   | 64KB  |

### WEMOS

| Name                                                                                              | Platform                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [WEMOS D1 MINI ESP32](../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS D1 R1](../boards/espressif8266/d1.md#board-espressif8266-d1)                               | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [WEMOS D1 R32](../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN C3 Mini](../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [WEMOS LOLIN D32](../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN D32 PRO](../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S2 Mini](../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S2 PICO](../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S3](../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [WEMOS LOLIN S3 Mini](../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S3 PRO](../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [WEMOS LOLIN32](../boards/espressif32/lolin32.md#board-espressif32-lolin32)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN32 Lite](../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WeMos D1 R2 and mini](../boards/espressif8266/d1_mini.md#board-espressif8266-d1-mini)            | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [WeMos D1 mini Lite](../boards/espressif8266/d1_mini_lite.md#board-espressif8266-d1-mini-lite)    | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 1MB     | 80KB  |
| [WeMos D1 mini Pro](../boards/espressif8266/d1_mini_pro.md#board-espressif8266-d1-mini-pro)       | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 16MB    | 80KB  |
| [WeMos WiFi and Bluetooth Battery](../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |

### Waveshare

| Name                                                                                             | Platform                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [Waveshare BLE400](../boards/nordicnrf51/waveshare_ble400.md#board-nordicnrf51-waveshare-ble400) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | External | NRF51822      | 32MHz       | 256KB   | 32KB  |
| [Waveshare Open103Z](../boards/ststm32/waveshare_open103z.md#board-ststm32-waveshare-open103z)   | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F103ZET6 | 72MHz       | 512KB   | 64KB  |

### WeAct Studio

| Name                                                                                                                                  | Platform                                                         | Debug    | MCU           | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------------|-------------|---------|-------|
| [WeAct Studio BlackPill V2.0 (STM32F401CC)](../boards/ststm32/blackpill_f401cc.md#board-ststm32-blackpill-f401cc)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F401CCU6 | 84MHz       | 256KB   | 64KB  |
| [WeAct Studio BlackPill V2.0 (STM32F411CE)](../boards/ststm32/blackpill_f411ce.md#board-ststm32-blackpill-f411ce)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F411CEU6 | 100MHz      | 512KB   | 128KB |
| [WeAct Studio BlackPill V3.0 (STM32F401CE)](../boards/ststm32/blackpill_f401ce.md#board-ststm32-blackpill-f401ce)                     | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32F401CEU6 | 84MHz       | 512KB   | 96KB  |
| [WeAct Studio ESP32C3CoreBoard](../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3       | 160MHz      | 384KB   | 400KB |
| [WeAct Studio MiniSTM32H743VITX](../boards/ststm32/weact_mini_h743vitx.md#board-ststm32-weact-mini-h743vitx)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32H743VIT6 | 480MHz      | 2MB     | 512KB |
| [WeAct Studio MiniSTM32H750VBTX](../boards/ststm32/weact_mini_h750vbtx.md#board-ststm32-weact-mini-h750vbtx)                          | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32H750VBT6 | 480MHz      | 512KB   | 128KB |
| [WeAct Studio STM32G474 CoreBoard](../boards/ststm32/weact_g474ceu6.md#board-ststm32-weact-g474ceu6)                                  | [ST STM32](../platforms/ststm32.md#platform-ststm32)             | External | STM32G474CEU6 | 170MHz      | 512KB   | 128KB |

### WeMos

| Name                                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WeMos D1 ESP-WROOM-02](../boards/espressif8266/d1_wroom_02.md#board-espressif8266-d1-wroom-02) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 2MB     | 80KB  |

### Wicked Device

| Name                                                                                    | Platform                                                | Debug    | MCU         | Frequency   | Flash    | RAM   |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|----------|-------|
| [Wicked Device WildFire V2](../boards/atmelavr/wildfirev2.md#board-atmelavr-wildfirev2) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 16MHz       | 120.00KB | 16KB  |
| [Wicked Device WildFire V3](../boards/atmelavr/wildfirev3.md#board-atmelavr-wildfirev3) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 16MHz       | 127KB    | 16KB  |

### Widora

| Name                                                                           | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Widora AIR](../boards/espressif32/widora-air.md#board-espressif32-widora-air) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### WifiDuino

| Name                                                                            | Platform                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [WiFiduino](../boards/espressif8266/wifiduino.md#board-espressif8266-wifiduino) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No      | ESP8266 | 80MHz       | 4MB     | 80KB  |

### Wireless-Tag

| Name                                                                                                        | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Wireless-Tag WT32-ETH01 Ethernet Module](../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Wisen

| Name                                                                               | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Talk2 Whisper Node](../boards/atmelavr/whispernode.md#board-atmelavr-whispernode) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### XinaBox

| Name                                                                                     | Platform                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [XinaBox CW01](../boards/espressif8266/xinabox_cw01.md#board-espressif8266-xinabox-cw01) | [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) | No       | ESP8266 | 80MHz       | 4MB     | 80KB  |
| [XinaBox CW02](../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |

### YeaCreate

| Name                                                                                     | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [YeaCreate NSCREEN-32](../boards/espressif32/nscreen-32.md#board-espressif32-nscreen-32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### chipKIT

| Name                                                                          | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [chipKIT Lenny](../boards/microchippic32/lenny.md#board-microchippic32-lenny) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX270F256D | 40MHz       | 120KB   | 32KB  |

### decaWave

| Name                                                                                                            | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [decaWave DWM1001 Module Development Board](../boards/nordicnrf52/dwm1001_dev.md#board-nordicnrf52-dwm1001-dev) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |

### element14

| Name                                                                                           | Platform                                                                  | Debug   | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [Element14 chipKIT Pi](../boards/microchippic32/chipkit_pi.md#board-microchippic32-chipkit-pi) | [Microchip PIC32](../platforms/microchippic32.md#platform-microchippic32) | No      | 32MX250F128B | 40MHz       | 120KB   | 32KB  |

### makerlab.mx

| Name                                                         | Platform                                                | Debug   | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------|---------------------------------------------------------|---------|---------------|-------------|---------|-------|
| [Altair](../boards/atmelavr/altair.md#board-atmelavr-altair) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | No      | ATMEGA256RFR2 | 16MHz       | 248KB   | 32KB  |

### microS2

| Name                                                                  | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [microS2](../boards/espressif32/micros2.md#board-espressif32-micros2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |

### ng-beacon

| Name                                                                        | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [ng-beacon](../boards/nordicnrf51/ng_beacon.md#board-nordicnrf51-ng-beacon) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | External | NRF51822 | 16MHz       | 256KB   | 32KB  |

### nicai-systems

| Name                                                                                                                    | Platform                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [nicai-systems BOB3 coding bot](../boards/atmelavr/bob3.md#board-atmelavr-bob3)                                         | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA88    | 8MHz        | 8KB     | 1KB   |
| [nicai-systems NIBO 2 robot](../boards/atmelavr/nibo2.md#board-atmelavr-nibo2)                                          | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA128   | 16MHz       | 128KB   | 4KB   |
| [nicai-systems NIBO burger robot](../boards/atmelavr/niboburger.md#board-atmelavr-niboburger)                           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA16    | 15MHz       | 16KB    | 1KB   |
| [nicai-systems NIBO burger robot with Tuning Kit](../boards/atmelavr/niboburger_1284.md#board-atmelavr-niboburger-1284) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 20MHz       | 128KB   | 16KB  |
| [nicai-systems NIBObee robot](../boards/atmelavr/nibobee.md#board-atmelavr-nibobee)                                     | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA16    | 15MHz       | 16KB    | 1KB   |
| [nicai-systems NIBObee robot with Tuning Kit](../boards/atmelavr/nibobee_1284.md#board-atmelavr-nibobee-1284)           | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1284P | 20MHz       | 128KB   | 16KB  |

### oddWires

| Name                                                                                               | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [oddWires IoT-Bus Io](../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [oddWires IoT-Bus Proteus](../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### sduino

| Name                                                                      | Platform                                          | Debug    | MCU          | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|---------------------------------------------------|----------|--------------|-------------|---------|-------|
| [sduino MB (STM8S208MBT6B)](../boards/ststm8/mb208.md#board-ststm8-mb208) | [ST STM8](../platforms/ststm8.md#platform-ststm8) | External | STM8S208MBT6 | 16MHz       | 128KB   | 6KB   |
| [sduino UNO (STM8S105K6)](../boards/ststm8/s8uno.md#board-ststm8-s8uno)   | [ST STM8](../platforms/ststm8.md#platform-ststm8) | External | STM8S105K6T6 | 16MHz       | 32KB    | 2KB   |

### senseBox

| Name                                                                                                             | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [senseBox MCU-S2 ESP32-S2](../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### sino:bit

| Name                                                                   | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [Sino:Bit](../boards/nordicnrf51/Sinobit.md#board-nordicnrf51-sinobit) | [Nordic nRF51](../platforms/nordicnrf51.md#platform-nordicnrf51) | External | NRF51822 | 32MHz       | 256KB   | 32KB  |

### u-blox

| Name                                                                                                 | Platform                                                         | Debug    | MCU      | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|----------|-------------|---------|-------|
| [u-blox EVK-NINA-B1](../boards/nordicnrf52/ublox_evk_nina_b1.md#board-nordicnrf52-ublox-evk-nina-b1) | [Nordic nRF52](../platforms/nordicnrf52.md#platform-nordicnrf52) | On-board | NRF52832 | 64MHz       | 512KB   | 64KB  |
| [u-blox NINA-W10 series](../boards/espressif32/nina_w10.md#board-espressif32-nina-w10)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32    | 240MHz      | 2MB     | 320KB |

### uPesy

| Name                                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [uPesy ESP32 Wroom DevKit](../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [uPesy ESP32 Wrover DevKit](../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ubIQio

| Name                                                                | Platform                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------|---------------------------------------------------------|----------|------------|-------------|---------|-------|
| [ubIQio Ardhat](../boards/atmelavr/ardhat.md#board-atmelavr-ardhat) | [Atmel AVR](../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
