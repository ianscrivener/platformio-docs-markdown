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

<a id="platform-intel-arc32"></a>

# Intel ARC32

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/intel_arc32](https://registry.platformio.org/platforms/platformio/intel_arc32)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/intel_arc32`

ARC embedded processors are a family of 32-bit CPUs that are widely used in SoC devices for storage, home, mobile, automotive, and Internet of Things applications.

For more detailed information please visit [vendor site](http://www.intel.com/content/www/us/en/wearables/wearable-soc.html?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Frameworks](#frameworks)
> * [Boards](#boards)

## Examples

Examples are listed from [Intel ARC32 development platform repository](https://github.com/platformio/platform-intel_arc32/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [arduino-curie-imu](https://github.com/platformio/platform-intel_arc32/tree/master/examples/arduino-curie-imu?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-intel_arc32/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [arduino-internal-libs](https://github.com/platformio/platform-intel_arc32/tree/master/examples/arduino-internal-libs?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-intel_arc32/releases)
of Intel ARC32 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = intel_arc32
board = ...

; Specific version
[env:custom_stable]
platform = intel_arc32@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-intel_arc32.git
board = ...
```

## Packages

| Name                                                                                              | Description                                          |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------|
| [framework-arduinointel](https://registry.platformio.org/tools/platformio/framework-arduinointel) | Arduino Wiring-based Framework Intel ARC32 processor |
| [tool-arduino101load](https://registry.platformio.org/tools/platformio/tool-arduino101load)       | Genuino101 uploader tool                             |
| [toolchain-intelarc32](https://registry.platformio.org/tools/platformio/toolchain-intelarc32)     | GCC for Intel ARC processor                          |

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

### Intel

| Name                                                                                    | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Arduino/Genuino 101](../boards/intel_arc32/genuino101.md#board-intel-arc32-genuino101) | No      | ARCV2EM | 32MHz       | 152KB   | 80KB  |
