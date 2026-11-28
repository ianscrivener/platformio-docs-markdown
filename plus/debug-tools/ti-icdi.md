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

<a id="debugging-tool-ti-icdi"></a>

# TI-ICDI

Tiva™ C Series evaluation and reference design kits provide an integrated
In-Circuit Debug Interface (ICDI) which allows programming and debugging of
the onboard C Series microcontroller.
Official reference can be found [here](http://www.ti.com/tool/stellaris_icdi_drivers?utm_source=platformio&utm_medium=docs).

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
debug_tool = ti-icdi
```

If you would like to use this tool for firmware uploading, please change
upload protocol:

```ini
[env:myenv]
platform = ...
board = ...
debug_tool = ti-icdi
upload_protocol = ti-icdi
```

More options:

* [Debugging options](../../projectconf/sections/env/options/debug/index.md#projectconf-section-env-debug)
* [Upload options](../../projectconf/sections/env/options/upload/index.md#projectconf-section-env-upload)

## Drivers

* **Windows:**
  Please “USB Driver Installation” guide for your board.
* **Mac:**
  Not required.
* **Linux:**
  Please install “udev” rules [99-platformio-udev.rules](../../core/installation/udev-rules.md#platformio-udev-rules). If you already installed
  them before, please check that your rules are up-to-date or repeat steps.

<!-- begin_platforms -->

## Platforms

| Name                                                 | Description                                                                                                                                                                                                                                                                |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [TI TIVA](../../platforms/titiva.md#platform-titiva) | Texas Instruments TM4C12x MCUs offer the industrys most popular ARM Cortex-M4 core with scalable memory and package options, unparalleled connectivity peripherals, advanced application functions, industry-leading analog integration, and extensive software solutions. |

## Frameworks

| Name                                                              | Description                                                                                                                                                                                                                      |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../../frameworks/arduino.md#framework-arduino)          | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [LibOpenCM3](../../frameworks/libopencm3.md#framework-libopencm3) | The libopencm3 project aims to create an open-source firmware library for various ARM Cortex-M microcontrollers.                                                                                                                 |

## Boards

#### NOTE
For more detailed `board` information please scroll tables below by horizontal.

| Name                                                                                                             | Platform                                             | Debug    | MCU             | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------|-----------------|-------------|---------|-------|
| [TI LaunchPad (Stellaris) w/ lm4f120 (80MHz)](../../boards/titiva/lplm4f120h5qr.md#board-titiva-lplm4f120h5qr)   | [TI TIVA](../../platforms/titiva.md#platform-titiva) | On-board | LPLM4F120H5QR   | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c123 (80MHz)](../../boards/titiva/lptm4c123gh6pm.md#board-titiva-lptm4c123gh6pm)    | [TI TIVA](../../platforms/titiva.md#platform-titiva) | On-board | LPTM4C123GH6PM  | 80MHz       | 256KB   | 32KB  |
| [TI LaunchPad (Tiva C) w/ tm4c129 (120MHz)](../../boards/titiva/lptm4c1294ncpdt.md#board-titiva-lptm4c1294ncpdt) | [TI TIVA](../../platforms/titiva.md#platform-titiva) | On-board | LPTM4C1294NCPDT | 120MHz      | 1MB     | 256KB |
