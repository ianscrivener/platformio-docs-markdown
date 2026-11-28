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

<a id="debugging-tool-atmel-ice"></a>

# Atmel-ICE

[![image](_static/images/debug_probes/atmel-ice.jpg)](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNo/atatmel-ice?PartNO=atatmel-ice&utm_source=platformio&utm_medium=docs)

Atmel-ICE is a powerful development tool for debugging and programming ARM®
Cortex®-M based SAM and AVR microcontrollers with on-chip debug capability.
Official reference can be found [here](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNo/atatmel-ice?PartNO=atatmel-ice&utm_source=platformio&utm_medium=docs).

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
debug_tool = atmel-ice
```

If you would like to use this tool for firmware uploading, please change
upload protocol:

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = atmel-ice
upload_protocol = atmel-ice
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)
* [Upload options](../../projectconf/sections/env/options/upload/index.md#projectconf-section-env-upload)

## Drivers

* **Windows:**
  When installing the Atmel-ICE on a computer running Microsoft Windows,
  the USB driver is loaded when the Atmel-ICE is first plugged in.
* **Mac:**
  Not required.
* **Linux:**
  Please install “udev” rules [99-platformio-udev.rules](../../core/installation/udev-rules.md#platformio-udev-rules). If you already installed
  them before, please check that your rules are up-to-date or repeat steps.

<!-- begin_platforms -->

## Platforms

| Name                                                       | Description                                                                                                                                                                                      |
|------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | Atmel | SMART offers Flash- based ARM products based on the ARM Cortex-M0+, Cortex-M3 and Cortex-M4 architectures, ranging from 8KB to 2MB of Flash including a rich peripheral and feature mix. |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Zephyr](../../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                                                       | Platform                                                   | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Adafruit BLM Badge](../../boards/atmelsam/adafruit_blm_badge.md#board-atmelsam-adafruit-blm-badge)                                        | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Circuit Playground Express](../../boards/atmelsam/adafruit_circuitplayground_m0.md#board-atmelsam-adafruit-circuitplayground-m0) | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Crickit M0](../../boards/atmelsam/adafruit_crickit_m0.md#board-atmelsam-adafruit-crickit-m0)                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M0](../../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M0 Express](../../boards/atmelsam/adafruit_feather_m0_express.md#board-atmelsam-adafruit-feather-m0-express)             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M4 CAN](../../boards/atmelsam/adafruit_feather_m4_can.md#board-atmelsam-adafruit-feather-m4-can)                         | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAME51J19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit Feather M4 Express](../../boards/atmelsam/adafruit_feather_m4.md#board-atmelsam-adafruit-feather-m4)                             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit Gemma M0](../../boards/atmelsam/adafruit_gemma_m0.md#board-atmelsam-adafruit-gemma-m0)                                           | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Grand Central M4](../../boards/atmelsam/adafruit_grandcentral_m4.md#board-atmelsam-adafruit-grandcentral-m4)                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51P20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit Hallowing M0](../../boards/atmelsam/adafruit_hallowing.md#board-atmelsam-adafruit-hallowing)                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Hallowing M4](../../boards/atmelsam/adafruit_hallowing_m4.md#board-atmelsam-adafruit-hallowing-m4)                               | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit ItsyBitsy M0](../../boards/atmelsam/adafruit_itsybitsy_m0.md#board-atmelsam-adafruit-itsybitsy-m0)                               | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit ItsyBitsy M4](../../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                               | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51G19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit MONSTER M4SK](../../boards/atmelsam/adafruit_monster_m4sk.md#board-atmelsam-adafruit-monster-m4sk)                               | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51G19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit Matrix Portal M4](../../boards/atmelsam/adafruit_matrix_portal_m4.md#board-atmelsam-adafruit-matrix-portal-m4)                   | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit Metro M0 Express](../../boards/atmelsam/adafruit_metro_m0.md#board-atmelsam-adafruit-metro-m0)                                   | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Metro M4](../../boards/atmelsam/adafruit_metro_m4.md#board-atmelsam-adafruit-metro-m4)                                           | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit Metro M4 AirLift Lite](../../boards/atmelsam/adafruit_metro_m4_airliftlite.md#board-atmelsam-adafruit-metro-m4-airliftlite)      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit NeoKey Trinkey](../../boards/atmelsam/adafruit_neokeytrinkey_m0.md#board-atmelsam-adafruit-neokeytrinkey-m0)                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit NeoPixel Trinkey](../../boards/atmelsam/adafruit_neotrinkey_m0.md#board-atmelsam-adafruit-neotrinkey-m0)                         | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit ProxLight Trinkey](../../boards/atmelsam/adafruit_proxlighttrinkey_m0.md#board-atmelsam-adafruit-proxlighttrinkey-m0)            | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit PyGamer Advance M4](../../boards/atmelsam/adafruit_pygamer_advance_m4.md#board-atmelsam-adafruit-pygamer-advance-m4)             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit PyGamer M4 Express](../../boards/atmelsam/adafruit_pygamer_m4.md#board-atmelsam-adafruit-pygamer-m4)                             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit PyPortal M4](../../boards/atmelsam/adafruit_pyportal_m4.md#board-atmelsam-adafruit-pyportal-m4)                                  | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit PyPortal M4 Titano](../../boards/atmelsam/adafruit_pyportal_m4_titano.md#board-atmelsam-adafruit-pyportal-m4-titano)             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit QT Py M0](../../boards/atmelsam/adafruit_qt_py_m0.md#board-atmelsam-adafruit-qt-py-m0)                                           | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Rotary Trinkey](../../boards/atmelsam/adafruit_rotarytrinkey_m0.md#board-atmelsam-adafruit-rotarytrinkey-m0)                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Slide Trinkey](../../boards/atmelsam/adafruit_slidetrinkey_m0.md#board-atmelsam-adafruit-slidetrinkey-m0)                        | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Trellis M4](../../boards/atmelsam/adafruit_trellis_m4.md#board-atmelsam-adafruit-trellis-m4)                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit Trinket M0](../../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit pIRkey](../../boards/atmelsam/adafruit_pirkey.md#board-atmelsam-adafruit-pirkey)                                                 | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit pyBadge AirLift M4](../../boards/atmelsam/adafruit_pybadge_airlift_m4.md#board-atmelsam-adafruit-pybadge-airlift-m4)             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J20A  | 120MHz      | 1008KB  | 192KB |
| [Adafruit pyBadge M4 Express](../../boards/atmelsam/adafruit_pybadge_m4.md#board-atmelsam-adafruit-pybadge-m4)                             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Arduino Due (Programming Port)](../../boards/atmelsam/due.md#board-atmelsam-due)                                                          | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino Due (USB Native Port)](../../boards/atmelsam/dueUSB.md#board-atmelsam-dueusb)                                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino M0](../../boards/atmelsam/mzeroUSB.md#board-atmelsam-mzerousb)                                                                    | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino M0 Pro (Native USB Port)](../../boards/atmelsam/mzeroproUSB.md#board-atmelsam-mzeroprousb)                                        | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino M0 Pro (Programming/Debug Port)](../../boards/atmelsam/mzeropro.md#board-atmelsam-mzeropro)                                       | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR FOX 1200](../../boards/atmelsam/mkrfox1200.md#board-atmelsam-mkrfox1200)                                                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR GSM 1400](../../boards/atmelsam/mkrgsm1400.md#board-atmelsam-mkrgsm1400)                                                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR NB 1500](../../boards/atmelsam/mkrnb1500.md#board-atmelsam-mkrnb1500)                                                         | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WAN 1300](../../boards/atmelsam/mkrwan1300.md#board-atmelsam-mkrwan1300)                                                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WAN 1310](../../boards/atmelsam/mkrwan1310.md#board-atmelsam-mkrwan1310)                                                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WiFi 1010](../../boards/atmelsam/mkrwifi1010.md#board-atmelsam-mkrwifi1010)                                                   | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR1000](../../boards/atmelsam/mkr1000USB.md#board-atmelsam-mkr1000usb)                                                           | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKRZERO](../../boards/atmelsam/mkrzero.md#board-atmelsam-mkrzero)                                                                 | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Tian](../../boards/atmelsam/tian.md#board-atmelsam-tian)                                                                          | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Zero (Programming/Debug Port)](../../boards/atmelsam/zero.md#board-atmelsam-zero)                                                 | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Zero (USB Native Port)](../../boards/atmelsam/zeroUSB.md#board-atmelsam-zerousb)                                                  | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Atmel ATSAMR21-XPRO](../../boards/atmelsam/samr21_xpro.md#board-atmelsam-samr21-xpro)                                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMR21G18A  | 48MHz       | 256KB   | 32KB  |
| [Atmel ATSAMW25-XPRO](../../boards/atmelsam/samd21g18a.md#board-atmelsam-samd21g18a)                                                       | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMC21-XPRO](../../boards/atmelsam/samc21_xpro.md#board-atmelsam-samc21-xpro)                                                       | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMC21J18A  | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMD21-XPRO](../../boards/atmelsam/samd21_xpro.md#board-atmelsam-samd21-xpro)                                                       | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | On-board | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [Digistump DigiX](../../boards/atmelsam/digix.md#board-atmelsam-digix)                                                                     | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [MKR Vidor 4000](../../boards/atmelsam/mkrvidor4000.md#board-atmelsam-mkrvidor4000)                                                        | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Minitronics v2.0](../../boards/atmelsam/minitronics20.md#board-atmelsam-minitronics20)                                                    | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [Moteino M0](../../boards/atmelsam/moteino_zero.md#board-atmelsam-moteino-zero)                                                            | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [NANO 33 IoT](../../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)                                                             | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ Autonomo](../../boards/atmelsam/sodaq_autonomo.md#board-atmelsam-sodaq-autonomo)                                                    | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ ExpLoRer](../../boards/atmelsam/sodaq_explorer.md#board-atmelsam-sodaq-explorer)                                                    | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ ONE](../../boards/atmelsam/sodaq_one.md#board-atmelsam-sodaq-one)                                                                   | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ SARA](../../boards/atmelsam/sodaq_sara.md#board-atmelsam-sodaq-sara)                                                                | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ SFF](../../boards/atmelsam/sodaq_sff.md#board-atmelsam-sodaq-sff)                                                                   | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SainSmart Due (Programming Port)](../../boards/atmelsam/sainSmartDue.md#board-atmelsam-sainsmartdue)                                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [SainSmart Due (USB Native Port)](../../boards/atmelsam/sainSmartDueUSB.md#board-atmelsam-sainsmartdueusb)                                 | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Seeeduino Femto M0](../../boards/atmelsam/seeed_femto.md#board-atmelsam-seeed-femto)                                                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino LoRaWAN](../../boards/atmelsam/seeeduino_lorawan.md#board-atmelsam-seeeduino-lorawan)                                           | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Lite MG126](../../boards/atmelsam/seeed_wio_lite_mg126.md#board-atmelsam-seeed-wio-lite-mg126)                              | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Terminal](../../boards/atmelsam/seeed_wio_terminal.md#board-atmelsam-seeed-wio-terminal)                                    | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51P19A  | 120MHz      | 496KB   | 192KB |
| [Seeeduino XIAO](../../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao)                                                            | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Zero](../../boards/atmelsam/seeed_zero.md#board-atmelsam-seeed-zero)                                                            | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun 9DoF Razor IMU M0](../../boards/atmelsam/sparkfun_samd21_9dof.md#board-atmelsam-sparkfun-samd21-9dof)                            | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun Qwiic Micro](../../boards/atmelsam/sparkfun_qwiic_micro_samd21e.md#board-atmelsam-sparkfun-qwiic-micro-samd21e)                  | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun RedBoard Turbo](../../boards/atmelsam/sparkfun_redboard_turbo.md#board-atmelsam-sparkfun-redboard-turbo)                         | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Dev Breakout](../../boards/atmelsam/sparkfun_samd21_dev_usb.md#board-atmelsam-sparkfun-samd21-dev-usb)                    | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Mini Breakout](../../boards/atmelsam/sparkfun_samd21_mini_usb.md#board-atmelsam-sparkfun-samd21-mini-usb)                 | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Pro RF](../../boards/atmelsam/sparkfun_samd21_proRF.md#board-atmelsam-sparkfun-samd21-prorf)                              | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD51 MicroMod](../../boards/atmelsam/sparkfun_samd51_micromod.md#board-atmelsam-sparkfun-samd51-micromod)                      | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J20A  | 120MHz      | 496KB   | 192KB |
| [SparkFun SAMD51 Thing Plus](../../boards/atmelsam/sparkfun_samd51_thing_plus.md#board-atmelsam-sparkfun-samd51-thing-plus)                | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD51J20A  | 120MHz      | 496KB   | 192KB |
| [Tuino 096](../../boards/atmelsam/tuinozero96.md#board-atmelsam-tuinozero96)                                                               | [Atmel SAM](../../platforms/atmelsam.md#platform-atmelsam) | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
