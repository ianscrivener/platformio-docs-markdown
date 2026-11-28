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

<a id="platform-atmelsam"></a>

# Atmel SAM

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/atmelsam](https://registry.platformio.org/platforms/platformio/atmelsam)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/atmelsam`

Atmel | SMART offers Flash- based ARM products based on the ARM Cortex-M0+, Cortex-M3 and Cortex-M4 architectures, ranging from 8KB to 2MB of Flash including a rich peripheral and feature mix.

For more detailed information please visit [vendor site](https://www.microchip.com/design-centers/32-bit?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [Atmel SAM development platform repository](https://github.com/platformio/platform-atmelsam/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [zephyr-blink](https://github.com/platformio/platform-atmelsam/tree/master/examples/zephyr-blink?utm_source=platformio.org&utm_medium=docs)
* [zephyr-subsys-logger](https://github.com/platformio/platform-atmelsam/tree/master/examples/zephyr-subsys-logger?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-atmelsam/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-atmelsam/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)
* [zephyr-drivers-lcd-hd44780](https://github.com/platformio/platform-atmelsam/tree/master/examples/zephyr-drivers-lcd-hd44780?utm_source=platformio.org&utm_medium=docs)
* [arduino-external-libs](https://github.com/platformio/platform-atmelsam/tree/master/examples/arduino-external-libs?utm_source=platformio.org&utm_medium=docs)
* [arduino-web-thing-led](https://github.com/platformio/platform-atmelsam/tree/master/examples/arduino-web-thing-led?utm_source=platformio.org&utm_medium=docs)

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

| Name                                                                                              | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------|-------------|---------|-------|
| [Arduino M0 Pro (Programming/Debug Port)](../boards/atmelsam/mzeropro.md#board-atmelsam-mzeropro) | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Arduino Zero (Programming/Debug Port)](../boards/atmelsam/zero.md#board-atmelsam-zero)           | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Atmel ATSAMR21-XPRO](../boards/atmelsam/samr21_xpro.md#board-atmelsam-samr21-xpro)               | SAMR21G18A | 48MHz       | 256KB   | 32KB  |
| [Atmel ATSAMW25-XPRO](../boards/atmelsam/samd21g18a.md#board-atmelsam-samd21g18a)                 | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMC21-XPRO](../boards/atmelsam/samc21_xpro.md#board-atmelsam-samc21-xpro)                 | SAMC21J18A | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMD21-XPRO](../boards/atmelsam/samd21_xpro.md#board-atmelsam-samd21-xpro)                 | SAMD21J18A | 48MHz       | 256KB   | 32KB  |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                                    | MCU         | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|---------|-------|
| [Adafruit BLM Badge](../boards/atmelsam/adafruit_blm_badge.md#board-atmelsam-adafruit-blm-badge)                                        | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Circuit Playground Express](../boards/atmelsam/adafruit_circuitplayground_m0.md#board-atmelsam-adafruit-circuitplayground-m0) | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Crickit M0](../boards/atmelsam/adafruit_crickit_m0.md#board-atmelsam-adafruit-crickit-m0)                                     | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M0](../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                     | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M0 Express](../boards/atmelsam/adafruit_feather_m0_express.md#board-atmelsam-adafruit-feather-m0-express)             | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M4 CAN](../boards/atmelsam/adafruit_feather_m4_can.md#board-atmelsam-adafruit-feather-m4-can)                         | SAME51J19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit Feather M4 Express](../boards/atmelsam/adafruit_feather_m4.md#board-atmelsam-adafruit-feather-m4)                             | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit Gemma M0](../boards/atmelsam/adafruit_gemma_m0.md#board-atmelsam-adafruit-gemma-m0)                                           | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Grand Central M4](../boards/atmelsam/adafruit_grandcentral_m4.md#board-atmelsam-adafruit-grandcentral-m4)                     | SAMD51P20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit Hallowing M0](../boards/atmelsam/adafruit_hallowing.md#board-atmelsam-adafruit-hallowing)                                     | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Hallowing M4](../boards/atmelsam/adafruit_hallowing_m4.md#board-atmelsam-adafruit-hallowing-m4)                               | SAMD51J19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit ItsyBitsy M0](../boards/atmelsam/adafruit_itsybitsy_m0.md#board-atmelsam-adafruit-itsybitsy-m0)                               | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit ItsyBitsy M4](../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                               | SAMD51G19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit MONSTER M4SK](../boards/atmelsam/adafruit_monster_m4sk.md#board-atmelsam-adafruit-monster-m4sk)                               | SAMD51G19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit Matrix Portal M4](../boards/atmelsam/adafruit_matrix_portal_m4.md#board-atmelsam-adafruit-matrix-portal-m4)                   | SAMD51J19A  | 120MHz      | 496KB   | 192KB |
| [Adafruit Metro M0 Express](../boards/atmelsam/adafruit_metro_m0.md#board-atmelsam-adafruit-metro-m0)                                   | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Metro M4](../boards/atmelsam/adafruit_metro_m4.md#board-atmelsam-adafruit-metro-m4)                                           | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit Metro M4 AirLift Lite](../boards/atmelsam/adafruit_metro_m4_airliftlite.md#board-atmelsam-adafruit-metro-m4-airliftlite)      | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit NeoKey Trinkey](../boards/atmelsam/adafruit_neokeytrinkey_m0.md#board-atmelsam-adafruit-neokeytrinkey-m0)                     | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit NeoPixel Trinkey](../boards/atmelsam/adafruit_neotrinkey_m0.md#board-atmelsam-adafruit-neotrinkey-m0)                         | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit ProxLight Trinkey](../boards/atmelsam/adafruit_proxlighttrinkey_m0.md#board-atmelsam-adafruit-proxlighttrinkey-m0)            | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit PyGamer Advance M4](../boards/atmelsam/adafruit_pygamer_advance_m4.md#board-atmelsam-adafruit-pygamer-advance-m4)             | SAMD51J20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit PyGamer M4 Express](../boards/atmelsam/adafruit_pygamer_m4.md#board-atmelsam-adafruit-pygamer-m4)                             | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit PyPortal M4](../boards/atmelsam/adafruit_pyportal_m4.md#board-atmelsam-adafruit-pyportal-m4)                                  | SAMD51J20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit PyPortal M4 Titano](../boards/atmelsam/adafruit_pyportal_m4_titano.md#board-atmelsam-adafruit-pyportal-m4-titano)             | SAMD51J20A  | 120MHz      | 1MB     | 256KB |
| [Adafruit QT Py M0](../boards/atmelsam/adafruit_qt_py_m0.md#board-atmelsam-adafruit-qt-py-m0)                                           | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Rotary Trinkey](../boards/atmelsam/adafruit_rotarytrinkey_m0.md#board-atmelsam-adafruit-rotarytrinkey-m0)                     | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Slide Trinkey](../boards/atmelsam/adafruit_slidetrinkey_m0.md#board-atmelsam-adafruit-slidetrinkey-m0)                        | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit Trellis M4](../boards/atmelsam/adafruit_trellis_m4.md#board-atmelsam-adafruit-trellis-m4)                                     | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Adafruit Trinket M0](../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                     | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit pIRkey](../boards/atmelsam/adafruit_pirkey.md#board-atmelsam-adafruit-pirkey)                                                 | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [Adafruit pyBadge AirLift M4](../boards/atmelsam/adafruit_pybadge_airlift_m4.md#board-atmelsam-adafruit-pybadge-airlift-m4)             | SAMD51J20A  | 120MHz      | 1008KB  | 192KB |
| [Adafruit pyBadge M4 Express](../boards/atmelsam/adafruit_pybadge_m4.md#board-atmelsam-adafruit-pybadge-m4)                             | SAMD51J19A  | 120MHz      | 512KB   | 192KB |
| [Arduino Due (Programming Port)](../boards/atmelsam/due.md#board-atmelsam-due)                                                          | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino Due (USB Native Port)](../boards/atmelsam/dueUSB.md#board-atmelsam-dueusb)                                                     | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino M0](../boards/atmelsam/mzeroUSB.md#board-atmelsam-mzerousb)                                                                    | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino M0 Pro (Native USB Port)](../boards/atmelsam/mzeroproUSB.md#board-atmelsam-mzeroprousb)                                        | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR FOX 1200](../boards/atmelsam/mkrfox1200.md#board-atmelsam-mkrfox1200)                                                      | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR GSM 1400](../boards/atmelsam/mkrgsm1400.md#board-atmelsam-mkrgsm1400)                                                      | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR NB 1500](../boards/atmelsam/mkrnb1500.md#board-atmelsam-mkrnb1500)                                                         | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WAN 1300](../boards/atmelsam/mkrwan1300.md#board-atmelsam-mkrwan1300)                                                      | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WAN 1310](../boards/atmelsam/mkrwan1310.md#board-atmelsam-mkrwan1310)                                                      | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WiFi 1010](../boards/atmelsam/mkrwifi1010.md#board-atmelsam-mkrwifi1010)                                                   | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR1000](../boards/atmelsam/mkr1000USB.md#board-atmelsam-mkr1000usb)                                                           | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKRZERO](../boards/atmelsam/mkrzero.md#board-atmelsam-mkrzero)                                                                 | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Tian](../boards/atmelsam/tian.md#board-atmelsam-tian)                                                                          | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Zero (USB Native Port)](../boards/atmelsam/zeroUSB.md#board-atmelsam-zerousb)                                                  | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Digistump DigiX](../boards/atmelsam/digix.md#board-atmelsam-digix)                                                                     | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [MKR Vidor 4000](../boards/atmelsam/mkrvidor4000.md#board-atmelsam-mkrvidor4000)                                                        | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Minitronics v2.0](../boards/atmelsam/minitronics20.md#board-atmelsam-minitronics20)                                                    | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [Moteino M0](../boards/atmelsam/moteino_zero.md#board-atmelsam-moteino-zero)                                                            | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [NANO 33 IoT](../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)                                                             | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ Autonomo](../boards/atmelsam/sodaq_autonomo.md#board-atmelsam-sodaq-autonomo)                                                    | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ ExpLoRer](../boards/atmelsam/sodaq_explorer.md#board-atmelsam-sodaq-explorer)                                                    | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ ONE](../boards/atmelsam/sodaq_one.md#board-atmelsam-sodaq-one)                                                                   | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ SARA](../boards/atmelsam/sodaq_sara.md#board-atmelsam-sodaq-sara)                                                                | SAMD21J18A  | 48MHz       | 256KB   | 32KB  |
| [SODAQ SFF](../boards/atmelsam/sodaq_sff.md#board-atmelsam-sodaq-sff)                                                                   | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SainSmart Due (Programming Port)](../boards/atmelsam/sainSmartDue.md#board-atmelsam-sainsmartdue)                                      | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [SainSmart Due (USB Native Port)](../boards/atmelsam/sainSmartDueUSB.md#board-atmelsam-sainsmartdueusb)                                 | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Seeeduino Femto M0](../boards/atmelsam/seeed_femto.md#board-atmelsam-seeed-femto)                                                      | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino LoRaWAN](../boards/atmelsam/seeeduino_lorawan.md#board-atmelsam-seeeduino-lorawan)                                           | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Lite MG126](../boards/atmelsam/seeed_wio_lite_mg126.md#board-atmelsam-seeed-wio-lite-mg126)                              | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Terminal](../boards/atmelsam/seeed_wio_terminal.md#board-atmelsam-seeed-wio-terminal)                                    | SAMD51P19A  | 120MHz      | 496KB   | 192KB |
| [Seeeduino XIAO](../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao)                                                            | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Zero](../boards/atmelsam/seeed_zero.md#board-atmelsam-seeed-zero)                                                            | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun 9DoF Razor IMU M0](../boards/atmelsam/sparkfun_samd21_9dof.md#board-atmelsam-sparkfun-samd21-9dof)                            | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun Qwiic Micro](../boards/atmelsam/sparkfun_qwiic_micro_samd21e.md#board-atmelsam-sparkfun-qwiic-micro-samd21e)                  | SAMD21E18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun RedBoard Turbo](../boards/atmelsam/sparkfun_redboard_turbo.md#board-atmelsam-sparkfun-redboard-turbo)                         | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Dev Breakout](../boards/atmelsam/sparkfun_samd21_dev_usb.md#board-atmelsam-sparkfun-samd21-dev-usb)                    | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Mini Breakout](../boards/atmelsam/sparkfun_samd21_mini_usb.md#board-atmelsam-sparkfun-samd21-mini-usb)                 | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Pro RF](../boards/atmelsam/sparkfun_samd21_proRF.md#board-atmelsam-sparkfun-samd21-prorf)                              | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD51 MicroMod](../boards/atmelsam/sparkfun_samd51_micromod.md#board-atmelsam-sparkfun-samd51-micromod)                      | SAMD51J20A  | 120MHz      | 496KB   | 192KB |
| [SparkFun SAMD51 Thing Plus](../boards/atmelsam/sparkfun_samd51_thing_plus.md#board-atmelsam-sparkfun-samd51-thing-plus)                | SAMD51J20A  | 120MHz      | 496KB   | 192KB |
| [Tuino 096](../boards/atmelsam/tuinozero96.md#board-atmelsam-tuinozero96)                                                               | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-atmelsam/releases)
of Atmel SAM development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = atmelsam
board = ...

; Specific version
[env:custom_stable]
platform = atmelsam@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-atmelsam.git
board = ...
```

## Packages

| Name                                                                                                                | Description                                                                                             |
|---------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [framework-arduino-sam](https://registry.platformio.org/tools/platformio/framework-arduino-sam)                     | The official Arduino Wiring-based Framework for ATSAM3 microcontrollers                                 |
| [framework-arduino-samd](https://registry.platformio.org/tools/platformio/framework-arduino-samd)                   | The official Arduino Wiring-based Framework for Microchip SAM D microcontrollers                        |
| [framework-arduino-samd-adafruit](https://registry.platformio.org/tools/platformio/framework-arduino-samd-adafruit) | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (Adafruit SAMD Core)                |
| [framework-arduino-samd-moteino](https://registry.platformio.org/tools/platformio/framework-arduino-samd-moteino)   | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (Moteino SAMD Core)                 |
| [framework-arduino-samd-reprap](https://registry.platformio.org/tools/platformio/framework-arduino-samd-reprap)     | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (RepRap SAMD Core)                  |
| [framework-arduino-samd-seeed](https://registry.platformio.org/tools/platformio/framework-arduino-samd-seeed)       | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (Seeed SAMD Core)                   |
| [framework-arduino-samd-sodaq](https://registry.platformio.org/tools/platformio/framework-arduino-samd-sodaq)       | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (SODAQ SAMD Core)                   |
| [framework-arduino-samd-sparkfun](https://registry.platformio.org/tools/platformio/framework-arduino-samd-sparkfun) | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (SparkFun SAMD Core)                |
| [framework-arduino-samd-tuino0](https://registry.platformio.org/tools/platformio/framework-arduino-samd-tuino0)     | Arduino Wiring-based Framework for Microchip SAM D microcontrollers (Tuino0 SAMD Core)                  |
| [framework-cmsis](https://registry.platformio.org/tools/platformio/framework-cmsis)                                 | Vendor-independent hardware abstraction layer for the Cortex-M processor series                         |
| [framework-cmsis-atmel](https://registry.platformio.org/tools/platformio/framework-cmsis-atmel)                     | Atmel Smart ARM devices CMSIS module                                                                    |
| [framework-zephyr](https://registry.platformio.org/tools/platformio/framework-zephyr)                               | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures        |
| [tool-avrdude](https://registry.platformio.org/tools/platformio/tool-avrdude)                                       | AVRDUDE is a utility to download/upload/manipulate the ROM and EEPROM contents of AVR microcontrollers  |
| [tool-bossac](https://registry.platformio.org/tools/platformio/tool-bossac)                                         | Basic Open Source SAM-BA Application (BOSSA)                                                            |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                                           | CMake is an open-source, cross-platform family of tools designed to build, test and package software    |
| [tool-dtc](https://registry.platformio.org/tools/platformio/tool-dtc)                                               | Device tree compiler                                                                                    |
| [tool-gperf](https://registry.platformio.org/tools/platformio/tool-gperf)                                           | GNU gperf is a perfect hash function generator                                                          |
| [tool-jlink](https://registry.platformio.org/tools/platformio/tool-jlink)                                           | Software and Documentation Pack for SEGGER J-Link debug probes                                          |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                                           | Ninja is a small build system with a focus on speed                                                     |
| [tool-openocd](https://registry.platformio.org/tools/platformio/tool-openocd)                                       | Open On-Chip Debugger. Free and Open On-Chip Debugging, In-System Programming and Boundary-Scan Testing |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi)               | GNU toolchain for Arm Cortex-M and Cortex-R processors                                                  |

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
| [Zephyr](../frameworks/zephyr.md#framework-zephyr)    | Zephyr is a new generation, scalable, optimized, secure RTOS for multiple hardware architectures                                                                                                                                 |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### Adafruit

| Name                                                                                                                                    | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Adafruit BLM Badge](../boards/atmelsam/adafruit_blm_badge.md#board-atmelsam-adafruit-blm-badge)                                        | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Circuit Playground Express](../boards/atmelsam/adafruit_circuitplayground_m0.md#board-atmelsam-adafruit-circuitplayground-m0) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Crickit M0](../boards/atmelsam/adafruit_crickit_m0.md#board-atmelsam-adafruit-crickit-m0)                                     | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M0](../boards/atmelsam/adafruit_feather_m0.md#board-atmelsam-adafruit-feather-m0)                                     | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M0 Express](../boards/atmelsam/adafruit_feather_m0_express.md#board-atmelsam-adafruit-feather-m0-express)             | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Feather M4 CAN](../boards/atmelsam/adafruit_feather_m4_can.md#board-atmelsam-adafruit-feather-m4-can)                         | External | SAME51J19A | 120MHz      | 496KB   | 192KB |
| [Adafruit Feather M4 Express](../boards/atmelsam/adafruit_feather_m4.md#board-atmelsam-adafruit-feather-m4)                             | External | SAMD51J19A | 120MHz      | 512KB   | 192KB |
| [Adafruit Gemma M0](../boards/atmelsam/adafruit_gemma_m0.md#board-atmelsam-adafruit-gemma-m0)                                           | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Grand Central M4](../boards/atmelsam/adafruit_grandcentral_m4.md#board-atmelsam-adafruit-grandcentral-m4)                     | External | SAMD51P20A | 120MHz      | 1MB     | 256KB |
| [Adafruit Hallowing M0](../boards/atmelsam/adafruit_hallowing.md#board-atmelsam-adafruit-hallowing)                                     | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Hallowing M4](../boards/atmelsam/adafruit_hallowing_m4.md#board-atmelsam-adafruit-hallowing-m4)                               | External | SAMD51J19A | 120MHz      | 496KB   | 192KB |
| [Adafruit ItsyBitsy M0](../boards/atmelsam/adafruit_itsybitsy_m0.md#board-atmelsam-adafruit-itsybitsy-m0)                               | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit ItsyBitsy M4](../boards/atmelsam/adafruit_itsybitsy_m4.md#board-atmelsam-adafruit-itsybitsy-m4)                               | External | SAMD51G19A | 120MHz      | 512KB   | 192KB |
| [Adafruit MONSTER M4SK](../boards/atmelsam/adafruit_monster_m4sk.md#board-atmelsam-adafruit-monster-m4sk)                               | External | SAMD51G19A | 120MHz      | 496KB   | 192KB |
| [Adafruit Matrix Portal M4](../boards/atmelsam/adafruit_matrix_portal_m4.md#board-atmelsam-adafruit-matrix-portal-m4)                   | External | SAMD51J19A | 120MHz      | 496KB   | 192KB |
| [Adafruit Metro M0 Express](../boards/atmelsam/adafruit_metro_m0.md#board-atmelsam-adafruit-metro-m0)                                   | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Metro M4](../boards/atmelsam/adafruit_metro_m4.md#board-atmelsam-adafruit-metro-m4)                                           | External | SAMD51J19A | 120MHz      | 512KB   | 192KB |
| [Adafruit Metro M4 AirLift Lite](../boards/atmelsam/adafruit_metro_m4_airliftlite.md#board-atmelsam-adafruit-metro-m4-airliftlite)      | External | SAMD51J19A | 120MHz      | 512KB   | 192KB |
| [Adafruit NeoKey Trinkey](../boards/atmelsam/adafruit_neokeytrinkey_m0.md#board-atmelsam-adafruit-neokeytrinkey-m0)                     | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit NeoPixel Trinkey](../boards/atmelsam/adafruit_neotrinkey_m0.md#board-atmelsam-adafruit-neotrinkey-m0)                         | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit ProxLight Trinkey](../boards/atmelsam/adafruit_proxlighttrinkey_m0.md#board-atmelsam-adafruit-proxlighttrinkey-m0)            | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit PyGamer Advance M4](../boards/atmelsam/adafruit_pygamer_advance_m4.md#board-atmelsam-adafruit-pygamer-advance-m4)             | External | SAMD51J20A | 120MHz      | 1MB     | 256KB |
| [Adafruit PyGamer M4 Express](../boards/atmelsam/adafruit_pygamer_m4.md#board-atmelsam-adafruit-pygamer-m4)                             | External | SAMD51J19A | 120MHz      | 512KB   | 192KB |
| [Adafruit PyPortal M4](../boards/atmelsam/adafruit_pyportal_m4.md#board-atmelsam-adafruit-pyportal-m4)                                  | External | SAMD51J20A | 120MHz      | 1MB     | 256KB |
| [Adafruit PyPortal M4 Titano](../boards/atmelsam/adafruit_pyportal_m4_titano.md#board-atmelsam-adafruit-pyportal-m4-titano)             | External | SAMD51J20A | 120MHz      | 1MB     | 256KB |
| [Adafruit QT Py M0](../boards/atmelsam/adafruit_qt_py_m0.md#board-atmelsam-adafruit-qt-py-m0)                                           | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Rotary Trinkey](../boards/atmelsam/adafruit_rotarytrinkey_m0.md#board-atmelsam-adafruit-rotarytrinkey-m0)                     | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Slide Trinkey](../boards/atmelsam/adafruit_slidetrinkey_m0.md#board-atmelsam-adafruit-slidetrinkey-m0)                        | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit Trellis M4](../boards/atmelsam/adafruit_trellis_m4.md#board-atmelsam-adafruit-trellis-m4)                                     | External | SAMD51J19A | 120MHz      | 512KB   | 192KB |
| [Adafruit Trinket M0](../boards/atmelsam/adafruit_trinket_m0.md#board-atmelsam-adafruit-trinket-m0)                                     | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit pIRkey](../boards/atmelsam/adafruit_pirkey.md#board-atmelsam-adafruit-pirkey)                                                 | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [Adafruit pyBadge AirLift M4](../boards/atmelsam/adafruit_pybadge_airlift_m4.md#board-atmelsam-adafruit-pybadge-airlift-m4)             | External | SAMD51J20A | 120MHz      | 1008KB  | 192KB |
| [Adafruit pyBadge M4 Express](../boards/atmelsam/adafruit_pybadge_m4.md#board-atmelsam-adafruit-pybadge-m4)                             | External | SAMD51J19A | 120MHz      | 512KB   | 192KB |

### Arduino

| Name                                                                                              | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Arduino Due (Programming Port)](../boards/atmelsam/due.md#board-atmelsam-due)                    | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino Due (USB Native Port)](../boards/atmelsam/dueUSB.md#board-atmelsam-dueusb)               | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [Arduino M0](../boards/atmelsam/mzeroUSB.md#board-atmelsam-mzerousb)                              | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino M0 Pro (Native USB Port)](../boards/atmelsam/mzeroproUSB.md#board-atmelsam-mzeroprousb)  | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino M0 Pro (Programming/Debug Port)](../boards/atmelsam/mzeropro.md#board-atmelsam-mzeropro) | On-board | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR FOX 1200](../boards/atmelsam/mkrfox1200.md#board-atmelsam-mkrfox1200)                | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR GSM 1400](../boards/atmelsam/mkrgsm1400.md#board-atmelsam-mkrgsm1400)                | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR NB 1500](../boards/atmelsam/mkrnb1500.md#board-atmelsam-mkrnb1500)                   | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WAN 1300](../boards/atmelsam/mkrwan1300.md#board-atmelsam-mkrwan1300)                | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WAN 1310](../boards/atmelsam/mkrwan1310.md#board-atmelsam-mkrwan1310)                | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR WiFi 1010](../boards/atmelsam/mkrwifi1010.md#board-atmelsam-mkrwifi1010)             | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKR1000](../boards/atmelsam/mkr1000USB.md#board-atmelsam-mkr1000usb)                     | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino MKRZERO](../boards/atmelsam/mkrzero.md#board-atmelsam-mkrzero)                           | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Tian](../boards/atmelsam/tian.md#board-atmelsam-tian)                                    | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Zero (Programming/Debug Port)](../boards/atmelsam/zero.md#board-atmelsam-zero)           | On-board | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [Arduino Zero (USB Native Port)](../boards/atmelsam/zeroUSB.md#board-atmelsam-zerousb)            | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [MKR Vidor 4000](../boards/atmelsam/mkrvidor4000.md#board-atmelsam-mkrvidor4000)                  | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |
| [NANO 33 IoT](../boards/atmelsam/nano_33_iot.md#board-atmelsam-nano-33-iot)                       | External | SAMD21G18A  | 48MHz       | 256KB   | 32KB  |

### Atmel

| Name                                                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Atmel ATSAMR21-XPRO](../boards/atmelsam/samr21_xpro.md#board-atmelsam-samr21-xpro) | On-board | SAMR21G18A | 48MHz       | 256KB   | 32KB  |
| [Atmel ATSAMW25-XPRO](../boards/atmelsam/samd21g18a.md#board-atmelsam-samd21g18a)   | On-board | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMC21-XPRO](../boards/atmelsam/samc21_xpro.md#board-atmelsam-samc21-xpro)   | On-board | SAMC21J18A | 48MHz       | 256KB   | 32KB  |
| [Atmel SAMD21-XPRO](../boards/atmelsam/samd21_xpro.md#board-atmelsam-samd21-xpro)   | On-board | SAMD21J18A | 48MHz       | 256KB   | 32KB  |

### Digistump

| Name                                                                | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Digistump DigiX](../boards/atmelsam/digix.md#board-atmelsam-digix) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |

### Gimasi

| Name                                                                      | Debug    | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Tuino 096](../boards/atmelsam/tuinozero96.md#board-atmelsam-tuinozero96) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### LowPowerLab

| Name                                                                                            | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [LowPowerLab CurrentRanger](../boards/atmelsam/current_ranger.md#board-atmelsam-current-ranger) | No       | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Moteino M0](../boards/atmelsam/moteino_zero.md#board-atmelsam-moteino-zero)                    | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### ReprapWorld

| Name                                                                                 | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Minitronics v2.0](../boards/atmelsam/minitronics20.md#board-atmelsam-minitronics20) | External | SAMD21J18A | 48MHz       | 256KB   | 32KB  |

### SODAQ

| Name                                                                                 | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [SODAQ Autonomo](../boards/atmelsam/sodaq_autonomo.md#board-atmelsam-sodaq-autonomo) | External | SAMD21J18A | 48MHz       | 256KB   | 32KB  |
| [SODAQ ExpLoRer](../boards/atmelsam/sodaq_explorer.md#board-atmelsam-sodaq-explorer) | External | SAMD21J18A | 48MHz       | 256KB   | 32KB  |
| [SODAQ ONE](../boards/atmelsam/sodaq_one.md#board-atmelsam-sodaq-one)                | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [SODAQ SARA](../boards/atmelsam/sodaq_sara.md#board-atmelsam-sodaq-sara)             | External | SAMD21J18A | 48MHz       | 256KB   | 32KB  |
| [SODAQ SFF](../boards/atmelsam/sodaq_sff.md#board-atmelsam-sodaq-sff)                | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### SainSmart

| Name                                                                                                    | Debug    | MCU         | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [SainSmart Due (Programming Port)](../boards/atmelsam/sainSmartDue.md#board-atmelsam-sainsmartdue)      | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |
| [SainSmart Due (USB Native Port)](../boards/atmelsam/sainSmartDueUSB.md#board-atmelsam-sainsmartdueusb) | External | AT91SAM3X8E | 84MHz       | 512KB   | 96KB  |

### Seeed

| Name                                                                                                       | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Seeeduino Femto M0](../boards/atmelsam/seeed_femto.md#board-atmelsam-seeed-femto)                         | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino LoRaWAN](../boards/atmelsam/seeeduino_lorawan.md#board-atmelsam-seeeduino-lorawan)              | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Lite MG126](../boards/atmelsam/seeed_wio_lite_mg126.md#board-atmelsam-seeed-wio-lite-mg126) | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Wio Terminal](../boards/atmelsam/seeed_wio_terminal.md#board-atmelsam-seeed-wio-terminal)       | External | SAMD51P19A | 120MHz      | 496KB   | 192KB |
| [Seeeduino XIAO](../boards/atmelsam/seeed_xiao.md#board-atmelsam-seeed-xiao)                               | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [Seeeduino Zero](../boards/atmelsam/seeed_zero.md#board-atmelsam-seeed-zero)                               | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |

### SparkFun

| Name                                                                                                                     | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [SparkFun 9DoF Razor IMU M0](../boards/atmelsam/sparkfun_samd21_9dof.md#board-atmelsam-sparkfun-samd21-9dof)             | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [SparkFun Qwiic Micro](../boards/atmelsam/sparkfun_qwiic_micro_samd21e.md#board-atmelsam-sparkfun-qwiic-micro-samd21e)   | External | SAMD21E18A | 48MHz       | 256KB   | 32KB  |
| [SparkFun RedBoard Turbo](../boards/atmelsam/sparkfun_redboard_turbo.md#board-atmelsam-sparkfun-redboard-turbo)          | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Dev Breakout](../boards/atmelsam/sparkfun_samd21_dev_usb.md#board-atmelsam-sparkfun-samd21-dev-usb)     | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Mini Breakout](../boards/atmelsam/sparkfun_samd21_mini_usb.md#board-atmelsam-sparkfun-samd21-mini-usb)  | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD21 Pro RF](../boards/atmelsam/sparkfun_samd21_proRF.md#board-atmelsam-sparkfun-samd21-prorf)               | External | SAMD21G18A | 48MHz       | 256KB   | 32KB  |
| [SparkFun SAMD51 MicroMod](../boards/atmelsam/sparkfun_samd51_micromod.md#board-atmelsam-sparkfun-samd51-micromod)       | External | SAMD51J20A | 120MHz      | 496KB   | 192KB |
| [SparkFun SAMD51 Thing Plus](../boards/atmelsam/sparkfun_samd51_thing_plus.md#board-atmelsam-sparkfun-samd51-thing-plus) | External | SAMD51J20A | 120MHz      | 496KB   | 192KB |
