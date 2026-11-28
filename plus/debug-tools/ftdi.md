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

<a id="debugging-tool-ftdi"></a>

# FTDI Chip

[![image](_static/images/debug_probes/ftdi.jpg)](http://www.ftdichip.com/USB.html?utm_source=platformio&utm_medium=docs)

FTDI Chip develops innovative silicon solutions that enhance interaction with
today’s technology. When a designer needs to add a USB port, rest assured that
FTDI Chip has a full range of USB solutions to get the job done.
Official reference can be found [here](http://www.ftdichip.com/USB.html?utm_source=platformio&utm_medium=docs).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Drivers](#drivers)
> * [Platforms](#platforms)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Configuration

You can configure debugging tool using [debug_tool](../../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in
[“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = ftdi
```

If you would like to use this tool for firmware uploading, please change
upload protocol:

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = ftdi
upload_protocol = ftdi
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)
* [Upload options](../../projectconf/sections/env/options/upload/index.md#projectconf-section-env-upload)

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

## Drivers

* **Windows:**
  * [Step-by-step guide: Drivers, Zadig, Wiring](https://community.platformio.org/t/esp32-pio-unified-debugger/4541/20)
  * [Video tutorial](https://www.hackster.io/brian-lough/use-the-platformio-debugger-on-the-esp32-using-an-esp-prog-f633b6)
* **Mac:**
  macOS contains default FTDIUSBSerialDriver driver which conflicts with
  debug tools which are based on this chip. FTDI Chip company recommends
  removing this default driver from a system. Everything should work after
  system rebooting. See detailed instruction in official application note
  (Page 16, Section 4: Uninstalling FTDI Drivers on OS X)
  [AN134: FTDI Drivers Installation guide for MAC OS X](http://www.ftdichip.com/Support/Documents/AppNotes/AN_134_FTDI_Drivers_Installation_Guide_for_MAC_OSX.pdf)
* **Linux:**
  Please install “udev” rules [99-platformio-udev.rules](../../core/installation/udev-rules.md#platformio-udev-rules). If you already installed
  them before, please check that your rules are up-to-date or repeat steps.

<!-- begin_platforms -->

## Platforms

| Name                                                                | Description                                                                                                                                                                                                                                                                |
|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.                         |
| [RISC-V GAP](../../platforms/riscv_gap.md#platform-riscv-gap)       | GreenWaves GAP8 IoT application processor enables the cost-effective development, deployment and autonomous operation of intelligent sensing devices that capture, analyze, classify and act on the fusion of rich data sources such as images, sounds or vibrations.      |
| [Shakti](../../platforms/shakti.md#platform-shakti)                 | Shakti is an open-source initiative by the RISE group at IIT-Madras, which is not only building open source, production grade processors, but also associated components like interconnect fabrics, verification tools, storage controllers, peripheral IPs and SOC tools. |
| [SiFive](../../platforms/sifive.md#platform-sifive)                 | SiFive brings the power of open source and software automation to the semiconductor industry, making it possible to develop new hardware faster and more affordably than ever before.                                                                                      |

## Frameworks

| Name                                                                               | Description                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |
| [Freedom E SDK](../../frameworks/freedom-e-sdk.md#framework-freedom-e-sdk)         | Open Source Software for Developing on the SiFive Freedom E Platform                                                                                                                                                             |
| [FreeRTOS](../../frameworks/freertos.md#framework-freertos)                        | FreeRTOS is a real-time operating system kernel for embedded devices that has been ported to 40 microcontroller platforms.                                                                                                       |
| [Mbed](../../frameworks/mbed.md#framework-mbed)                                    | Arm Mbed OS is a platform operating system designed for the internet of things                                                                                                                                                   |
| [PULP OS](../../frameworks/pulp-os.md#framework-pulp-os)                           | SDK for Greenwaves Technologies’ GAP8 IoT Application Processor                                                                                                                                                                  |
| [Shakti SDK](../../frameworks/shakti-sdk.md#framework-shakti-sdk)                  | A software development kit for developing applications on Shakti class of processors                                                                                                                                             |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)                              | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                                 | Platform                                                            | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Artix-7 35T Arty FPGA Evaluation Kit](../../boards/shakti/artix7_35t.md#board-shakti-artix7-35t)                    | [Shakti](../../platforms/shakti.md#platform-shakti)                 | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Arty A7-100: Artix-7 FPGA Development Board](../../boards/shakti/artix7_100t.md#board-shakti-artix7-100t)           | [Shakti](../../platforms/shakti.md#platform-shakti)                 | On-board | C-CLASS | 50MHz       | 0B      | 128MB |
| [Arty FPGA Dev Kit](../../boards/sifive/e310-arty.md#board-sifive-e310-arty)                                         | [SiFive](../../platforms/sifive.md#platform-sifive)                 | On-board | FE310   | 450MHz      | 16MB    | 256MB |
| [Espressif ESP-WROVER-KIT](../../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)              | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Kaluga-1 Kit](../../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1) | [Espressif 32](../../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [GAPuino GAP8](../../boards/riscv_gap/gapuino.md#board-riscv-gap-gapuino)                                            | [RISC-V GAP](../../platforms/riscv_gap.md#platform-riscv-gap)       | On-board | GAP8    | 250MHz      | 64MB    | 8MB   |
| [HiFive Unleashed](../../boards/sifive/hifive-unleashed.md#board-sifive-hifive-unleashed)                            | [SiFive](../../platforms/sifive.md#platform-sifive)                 | On-board | FU540   | 1500MHz     | 32MB    | 8GB   |
| [HiFive1](../../boards/sifive/hifive1.md#board-sifive-hifive1)                                                       | [SiFive](../../platforms/sifive.md#platform-sifive)                 | On-board | FE310   | 320MHz      | 16MB    | 16KB  |
| [Parashu on Artix-7 100T Arty FPGA Evaluation Kit](../../boards/shakti/parashu.md#board-shakti-parashu)              | [Shakti](../../platforms/shakti.md#platform-shakti)                 | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Pinaka on Artix-7 35T Arty FPGA Evaluation Kit](../../boards/shakti/pinaka.md#board-shakti-pinaka)                  | [Shakti](../../platforms/shakti.md#platform-shakti)                 | On-board | E-CLASS | 50MHz       | 0B      | 128KB |
| [Vajra on Arty A7-100: Artix-7 FPGA Development Board](../../boards/shakti/vajra.md#board-shakti-vajra)              | [Shakti](../../platforms/shakti.md#platform-shakti)                 | On-board | C-CLASS | 50MHz       | 0B      | 128MB |
