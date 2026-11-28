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

<a id="platform-lattice-ice40"></a>

# Lattice iCE40

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/lattice_ice40](https://registry.platformio.org/platforms/platformio/lattice_ice40)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/lattice_ice40`

The iCE40 family of ultra-low power, non-volatile FPGAs has five devices with densities ranging from 384 to 7680 Look-Up Tables (LUTs). In addition to LUT-based,low-cost programmable logic, these devices feature Embedded Block RAM (EBR), Non-volatile Configuration Memory (NVCM) and Phase Locked Loops (PLLs). These features allow the devices to be used in low-cost, high-volume consumer and system applications.

For more detailed information please visit [vendor site](http://www.latticesemi.com/Products/FPGAandCPLD/iCE40.aspx?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Boards](#boards)

## Examples

Examples are listed from [Lattice iCE40 development platform repository](https://github.com/platformio/platform-lattice_ice40/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [leds](https://github.com/platformio/platform-lattice_ice40/tree/master/examples/leds?utm_source=platformio.org&utm_medium=docs)
* [counter](https://github.com/platformio/platform-lattice_ice40/tree/master/examples/counter?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-lattice_ice40/releases)
of Lattice iCE40 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = lattice_ice40
board = ...

; Specific version
[env:custom_stable]
platform = lattice_ice40@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-lattice_ice40.git
board = ...
```

## Packages

| Name                                                                                      | Description                                                        |
|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| [toolchain-icestorm](https://registry.platformio.org/tools/platformio/toolchain-icestorm) | Tools for analyzing and creating bitstream files for FPGA IceStorm |
| [toolchain-iverilog](https://registry.platformio.org/tools/platformio/toolchain-iverilog) | Verilog simulation and synthesis tool                              |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### FPGAwars

| Name                                                                                 | Debug   | MCU              | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|---------|------------------|-------------|---------|-------|
| [IceZUM Alhambra FPGA](../boards/lattice_ice40/icezum.md#board-lattice-ice40-icezum) | No      | ICE40-HX1K-TQ144 | 12MHz       | 32KB    | 32KB  |

### Lattice

| Name                                                                                                     | Debug   | MCU              | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|---------|------------------|-------------|---------|-------|
| [Lattice iCEstick FPGA Evaluation Kit](../boards/lattice_ice40/icestick.md#board-lattice-ice40-icestick) | No      | ICE40-HX1K-TQ144 | 12MHz       | 32KB    | 32KB  |
