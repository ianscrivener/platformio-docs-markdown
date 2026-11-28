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

<a id="platform-riscv-gap"></a>

# RISC-V GAP

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/riscv_gap](https://registry.platformio.org/platforms/platformio/riscv_gap)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/riscv_gap`

GreenWaves GAP8 IoT application processor enables the cost-effective development, deployment and autonomous operation of intelligent sensing devices that capture, analyze, classify and act on the fusion of rich data sources such as images, sounds or vibrations.

For more detailed information please visit [vendor site](https://greenwaves-technologies.com/en/gap8-product/?utm_source=platformio.org&utm_medium=docs).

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

> * [Drivers](#drivers)
> * [AutoTiler](#autotiler)
> * [Running modes](#running-modes)
>   * [Run from RAM](#run-from-ram)
>   * [Run from RAM (without any bridge interaction)](#run-from-ram-without-any-bridge-interaction)
>   * [Flash and run from RAM](#flash-and-run-from-ram)
>   * [Flash and run from Flash](#flash-and-run-from-flash)
>   * [Run from Flash](#run-from-flash)
>   * [Run from Flash (without any bridge interaction)](#run-from-flash-without-any-bridge-interaction)
> * [Uploading files to HyperFlash](#uploading-files-to-hyperflash)

### Drivers

See “Drivers” section for [FTDI Chip](../plus/debug-tools/ftdi.md#debugging-tool-ftdi) debug probe.

### AutoTiler

You need GAP8 AutoTiler library, please request it via
[support@greenwaves-technologies.com](mailto:support@greenwaves-technologies.com)

Put a library somewhere on a disk and add this folder to library path using
[build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf). For example,

> ```ini
> [env:gapuino]
> platform = riscv_gap
> board = gapuino
> framework = ...
> build_flags = -L/path/to/libtile/folder
> ```

### Running modes

GAPuino supports 2 main modes:

1. Running from RAM, `boot_mode=jtag`
2. Running from HyperFlash, `boot_mode=jtag_hyper`

A running process can be controlled through the internal upload commands:

* `load`, @TODO
* `reqloop`, @TODO
* `ioloop`, @TODO
* `start`, @TODO
* `wait`, @TODO

You can configure “boot mode” and list of upload commands using [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).
Default values are:

* `board_upload.boot_mode = jtag`
* `board_upload.commands = load reqloop ioloop start wait`

#### Run from RAM

This is a default behavior when you run “Upload” task in [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use
[PlatformIO Core (CLI)](../core/index.md#piocore) and [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command with `upload` target.

#### Run from RAM (without any bridge interaction)

* Configure build environment using [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below
  ```ini
  [env:gapuino]
  platform = riscv_gap
  board = gapuino
  framework = ...
  board_upload.commands = load start
  ```
* Run “Upload” task in [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use [PlatformIO Core (CLI)](../core/index.md#piocore) and
  [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command with `upload` target.

#### Flash and run from RAM

The same as [Uploading files to HyperFlash](#platform-riscv-gap-uploadfs).

#### Flash and run from Flash

* Configure build environment using [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below
  ```ini
  [env:gapuino]
  platform = riscv_gap
  board = gapuino
  framework = ...
  board_upload.boot_mode = jtag_hyper
  board_upload.commands = reqloop ioloop start wait
  ```
* Perform [Uploading files to HyperFlash](#platform-riscv-gap-uploadfs).

#### Run from Flash

#### NOTE
You have to perform [Uploading files to HyperFlash](#platform-riscv-gap-uploadfs) before.

* Configure build environment using [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below
  ```ini
  [env:gapuino]
  platform = riscv_gap
  board = gapuino
  framework = ...
  board_upload.boot_mode = jtag_hyper
  board_upload.commands = reqloop ioloop start wait
  ```
* Run “Upload” task in [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use [PlatformIO Core (CLI)](../core/index.md#piocore) and
  [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command with `upload` target.

#### Run from Flash (without any bridge interaction)

#### NOTE
You have to perform [Uploading files to HyperFlash](#platform-riscv-gap-uploadfs) before.

* Configure build environment using [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below
  ```ini
  [env:gapuino]
  platform = riscv_gap
  board = gapuino
  framework = ...
  board_upload.boot_mode = jtag_hyper
  board_upload.commands = start
  ```
* Run “Upload” task in [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use [PlatformIO Core (CLI)](../core/index.md#piocore) and
  [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command with `upload` target.

<a id="platform-riscv-gap-uploadfs"></a>

### Uploading files to HyperFlash

1. Create new project using [PlatformIO IDE](../integration/ide/pioide.md#pioide) or initialize project using
   [PlatformIO Core (CLI)](../core/index.md#piocore) and [pio project init](../core/userguide/project/cmd_init.md#cmd-project-init) (if you have not initialized it yet)
2. Create `data` folder (it should be on the same level as `src` folder)
   and put files here. Also, you can specify own location for
   [data_dir](../projectconf/sections/platformio/options/directory/data_dir.md#projectconf-pio-data-dir)
3. Run “Upload File System image” task in [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use [PlatformIO Core (CLI)](../core/index.md#piocore)
   and [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command with `uploadfs` target.

Examples:

* [PULP OS File System](https://github.com/pioplus/platform-riscv_gap/tree/develop/examples/gapuino-pulp-os-filesystem)

## Examples

Examples are listed from [RISC-V GAP development platform repository](https://github.com/platformio/platform-riscv_gap/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [gapuino-mbed-os-irq](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-os-irq?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-autotiler-cifar10](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-autotiler-cifar10?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-driver-hyper-flash](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-driver-hyper-flash?utm_source=platformio.org&utm_medium=docs)
* [gapuino-pulp-os-i2c-eeprom](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-pulp-os-i2c-eeprom?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-events-queue](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-events-queue?utm_source=platformio.org&utm_medium=docs)
* [gapuino-pulp-os-kernel-dma](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-pulp-os-kernel-dma?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-driver-hyper-rtc-alarm](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-driver-hyper-rtc-alarm?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-fft2d](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-fft2d?utm_source=platformio.org&utm_medium=docs)
* [gapuino-pulp-os-autotiler-bilinear-resize](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-pulp-os-autotiler-bilinear-resize?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-matadd](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-matadd?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-features-cluster-dma](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-features-cluster-dma?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-features-filesystem](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-features-filesystem?utm_source=platformio.org&utm_medium=docs)
* [gapuino-pulp-os-filesystem](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-pulp-os-filesystem?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-os-memory-pool](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-os-memory-pool?utm_source=platformio.org&utm_medium=docs)
* [gapuino-pulp-os-autotiler-cifar10](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-pulp-os-autotiler-cifar10?utm_source=platformio.org&utm_medium=docs)
* [gapuino-mbed-driver-cpp-raw-serial](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-mbed-driver-cpp-raw-serial?utm_source=platformio.org&utm_medium=docs)
* [gapuino-pulp-os-hello-world](https://github.com/platformio/platform-riscv_gap/tree/master/examples/gapuino-pulp-os-hello-world?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [On-Board Debug Tools](#on-board-debug-tools)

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

| Name                                                                   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|-------|-------------|---------|-------|
| [GAPuino GAP8](../boards/riscv_gap/gapuino.md#board-riscv-gap-gapuino) | GAP8  | 250MHz      | 64MB    | 8MB   |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-riscv_gap/releases)
of RISC-V GAP development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = riscv_gap
board = ...

; Specific version
[env:custom_stable]
platform = riscv_gap@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-riscv_gap.git
board = ...
```

## Packages

| Name                                                                                          | Description                                                     |
|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| [framework-gap_sdk](https://registry.platformio.org/tools/platformio/framework-gap_sdk)       | SDK for Greenwaves Technologies’ GAP8 IoT Application Processor |
| [tool-pulp_tools](https://registry.platformio.org/tools/platformio/tool-pulp_tools)           | Top project for building PULP development tools                 |
| [toolchain-riscv-pulp](https://registry.platformio.org/tools/platformio/toolchain-riscv-pulp) | GNU toolchain for RISC-V (PULP platform)                        |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                  | Description                                                                    |
|-------------------------------------------------------|--------------------------------------------------------------------------------|
| [Mbed](../frameworks/mbed.md#framework-mbed)          | Arm Mbed OS is a platform operating system designed for the internet of things |
| [PULP OS](../frameworks/pulp-os.md#framework-pulp-os) | SDK for Greenwaves Technologies’ GAP8 IoT Application Processor                |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### GreenWaves Technologies

| Name                                                                   | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [GAPuino GAP8](../boards/riscv_gap/gapuino.md#board-riscv-gap-gapuino) | On-board | GAP8  | 250MHz      | 64MB    | 8MB   |
