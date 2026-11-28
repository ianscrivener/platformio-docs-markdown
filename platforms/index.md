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

<a id="platforms"></a>

# Development Platforms

The PlatformIO ecosystem has a decentralized architecture, allowing
development for a range of *development platforms*. A development
platform (or just “platform” for short) is usually a particular
microcontroller or processor architecture that PlatformIO projects can
be compiled to run on. (A few platforms, for example Teensy, use
different target architectures for different boards.)

Each of the three supported host systems Mac OS X, Linux and Windows
support compiling for all platforms listed below. Some platforms are
also supported under ARM Linux hosts such as Raspberry Pi. For each
development platform, PlatformIO defines:

- The **PlatformIO Build System** build scripts for the supported frameworks
  and SDKs
- Pre-configured presets for embedded circuit boards
- Pre-compiled toolchains and related tools for the architecture(s)

Each project must specify the platform name using the
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf). A
specific platform version can optionally be specified as well. As
embedded boards are equipped with a particular microcontroller, each
embedded board specifies what development platform it uses and this
can not be changed.

If a new board uses an architecture not in this list, a custom
development platform can be created; see [Custom Development Platforms](creating_platform.md#platform-creating).

The full list of supported development platforms is accessible on the
[PlatformIO Registry](https://registry.platformio.org/search?t=platform).

## Embedded

* [Aceinna IMU](aceinna_imu.md)
* [Atmel AVR](atmelavr.md)
* [Atmel megaAVR](atmelmegaavr.md)
* [Atmel SAM](atmelsam.md)
* [CHIPS Alliance](chipsalliance.md)
* [Espressif 32](espressif32.md)
* [Espressif 8266](espressif8266.md)
* [Freescale Kinetis](freescalekinetis.md)
* [Heltec CubeCell](heltec-cubecell.md)
* [Intel ARC32](intel_arc32.md)
* [Intel MCS-51 (8051)](intel_mcs51.md)
* [Lattice iCE40](lattice_ice40.md)
* [Maxim 32](maxim32.md)
* [Microchip PIC32](microchippic32.md)
* [Nordic nRF51](nordicnrf51.md)
* [Nordic nRF52](nordicnrf52.md)
* [NXP i.MX RT](nxpimxrt.md)
* [NXP LPC](nxplpc.md)
* [OpenHW Group](openhw.md)
* [Raspberry Pi RP2040](raspberrypi.md)
* [Renesas RA](renesas-ra.md)
* [RISC-V GAP](riscv_gap.md)
* [Shakti](shakti.md)
* [SiFive](sifive.md)
* [Silicon Labs EFM32](siliconlabsefm32.md)
* [ST STM32](ststm32.md)
* [ST STM8](ststm8.md)
* [Teensy](teensy.md)
* [TI MSP430](timsp430.md)
* [TI TIVA](titiva.md)

## Desktop

* [Native](native.md)
* [Linux ARM](linux_arm.md)
* [Linux i686](linux_i686.md)
* [Linux x86_64](linux_x86_64.md)
* [Windows x86](windows_x86.md)
