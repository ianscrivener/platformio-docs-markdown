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

<a id="debugging-tool-avr-stub"></a>

# avr-stub

avr-stub is a source level debugger based on GDB stub mechanism. It works with ATmega328
and Arduino Mega microcontrollers without an external programmer. The official reference
can be found [here](https://github.com/jdolinay/avr_debug/?utm_source=platformio&utm_medium=docs).

> ##### Contents
> 
> * [Configuration](#configuration)
> * [Breakpoint modes](#breakpoint-modes)
> * [Debugger limitations](#debugger-limitations)
> * [Platforms](#platforms)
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

In a nutshell, avr-stub is a piece of software (stub) that is added to your
application and communicates with PlatformIO when a debug session is running. It
requires several additional configuration steps in order to use it as a debug tool. To
use avr-stub, the following settings in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf):

```ini
[env:myenv]
platform = atmelavr
board = ...

debug_tool = avr-stub
debug_port = SERIAL_PORT

; GDB stub implementation
lib_deps =
    jdolinay/avr-debugger @ ~1.4
```

Where the value in [debug_port](../../projectconf/sections/env/options/debug/debug_port.md#projectconf-debug-port) is a serial port connected to your
board and `jdolinay/avr-debugger` is a special library that implements the GDB stub.

In order to enable the GDB stub in your application, a call to the special function
`debug_init` must be added at the beginning of your application. For example, with
the Arduino framework it might look like this:

```cpp
#include "Arduino.h"
#include "avr8-stub.h"
#include "app_api.h" // only needed with flash breakpoints

void setup()
{
  // initialize GDB stub
  debug_init();
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```

#### WARNING
If your program doesn’t stop on a breakpoint, try specifying an explicit breakpoint
directly in the code using the `breakpoint` function:

```cpp
...

void loop()
{
  breakpoint();
  digitalWrite(LED_BUILTIN, HIGH);
  delay(300);
  digitalWrite(LED_BUILTIN, LOW);
  delay(100);
}

...
```

## Breakpoint modes

The avr-stub tool supports the following three breakpoint modes:

| Description                                                                                                                                                           | AVR8_BREAKPOINT_MODE   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| FLASH breakpoint mode, which works only with atmega328 based boards and<br/>requires a special bootloader                                                             | `0`                    |
| RAM breakpoint mode, the default mode which works out of the box with all<br/>atmega328, atmega1280, and atmega2560 based boards                                      | `1`                    |
| FLASH breakpoint mode through Optiboot, which works with all atmega328,<br/>atmega1280, and atmega2560 based boards and requires the version 8 of the<br/>bootloader. | `2`                    |

To switch between modes, specify a special macro definition `AVR8_BREAKPOINT_MODE`
with the appropriate value from the table above, for example:

```ini
[env:myenv]
platform = atmelavr
board = uno

; Set breakpoint mode
build_flags =
  -DAVR8_BREAKPOINT_MODE=2

debug_tool = avr-stub
debug_port = SERIAL_PORT

lib_deps =
    jdolinay/avr-debugger @ ~1.4
```

## Debugger limitations

- One external interrupt pin must be reserved for the debugger.
- Any part of your application that uses the UART module (e.g. Arduino Serial class)
  cannot be used in your program together with the debugger.
- When using flash breakpoints the watchdog cannot be used.

More detailed information can be found in the `Important limitations of the debugger`
section in [the official documentation](https://github.com/jdolinay/avr_debug/blob/master/doc/avr_debug.pdf).

<!-- begin_platforms -->

## Platforms

| Name                                                       | Description                                                                                                                                                                                                                                                                |
|------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | Atmel AVR 8-bit MCUs deliver a unique combination of performance, power efficiency and design flexibility. Optimized to speed time to market-and easily adapt to new ones-they are based on the industry’s most code-efficient architecture for C and assembly programming |

## Frameworks

| Name                                                     | Description                                                                                                                                                                                                                      |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino) | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                                           | Platform                                                   | Debug    | MCU        | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|----------|------------|-------------|---------|-------|
| [ATmega1280](../../boards/atmelavr/ATmega1280.md#board-atmelavr-atmega1280)                                                    | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1280 | 16MHz       | 128KB   | 8KB   |
| [ATmega2560](../../boards/atmelavr/ATmega2560.md#board-atmelavr-atmega2560)                                                    | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 256KB   | 8KB   |
| [ATmega328](../../boards/atmelavr/ATmega328.md#board-atmelavr-atmega328)                                                       | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328  | 16MHz       | 32KB    | 2KB   |
| [ATmega328P/PA](../../boards/atmelavr/ATmega328P.md#board-atmelavr-atmega328p)                                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 32KB    | 2KB   |
| [Adafruit Feather 328P](../../boards/atmelavr/feather328p.md#board-atmelavr-feather328p)                                       | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [Adafruit Metro](../../boards/atmelavr/metro.md#board-atmelavr-metro)                                                          | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Adafruit Pro Trinket 3V/12MHz (FTDI)](../../boards/atmelavr/protrinket3ftdi.md#board-atmelavr-protrinket3ftdi)                | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 12MHz       | 28KB    | 2KB   |
| [Adafruit Pro Trinket 5V/16MHz (FTDI)](../../boards/atmelavr/protrinket5ftdi.md#board-atmelavr-protrinket5ftdi)                | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 28KB    | 2KB   |
| [Alorium Hinj](../../boards/atmelavr/alorium_hinj.md#board-atmelavr-alorium-hinj)                                              | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Alorium Sno](../../boards/atmelavr/alorium_sno.md#board-atmelavr-alorium-sno)                                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Alorium XLR8](../../boards/atmelavr/alorium_xlr8.md#board-atmelavr-alorium-xlr8)                                              | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Anarduino MiniWireless](../../boards/atmelavr/miniwireless.md#board-atmelavr-miniwireless)                                    | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Arduino BT ATmega328](../../boards/atmelavr/btatmega328.md#board-atmelavr-btatmega328)                                        | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 28KB    | 2KB   |
| [Arduino Duemilanove or Diecimila ATmega328](../../boards/atmelavr/diecimilaatmega328.md#board-atmelavr-diecimilaatmega328)    | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |
| [Arduino Ethernet](../../boards/atmelavr/ethernet.md#board-atmelavr-ethernet)                                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Arduino Fio](../../boards/atmelavr/fio.md#board-atmelavr-fio)                                                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [Arduino LilyPad ATmega328](../../boards/atmelavr/lilypadatmega328.md#board-atmelavr-lilypadatmega328)                         | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [Arduino Mega ADK](../../boards/atmelavr/megaADK.md#board-atmelavr-megaadk)                                                    | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Arduino Mega or Mega 2560 ATmega1280](../../boards/atmelavr/megaatmega1280.md#board-atmelavr-megaatmega1280)                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA1280 | 16MHz       | 124KB   | 8KB   |
| [Arduino Mega or Mega 2560 ATmega2560 (Mega 2560)](../../boards/atmelavr/megaatmega2560.md#board-atmelavr-megaatmega2560)      | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Arduino Mini ATmega328](../../boards/atmelavr/miniatmega328.md#board-atmelavr-miniatmega328)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 28KB    | 2KB   |
| [Arduino Nano ATmega328](../../boards/atmelavr/nanoatmega328.md#board-atmelavr-nanoatmega328)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |
| [Arduino Nano ATmega328 (New Bootloader)](../../boards/atmelavr/nanoatmega328new.md#board-atmelavr-nanoatmega328new)           | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |
| [Arduino Pro or Pro Mini ATmega328 (3.3V, 8 MHz)](../../boards/atmelavr/pro8MHzatmega328.md#board-atmelavr-pro8mhzatmega328)   | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [Arduino Pro or Pro Mini ATmega328 (5V, 16 MHz)](../../boards/atmelavr/pro16MHzatmega328.md#board-atmelavr-pro16mhzatmega328)  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |
| [Arduino Uno](../../boards/atmelavr/uno.md#board-atmelavr-uno)                                                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Arduino Uno Mini](../../boards/atmelavr/uno_mini.md#board-atmelavr-uno-mini)                                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [BQ ZUM BT-328](../../boards/atmelavr/zumbt328.md#board-atmelavr-zumbt328)                                                     | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 28KB    | 2KB   |
| [BitWizard Raspduino](../../boards/atmelavr/raspduino.md#board-atmelavr-raspduino)                                             | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |
| [Controllino Maxi](../../boards/atmelavr/controllino_maxi.md#board-atmelavr-controllino-maxi)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Maxi Automation](../../boards/atmelavr/controllino_maxi_automation.md#board-atmelavr-controllino-maxi-automation) | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Mega](../../boards/atmelavr/controllino_mega.md#board-atmelavr-controllino-mega)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [Controllino Mini](../../boards/atmelavr/controllino_mini.md#board-atmelavr-controllino-mini)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [FYSETC F6 V1.3](../../boards/atmelavr/fysetc_f6_13.md#board-atmelavr-fysetc-f6-13)                                            | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB   |
| [LightBlue Bean](../../boards/atmelavr/lightblue-bean.md#board-atmelavr-lightblue-bean)                                        | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [LightBlue Bean+](../../boards/atmelavr/lightblue-beanplus.md#board-atmelavr-lightblue-beanplus)                               | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [LowPowerLab MightyHat](../../boards/atmelavr/mightyhat.md#board-atmelavr-mightyhat)                                           | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31KB    | 2KB   |
| [LowPowerLab Moteino](../../boards/atmelavr/moteino.md#board-atmelavr-moteino)                                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [LowPowerLab Moteino (8Mhz)](../../boards/atmelavr/moteino8mhz.md#board-atmelavr-moteino8mhz)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [Microduino Core (Atmega328P@16M,5V)](../../boards/atmelavr/328p16m.md#board-atmelavr-328p16m)                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [Microduino Core (Atmega328P@8M,3.3V)](../../boards/atmelavr/328p8m.md#board-atmelavr-328p8m)                                  | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [OpenEnergyMonitor emonPi](../../boards/atmelavr/emonpi.md#board-atmelavr-emonpi)                                              | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 30KB    | 2KB   |
| [PanStamp AVR](../../boards/atmelavr/panStampAVR.md#board-atmelavr-panstampavr)                                                | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [Prusa RAMBo](../../boards/atmelavr/prusa_rambo.md#board-atmelavr-prusa-rambo)                                                 | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB   |
| [RepRap RAMBo](../../boards/atmelavr/reprap_rambo.md#board-atmelavr-reprap-rambo)                                              | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 252KB   | 8KB   |
| [SODAQ Moja](../../boards/atmelavr/sodaq_moja.md#board-atmelavr-sodaq-moja)                                                    | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [Seeeduino](../../boards/atmelavr/seeeduino.md#board-atmelavr-seeeduino)                                                       | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [SparkFun Digital Sandbox](../../boards/atmelavr/sparkfun_digitalsandbox.md#board-atmelavr-sparkfun-digitalsandbox)            | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [SparkFun Mega Pro 3.3V/8MHz](../../boards/atmelavr/sparkfun_megapro8MHz.md#board-atmelavr-sparkfun-megapro8mhz)               | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 8MHz        | 252KB   | 8KB   |
| [SparkFun Mega Pro 5V/16MHz](../../boards/atmelavr/sparkfun_megapro16MHz.md#board-atmelavr-sparkfun-megapro16mhz)              | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 16MHz       | 248KB   | 8KB   |
| [SparkFun Mega Pro Mini 3.3V](../../boards/atmelavr/sparkfun_megamini.md#board-atmelavr-sparkfun-megamini)                     | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA2560 | 8MHz        | 252KB   | 8KB   |
| [SparkFun MicroView](../../boards/atmelavr/uview.md#board-atmelavr-uview)                                                      | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [SparkFun RedBoard](../../boards/atmelavr/sparkfun_redboard.md#board-atmelavr-sparkfun-redboard)                               | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [SparkFun Serial 7-Segment Display](../../boards/atmelavr/sparkfun_serial7seg.md#board-atmelavr-sparkfun-serial7seg)           | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 31.50KB | 2KB   |
| [SpellFoundry Sleepy Pi 2](../../boards/atmelavr/sleepypi.md#board-atmelavr-sleepypi)                                          | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [Talk2 Whisper Node](../../boards/atmelavr/whispernode.md#board-atmelavr-whispernode)                                          | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
| [TinyCircuits TinyDuino Processor Board](../../boards/atmelavr/tinyduino.md#board-atmelavr-tinyduino)                          | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [TinyCircuits TinyLily Mini Processor](../../boards/atmelavr/tinylily.md#board-atmelavr-tinylily)                              | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 8MHz        | 30KB    | 2KB   |
| [ubIQio Ardhat](../../boards/atmelavr/ardhat.md#board-atmelavr-ardhat)                                                         | [Atmel AVR](../../platforms/atmelavr.md#platform-atmelavr) | External | ATMEGA328P | 16MHz       | 31.50KB | 2KB   |
