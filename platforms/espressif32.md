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

<a id="platform-espressif32"></a>

# Espressif 32

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/espressif32](https://registry.platformio.org/platforms/platformio/espressif32)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/espressif32`

ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules.

For more detailed information please visit [vendor site](https://espressif.com/?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Tutorials](#tutorials)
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

## Tutorials

* [Get started with Arduino and ESP32-DevKitC: debugging and unit testing](../tutorials/espressif32/arduino_debugging_unit_testing.md#tutorial-espressif32-arduino-debugging-unit-testing)
* [Get started with ESP-IDF and ESP32-DevKitC: debugging, unit testing, project analysis](../tutorials/espressif32/espidf_debugging_unit_testing_analysis.md#tutorial-espressif32-espidf-debugging-unit-testing-analysis)
* [Video: Free Inline Debugging for ESP32 and Arduino Sketches](https://www.youtube.com/watch?v=psMqilqlrRQ)

## Configuration

> * [CPU Frequency](#cpu-frequency)
> * [FLASH Frequency](#flash-frequency)
> * [FLASH Mode](#flash-mode)
> * [External RAM (PSRAM)](#external-ram-psram)
> * [Debug Level](#debug-level)
> * [Upload Speed](#upload-speed)
> * [Erase Flash](#erase-flash)
> * [Partition Tables](#partition-tables)
> * [sdkconfig Configuration (ESP-IDF)](#sdkconfig-configuration-esp-idf)
> * [Embedding Binary Data](#embedding-binary-data)
> * [Uploading files to file system](#uploading-files-to-file-system)
> * [Over-the-Air (OTA) update](#over-the-air-ota-update)
>   * [Authentication and upload options](#authentication-and-upload-options)
> * [Using Arduino Framework with Staging version](#using-arduino-framework-with-staging-version)
> * [Arduino Core Wiki](#arduino-core-wiki)

### CPU Frequency

See [board_build.f_cpu](../projectconf/sections/env/options/platform/board_build.f_cpu.md#projectconf-board-build-f-cpu) option from [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf)

```ini
[env:myenv]
; set frequency to 160MHz
board_build.f_cpu = 160000000L
```

### FLASH Frequency

Please use `board_build.f_flash` option from [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) to change
a value. Possible values:

* `40000000L` (default)
* `80000000L`

```ini
[env:myenv]
; set frequency to 80MHz
board_build.f_flash = 80000000L
```

### FLASH Mode

Flash chip interface mode. This parameter is stored in the binary image
header, along with the flash size and flash frequency. The ROM bootloader
in the ESP chip uses the value of these parameters in order to know how to
talk to the flash chip.

Please use `board_build.flash_mode` option from [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) to change
a value. Possible values:

* `qio`
* `qout`
* `dio`
* `dout`

```ini
[env:myenv]
board_build.flash_mode = qio
```

### External RAM (PSRAM)

You can enable external RAM using the next extra [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags)
in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) depending on a framework type.

Framework [Arduino](../frameworks/arduino.md#framework-arduino):

```ini
[env:myenv]
platform = platformio/espressif32
framework = arduino
board = ...
build_flags =
    -DBOARD_HAS_PSRAM
    -mfix-esp32-psram-cache-issue
```

Framework [Espressif IoT Development Framework](../frameworks/espidf.md#framework-espidf):

```ini
[env:myenv]
platform = platformio/espressif32
framework = espidf
board = ...
build_flags =
    -DCONFIG_SPIRAM_CACHE_WORKAROUND
```

More details are located in the official ESP-IDF documentation -
[Support for external RAM](http://esp-idf.readthedocs.io/en/latest/api-guides/external-ram.html).

### Debug Level

Please use one of the next [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) to change debug level.
A [build_flags](../projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags) option could be used only the one time per
build environment. If you need to specify more flags, please separate them
with a new line or space.

Actual information is available in [Arduino for ESP32 Board Manifest](https://github.com/espressif/arduino-esp32/blob/master/boards.txt#L80).
Please scroll to `esp32.menu.DebugLevel` section.

```ini
[env:myenv]
platform = ...
board = ...
framework = arduino

;;;;; Possible options ;;;;;;

; None
build_flags = -DCORE_DEBUG_LEVEL=0

; Error
build_flags = -DCORE_DEBUG_LEVEL=1

; Warn
build_flags = -DCORE_DEBUG_LEVEL=2

; Info
build_flags = -DCORE_DEBUG_LEVEL=3

; Debug
build_flags = -DCORE_DEBUG_LEVEL=4

; Verbose
build_flags = -DCORE_DEBUG_LEVEL=5
```

### Upload Speed

You can set custom upload speed using  [upload_speed](../projectconf/sections/env/options/upload/upload_speed.md#projectconf-upload-speed) option
from [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf)

```ini
[env:myenv]
upload_speed = 9600
```

### Erase Flash

Please [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) the next command to erase the entire
flash chip (all data replaced with 0xFF bytes):

```default
> pio run --target erase

# or short version

> pio run -t erase
```

### Partition Tables

You can create a custom partitions table (CSV) following [ESP32 Partition Tables](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/partition-tables.html)
documentation. PlatformIO uses **default partition tables** depending on a
[framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) type:

* `default.csv` for [Arduino](../frameworks/arduino.md#framework-arduino)
  ([show pre-configured partition tables](https://github.com/espressif/arduino-esp32/blob/master/tools/partitions))
* `partitions_singleapp.csv` for [Espressif IoT Development Framework](../frameworks/espidf.md#framework-espidf)
  ([show pre-configured partition tables](https://github.com/espressif/esp-idf/blob/master/components/partition_table))

To override default table please use `board_build.partitions` option in
[“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

#### WARNING
SPIFFS partition **MUST** have configured “Type” as “data” and “SubType”
as “spiffs”. For example, `spiffs, data, spiffs, 0x291000, 1M,`

Examples:

```ini
; 1) A "partitions_custom.csv" in the root of project directory
[env:custom_table]
board_build.partitions = partitions_custom.csv

; 2) Switch between built-in tables
; https://github.com/espressif/arduino-esp32/tree/master/tools/partitions
; https://github.com/espressif/esp-idf/tree/master/components/partition_table
[env:custom_builtin_table]
board_build.partitions = no_ota.csv
```

### sdkconfig Configuration (ESP-IDF)

ESP-IDF projects use `sdkconfig` files to configure the SDK. By default,
PlatformIO generates `sdkconfig.<env>` (e.g. `sdkconfig.esp32dev` for
`[env:esp32dev]`). This file contains the full merged configuration and is
a build artifact, not a source file.

**Custom sdkconfig path**

Use `board_build.esp-idf.sdkconfig_path` to control where the generated
sdkconfig is written:

```ini
[env:myenv]
board_build.esp-idf.sdkconfig_path = sdkconfig.custom
```

**SDKCONFIG_DEFAULTS layering**

Instead of checking in the full generated `sdkconfig.<env>`, you can maintain
small defaults files containing only intentional overrides. Multiple files are
separated by semicolons — later files override earlier ones:

```ini
[env:myenv]
board_build.cmake_extra_args =
    -DSDKCONFIG_DEFAULTS="sdkconfig.common;sdkconfig.board"
```

This enables patterns like:

* `sdkconfig.common` — shared across all environments (committed)
* `sdkconfig.board` — board-specific overrides (committed)
* `sdkconfig.local` — developer-specific tweaks (gitignored)

Add `sdkconfig.*` to `.gitignore` and only check in the defaults files.
This keeps diffs clean and makes your configuration intent explicit.

See the [espidf-sdkconfig-defaults](https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-sdkconfig-defaults)
and [espidf-sdkconfig-custom-path](https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-sdkconfig-custom-path)
examples for working projects.

### Embedding Binary Data

Sometimes you have a file with some binary or text data that you’d like to
make available to your program - but you don’t want to reformat the file as
C source.

There are two options `board_build.embed_txtfiles` and `board_build.embed_files`
which can be used for embedding data. The only difference is that files specified
in `board_build.embed_txtfiles` option are null-terminated in the final binary.

```ini
[env:myenv]
platform = platformio/espressif32
board = ...
board_build.embed_txtfiles =
  src/private.pem.key
  src/certificate.pem.crt
  src/aws-root-ca.pem
```

#### NOTE
In case with ESP-IDF, these files also need to be specified in `CMakeLists.txt`
using the `target_add_binary_data` function.

The file contents will be added to the `.rodata` section in flash, and
are available via symbol names as follows:

```c
extern const uint8_t aws_root_ca_pem_start[] asm("_binary_src_aws_root_ca_pem_start");
extern const uint8_t aws_root_ca_pem_end[] asm("_binary_src_aws_root_ca_pem_end");
extern const uint8_t certificate_pem_crt_start[] asm("_binary_src_certificate_pem_crt_start");
extern const uint8_t certificate_pem_crt_end[] asm("_binary_src_certificate_pem_crt_end");
extern const uint8_t private_pem_key_start[] asm("_binary_src_private_pem_key_start");
extern const uint8_t private_pem_key_end[] asm("_binary_src_private_pem_key_end");
```

The names are generated from the full name of the file. Characters `/, .`,
etc. are replaced with underscores. The `_binary` + `_nested_folder` prefix
in the symbol name is added by “objcopy” and is the same for both text and binary files.

#### NOTE
With the ESP-IDF framework symbol names should not contain path to the files, for example
`_binary_private_pem_key_start` instead of `_binary_src_private_pem_key_start`.

See full example with embedding Amazon AWS certificates:

- [https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-aws-iot](https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-aws-iot)

### Uploading files to file system

1. Create new project using [PlatformIO IDE](../integration/ide/pioide.md#pioide) or initialize project using
   [PlatformIO Core (CLI)](../core/index.md#piocore) and [pio project init](../core/userguide/project/cmd_init.md#cmd-project-init) (if you have not initialized it yet)
2. Create `data` folder (it should be on the same level as `src` folder)
   and put files here. Also, you can specify own location for
   [data_dir](../projectconf/sections/platformio/options/directory/data_dir.md#projectconf-pio-data-dir)
3. Run “Upload File System image” task in [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use [PlatformIO Core (CLI)](../core/index.md#piocore)
   and [`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command with `uploadfs` target.

The `SPIFFS` file system is used by default in order to keep legacy project
compatible. To choose `LittleFS` or `FFat` as the file system, it should be
explicitly specified using `board_build.filesystem` option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf),
for example:

```ini
[env:myenv]
platform = platformio/espressif32
framework = arduino
board = ...
board_build.filesystem = littlefs
```

Possible  values for `board_build.filesystem` are `spiffs` (default), `littlefs` and `fatfs`.

To upload SPIFFS image using OTA update please specify `upload_port` /
`--upload-port` as IP address or mDNS host name (ending with the `*.local`).

Examples:

* [SPIFFS for Arduino](https://github.com/espressif/arduino-esp32/tree/master/libraries/SPIFFS/examples)
* [LittleFS for Arduino](https://github.com/espressif/arduino-esp32/tree/master/libraries/LittleFS/examples)
* [FFat for Arduino](https://github.com/espressif/arduino-esp32/tree/master/libraries/FFat/examples)
* [SPIFFS for ESP-IDF](https://github.com/espressif/esp-idf/tree/master/examples/storage/spiffs)

### Over-the-Air (OTA) update

#### WARNING
Please make sure to read the theory behind the OTA updates in the
[Over The Air Updates (OTA)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/ota.html)
article.

1. Create a new project using [PlatformIO Home](../home/index.md#piohome) or initialize a project via
   [PlatformIO Core (CLI)](../core/index.md#piocore) and [pio project init](../core/userguide/project/cmd_init.md#cmd-project-init) (if you have not initialized it yet)
2. Copy the [basicOTA](https://github.com/espressif/arduino-esp32/tree/master/libraries/ArduinoOTA/examples/BasicOTA)
   example for Arduino or [Simple OTA](https://github.com/espressif/esp-idf/tree/master/examples/system/ota/simple_ota_example) example for ESP-IDF to [src_dir](../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir)
   and configure your WiFi credentials
   (SSID and password).
3. Compile the project to ensure there are no syntax errors in the code.

To upload the binary you can either specify the upload address directly in the CLI
command using the [`pio run --upload-port`](../core/userguide/cmd_run.md#cmdoption-pio-run-upload-port) option:

```bash
pio run --target upload --upload-port IP_ADDRESS_HERE or mDNS_NAME.local
```

For example:

```none
pio run -t upload --upload-port 192.168.0.255
pio run -t upload --upload-port myesp32.local
```

Or use the `upload_port` option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf). Please note that you also
need to set [upload_protocol](../projectconf/sections/env/options/upload/upload_protocol.md#projectconf-upload-protocol) to `espota`:

```ini
[env:myenv]
upload_protocol = espota
upload_port = IP_ADDRESS_HERE or mDNS_NAME.local
```

For example:

```ini
[env:myenv]
platform = platformio/espressif32
board = esp32dev
framework = arduino
upload_protocol = espota
upload_port = 192.168.0.255
```

#### Authentication and upload options

You can pass additional options/flags to OTA uploader using
`upload_flags` option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf)

```ini
[env:myenv]
upload_protocol = espota
; each flag in a new line
upload_flags =
    --port=3232
```

Available flags

* `--port=ESP_PORT` ESP32 OTA Port. **Default 8266**
* `--auth=AUTH` Set authentication password
* `--spiffs` Use this option to transmit a SPIFFS image and do not flash
  the module

For the full list with available options please run

```bash
~/.platformio/packages/framework-arduinoespressif32/tools/espota.py --help

Usage: espota.py [options]

Transmit image over the air to the esp32 module with OTA support.

Options:
  -h, --help            show this help message and exit

  Destination:
    -i ESP_IP, --ip=ESP_IP
                        ESP32 IP Address.
    -I HOST_IP, --host_ip=HOST_IP
                        Host IP Address.
    -p ESP_PORT, --port=ESP_PORT
                        ESP32 ota Port. Default 3232
    -P HOST_PORT, --host_port=HOST_PORT
                        Host server ota Port. Default random 10000-60000

  Authentication:
    -a AUTH, --auth=AUTH
                        Set authentication password.

  Image:
    -f FILE, --file=FILE
                        Image file.
    -s, --spiffs        Use this option to transmit a SPIFFS image and do not
                        flash the module.

  Output:
    -d, --debug         Show debug output. And override loglevel with debug.
    -r, --progress      Show progress output. Does not work for ArduinoIDE
    -t TIMEOUT, --timeout=TIMEOUT
                        Timeout to wait for the ESP32 to accept invitation
```

#### WARNING
For windows users. To manage OTA check the ESP wifi network profile isn’t checked on public
be sure it’s on private mode\`\`

### Using Arduino Framework with Staging version

PlatformIO will install the latest Arduino Core for ESP32 from
[https://github.com/espressif/arduino-esp32](https://github.com/espressif/arduino-esp32). The [Git](https://git-scm.com)
should be installed in a system. To update Arduino Core to the latest revision,
please open [PlatformIO IDE](../integration/ide/pioide.md#pioide) and navigate to `PlatformIO Home > Platforms > Updates`.

1. Please install [PlatformIO IDE](../integration/ide/pioide.md#pioide)
2. Initialize a new project, open [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) and specify the link to the
   framework repository in [platform_packages](../projectconf/sections/env/options/platform/platform_packages.md#projectconf-env-platform-packages) section.
   For example,
   ```ini
   [env:esp32dev]
   platform = platformio/espressif32
   board = esp32dev
   framework = arduino
   platform_packages =
       platformio/framework-arduinoespressif32 @ https://github.com/espressif/arduino-esp32.git
   ```
3. Try to build the project
4. If you see build errors, then try to build this project using the same
   `stage` with Arduino IDE
5. If it works with Arduino IDE but doesn’t work with PlatformIO, then please
   [file a new issue](https://github.com/platformio/platform-espressif32/issuess)
   with attached information:
   - test project/files
   - detailed log of build process from Arduino IDE (please copy it from
     console to [https://hastebin.com](https://hastebin.com))
   - detailed log of build process from PlatformIO Build System (please copy
     it from console to [https://hastebin.com](https://hastebin.com))

### Arduino Core Wiki

Tips, tricks and common problems: [http://desire.giesecke.tk/index.php/2018/01/30/esp32-wiki-entries/](http://desire.giesecke.tk/index.php/2018/01/30/esp32-wiki-entries/)

## Examples

Examples are listed from [Espressif 32 development platform repository](https://github.com/platformio/platform-espressif32/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [espidf-sdkconfig-custom-path](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-sdkconfig-custom-path?utm_source=platformio.org&utm_medium=docs)
* [espidf-storage-sdcard](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-storage-sdcard?utm_source=platformio.org&utm_medium=docs)
* [arduino-usb-keyboard](https://github.com/platformio/platform-espressif32/tree/master/examples/arduino-usb-keyboard?utm_source=platformio.org&utm_medium=docs)
* [espidf-storage-spiffs](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-storage-spiffs?utm_source=platformio.org&utm_medium=docs)
* [espidf-exceptions](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-exceptions?utm_source=platformio.org&utm_medium=docs)
* [arduino-blink](https://github.com/platformio/platform-espressif32/tree/master/examples/arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [espidf-ble-eddystone](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-ble-eddystone?utm_source=platformio.org&utm_medium=docs)
* [espidf-ulp-adc](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-ulp-adc?utm_source=platformio.org&utm_medium=docs)
* [espidf-ulp-pulse](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-ulp-pulse?utm_source=platformio.org&utm_medium=docs)
* [espidf-arduino-wifiscan](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-arduino-wifiscan?utm_source=platformio.org&utm_medium=docs)
* [espidf-http-request](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-http-request?utm_source=platformio.org&utm_medium=docs)
* [espidf-arduino-blink](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-arduino-blink?utm_source=platformio.org&utm_medium=docs)
* [espidf-security-secureboot](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-security-secureboot?utm_source=platformio.org&utm_medium=docs)
* [espidf-hello-world](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-hello-world?utm_source=platformio.org&utm_medium=docs)
* [arduino-ble5-advertising](https://github.com/platformio/platform-espressif32/tree/master/examples/arduino-ble5-advertising?utm_source=platformio.org&utm_medium=docs)
* [espidf-peripherals-usb](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-peripherals-usb?utm_source=platformio.org&utm_medium=docs)
* [espidf-sdkconfig-defaults](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-sdkconfig-defaults?utm_source=platformio.org&utm_medium=docs)
* [espidf-peripherals-uart](https://github.com/platformio/platform-espressif32/tree/master/examples/espidf-peripherals-uart?utm_source=platformio.org&utm_medium=docs)
* [arduino-wifiscan](https://github.com/platformio/platform-espressif32/tree/master/examples/arduino-wifiscan?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Pinout Diagram](#pinout-diagram)
> * [Tools & Debug Probes](#tools-debug-probes)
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

### Pinout Diagram

**JTAG Wiring Connections**

| Board Pin   | JTAG Tool Pin   |
|-------------|-----------------|
| IO13        | TCK             |
| IO12        | TDI             |
| IO15        | TDO             |
| IO14        | TMS             |
| EN          | RST             |
| GND         | GND             |
![image](_static/images/platforms/espressif32_debug_pinout.jpg)

### Tools & Debug Probes

Supported debugging tools are listed in “Debug” column. For more detailed
information, please scroll table by horizontal.
You can switch between debugging [Tools & Debug Probes](../plus/debugging.md#debugging-tools) using
[debug_tool](../projectconf/sections/env/options/debug/debug_tool.md#projectconf-debug-tool) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf).

#### WARNING
You will need to install debug tool drivers depending on your system.
Please click on compatible debug tool below for the further instructions.

Boards listed below have on-board debug probe and **ARE READY** for debugging!
You do not need to use/buy external debug probe.

| Name                                                                                                                                                | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|---------|-------------|---------|-------|
| [Espressif ESP-WROVER-KIT](../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                                | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Kaluga-1 Kit](../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                                   | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1)             | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-DevKitM-1](../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                                    | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-USB-OTG](../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                                | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom)  | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Lion:Bit S3 STEM Dev Board](../boards/espressif32/lionbits3.md#board-espressif32-lionbits3)                                                        | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1) | ESP32S3 | 240MHz      | 8MB     | 320KB |

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                                                        | MCU     | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|-------------|---------|--------|
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16)        | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [AI Thinker ESP32-CAM](../boards/espressif32/esp32cam.md#board-espressif32-esp32cam)                                                                        | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ALKS ESP32](../boards/espressif32/alksesp32.md#board-espressif32-alksesp32)                                                                                | ESP32   | 240MHz      | 4MB     | 320KB  |
| [AZ-Delivery ESP-32 Dev Kit C V4](../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4)                                   | ESP32   | 240MHz      | 4MB     | 520KB  |
| [Adafruit ESP32 Feather](../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Adafruit ESP32-S2 Feather Development Board](../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32 V2](../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S2](../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 TFT](../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 No PSRAM](../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S3 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 TFT](../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit FunHouse](../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit ItsyBitsy ESP32](../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit MagTag 2.9](../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit MatrixPortal ESP32-S3](../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Metro ESP32-S2](../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Metro ESP32-S3](../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Adafruit QT Py ESP32](../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit QT Py ESP32-C3](../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S2](../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 No PSRAM](../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Qualia ESP32-S3 RGB666](../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Adafruit pyCamera S3](../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Ai-Thinker ESP-C3-M1-I-Kit](../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit)                                                  | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)                                                   | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [AirM2M CORE ESP32C3](../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3)                                                   | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Arduino Nano ESP32](../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32)                                                      | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [ArtronShop ATD1.47-S3](../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)                                                                     | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ArtronShop IOXESP32](../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)                                                                         | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ArtronShop IOXESP32PS](../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps)                                                                   | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Aventen S3 Sync](../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync)                                                               | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [BPI-Leaf-S3](../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3)                                                                           | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Blinker WiFiduino32S3](../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)                                                             | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Blinker WiFiduinoV2 (ESP32-C3)](../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3)                                                    | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Connaxio’s Espoir](../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir)                                                             | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Cytron Maker Feather AIoT S3](../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3)                        | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [D-duino-32](../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32)                                                                              | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DFRobot Beetle ESP32-C3](../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                                         | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [DFRobot Firebeetle 2 ESP32-E](../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)                            | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DFRobot Firebeetle 2 ESP32-S3](../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3)                         | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [DFRobot Romeo ESP32-S3](../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                                            | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [DOIT ESP32 DEVKIT V1](../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1)                                                  | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DOIT ESPduino32](../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)                                                         | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart](../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)                                                                          | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart 1A](../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)                                                                   | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart 1A v2](../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2)                                                            | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart G](../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)                                                                      | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Deneyap Mini](../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)                                                                          | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Deneyap Mini v2](../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)                                                                   | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Department of Alchemy MiniMain ESP32-S2](../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2)                                     | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Dongsen Tech Pocket 32](../boards/espressif32/pocket_32.md#board-espressif32-pocket-32)                                                                    | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32 FM DevKit](../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit)                                                                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32 Pico Kit](../boards/espressif32/pico32.md#board-espressif32-pico32)                                                                                  | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32-S3 PowerFeather](../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather)                                               | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ESP32S3 CAM LCD](../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                                                   | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ESP32vn IoT Uno](../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno)                                                               | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESPectro32](../boards/espressif32/espectro32.md#board-espressif32-espectro32)                                                                              | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESPino32](../boards/espressif32/espino32.md#board-espressif32-espino32)                                                                                    | ESP32   | 240MHz      | 4MB     | 320KB  |
| [EspinalLab ATMegaZero ESP32-S2](../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2)                                          | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [Espressif ESP32 Dev Module](../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                                                  | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C3-DevKitC-02](../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                                         | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C3-DevKitM-1](../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                                            | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C6-DevKitM-1](../boards/espressif32/esp32-c6-devkitm-1.md#board-espressif32-esp32-c6-devkitm-1)                                            | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S2-Saola-1](../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                                                  | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S3-Box](../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                                                  | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [FireBeetle-ESP32](../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                                                    | ESP32   | 240MHz      | 16MB    | 520KB  |
| [Franzininho WiFi](../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)                                            | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Franzininho WiFi Board](../boards/espressif32/esp32-s2-franzininho.md#board-espressif32-esp32-s2-franzininho)                                              | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Franzininho WiFi MSC](../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2)                                | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Freenove ESP32-Wrover](../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                             | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Frog Board ESP32](../boards/espressif32/frogboard.md#board-espressif32-frogboard)                                                                          | ESP32   | 240MHz      | 4MB     | 320KB  |
| [HONEYLemon](../boards/espressif32/honeylemon.md#board-espressif32-honeylemon)                                                                              | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Heltec WiFi Kit 32 (V3)](../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)                                           | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Heltec WiFi LoRa 32](../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                                                   | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Heltec WiFi LoRa 32 (V2)](../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)                                        | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Heltec WiFi LoRa 32 (V3)](../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3)                                        | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Heltec Wireless Stick](../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                                             | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Hornbill ESP32 Dev](../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)                                                                | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Hornbill ESP32 Minima](../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima)                                                       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [IoTaaP Magnolia](../boards/espressif32/iotaap_magnolia.md#board-espressif32-iotaap-magnolia)                                                               | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Kinetic Dynamics Nebula S3](../boards/espressif32/nebulas3.md#board-espressif32-nebulas3)                                                                  | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [LOGISENSES Senses Weizen](../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen)                                                    | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Lilka v2](../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2)                                                                                    | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [LilyGo T-Display-S3](../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3)                                                   | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [LilyGo T3-S3](../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                                                                        | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Lion:Bit Dev Board](../boards/espressif32/lionbit.md#board-espressif32-lionbit)                                                                            | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack AtomS3](../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                                                                  | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack CoreS3](../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                                                                  | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [M5Stack StampS3](../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                                                               | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [MH ET LIVE ESP32DevKIT](../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)                                                        | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MH ET LIVE ESP32MiniKit](../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit)                                                     | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MakerAsia KB32-FT](../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft)                                                                             | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MotorGo Mini 1 (ESP32-S3)](../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1)                                                       | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Munich Labs RedPill ESP32-S3](../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3)                                                  | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Namino Arancio](../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio)                                                                  | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Namino Rosso](../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)                                                                        | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Node32s](../boards/espressif32/node32s.md#board-espressif32-node32s)                                                                                       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [NodeMCU-32S](../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s)                                                                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-DevKit-LiPo](../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo)                                                    | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-EVB](../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                                                                          | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-GATEWAY](../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)                                                              | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy](../boards/espressif32/lopy.md#board-espressif32-lopy)                                                                                          | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy4](../boards/espressif32/lopy4.md#board-espressif32-lopy4)                                                                                       | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [Pycom WiPy3](../boards/espressif32/wipy3.md#board-espressif32-wipy3)                                                                                       | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [RYMCU ESP32-C3-DevKitM-1](../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                                    | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [RYMCU ESP32-DevKitC](../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                                   | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SG-O AirMon](../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon)                                                                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SQFMI Watchy v2.0](../boards/espressif32/watchy.md#board-espressif32-watchy)                                                                               | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Seeed Studio Edgebox-ESP-100](../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)                                                  | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Seeed Studio XIAO ESP32C3](../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3)                                               | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Seeed Studio XIAO ESP32C6](../boards/espressif32/seeed_xiao_esp32c6.md#board-espressif32-seeed-xiao-esp32c6)                                               | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [Seeed Studio XIAO ESP32S3](../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3)                                               | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Silicognition wESP32](../boards/espressif32/wesp32.md#board-espressif32-wesp32)                                                                            | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Smart Bee Data Logger](../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger)                                                         | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Smart Bee Motion](../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                                                                        | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Smart Bee Motion Mini](../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini)                                                         | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Smart Bee Motion S3](../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)                                                               | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Smart Bee S3](../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                                                                                    | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [SparkFun ESP32 IoT RedBoard](../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing](../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                                                                    | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing Plus](../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus)                                                     | ESP32   | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32 Thing Plus C](../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)                       | ESP32   | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32-S2 Thing Plus](../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)                          | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [SparkFun LoRa Gateway 1-Channel](../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel)               | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TAMC DPU ESP32](../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)                                                                            | ESP32   | 240MHz      | 8MB     | 320KB  |
| [TAMC Termod S3](../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3)                                                                  | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [TTGO LoRa32-OLED V1](../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)                                                             | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED V2](../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)                                                             | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED v2.1.6](../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)                                                       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T-Beam](../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                                                                           | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus)                                                  | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [TTGO T1](../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                                                                       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T7 V1.4 Mini32](../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)                                                     | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [Trueverit ESP32 Universal IoT Driver](../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                                | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Trueverit ESP32 Universal IoT Driver MK II](../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)                  | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Trueverit ESP32 Universal IoT Driver MK III](../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3)                 | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker FeatherS2](../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)                                                          | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker FeatherS2 Neo](../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo)                                              | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker FeatherS3](../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)                                                          | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker NanoS3](../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                                                                   | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Unexpected Maker PROS3](../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                                                                      | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker RMP](../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                                                                            | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker TinyS2](../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                                                                   | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker TinyS3](../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                                                                   | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Valetron Systems VALTRACK-V4MVF](../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3)                             | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Valetron Systems VALTRACK-V4VTS](../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3)                             | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [VintLabs ESP32 Devkit](../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1)                                                   | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS D1 MINI ESP32](../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32)                                                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS D1 R32](../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)                                                                    | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN C3 Mini](../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)                                                               | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN D32](../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                                                                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN D32 PRO](../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)                                                               | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S2 Mini](../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)                                                               | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S2 PICO](../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)                                                               | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S3](../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                                                                              | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [WEMOS LOLIN S3 Mini](../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)                                                               | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S3 PRO](../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)                                                                  | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [WEMOS LOLIN32](../boards/espressif32/lolin32.md#board-espressif32-lolin32)                                                                                 | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN32 Lite](../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)                                                                  | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WeAct Studio ESP32C3CoreBoard](../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard)                       | ESP32C3 | 160MHz      | 384KB   | 400KB  |
| [WeMos WiFi and Bluetooth Battery](../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)                                                            | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Wireless-Tag WT32-ETH01 Ethernet Module](../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01)                                                 | ESP32   | 240MHz      | 4MB     | 320KB  |
| [XinaBox CW02](../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02)                                                                        | ESP32   | 240MHz      | 4MB     | 320KB  |
| [cezerio dev ESP32C6](../boards/espressif32/cezerio_dev_esp32c6.md#board-espressif32-cezerio-dev-esp32c6)                                                   | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [cezerio mini dev ESP32C6](../boards/espressif32/cezerio_mini_dev_esp32c6.md#board-espressif32-cezerio-mini-dev-esp32c6)                                    | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [microS2](../boards/espressif32/micros2.md#board-espressif32-micros2)                                                                                       | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [oddWires IoT-Bus Io](../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                                                                         | ESP32   | 240MHz      | 4MB     | 320KB  |
| [oddWires IoT-Bus Proteus](../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus)                                                          | ESP32   | 240MHz      | 4MB     | 320KB  |
| [senseBox MCU-S2 ESP32-S2](../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2)                                            | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [uPesy ESP32 Wroom DevKit](../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)                                                              | ESP32   | 240MHz      | 4MB     | 320KB  |
| [uPesy ESP32 Wrover DevKit](../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover)                                                           | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 7](../boards/espressif32/unphone7.md#board-espressif32-unphone7)                                                                                   | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 8](../boards/espressif32/unphone8.md#board-espressif32-unphone8)                                                                                   | ESP32S3 | 240MHz      | 7.94MB  | 2.31MB |
| [unPhone 9](../boards/espressif32/unphone9.md#board-espressif32-unphone9)                                                                                   | ESP32S3 | 240MHz      | 7.94MB  | 8.31MB |

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-espressif32/releases)
of Espressif 32 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = espressif32
board = ...

; Specific version
[env:custom_stable]
platform = espressif32@x.y.z
board = ...
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-espressif32.git
board = ...
```

## Packages

| Name                                                                                                          | Description                                                                                                         |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [framework-arduinoespressif32](https://registry.platformio.org/tools/platformio/framework-arduinoespressif32) | Arduino Wiring-based Framework for the Espressif ESP32, ESP32-S and ESP32-C series of SoCs                          |
| [framework-espidf](https://registry.platformio.org/tools/platformio/framework-espidf)                         | Espressif IoT Development Framework. Official development framework for ESP32 chip                                  |
| [tool-cmake](https://registry.platformio.org/tools/platformio/tool-cmake)                                     | CMake is an open-source, cross-platform family of tools designed to build, test and package software                |
| [tool-dfuutil-arduino](https://registry.platformio.org/tools/platformio/tool-dfuutil-arduino)                 | Device Firmware Upgrade Utilities                                                                                   |
| [tool-esp-rom-elfs](https://registry.platformio.org/tools/platformio/tool-esp-rom-elfs)                       | ELF files of ROMs used by ESP32 series of chips                                                                     |
| [tool-esptoolpy](https://registry.platformio.org/tools/platformio/tool-esptoolpy)                             | A Python-based, open-source, platform-independent utility to communicate with the ROM bootloader in Espressif chips |
| [tool-idf](https://registry.platformio.org/tools/platformio/tool-idf)                                         | idf is a top-level config/build command line tool for ESP-IDF                                                       |
| [tool-mconf](https://registry.platformio.org/tools/platformio/tool-mconf)                                     | Fork of kconfig-frontends project with some modifications for use with ESP-IDF                                      |
| [tool-mkfatfs](https://registry.platformio.org/tools/platformio/tool-mkfatfs)                                 | Utility for creating FFat images                                                                                    |
| [tool-mklittlefs](https://registry.platformio.org/tools/platformio/tool-mklittlefs)                           | Utility for creating littlefs images for upload on the ESP8266                                                      |
| [tool-mkspiffs](https://registry.platformio.org/tools/platformio/tool-mkspiffs)                               | Tool to build and unpack SPIFFS images                                                                              |
| [tool-ninja](https://registry.platformio.org/tools/platformio/tool-ninja)                                     | Ninja is a small build system with a focus on speed                                                                 |
| [tool-openocd-esp32](https://registry.platformio.org/tools/platformio/tool-openocd-esp32)                     | Open On-Chip Debugger for Espressif ESP32                                                                           |
| [tool-riscv32-esp-elf-gdb](https://registry.platformio.org/tools/espressif/tool-riscv32-esp-elf-gdb)          | GNU GDB for Espressif ESP32 Xtensa MCUs (RISC-V Core)                                                               |
| [tool-xtensa-esp-elf-gdb](https://registry.platformio.org/tools/espressif/tool-xtensa-esp-elf-gdb)            | GNU GDB for Espressif ESP32 Xtensa MCUs (RISC-V Core)                                                               |
| [toolchain-esp32ulp](https://registry.platformio.org/tools/platformio/toolchain-esp32ulp)                     | Binutils fork with support for the Espressif ESP32 ULP co-processor                                                 |
| [toolchain-riscv32-esp](https://registry.platformio.org/tools/espressif/toolchain-riscv32-esp)                | GCC Toolchain for Espressif 32-bit RISC-V based MCUs                                                                |
| [toolchain-xtensa-esp-elf](https://registry.platformio.org/tools/platformio/toolchain-xtensa-esp-elf)         | GCC Toolchain for Espressif ESP32 Xtensa MCUs                                                                       |
| [toolchain-xtensa-esp32](https://registry.platformio.org/tools/espressif/toolchain-xtensa-esp32)              | GCC Toolchain for Espressif ESP32 Xtensa MCUs                                                                       |
| [toolchain-xtensa-esp32s2](https://registry.platformio.org/tools/espressif/toolchain-xtensa-esp32s2)          | GCC Toolchain for Espressif ESP32-S2 Xtensa MCUs                                                                    |
| [toolchain-xtensa-esp32s3](https://registry.platformio.org/tools/espressif/toolchain-xtensa-esp32s3)          | GCC Toolchain for Espressif ESP32-S3 Xtensa MCUs                                                                    |

#### WARNING
**Linux Users**:

> * Install “udev” rules [99-platformio-udev.rules](../core/installation/udev-rules.md#platformio-udev-rules)
> * Raspberry Pi users, please read this article
>   [Enable serial port on Raspberry Pi](https://hallard.me/enable-serial-port-on-raspberry-pi/).

**Windows Users:**

> Please check that you have a correctly installed USB driver from board
> manufacturer

## Frameworks

| Name                                                                            | Description                                                                                                                                                                                                                      |
|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Arduino](../frameworks/arduino.md#framework-arduino)                           | Arduino Wiring-based Framework allows writing cross-platform software to control devices attached to a wide range of Arduino boards to create all kinds of creative coding, interactive objects, spaces or physical experiences. |
| [Espressif IoT Development Framework](../frameworks/espidf.md#framework-espidf) | Espressif IoT Development Framework. Official development framework for ESP32 chip                                                                                                                                               |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by
  horizontally.

### 4D Systems

| Name                                                                                                                                                 | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### AI Thinker

| Name                                                                                 | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [AI Thinker ESP32-CAM](../boards/espressif32/esp32cam.md#board-espressif32-esp32cam) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### AZ-Delivery

| Name                                                                                                                      | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [AZ-Delivery ESP-32 Dev Kit C V4](../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4) | External | ESP32 | 240MHz      | 4MB     | 520KB |

### Adafruit

| Name                                                                                                                                                        | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Adafruit ESP32 Feather](../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Adafruit ESP32-S2 Feather Development Board](../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32 V2](../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [Adafruit Feather ESP32-S2](../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S2 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S2 TFT](../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S3 No PSRAM](../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Adafruit Feather ESP32-S3 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S3 TFT](../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit FunHouse](../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit ItsyBitsy ESP32](../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [Adafruit MagTag 2.9](../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit MatrixPortal ESP32-S3](../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Adafruit Metro ESP32-S2](../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Metro ESP32-S3](../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Adafruit QT Py ESP32](../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [Adafruit QT Py ESP32-C3](../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Adafruit QT Py ESP32-S2](../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit QT Py ESP32-S3 No PSRAM](../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Adafruit Qualia ESP32-S3 RGB666](../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Adafruit pyCamera S3](../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Ai-Thinker

| Name                                                                                                       | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Ai-Thinker ESP-C3-M1-I-Kit](../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)  | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### AirM2M

| Name                                                                                                      | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [AirM2M CORE ESP32C3](../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### Aiyarafun

| Name                                                                  | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Node32s](../boards/espressif32/node32s.md#board-espressif32-node32s) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Anderson & friends

| Name                                                                     | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Lilka v2](../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### April Brother

| Name                                                                                | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [April Brother ESPea32](../boards/espressif32/espea32.md#board-espressif32-espea32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Arduino

| Name                                                                                                   | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Arduino Nano ESP32](../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### ArtronShop

| Name                                                                                      | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ArtronShop ATD1.47-S3](../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)   | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [ArtronShop IOXESP32](../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ArtronShop IOXESP32PS](../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### Aventen

| Name                                                                                          | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Aventen S3 Sync](../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### BPI Tech

| Name                                                                              | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [BPI-Bit](../boards/espressif32/bpi-bit.md#board-espressif32-bpi-bit)             | No       | ESP32   | 160MHz      | 4MB     | 320KB |
| [BPI-Leaf-S3](../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Blinker

| Name                                                                                                     | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Blinker WiFiduino32](../boards/espressif32/wifiduino32.md#board-espressif32-wifiduino32)                | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [Blinker WiFiduino32S3](../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)          | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Blinker WiFiduinoV2 (ESP32-C3)](../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### CNRS

| Name                                                                              | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [CNRS AW2ETH](../boards/espressif32/cnrs_aw2eth.md#board-espressif32-cnrs-aw2eth) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Connaxio

| Name                                                                                            | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Connaxio’s Espoir](../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Cytron Technologies

| Name                                                                                                                                 | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Cytron Maker Feather AIoT S3](../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### DFRobot

| Name                                                                                                                                | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [DFRobot Beetle ESP32-C3](../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                 | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [DFRobot Firebeetle 2 ESP32-E](../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)    | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [DFRobot Firebeetle 2 ESP32-S3](../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [DFRobot Romeo ESP32-S3](../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                    | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [FireBeetle-ESP32](../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                            | External | ESP32   | 240MHz      | 16MB    | 520KB |

### DOIT

| Name                                                                                                       | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [DOIT ESP32 DEVKIT V1](../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [DOIT ESPduino32](../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)        | External | ESP32 | 240MHz      | 4MB     | 320KB |

### DSTIKE

| Name                                                                           | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [D-duino-32](../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Denky

| Name                                                                                  | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Denky D4 (PICO-V3-02)](../boards/espressif32/denky_d4.md#board-espressif32-denky-d4) | No      | ESP32 | 240MHz      | 8MB     | 320KB |
| [Denky32 (WROOM32)](../boards/espressif32/denky32.md#board-espressif32-denky32)       | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Department of Alchemy

| Name                                                                                                                    | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Department of Alchemy MiniMain ESP32-S2](../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### Dongsen Technology

| Name                                                                                     | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Dongsen Tech Pocket 32](../boards/espressif32/pocket_32.md#board-espressif32-pocket-32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### DycodeX

| Name                                                                           | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESPectro32](../boards/espressif32/espectro32.md#board-espressif32-espectro32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ESP32vn

| Name                                                                                          | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESP32vn IoT Uno](../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ETBoard

| Name                                                                  | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ETBoard](../boards/espressif32/etboard.md#board-espressif32-etboard) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Electronic SweetPeas

| Name                                                                                    | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Electronic SweetPeas ESP320](../boards/espressif32/esp320.md#board-espressif32-esp320) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### EspinalLab

| Name                                                                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [EspinalLab ATMegaZero ESP32-S2](../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |

### Espressif

| Name                                                                                                                                    | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESP32 Pico Kit](../boards/espressif32/pico32.md#board-espressif32-pico32)                                                              | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ESP32S3 CAM LCD](../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                               | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP-WROVER-KIT](../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                    | On-board | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32 Dev Module](../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                              | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-C3-DevKitC-02](../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                     | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-C3-DevKitM-1](../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                        | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-C6-DevKitC-1](../boards/espressif32/esp32-c6-devkitc-1.md#board-espressif32-esp32-c6-devkitc-1)                        | No       | ESP32C6 | 160MHz      | 8MB     | 320KB |
| [Espressif ESP32-C6-DevKitM-1](../boards/espressif32/esp32-c6-devkitm-1.md#board-espressif32-esp32-c6-devkitm-1)                        | External | ESP32C6 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Kaluga-1 Kit](../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                       | On-board | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Saola-1](../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                              | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S3-Box](../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                              | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-DevKitM-1](../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                        | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-USB-OTG](../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                    | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Espressif Systems

| Name                                                                                                                   | Debug   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Espressif ESP32-PICO-DevKitM-2](../boards/espressif32/esp32-pico-devkitm-2.md#board-espressif32-esp32-pico-devkitm-2) | No      | ESP32 | 240MHz      | 8MB     | 320KB |

### Fishino

| Name                                                                                             | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Fishino Piranha ESP-32](../boards/espressif32/piranha_esp32.md#board-espressif32-piranha-esp32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Franzininho

| Name                                                                                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Franzininho WiFi](../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)             | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Franzininho WiFi Board](../boards/espressif32/esp32-s2-franzininho.md#board-espressif32-esp32-s2-franzininho)               | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Franzininho WiFi MSC](../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### Fred

| Name                                                                               | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Frog Board ESP32](../boards/espressif32/frogboard.md#board-espressif32-frogboard) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Freenove

| Name                                                                                                                                               | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Freenove ESP32-Wrover](../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                    | External | ESP32   | 240MHz      | 4MB     | 320KB |

### HONEYLemon

| Name                                                                           | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [HONEYLemon](../boards/espressif32/honeylemon.md#board-espressif32-honeylemon) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Hardkernel

| Name                                                                              | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ODROID-GO](../boards/espressif32/odroid_esp32.md#board-espressif32-odroid-esp32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### Heltec

| Name                                                                                                                 | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Heltec WiFi Kit 32 (V3)](../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)    | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Heltec WiFi LoRa 32 (V3)](../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Heltec Automation

| Name                                                                                                                           | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Heltec WiFi Kit 32](../boards/espressif32/heltec_wifi_kit_32.md#board-espressif32-heltec-wifi-kit-32)                         | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [Heltec WiFi Kit 32 (V2)](../boards/espressif32/heltec_wifi_kit_32_v2.md#board-espressif32-heltec-wifi-kit-32-v2)              | No       | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec WiFi LoRa 32](../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                      | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Heltec WiFi LoRa 32 (V2)](../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)           | External | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec Wireless Stick](../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                | External | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec Wireless Stick Lite](../boards/espressif32/heltec_wireless_stick_lite.md#board-espressif32-heltec-wireless-stick-lite) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### Hornbill

| Name                                                                                                  | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Hornbill ESP32 Dev](../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)          | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Hornbill ESP32 Minima](../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### INEX

| Name                                                                              | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [INEX OpenKB](../boards/espressif32/inex_openkb.md#board-espressif32-inex-openkb) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Imbrios

| Name                                                                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Imbrios LogSens V1P1](../boards/espressif32/imbrios-logsens-v1p1.md#board-espressif32-imbrios-logsens-v1p1) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### IntoRobot

| Name                                                                            | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [IntoRobot Fig](../boards/espressif32/intorobot.md#board-espressif32-intorobot) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### IoTaaP

| Name                                                                                          | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [IoTaaP Magnolia](../boards/espressif32/iotaap_magnolia.md#board-espressif32-iotaap-magnolia) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### KITS

| Name                                                                           | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [KITS ESP32 EDU](../boards/espressif32/kits-edu.md#board-espressif32-kits-edu) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Kinetic Dynamics

| Name                                                                                       | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Kinetic Dynamics Nebula S3](../boards/espressif32/nebulas3.md#board-espressif32-nebulas3) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### LOGISENSES

| Name                                                                                                     | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [LOGISENSES Senses Weizen](../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Labplus

| Name                                                                                          | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Labplus mPython](../boards/espressif32/labplus_mpython.md#board-espressif32-labplus-mpython) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### LilyGo

| Name                                                                                                      | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [LilyGo T-Display](../boards/espressif32/lilygo-t-display.md#board-espressif32-lilygo-t-display)          | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [LilyGo T-Display-S3](../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [LilyGo T3-S3](../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                      | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Lion:Bit

| Name                                                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Lion:Bit Dev Board](../boards/espressif32/lionbit.md#board-espressif32-lionbit)             | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Lion:Bit S3 STEM Dev Board](../boards/espressif32/lionbits3.md#board-espressif32-lionbits3) | On-board | ESP32S3 | 240MHz      | 4MB     | 320KB |

### M5Stack

| Name                                                                                                               | Debug    | MCU     | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [M5Stack AtomS3](../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                         | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack Core ESP32](../boards/espressif32/m5stack-core-esp32.md#board-espressif32-m5stack-core-esp32)             | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack Core ESP32 16M](../boards/espressif32/m5stack-core-esp32-16M.md#board-espressif32-m5stack-core-esp32-16m) | No       | ESP32   | 240MHz      | 16MB    | 520KB  |
| [M5Stack Core2](../boards/espressif32/m5stack-core2.md#board-espressif32-m5stack-core2)                            | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack CoreS3](../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                         | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [M5Stack FIRE](../boards/espressif32/m5stack-fire.md#board-espressif32-m5stack-fire)                               | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack GREY ESP32](../boards/espressif32/m5stack-grey.md#board-espressif32-m5stack-grey)                         | No       | ESP32   | 240MHz      | 16MB    | 520KB  |
| [M5Stack StampS3](../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                      | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack Station](../boards/espressif32/m5stack-station.md#board-espressif32-m5stack-station)                      | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack Timer CAM](../boards/espressif32/m5stack-timer-cam.md#board-espressif32-m5stack-timer-cam)                | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack-ATOM](../boards/espressif32/m5stack-atom.md#board-espressif32-m5stack-atom)                               | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack-Core Ink](../boards/espressif32/m5stack-coreink.md#board-espressif32-m5stack-coreink)                     | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stamp-Pico](../boards/espressif32/m5stamp-pico.md#board-espressif32-m5stamp-pico)                               | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stick-C](../boards/espressif32/m5stick-c.md#board-espressif32-m5stick-c)                                        | No       | ESP32   | 240MHz      | 4MB     | 320KB  |

### MECT SRL

| Name                                                                                       | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Namino Arancio](../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Namino Rosso](../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)       | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### MGBOT

| Name                                                                                        | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [MGBOT IOTIK 32A](../boards/espressif32/mgbot-iotik32a.md#board-espressif32-mgbot-iotik32a) | No      | ESP32 | 240MHz      | 4MB     | 320KB |
| [MGBOT IOTIK 32B](../boards/espressif32/mgbot-iotik32b.md#board-espressif32-mgbot-iotik32b) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MH-ET Live

| Name                                                                                                    | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [MH ET LIVE ESP32DevKIT](../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)    | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [MH ET LIVE ESP32MiniKit](../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Magicblocks.io

| Name                                                                     | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [MagicBit](../boards/espressif32/magicbit.md#board-espressif32-magicbit) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MakerAsia

| Name                                                                            | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [MakerAsia KB32-FT](../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [MakerAsia Nano32](../boards/espressif32/nano32.md#board-espressif32-nano32)    | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### Microduino

| Name                                                                                                            | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Microduino Core ESP32](../boards/espressif32/microduino-core-esp32.md#board-espressif32-microduino-core-esp32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MotorGo

| Name                                                                                                  | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [MotorGo Mini 1 (ESP32-S3)](../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Munich Labs

| Name                                                                                                       | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Munich Labs RedPill ESP32-S3](../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### NodeMCU

| Name                                                                              | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [NodeMCU-32S](../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Noduino

| Name                                                                          | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Noduino Quantum](../boards/espressif32/quantum.md#board-espressif32-quantum) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### OLIMEX

| Name                                                                                                     | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [OLIMEX ESP32-DevKit-LiPo](../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-EVB](../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                       | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-GATEWAY](../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)           | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PRO](../boards/espressif32/esp32-pro.md#board-espressif32-esp32-pro)                       | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PoE](../boards/espressif32/esp32-poe.md#board-espressif32-esp32-poe)                       | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PoE-ISO](../boards/espressif32/esp32-poe-iso.md#board-espressif32-esp32-poe-iso)           | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### OROCA

| Name                                                                                 | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [OROCA EduBot](../boards/espressif32/oroca_edubot.md#board-espressif32-oroca-edubot) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Onehorse

| Name                                                                                                | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Onehorse ESP32 Dev Module](../boards/espressif32/onehorse32dev.md#board-espressif32-onehorse32dev) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### PowerFeather

| Name                                                                                                          | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESP32-S3 PowerFeather](../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### ProtoCentral

| Name                                                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ProtoCentral HealthyPi 4](../boards/espressif32/healthypi4.md#board-espressif32-healthypi4) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Pycom Ltd.

| Name                                                                        | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [Pycom GPy](../boards/espressif32/pycom_gpy.md#board-espressif32-pycom-gpy) | No       | ESP32 | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy](../boards/espressif32/lopy.md#board-espressif32-lopy)          | External | ESP32 | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy4](../boards/espressif32/lopy4.md#board-espressif32-lopy4)       | External | ESP32 | 240MHz      | 4MB     | 1.25MB |
| [Pycom WiPy3](../boards/espressif32/wipy3.md#board-espressif32-wipy3)       | External | ESP32 | 240MHz      | 4MB     | 1.25MB |

### Qmobot LLP

| Name                                                            | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Qchip](../boards/espressif32/qchip.md#board-espressif32-qchip) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### RYMCU

| Name                                                                                                                                                | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [RYMCU ESP32-C3-DevKitM-1](../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                            | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [RYMCU ESP32-DevKitC](../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                           | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |

### RoboHeart

| Name                                                                                                   | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [RoboHeart Hercules](../boards/espressif32/roboheart_hercules.md#board-espressif32-roboheart-hercules) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### RoboticsBrno

| Name                                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ALKS ESP32](../boards/espressif32/alksesp32.md#board-espressif32-alksesp32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### S.ODI

| Name                                                                                 | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [S.ODI Ultra v1](../boards/espressif32/s_odi_ultra.md#board-espressif32-s-odi-ultra) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### SG-O

| Name                                                                              | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SG-O AirMon](../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### SQFMI

| Name                                                                          | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SQFMI Watchy v2.0](../boards/espressif32/watchy.md#board-espressif32-watchy) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Seeed Studio

| Name                                                                                                          | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Seeed Studio Edgebox-ESP-100](../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)    | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Seeed Studio XIAO ESP32C3](../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Seeed Studio XIAO ESP32C6](../boards/espressif32/seeed_xiao_esp32c6.md#board-espressif32-seeed-xiao-esp32c6) | External | ESP32C6 | 160MHz      | 4MB     | 320KB |
| [Seeed Studio XIAO ESP32S3](../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Silicognition

| Name                                                                             | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Silicognition wESP32](../boards/espressif32/wesp32.md#board-espressif32-wesp32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Smart Bee

| Name                                                                                                | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Smart Bee Data Logger](../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Smart Bee Motion](../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Smart Bee Motion Mini](../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Smart Bee Motion S3](../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)       | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Smart Bee S3](../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                            | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### SparkFun

| Name                                                                                                                                          | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [SparkFun ESP32 IoT RedBoard](../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)             | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 MicroMod](../boards/espressif32/sparkfun_esp32micromod.md#board-espressif32-sparkfun-esp32micromod)                           | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 Thing Plus C](../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)         | External | ESP32   | 240MHz      | 16MB    | 320KB |
| [SparkFun ESP32-S2 Thing Plus](../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)            | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [SparkFun LoRa Gateway 1-Channel](../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### SparkFun Electronics

| Name                                                                                                    | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SparkFun ESP32 Thing](../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 Thing Plus](../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus) | External | ESP32 | 240MHz      | 16MB    | 320KB |

### T3 Foundation

| Name                                                                                             | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Deneyap Kart](../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)               | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart 1A](../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)        | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart 1A v2](../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart G](../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)           | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Deneyap Mini](../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)               | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Deneyap Mini v2](../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)        | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### TAMC

| Name                                                                                       | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [TAMC DPU ESP32](../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)           | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [TAMC Termod S3](../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### TTGO

| Name                                                                                                       | Debug    | MCU     | Frequency   | Flash   | RAM    |
|------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [TTGO LoRa32-OLED V1](../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)            | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED V2](../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)            | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED v2.1.6](../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)      | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T-Beam](../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                          | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [TTGO T-Watch](../boards/espressif32/ttgo-t-watch.md#board-espressif32-ttgo-t-watch)                       | No       | ESP32   | 240MHz      | 16MB    | 320KB  |
| [TTGO T1](../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                      | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T7 V1.3 Mini32](../boards/espressif32/ttgo-t7-v13-mini32.md#board-espressif32-ttgo-t7-v13-mini32)    | No       | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T7 V1.4 Mini32](../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)    | External | ESP32   | 240MHz      | 4MB     | 1.25MB |

### ThaiEasyElec

| Name                                                                     | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESPino32](../boards/espressif32/espino32.md#board-espressif32-espino32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Trueverit

| Name                                                                                                                                        | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Trueverit ESP32 Universal IoT Driver](../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Trueverit ESP32 Universal IoT Driver MK II](../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)  | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Trueverit ESP32 Universal IoT Driver MK III](../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Turta

| Name                                                                                       | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Turta IoT Node](../boards/espressif32/turta_iot_node.md#board-espressif32-turta-iot-node) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Unexpected Maker

| Name                                                                                                           | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Unexpected Maker FeatherS2](../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)             | External | ESP32S2 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker FeatherS2 Neo](../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker FeatherS3](../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)             | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker NanoS3](../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                      | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Unexpected Maker PROS3](../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                         | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker RMP](../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                               | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyPICO](../boards/espressif32/tinypico.md#board-espressif32-tinypico)                      | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyS2](../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                      | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyS3](../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                      | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### University of Sheffield

| Name                                                                      | Debug    | MCU     | Frequency   | Flash   | RAM    |
|---------------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [unPhone 7](../boards/espressif32/unphone7.md#board-espressif32-unphone7) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 8](../boards/espressif32/unphone8.md#board-espressif32-unphone8) | External | ESP32S3 | 240MHz      | 7.94MB  | 2.31MB |
| [unPhone 9](../boards/espressif32/unphone9.md#board-espressif32-unphone9) | External | ESP32S3 | 240MHz      | 7.94MB  | 8.31MB |

### Unknown

| Name                                                                              | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESP32 FM DevKit](../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Valetron Systems

| Name                                                                                                                            | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Valetron Systems VALTRACK-V4MVF](../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Valetron Systems VALTRACK-V4VTS](../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### VintLabs

| Name                                                                                                      | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [VintLabs ESP32 Devkit](../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### WEMOS

| Name                                                                                              | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [WEMOS D1 MINI ESP32](../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS D1 R32](../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)          | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN C3 Mini](../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)     | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [WEMOS LOLIN D32](../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                 | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN D32 PRO](../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)     | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S2 Mini](../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)     | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S2 PICO](../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)     | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S3](../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                    | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [WEMOS LOLIN S3 Mini](../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)     | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S3 PRO](../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)        | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [WEMOS LOLIN32](../boards/espressif32/lolin32.md#board-espressif32-lolin32)                       | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN32 Lite](../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)        | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WeMos WiFi and Bluetooth Battery](../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)  | External | ESP32   | 240MHz      | 4MB     | 320KB |

### WeAct Studio

| Name                                                                                                                                  | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [WeAct Studio ESP32C3CoreBoard](../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard) | External | ESP32C3 | 160MHz      | 384KB   | 400KB |

### Widora

| Name                                                                           | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Widora AIR](../boards/espressif32/widora-air.md#board-espressif32-widora-air) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### Wireless-Tag

| Name                                                                                                        | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Wireless-Tag WT32-ETH01 Ethernet Module](../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### XinaBox

| Name                                                                                 | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [XinaBox CW02](../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### YeaCreate

| Name                                                                                     | Debug   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [YeaCreate NSCREEN-32](../boards/espressif32/nscreen-32.md#board-espressif32-nscreen-32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### cezerio

| Name                                                                                                                     | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [cezerio dev ESP32C6](../boards/espressif32/cezerio_dev_esp32c6.md#board-espressif32-cezerio-dev-esp32c6)                | External | ESP32C6 | 160MHz      | 4MB     | 320KB |
| [cezerio mini dev ESP32C6](../boards/espressif32/cezerio_mini_dev_esp32c6.md#board-espressif32-cezerio-mini-dev-esp32c6) | External | ESP32C6 | 160MHz      | 4MB     | 320KB |

### microS2

| Name                                                                  | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [microS2](../boards/espressif32/micros2.md#board-espressif32-micros2) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |

### oddWires

| Name                                                                                               | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [oddWires IoT-Bus Io](../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [oddWires IoT-Bus Proteus](../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### senseBox

| Name                                                                                                             | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [senseBox MCU-S2 ESP32-S2](../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### u-blox

| Name                                                                                   | Debug   | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [u-blox NINA-W10 series](../boards/espressif32/nina_w10.md#board-espressif32-nina-w10) | No      | ESP32 | 240MHz      | 2MB     | 320KB |

### uPesy

| Name                                                                                              | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [uPesy ESP32 Wroom DevKit](../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)    | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [uPesy ESP32 Wrover DevKit](../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover) | External | ESP32 | 240MHz      | 4MB     | 320KB |
