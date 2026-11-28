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

<a id="platform-intel-mcs51"></a>

# Intel MCS-51 (8051)

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/intel_mcs51](https://registry.platformio.org/platforms/platformio/intel_mcs51)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/intel_mcs51`

The Intel MCS-51 (commonly termed 8051) is an internally Harvard architecture, complex instruction set computer (CISC) instruction set, single chip microcontroller (uC) series developed by Intel in 1980 for use in embedded systems.

For more detailed information please visit [vendor site](https://en.wikipedia.org/wiki/Intel_MCS-51?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)
> * [Boards](#boards)

## Examples

Examples are listed from [Intel MCS-51 (8051) development platform repository](https://github.com/platformio/platform-intel_mcs51/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [anymcu-blink](https://github.com/platformio/platform-intel_mcs51/tree/master/examples/anymcu-blink?utm_source=platformio.org&utm_medium=docs)
* [stc-header](https://github.com/platformio/platform-intel_mcs51/tree/master/examples/stc-header?utm_source=platformio.org&utm_medium=docs)
* [assembly-blink](https://github.com/platformio/platform-intel_mcs51/tree/master/examples/assembly-blink?utm_source=platformio.org&utm_medium=docs)
* [native-blink](https://github.com/platformio/platform-intel_mcs51/tree/master/examples/native-blink?utm_source=platformio.org&utm_medium=docs)
* [anymcu-header](https://github.com/platformio/platform-intel_mcs51/tree/master/examples/anymcu-header?utm_source=platformio.org&utm_medium=docs)
* [stc-blink](https://github.com/platformio/platform-intel_mcs51/tree/master/examples/stc-blink?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-intel_mcs51/releases)
of Intel MCS-51 (8051) development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = intel_mcs51
board = ...

; Specific version
[env:custom_stable]
platform = intel_mcs51@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-intel_mcs51.git
board = ...
```

## Packages

| Name                                                                                | Description                        |
|-------------------------------------------------------------------------------------|------------------------------------|
| [tool-stcgal](https://registry.platformio.org/tools/platformio/tool-stcgal)         | Open Source STC MCU ISP flash tool |
| [tool-vnproch55x](https://registry.platformio.org/tools/platformio/tool-vnproch55x) | CH55X Programming software         |
| [toolchain-sdcc](https://registry.platformio.org/tools/platformio/toolchain-sdcc)   | Small Device C compiler suite      |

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

### Intel & Licensees

| Name                                                                               | Debug   |   MCU | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Generic 8051](../boards/intel_mcs51/Generic8051.md#board-intel-mcs51-generic8051) | No      |  8051 | 11MHz       | 4KB     | 128B  |

### Intel & licensees

| Name                                                                               | Debug   |   MCU | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Generic 8052](../boards/intel_mcs51/Generic8052.md#board-intel-mcs51-generic8052) | No      |  8052 | 11MHz       | 8KB     | 256B  |

### Microchip & Atmel

| Name                                                                          | Debug   | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|---------|---------|-------------|---------|-------|
| [Generic AT89S51](../boards/intel_mcs51/AT89S51.md#board-intel-mcs51-at89s51) | No      | AT89S51 | 11MHz       | 4KB     | 128B  |
| [Generic AT89S52](../boards/intel_mcs51/AT89S52.md#board-intel-mcs51-at89s52) | No      | AT89S52 | 11MHz       | 8KB     | 256B  |

### Nuvoton

| Name                                                                                | Debug   | MCU       | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------------------|---------|-----------|-------------|---------|--------|
| [Generic ML51BB9AE](../boards/intel_mcs51/ML51BB9AE.md#board-intel-mcs51-ml51bb9ae) | No      | ML51BB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML51DB9AE](../boards/intel_mcs51/ML51DB9AE.md#board-intel-mcs51-ml51db9ae) | No      | ML51DB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML51EB9AE](../boards/intel_mcs51/ML51EB9AE.md#board-intel-mcs51-ml51eb9ae) | No      | ML51EB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML51EC0AE](../boards/intel_mcs51/ML51EC0AE.md#board-intel-mcs51-ml51ec0ae) | No      | ML51EC0AE | 24MHz       | 32KB    | 2.25KB |
| [Generic ML51FB9AE](../boards/intel_mcs51/ML51FB9AE.md#board-intel-mcs51-ml51fb9ae) | No      | ML51FB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML51LD1AE](../boards/intel_mcs51/ML51LD1AE.md#board-intel-mcs51-ml51ld1ae) | No      | ML51LD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML51OB9AE](../boards/intel_mcs51/ML51OB9AE.md#board-intel-mcs51-ml51ob9ae) | No      | ML51OB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML51PB9AE](../boards/intel_mcs51/ML51PB9AE.md#board-intel-mcs51-ml51pb9ae) | No      | ML51PB9AE | 24MHz       | 16KB    | 2.25KB |
| [Generic ML51PC0AE](../boards/intel_mcs51/ML51PC0AE.md#board-intel-mcs51-ml51pc0ae) | No      | ML51PC0AE | 24MHz       | 32KB    | 2.25KB |
| [Generic ML51SD1AE](../boards/intel_mcs51/ML51SD1AE.md#board-intel-mcs51-ml51sd1ae) | No      | ML51SD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML51TB9AE](../boards/intel_mcs51/ML51TB9AE.md#board-intel-mcs51-ml51tb9ae) | No      | ML51TB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML51TC0AE](../boards/intel_mcs51/ML51TC0AE.md#board-intel-mcs51-ml51tc0ae) | No      | ML51TC0AE | 24MHz       | 32KB    | 2.25KB |
| [Generic ML51TC1AE](../boards/intel_mcs51/ML51TC1AE.md#board-intel-mcs51-ml51tc1ae) | No      | ML51TC1AE | 24MHz       | 32KB    | 2.25KB |
| [Generic ML51TD1AE](../boards/intel_mcs51/ML51TD1AE.md#board-intel-mcs51-ml51td1ae) | No      | ML51TD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML51UB9AE](../boards/intel_mcs51/ML51UB9AE.md#board-intel-mcs51-ml51ub9ae) | No      | ML51UB9AE | 24MHz       | 16KB    | 2.25KB |
| [Generic ML51UC0AE](../boards/intel_mcs51/ML51UC0AE.md#board-intel-mcs51-ml51uc0ae) | No      | ML51UC0AE | 24MHz       | 32KB    | 2.25KB |
| [Generic ML51XB9AE](../boards/intel_mcs51/ML51XB9AE.md#board-intel-mcs51-ml51xb9ae) | No      | ML51XB9AE | 24MHz       | 16KB    | 1.25KB |
| [Generic ML54LD1AE](../boards/intel_mcs51/ML54LD1AE.md#board-intel-mcs51-ml54ld1ae) | No      | ML54LD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML54MD1AE](../boards/intel_mcs51/ML54MD1AE.md#board-intel-mcs51-ml54md1ae) | No      | ML54MD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML54SD1AE](../boards/intel_mcs51/ML54SD1AE.md#board-intel-mcs51-ml54sd1ae) | No      | ML54SD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML56LD1AE](../boards/intel_mcs51/ML56LD1AE.md#board-intel-mcs51-ml56ld1ae) | No      | ML56LD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML56MD1AE](../boards/intel_mcs51/ML56MD1AE.md#board-intel-mcs51-ml56md1ae) | No      | ML56MD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic ML56SD1AE](../boards/intel_mcs51/ML56SD1AE.md#board-intel-mcs51-ml56sd1ae) | No      | ML56SD1AE | 24MHz       | 64KB    | 4.25KB |
| [Generic MS51BA9AE](../boards/intel_mcs51/MS51BA9AE.md#board-intel-mcs51-ms51ba9ae) | No      | MS51BA9AE | 16MHz       | 8KB     | 1.25KB |
| [Generic MS51DA9AE](../boards/intel_mcs51/MS51DA9AE.md#board-intel-mcs51-ms51da9ae) | No      | MS51DA9AE | 16MHz       | 8KB     | 1.25KB |
| [Generic MS51EC0AE](../boards/intel_mcs51/MS51EC0AE.md#board-intel-mcs51-ms51ec0ae) | No      | MS51EC0AE | 16MHz       | 32KB    | 2.25KB |
| [Generic MS51FB9AE](../boards/intel_mcs51/MS51FB9AE.md#board-intel-mcs51-ms51fb9ae) | No      | MS51FB9AE | 16MHz       | 16KB    | 1.25KB |
| [Generic MS51FC0AE](../boards/intel_mcs51/MS51FC0AE.md#board-intel-mcs51-ms51fc0ae) | No      | MS51FC0AE | 16MHz       | 32KB    | 2.25KB |
| [Generic MS51IA9AE](../boards/intel_mcs51/MS51IA9AE.md#board-intel-mcs51-ms51ia9ae) | No      | MS51IA9AE | 16MHz       | 8KB     | 1.25KB |
| [Generic MS51PC0AE](../boards/intel_mcs51/MS51PC0AE.md#board-intel-mcs51-ms51pc0ae) | No      | MS51PC0AE | 16MHz       | 32KB    | 2.25KB |
| [Generic MS51TC0AE](../boards/intel_mcs51/MS51TC0AE.md#board-intel-mcs51-ms51tc0ae) | No      | MS51TC0AE | 16MHz       | 32KB    | 2.25KB |
| [Generic MS51XB9AE](../boards/intel_mcs51/MS51XB9AE.md#board-intel-mcs51-ms51xb9ae) | No      | MS51XB9AE | 16MHz       | 16KB    | 1.25KB |
| [Generic MS51XB9BE](../boards/intel_mcs51/MS51XB9BE.md#board-intel-mcs51-ms51xb9be) | No      | MS51XB9BE | 16MHz       | 16KB    | 1.25KB |
| [Generic MS51XC0BE](../boards/intel_mcs51/MS51XC0BE.md#board-intel-mcs51-ms51xc0be) | No      | MS51XC0BE | 16MHz       | 32KB    | 2.25KB |
| [Generic N76E003](../boards/intel_mcs51/N76E003.md#board-intel-mcs51-n76e003)       | No      | N76E003   | 16MHz       | 18KB    | 1KB    |
| [Generic N76E616](../boards/intel_mcs51/N76E616.md#board-intel-mcs51-n76e616)       | No      | N76E616   | 11MHz       | 18KB    | 512B   |
| [Generic N76E885](../boards/intel_mcs51/N76E885.md#board-intel-mcs51-n76e885)       | No      | N76E885   | 22MHz       | 18KB    | 512B   |
| [Generic N78E055](../boards/intel_mcs51/N78E055.md#board-intel-mcs51-n78e055)       | No      | N78E055   | 22MHz       | 16KB    | 1.25KB |
| [Generic N78E059](../boards/intel_mcs51/N78E059.md#board-intel-mcs51-n78e059)       | No      | N78E059   | 22MHz       | 32KB    | 1.25KB |
| [Generic N78E366](../boards/intel_mcs51/N78E366.md#board-intel-mcs51-n78e366)       | No      | N78E366   | 22MHz       | 64KB    | 1.25KB |
| [Generic N78E517](../boards/intel_mcs51/N78E517.md#board-intel-mcs51-n78e517)       | No      | N78E517   | 22MHz       | 64KB    | 1.25KB |
| [Generic N79E352](../boards/intel_mcs51/N79E352.md#board-intel-mcs51-n79e352)       | No      | N79E352   | 22MHz       | 8KB     | 256B   |
| [Generic N79E715](../boards/intel_mcs51/N79E715.md#board-intel-mcs51-n79e715)       | No      | N79E715   | 22MHz       | 16KB    | 512B   |
| [Generic N79E813](../boards/intel_mcs51/N79E813.md#board-intel-mcs51-n79e813)       | No      | N79E813   | 22MHz       | 4KB     | 512B   |
| [Generic N79E8132](../boards/intel_mcs51/N79E8132.md#board-intel-mcs51-n79e8132)    | No      | N79E8132  | 22MHz       | 4KB     | 512B   |
| [Generic N79E814](../boards/intel_mcs51/N79E814.md#board-intel-mcs51-n79e814)       | No      | N79E814   | 22MHz       | 8KB     | 512B   |
| [Generic N79E815](../boards/intel_mcs51/N79E815.md#board-intel-mcs51-n79e815)       | No      | N79E815   | 22MHz       | 16KB    | 512B   |
| [Generic N79E822](../boards/intel_mcs51/N79E822.md#board-intel-mcs51-n79e822)       | No      | N79E822   | 6MHz        | 2KB     | 256B   |
| [Generic N79E823](../boards/intel_mcs51/N79E823.md#board-intel-mcs51-n79e823)       | No      | N79E823   | 6MHz        | 4KB     | 256B   |
| [Generic N79E824](../boards/intel_mcs51/N79E824.md#board-intel-mcs51-n79e824)       | No      | N79E824   | 6MHz        | 8KB     | 256B   |
| [Generic N79E825](../boards/intel_mcs51/N79E825.md#board-intel-mcs51-n79e825)       | No      | N79E825   | 6MHz        | 16KB    | 256B   |
| [Generic N79E843](../boards/intel_mcs51/N79E843.md#board-intel-mcs51-n79e843)       | No      | N79E843   | 22MHz       | 4KB     | 512B   |
| [Generic N79E8432](../boards/intel_mcs51/N79E8432.md#board-intel-mcs51-n79e8432)    | No      | N79E8432  | 22MHz       | 4KB     | 512B   |
| [Generic N79E844](../boards/intel_mcs51/N79E844.md#board-intel-mcs51-n79e844)       | No      | N79E844   | 22MHz       | 8KB     | 512B   |
| [Generic N79E845](../boards/intel_mcs51/N79E845.md#board-intel-mcs51-n79e845)       | No      | N79E845   | 22MHz       | 16KB    | 512B   |
| [Generic N79E854](../boards/intel_mcs51/N79E854.md#board-intel-mcs51-n79e854)       | No      | N79E854   | 22MHz       | 8KB     | 512B   |
| [Generic N79E855](../boards/intel_mcs51/N79E855.md#board-intel-mcs51-n79e855)       | No      | N79E855   | 22MHz       | 16KB    | 512B   |
| [Generic N79E875](../boards/intel_mcs51/N79E875.md#board-intel-mcs51-n79e875)       | No      | N79E875   | 22MHz       | 16KB    | 512B   |
| [Generic W79E2051](../boards/intel_mcs51/W79E2051.md#board-intel-mcs51-w79e2051)    | No      | W79E2051  | 22MHz       | 2KB     | 256B   |
| [Generic W79E4051](../boards/intel_mcs51/W79E4051.md#board-intel-mcs51-w79e4051)    | No      | W79E4051  | 22MHz       | 4KB     | 256B   |
| [Generic W79E632](../boards/intel_mcs51/W79E632.md#board-intel-mcs51-w79e632)       | No      | W79E632   | 11MHz       | 64KB    | 1.25KB |
| [Generic W79E633](../boards/intel_mcs51/W79E633.md#board-intel-mcs51-w79e633)       | No      | W79E633   | 22MHz       | 64KB    | 1.25KB |
| [Generic W79E658](../boards/intel_mcs51/W79E658.md#board-intel-mcs51-w79e658)       | No      | W79E658   | 22MHz       | 64KB    | 1.25KB |
| [Generic W79E659](../boards/intel_mcs51/W79E659.md#board-intel-mcs51-w79e659)       | No      | W79E659   | 22MHz       | 32KB    | 1.25KB |
| [Generic W79E8213](../boards/intel_mcs51/W79E8213.md#board-intel-mcs51-w79e8213)    | No      | W79E8213  | 20MHz       | 4KB     | 128B   |

### STC

| Name                                                                                               | Debug   | MCU            | Frequency   | Flash   | RAM    |
|----------------------------------------------------------------------------------------------------|---------|----------------|-------------|---------|--------|
| [Generic IAP12C5A62S2](../boards/intel_mcs51/IAP12C5A62S2.md#board-intel-mcs51-iap12c5a62s2)       | No      | IAP12C5A62S2   | 11MHz       | 62KB    | 1.25KB |
| [Generic IAP15F106](../boards/intel_mcs51/IAP15F106.md#board-intel-mcs51-iap15f106)                | No      | IAP15F106      | 11MHz       | 6KB     | 128B   |
| [Generic IAP15F206A](../boards/intel_mcs51/IAP15F206A.md#board-intel-mcs51-iap15f206a)             | No      | IAP15F206A     | 11MHz       | 6KB     | 256B   |
| [Generic IAP15F2K61S](../boards/intel_mcs51/IAP15F2K61S.md#board-intel-mcs51-iap15f2k61s)          | No      | IAP15F2K61S    | 11MHz       | 61KB    | 2KB    |
| [Generic IAP15F2K61S2](../boards/intel_mcs51/IAP15F2K61S2.md#board-intel-mcs51-iap15f2k61s2)       | No      | IAP15F2K61S2   | 11MHz       | 61KB    | 2KB    |
| [Generic IAP15F413AD](../boards/intel_mcs51/IAP15F413AD.md#board-intel-mcs51-iap15f413ad)          | No      | IAP15F413AD    | 11MHz       | 13KB    | 512B   |
| [Generic IAP15W105](../boards/intel_mcs51/IAP15W105.md#board-intel-mcs51-iap15w105)                | No      | IAP15W105      | 11MHz       | 5KB     | 128B   |
| [Generic IAP15W1K29S](../boards/intel_mcs51/IAP15W1K29S.md#board-intel-mcs51-iap15w1k29s)          | No      | IAP15W1K29S    | 11MHz       | 29KB    | 1KB    |
| [Generic IAP15W205S](../boards/intel_mcs51/IAP15W205S.md#board-intel-mcs51-iap15w205s)             | No      | IAP15W205S     | 11MHz       | 5KB     | 256B   |
| [Generic IAP15W413AS](../boards/intel_mcs51/IAP15W413AS.md#board-intel-mcs51-iap15w413as)          | No      | IAP15W413AS    | 11MHz       | 13KB    | 512B   |
| [Generic IAP15W413S](../boards/intel_mcs51/IAP15W413S.md#board-intel-mcs51-iap15w413s)             | No      | IAP15W413S     | 11MHz       | 13KB    | 512B   |
| [Generic IAP15W4K58S4](../boards/intel_mcs51/IAP15W4K58S4.md#board-intel-mcs51-iap15w4k58s4)       | No      | IAP15W4K58S4   | 11MHz       | 58KB    | 4KB    |
| [Generic IAP15W4K61S4](../boards/intel_mcs51/IAP15W4K61S4.md#board-intel-mcs51-iap15w4k61s4)       | No      | IAP15W4K61S4   | 11MHz       | 61KB    | 4KB    |
| [Generic IAP15W4K63S4](../boards/intel_mcs51/IAP15W4K63S4.md#board-intel-mcs51-iap15w4k63s4)       | No      | IAP15W4K63S4   | 11MHz       | 63.50KB | 4KB    |
| [Generic IRC15F107W](../boards/intel_mcs51/IRC15F107W.md#board-intel-mcs51-irc15f107w)             | No      | IRC15F107W     | 11MHz       | 6KB     | 128B   |
| [Generic IRC15F2K63S2](../boards/intel_mcs51/IRC15F2K63S2.md#board-intel-mcs51-irc15f2k63s2)       | No      | IRC15F2K63S2   | 11MHz       | 63.50KB | 2KB    |
| [Generic IRC15W107](../boards/intel_mcs51/IRC15W107.md#board-intel-mcs51-irc15w107)                | No      | IRC15W107      | 11MHz       | 7KB     | 128B   |
| [Generic IRC15W1K31S](../boards/intel_mcs51/IRC15W1K31S.md#board-intel-mcs51-irc15w1k31s)          | No      | IRC15W1K31S    | 11MHz       | 31.50KB | 1KB    |
| [Generic IRC15W207S](../boards/intel_mcs51/IRC15W207S.md#board-intel-mcs51-irc15w207s)             | No      | IRC15W207S     | 11MHz       | 7.50KB  | 256B   |
| [Generic IRC15W415AS](../boards/intel_mcs51/IRC15W415AS.md#board-intel-mcs51-irc15w415as)          | No      | IRC15W415AS    | 11MHz       | 15.50KB | 512B   |
| [Generic IRC15W415S](../boards/intel_mcs51/IRC15W415S.md#board-intel-mcs51-irc15w415s)             | No      | IRC15W415S     | 11MHz       | 15.50KB | 512B   |
| [Generic STC12C5A08S2](../boards/intel_mcs51/STC12C5A08S2.md#board-intel-mcs51-stc12c5a08s2)       | No      | STC12C5A08S2   | 11MHz       | 8KB     | 1.25KB |
| [Generic STC12C5A16S2](../boards/intel_mcs51/STC12C5A16S2.md#board-intel-mcs51-stc12c5a16s2)       | No      | STC12C5A16S2   | 11MHz       | 16KB    | 1.25KB |
| [Generic STC12C5A32S2](../boards/intel_mcs51/STC12C5A32S2.md#board-intel-mcs51-stc12c5a32s2)       | No      | STC12C5A32S2   | 11MHz       | 32KB    | 1.25KB |
| [Generic STC12C5A40S2](../boards/intel_mcs51/STC12C5A40S2.md#board-intel-mcs51-stc12c5a40s2)       | No      | STC12C5A40S2   | 11MHz       | 40KB    | 1.25KB |
| [Generic STC12C5A48S2](../boards/intel_mcs51/STC12C5A48S2.md#board-intel-mcs51-stc12c5a48s2)       | No      | STC12C5A48S2   | 11MHz       | 48KB    | 1.25KB |
| [Generic STC12C5A52S2](../boards/intel_mcs51/STC12C5A52S2.md#board-intel-mcs51-stc12c5a52s2)       | No      | STC12C5A52S2   | 11MHz       | 52KB    | 1.25KB |
| [Generic STC12C5A56S2](../boards/intel_mcs51/STC12C5A56S2.md#board-intel-mcs51-stc12c5a56s2)       | No      | STC12C5A56S2   | 11MHz       | 56KB    | 1.25KB |
| [Generic STC12C5A60S2](../boards/intel_mcs51/STC12C5A60S2.md#board-intel-mcs51-stc12c5a60s2)       | No      | STC12C5A60S2   | 11MHz       | 59.71KB | 1.25KB |
| [Generic STC15F100](../boards/intel_mcs51/STC15F100.md#board-intel-mcs51-stc15f100)                | No      | STC15F100      | 11MHz       | 512B    | 128B   |
| [Generic STC15F100W](../boards/intel_mcs51/STC15F100W.md#board-intel-mcs51-stc15f100w)             | No      | STC15F100W     | 11MHz       | 512B    | 128B   |
| [Generic STC15F101](../boards/intel_mcs51/STC15F101.md#board-intel-mcs51-stc15f101)                | No      | STC15F101      | 11MHz       | 1KB     | 128B   |
| [Generic STC15F101E](../boards/intel_mcs51/STC15F101E.md#board-intel-mcs51-stc15f101e)             | No      | STC15F101E     | 11MHz       | 1KB     | 128B   |
| [Generic STC15F101W](../boards/intel_mcs51/STC15F101W.md#board-intel-mcs51-stc15f101w)             | No      | STC15F101W     | 11MHz       | 1KB     | 128B   |
| [Generic STC15F102](../boards/intel_mcs51/STC15F102.md#board-intel-mcs51-stc15f102)                | No      | STC15F102      | 11MHz       | 2KB     | 128B   |
| [Generic STC15F102E](../boards/intel_mcs51/STC15F102E.md#board-intel-mcs51-stc15f102e)             | No      | STC15F102E     | 11MHz       | 2KB     | 128B   |
| [Generic STC15F102W](../boards/intel_mcs51/STC15F102W.md#board-intel-mcs51-stc15f102w)             | No      | STC15F102W     | 11MHz       | 2KB     | 128B   |
| [Generic STC15F103](../boards/intel_mcs51/STC15F103.md#board-intel-mcs51-stc15f103)                | No      | STC15F103      | 11MHz       | 3KB     | 128B   |
| [Generic STC15F103E](../boards/intel_mcs51/STC15F103E.md#board-intel-mcs51-stc15f103e)             | No      | STC15F103E     | 11MHz       | 3KB     | 128B   |
| [Generic STC15F103W](../boards/intel_mcs51/STC15F103W.md#board-intel-mcs51-stc15f103w)             | No      | STC15F103W     | 11MHz       | 3KB     | 128B   |
| [Generic STC15F104](../boards/intel_mcs51/STC15F104.md#board-intel-mcs51-stc15f104)                | No      | STC15F104      | 11MHz       | 4KB     | 128B   |
| [Generic STC15F104E](../boards/intel_mcs51/STC15F104E.md#board-intel-mcs51-stc15f104e)             | No      | STC15F104E     | 11MHz       | 4KB     | 128B   |
| [Generic STC15F104W](../boards/intel_mcs51/STC15F104W.md#board-intel-mcs51-stc15f104w)             | No      | STC15F104W     | 11MHz       | 4KB     | 128B   |
| [Generic STC15F105](../boards/intel_mcs51/STC15F105.md#board-intel-mcs51-stc15f105)                | No      | STC15F105      | 11MHz       | 5KB     | 128B   |
| [Generic STC15F105E](../boards/intel_mcs51/STC15F105E.md#board-intel-mcs51-stc15f105e)             | No      | STC15F105E     | 11MHz       | 5KB     | 128B   |
| [Generic STC15F105W](../boards/intel_mcs51/STC15F105W.md#board-intel-mcs51-stc15f105w)             | No      | STC15F105W     | 11MHz       | 5KB     | 128B   |
| [Generic STC15F201A](../boards/intel_mcs51/STC15F201A.md#board-intel-mcs51-stc15f201a)             | No      | STC15F201A     | 11MHz       | 1KB     | 256B   |
| [Generic STC15F201EA](../boards/intel_mcs51/STC15F201EA.md#board-intel-mcs51-stc15f201ea)          | No      | STC15F201EA    | 11MHz       | 1KB     | 256B   |
| [Generic STC15F202A](../boards/intel_mcs51/STC15F202A.md#board-intel-mcs51-stc15f202a)             | No      | STC15F202A     | 11MHz       | 2KB     | 256B   |
| [Generic STC15F202EA](../boards/intel_mcs51/STC15F202EA.md#board-intel-mcs51-stc15f202ea)          | No      | STC15F202EA    | 11MHz       | 2KB     | 256B   |
| [Generic STC15F203A](../boards/intel_mcs51/STC15F203A.md#board-intel-mcs51-stc15f203a)             | No      | STC15F203A     | 11MHz       | 3KB     | 256B   |
| [Generic STC15F203EA](../boards/intel_mcs51/STC15F203EA.md#board-intel-mcs51-stc15f203ea)          | No      | STC15F203EA    | 11MHz       | 3KB     | 256B   |
| [Generic STC15F204A](../boards/intel_mcs51/STC15F204A.md#board-intel-mcs51-stc15f204a)             | No      | STC15F204A     | 11MHz       | 4KB     | 256B   |
| [Generic STC15F204EA](../boards/intel_mcs51/STC15F204EA.md#board-intel-mcs51-stc15f204ea)          | No      | STC15F204EA    | 11MHz       | 4KB     | 256B   |
| [Generic STC15F205A](../boards/intel_mcs51/STC15F205A.md#board-intel-mcs51-stc15f205a)             | No      | STC15F205A     | 11MHz       | 5KB     | 256B   |
| [Generic STC15F205EA](../boards/intel_mcs51/STC15F205EA.md#board-intel-mcs51-stc15f205ea)          | No      | STC15F205EA    | 11MHz       | 5KB     | 256B   |
| [Generic STC15F2K08S2](../boards/intel_mcs51/STC15F2K08S2.md#board-intel-mcs51-stc15f2k08s2)       | No      | STC15F2K08S2   | 11MHz       | 8KB     | 2KB    |
| [Generic STC15F2K16S2](../boards/intel_mcs51/STC15F2K16S2.md#board-intel-mcs51-stc15f2k16s2)       | No      | STC15F2K16S2   | 11MHz       | 16KB    | 2KB    |
| [Generic STC15F2K24AS](../boards/intel_mcs51/STC15F2K24AS.md#board-intel-mcs51-stc15f2k24as)       | No      | STC15F2K24AS   | 11MHz       | 24KB    | 2KB    |
| [Generic STC15F2K24S2](../boards/intel_mcs51/STC15F2K24S2.md#board-intel-mcs51-stc15f2k24s2)       | No      | STC15F2K24S2   | 11MHz       | 24KB    | 2KB    |
| [Generic STC15F2K32S2](../boards/intel_mcs51/STC15F2K32S2.md#board-intel-mcs51-stc15f2k32s2)       | No      | STC15F2K32S2   | 11MHz       | 32KB    | 2KB    |
| [Generic STC15F2K40S2](../boards/intel_mcs51/STC15F2K40S2.md#board-intel-mcs51-stc15f2k40s2)       | No      | STC15F2K40S2   | 11MHz       | 40KB    | 2KB    |
| [Generic STC15F2K48S2](../boards/intel_mcs51/STC15F2K48S2.md#board-intel-mcs51-stc15f2k48s2)       | No      | STC15F2K48S2   | 11MHz       | 48KB    | 2KB    |
| [Generic STC15F2K52S2](../boards/intel_mcs51/STC15F2K52S2.md#board-intel-mcs51-stc15f2k52s2)       | No      | STC15F2K52S2   | 6MHz        | 52KB    | 2KB    |
| [Generic STC15F2K56S2](../boards/intel_mcs51/STC15F2K56S2.md#board-intel-mcs51-stc15f2k56s2)       | No      | STC15F2K56S2   | 11MHz       | 56KB    | 2KB    |
| [Generic STC15F2K60S2](../boards/intel_mcs51/STC15F2K60S2.md#board-intel-mcs51-stc15f2k60s2)       | No      | STC15F2K60S2   | 11MHz       | 60KB    | 2KB    |
| [Generic STC15F408AD](../boards/intel_mcs51/STC15F408AD.md#board-intel-mcs51-stc15f408ad)          | No      | STC15F408AD    | 11MHz       | 8KB     | 512B   |
| [Generic STC15W100](../boards/intel_mcs51/STC15W100.md#board-intel-mcs51-stc15w100)                | No      | STC15W100      | 11MHz       | 512B    | 128B   |
| [Generic STC15W101](../boards/intel_mcs51/STC15W101.md#board-intel-mcs51-stc15w101)                | No      | STC15W101      | 11MHz       | 1KB     | 128B   |
| [Generic STC15W102](../boards/intel_mcs51/STC15W102.md#board-intel-mcs51-stc15w102)                | No      | STC15W102      | 11MHz       | 2KB     | 128B   |
| [Generic STC15W103](../boards/intel_mcs51/STC15W103.md#board-intel-mcs51-stc15w103)                | No      | STC15W103      | 11MHz       | 3KB     | 128B   |
| [Generic STC15W104](../boards/intel_mcs51/STC15W104.md#board-intel-mcs51-stc15w104)                | No      | STC15W104      | 11MHz       | 4KB     | 128B   |
| [Generic STC15W1K16S](../boards/intel_mcs51/STC15W1K16S.md#board-intel-mcs51-stc15w1k16s)          | No      | STC15W1K16S    | 11MHz       | 16KB    | 1KB    |
| [Generic STC15W1K20S](../boards/intel_mcs51/STC15W1K20S.md#board-intel-mcs51-stc15w1k20s)          | No      | STC15W1K20S    | 11MHz       | 20KB    | 1KB    |
| [Generic STC15W1K24S](../boards/intel_mcs51/STC15W1K24S.md#board-intel-mcs51-stc15w1k24s)          | No      | STC15W1K24S    | 11MHz       | 24KB    | 1KB    |
| [Generic STC15W201S](../boards/intel_mcs51/STC15W201S.md#board-intel-mcs51-stc15w201s)             | No      | STC15W201S     | 11MHz       | 1KB     | 256B   |
| [Generic STC15W202S](../boards/intel_mcs51/STC15W202S.md#board-intel-mcs51-stc15w202s)             | No      | STC15W202S     | 11MHz       | 2KB     | 256B   |
| [Generic STC15W203S](../boards/intel_mcs51/STC15W203S.md#board-intel-mcs51-stc15w203s)             | No      | STC15W203S     | 11MHz       | 3KB     | 256B   |
| [Generic STC15W204S](../boards/intel_mcs51/STC15W204S.md#board-intel-mcs51-stc15w204s)             | No      | STC15W204S     | 11MHz       | 4KB     | 256B   |
| [Generic STC15W401AS](../boards/intel_mcs51/STC15W401AS.md#board-intel-mcs51-stc15w401as)          | No      | STC15W401AS    | 11MHz       | 1KB     | 512B   |
| [Generic STC15W402AS](../boards/intel_mcs51/STC15W402AS.md#board-intel-mcs51-stc15w402as)          | No      | STC15W402AS    | 11MHz       | 2KB     | 512B   |
| [Generic STC15W404AS](../boards/intel_mcs51/STC15W404AS.md#board-intel-mcs51-stc15w404as)          | No      | STC15W404AS    | 11MHz       | 4KB     | 512B   |
| [Generic STC15W404S](../boards/intel_mcs51/STC15W404S.md#board-intel-mcs51-stc15w404s)             | No      | STC15W404S     | 11MHz       | 4KB     | 512B   |
| [Generic STC15W408AS](../boards/intel_mcs51/STC15W408AS.md#board-intel-mcs51-stc15w408as)          | No      | STC15W408AS    | 11MHz       | 8KB     | 512B   |
| [Generic STC15W408S](../boards/intel_mcs51/STC15W408S.md#board-intel-mcs51-stc15w408s)             | No      | STC15W408S     | 11MHz       | 8KB     | 512B   |
| [Generic STC15W410S](../boards/intel_mcs51/STC15W410S.md#board-intel-mcs51-stc15w410s)             | No      | STC15W410S     | 11MHz       | 10KB    | 512B   |
| [Generic STC15W4K16S4](../boards/intel_mcs51/STC15W4K16S4.md#board-intel-mcs51-stc15w4k16s4)       | No      | STC15W4K16S4   | 11MHz       | 16KB    | 4KB    |
| [Generic STC15W4K32S4](../boards/intel_mcs51/STC15W4K32S4.md#board-intel-mcs51-stc15w4k32s4)       | No      | STC15W4K32S4   | 11MHz       | 32KB    | 4KB    |
| [Generic STC15W4K40S4](../boards/intel_mcs51/STC15W4K40S4.md#board-intel-mcs51-stc15w4k40s4)       | No      | STC15W4K40S4   | 11MHz       | 40KB    | 4KB    |
| [Generic STC15W4K48S4](../boards/intel_mcs51/STC15W4K48S4.md#board-intel-mcs51-stc15w4k48s4)       | No      | STC15W4K48S4   | 11MHz       | 48KB    | 4KB    |
| [Generic STC15W4K56S4](../boards/intel_mcs51/STC15W4K56S4.md#board-intel-mcs51-stc15w4k56s4)       | No      | STC15W4K56S4   | 11MHz       | 56KB    | 4KB    |
| [Generic STC89C516RD+](../boards/intel_mcs51/STC89C516RD+.md#board-intel-mcs51-stc89c516rd)        | No      | STC89C516RD+   | 11MHz       | 64KB    | 1.25KB |
| [Generic STC89C51RC](../boards/intel_mcs51/STC89C51RC.md#board-intel-mcs51-stc89c51rc)             | No      | STC89C51RC     | 11MHz       | 4KB     | 512B   |
| [Generic STC89C52RC](../boards/intel_mcs51/STC89C52RC.md#board-intel-mcs51-stc89c52rc)             | No      | STC89C52RC     | 11MHz       | 8KB     | 512B   |
| [Generic STC89C53RC](../boards/intel_mcs51/STC89C53RC.md#board-intel-mcs51-stc89c53rc)             | No      | STC89C53RC     | 11MHz       | 13KB    | 512B   |
| [Generic STC89C54RD+](../boards/intel_mcs51/STC89C54RD+.md#board-intel-mcs51-stc89c54rd)           | No      | STC89C54RD+    | 11MHz       | 16KB    | 1.25KB |
| [Generic STC89C58RD+](../boards/intel_mcs51/STC89C58RD+.md#board-intel-mcs51-stc89c58rd)           | No      | STC89C58RD+    | 11MHz       | 32KB    | 1.25KB |
| [Generic STC8A4K16S2A12](../boards/intel_mcs51/STC8A4K16S2A12.md#board-intel-mcs51-stc8a4k16s2a12) | No      | STC8A4K16S2A12 | 11MHz       | 16KB    | 4.25KB |
| [Generic STC8A4K32S2A12](../boards/intel_mcs51/STC8A4K32S2A12.md#board-intel-mcs51-stc8a4k32s2a12) | No      | STC8A4K32S2A12 | 11MHz       | 32KB    | 4.25KB |
| [Generic STC8A4K60S2A12](../boards/intel_mcs51/STC8A4K60S2A12.md#board-intel-mcs51-stc8a4k60s2a12) | No      | STC8A4K60S2A12 | 11MHz       | 60KB    | 4.25KB |
| [Generic STC8A4K64S2A12](../boards/intel_mcs51/STC8A4K64S2A12.md#board-intel-mcs51-stc8a4k64s2a12) | No      | STC8A4K64S2A12 | 11MHz       | 64KB    | 4.25KB |
| [Generic STC8A8K16D4](../boards/intel_mcs51/STC8A8K16D4.md#board-intel-mcs51-stc8a8k16d4)          | No      | STC8A8K16D4    | 11MHz       | 16KB    | 8.25KB |
| [Generic STC8A8K16S4A12](../boards/intel_mcs51/STC8A8K16S4A12.md#board-intel-mcs51-stc8a8k16s4a12) | No      | STC8A8K16S4A12 | 11MHz       | 16KB    | 8.25KB |
| [Generic STC8A8K32D4](../boards/intel_mcs51/STC8A8K32D4.md#board-intel-mcs51-stc8a8k32d4)          | No      | STC8A8K32D4    | 11MHz       | 32KB    | 8.25KB |
| [Generic STC8A8K32S4A12](../boards/intel_mcs51/STC8A8K32S4A12.md#board-intel-mcs51-stc8a8k32s4a12) | No      | STC8A8K32S4A12 | 11MHz       | 32KB    | 8.25KB |
| [Generic STC8A8K60D4](../boards/intel_mcs51/STC8A8K60D4.md#board-intel-mcs51-stc8a8k60d4)          | No      | STC8A8K60D4    | 11MHz       | 60KB    | 8.25KB |
| [Generic STC8A8K60S4A12](../boards/intel_mcs51/STC8A8K60S4A12.md#board-intel-mcs51-stc8a8k60s4a12) | No      | STC8A8K60S4A12 | 11MHz       | 60KB    | 8.25KB |
| [Generic STC8A8K64D4](../boards/intel_mcs51/STC8A8K64D4.md#board-intel-mcs51-stc8a8k64d4)          | No      | STC8A8K64D4    | 11MHz       | 64KB    | 8.25KB |
| [Generic STC8A8K64S4A12](../boards/intel_mcs51/STC8A8K64S4A12.md#board-intel-mcs51-stc8a8k64s4a12) | No      | STC8A8K64S4A12 | 11MHz       | 64KB    | 8.25KB |
| [Generic STC8C1K08](../boards/intel_mcs51/STC8C1K08.md#board-intel-mcs51-stc8c1k08)                | No      | STC8C1K08      | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8C1K12](../boards/intel_mcs51/STC8C1K12.md#board-intel-mcs51-stc8c1k12)                | No      | STC8C1K12      | 11MHz       | 12KB    | 1.25KB |
| [Generic STC8C2K16S2](../boards/intel_mcs51/STC8C2K16S2.md#board-intel-mcs51-stc8c2k16s2)          | No      | STC8C2K16S2    | 11MHz       | 16KB    | 2.25KB |
| [Generic STC8C2K16S4](../boards/intel_mcs51/STC8C2K16S4.md#board-intel-mcs51-stc8c2k16s4)          | No      | STC8C2K16S4    | 11MHz       | 16KB    | 2.25KB |
| [Generic STC8C2K32S2](../boards/intel_mcs51/STC8C2K32S2.md#board-intel-mcs51-stc8c2k32s2)          | No      | STC8C2K32S2    | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8C2K32S4](../boards/intel_mcs51/STC8C2K32S4.md#board-intel-mcs51-stc8c2k32s4)          | No      | STC8C2K32S4    | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8C2K60S2](../boards/intel_mcs51/STC8C2K60S2.md#board-intel-mcs51-stc8c2k60s2)          | No      | STC8C2K60S2    | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8C2K60S4](../boards/intel_mcs51/STC8C2K60S4.md#board-intel-mcs51-stc8c2k60s4)          | No      | STC8C2K60S4    | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8C2K64S2](../boards/intel_mcs51/STC8C2K64S2.md#board-intel-mcs51-stc8c2k64s2)          | No      | STC8C2K64S2    | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8C2K64S4](../boards/intel_mcs51/STC8C2K64S4.md#board-intel-mcs51-stc8c2k64s4)          | No      | STC8C2K64S4    | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8F1K08](../boards/intel_mcs51/STC8F1K08.md#board-intel-mcs51-stc8f1k08)                | No      | STC8F1K08      | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8F1K08S](../boards/intel_mcs51/STC8F1K08S.md#board-intel-mcs51-stc8f1k08s)             | No      | STC8F1K08S     | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8F1K08S2](../boards/intel_mcs51/STC8F1K08S2.md#board-intel-mcs51-stc8f1k08s2)          | No      | STC8F1K08S2    | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8F1K08S2A10](../boards/intel_mcs51/STC8F1K08S2A10.md#board-intel-mcs51-stc8f1k08s2a10) | No      | STC8F1K08S2A10 | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8F1K17](../boards/intel_mcs51/STC8F1K17.md#board-intel-mcs51-stc8f1k17)                | No      | STC8F1K17      | 11MHz       | 17KB    | 1.25KB |
| [Generic STC8F1K17S2](../boards/intel_mcs51/STC8F1K17S2.md#board-intel-mcs51-stc8f1k17s2)          | No      | STC8F1K17S2    | 11MHz       | 17KB    | 1.25KB |
| [Generic STC8F2K08S2](../boards/intel_mcs51/STC8F2K08S2.md#board-intel-mcs51-stc8f2k08s2)          | No      | STC8F2K08S2    | 11MHz       | 8KB     | 2.25KB |
| [Generic STC8F2K16S2](../boards/intel_mcs51/STC8F2K16S2.md#board-intel-mcs51-stc8f2k16s2)          | No      | STC8F2K16S2    | 11MHz       | 16KB    | 2.25KB |
| [Generic STC8F2K16S4](../boards/intel_mcs51/STC8F2K16S4.md#board-intel-mcs51-stc8f2k16s4)          | No      | STC8F2K16S4    | 11MHz       | 16KB    | 2.25KB |
| [Generic STC8F2K32S2](../boards/intel_mcs51/STC8F2K32S2.md#board-intel-mcs51-stc8f2k32s2)          | No      | STC8F2K32S2    | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8F2K32S4](../boards/intel_mcs51/STC8F2K32S4.md#board-intel-mcs51-stc8f2k32s4)          | No      | STC8F2K32S4    | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8F2K60S2](../boards/intel_mcs51/STC8F2K60S2.md#board-intel-mcs51-stc8f2k60s2)          | No      | STC8F2K60S2    | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8F2K60S4](../boards/intel_mcs51/STC8F2K60S4.md#board-intel-mcs51-stc8f2k60s4)          | No      | STC8F2K60S4    | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8F2K64S2](../boards/intel_mcs51/STC8F2K64S2.md#board-intel-mcs51-stc8f2k64s2)          | No      | STC8F2K64S2    | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8F2K64S4](../boards/intel_mcs51/STC8F2K64S4.md#board-intel-mcs51-stc8f2k64s4)          | No      | STC8F2K64S4    | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8G1K08](../boards/intel_mcs51/STC8G1K08.md#board-intel-mcs51-stc8g1k08)                | No      | STC8G1K08      | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8G1K08A](../boards/intel_mcs51/STC8G1K08A.md#board-intel-mcs51-stc8g1k08a)             | No      | STC8G1K08A     | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8G1K08T](../boards/intel_mcs51/STC8G1K08T.md#board-intel-mcs51-stc8g1k08t)             | No      | STC8G1K08T     | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8G1K12](../boards/intel_mcs51/STC8G1K12.md#board-intel-mcs51-stc8g1k12)                | No      | STC8G1K12      | 11MHz       | 12KB    | 1.25KB |
| [Generic STC8G1K12A](../boards/intel_mcs51/STC8G1K12A.md#board-intel-mcs51-stc8g1k12a)             | No      | STC8G1K12A     | 11MHz       | 12KB    | 1.25KB |
| [Generic STC8G1K17](../boards/intel_mcs51/STC8G1K17.md#board-intel-mcs51-stc8g1k17)                | No      | STC8G1K17      | 11MHz       | 17KB    | 1.25KB |
| [Generic STC8G1K17A](../boards/intel_mcs51/STC8G1K17A.md#board-intel-mcs51-stc8g1k17a)             | No      | STC8G1K17A     | 11MHz       | 17KB    | 1.25KB |
| [Generic STC8G1K17T](../boards/intel_mcs51/STC8G1K17T.md#board-intel-mcs51-stc8g1k17t)             | No      | STC8G1K17T     | 11MHz       | 17KB    | 1.25KB |
| [Generic STC8G2K16S2](../boards/intel_mcs51/STC8G2K16S2.md#board-intel-mcs51-stc8g2k16s2)          | No      | STC8G2K16S2    | 11MHz       | 16KB    | 2.25KB |
| [Generic STC8G2K16S4](../boards/intel_mcs51/STC8G2K16S4.md#board-intel-mcs51-stc8g2k16s4)          | No      | STC8G2K16S4    | 11MHz       | 16KB    | 2.25KB |
| [Generic STC8G2K32S2](../boards/intel_mcs51/STC8G2K32S2.md#board-intel-mcs51-stc8g2k32s2)          | No      | STC8G2K32S2    | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8G2K32S4](../boards/intel_mcs51/STC8G2K32S4.md#board-intel-mcs51-stc8g2k32s4)          | No      | STC8G2K32S4    | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8G2K60S2](../boards/intel_mcs51/STC8G2K60S2.md#board-intel-mcs51-stc8g2k60s2)          | No      | STC8G2K60S2    | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8G2K60S4](../boards/intel_mcs51/STC8G2K60S4.md#board-intel-mcs51-stc8g2k60s4)          | No      | STC8G2K60S4    | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8G2K64S2](../boards/intel_mcs51/STC8G2K64S2.md#board-intel-mcs51-stc8g2k64s2)          | No      | STC8G2K64S2    | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8G2K64S4](../boards/intel_mcs51/STC8G2K64S4.md#board-intel-mcs51-stc8g2k64s4)          | No      | STC8G2K64S4    | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8H04](../boards/intel_mcs51/STC8H04.md#board-intel-mcs51-stc8h04)                      | No      | STC8H04        | 11MHz       | 4KB     | 256B   |
| [Generic STC8H04A10](../boards/intel_mcs51/STC8H04A10.md#board-intel-mcs51-stc8h04a10)             | No      | STC8H04A10     | 11MHz       | 4KB     | 256B   |
| [Generic STC8H1K08](../boards/intel_mcs51/STC8H1K08.md#board-intel-mcs51-stc8h1k08)                | No      | STC8H1K08      | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8H1K08S2](../boards/intel_mcs51/STC8H1K08S2.md#board-intel-mcs51-stc8h1k08s2)          | No      | STC8H1K08S2    | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8H1K08S2A10](../boards/intel_mcs51/STC8H1K08S2A10.md#board-intel-mcs51-stc8h1k08s2a10) | No      | STC8H1K08S2A10 | 11MHz       | 8KB     | 1.25KB |
| [Generic STC8H1K12](../boards/intel_mcs51/STC8H1K12.md#board-intel-mcs51-stc8h1k12)                | No      | STC8H1K12      | 11MHz       | 12KB    | 1.25KB |
| [Generic STC8H1K16](../boards/intel_mcs51/STC8H1K16.md#board-intel-mcs51-stc8h1k16)                | No      | STC8H1K16      | 11MHz       | 16KB    | 1.25KB |
| [Generic STC8H1K16S2](../boards/intel_mcs51/STC8H1K16S2.md#board-intel-mcs51-stc8h1k16s2)          | No      | STC8H1K16S2    | 11MHz       | 16KB    | 1.25KB |
| [Generic STC8H1K16S2A10](../boards/intel_mcs51/STC8H1K16S2A10.md#board-intel-mcs51-stc8h1k16s2a10) | No      | STC8H1K16S2A10 | 11MHz       | 16KB    | 1.25KB |
| [Generic STC8H1K17](../boards/intel_mcs51/STC8H1K17.md#board-intel-mcs51-stc8h1k17)                | No      | STC8H1K17      | 11MHz       | 17KB    | 1.25KB |
| [Generic STC8H1K24](../boards/intel_mcs51/STC8H1K24.md#board-intel-mcs51-stc8h1k24)                | No      | STC8H1K24      | 11MHz       | 24KB    | 1.25KB |
| [Generic STC8H1K28](../boards/intel_mcs51/STC8H1K28.md#board-intel-mcs51-stc8h1k28)                | No      | STC8H1K28      | 11MHz       | 28KB    | 1.25KB |
| [Generic STC8H1K32S2](../boards/intel_mcs51/STC8H1K32S2.md#board-intel-mcs51-stc8h1k32s2)          | No      | STC8H1K32S2    | 11MHz       | 32KB    | 1.25KB |
| [Generic STC8H1K32S2A10](../boards/intel_mcs51/STC8H1K32S2A10.md#board-intel-mcs51-stc8h1k32s2a10) | No      | STC8H1K32S2A10 | 11MHz       | 32KB    | 1.25KB |
| [Generic STC8H1K33](../boards/intel_mcs51/STC8H1K33.md#board-intel-mcs51-stc8h1k33)                | No      | STC8H1K33      | 11MHz       | 33KB    | 1.25KB |
| [Generic STC8H1K64S2A10](../boards/intel_mcs51/STC8H1K64S2A10.md#board-intel-mcs51-stc8h1k64s2a10) | No      | STC8H1K64S2A10 | 11MHz       | 32KB    | 1.25KB |
| [Generic STC8H2K32T](../boards/intel_mcs51/STC8H2K32T.md#board-intel-mcs51-stc8h2k32t)             | No      | STC8H2K32T     | 11MHz       | 32KB    | 2.25KB |
| [Generic STC8H2K48T](../boards/intel_mcs51/STC8H2K48T.md#board-intel-mcs51-stc8h2k48t)             | No      | STC8H2K48T     | 11MHz       | 48KB    | 2.25KB |
| [Generic STC8H2K60T](../boards/intel_mcs51/STC8H2K60T.md#board-intel-mcs51-stc8h2k60t)             | No      | STC8H2K60T     | 11MHz       | 60KB    | 2.25KB |
| [Generic STC8H2K64T](../boards/intel_mcs51/STC8H2K64T.md#board-intel-mcs51-stc8h2k64t)             | No      | STC8H2K64T     | 11MHz       | 64KB    | 2.25KB |
| [Generic STC8H3K32S2](../boards/intel_mcs51/STC8H3K32S2.md#board-intel-mcs51-stc8h3k32s2)          | No      | STC8H3K32S2    | 11MHz       | 32KB    | 3.25KB |
| [Generic STC8H3K32S4](../boards/intel_mcs51/STC8H3K32S4.md#board-intel-mcs51-stc8h3k32s4)          | No      | STC8H3K32S4    | 11MHz       | 32KB    | 3.25KB |
| [Generic STC8H3K48S2](../boards/intel_mcs51/STC8H3K48S2.md#board-intel-mcs51-stc8h3k48s2)          | No      | STC8H3K48S2    | 11MHz       | 32KB    | 3.25KB |
| [Generic STC8H3K48S4](../boards/intel_mcs51/STC8H3K48S4.md#board-intel-mcs51-stc8h3k48s4)          | No      | STC8H3K48S4    | 11MHz       | 48KB    | 3.25KB |
| [Generic STC8H3K60S2](../boards/intel_mcs51/STC8H3K60S2.md#board-intel-mcs51-stc8h3k60s2)          | No      | STC8H3K60S2    | 11MHz       | 60KB    | 3.25KB |
| [Generic STC8H3K60S4](../boards/intel_mcs51/STC8H3K60S4.md#board-intel-mcs51-stc8h3k60s4)          | No      | STC8H3K60S4    | 11MHz       | 60KB    | 3.25KB |
| [Generic STC8H3K64S2](../boards/intel_mcs51/STC8H3K64S2.md#board-intel-mcs51-stc8h3k64s2)          | No      | STC8H3K64S2    | 11MHz       | 64KB    | 3.25KB |
| [Generic STC8H3K64S4](../boards/intel_mcs51/STC8H3K64S4.md#board-intel-mcs51-stc8h3k64s4)          | No      | STC8H3K64S4    | 11MHz       | 64KB    | 3.25KB |
| [Generic STC8H4K32LCD](../boards/intel_mcs51/STC8H4K32LCD.md#board-intel-mcs51-stc8h4k32lcd)       | No      | STC8H4K32LCD   | 11MHz       | 32KB    | 4.25KB |
| [Generic STC8H4K32TLCD](../boards/intel_mcs51/STC8H4K32TLCD.md#board-intel-mcs51-stc8h4k32tlcd)    | No      | STC8H4K32TLCD  | 11MHz       | 32KB    | 4.25KB |
| [Generic STC8H4K32TLR](../boards/intel_mcs51/STC8H4K32TLR.md#board-intel-mcs51-stc8h4k32tlr)       | No      | STC8H4K32TLR   | 11MHz       | 32KB    | 4.25KB |
| [Generic STC8H4K48LCD](../boards/intel_mcs51/STC8H4K48LCD.md#board-intel-mcs51-stc8h4k48lcd)       | No      | STC8H4K48LCD   | 11MHz       | 48KB    | 4.25KB |
| [Generic STC8H4K48TLCD](../boards/intel_mcs51/STC8H4K48TLCD.md#board-intel-mcs51-stc8h4k48tlcd)    | No      | STC8H4K48TLCD  | 11MHz       | 48KB    | 4.25KB |
| [Generic STC8H4K48TLR](../boards/intel_mcs51/STC8H4K48TLR.md#board-intel-mcs51-stc8h4k48tlr)       | No      | STC8H4K48TLR   | 11MHz       | 48KB    | 4.25KB |
| [Generic STC8H4K60LCD](../boards/intel_mcs51/STC8H4K60LCD.md#board-intel-mcs51-stc8h4k60lcd)       | No      | STC8H4K60LCD   | 11MHz       | 60KB    | 4.25KB |
| [Generic STC8H4K60TLCD](../boards/intel_mcs51/STC8H4K60TLCD.md#board-intel-mcs51-stc8h4k60tlcd)    | No      | STC8H4K60TLCD  | 11MHz       | 60KB    | 4.25KB |
| [Generic STC8H4K60TLR](../boards/intel_mcs51/STC8H4K60TLR.md#board-intel-mcs51-stc8h4k60tlr)       | No      | STC8H4K60TLR   | 11MHz       | 60KB    | 4.25KB |
| [Generic STC8H4K64LCD](../boards/intel_mcs51/STC8H4K64LCD.md#board-intel-mcs51-stc8h4k64lcd)       | No      | STC8H4K64LCD   | 11MHz       | 64KB    | 4.25KB |
| [Generic STC8H4K64TLCD](../boards/intel_mcs51/STC8H4K64TLCD.md#board-intel-mcs51-stc8h4k64tlcd)    | No      | STC8H4K64TLCD  | 11MHz       | 64KB    | 4.25KB |
| [Generic STC8H4K64TLR](../boards/intel_mcs51/STC8H4K64TLR.md#board-intel-mcs51-stc8h4k64tlr)       | No      | STC8H4K64TLR   | 11MHz       | 64KB    | 4.25KB |
| [Generic STC8H8K32U](../boards/intel_mcs51/STC8H8K32U.md#board-intel-mcs51-stc8h8k32u)             | No      | STC8H8K32U     | 11MHz       | 32KB    | 8.25KB |
| [Generic STC8H8K48U](../boards/intel_mcs51/STC8H8K48U.md#board-intel-mcs51-stc8h8k48u)             | No      | STC8H8K48U     | 11MHz       | 48KB    | 8.25KB |
| [Generic STC8H8K60U](../boards/intel_mcs51/STC8H8K60U.md#board-intel-mcs51-stc8h8k60u)             | No      | STC8H8K60U     | 11MHz       | 60KB    | 8.25KB |
| [Generic STC8H8K64U](../boards/intel_mcs51/STC8H8K64U.md#board-intel-mcs51-stc8h8k64u)             | No      | STC8H8K64U     | 11MHz       | 64KB    | 8.25KB |

### WCH

| Name                                                            | Debug   | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------|---------|-------|-------------|---------|--------|
| [CH559](../boards/intel_mcs51/CH559.md#board-intel-mcs51-ch559) | No      | CH559 | 12MHz       | 64KB    | 6.25KB |
