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

<a id="platform-atmelmegaavr"></a>

# Atmel megaAVR

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/atmelmegaavr](https://registry.platformio.org/platforms/platformio/atmelmegaavr)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/atmelmegaavr`

8-bit MCUs Built for Real-time Control with Core Independent Peripherals combining intelligent hardware peripherals along with the low-power capability of an AVR core, megaAVR microcontrollers (MCUs) broaden the effectiveness of your real-time control systems.

For more detailed information please visit [vendor site](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/atmega4809?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Examples](#examples)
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

## Configuration

> * [Upload using Programmer](#upload-using-programmer)
>   * [Upload using pymcuprog serialUPDI](#upload-using-pymcuprog-serialupdi)
>   * [Upload using pyupdi](#upload-using-pyupdi)
> * [Fuses programming](#fuses-programming)
>   * [Custom fuses](#custom-fuses)
>   * [Overriding default fuses command](#overriding-default-fuses-command)
> * [Bootloader programming](#bootloader-programming)
>   * [Custom bootloader](#custom-bootloader)
>   * [Overriding default bootloader command](#overriding-default-bootloader-command)

<a id="atmelmegaavr-upload-via-programmer"></a>

### Upload using Programmer

In the case of external programmers, it’s easy to brick a board simply by specifying
incorrect upload flags. It’s highly recommended to use the
[upload_command](../projectconf/sections/env/options/upload/upload_command.md#projectconf-upload-command) option that gives the full control over flags used
for uploading. Please read [Upload using Programmer](atmelavr.md#atmelavr-upload-via-programmer) for more information.

#### Upload using pymcuprog serialUPDI

`pymcuprog` is a Python-based CLI tool for programming AVR devices with UPDI interface
using either a Microchip debugger (Atmel-ICE, Power Debugger, PICkit4, Snap, PKOB nano /
nEDBG / Curiosity Nano debugger) or via a standard serial port. It can be installed
directly in the PlatformIO virtual environment using the following command:

```bash
python -m pip install pymcuprog
```

Once `pymcuprog` is installed it can be used as the uploader via a custom
[upload_command](../projectconf/sections/env/options/upload/upload_command.md#projectconf-upload-command) option, for example:

```ini
[env:ATmega3209_pymcuprog_upload]
platform = atmelmegaavr
framework = arduino
board = ATmega3209
upload_speed = 115200
upload_flags =
    --tool
    uart
    --device
    atmega3209
    --uart
    $UPLOAD_PORT
    --clk
    $UPLOAD_SPEED
upload_command = pymcuprog write --erase $UPLOAD_FLAGS --filename $SOURCE
```

#### NOTE
When using a Microchip debugger it must be specified in the --tool argument, and the --uart argument omitted.

More information and a typical circuit diagram can be found in the official
[pymcuprog repository](https://github.com/microchip-pic-avr-tools/pymcuprog#serial-port-updi-pyupdi).

`pymcuprog` is maintained by Microchip, and published on [GitHub](https://github.com/microchip-pic-avr-tools/pymcuprog) and [pypi.org](https://pypi.org/project/pymcuprog/).

#### Upload using pyupdi

`pyupdi` is a Python-based tool for programming tinyAVR and megaAVR devices with UPDI
interface via a standard serial port. It can be installed directly in the PlatformIO
virtual environment using the following command:

```bash
python -m pip install https://github.com/mraardvark/pyupdi/archive/master.zip
```

Once `pyupdi` is installed it can be used as the uploader via a custom
[upload_command](../projectconf/sections/env/options/upload/upload_command.md#projectconf-upload-command) option, for example:

```ini
[env:ATmega3209_pyupdi_upload]
platform = atmelmegaavr
framework = arduino
board = ATmega3209
upload_speed = 115200
upload_flags =
    -d
    mega3209
    -c
    $UPLOAD_PORT
    -b
    $UPLOAD_SPEED
upload_command = pyupdi $UPLOAD_FLAGS -f $SOURCE
```

#### WARNING
Device names used in in `pyupdi` differ from MCU names used in the `atmelmegaavr`
platform. Run `pyupdi --help` to see the list of supported devices.

More information and a typical circuit diagram can be found in the official
[pyupdi repository](https://github.com/mraardvark/pyupdi) repository.

### Fuses programming

PlatformIO has a built-in target called `fuses` for setting fuse bits. The default fuse
bits are predefined in the board manifest file in the `fuses` section. For example,
[fuses section for Arduino Nano Every board](https://github.com/platformio/platform-atmelmegaavr/blob/develop/boards/nano_every.json).
To set fuse bits you need to use target `fuses` with [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command.

#### Custom fuses

Custom fuse values and upload flags (based on upload protocol) should be specified in
[“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf). An example of setting custom fuses for `ATmega3209` board:

```ini
[env:custom_fuses]
platform = atmelmegaavr
framework = arduino
board = ATmega3209
upload_protocol = xplainedmini_updi
board_fuses.bootend = 0xAA
board_fuses.syscfg0 = 0xBB
board_fuses.osccfg = 0xCC
```

#### Overriding default fuses command

For more detailed information read [Overriding default fuses command](atmelavr.md#atmelavr-overriding-fuses-command).

### Bootloader programming

PlatformIO has a built-in target called `bootloader` for flashing bootloaders. The
default bootloader image and corresponding fuse bits are predefined in the board manifest
file in the `bootloader` section, for example, [Arduino Uno WiFi Rev2](https://github.com/platformio/platform-atmelmegaavr/blob/develop/boards/uno_wifi_rev2.json).
To upload a bootloader image you need to use target `bootloader` with
[`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command.

#### Custom bootloader

Custom bootloader and accompanying fuses should be specified in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).
An example of setting custom bootloader for `ATmega4808` board:

```ini
[env:ATmega4808]
platform = atmelmegaavr
framework = arduino
board = ATmega4808

board_bootloader.file = /path/to/custom/bootloader.hex
board_bootloader.bootend = 0xFF
board_bootloader.syscfg0 = 0xDE
board_bootloader.osccfg = 0xFD
board_bootloader.lock_bits = 0x0F
```

#### Overriding default bootloader command

For more detailed information read [Overriding default bootloader command](atmelavr.md#atmelavr-overriding-bootloader-command).

## Examples

Examples are listed from [Atmel megaAVR development platform repository](https://github.com/platformio/platform-atmelmegaavr/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [arduino-blink](https://github.com/platformio/platform-atmelmegaavr/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [native-blink](https://github.com/platformio/platform-atmelmegaavr/tree/master/examples/native-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-atmelmegaavr/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)
* [arduino-external-libs](https://github.com/platformio/platform-atmelmegaavr/tree/master/examples/arduino-external-libs?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-atmelmegaavr/releases)
of Atmel megaAVR development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = atmelmegaavr
board = ...

; Specific version
[env:custom_stable]
platform = atmelmegaavr@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-atmelmegaavr.git
board = ...
```

## Packages

| Name                                                                                                                              | Description                                                                                                |
|-----------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| [framework-arduino-megaavr](https://registry.platformio.org/tools/platformio/framework-arduino-megaavr)                           | Arduino Wiring-based Framework for Microchip megaAVR microcontrollers                                      |
| [framework-arduino-megaavr-dxcore](https://registry.platformio.org/tools/platformio/framework-arduino-megaavr-dxcore)             | Arduino Wiring-based Framework for Microchip megaAVR microcontrollers (DxCore)                             |
| [framework-arduino-megaavr-megacorex](https://registry.platformio.org/tools/platformio/framework-arduino-megaavr-megacorex)       | Arduino Wiring-based Framework for Microchip megaAVR microcontrollers (MegaCoreX)                          |
| [framework-arduino-megaavr-megatinycore](https://registry.platformio.org/tools/platformio/framework-arduino-megaavr-megatinycore) | Arduino Wiring-based Framework for Microchip tinyAVR 0-series and 1-series chips (megaTinyCore)            |
| [tool-avrdude](https://registry.platformio.org/tools/platformio/tool-avrdude)                                                     | AVRDUDE is a utility to download/upload/manipulate the ROM and EEPROM contents of AVR microcontrollers     |
| [tool-avrdude-megaavr](https://registry.platformio.org/tools/platformio/tool-avrdude-megaavr)                                     | AVRDUDE is a utility to download/upload/manipulate the ROM and EEPROM contents of megaAVR microcontrollers |
| [toolchain-atmelavr](https://registry.platformio.org/tools/platformio/toolchain-atmelavr)                                         | GCC Toolchain for Microchip AVR microcontrollers                                                           |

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

### Arduino

| Name                                                                                              | Debug   | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|---------|------------|-------------|---------|-------|
| [Arduino Nano Every](../boards/atmelmegaavr/nano_every.md#board-atmelmegaavr-nano-every)          | No      | ATMEGA4809 | 16MHz       | 47.50KB | 6KB   |
| [Arduino Uno WiFi Rev2](../boards/atmelmegaavr/uno_wifi_rev2.md#board-atmelmegaavr-uno-wifi-rev2) | No      | ATMEGA4809 | 16MHz       | 47.50KB | 6KB   |

### Microchip

| Name                                                                                                              | Debug   | MCU        | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------|---------|------------|-------------|---------|-------|
| [ATmega1608](../boards/atmelmegaavr/ATmega1608.md#board-atmelmegaavr-atmega1608)                                  | No      | ATMEGA1608 | 16MHz       | 16KB    | 2KB   |
| [ATmega1609](../boards/atmelmegaavr/ATmega1609.md#board-atmelmegaavr-atmega1609)                                  | No      | ATMEGA1609 | 16MHz       | 16KB    | 2KB   |
| [ATmega3208](../boards/atmelmegaavr/ATmega3208.md#board-atmelmegaavr-atmega3208)                                  | No      | ATMEGA3208 | 16MHz       | 32KB    | 4KB   |
| [ATmega3209](../boards/atmelmegaavr/ATmega3209.md#board-atmelmegaavr-atmega3209)                                  | No      | ATMEGA3209 | 16MHz       | 32KB    | 4KB   |
| [ATmega4808](../boards/atmelmegaavr/ATmega4808.md#board-atmelmegaavr-atmega4808)                                  | No      | ATMEGA4808 | 16MHz       | 48KB    | 6KB   |
| [ATmega4809](../boards/atmelmegaavr/ATmega4809.md#board-atmelmegaavr-atmega4809)                                  | No      | ATMEGA4809 | 16MHz       | 48KB    | 6KB   |
| [ATmega808](../boards/atmelmegaavr/ATmega808.md#board-atmelmegaavr-atmega808)                                     | No      | ATMEGA808  | 16MHz       | 8KB     | 1KB   |
| [ATmega809](../boards/atmelmegaavr/ATmega809.md#board-atmelmegaavr-atmega809)                                     | No      | ATMEGA809  | 16MHz       | 8KB     | 1KB   |
| [ATtiny1604](../boards/atmelmegaavr/ATtiny1604.md#board-atmelmegaavr-attiny1604)                                  | No      | ATTINY1604 | 16MHz       | 16KB    | 1KB   |
| [ATtiny1606](../boards/atmelmegaavr/ATtiny1606.md#board-atmelmegaavr-attiny1606)                                  | No      | ATTINY1606 | 16MHz       | 16KB    | 1KB   |
| [ATtiny1607](../boards/atmelmegaavr/ATtiny1607.md#board-atmelmegaavr-attiny1607)                                  | No      | ATTINY1607 | 16MHz       | 16KB    | 1KB   |
| [ATtiny1614](../boards/atmelmegaavr/ATtiny1614.md#board-atmelmegaavr-attiny1614)                                  | No      | ATTINY1614 | 16MHz       | 16KB    | 2KB   |
| [ATtiny1616](../boards/atmelmegaavr/ATtiny1616.md#board-atmelmegaavr-attiny1616)                                  | No      | ATTINY1616 | 16MHz       | 16KB    | 2KB   |
| [ATtiny1617](../boards/atmelmegaavr/ATtiny1617.md#board-atmelmegaavr-attiny1617)                                  | No      | ATTINY1617 | 16MHz       | 16KB    | 2KB   |
| [ATtiny1624](../boards/atmelmegaavr/ATtiny1624.md#board-atmelmegaavr-attiny1624)                                  | No      | ATTINY1624 | 16MHz       | 16KB    | 2KB   |
| [ATtiny1626](../boards/atmelmegaavr/ATtiny1626.md#board-atmelmegaavr-attiny1626)                                  | No      | ATTINY1626 | 16MHz       | 16KB    | 2KB   |
| [ATtiny1627](../boards/atmelmegaavr/ATtiny1627.md#board-atmelmegaavr-attiny1627)                                  | No      | ATTINY1627 | 16MHz       | 16KB    | 2KB   |
| [ATtiny202](../boards/atmelmegaavr/ATtiny202.md#board-atmelmegaavr-attiny202)                                     | No      | ATTINY202  | 16MHz       | 2KB     | 128B  |
| [ATtiny204](../boards/atmelmegaavr/ATtiny204.md#board-atmelmegaavr-attiny204)                                     | No      | ATTINY204  | 16MHz       | 2KB     | 128B  |
| [ATtiny212](../boards/atmelmegaavr/ATtiny212.md#board-atmelmegaavr-attiny212)                                     | No      | ATTINY212  | 16MHz       | 2KB     | 128B  |
| [ATtiny214](../boards/atmelmegaavr/ATtiny214.md#board-atmelmegaavr-attiny214)                                     | No      | ATTINY214  | 16MHz       | 2KB     | 128B  |
| [ATtiny3216](../boards/atmelmegaavr/ATtiny3216.md#board-atmelmegaavr-attiny3216)                                  | No      | ATTINY3216 | 16MHz       | 32KB    | 2KB   |
| [ATtiny3217](../boards/atmelmegaavr/ATtiny3217.md#board-atmelmegaavr-attiny3217)                                  | No      | ATTINY3217 | 16MHz       | 32KB    | 2KB   |
| [ATtiny3224](../boards/atmelmegaavr/ATtiny3224.md#board-atmelmegaavr-attiny3224)                                  | No      | ATTINY3224 | 16MHz       | 32KB    | 3KB   |
| [ATtiny3226](../boards/atmelmegaavr/ATtiny3226.md#board-atmelmegaavr-attiny3226)                                  | No      | ATTINY3226 | 16MHz       | 32KB    | 3KB   |
| [ATtiny3227](../boards/atmelmegaavr/ATtiny3227.md#board-atmelmegaavr-attiny3227)                                  | No      | ATTINY3227 | 16MHz       | 32KB    | 3KB   |
| [ATtiny402](../boards/atmelmegaavr/ATtiny402.md#board-atmelmegaavr-attiny402)                                     | No      | ATTINY402  | 16MHz       | 4KB     | 256B  |
| [ATtiny404](../boards/atmelmegaavr/ATtiny404.md#board-atmelmegaavr-attiny404)                                     | No      | ATTINY404  | 16MHz       | 4KB     | 256B  |
| [ATtiny406](../boards/atmelmegaavr/ATtiny406.md#board-atmelmegaavr-attiny406)                                     | No      | ATTINY406  | 16MHz       | 4KB     | 256B  |
| [ATtiny412](../boards/atmelmegaavr/ATtiny412.md#board-atmelmegaavr-attiny412)                                     | No      | ATTINY412  | 16MHz       | 4KB     | 256B  |
| [ATtiny414](../boards/atmelmegaavr/ATtiny414.md#board-atmelmegaavr-attiny414)                                     | No      | ATTINY414  | 16MHz       | 4KB     | 256B  |
| [ATtiny416](../boards/atmelmegaavr/ATtiny416.md#board-atmelmegaavr-attiny416)                                     | No      | ATTINY416  | 16MHz       | 4KB     | 256B  |
| [ATtiny416 Xplained Nano](../boards/atmelmegaavr/xplained_nano_416.md#board-atmelmegaavr-xplained-nano-416)       | No      | ATTINY416  | 20MHz       | 4KB     | 256B  |
| [ATtiny417](../boards/atmelmegaavr/ATtiny417.md#board-atmelmegaavr-attiny417)                                     | No      | ATTINY417  | 16MHz       | 4KB     | 256B  |
| [ATtiny424](../boards/atmelmegaavr/ATtiny424.md#board-atmelmegaavr-attiny424)                                     | No      | ATTINY424  | 16MHz       | 4KB     | 512B  |
| [ATtiny426](../boards/atmelmegaavr/ATtiny426.md#board-atmelmegaavr-attiny426)                                     | No      | ATTINY426  | 16MHz       | 4KB     | 512B  |
| [ATtiny427](../boards/atmelmegaavr/ATtiny427.md#board-atmelmegaavr-attiny427)                                     | No      | ATTINY427  | 16MHz       | 4KB     | 512B  |
| [ATtiny804](../boards/atmelmegaavr/ATtiny804.md#board-atmelmegaavr-attiny804)                                     | No      | ATTINY804  | 16MHz       | 8KB     | 512B  |
| [ATtiny806](../boards/atmelmegaavr/ATtiny806.md#board-atmelmegaavr-attiny806)                                     | No      | ATTINY806  | 16MHz       | 8KB     | 512B  |
| [ATtiny807](../boards/atmelmegaavr/ATtiny807.md#board-atmelmegaavr-attiny807)                                     | No      | ATTINY807  | 16MHz       | 8KB     | 512B  |
| [ATtiny814](../boards/atmelmegaavr/ATtiny814.md#board-atmelmegaavr-attiny814)                                     | No      | ATTINY814  | 16MHz       | 8KB     | 512B  |
| [ATtiny816](../boards/atmelmegaavr/ATtiny816.md#board-atmelmegaavr-attiny816)                                     | No      | ATTINY816  | 16MHz       | 8KB     | 512B  |
| [ATtiny817](../boards/atmelmegaavr/ATtiny817.md#board-atmelmegaavr-attiny817)                                     | No      | ATTINY817  | 16MHz       | 8KB     | 512B  |
| [ATtiny824](../boards/atmelmegaavr/ATtiny824.md#board-atmelmegaavr-attiny824)                                     | No      | ATTINY824  | 16MHz       | 8KB     | 1KB   |
| [ATtiny826](../boards/atmelmegaavr/ATtiny826.md#board-atmelmegaavr-attiny826)                                     | No      | ATTINY826  | 16MHz       | 8KB     | 1KB   |
| [ATtiny827](../boards/atmelmegaavr/ATtiny827.md#board-atmelmegaavr-attiny827)                                     | No      | ATTINY827  | 16MHz       | 8KB     | 1KB   |
| [AVR-IoT WG Development Board](../boards/atmelmegaavr/avr_iot_wg.md#board-atmelmegaavr-avr-iot-wg)                | No      | ATMEGA4808 | 16MHz       | 48KB    | 6KB   |
| [AVR128DA28](../boards/atmelmegaavr/AVR128DA28.md#board-atmelmegaavr-avr128da28)                                  | No      | AVR128DA28 | 24MHz       | 128KB   | 16KB  |
| [AVR128DA32](../boards/atmelmegaavr/AVR128DA32.md#board-atmelmegaavr-avr128da32)                                  | No      | AVR128DA32 | 24MHz       | 128KB   | 16KB  |
| [AVR128DA48](../boards/atmelmegaavr/AVR128DA48.md#board-atmelmegaavr-avr128da48)                                  | No      | AVR128DA48 | 24MHz       | 128KB   | 16KB  |
| [AVR128DA64](../boards/atmelmegaavr/AVR128DA64.md#board-atmelmegaavr-avr128da64)                                  | No      | AVR128DA64 | 24MHz       | 128KB   | 16KB  |
| [AVR128DB28](../boards/atmelmegaavr/AVR128DB28.md#board-atmelmegaavr-avr128db28)                                  | No      | AVR128DB28 | 24MHz       | 128KB   | 16KB  |
| [AVR128DB32](../boards/atmelmegaavr/AVR128DB32.md#board-atmelmegaavr-avr128db32)                                  | No      | AVR128DB32 | 24MHz       | 128KB   | 16KB  |
| [AVR128DB48](../boards/atmelmegaavr/AVR128DB48.md#board-atmelmegaavr-avr128db48)                                  | No      | AVR128DB48 | 24MHz       | 128KB   | 16KB  |
| [AVR128DB64](../boards/atmelmegaavr/AVR128DB64.md#board-atmelmegaavr-avr128db64)                                  | No      | AVR128DB64 | 24MHz       | 128KB   | 16KB  |
| [AVR32DA28](../boards/atmelmegaavr/AVR32DA28.md#board-atmelmegaavr-avr32da28)                                     | No      | AVR32DA28  | 24MHz       | 32KB    | 4KB   |
| [AVR32DA32](../boards/atmelmegaavr/AVR32DA32.md#board-atmelmegaavr-avr32da32)                                     | No      | AVR32DA32  | 24MHz       | 32KB    | 4KB   |
| [AVR32DA48](../boards/atmelmegaavr/AVR32DA48.md#board-atmelmegaavr-avr32da48)                                     | No      | AVR32DA48  | 24MHz       | 32KB    | 4KB   |
| [AVR32DB28](../boards/atmelmegaavr/AVR32DB28.md#board-atmelmegaavr-avr32db28)                                     | No      | AVR32DB28  | 24MHz       | 32KB    | 4KB   |
| [AVR32DB32](../boards/atmelmegaavr/AVR32DB32.md#board-atmelmegaavr-avr32db32)                                     | No      | AVR32DB32  | 24MHz       | 32KB    | 4KB   |
| [AVR32DB48](../boards/atmelmegaavr/AVR32DB48.md#board-atmelmegaavr-avr32db48)                                     | No      | AVR32DB48  | 24MHz       | 32KB    | 4KB   |
| [AVR64DA28](../boards/atmelmegaavr/AVR64DA28.md#board-atmelmegaavr-avr64da28)                                     | No      | AVR64DA28  | 24MHz       | 64KB    | 8KB   |
| [AVR64DA32](../boards/atmelmegaavr/AVR64DA32.md#board-atmelmegaavr-avr64da32)                                     | No      | AVR64DA32  | 24MHz       | 64KB    | 8KB   |
| [AVR64DA48](../boards/atmelmegaavr/AVR64DA48.md#board-atmelmegaavr-avr64da48)                                     | No      | AVR64DA48  | 24MHz       | 64KB    | 8KB   |
| [AVR64DA64](../boards/atmelmegaavr/AVR64DA64.md#board-atmelmegaavr-avr64da64)                                     | No      | AVR64DA64  | 24MHz       | 64KB    | 8KB   |
| [AVR64DB28](../boards/atmelmegaavr/AVR64DB28.md#board-atmelmegaavr-avr64db28)                                     | No      | AVR64DB28  | 24MHz       | 64KB    | 8KB   |
| [AVR64DB32](../boards/atmelmegaavr/AVR64DB32.md#board-atmelmegaavr-avr64db32)                                     | No      | AVR64DB32  | 24MHz       | 64KB    | 8KB   |
| [AVR64DB48](../boards/atmelmegaavr/AVR64DB48.md#board-atmelmegaavr-avr64db48)                                     | No      | AVR64DB48  | 24MHz       | 64KB    | 8KB   |
| [AVR64DB64](../boards/atmelmegaavr/AVR64DB64.md#board-atmelmegaavr-avr64db64)                                     | No      | AVR64DB64  | 24MHz       | 64KB    | 8KB   |
| [AVR64DD14](../boards/atmelmegaavr/AVR64DD14.md#board-atmelmegaavr-avr64dd14)                                     | No      | AVR64DD14  | 24MHz       | 64KB    | 8KB   |
| [AVR64DD20](../boards/atmelmegaavr/AVR64DD20.md#board-atmelmegaavr-avr64dd20)                                     | No      | AVR64DD20  | 24MHz       | 64KB    | 8KB   |
| [AVR64DD28](../boards/atmelmegaavr/AVR64DD28.md#board-atmelmegaavr-avr64dd28)                                     | No      | AVR64DD28  | 24MHz       | 64KB    | 8KB   |
| [AVR64DD32](../boards/atmelmegaavr/AVR64DD32.md#board-atmelmegaavr-avr64dd32)                                     | No      | AVR64DD32  | 24MHz       | 64KB    | 8KB   |
| [Curiosity Nano ATmega4809](../boards/atmelmegaavr/curiosity_nano_4809.md#board-atmelmegaavr-curiosity-nano-4809) | No      | ATMEGA4809 | 16MHz       | 48KB    | 6KB   |
| [Curiosity Nano AVR128DA48](../boards/atmelmegaavr/curiosity_nano_da.md#board-atmelmegaavr-curiosity-nano-da)     | No      | AVR128DA48 | 24MHz       | 128KB   | 16KB  |
| [Curiosity Nano AVR128DB48](../boards/atmelmegaavr/curiosity_nano_db.md#board-atmelmegaavr-curiosity-nano-db)     | No      | AVR128DB48 | 24MHz       | 128KB   | 16KB  |
| [Xplained Pro ATmega4809](../boards/atmelmegaavr/xplained_pro_4809.md#board-atmelmegaavr-xplained-pro-4809)       | No      | ATMEGA4809 | 16MHz       | 48KB    | 6KB   |
