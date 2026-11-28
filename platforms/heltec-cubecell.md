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

<a id="platform-heltec-cubecell"></a>

# Heltec CubeCell

* **Registry:**
  [https://registry.platformio.org/platforms/heltecautomation/heltec-cubecell](https://registry.platformio.org/platforms/heltecautomation/heltec-cubecell)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `heltecautomation/heltec-cubecell`

Heltec CubeCell is an easy-to-use LoRa Node series brand based on a highly integrated and ultra low power SoC and the LoRa SX1262 transceiver.

For more detailed information please visit [vendor site](https://heltec.org/?utm_source=platformio.org&utm_medium=docs).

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

See [https://github.com/HelTecAutomation/platform-heltec-cubecell#configuration](https://github.com/HelTecAutomation/platform-heltec-cubecell#configuration)

## Examples

Examples are listed from [Heltec CubeCell development platform repository](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [arduino-blink](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-rgb](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples/arduino-rgb?utm_source=platformio.org&utm_medium=docs)
* [arduino-adc](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples/arduino-adc?utm_source=platformio.org&utm_medium=docs)
* [LoRa](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples/LoRa?utm_source=platformio.org&utm_medium=docs)
* [arduino-lowpower](https://github.com/HelTecAutomation/platform-heltec-cubecell/tree/master/examples/arduino-lowpower?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/HelTecAutomation/platform-heltec-cubecell/releases)
of Heltec CubeCell development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = heltec-cubecell
board = ...

; Specific version
[env:custom_stable]
platform = heltec-cubecell@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/HelTecAutomation/platform-heltec-cubecell.git
board = ...
```

## Packages

| Name                                                                                                          | Description                                            |
|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| [framework-arduinocubecell](https://registry.platformio.org/tools/heltecautomation/framework-arduinocubecell) | Arduino Wiring-based Framework for Heltec CubeCell     |
| [tool-cubecellelftool](https://registry.platformio.org/tools/heltecautomation/tool-cubecellelftool)           | CubeCell ELF tool                                      |
| [tool-cubecellflash](https://registry.platformio.org/tools/heltecautomation/tool-cubecellflash)               | CubeCell Flash tool                                    |
| [tool-cubecellflash6601](https://registry.platformio.org/tools/heltecautomation/tool-cubecellflash6601)       | CubeCell Flash tool for ASR6601                        |
| [toolchain-gccarmnoneeabi](https://registry.platformio.org/tools/platformio/toolchain-gccarmnoneeabi)         | GNU toolchain for Arm Cortex-M and Cortex-R processors |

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

### Heltec

| Name                                                                                                                                                               | Debug   | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Heltec CubeCell Capsule Solar Sensor (HTCC-AC02)](../boards/heltec-cubecell/cubecell_capsule_solar_sensor.md#board-heltec-cubecell-cubecell-capsule-solar-sensor) | No      | ASR6051 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-1/2AA Node (HTCC-AB02A)](../boards/heltec-cubecell/cubecell_node.md#board-heltec-cubecell-cubecell-node)                                          | No      | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Board (HTCC-AB01)](../boards/heltec-cubecell/cubecell_board.md#board-heltec-cubecell-cubecell-board)                                              | No      | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Board PRO (HTCC-AB03)](../boards/heltec-cubecell/cubecell_board_pro.md#board-heltec-cubecell-cubecell-board-pro)                                  | No      | ASR6601 | 48MHz       | 224KB   | 224KB |
| [Heltec CubeCell-Board Plus (HTCC-AB02)](../boards/heltec-cubecell/cubecell_board_plus.md#board-heltec-cubecell-cubecell-board-plus)                               | No      | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Board-V2 (HTCC-AB01-V2)](../boards/heltec-cubecell/cubecell_board_v2.md#board-heltec-cubecell-cubecell-board-v2)                                  | No      | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Capsule (HTCC-AC01)](../boards/heltec-cubecell/cubecell_capsule.md#board-heltec-cubecell-cubecell-capsule)                                        | No      | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-GPS (HTCC-AB02S)](../boards/heltec-cubecell/cubecell_gps.md#board-heltec-cubecell-cubecell-gps)                                                   | No      | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Module (HTCC-AM01)](../boards/heltec-cubecell/cubecell_module.md#board-heltec-cubecell-cubecell-module)                                           | No      | ASR6501 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Module Plus (HTCC-AM02)](../boards/heltec-cubecell/cubecell_module_plus.md#board-heltec-cubecell-cubecell-module-plus)                            | No      | ASR6502 | 48MHz       | 128KB   | 16KB  |
| [Heltec CubeCell-Module-V2 (HTCC-AM01-V2)](../boards/heltec-cubecell/cubecell_module_v2.md#board-heltec-cubecell-cubecell-module-v2)                               | No      | ASR6501 | 48MHz       | 128KB   | 16KB  |
