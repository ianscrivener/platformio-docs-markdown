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

<a id="platform-microchippic32"></a>

# Microchip PIC32

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/microchippic32](https://registry.platformio.org/platforms/platformio/microchippic32)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/microchippic32`

Microchip’s 32-bit portfolio with the MIPS microAptiv or M4K core offer high performance microcontrollers, and all the tools needed to develop your embedded projects. PIC32 MCUs gives your application the processing power, memory and peripherals your design needs!

For more detailed information please visit [vendor site](http://www.microchip.com/design-centers/32-bit?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [Microchip PIC32 development platform repository](https://github.com/platformio/platform-microchippic32/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [arduino-blink](https://github.com/platformio/platform-microchippic32/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-microchippic32/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-microchippic32/releases)
of Microchip PIC32 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = microchippic32
board = ...

; Specific version
[env:custom_stable]
platform = microchippic32@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-microchippic32.git
board = ...
```

## Packages

| Name                                                                                                                | Description                                                         |
|---------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| [framework-arduinomicrochippic32](https://registry.platformio.org/tools/platformio/framework-arduinomicrochippic32) | Arduino Wiring-based Framework for Microchip PIC32 microcontrollers |
| [tool-pic32prog](https://registry.platformio.org/tools/platformio/tool-pic32prog)                                   | Flash programming utility for Microchip PIC32 microcontrollers      |
| [toolchain-microchippic32](https://registry.platformio.org/tools/platformio/toolchain-microchippic32)               | GCC Toolchain for Microchip PIC32                                   |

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

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### 4D Systems

| Name                                                                                                     | Debug   | MCU          | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [4D Systems PICadillo 35T](../boards/microchippic32/picadillo_35t.md#board-microchippic32-picadillo-35t) | No      | 32MX795F512L | 80MHz       | 508KB   | 128KB |

### BOXTEC

| Name                                                                                                               | Debug   | MCU          | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [HelvePic32](../boards/microchippic32/helvepic32.md#board-microchippic32-helvepic32)                               | No      | 32MX250F128B | 48MHz       | 120KB   | 32KB  |
| [HelvePic32](../boards/microchippic32/helvepic32_breadboardside.md#board-microchippic32-helvepic32-breadboardside) | No      | 32MX250F128B | 48MHz       | 120KB   | 32KB  |
| [HelvePic32](../boards/microchippic32/helvepic32_smd.md#board-microchippic32-helvepic32-smd)                       | No      | 32MX250F128D | 48MHz       | 120KB   | 32KB  |
| [HelvePic32 MX270](../boards/microchippic32/helvepic32_mx270.md#board-microchippic32-helvepic32-mx270)             | No      | 32MX270F256B | 48MHz       | 244KB   | 62KB  |
| [HelvePic32 Robot](../boards/microchippic32/helvepic32_robot.md#board-microchippic32-helvepic32-robot)             | No      | 32MX270F256D | 48MHz       | 244KB   | 62KB  |
| [HelvePic32 SMD MX270](../boards/microchippic32/helvepic32_smd_mx270.md#board-microchippic32-helvepic32-smd-mx270) | No      | 32MX270F256D | 48MHz       | 244KB   | 62KB  |

### ChipKIT

| Name                                                                                    | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [RGB Station](../boards/microchippic32/rgb_station.md#board-microchippic32-rgb-station) | No      | 32MX270F256D | 48MHz       | 240KB   | 62KB  |

### Digilent

| Name                                                                                                              | Debug   | MCU            | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|---------|----------------|-------------|---------|-------|
| [Digilent Cerebot 32MX4](../boards/microchippic32/cerebot32mx4.md#board-microchippic32-cerebot32mx4)              | No      | 32MX460F512L   | 80MHz       | 508KB   | 32KB  |
| [Digilent Cerebot 32MX7](../boards/microchippic32/cerebot32mx7.md#board-microchippic32-cerebot32mx7)              | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent OpenScope](../boards/microchippic32/openscope.md#board-microchippic32-openscope)                        | No      | 32MZ2048EFG124 | 200MHz      | 1.98MB  | 512KB |
| [Digilent chipKIT Cmod](../boards/microchippic32/chipkit_cmod.md#board-microchippic32-chipkit-cmod)               | No      | 32MX150F128D   | 40MHz       | 124KB   | 32KB  |
| [Digilent chipKIT DP32](../boards/microchippic32/chipkit_dp32.md#board-microchippic32-chipkit-dp32)               | No      | 32MX250F128B   | 40MHz       | 120KB   | 32KB  |
| [Digilent chipKIT MAX32](../boards/microchippic32/mega_pic32.md#board-microchippic32-mega-pic32)                  | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent chipKIT MX3](../boards/microchippic32/chipkit_mx3.md#board-microchippic32-chipkit-mx3)                  | No      | 32MX320F128H   | 80MHz       | 124KB   | 16KB  |
| [Digilent chipKIT Pro MX4](../boards/microchippic32/chipkit_pro_mx4.md#board-microchippic32-chipkit-pro-mx4)      | No      | 32MX460F512L   | 80MHz       | 508KB   | 32KB  |
| [Digilent chipKIT Pro MX7](../boards/microchippic32/chipkit_pro_mx7.md#board-microchippic32-chipkit-pro-mx7)      | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent chipKIT UNO32](../boards/microchippic32/uno_pic32.md#board-microchippic32-uno-pic32)                    | No      | 32MX320F128H   | 80MHz       | 124KB   | 16KB  |
| [Digilent chipKIT WF32](../boards/microchippic32/chipkit_wf32.md#board-microchippic32-chipkit-wf32)               | No      | 32MX695F512L   | 80MHz       | 508KB   | 128KB |
| [Digilent chipKIT WiFire](../boards/microchippic32/chipkit_wifire.md#board-microchippic32-chipkit-wifire)         | No      | 32MZ2048ECG100 | 200MHz      | 1.98MB  | 512KB |
| [Digilent chipKIT uC32](../boards/microchippic32/chipkit_uc32.md#board-microchippic32-chipkit-uc32)               | No      | 32MX340F512H   | 80MHz       | 508KB   | 32KB  |
| [chipKIT WiFire rev. C](../boards/microchippic32/chipkit_wifire_revc.md#board-microchippic32-chipkit-wifire-revc) | No      | 32MZ2048EFG100 | 200MHz      | 1.98MB  | 512KB |

### Fubarino

| Name                                                                                           | Debug   | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [Fubarino Mini](../boards/microchippic32/fubarino_mini.md#board-microchippic32-fubarino-mini)  | No      | 32MX250F128D | 48MHz       | 120KB   | 32KB  |
| [Fubarino SD (1.5)](../boards/microchippic32/fubarino_sd.md#board-microchippic32-fubarino-sd)  | No      | 32MX795F512H | 80MHz       | 508KB   | 128KB |
| [Mini 2.0](../boards/microchippic32/fubarino_mini_20.md#board-microchippic32-fubarino-mini-20) | No      | 32MX270F256D | 48MHz       | 240KB   | 62KB  |

### Makerology

| Name                                                                               | Debug   | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [DataStation Mini](../boards/microchippic32/dsmini.md#board-microchippic32-dsmini) | No      | 32MX150F128C | 40MHz       | 120KB   | 32KB  |

### MikroElektronika

| Name                                                                                                           | Debug   | MCU            | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|---------|----------------|-------------|---------|-------|
| [MikroElektronika Clicker 2](../boards/microchippic32/clicker2.md#board-microchippic32-clicker2)               | No      | 32MX460F512L   | 80MHz       | 508KB   | 32KB  |
| [MikroElektronika Flip N Click MZ](../boards/microchippic32/flipnclickmz.md#board-microchippic32-flipnclickmz) | No      | 32MZ2048EFH100 | 252MHz      | 1.98MB  | 512KB |

### Olimex

| Name                                                                                            | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [Olimex PIC32-PINGUINO](../boards/microchippic32/pinguino32.md#board-microchippic32-pinguino32) | No      | 32MX440F256H | 80MHz       | 252KB   | 32KB  |

### OpenBCI

| Name                                                                              | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [OpenBCI 32bit](../boards/microchippic32/openbci.md#board-microchippic32-openbci) | No      | 32MX250F128B | 40MHz       | 120KB   | 32KB  |

### PONTECH

| Name                                                                                         | Debug   | MCU          | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [PONTECH UAV100](../boards/microchippic32/usbono_pic32.md#board-microchippic32-usbono-pic32) | No      | 32MX440F512H | 80MHz       | 508KB   | 32KB  |

### Pontech

| Name                                                                                           | Debug   | MCU            | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|---------|----------------|-------------|---------|-------|
| [Pontech NoFire](../boards/microchippic32/nofire.md#board-microchippic32-nofire)               | No      | 32MZ2048EFG100 | 200MHz      | 1.98MB  | 512KB |
| [Pontech Quick240](../boards/microchippic32/quick240_usb.md#board-microchippic32-quick240-usb) | No      | 32MX795F512L   | 80MHz       | 508KB   | 128KB |

### SeeedStudio

| Name                                                                                          | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [SeeedStudio CUI32stem](../boards/microchippic32/cui32stem.md#board-microchippic32-cui32stem) | No      | 32MX795F512H | 80MHz       | 508KB   | 128KB |

### SparkFun

| Name                                                                                          | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [Pic32 CUI32-Development Stick](../boards/microchippic32/cui32.md#board-microchippic32-cui32) | No      | 32MX440F512H | 80MHz       | 508KB   | 32KB  |

### UBW32

| Name                                                                                    | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [UBW32 MX460](../boards/microchippic32/ubw32_mx460.md#board-microchippic32-ubw32-mx460) | No      | 32MX460F512L | 80MHz       | 508KB   | 32KB  |
| [UBW32 MX795](../boards/microchippic32/ubw32_mx795.md#board-microchippic32-ubw32-mx795) | No      | 32MX795F512L | 80MHz       | 508KB   | 128KB |

### chipKIT

| Name                                                                          | Debug   | MCU          | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [chipKIT Lenny](../boards/microchippic32/lenny.md#board-microchippic32-lenny) | No      | 32MX270F256D | 40MHz       | 120KB   | 32KB  |

### element14

| Name                                                                                           | Debug   | MCU          | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------|---------|--------------|-------------|---------|-------|
| [Element14 chipKIT Pi](../boards/microchippic32/chipkit_pi.md#board-microchippic32-chipkit-pi) | No      | 32MX250F128B | 40MHz       | 120KB   | 32KB  |
