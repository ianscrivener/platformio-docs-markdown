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

<a id="platform-atmelavr"></a>

# Atmel AVR

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/atmelavr](https://registry.platformio.org/platforms/platformio/atmelavr)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/atmelavr`

Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming

For more detailed information please visit [vendor site](http://www.atmel.com/products/microcontrollers/avr/default.aspx?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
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

## Configuration

> * [Upload using Programmer](#upload-using-programmer)
> * [Upload EEPROM data](#upload-eeprom-data)
> * [Erase chip before programming](#erase-chip-before-programming)
> * [Fuses programming](#fuses-programming)
>   * [Custom fuses](#custom-fuses)
>   * [MiniCore, MegaCore, MightyCore, MajorCore and MicroCore](#minicore-megacore-mightycore-majorcore-and-microcore)
>   * [Overriding default fuses command](#overriding-default-fuses-command)
> * [Bootloader programming](#bootloader-programming)
>   * [Custom bootloader](#custom-bootloader)
>   * [Overriding default bootloader command](#overriding-default-bootloader-command)

<a id="atmelavr-upload-via-programmer"></a>

### Upload using Programmer

In the case of external programmers, it’s easy to brick a board simply by specifying
incorrect upload flags. It’s highly recommended to use the
[upload_command](../projectconf/sections/env/options/upload/upload_command.md#projectconf-upload-command) option that gives the full control over flags used
for uploading.

#### NOTE
The list of supported programmers available in avrdude is accessible via
the `avrdude -c ?` command

Configuration for the programmers:

* AVRISP
  ```ini
  [env:program_via_AVRISP]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_port = SERIAL_PORT_HERE
  upload_speed = 19200
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -P
      $UPLOAD_PORT
      -b
      $UPLOAD_SPEED
      -c
      stk500v1
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* AVRISP mkII
  ```ini
  [env:program_via_AVRISP_mkII]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_port = usb
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -P
      $UPLOAD_PORT
      -c
      stk500v2
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* USBtinyISP
  ```ini
  [env:myenv]
  platform = atmelavr
  framework = arduino
  upload_protocol = usbtiny

  [env:program_via_USBtinyISP]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -c
      usbtiny
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* DiamexISP
  ```ini
  [env:program_via_DiamexISP]
  platform = atmelavr
  framework = arduino
  upload_protocol = avrispv2
  upload_port = SERIAL_PORT_HERE
  upload_speed = 19200
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -P
      $UPLOAD_PORT
      -b
      $UPLOAD_SPEED
      -c
      stk500v2
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* Arduino as ISP
  ```ini
  [env:program_via_ArduinoISP]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_port = SERIAL_PORT_HERE
  upload_speed = 19200
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -P
      $UPLOAD_PORT
      -b
      $UPLOAD_SPEED
      -c
      stk500v1
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* USBasp
  ```ini
  [env:program_via_USBasp]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_port = usb
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -P
      $UPLOAD_PORT
      -c
      usbasp
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* Parallel Programmer
  ```ini
  [env:program_via_PP]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -c
      dapa
      -F
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```
* Bus Pirate as ISP
  ```ini
  [env:program_via_BP]
  platform = atmelavr
  framework = arduino
  upload_protocol = custom
  upload_port = SERIAL_PORT_HERE
  upload_speed = 115200
  upload_flags =
      -C
      ; use "tool-avrdude-megaavr" for the atmelmegaavr platform
      ${platformio.packages_dir}/tool-avrdude/avrdude.conf
      -p
      $BOARD_MCU
      -P
      $UPLOAD_PORT
      -b
      $UPLOAD_SPEED
      -c
      buspirate
  upload_command = avrdude $UPLOAD_FLAGS -U flash:w:$SOURCE:i
  ```

### Upload EEPROM data

To upload EEPROM data (from EEMEM directive) you need to use `uploadeep`
target instead `upload` for [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command.
For example, `pio run -t uploadeep`.

### Erase chip before programming

In some cases erasing chip memory is a mandatory procedure before uploading bootloader
or setting fuses. AVRDUDE provides a special flag `-e` that causes a chip erase to be
executed. This will reset the contents of the flash ROM and EEPROM to the value `0xff`,
and clear all lock bits. The easiest way to use it is to add this flag via the
[upload_flags](../projectconf/sections/env/options/upload/upload_flags.md#projectconf-upload-flags) option:

```ini
[env:uno]
platform = atmelavr
framework = arduino
board = uno
upload_flags =
  -e
```

### Fuses programming

PlatformIO has a built-in target called `fuses` for setting fuse bits. The default fuse
bits are predefined in the board manifest file in the `fuses` section. For example,
[fuses section for Arduino Uno board](https://github.com/platformio/platform-atmelavr/blob/develop/boards/uno.json).
To set fuse bits you need to use target `fuses` with [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command.

#### Custom fuses

Custom fuse values and upload flags (based on upload protocol) should be specified in
[“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf). The `lfuse` and `hfuse` bits are mandatory, `efuse` is optional
and not supported by all targets. An example of setting custom fuses for `uno` board:

```ini
[env:custom_fuses]
platform = atmelavr
framework = arduino
board = uno
upload_protocol = stk500v1
upload_speed = 19200
board_fuses.lfuse = 0xAA
board_fuses.hfuse = 0xBB
board_fuses.efuse = 0xCC
upload_flags =
    -PCOM15
    -b$UPLOAD_SPEED
    -e
```

#### MiniCore, MegaCore, MightyCore, MajorCore and MicroCore

`MiniCore`, `MegaCore`, `MightyCore`, `MajorCore` and `MicroCore` support
dynamic fuses generation. Generated values are based on the following parameters:

> | Parameter                   | Description                                                                                                                                                                                               | Default value   |
> |-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
> | `board_build.f_cpu`         | Specifies the clock frequencies in Hz. Used to determine what oscillator option<br/>to choose. A capital L has to be added to the end of the frequency number.                                            | `16000000L`     |
> | `board_hardware.oscillator` | Specifies which oscillator is used `internal` or `external`. Internal<br/>oscillator only works with `f_cpu` values `8000000L` and `1000000L`                                                             | `external`      |
> | `board_hardware.uart`       | Specifies the hardware UART port used for serial upload. can be `uart0`,<br/>`uart1`, `uart2` or `uart3` depending on the target. Use `no_bootloader` if you’re not using a bootloader for serial upload. | `uart0`         |
> | `board_hardware.bod`        | Specifies the hardware brown-out detection. Use `disabled` to disable<br/>brown-out detection.                                                                                                            | `2.7v`          |
> | `board_hardware.eesave`     | Specifies if the EEPROM memory should be retained when uploading using a<br/>programmer. Use `no` to disable                                                                                              | `yes`           |
> | `board_hardware.ckout`      | Enables system clock output on targets that have this feature. The system clock<br/>will be output on a dedicated output pin. See the target datasheet for more information. Use `Yes` to enable          | `no`            |
> | `board_hardware.jtagen`     | Enables the JTAG programming and debugging interface for targets that supports<br/>JTAG. Use `Yes` to enable                                                                                              | `no`            |
> | `board_hardware.cfd`        | Enables clock failure detection. Note that this feature is only available on<br/>ATmega324PB and ATmega328PB. Use `Yes` to enable CFD                                                                     | `no`            |

Valid BOD values:

> | ATmega8, ATmega8515, ATmega8535/16/32, ATmega64/128   | AT90CAN32/64/128   | Other targets   |
> |-------------------------------------------------------|--------------------|-----------------|
> | 4.0v                                                  | 4.1v               | 4.3v            |
> | 2.7v                                                  | 4.0v               | 2.7v            |
> | disabled                                              | 3.9v               | 1.8v            |
> |                                                       | 3.8v               | disabled        |
> |                                                       | 2.7v               |                 |
> |                                                       | 2.6v               |                 |
> |                                                       | 2.5v               |                 |
> |                                                       | disabled           |                 |

Hardware configuration example:

```ini
[env:custom_fuses]
platform = atmelavr
framework = arduino
board = ATmega32

board_build.f_cpu = 1000000L
board_hardware.uart = uart0
board_hardware.oscillator = internal
board_hardware.bod = 2.7v
board_hardware.eesave = no

upload_protocol = usbasp
upload_flags =
  -Pusb
```

<a id="atmelavr-overriding-fuses-command"></a>

#### Overriding default fuses command

PlatformIO splits the command for programming fuses in the following overridable parts:

> | Variable             | Description                                                         | Examples                                                       |
> |----------------------|---------------------------------------------------------------------|----------------------------------------------------------------|
> | `FUSESUPLOADER`      | The tool used for setting fuses                                     | By default `avrdude` is used                                   |
> | `FUSESUPLOADERFLAGS` | General command-line options that control uploader’s behavior       | `-D`, `-V`, `-P COM1`, `-C atmelice_isp`, `-b 115200`          |
> | `FUSESFLAGS`         | A list of flags specific to fuses settings                          | `-Ulock:w:0x2F:m`, `-Uefuse:w:0xCB:m`, `-Ulfuse:w:0xFF:m`      |
> | `SETFUSESCMD`        | Variable that holds the final command compiled from variables above | `$FUSESUPLOADER $FUSESUPLOADERFLAGS $UPLOAD_FLAGS $FUSESFLAGS` |

If for any reason default parameters are not suitable for your project, you can override
the entire upload command or any particular part of that command using
[an extra script](https://docs.platformio.org/en/latest/projectconf/advanced_scripting.html#before-pre-and-after-post-actions),
for example, you can override only fuses values:

```python
Import("env")

env.Replace(
    FUSESFLAGS=[
        "-Uhfuse:w:0xAA:m",
        "-Uefuse:w:0xBB:m",
        "-Ulfuse:w:0xCC:m",
        "-Ulock:w:0xDD:m"
    ]
)
```

Or override a specific uploader flag:

```python
Import("env")

env.Append(
    FUSESUPLOADERFLAGS=[
        "-V",
        "-D"
    ]
)
```

It’s also possible to completely override the entire upload command:

```python
Import("env")

env.Replace(
    FUSESUPLOADERFLAGS=[
        # use "tool-avrdude-megaavr" for the atmelmegaavr platform
        "-C", "$PROJECT_PACKAGES_DIR/tool-avrdude/avrdude.conf",
        "-p", "$BOARD_MCU",
        "-c", "atmelice_isp",
        "-e", "-v"
    ],
    SETFUSESCMD="avrdude $FUSESUPLOADERFLAGS -Ulock:w:0x0F:m",
)
```

### Bootloader programming

PlatformIO has a built-in target called `bootloader` for flashing bootloaders. The
default bootloader image and corresponding fuse bits are predefined in the board manifest
file in the `bootloader` section, for example, [Arduino Uno](https://github.com/platformio/platform-atmelavr/blob/develop/boards/uno.json).
To upload a bootloader image you need to use target `bootloader` with
[`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command.

#### Custom bootloader

Custom bootloader and accompanying fuses should be specified in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).
If `lock_bits` and `unlock_bits` are not set then the default values `0x0F` and
`0x3F` are used accordingly. An example of setting custom bootloader for `uno`
board:

```ini
[env:uno]
platform = atmelavr
framework = arduino
board = uno

board_bootloader.file = /path/to/custom/bootloader.hex
board_bootloader.lfuse = 0xFF
board_bootloader.hfuse = 0xDE
board_bootloader.efuse = 0xFD
board_bootloader.lock_bits = 0x0F
board_bootloader.unlock_bits = 0x3F
```

`MiniCore`, `MegaCore`, `MightyCore` and `MajorCore` have a wide variety of
precompiled bootloaders. Bootloader binaries are dynamically selected according to the
hardware parameters `f_cpu`, `oscillator`, `uart` and `upload_speed`. For a
complete table with all available baud rates, see the [Optiboot flash repo](https://github.com/MCUdude/optiboot_flash).
Here is a table with recommended baud rates for different clock frequencies:

> | Frequency   | Oscillator type   | Recommended upload speed   |
> |-------------|-------------------|----------------------------|
> | `20000000L` | external          | `115200`                   |
> | `18432000L` | external          | `115200`                   |
> | `16000000L` | external          | `115200`                   |
> | `14745600L` | external          | `115200`                   |
> | `12000000L` | external          | `57600`                    |
> | `11059200L` | external          | `115200`                   |
> | `8000000L`  | external/internal | `57600/38400`              |
> | `7372800L`  | external          | `115200`                   |
> | `4000000L`  | external          | `9600`                     |
> | `3686400L`  | external          | `115200`                   |
> | `2000000L`  | external          | `9600`                     |
> | `1843200L`  | external          | `115200`                   |
> | `1000000L`  | external/internal | `9600`                     |

<a id="atmelavr-overriding-bootloader-command"></a>

#### Overriding default bootloader command

PlatformIO splits the command for programming bootloader in the following overridable
parts:

> | Variable            | Description                                                         | Examples                                                    |
> |---------------------|---------------------------------------------------------------------|-------------------------------------------------------------|
> | `BOOTUPLOADER`      | The tool used for programming bootloader image                      | By default `avrdude` is used                                |
> | `BOOTUPLOADERFLAGS` | General command-line options that control uploader’s behavior       | `-D`, `-V`, `-P COM1`, `-C atmelice_isp`, `-b 115200`       |
> | `BOOTFLAGS`         | A list of flags specific to bootloader settings                     | `-Uflash:w:/path/to/bootlader_image:i`, `-Ulock:w:0x2F:m`   |
> | `UPLOADBOOTCMD`     | Variable that holds the final command compiled from variables above | `$BOOTUPLOADER $BOOTUPLOADERFLAGS $UPLOAD_FLAGS $BOOTFLAGS` |

If for any reason default parameters are not suitable for your project, you can override
the entire upload command or any particular part of that command using
[an extra script](https://docs.platformio.org/en/latest/projectconf/advanced_scripting.html#before-pre-and-after-post-actions),
for example, you can override only fuses values:

```python
Import("env")

bootloader_path = "/path/to/custom/bootloader.hex"

env.Replace(
    BOOTFLAGS=[
        "-Uflash:w:%s:i" % bootloader_path,
        "-Ulock:w:0xFF:m"
    ]
)
```

Or override a specific uploader flag:

```python
Import("env")

env.Append(
    BOOTUPLOADERFLAGS=[
        "-e", "-p", "/dev/cu.usbserial-1414302"
    ]
)
```

It’s also possible to completely override the entire upload command:

```python
Import("env")

env.Replace(
    BOOTUPLOADERFLAGS=[
        # use "tool-avrdude-megaavr" for the atmelmegaavr platform
        "-C", "$PROJECT_PACKAGES_DIR/tool-avrdude/avrdude.conf",
        "-p", "$BOARD_MCU",
        "-c", "atmelice_isp"
    ],
    UPLOADBOOTCMD="avrdude $BOOTUPLOADERFLAGS -Ulock:w:0x0F:m",
)
```

## Examples

Examples are listed from [Atmel AVR development platform repository](https://github.com/platformio/platform-atmelavr/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [arduino-blink](https://github.com/platformio/platform-atmelavr/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [assembly-blink](https://github.com/platformio/platform-atmelavr/tree/master/examples/assembly-blink?utm_source=platformio.org&utm_medium=docs)
* [native-blink](https://github.com/platformio/platform-atmelavr/tree/master/examples/native-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-own-src_dir](https://github.com/platformio/platform-atmelavr/tree/master/examples/arduino-own-src_dir?utm_source=platformio.org&utm_medium=docs)
* [engduino-magnetometer](https://github.com/platformio/platform-atmelavr/tree/master/examples/engduino-magnetometer?utm_source=platformio.org&utm_medium=docs)
* [digitstump-mouse](https://github.com/platformio/platform-atmelavr/tree/master/examples/digitstump-mouse?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-atmelavr/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)
* [arduino-external-libs](https://github.com/platformio/platform-atmelavr/tree/master/examples/arduino-external-libs?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [External Debug Tools](#external-debug-tools)

### Tools & Debug Probes

Supported debugging tools are listed in “Debug” column. For more detailed
information, please scroll table by horizontal.
You can switch between debugging [Tools & Debug Probes](../plus/debugging.md#debugging-tools) using
[debug_tool](../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further instructions.

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                             | MCU           | Frequency   | Flash    | RAM    |
|----------------------------------------------------------------------------------------------------------------------------------|---------------|-------------|----------|--------|
| [ATmega128/A](../boards/atmelavr/ATmega128.md#board-atmelavr-atmega128)                                                          | ATMEGA128     | 16MHz       | 128KB    | 4KB    |
| [ATmega1280](../boards/atmelavr/ATmega1280.md#board-atmelavr-atmega1280)                                                         | ATMEGA1280    | 16MHz       | 128KB    | 8KB    |
| [ATmega1281](../boards/atmelavr/ATmega1281.md#board-atmelavr-atmega1281)                                                         | ATMEGA1281    | 16MHz       | 128KB    | 8KB    |
| [ATmega1284](../boards/atmelavr/ATmega1284.md#board-atmelavr-atmega1284)                                                         | ATMEGA1284    | 16MHz       | 128KB    | 16KB   |
| [ATmega1284P](../boards/atmelavr/ATmega1284P.md#board-atmelavr-atmega1284p)                                                      | ATMEGA1284P   | 16MHz       | 128KB    | 16KB   |
| [ATmega16](../boards/atmelavr/ATmega16.md#board-atmelavr-atmega16)                                                               | ATMEGA16      | 16MHz       | 16KB     | 1KB    |
| [ATmega164P/PA](../boards/atmelavr/ATmega164P.md#board-atmelavr-atmega164p)                                                      | ATMEGA164P    | 16MHz       | 16KB     | 1KB    |
| [ATmega168/A](../boards/atmelavr/ATmega168.md#board-atmelavr-atmega168)                                                          | ATMEGA168     | 16MHz       | 16KB     | 1KB    |
| [ATmega168P/PA](../boards/atmelavr/ATmega168P.md#board-atmelavr-atmega168p)                                                      | ATMEGA168P    | 16MHz       | 16KB     | 1KB    |
| [ATmega2560](../boards/atmelavr/ATmega2560.md#board-atmelavr-atmega2560)                                                         | ATMEGA2560    | 16MHz       | 256KB    | 8KB    |
| [ATmega324A](../boards/atmelavr/ATmega324A.md#board-atmelavr-atmega324a)                                                         | ATMEGA324A    | 16MHz       | 32KB     | 2KB    |
| [ATmega324P](../boards/atmelavr/ATmega324P.md#board-atmelavr-atmega324p)                                                         | ATMEGA324P    | 16MHz       | 32KB     | 2KB    |
| [ATmega324PA](../boards/atmelavr/ATmega324PA.md#board-atmelavr-atmega324pa)                                                      | ATMEGA324PA   | 16MHz       | 32KB     | 2KB    |
| [ATmega328](../boards/atmelavr/ATmega328.md#board-atmelavr-atmega328)                                                            | ATMEGA328     | 16MHz       | 32KB     | 2KB    |
| [ATmega328P/PA](../boards/atmelavr/ATmega328P.md#board-atmelavr-atmega328p)                                                      | ATMEGA328P    | 16MHz       | 32KB     | 2KB    |
| [ATmega48/A](../boards/atmelavr/ATmega48.md#board-atmelavr-atmega48)                                                             | ATMEGA48      | 16MHz       | 4KB      | 512B   |
| [ATmega48P/PA](../boards/atmelavr/ATmega48P.md#board-atmelavr-atmega48p)                                                         | ATMEGA48P     | 16MHz       | 4KB      | 512B   |
| [ATmega644P/PA](../boards/atmelavr/ATmega644P.md#board-atmelavr-atmega644p)                                                      | ATMEGA644P    | 16MHz       | 64KB     | 4KB    |
| [ATmega8/A](../boards/atmelavr/ATmega8.md#board-atmelavr-atmega8)                                                                | ATMEGA8       | 16MHz       | 8KB      | 1KB    |
| [ATmega88/A](../boards/atmelavr/ATmega88.md#board-atmelavr-atmega88)                                                             | ATMEGA88      | 16MHz       | 8KB      | 1KB    |
| [ATmega88P/PA](../boards/atmelavr/ATmega88P.md#board-atmelavr-atmega88p)                                                         | ATMEGA88P     | 16MHz       | 8KB      | 1KB    |
| [ATtiny13](../boards/atmelavr/attiny13.md#board-atmelavr-attiny13)                                                               | ATTINY13      | 9MHz        | 1KB      | 64B    |
| [ATtiny13A](../boards/atmelavr/attiny13a.md#board-atmelavr-attiny13a)                                                            | ATTINY13A     | 9MHz        | 1KB      | 64B    |
| [Adafruit Bluefruit Micro](../boards/atmelavr/bluefruitmicro.md#board-atmelavr-bluefruitmicro)                                   | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Adafruit Circuit Playground Classic](../boards/atmelavr/circuitplay_classic.md#board-atmelavr-circuitplay-classic)              | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Adafruit Feather 328P](../boards/atmelavr/feather328p.md#board-atmelavr-feather328p)                                            | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [Adafruit Feather 32u4](../boards/atmelavr/feather32u4.md#board-atmelavr-feather32u4)                                            | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Adafruit Flora](../boards/atmelavr/flora8.md#board-atmelavr-flora8)                                                             | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Adafruit Gemma](../boards/atmelavr/gemma.md#board-atmelavr-gemma)                                                               | ATTINY85      | 8MHz        | 8KB      | 512B   |
| [Adafruit ItsyBitsy 3V/8MHz](../boards/atmelavr/itsybitsy32u4_3V.md#board-atmelavr-itsybitsy32u4-3v)                             | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Adafruit ItsyBitsy 5V/16MHz](../boards/atmelavr/itsybitsy32u4_5V.md#board-atmelavr-itsybitsy32u4-5v)                            | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Adafruit Metro](../boards/atmelavr/metro.md#board-atmelavr-metro)                                                               | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Adafruit Pro Trinket 3V/12MHz (FTDI)](../boards/atmelavr/protrinket3ftdi.md#board-atmelavr-protrinket3ftdi)                     | ATMEGA328P    | 12MHz       | 28KB     | 2KB    |
| [Adafruit Pro Trinket 3V/12MHz (USB)](../boards/atmelavr/protrinket3.md#board-atmelavr-protrinket3)                              | ATMEGA328P    | 12MHz       | 28KB     | 2KB    |
| [Adafruit Pro Trinket 5V/16MHz (FTDI)](../boards/atmelavr/protrinket5ftdi.md#board-atmelavr-protrinket5ftdi)                     | ATMEGA328P    | 16MHz       | 28KB     | 2KB    |
| [Adafruit Pro Trinket 5V/16MHz (USB)](../boards/atmelavr/protrinket5.md#board-atmelavr-protrinket5)                              | ATMEGA328P    | 16MHz       | 28KB     | 2KB    |
| [Adafruit Trinket 3V/8MHz](../boards/atmelavr/trinket3.md#board-atmelavr-trinket3)                                               | ATTINY85      | 8MHz        | 8KB      | 512B   |
| [Adafruit Trinket 5V/16MHz](../boards/atmelavr/trinket5.md#board-atmelavr-trinket5)                                              | ATTINY85      | 16MHz       | 8KB      | 512B   |
| [Alorium Hinj](../boards/atmelavr/alorium_hinj.md#board-atmelavr-alorium-hinj)                                                   | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Alorium Sno](../boards/atmelavr/alorium_sno.md#board-atmelavr-alorium-sno)                                                      | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Alorium XLR8](../boards/atmelavr/alorium_xlr8.md#board-atmelavr-alorium-xlr8)                                                   | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Anarduino MiniWireless](../boards/atmelavr/miniwireless.md#board-atmelavr-miniwireless)                                         | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Arduboy](../boards/atmelavr/arduboy.md#board-atmelavr-arduboy)                                                                  | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduboy DevKit](../boards/atmelavr/arduboy_devkit.md#board-atmelavr-arduboy-devkit)                                             | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino BT ATmega168](../boards/atmelavr/btatmega168.md#board-atmelavr-btatmega168)                                             | ATMEGA168     | 16MHz       | 14KB     | 1KB    |
| [Arduino BT ATmega328](../boards/atmelavr/btatmega328.md#board-atmelavr-btatmega328)                                             | ATMEGA328P    | 16MHz       | 28KB     | 2KB    |
| [Arduino Duemilanove or Diecimila ATmega168](../boards/atmelavr/diecimilaatmega168.md#board-atmelavr-diecimilaatmega168)         | ATMEGA168     | 16MHz       | 14KB     | 1KB    |
| [Arduino Duemilanove or Diecimila ATmega328](../boards/atmelavr/diecimilaatmega328.md#board-atmelavr-diecimilaatmega328)         | ATMEGA328P    | 16MHz       | 30KB     | 2KB    |
| [Arduino Esplora](../boards/atmelavr/esplora.md#board-atmelavr-esplora)                                                          | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Ethernet](../boards/atmelavr/ethernet.md#board-atmelavr-ethernet)                                                       | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Arduino Fio](../boards/atmelavr/fio.md#board-atmelavr-fio)                                                                      | ATMEGA328P    | 8MHz        | 30KB     | 2KB    |
| [Arduino Industrial 101](../boards/atmelavr/chiwawa.md#board-atmelavr-chiwawa)                                                   | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Leonardo](../boards/atmelavr/leonardo.md#board-atmelavr-leonardo)                                                       | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Leonardo ETH](../boards/atmelavr/leonardoeth.md#board-atmelavr-leonardoeth)                                             | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino LilyPad ATmega168](../boards/atmelavr/lilypadatmega168.md#board-atmelavr-lilypadatmega168)                              | ATMEGA168     | 8MHz        | 14KB     | 1KB    |
| [Arduino LilyPad ATmega328](../boards/atmelavr/lilypadatmega328.md#board-atmelavr-lilypadatmega328)                              | ATMEGA328P    | 8MHz        | 30KB     | 2KB    |
| [Arduino LilyPad USB](../boards/atmelavr/LilyPadUSB.md#board-atmelavr-lilypadusb)                                                | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Arduino Mega ADK](../boards/atmelavr/megaADK.md#board-atmelavr-megaadk)                                                         | ATMEGA2560    | 16MHz       | 248KB    | 8KB    |
| [Arduino Mega or Mega 2560 ATmega1280](../boards/atmelavr/megaatmega1280.md#board-atmelavr-megaatmega1280)                       | ATMEGA1280    | 16MHz       | 124KB    | 8KB    |
| [Arduino Mega or Mega 2560 ATmega2560 (Mega 2560)](../boards/atmelavr/megaatmega2560.md#board-atmelavr-megaatmega2560)           | ATMEGA2560    | 16MHz       | 248KB    | 8KB    |
| [Arduino Micro](../boards/atmelavr/micro.md#board-atmelavr-micro)                                                                | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Mini ATmega168](../boards/atmelavr/miniatmega168.md#board-atmelavr-miniatmega168)                                       | ATMEGA168     | 16MHz       | 14KB     | 1KB    |
| [Arduino Mini ATmega328](../boards/atmelavr/miniatmega328.md#board-atmelavr-miniatmega328)                                       | ATMEGA328P    | 16MHz       | 28KB     | 2KB    |
| [Arduino NG or older ATmega168](../boards/atmelavr/atmegangatmega168.md#board-atmelavr-atmegangatmega168)                        | ATMEGA168     | 16MHz       | 14KB     | 1KB    |
| [Arduino NG or older ATmega8](../boards/atmelavr/atmegangatmega8.md#board-atmelavr-atmegangatmega8)                              | ATMEGA8       | 16MHz       | 7KB      | 1KB    |
| [Arduino Nano ATmega168](../boards/atmelavr/nanoatmega168.md#board-atmelavr-nanoatmega168)                                       | ATMEGA168     | 16MHz       | 14KB     | 1KB    |
| [Arduino Nano ATmega328](../boards/atmelavr/nanoatmega328.md#board-atmelavr-nanoatmega328)                                       | ATMEGA328P    | 16MHz       | 30KB     | 2KB    |
| [Arduino Nano ATmega328 (New Bootloader)](../boards/atmelavr/nanoatmega328new.md#board-atmelavr-nanoatmega328new)                | ATMEGA328P    | 16MHz       | 30KB     | 2KB    |
| [Arduino Pro or Pro Mini ATmega168 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega168.md#board-atmelavr-pro8mhzatmega168)        | ATMEGA168     | 8MHz        | 14KB     | 1KB    |
| [Arduino Pro or Pro Mini ATmega168 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega168.md#board-atmelavr-pro16mhzatmega168)       | ATMEGA168     | 16MHz       | 14KB     | 1KB    |
| [Arduino Pro or Pro Mini ATmega328 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega328.md#board-atmelavr-pro8mhzatmega328)        | ATMEGA328P    | 8MHz        | 30KB     | 2KB    |
| [Arduino Pro or Pro Mini ATmega328 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega328.md#board-atmelavr-pro16mhzatmega328)       | ATMEGA328P    | 16MHz       | 30KB     | 2KB    |
| [Arduino Robot Control](../boards/atmelavr/robotControl.md#board-atmelavr-robotcontrol)                                          | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Robot Motor](../boards/atmelavr/robotMotor.md#board-atmelavr-robotmotor)                                                | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Uno](../boards/atmelavr/uno.md#board-atmelavr-uno)                                                                      | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Arduino Uno Mini](../boards/atmelavr/uno_mini.md#board-atmelavr-uno-mini)                                                       | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Arduino Yun](../boards/atmelavr/yun.md#board-atmelavr-yun)                                                                      | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Arduino Yun Mini](../boards/atmelavr/yunmini.md#board-atmelavr-yunmini)                                                         | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [BQ ZUM BT-328](../boards/atmelavr/zumbt328.md#board-atmelavr-zumbt328)                                                          | ATMEGA328P    | 16MHz       | 28KB     | 2KB    |
| [BitWizard Raspduino](../boards/atmelavr/raspduino.md#board-atmelavr-raspduino)                                                  | ATMEGA328P    | 16MHz       | 30KB     | 2KB    |
| [Controllino Maxi](../boards/atmelavr/controllino_maxi.md#board-atmelavr-controllino-maxi)                                       | ATMEGA2560    | 16MHz       | 248KB    | 8KB    |
| [Controllino Maxi Automation](../boards/atmelavr/controllino_maxi_automation.md#board-atmelavr-controllino-maxi-automation)      | ATMEGA2560    | 16MHz       | 248KB    | 8KB    |
| [Controllino Mega](../boards/atmelavr/controllino_mega.md#board-atmelavr-controllino-mega)                                       | ATMEGA2560    | 16MHz       | 248KB    | 8KB    |
| [Controllino Mini](../boards/atmelavr/controllino_mini.md#board-atmelavr-controllino-mini)                                       | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Digispark USB](../boards/atmelavr/digispark-tiny.md#board-atmelavr-digispark-tiny)                                              | ATTINY85      | 16MHz       | 5.87KB   | 512B   |
| [Engduino 3](../boards/atmelavr/engduinov3.md#board-atmelavr-engduinov3)                                                         | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [EnviroDIY Mayfly](../boards/atmelavr/mayfly.md#board-atmelavr-mayfly)                                                           | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [FYSETC F6 V1.3](../boards/atmelavr/fysetc_f6_13.md#board-atmelavr-fysetc-f6-13)                                                 | ATMEGA2560    | 16MHz       | 252KB    | 8KB    |
| [Generic ATtiny2313](../boards/atmelavr/attiny2313.md#board-atmelavr-attiny2313)                                                 | ATTINY2313    | 8MHz        | 2KB      | 128B   |
| [Generic ATtiny24](../boards/atmelavr/attiny24.md#board-atmelavr-attiny24)                                                       | ATTINY24      | 8MHz        | 2KB      | 128B   |
| [Generic ATtiny25](../boards/atmelavr/attiny25.md#board-atmelavr-attiny25)                                                       | ATTINY25      | 8MHz        | 2KB      | 128B   |
| [Generic ATtiny4313](../boards/atmelavr/attiny4313.md#board-atmelavr-attiny4313)                                                 | ATTINY4313    | 8MHz        | 4KB      | 256B   |
| [Generic ATtiny44](../boards/atmelavr/attiny44.md#board-atmelavr-attiny44)                                                       | ATTINY44      | 8MHz        | 4KB      | 256B   |
| [Generic ATtiny45](../boards/atmelavr/attiny45.md#board-atmelavr-attiny45)                                                       | ATTINY45      | 8MHz        | 4KB      | 256B   |
| [Generic ATtiny84](../boards/atmelavr/attiny84.md#board-atmelavr-attiny84)                                                       | ATTINY84      | 8MHz        | 8KB      | 512B   |
| [Generic ATtiny85](../boards/atmelavr/attiny85.md#board-atmelavr-attiny85)                                                       | ATTINY85      | 8MHz        | 8KB      | 512B   |
| [LightBlue Bean](../boards/atmelavr/lightblue-bean.md#board-atmelavr-lightblue-bean)                                             | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [LightBlue Bean+](../boards/atmelavr/lightblue-beanplus.md#board-atmelavr-lightblue-beanplus)                                    | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [LightUp](../boards/atmelavr/lightup.md#board-atmelavr-lightup)                                                                  | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [Linino One](../boards/atmelavr/one.md#board-atmelavr-one)                                                                       | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [LinkIt Smart 7688 Duo](../boards/atmelavr/smart7688.md#board-atmelavr-smart7688)                                                | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [LoRa32u4II (868-915MHz)](../boards/atmelavr/lora32u4II.md#board-atmelavr-lora32u4ii)                                            | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [LowPowerLab MightyHat](../boards/atmelavr/mightyhat.md#board-atmelavr-mightyhat)                                                | ATMEGA328P    | 16MHz       | 31KB     | 2KB    |
| [LowPowerLab Moteino](../boards/atmelavr/moteino.md#board-atmelavr-moteino)                                                      | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [LowPowerLab Moteino (8Mhz)](../boards/atmelavr/moteino8mhz.md#board-atmelavr-moteino8mhz)                                       | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [LowPowerLab MoteinoMEGA](../boards/atmelavr/moteinomega.md#board-atmelavr-moteinomega)                                          | ATMEGA1284P   | 16MHz       | 127KB    | 16KB   |
| [Microduino Core (Atmega168PA@16M,5V)](../boards/atmelavr/168pa16m.md#board-atmelavr-168pa16m)                                   | ATMEGA168P    | 16MHz       | 15.50KB  | 1KB    |
| [Microduino Core (Atmega168PA@8M,3.3V)](../boards/atmelavr/168pa8m.md#board-atmelavr-168pa8m)                                    | ATMEGA168P    | 8MHz        | 15.50KB  | 1KB    |
| [Microduino Core (Atmega328P@16M,5V)](../boards/atmelavr/328p16m.md#board-atmelavr-328p16m)                                      | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [Microduino Core (Atmega328P@8M,3.3V)](../boards/atmelavr/328p8m.md#board-atmelavr-328p8m)                                       | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [Microduino Core USB (ATmega32U4@16M,5V)](../boards/atmelavr/32u416m.md#board-atmelavr-32u416m)                                  | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Microduino Core+ (ATmega1284P@16M,5V)](../boards/atmelavr/1284p16m.md#board-atmelavr-1284p16m)                                  | ATMEGA1284P   | 16MHz       | 127KB    | 16KB   |
| [Microduino Core+ (ATmega1284P@8M,3.3V)](../boards/atmelavr/1284p8m.md#board-atmelavr-1284p8m)                                   | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [Microduino Core+ (Atmega644PA@16M,5V)](../boards/atmelavr/644pa16m.md#board-atmelavr-644pa16m)                                  | ATMEGA644P    | 16MHz       | 63KB     | 4KB    |
| [Microduino Core+ (Atmega644PA@8M,3.3V)](../boards/atmelavr/644pa8m.md#board-atmelavr-644pa8m)                                   | ATMEGA644P    | 8MHz        | 63KB     | 4KB    |
| [OpenEnergyMonitor emonPi](../boards/atmelavr/emonpi.md#board-atmelavr-emonpi)                                                   | ATMEGA328P    | 16MHz       | 30KB     | 2KB    |
| [Original Prusa i3 MK3 Multi Material 2.0 Upgrade](../boards/atmelavr/prusa_mm_control.md#board-atmelavr-prusa-mm-control)       | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [PanStamp AVR](../boards/atmelavr/panStampAVR.md#board-atmelavr-panstampavr)                                                     | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [Pololu A-Star 32U4](../boards/atmelavr/a-star32U4.md#board-atmelavr-a-star32u4)                                                 | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [Prusa RAMBo](../boards/atmelavr/prusa_rambo.md#board-atmelavr-prusa-rambo)                                                      | ATMEGA2560    | 16MHz       | 252KB    | 8KB    |
| [Quirkbot](../boards/atmelavr/quirkbot.md#board-atmelavr-quirkbot)                                                               | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [RedBearLab Blend](../boards/atmelavr/blend.md#board-atmelavr-blend)                                                             | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [RedBearLab Blend Micro 3.3V/16MHz (overclock)](../boards/atmelavr/blendmicro16.md#board-atmelavr-blendmicro16)                  | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [RedBearLab Blend Micro 3.3V/8MHz](../boards/atmelavr/blendmicro8.md#board-atmelavr-blendmicro8)                                 | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [RepRap RAMBo](../boards/atmelavr/reprap_rambo.md#board-atmelavr-reprap-rambo)                                                   | ATMEGA2560    | 16MHz       | 252KB    | 8KB    |
| [SODAQ GaLoRa](../boards/atmelavr/sodaq_galora.md#board-atmelavr-sodaq-galora)                                                   | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [SODAQ Mbili](../boards/atmelavr/sodaq_mbili.md#board-atmelavr-sodaq-mbili)                                                      | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [SODAQ Moja](../boards/atmelavr/sodaq_moja.md#board-atmelavr-sodaq-moja)                                                         | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [SODAQ Ndogo](../boards/atmelavr/sodaq_ndogo.md#board-atmelavr-sodaq-ndogo)                                                      | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [SODAQ Tatu](../boards/atmelavr/sodaq_tatu.md#board-atmelavr-sodaq-tatu)                                                         | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [Sanguino ATmega1284p (16MHz)](../boards/atmelavr/sanguino_atmega1284p.md#board-atmelavr-sanguino-atmega1284p)                   | ATMEGA1284P   | 16MHz       | 127KB    | 16KB   |
| [Sanguino ATmega1284p (8MHz)](../boards/atmelavr/sanguino_atmega1284_8m.md#board-atmelavr-sanguino-atmega1284-8m)                | ATMEGA1284P   | 8MHz        | 127KB    | 16KB   |
| [Sanguino ATmega644 or ATmega644A (16 MHz)](../boards/atmelavr/sanguino_atmega644.md#board-atmelavr-sanguino-atmega644)          | ATMEGA644     | 16MHz       | 63KB     | 4KB    |
| [Sanguino ATmega644 or ATmega644A (8 MHz)](../boards/atmelavr/sanguino_atmega644_8m.md#board-atmelavr-sanguino-atmega644-8m)     | ATMEGA644     | 8MHz        | 63KB     | 4KB    |
| [Sanguino ATmega644P or ATmega644PA (16 MHz)](../boards/atmelavr/sanguino_atmega644p.md#board-atmelavr-sanguino-atmega644p)      | ATMEGA644P    | 16MHz       | 63KB     | 4KB    |
| [Sanguino ATmega644P or ATmega644PA (8 MHz)](../boards/atmelavr/sanguino_atmega644p_8m.md#board-atmelavr-sanguino-atmega644p-8m) | ATMEGA644P    | 8MHz        | 63KB     | 4KB    |
| [Seeeduino](../boards/atmelavr/seeeduino.md#board-atmelavr-seeeduino)                                                            | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [SparkFun ATmega128RFA1 Dev Board](../boards/atmelavr/sparkfun_satmega128rfa1.md#board-atmelavr-sparkfun-satmega128rfa1)         | ATMEGA128RFA1 | 16MHz       | 124KB    | 16KB   |
| [SparkFun Digital Sandbox](../boards/atmelavr/sparkfun_digitalsandbox.md#board-atmelavr-sparkfun-digitalsandbox)                 | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [SparkFun Fio V3 3.3V/8MHz](../boards/atmelavr/sparkfun_fiov3.md#board-atmelavr-sparkfun-fiov3)                                  | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [SparkFun Makey Makey](../boards/atmelavr/sparkfun_makeymakey.md#board-atmelavr-sparkfun-makeymakey)                             | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [SparkFun Mega Pro 3.3V/8MHz](../boards/atmelavr/sparkfun_megapro8MHz.md#board-atmelavr-sparkfun-megapro8mhz)                    | ATMEGA2560    | 8MHz        | 252KB    | 8KB    |
| [SparkFun Mega Pro 5V/16MHz](../boards/atmelavr/sparkfun_megapro16MHz.md#board-atmelavr-sparkfun-megapro16mhz)                   | ATMEGA2560    | 16MHz       | 248KB    | 8KB    |
| [SparkFun Mega Pro Mini 3.3V](../boards/atmelavr/sparkfun_megamini.md#board-atmelavr-sparkfun-megamini)                          | ATMEGA2560    | 8MHz        | 252KB    | 8KB    |
| [SparkFun MicroView](../boards/atmelavr/uview.md#board-atmelavr-uview)                                                           | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [SparkFun Pro Micro 3.3V/8MHz](../boards/atmelavr/sparkfun_promicro8.md#board-atmelavr-sparkfun-promicro8)                       | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [SparkFun Pro Micro 5V/16MHz](../boards/atmelavr/sparkfun_promicro16.md#board-atmelavr-sparkfun-promicro16)                      | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [SparkFun Qduino Mini](../boards/atmelavr/sparkfun_qduinomini.md#board-atmelavr-sparkfun-qduinomini)                             | ATMEGA32U4    | 8MHz        | 28KB     | 2.50KB |
| [SparkFun RedBoard](../boards/atmelavr/sparkfun_redboard.md#board-atmelavr-sparkfun-redboard)                                    | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [SparkFun Serial 7-Segment Display](../boards/atmelavr/sparkfun_serial7seg.md#board-atmelavr-sparkfun-serial7seg)                | ATMEGA328P    | 8MHz        | 31.50KB  | 2KB    |
| [SpellFoundry Sleepy Pi 2](../boards/atmelavr/sleepypi.md#board-atmelavr-sleepypi)                                               | ATMEGA328P    | 8MHz        | 30KB     | 2KB    |
| [Talk2 Whisper Node](../boards/atmelavr/whispernode.md#board-atmelavr-whispernode)                                               | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |
| [The Things Uno](../boards/atmelavr/the_things_uno.md#board-atmelavr-the-things-uno)                                             | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [TinyCircuits TinyDuino Processor Board](../boards/atmelavr/tinyduino.md#board-atmelavr-tinyduino)                               | ATMEGA328P    | 8MHz        | 30KB     | 2KB    |
| [TinyCircuits TinyLily Mini Processor](../boards/atmelavr/tinylily.md#board-atmelavr-tinylily)                                   | ATMEGA328P    | 8MHz        | 30KB     | 2KB    |
| [USBasp stick](../boards/atmelavr/usbasp.md#board-atmelavr-usbasp)                                                               | ATMEGA8       | 12MHz       | 8KB      | 1KB    |
| [Wicked Device WildFire V2](../boards/atmelavr/wildfirev2.md#board-atmelavr-wildfirev2)                                          | ATMEGA1284P   | 16MHz       | 120.00KB | 16KB   |
| [Wicked Device WildFire V3](../boards/atmelavr/wildfirev3.md#board-atmelavr-wildfirev3)                                          | ATMEGA1284P   | 16MHz       | 127KB    | 16KB   |
| [ftDuino](../boards/atmelavr/ftduino.md#board-atmelavr-ftduino)                                                                  | ATMEGA32U4    | 16MHz       | 28KB     | 2.50KB |
| [nicai-systems BOB3 coding bot](../boards/atmelavr/bob3.md#board-atmelavr-bob3)                                                  | ATMEGA88      | 8MHz        | 8KB      | 1KB    |
| [nicai-systems NIBO 2 robot](../boards/atmelavr/nibo2.md#board-atmelavr-nibo2)                                                   | ATMEGA128     | 16MHz       | 128KB    | 4KB    |
| [nicai-systems NIBO burger robot](../boards/atmelavr/niboburger.md#board-atmelavr-niboburger)                                    | ATMEGA16      | 15MHz       | 16KB     | 1KB    |
| [nicai-systems NIBO burger robot with Tuning Kit](../boards/atmelavr/niboburger_1284.md#board-atmelavr-niboburger-1284)          | ATMEGA1284P   | 20MHz       | 128KB    | 16KB   |
| [nicai-systems NIBObee robot](../boards/atmelavr/nibobee.md#board-atmelavr-nibobee)                                              | ATMEGA16      | 15MHz       | 16KB     | 1KB    |
| [nicai-systems NIBObee robot with Tuning Kit](../boards/atmelavr/nibobee_1284.md#board-atmelavr-nibobee-1284)                    | ATMEGA1284P   | 20MHz       | 128KB    | 16KB   |
| [ubIQio Ardhat](../boards/atmelavr/ardhat.md#board-atmelavr-ardhat)                                                              | ATMEGA328P    | 16MHz       | 31.50KB  | 2KB    |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-atmelavr/releases)
of Atmel AVR development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = atmelavr
board = ...

; Specific version
[env:custom_stable]
platform = atmelavr@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-atmelavr.git
board = ...
```

## Packages

| Name                                                                                                                    | Description                                                                                            |
|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| [framework-arduino-avr](https://registry.platformio.org/tools/platformio/framework-arduino-avr)                         | The official Arduino Wiring-based Framework for Microchip AVR microcontrollers                         |
| [framework-arduino-avr-attiny](https://registry.platformio.org/tools/platformio/framework-arduino-avr-attiny)           | Arduino Wiring-based Framework (ATtinyCore)                                                            |
| [framework-arduino-avr-bean](https://registry.platformio.org/tools/platformio/framework-arduino-avr-bean)               | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Bean Core)                          |
| [framework-arduino-avr-core13](https://registry.platformio.org/tools/platformio/framework-arduino-avr-core13)           | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Core13)                             |
| [framework-arduino-avr-digistump](https://registry.platformio.org/tools/platformio/framework-arduino-avr-digistump)     | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Digistump Core)                     |
| [framework-arduino-avr-dwenguino](https://registry.platformio.org/tools/platformio/framework-arduino-avr-dwenguino)     | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Dwenguino Core)                     |
| [framework-arduino-avr-majorcore](https://registry.platformio.org/tools/platformio/framework-arduino-avr-majorcore)     | Arduino Wiring-based Framework for Microchip AVR microcontrollers (MajorCore)                          |
| [framework-arduino-avr-megacore](https://registry.platformio.org/tools/platformio/framework-arduino-avr-megacore)       | Arduino Wiring-based Framework for Microchip AVR microcontrollers (MegaCore)                           |
| [framework-arduino-avr-microcore](https://registry.platformio.org/tools/platformio/framework-arduino-avr-microcore)     | Arduino Wiring-based Framework for Microchip AVR microcontrollers (MicroCore)                          |
| [framework-arduino-avr-mightycore](https://registry.platformio.org/tools/platformio/framework-arduino-avr-mightycore)   | Arduino Wiring-based Framework for Microchip AVR microcontrollers (MightyCore)                         |
| [framework-arduino-avr-minicore](https://registry.platformio.org/tools/platformio/framework-arduino-avr-minicore)       | Arduino Wiring-based Framework for Microchip AVR microcontrollers (MiniCore)                           |
| [framework-arduino-avr-nicai](https://registry.platformio.org/tools/platformio/framework-arduino-avr-nicai)             | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Nicai Core)                         |
| [framework-arduino-avr-panstamp](https://registry.platformio.org/tools/platformio/framework-arduino-avr-panstamp)       | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Panstamp Core)                      |
| [framework-arduino-avr-prusa_rambo](https://registry.platformio.org/tools/platformio/framework-arduino-avr-prusa_rambo) | Arduino Wiring-based Framework for Microchip AVR microcontrollers (Prusa Rambo Core)                   |
| [tool-avrdude](https://registry.platformio.org/tools/platformio/tool-avrdude)                                           | AVRDUDE is a utility to download/upload/manipulate the ROM and EEPROM contents of AVR microcontrollers |
| [tool-micronucleus](https://registry.platformio.org/tools/platformio/tool-micronucleus)                                 | ATTiny usb bootloader with a strong emphasis on bootloader compactness                                 |
| [tool-simavr](https://registry.platformio.org/tools/platformio/tool-simavr)                                             | simavr is a lean, mean and hackable AVR simulator                                                      |
| [toolchain-atmelavr](https://registry.platformio.org/tools/platformio/toolchain-atmelavr)                               | GCC Toolchain for Microchip AVR microcontrollers                                                       |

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

### Adafruit

| Name                                                                                                                | Debug    | MCU        | Frequency   | Flash   | RAM    |
|---------------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Adafruit Bluefruit Micro](../boards/atmelavr/bluefruitmicro.md#board-atmelavr-bluefruitmicro)                      | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Circuit Playground Classic](../boards/atmelavr/circuitplay_classic.md#board-atmelavr-circuitplay-classic) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Feather 328P](../boards/atmelavr/feather328p.md#board-atmelavr-feather328p)                               | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB    |
| [Adafruit Feather 32u4](../boards/atmelavr/feather32u4.md#board-atmelavr-feather32u4)                               | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Flora](../boards/atmelavr/flora8.md#board-atmelavr-flora8)                                                | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [Adafruit Gemma](../boards/atmelavr/gemma.md#board-atmelavr-gemma)                                                  | External | ATTINY85   | 8MHz        | 8KB     | 512B   |
| [Adafruit ItsyBitsy 3V/8MHz](../boards/atmelavr/itsybitsy32u4_3V.md#board-atmelavr-itsybitsy32u4-3v)                | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [Adafruit ItsyBitsy 5V/16MHz](../boards/atmelavr/itsybitsy32u4_5V.md#board-atmelavr-itsybitsy32u4-5v)               | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Adafruit Metro](../boards/atmelavr/metro.md#board-atmelavr-metro)                                                  | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB    |
| [Adafruit Pro Trinket 3V/12MHz (FTDI)](../boards/atmelavr/protrinket3ftdi.md#board-atmelavr-protrinket3ftdi)        | External | ATMEGA328P | 12MHz       | 28KB    | 2KB    |
| [Adafruit Pro Trinket 3V/12MHz (USB)](../boards/atmelavr/protrinket3.md#board-atmelavr-protrinket3)                 | External | ATMEGA328P | 12MHz       | 28KB    | 2KB    |
| [Adafruit Pro Trinket 5V/16MHz (FTDI)](../boards/atmelavr/protrinket5ftdi.md#board-atmelavr-protrinket5ftdi)        | External | ATMEGA328P | 16MHz       | 28KB    | 2KB    |
| [Adafruit Pro Trinket 5V/16MHz (USB)](../boards/atmelavr/protrinket5.md#board-atmelavr-protrinket5)                 | External | ATMEGA328P | 16MHz       | 28KB    | 2KB    |
| [Adafruit Trinket 3V/8MHz](../boards/atmelavr/trinket3.md#board-atmelavr-trinket3)                                  | External | ATTINY85   | 8MHz        | 8KB     | 512B   |
| [Adafruit Trinket 5V/16MHz](../boards/atmelavr/trinket5.md#board-atmelavr-trinket5)                                 | External | ATTINY85   | 16MHz       | 8KB     | 512B   |

### Alorium Technology

| Name                                                                           | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Alorium Hinj](../boards/atmelavr/alorium_hinj.md#board-atmelavr-alorium-hinj) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Alorium Sno](../boards/atmelavr/alorium_sno.md#board-atmelavr-alorium-sno)    | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Alorium XLR8](../boards/atmelavr/alorium_xlr8.md#board-atmelavr-alorium-xlr8) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Anarduino

| Name                                                                                     | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Anarduino MiniWireless](../boards/atmelavr/miniwireless.md#board-atmelavr-miniwireless) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Arduboy

| Name                                                                                 | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Arduboy](../boards/atmelavr/arduboy.md#board-atmelavr-arduboy)                      | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduboy DevKit](../boards/atmelavr/arduboy_devkit.md#board-atmelavr-arduboy-devkit) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Arduino

| Name                                                                                                                       | Debug    | MCU        | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Arduino BT ATmega168](../boards/atmelavr/btatmega168.md#board-atmelavr-btatmega168)                                       | External | ATMEGA168  | 16MHz       | 14KB    | 1KB    |
| [Arduino BT ATmega328](../boards/atmelavr/btatmega328.md#board-atmelavr-btatmega328)                                       | External | ATMEGA328P | 16MHz       | 28KB    | 2KB    |
| [Arduino Duemilanove or Diecimila ATmega168](../boards/atmelavr/diecimilaatmega168.md#board-atmelavr-diecimilaatmega168)   | External | ATMEGA168  | 16MHz       | 14KB    | 1KB    |
| [Arduino Duemilanove or Diecimila ATmega328](../boards/atmelavr/diecimilaatmega328.md#board-atmelavr-diecimilaatmega328)   | External | ATMEGA328P | 16MHz       | 30KB    | 2KB    |
| [Arduino Esplora](../boards/atmelavr/esplora.md#board-atmelavr-esplora)                                                    | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Ethernet](../boards/atmelavr/ethernet.md#board-atmelavr-ethernet)                                                 | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB    |
| [Arduino Fio](../boards/atmelavr/fio.md#board-atmelavr-fio)                                                                | External | ATMEGA328P | 8MHz        | 30KB    | 2KB    |
| [Arduino Industrial 101](../boards/atmelavr/chiwawa.md#board-atmelavr-chiwawa)                                             | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Leonardo](../boards/atmelavr/leonardo.md#board-atmelavr-leonardo)                                                 | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Leonardo ETH](../boards/atmelavr/leonardoeth.md#board-atmelavr-leonardoeth)                                       | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino LilyPad ATmega168](../boards/atmelavr/lilypadatmega168.md#board-atmelavr-lilypadatmega168)                        | External | ATMEGA168  | 8MHz        | 14KB    | 1KB    |
| [Arduino LilyPad ATmega328](../boards/atmelavr/lilypadatmega328.md#board-atmelavr-lilypadatmega328)                        | External | ATMEGA328P | 8MHz        | 30KB    | 2KB    |
| [Arduino LilyPad USB](../boards/atmelavr/LilyPadUSB.md#board-atmelavr-lilypadusb)                                          | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |
| [Arduino Mega ADK](../boards/atmelavr/megaADK.md#board-atmelavr-megaadk)                                                   | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB    |
| [Arduino Mega or Mega 2560 ATmega1280](../boards/atmelavr/megaatmega1280.md#board-atmelavr-megaatmega1280)                 | External | ATMEGA1280 | 16MHz       | 124KB   | 8KB    |
| [Arduino Mega or Mega 2560 ATmega2560 (Mega 2560)](../boards/atmelavr/megaatmega2560.md#board-atmelavr-megaatmega2560)     | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB    |
| [Arduino Micro](../boards/atmelavr/micro.md#board-atmelavr-micro)                                                          | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Mini ATmega168](../boards/atmelavr/miniatmega168.md#board-atmelavr-miniatmega168)                                 | External | ATMEGA168  | 16MHz       | 14KB    | 1KB    |
| [Arduino Mini ATmega328](../boards/atmelavr/miniatmega328.md#board-atmelavr-miniatmega328)                                 | External | ATMEGA328P | 16MHz       | 28KB    | 2KB    |
| [Arduino NG or older ATmega168](../boards/atmelavr/atmegangatmega168.md#board-atmelavr-atmegangatmega168)                  | External | ATMEGA168  | 16MHz       | 14KB    | 1KB    |
| [Arduino NG or older ATmega8](../boards/atmelavr/atmegangatmega8.md#board-atmelavr-atmegangatmega8)                        | External | ATMEGA8    | 16MHz       | 7KB     | 1KB    |
| [Arduino Nano ATmega168](../boards/atmelavr/nanoatmega168.md#board-atmelavr-nanoatmega168)                                 | External | ATMEGA168  | 16MHz       | 14KB    | 1KB    |
| [Arduino Nano ATmega328](../boards/atmelavr/nanoatmega328.md#board-atmelavr-nanoatmega328)                                 | External | ATMEGA328P | 16MHz       | 30KB    | 2KB    |
| [Arduino Nano ATmega328 (New Bootloader)](../boards/atmelavr/nanoatmega328new.md#board-atmelavr-nanoatmega328new)          | External | ATMEGA328P | 16MHz       | 30KB    | 2KB    |
| [Arduino Pro or Pro Mini ATmega168 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega168.md#board-atmelavr-pro8mhzatmega168)  | External | ATMEGA168  | 8MHz        | 14KB    | 1KB    |
| [Arduino Pro or Pro Mini ATmega168 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega168.md#board-atmelavr-pro16mhzatmega168) | External | ATMEGA168  | 16MHz       | 14KB    | 1KB    |
| [Arduino Pro or Pro Mini ATmega328 (3.3V, 8 MHz)](../boards/atmelavr/pro8MHzatmega328.md#board-atmelavr-pro8mhzatmega328)  | External | ATMEGA328P | 8MHz        | 30KB    | 2KB    |
| [Arduino Pro or Pro Mini ATmega328 (5V, 16 MHz)](../boards/atmelavr/pro16MHzatmega328.md#board-atmelavr-pro16mhzatmega328) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB    |
| [Arduino Robot Control](../boards/atmelavr/robotControl.md#board-atmelavr-robotcontrol)                                    | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Robot Motor](../boards/atmelavr/robotMotor.md#board-atmelavr-robotmotor)                                          | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Uno](../boards/atmelavr/uno.md#board-atmelavr-uno)                                                                | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB    |
| [Arduino Uno Mini](../boards/atmelavr/uno_mini.md#board-atmelavr-uno-mini)                                                 | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB    |
| [Arduino Yun](../boards/atmelavr/yun.md#board-atmelavr-yun)                                                                | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Arduino Yun Mini](../boards/atmelavr/yunmini.md#board-atmelavr-yunmini)                                                   | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Atmel

| Name                                                                             | Debug    | MCU        | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Generic ATtiny1634](../boards/atmelavr/attiny1634.md#board-atmelavr-attiny1634) | No       | ATTINY1634 | 8MHz        | 16KB    | 1KB   |
| [Generic ATtiny167](../boards/atmelavr/attiny167.md#board-atmelavr-attiny167)    | No       | ATTINY167  | 8MHz        | 16KB    | 512B  |
| [Generic ATtiny2313](../boards/atmelavr/attiny2313.md#board-atmelavr-attiny2313) | External | ATTINY2313 | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny24](../boards/atmelavr/attiny24.md#board-atmelavr-attiny24)       | External | ATTINY24   | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny25](../boards/atmelavr/attiny25.md#board-atmelavr-attiny25)       | External | ATTINY25   | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny261](../boards/atmelavr/attiny261.md#board-atmelavr-attiny261)    | No       | ATTINY261  | 8MHz        | 2KB     | 128B  |
| [Generic ATtiny4313](../boards/atmelavr/attiny4313.md#board-atmelavr-attiny4313) | External | ATTINY4313 | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny43U](../boards/atmelavr/attiny43.md#board-atmelavr-attiny43)      | No       | ATTINY43U  | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny44](../boards/atmelavr/attiny44.md#board-atmelavr-attiny44)       | External | ATTINY44   | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny441](../boards/atmelavr/attiny441.md#board-atmelavr-attiny441)    | No       | ATTINY441  | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny45](../boards/atmelavr/attiny45.md#board-atmelavr-attiny45)       | External | ATTINY45   | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny461](../boards/atmelavr/attiny461.md#board-atmelavr-attiny461)    | No       | ATTINY461  | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny48](../boards/atmelavr/attiny48.md#board-atmelavr-attiny48)       | No       | ATTINY48   | 8MHz        | 4KB     | 256B  |
| [Generic ATtiny828](../boards/atmelavr/attiny828.md#board-atmelavr-attiny828)    | No       | ATTINY828  | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny84](../boards/atmelavr/attiny84.md#board-atmelavr-attiny84)       | External | ATTINY84   | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny841](../boards/atmelavr/attiny841.md#board-atmelavr-attiny841)    | No       | ATTINY841  | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny85](../boards/atmelavr/attiny85.md#board-atmelavr-attiny85)       | External | ATTINY85   | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny861](../boards/atmelavr/attiny861.md#board-atmelavr-attiny861)    | No       | ATTINY861  | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny87](../boards/atmelavr/attiny87.md#board-atmelavr-attiny87)       | No       | ATTINY87   | 8MHz        | 8KB     | 512B  |
| [Generic ATtiny88](../boards/atmelavr/attiny88.md#board-atmelavr-attiny88)       | No       | ATTINY88   | 8MHz        | 8KB     | 512B  |
| [USBasp stick](../boards/atmelavr/usbasp.md#board-atmelavr-usbasp)               | External | ATMEGA8    | 12MHz       | 8KB     | 1KB   |

### BQ

| Name                                                                    | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [BQ ZUM BT-328](../boards/atmelavr/zumbt328.md#board-atmelavr-zumbt328) | External | ATMEGA328P | 16MHz       | 28KB    | 2KB   |

### BSFrance

| Name                                                                                  | Debug    | MCU        | Frequency   | Flash   | RAM    |
|---------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [LoRa32u4II (868-915MHz)](../boards/atmelavr/lora32u4II.md#board-atmelavr-lora32u4ii) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### BitWizard

| Name                                                                            | Debug    | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [BitWizard Raspduino](../boards/atmelavr/raspduino.md#board-atmelavr-raspduino) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |

### Controllino

| Name                                                                                                                        | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Controllino Maxi](../boards/atmelavr/controllino_maxi.md#board-atmelavr-controllino-maxi)                                  | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Maxi Automation](../boards/atmelavr/controllino_maxi_automation.md#board-atmelavr-controllino-maxi-automation) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Mega](../boards/atmelavr/controllino_mega.md#board-atmelavr-controllino-mega)                                  | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Mini](../boards/atmelavr/controllino_mini.md#board-atmelavr-controllino-mini)                                  | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Digistump

| Name                                                                                                            | Debug    | MCU       | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|----------|-----------|-------------|---------|-------|
| [Digispark Pro](../boards/atmelavr/digispark-pro.md#board-atmelavr-digispark-pro)                               | No       | ATTINY167 | 16MHz       | 14.50KB | 512B  |
| [Digispark Pro (16 MHz) (64 byte buffer)](../boards/atmelavr/digispark-pro64.md#board-atmelavr-digispark-pro64) | No       | ATTINY167 | 16MHz       | 14.50KB | 512B  |
| [Digispark Pro (32 byte buffer)](../boards/atmelavr/digispark-pro32.md#board-atmelavr-digispark-pro32)          | No       | ATTINY167 | 16MHz       | 14.50KB | 512B  |
| [Digispark USB](../boards/atmelavr/digispark-tiny.md#board-atmelavr-digispark-tiny)                             | External | ATTINY85  | 16MHz       | 5.87KB  | 512B  |

### Dwengo

| Name                                                                  | Debug   | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|---------|------------|-------------|---------|-------|
| [Dwenguino](../boards/atmelavr/dwenguino.md#board-atmelavr-dwenguino) | No      | AT90USB646 | 16MHz       | 60KB    | 2KB   |

### Elektor

| Name                                                                                 | Debug   | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|---------|-------------|-------------|---------|-------|
| [Elektor Uno R4](../boards/atmelavr/elektor_uno_r4.md#board-atmelavr-elektor-uno-r4) | No      | ATMEGA328PB | 16MHz       | 31.50KB | 2KB   |

### Engduino

| Name                                                                     | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Engduino 3](../boards/atmelavr/engduinov3.md#board-atmelavr-engduinov3) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### EnviroDIY

| Name                                                                   | Debug    | MCU         | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [EnviroDIY Mayfly](../boards/atmelavr/mayfly.md#board-atmelavr-mayfly) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |

### FYSETC

| Name                                                                             | Debug    | MCU        | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [FYSETC F6 V1.3](../boards/atmelavr/fysetc_f6_13.md#board-atmelavr-fysetc-f6-13) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB   |

### LightUp

| Name                                                            | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [LightUp](../boards/atmelavr/lightup.md#board-atmelavr-lightup) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### Linino

| Name                                                       | Debug    | MCU        | Frequency   | Flash   | RAM    |
|------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Linino One](../boards/atmelavr/one.md#board-atmelavr-one) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### LowPowerLab

| Name                                                                                       | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [LowPowerLab MightyHat](../boards/atmelavr/mightyhat.md#board-atmelavr-mightyhat)          | External | ATMEGA328P  | 16MHz       | 31KB    | 2KB   |
| [LowPowerLab Moteino](../boards/atmelavr/moteino.md#board-atmelavr-moteino)                | External | ATMEGA328P  | 16MHz       | 31.50KB | 2KB   |
| [LowPowerLab Moteino (8Mhz)](../boards/atmelavr/moteino8mhz.md#board-atmelavr-moteino8mhz) | External | ATMEGA328P  | 8MHz        | 31.50KB | 2KB   |
| [LowPowerLab MoteinoMEGA](../boards/atmelavr/moteinomega.md#board-atmelavr-moteinomega)    | External | ATMEGA1284P | 16MHz       | 127KB   | 16KB  |

### MediaTek Labs

| Name                                                                              | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [LinkIt Smart 7688 Duo](../boards/atmelavr/smart7688.md#board-atmelavr-smart7688) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### Microchip

| Name                                                                           | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [AT90CAN128](../boards/atmelavr/AT90CAN128.md#board-atmelavr-at90can128)       | No       | AT90CAN128  | 16MHz       | 128KB   | 4KB   |
| [AT90CAN32](../boards/atmelavr/AT90CAN32.md#board-atmelavr-at90can32)          | No       | AT90CAN32   | 16MHz       | 32KB    | 2KB   |
| [AT90CAN64](../boards/atmelavr/AT90CAN64.md#board-atmelavr-at90can64)          | No       | AT90CAN64   | 16MHz       | 64KB    | 4KB   |
| [ATmega128/A](../boards/atmelavr/ATmega128.md#board-atmelavr-atmega128)        | External | ATMEGA128   | 16MHz       | 128KB   | 4KB   |
| [ATmega1280](../boards/atmelavr/ATmega1280.md#board-atmelavr-atmega1280)       | External | ATMEGA1280  | 16MHz       | 128KB   | 8KB   |
| [ATmega1281](../boards/atmelavr/ATmega1281.md#board-atmelavr-atmega1281)       | External | ATMEGA1281  | 16MHz       | 128KB   | 8KB   |
| [ATmega1284](../boards/atmelavr/ATmega1284.md#board-atmelavr-atmega1284)       | External | ATMEGA1284  | 16MHz       | 128KB   | 16KB  |
| [ATmega1284P](../boards/atmelavr/ATmega1284P.md#board-atmelavr-atmega1284p)    | External | ATMEGA1284P | 16MHz       | 128KB   | 16KB  |
| [ATmega16](../boards/atmelavr/ATmega16.md#board-atmelavr-atmega16)             | External | ATMEGA16    | 16MHz       | 16KB    | 1KB   |
| [ATmega162](../boards/atmelavr/ATmega162.md#board-atmelavr-atmega162)          | No       | ATMEGA162   | 16MHz       | 16KB    | 1KB   |
| [ATmega164A](../boards/atmelavr/ATmega164A.md#board-atmelavr-atmega164a)       | No       | ATMEGA164A  | 16MHz       | 16KB    | 1KB   |
| [ATmega164P/PA](../boards/atmelavr/ATmega164P.md#board-atmelavr-atmega164p)    | External | ATMEGA164P  | 16MHz       | 16KB    | 1KB   |
| [ATmega165/A](../boards/atmelavr/ATmega165.md#board-atmelavr-atmega165)        | No       | ATMEGA165A  | 16MHz       | 16KB    | 1KB   |
| [ATmega165P/PA](../boards/atmelavr/ATmega165P.md#board-atmelavr-atmega165p)    | No       | ATMEGA165P  | 16MHz       | 16KB    | 1KB   |
| [ATmega168/A](../boards/atmelavr/ATmega168.md#board-atmelavr-atmega168)        | External | ATMEGA168   | 16MHz       | 16KB    | 1KB   |
| [ATmega168P/PA](../boards/atmelavr/ATmega168P.md#board-atmelavr-atmega168p)    | External | ATMEGA168P  | 16MHz       | 16KB    | 1KB   |
| [ATmega168PB](../boards/atmelavr/ATmega168PB.md#board-atmelavr-atmega168pb)    | No       | ATMEGA168PB | 16MHz       | 16KB    | 1KB   |
| [ATmega169/P/PA](../boards/atmelavr/ATmega169P.md#board-atmelavr-atmega169p)   | No       | ATMEGA169P  | 16MHz       | 16KB    | 1KB   |
| [ATmega169A](../boards/atmelavr/ATmega169A.md#board-atmelavr-atmega169a)       | No       | ATMEGA169A  | 16MHz       | 16KB    | 1KB   |
| [ATmega2560](../boards/atmelavr/ATmega2560.md#board-atmelavr-atmega2560)       | External | ATMEGA2560  | 16MHz       | 256KB   | 8KB   |
| [ATmega2561](../boards/atmelavr/ATmega2561.md#board-atmelavr-atmega2561)       | No       | ATMEGA2561  | 16MHz       | 256KB   | 8KB   |
| [ATmega32](../boards/atmelavr/ATmega32.md#board-atmelavr-atmega32)             | No       | ATMEGA32    | 16MHz       | 32KB    | 2KB   |
| [ATmega324A](../boards/atmelavr/ATmega324A.md#board-atmelavr-atmega324a)       | External | ATMEGA324A  | 16MHz       | 32KB    | 2KB   |
| [ATmega324P](../boards/atmelavr/ATmega324P.md#board-atmelavr-atmega324p)       | External | ATMEGA324P  | 16MHz       | 32KB    | 2KB   |
| [ATmega324PA](../boards/atmelavr/ATmega324PA.md#board-atmelavr-atmega324pa)    | External | ATMEGA324PA | 16MHz       | 32KB    | 2KB   |
| [ATmega324PB](../boards/atmelavr/ATmega324PB.md#board-atmelavr-atmega324pb)    | No       | ATMEGA324PB | 16MHz       | 32KB    | 2KB   |
| [ATmega325/A](../boards/atmelavr/ATmega325.md#board-atmelavr-atmega325)        | No       | ATMEGA325   | 16MHz       | 32KB    | 2KB   |
| [ATmega3250/A](../boards/atmelavr/ATmega3250.md#board-atmelavr-atmega3250)     | No       | ATMEGA3250  | 16MHz       | 32KB    | 2KB   |
| [ATmega3250P/PA](../boards/atmelavr/ATmega3250P.md#board-atmelavr-atmega3250p) | No       | ATMEGA3250P | 16MHz       | 32KB    | 2KB   |
| [ATmega325P/PA](../boards/atmelavr/ATmega325P.md#board-atmelavr-atmega325p)    | No       | ATMEGA325P  | 16MHz       | 32KB    | 2KB   |
| [ATmega328](../boards/atmelavr/ATmega328.md#board-atmelavr-atmega328)          | External | ATMEGA328   | 16MHz       | 32KB    | 2KB   |
| [ATmega328P/PA](../boards/atmelavr/ATmega328P.md#board-atmelavr-atmega328p)    | External | ATMEGA328P  | 16MHz       | 32KB    | 2KB   |
| [ATmega328PB](../boards/atmelavr/ATmega328PB.md#board-atmelavr-atmega328pb)    | No       | ATMEGA328PB | 16MHz       | 32KB    | 2KB   |
| [ATmega329/A](../boards/atmelavr/ATmega329.md#board-atmelavr-atmega329)        | No       | ATMEGA329   | 16MHz       | 32KB    | 2KB   |
| [ATmega3290/A](../boards/atmelavr/ATmega3290.md#board-atmelavr-atmega3290)     | No       | ATMEGA3290  | 16MHz       | 32KB    | 2KB   |
| [ATmega3290P/PA](../boards/atmelavr/ATmega3290P.md#board-atmelavr-atmega3290p) | No       | ATMEGA3290P | 16MHz       | 32KB    | 2KB   |
| [ATmega329P/PA](../boards/atmelavr/ATmega329P.md#board-atmelavr-atmega329p)    | No       | ATMEGA329P  | 16MHz       | 32KB    | 2KB   |
| [ATmega48/A](../boards/atmelavr/ATmega48.md#board-atmelavr-atmega48)           | External | ATMEGA48    | 16MHz       | 4KB     | 512B  |
| [ATmega48P/PA](../boards/atmelavr/ATmega48P.md#board-atmelavr-atmega48p)       | External | ATMEGA48P   | 16MHz       | 4KB     | 512B  |
| [ATmega48PB](../boards/atmelavr/ATmega48PB.md#board-atmelavr-atmega48pb)       | No       | ATMEGA48PB  | 16MHz       | 4KB     | 512B  |
| [ATmega64/A](../boards/atmelavr/ATmega64.md#board-atmelavr-atmega64)           | No       | ATMEGA64    | 16MHz       | 64KB    | 4KB   |
| [ATmega640](../boards/atmelavr/ATmega640.md#board-atmelavr-atmega640)          | No       | ATMEGA640   | 16MHz       | 64KB    | 8KB   |
| [ATmega644/A](../boards/atmelavr/ATmega644A.md#board-atmelavr-atmega644a)      | No       | ATMEGA644A  | 16MHz       | 64KB    | 4KB   |
| [ATmega644P/PA](../boards/atmelavr/ATmega644P.md#board-atmelavr-atmega644p)    | External | ATMEGA644P  | 16MHz       | 64KB    | 4KB   |
| [ATmega645/A](../boards/atmelavr/ATmega645.md#board-atmelavr-atmega645)        | No       | ATMEGA645   | 16MHz       | 64KB    | 4KB   |
| [ATmega6450/A](../boards/atmelavr/ATmega6450.md#board-atmelavr-atmega6450)     | No       | ATMEGA6450  | 16MHz       | 64KB    | 4KB   |
| [ATmega6450P](../boards/atmelavr/ATmega6450P.md#board-atmelavr-atmega6450p)    | No       | ATMEGA6450P | 16MHz       | 64KB    | 4KB   |
| [ATmega645P](../boards/atmelavr/ATmega645P.md#board-atmelavr-atmega645p)       | No       | ATMEGA645P  | 16MHz       | 64KB    | 4KB   |
| [ATmega649/A](../boards/atmelavr/ATmega649.md#board-atmelavr-atmega649)        | No       | ATMEGA649   | 16MHz       | 64KB    | 4KB   |
| [ATmega6490/A](../boards/atmelavr/ATmega6490.md#board-atmelavr-atmega6490)     | No       | ATMEGA6490  | 16MHz       | 64KB    | 4KB   |
| [ATmega6490P](../boards/atmelavr/ATmega6490P.md#board-atmelavr-atmega6490p)    | No       | ATMEGA6490P | 16MHz       | 64KB    | 4KB   |
| [ATmega649P](../boards/atmelavr/ATmega649P.md#board-atmelavr-atmega649p)       | No       | ATMEGA649P  | 16MHz       | 64KB    | 4KB   |
| [ATmega8/A](../boards/atmelavr/ATmega8.md#board-atmelavr-atmega8)              | External | ATMEGA8     | 16MHz       | 8KB     | 1KB   |
| [ATmega8515](../boards/atmelavr/ATmega8515.md#board-atmelavr-atmega8515)       | No       | ATMEGA8515  | 16MHz       | 8KB     | 512B  |
| [ATmega8535](../boards/atmelavr/ATmega8535.md#board-atmelavr-atmega8535)       | No       | ATMEGA8535  | 16MHz       | 8KB     | 512B  |
| [ATmega88/A](../boards/atmelavr/ATmega88.md#board-atmelavr-atmega88)           | External | ATMEGA88    | 16MHz       | 8KB     | 1KB   |
| [ATmega88P/PA](../boards/atmelavr/ATmega88P.md#board-atmelavr-atmega88p)       | External | ATMEGA88P   | 16MHz       | 8KB     | 1KB   |
| [ATmega88PB](../boards/atmelavr/ATmega88PB.md#board-atmelavr-atmega88pb)       | No       | ATMEGA88PB  | 16MHz       | 8KB     | 1KB   |
| [ATtiny13](../boards/atmelavr/attiny13.md#board-atmelavr-attiny13)             | External | ATTINY13    | 9MHz        | 1KB     | 64B   |
| [ATtiny13A](../boards/atmelavr/attiny13a.md#board-atmelavr-attiny13a)          | External | ATTINY13A   | 9MHz        | 1KB     | 64B   |
| [Atmel AT90PWM216](../boards/atmelavr/at90pwm216.md#board-atmelavr-at90pwm216) | No       | AT90PWM216  | 16MHz       | 16KB    | 1KB   |
| [Atmel AT90PWM316](../boards/atmelavr/at90pwm316.md#board-atmelavr-at90pwm316) | No       | AT90PWM316  | 16MHz       | 16KB    | 1KB   |

### Microduino

| Name                                                                                            | Debug    | MCU         | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|--------|
| [Microduino Core (Atmega168PA@16M,5V)](../boards/atmelavr/168pa16m.md#board-atmelavr-168pa16m)  | External | ATMEGA168P  | 16MHz       | 15.50KB | 1KB    |
| [Microduino Core (Atmega168PA@8M,3.3V)](../boards/atmelavr/168pa8m.md#board-atmelavr-168pa8m)   | External | ATMEGA168P  | 8MHz        | 15.50KB | 1KB    |
| [Microduino Core (Atmega328P@16M,5V)](../boards/atmelavr/328p16m.md#board-atmelavr-328p16m)     | External | ATMEGA328P  | 16MHz       | 31.50KB | 2KB    |
| [Microduino Core (Atmega328P@8M,3.3V)](../boards/atmelavr/328p8m.md#board-atmelavr-328p8m)      | External | ATMEGA328P  | 8MHz        | 31.50KB | 2KB    |
| [Microduino Core USB (ATmega32U4@16M,5V)](../boards/atmelavr/32u416m.md#board-atmelavr-32u416m) | External | ATMEGA32U4  | 16MHz       | 28KB    | 2.50KB |
| [Microduino Core+ (ATmega1284P@16M,5V)](../boards/atmelavr/1284p16m.md#board-atmelavr-1284p16m) | External | ATMEGA1284P | 16MHz       | 127KB   | 16KB   |
| [Microduino Core+ (ATmega1284P@8M,3.3V)](../boards/atmelavr/1284p8m.md#board-atmelavr-1284p8m)  | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB   |
| [Microduino Core+ (Atmega644PA@16M,5V)](../boards/atmelavr/644pa16m.md#board-atmelavr-644pa16m) | External | ATMEGA644P  | 16MHz       | 63KB    | 4KB    |
| [Microduino Core+ (Atmega644PA@8M,3.3V)](../boards/atmelavr/644pa8m.md#board-atmelavr-644pa8m)  | External | ATMEGA644P  | 8MHz        | 63KB    | 4KB    |

### OpenEnergyMonitor

| Name                                                                           | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [OpenEnergyMonitor emonPi](../boards/atmelavr/emonpi.md#board-atmelavr-emonpi) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |

### PanStamp

| Name                                                                         | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [PanStamp AVR](../boards/atmelavr/panStampAVR.md#board-atmelavr-panstampavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |

### Pinoccio

| Name                                                                     | Debug   | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|---------|---------------|-------------|---------|-------|
| [Pinoccio Scout](../boards/atmelavr/pinoccio.md#board-atmelavr-pinoccio) | No      | ATMEGA256RFR2 | 16MHz       | 248KB   | 32KB  |

### Pololu Corporation

| Name                                                                             | Debug    | MCU        | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Pololu A-Star 32U4](../boards/atmelavr/a-star32U4.md#board-atmelavr-a-star32u4) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Prusa 3D

| Name                                                                                                                       | Debug    | MCU        | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Original Prusa i3 MK3 Multi Material 2.0 Upgrade](../boards/atmelavr/prusa_mm_control.md#board-atmelavr-prusa-mm-control) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [Prusa RAMBo](../boards/atmelavr/prusa_rambo.md#board-atmelavr-prusa-rambo)                                                | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB    |

### Punch Through

| Name                                                                                          | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [LightBlue Bean](../boards/atmelavr/lightblue-bean.md#board-atmelavr-lightblue-bean)          | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [LightBlue Bean+](../boards/atmelavr/lightblue-beanplus.md#board-atmelavr-lightblue-beanplus) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### Quirkbot

| Name                                                               | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [Quirkbot](../boards/atmelavr/quirkbot.md#board-atmelavr-quirkbot) | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### RedBearLab

| Name                                                                                                            | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [RedBearLab Blend](../boards/atmelavr/blend.md#board-atmelavr-blend)                                            | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [RedBearLab Blend Micro 3.3V/16MHz (overclock)](../boards/atmelavr/blendmicro16.md#board-atmelavr-blendmicro16) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |
| [RedBearLab Blend Micro 3.3V/8MHz](../boards/atmelavr/blendmicro8.md#board-atmelavr-blendmicro8)                | External | ATMEGA32U4 | 8MHz        | 28KB    | 2.50KB |

### RepRap

| Name                                                                           | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [RepRap RAMBo](../boards/atmelavr/reprap_rambo.md#board-atmelavr-reprap-rambo) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB   |

### SODAQ

| Name                                                                           | Debug    | MCU         | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [SODAQ GaLoRa](../boards/atmelavr/sodaq_galora.md#board-atmelavr-sodaq-galora) | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [SODAQ Mbili](../boards/atmelavr/sodaq_mbili.md#board-atmelavr-sodaq-mbili)    | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [SODAQ Moja](../boards/atmelavr/sodaq_moja.md#board-atmelavr-sodaq-moja)       | External | ATMEGA328P  | 8MHz        | 31.50KB | 2KB   |
| [SODAQ Ndogo](../boards/atmelavr/sodaq_ndogo.md#board-atmelavr-sodaq-ndogo)    | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [SODAQ Tatu](../boards/atmelavr/sodaq_tatu.md#board-atmelavr-sodaq-tatu)       | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |

### Sanguino

| Name                                                                                                                             | Debug    | MCU         | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [Sanguino ATmega1284p (16MHz)](../boards/atmelavr/sanguino_atmega1284p.md#board-atmelavr-sanguino-atmega1284p)                   | External | ATMEGA1284P | 16MHz       | 127KB   | 16KB  |
| [Sanguino ATmega1284p (8MHz)](../boards/atmelavr/sanguino_atmega1284_8m.md#board-atmelavr-sanguino-atmega1284-8m)                | External | ATMEGA1284P | 8MHz        | 127KB   | 16KB  |
| [Sanguino ATmega644 or ATmega644A (16 MHz)](../boards/atmelavr/sanguino_atmega644.md#board-atmelavr-sanguino-atmega644)          | External | ATMEGA644   | 16MHz       | 63KB    | 4KB   |
| [Sanguino ATmega644 or ATmega644A (8 MHz)](../boards/atmelavr/sanguino_atmega644_8m.md#board-atmelavr-sanguino-atmega644-8m)     | External | ATMEGA644   | 8MHz        | 63KB    | 4KB   |
| [Sanguino ATmega644P or ATmega644PA (16 MHz)](../boards/atmelavr/sanguino_atmega644p.md#board-atmelavr-sanguino-atmega644p)      | External | ATMEGA644P  | 16MHz       | 63KB    | 4KB   |
| [Sanguino ATmega644P or ATmega644PA (8 MHz)](../boards/atmelavr/sanguino_atmega644p_8m.md#board-atmelavr-sanguino-atmega644p-8m) | External | ATMEGA644P  | 8MHz        | 63KB    | 4KB   |

### SeeedStudio

| Name                                                                  | Debug    | MCU        | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Seeeduino](../boards/atmelavr/seeeduino.md#board-atmelavr-seeeduino) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### SparkFun

| Name                                                                                                                     | Debug    | MCU           | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------------------------------------------|----------|---------------|-------------|---------|--------|
| [SparkFun ATmega128RFA1 Dev Board](../boards/atmelavr/sparkfun_satmega128rfa1.md#board-atmelavr-sparkfun-satmega128rfa1) | External | ATMEGA128RFA1 | 16MHz       | 124KB   | 16KB   |
| [SparkFun Digital Sandbox](../boards/atmelavr/sparkfun_digitalsandbox.md#board-atmelavr-sparkfun-digitalsandbox)         | External | ATMEGA328P    | 8MHz        | 31.50KB | 2KB    |
| [SparkFun Fio V3 3.3V/8MHz](../boards/atmelavr/sparkfun_fiov3.md#board-atmelavr-sparkfun-fiov3)                          | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [SparkFun Makey Makey](../boards/atmelavr/sparkfun_makeymakey.md#board-atmelavr-sparkfun-makeymakey)                     | External | ATMEGA32U4    | 16MHz       | 28KB    | 2.50KB |
| [SparkFun Mega Pro 3.3V/8MHz](../boards/atmelavr/sparkfun_megapro8MHz.md#board-atmelavr-sparkfun-megapro8mhz)            | External | ATMEGA2560    | 8MHz        | 252KB   | 8KB    |
| [SparkFun Mega Pro 5V/16MHz](../boards/atmelavr/sparkfun_megapro16MHz.md#board-atmelavr-sparkfun-megapro16mhz)           | External | ATMEGA2560    | 16MHz       | 248KB   | 8KB    |
| [SparkFun Mega Pro Mini 3.3V](../boards/atmelavr/sparkfun_megamini.md#board-atmelavr-sparkfun-megamini)                  | External | ATMEGA2560    | 8MHz        | 252KB   | 8KB    |
| [SparkFun MicroView](../boards/atmelavr/uview.md#board-atmelavr-uview)                                                   | External | ATMEGA328P    | 16MHz       | 31.50KB | 2KB    |
| [SparkFun Pro Micro 3.3V/8MHz](../boards/atmelavr/sparkfun_promicro8.md#board-atmelavr-sparkfun-promicro8)               | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [SparkFun Pro Micro 5V/16MHz](../boards/atmelavr/sparkfun_promicro16.md#board-atmelavr-sparkfun-promicro16)              | External | ATMEGA32U4    | 16MHz       | 28KB    | 2.50KB |
| [SparkFun Qduino Mini](../boards/atmelavr/sparkfun_qduinomini.md#board-atmelavr-sparkfun-qduinomini)                     | External | ATMEGA32U4    | 8MHz        | 28KB    | 2.50KB |
| [SparkFun RedBoard](../boards/atmelavr/sparkfun_redboard.md#board-atmelavr-sparkfun-redboard)                            | External | ATMEGA328P    | 16MHz       | 31.50KB | 2KB    |
| [SparkFun Serial 7-Segment Display](../boards/atmelavr/sparkfun_serial7seg.md#board-atmelavr-sparkfun-serial7seg)        | External | ATMEGA328P    | 8MHz        | 31.50KB | 2KB    |

### SpellFoundry

| Name                                                                               | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [SpellFoundry Sleepy Pi 2](../boards/atmelavr/sleepypi.md#board-atmelavr-sleepypi) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |

### The Things Network

| Name                                                                                 | Debug    | MCU        | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [The Things Uno](../boards/atmelavr/the_things_uno.md#board-atmelavr-the-things-uno) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### Till Harbaum

| Name                                                            | Debug    | MCU        | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------|----------|------------|-------------|---------|--------|
| [ftDuino](../boards/atmelavr/ftduino.md#board-atmelavr-ftduino) | External | ATMEGA32U4 | 16MHz       | 28KB    | 2.50KB |

### TinyCircuits

| Name                                                                                               | Debug    | MCU        | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [TinyCircuits TinyDuino Processor Board](../boards/atmelavr/tinyduino.md#board-atmelavr-tinyduino) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [TinyCircuits TinyLily Mini Processor](../boards/atmelavr/tinylily.md#board-atmelavr-tinylily)     | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |

### Wicked Device

| Name                                                                                    | Debug    | MCU         | Frequency   | Flash    | RAM   |
|-----------------------------------------------------------------------------------------|----------|-------------|-------------|----------|-------|
| [Wicked Device WildFire V2](../boards/atmelavr/wildfirev2.md#board-atmelavr-wildfirev2) | External | ATMEGA1284P | 16MHz       | 120.00KB | 16KB  |
| [Wicked Device WildFire V3](../boards/atmelavr/wildfirev3.md#board-atmelavr-wildfirev3) | External | ATMEGA1284P | 16MHz       | 127KB    | 16KB  |

### Wisen

| Name                                                                               | Debug    | MCU        | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [Talk2 Whisper Node](../boards/atmelavr/whispernode.md#board-atmelavr-whispernode) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |

### makerlab.mx

| Name                                                         | Debug   | MCU           | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------|---------|---------------|-------------|---------|-------|
| [Altair](../boards/atmelavr/altair.md#board-atmelavr-altair) | No      | ATMEGA256RFR2 | 16MHz       | 248KB   | 32KB  |

### nicai-systems

| Name                                                                                                                    | Debug    | MCU         | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------|----------|-------------|-------------|---------|-------|
| [nicai-systems BOB3 coding bot](../boards/atmelavr/bob3.md#board-atmelavr-bob3)                                         | External | ATMEGA88    | 8MHz        | 8KB     | 1KB   |
| [nicai-systems NIBO 2 robot](../boards/atmelavr/nibo2.md#board-atmelavr-nibo2)                                          | External | ATMEGA128   | 16MHz       | 128KB   | 4KB   |
| [nicai-systems NIBO burger robot](../boards/atmelavr/niboburger.md#board-atmelavr-niboburger)                           | External | ATMEGA16    | 15MHz       | 16KB    | 1KB   |
| [nicai-systems NIBO burger robot with Tuning Kit](../boards/atmelavr/niboburger_1284.md#board-atmelavr-niboburger-1284) | External | ATMEGA1284P | 20MHz       | 128KB   | 16KB  |
| [nicai-systems NIBObee robot](../boards/atmelavr/nibobee.md#board-atmelavr-nibobee)                                     | External | ATMEGA16    | 15MHz       | 16KB    | 1KB   |
| [nicai-systems NIBObee robot with Tuning Kit](../boards/atmelavr/nibobee_1284.md#board-atmelavr-nibobee-1284)           | External | ATMEGA1284P | 20MHz       | 128KB   | 16KB  |

### ubIQio

| Name                                                                | Debug    | MCU        | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [ubIQio Ardhat](../boards/atmelavr/ardhat.md#board-atmelavr-ardhat) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
