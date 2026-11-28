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

<a id="framework-espidf"></a>

# Espressif IoT Development Framework

* **Configuration:**
  [framework](../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework) = `espidf`

Espressif IoT Development Framework. Official development framework for ESP32 chip

> ##### Contents
> 
> * [Tutorials](#tutorials)
> * [Configuration](#configuration)
> * [Limitations](#limitations)
> * [Platforms](#platforms)
> * [Examples](#examples)
> * [Debugging](#debugging)
> * [Boards](#boards)
<!-- Copyright (c) 2020-present PlatformIO <contact@platformio.org>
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

* [Get started with ESP-IDF and ESP32-DevKitC: debugging, unit testing, project analysis](../tutorials/espressif32/espidf_debugging_unit_testing_analysis.md#tutorial-espressif32-espidf-debugging-unit-testing-analysis)
* Book: [Developing IoT Projects with ESP32: Automate your home or business with inexpensive Wi-Fi devices](https://www.amazon.com/Developing-IoT-Projects-ESP32-inexpensive-ebook-dp-B093CCWGDP/dp/B093CCWGDP/) (using the PlatformIO with ESP-IDF)

#### NOTE
Each release of the [Espressif 32](../platforms/espressif32.md#platform-espressif32) platform uses a specific version of ESP-IDF. The latest version of the platform only supports the latest stable version of the framework.

## Configuration

> * [Project Structure](#project-structure)
> * [ESP-IDF components](#esp-idf-components)
> * [ULP coprocessor programming](#ulp-coprocessor-programming)
> * [Security Features](#security-features)
>   * [Flash Encryption](#id3)
>   * [Secure Bootloader](#secure-bootloader)
>   * [NVS Encryption: Flash Encryption-Based Scheme](#nvs-encryption-flash-encryption-based-scheme)

The general project configuration (default optimization level, bootloader configuration
partition tables, etc) is set in a single file called `sdkconfig` in the root folder
of the project. This configuration file can be modified via a special target called
`menuconfig` (PlatformIO v4.3.0 greater is required):

```none
pio run -t menuconfig
```

#### WARNING
ESP-IDF requires some extra tools to be installed in your system in order to build
firmware for supported chips. Most of these tools are available in PlatformIO
ecosystem as standalone packages, but in order to use configuration tool called
`menuconfig` several additional packages need to be installed on Linux-based
systems:

```none
libncurses5-dev flex bison
```

More details about required packages can be found in the official ESP-IDF documentation -
[Standard Setup of Toolchain for Linux](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/linux-setup.html).

#### HINT
If menuconfig is not showed properly in the integrated VS Code terminal try changing
the default terminal shell by clicking the dropdown menu on the top-right of the
terminal panel and selectiing the `Select Default Shell` option.

#### HINT
In case the `UP` and `DOWN` arrows don’t work in menuconfig try using the `J`
key to move the cursor down and `K` to move the cursor up. Another option is to use
`-` and `+` keys on the numeric keypad.

### Project Structure

The ESP-IDF framework requires an unusual project structure because most of the framework
configuration is performed by the native for the ESP-IDF build system called `CMake`.

A typical PlatformIO project for the ESP-IDF framework must have the following structure:

```none
project_dir
├── include
├── src
│    ├── CMakeLists.txt
│    └── main.c
├── CMakeLists.txt
└── platformio.ini
```

#### TIP
It’s also possible to use the default ESP-IDF project structure with `main` folder.
To specify `main` as the folder with source files use [src_dir](../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir)
option, for example:

```ini
[platformio]
src_dir = main

[env:esp32dev]
platform = platformio/espressif32
framework = espidf
board = esp32dev
```

Besides the files related to PlatformIO project, there are several additional
ESP-IDF-specific files: the main `CMakeLists.txt`, project-specific `CMakeLists.txt`
in [src_dir](../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir) and optional default configuration file `sdkconfig.defaults`.
`CMakeLists.txt` files enable features supported by the ESP-IDF’s build system, e.g.
ULP configuration, adding extra components, etc. A typical `CMakeLists.txt` file in
the root folder has the following content:

```cmake
# The following lines of boilerplate have to be in your project's CMakeLists
# in this exact order for cmake to work correctly
cmake_minimum_required(VERSION 3.16.0)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(project-name)
```

The second `CMakeLists.txt` in [src_dir](../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir) is responsible for
controlling the build process of the component and its integration into the overall
project. The minimal component `CMakeLists.txt` file simply registers the component to
the build system using `idf_component_register`:

```cmake
idf_component_register(SRCS "foo.c" "bar.c")
```

The files specified using `idf_component_register` are used **ONLY** for generating
build configurations, but it’s highly recommended to specify all application source
files in order to keep the project compatible with the usual ESP-IDF workflow.

#### WARNING
By default PlatformIO expects source files to be located in the `src` folder. At
the same time, the default location for source files within the ESP-IDF build system
is a special folder with the name `main`. Renaming the main component may require
users to manually specify additional dependencies:

```cmake
idf_component_register(SRCS "main.c" REQUIRES idf::mbedtls)
```

More details in the official ESP-IDF documentation -
[Renaming main component](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/build-system.html?highlight=rename#renaming-main-component).

Due to the current limitations of CMake file-based API, there is no way of generating
build configuration for source files written in various programming languages if they
are not specified in  `idf_component_register` command. If your project contains
libraries written in languages that differ from the language used for the main
application you need to create an empty file with the desired extension (e.g. `*.cpp`
for `C++`) in order to force CMake generate build configuration for this language.

#### NOTE
Build configuration generated for source files specified in `idf_component_register`
is also used as the base build environment for project sources (including libraries).

### ESP-IDF components

ESP-IDF modules as modular pieces of standalone code might be useful for structuring
reusable code or including third party components that aren’t part of ESP-IDF.

These components contain either a single `CMakeLists.txt` file which controls the
build process of the component and its integration into the overall project. An
optional `Kconfig` file defines the component configuration options that can be set
via `menuconfig`. Some components may also include `Kconfig.projbuild` and
`project_include.cmake` files, which are special files for overriding parts of the
project. All valid components will be compiled as static libraries and linked to the
final firmware. There are two possible ways of adding extra components to PlatformIO
project:

* By adding a new component to an optional folder called `components` in the root of
  your project. This folder will be automatically scanned for valid components.
* Using `EXTRA_COMPONENT_DIRS` option in the root `CMakeLists.txt` file. This option
  represents a list of extra directories to search for components.

An example of specifying `esp-aws-iot` as an extra component:

```cmake
# The following lines of boilerplate have to be in your project's CMakeLists
# in this exact order for cmake to work correctly
cmake_minimum_required(VERSION 3.16)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
list(APPEND EXTRA_COMPONENT_DIRS esp-aws-iot)
project(subscribe_publish)
```

#### WARNING
Since [src_dir](../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir) is also passed to CMake as an extra component,
you should only append to `EXTRA_COMPONENT_DIRS` variable in order not to override
the default package.

Since the build may not work correctly if the full path to sources is greater than 250
characters (see `CMAKE_OBJECT_PATH_MAX`) it might be a good idea to keep modules close
to the project files.

### ULP coprocessor programming

If you want to take measurements using ADC, internal temperature sensor or external
I2C sensors, while the main processors are in deep sleep mode you need to use ULP
coprocessor. At the moment ULP can be used only with the [Espressif IoT Development Framework](#framework-espidf).

All ULP code, usually written in assembly in files with `.S` extension,
must be placed into a separate directory with the name `ulp` in the root folder
of your project. So your project structure should look like this:

```none
project_dir
├── include
├── src
│    ├── CMakeLists.txt
│    └── main.c
├── ulp
│    └── ulp_code.S
├── CMakeLists.txt
└── platformio.ini
```

Since PlatformIO uses the code model generated by CMake it’s mandatory to specify ULP
source files in `CMakeLists.txt` as well. An example of typical `CMakeLists.txt`
for ULP:

```cmake
idf_component_register(SRCS "ulp_adc_example_main.c")
#
# ULP support additions to component CMakeLists.txt.
#
# 1. The ULP app name must be "ulp_main"
set(ulp_app_name ulp_main)
#
# 2. Specify all assembly source files.
#    Paths are relative because ULP files are placed into a special directory "ulp"
#    in the root of the project
set(ulp_s_sources "../ulp/adc.S")
#
# 3. List all the component source files which include automatically
#    generated ULP export file, ${ulp_app_name}.h:
set(ulp_exp_dep_srcs "ulp_adc_example_main.c")
#
# 4. Call function to build ULP binary and embed in project using the argument
#    values above.
ulp_embed_binary(${ulp_app_name} ${ulp_s_sources} ${ulp_exp_dep_srcs})
```

See full examples with ULP coprocessor programming:

- [https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-ulp-adc](https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-ulp-adc)
- [https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-ulp-pulse](https://github.com/platformio/platform-espressif32/tree/develop/examples/espidf-ulp-pulse)

More details are located in the official ESP-IDF documentation -
[ULP coprocessor programming](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/ulp.html#accessing-ulp-program-variable).

### Security Features

#### WARNING
This functionality can **brick your device** if used incorrectly.

**Proceed with extreme caution. Everything you do is at your own risk.**

#### WARNING
By default, enabling Flash Encryption and/or Secure Boot will disable JTAG debugging.
On first boot, the bootloader will burn an eFuse bit to permanently disable JTAG at the
same time it enables the other features.

#### TIP
It’s strongly recommended to test the security features using
the vendor-provided QEMU emulator.

#### NOTE
When enabling the Flash Encryption and Secure Boot v2 together, the
Flash Encryption should be enabled first.

#### NOTE
To use this functionality, the version of the [espressif32](https://registry.platformio.org/platforms/platformio/espressif32) development platform must be **v6.12.0 or later**.

Before you begin working with these security features, make sure to carefully
read the official documentation provided by the vendor. Here are several useful
pages to get started:

- [Security Features Overview](https://docs.espressif.com/projects/esp-idf/en/release-v5.4/esp32/security/security.html)
- [Flash Encryption](https://docs.espressif.com/projects/esp-idf/en/release-v5.4/esp32/security/flash-encryption.html)
- [Flash Encryption section from ESP-IDF Programming Guide](https://espressif-docs.readthedocs-hosted.com/projects/esp-idf/en/latest/security/flash-encryption.html)
- [Secure Boot v2](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html)
- [Secure Boot section from ESP-IDF Programming Guide](https://espressif-docs.readthedocs-hosted.com/projects/esp-idf/en/latest/security/secure-boot.html)
- [Vulnerabilities](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/vulnerabilities.html)

#### Flash Encryption

#### WARNING
Enabling flash encryption limits the options for further updates of your device.
Before using this feature, make sure to read the entire page and fully
understand the implications.

#### WARNING
Enabling flash encryption will increase the size of the bootloader, which might
require updating partition table offset.

Flash encryption is intended for encrypting the contents of the ESP32’s off-chip flash memory. Once this feature is enabled, firmware is flashed as plaintext, and then the data is encrypted in place on the first boot. As a result, physical readout of flash will not be sufficient to recover most flash contents.

It’s recommended to read the official [Flash Encryption Programming Guide](https://docs.espressif.com/projects/esp-idf/en/v5.4.1/esp32/security/flash-encryption.html) to understand the overall workflow before getting started. Here’s an adapted version of that page that uses PlatformIO packages to enable the Flash Encryption Feature on ESP32 ECO V3 target:

1. Ensure that you have an ESP32 device with default Flash Encryption eFuse settings as shown in [Relevant eFuses](https://docs.espressif.com/projects/esp-idf/en/v5.4.1/esp32/security/flash-encryption.html#flash-encryption-efuse). At this point, the Flash Encryption must not be already enabled on the chip.
2. Generate a Flash Encryption key

A random Flash Encryption key can be generated by running:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espsecure.py generate_flash_encryption_key my_flash_encryption_key.bin
```

Set the `board_build.encryption_key` option in your `platformio.ini` file to
the name of the key:

```ini
[env:esp32dev]
platform = platformio/espressif32
framework = espidf
...
board_build.encryption_key = my_flash_encryption_key.bin
```

1. Burn the Flash Encryption key into eFuse

#### WARNING
Burning this key into eFuse is a permanent action and cannot be undone.

Where `$PORT` is the serial port of your target device:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT burn_key flash_encryption my_flash_encryption_key.bin
```

1. Burn the `FLASH_CRYPT_CNT` eFuse

If you only want to enable Flash Encryption in Development mode and want to keep the ability to disable it in the future, Update the `FLASH_CRYPT_CNT` value in the below command from `127` to `0x1` (not recommended for production).

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT --chip esp32 burn_efuse FLASH_CRYPT_CNT 127
```

In the case of ESP32, you also need to burn the `FLASH_CRYPT_CONFIG` fuse. It can be done by running:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT --chip esp32 burn_efuse FLASH_CRYPT_CONFIG 0xF
```

1. Burn Flash Encryption-related security eFuses

#### NOTE
For production use cases, it is highly recommended to burn all the eFuses listed below.

- `DISABLE_DL_ENCRYPT` - Disable the UART bootloader encryption access
- `DISABLE_DL_DECRYPT` - Disable the UART bootloader decryption access
- `DISABLE_DL_CACHE` - Disable the UART bootloader flash cache access
- `JTAG_DISABLE` - Disable the JTAG

The respective eFuses can be burned by running:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py burn_efuse --port $PORT EFUSE_NAME 0x1
```

1. Write protect security eFuses

After burning the respective eFuses, we need to `write_protect` the security configurations.
It can be done by burning following eFuse:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT write_protect_efuse DIS_CACHE
```

#### WARNING
The write protection of above eFuse also write protects multiple other eFuses. Please refer to the ESP32 eFuse table for more details.

1. Configure the project

Flash Encryption release mode can be set in the your `sdkconfig.defaults` as follows:

```bash
# Enable Flash Encryption on boot
CONFIG_SECURE_FLASH_ENC_ENABLED=y

# Select the RELEASE mode
CONFIG_SECURE_FLASH_ENCRYPTION_MODE_RELEASE=y

# Select UART ROM download mode (permanently disabled (recommended))
CONFIG_SECURE_DISABLE_ROM_DL_MODE=y

# Select the appropriate bootloader log verbosity (for example info)
CONFIG_BOOTLOADER_LOG_LEVEL_INFO=y
```

#### WARNING
Note that once release mode is selected, the `DISABLE_DL_ENCRYPT` and `DISABLE_DL_DECRYPT` eFuse bits will be burned to disable Flash Encryption hardware in ROM download mode

1. Add extra upload flags

Since the Flash Encryption feature was enabled in advance and we’re uploading pre-encrypted binaries, we need to add a special `--force` flag to the upload process using an extra script:

```ini
[env:esp32dev]
platform = platformio/espressif32
framework = espidf
...
extra_scripts = force_upload.py
...
```

The `force_upload.py` file should contain the following:

```python
Import ("env")

env.Append(UPLOADCMD=" ".join(["$UPLOADCMD", "--force"]))
```

1. Build, Encrypt and Upload the binaries

The project can be built via the usual `run` command.

```bash
pio run
```

The encrypted binaries can be generated by running the `encrypt` target:

```bash
pio run -t encrypt
```

To upload the encrypted binaries run the combination of the `encrypt` and `upload` targets:

```bash
pio run -t encrypt -t upload
```

1. Secure the ROM download mode

#### WARNING
Please perform the following step at the very end after enabling Flash Encryption and Secure Boot features.
Once this eFuse is burned, the espefuse tool can no longer be used to burn additional eFuses.

Disable UART ROM DL mode:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT burn_efuse UART_DOWNLOAD_DIS
```

1. Delete Flash Encryption key on host

Once the Flash Encryption has been enabled for the device, the key must be deleted immediately. This ensures that the host can’t produce encrypted binaries for the same device going forward. This step is important to reduce the vulnerability of the Flash Encryption key.

#### Secure Bootloader

Secure Boot protects a device from running any unauthorized (i.e., unsigned) code by checking that each piece of software that is being booted is signed. On an ESP32, these pieces of software include the second stage bootloader and each application binary. Note that the first stage (ROM) bootloader does not require signing as it is ROM code and thus cannot be changed.

#### WARNING
Only Secure Boot v2 is supported

#### WARNING
The Secure Boot v2 option is available on ESP32 chips starting from
revision v3.0. To enable this option in `menuconfig`,
set `CONFIG_ESP32_REV_MIN` to v3.0 or higher.

#### WARNING
If Secure Boot or Flash Encryption is enabled, the reset method is set
to `no_reset` to stay in the bootloader after uploading.

#### NOTE
Turning on Secure Boot increases the bootloader size,
which may require adjusting the partition table offset.

#### NOTE
By default, the bootloader binary is not programmed unless the
`CONFIG_SECURE_BOOT_FLASH_BOOTLOADER_DEFAULT` option is explicitly enabled
in your `sdkconfig` file.

It’s recommended to read the official [Secure Boot Programming Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html) to understand the overall workflow before getting started. Here’s an adapted version of that page that uses PlatformIO packages to build,
sign and upload binaries:

#### WARNING
The instructions below are intended for ESP32 targets. For other variants open [Secure Boot Programming Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html) and select your target from the menu on the left.

1. Generate Secure Boot Signing Private Key:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espsecure.py generate_signing_key --version 2 --scheme rsa3072 secure_boot_signing_key.pem
```

#### HINT
For production environments, we recommend generating the key pair using OpenSSL or another industry-standard encryption program.

#### NOTE
`secure_boot_signing_key.pem`  is the default key name. If you change it, don’t forget to update your project configuration accordingly. For example,
by adding the `CONFIG_SECURE_BOOT_SIGNING_KEY="my_sb_signing_key.pem"`
option to your `sdkconfig.defaults`.

1. Generate Public Key Digest:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espsecure.py digest_sbv2_public_key --keyfile secure_boot_signing_key.pem --output digest.bin
```

1. Burn the key digest in eFuse:

Where `$PORT` is the serial port of your target device:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT --chip esp32 burn_key secure_boot_v2 digest.bin
```

1. Enable Secure Boot:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT --chip esp32 burn_efuse ABS_DONE_1
```

1. Burn security eFuses:

- `JTAG_DISABLE`: Disable the JTAG.

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py burn_efuse --port $PORT JTAG_DISABLE 0x1
```

1. Burn Secure Boot related eFuses

The Secure Boot digest burned in the eFuse must be kept readable otherwise the Secure Boot operation would result in a failure. To prevent the accidental enabling of read protection for this key block, the following eFuse needs to be burned:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py -p $PORT write_protect_efuse RD_DIS
```

#### WARNING
After burning above-mentioned eFuse, the read protection can’t be enabled for any key. For example, if Flash Encryption which requires read protection for its key is not enabled at this point, then it can’t be enabled afterwards. Please ensure that no eFuse keys are going to need read protection after completing this step.

1. Configure the project:

The Secure Boot can be enabled either by running the `pio run -t menuconfig`
target and setting `Security features -> Enable hardware Secure Boot` option.

#### NOTE
For ESP32, Secure Boot v2 is available only for ESP32 ECO3 onwards.
To view the Secure Boot v2 option the chip revision should be changed to
revision v3.0 (ECO3). To change the chip revision, run the `menuconfig`
target and set `Minimum Supported ESP32 Revision` to `Rev 3.0 (ECO3)` in `Component Config -> Hardware Settings -> Chip Revision`

or directly in the `sdkconfig.defaults` file:

```bash
# ESP32-specific settings
CONFIG_ESP32_REV_MIN_3=y

# Secure Boot settings
CONFIG_SECURE_BOOT=y
CONFIG_SECURE_BOOT_V2_ENABLED=y
```

#### NOTE
By default PlatformIO won’t automatically sign any built binaries,
unless the `CONFIG_SECURE_BOOT_BUILD_SIGNED_BINARIES` option is set.

1. Build, Sign and Upload the binaries:

The project can be built via the usual `run` command.

```bash
pio run
```

Signed binaries will be generated automatically if the `CONFIG_SECURE_BOOT_BUILD_SIGNED_BINARIES` option is enabled.
Alternatively, they can be generated by running the `sign` target:

```bash
pio run -t sign
```

To upload the signed binaries run the usual `upload` target
(if the `CONFIG_SECURE_BOOT_BUILD_SIGNED_BINARIES` option is enabled)
or use the combination of the `sign` and `upload` targets:

```bash
pio run -t sign -t upload
```

#### NOTE
By default the bootloader binary is not uploaded when Secure Boot is enabled
unless the `SECURE_BOOT_FLASH_BOOTLOADER_DEFAULT` is enabled.
As an alternative, there is a special target `pio run -t sign -t upload-bootloader` that can be used to upload only the signed bootloader binary.

1. Secure the ROM download mode:

#### WARNING
Please perform the following step at the very end.
After this eFuse is burned, the `espefuse` tool can no longer
be used to burn additional eFuses.

Burn the fuse that disables the UART ROM download mode

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espefuse.py --port $PORT burn_efuse UART_DOWNLOAD_DIS
```

#### NOTE
It is recommended to store the Secure Boot key in a highly secure place. A physical or a cloud HSM may be used for secure storage of the Secure Boot private key.

#### NVS Encryption: Flash Encryption-Based Scheme

#### WARNING
The instructions below are intended for ESP32 targets. For other variants open [Secure Boot Programming Guide](https://docs.espressif.com/projects/esp-idf/en/v5.4.1/esp32/security/security-features-enablement-workflows.html#enable-nvs-encryption-externally) and select your target from the menu on the left.

#### NOTE
In this scheme, the keys required for NVS encryption are stored in yet another partition, which is protected using Flash Encryption. Therefore, enabling Flash Encryption becomes a prerequisite for NVS encryption here.

#### NOTE
An application requiring NVS encryption support (using the Flash Encryption-based scheme) needs to be compiled with a key-partition of the type data and subtype `nvs_keys`. This partition should be marked as encrypted and its size should be the minimum partition size (4 KB).

#### NOTE
NVS encryption is enabled by default when Flash Encryption is enabled. This is done because Wi-Fi driver stores credentials (like SSID and passphrase) in the default NVS partition. It is important to encrypt them as default choice if platform-level encryption is already enabled.

It’s recommended to read the official [NVS Encryption Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/nvs_encryption.html) to understand the overall workflow before getting started. Here’s an adapted version of that page that uses PlatformIO packages to build,
sign and upload binaries:

1. Generate the NVS encryption key

The NVS Encryption key can be generated using the following command. This key is then flashed on the chip and protected with the help of Flash Encryption features

```bash
pio pkg exec --package "platformio/framework-espidf" -- components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py generate-key --keyfile nvs_encr_key.bin
```

This command will generate the respective key in the `keys` folder.

1. Generate an encrypted NVS partition

On this step we need to generate an encrypted NVS partition from a special CSV file. Please refer to [Generate Encrypted NVS Partition](https://docs.espressif.com/projects/esp-idf/en/v5.4.1/esp32/api-reference/storage/nvs_partition_gen.html#generate-encrypted-nvs-partition) and [CSV File Format](https://docs.espressif.com/projects/esp-idf/en/v5.4.1/esp32/api-reference/storage/nvs_partition_gen.html#nvs-csv-file-format) for more details.

```bash
pio pkg exec --package "platformio/framework-espidf" -- components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py encrypt nvs_data.csv nvs_encr_partition.bin 0x121000 --inputkey keys/nvs_encr_key.bin
```

- `nvs_data.csv` - a CSV file which contains the NVS data
- `0x121000` is the NVS partition offset according to your partition table
- `keys/nvs_encr_key.bin` is an encryption key generated on the previous step

1. Configure the project

The NVS encryption using Flash Encryption can be enabled in your `sdkconfig.defaults` as follows:

```bash
CONFIG_NVS_ENCRYPTION=y
CONFIG_NVS_SEC_KEY_PROTECT_USING_FLASH_ENC=y
```

1. Flash NVS partition and NVS encryption keys

#### NOTE
If Flash Encryption is enabled, the `nvs_key` partition need to be encrypted using Flash Encryption key before flashing.

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- espsecure.py encrypt_flash_data --keyfile my_flash_encryption_key.bin --address 0x120000
--output keys/nvs_encr_key-encrypted.bin keys/nvs_encr_key.bin
```

- `my_flash_encryption_key.bin` - is your Flash Encryption Key
- `0x120000` is the NVS Key partition offset according to your partition table
- `keys/nvs_encr_key.bin` is an encryption key generated on the previous step

The final binaries can be uploaded via the `esptool.py` tool with corresponding offsets. You can change generic hardware parameters according to your target:

```bash
pio pkg exec --package "platformio/tool-esptoolpy" -- esptool.py --chip esp32 -p $PORT --before=default_reset --after=no_reset write_flash --flash_mode dio --flash_freq 80m --flash_size 4MB 0x120000 keys/nvs_encr_key-encrypted.bin 0x121000 nvs_encr_partition-encrypted.bin --force
```

- `$PORT` is the serial port of your target device
- `0x120000` is the NVS Key partition offset according to your partition table
- `0x121000` is the NVS partition offset according to your partition table
- `keys/nvs_encr_key.bin` is an encryption key generated on the previous step

## Limitations

At the moment several limitations are present:

* No whitespace characters allowed in project paths. This limitation is imposed by the
  [native ESP-IDF build system](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html?highlight=spaces#step-2-get-esp-idf).
  This affects users that have a whitespace in their username or added a whitespace to
  the project name. As a workaround, it’s recommended to move [core_dir](../projectconf/sections/platformio/options/directory/core_dir.md#projectconf-pio-core-dir)
  to a folder without spaces. For example:
  ```ini
  [platformio]
  core_dir = C:/.platformio

  [env:esp32dev]
  platform = platformio/espressif32
  framework = espidf
  board = esp32dev
  ```
* The `src_filter` option cannot be used. It’s done to preserve compatibility with
  existing ESP-IDF projects. List of source files is specified in the project
  `CMakeLists.txt` file.

## Platforms

| Name                                                             | Description                                                                                                                                                                                                                                        |
|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and Bluetooth. ESP32 integrates an antenna switch, RF balun, power amplifier, low-noise receive amplifier, filters, and power management modules. |

## Examples

* [Espressif IoT Development Framework for Espressif 32](https://github.com/platformio/platform-espressif32/tree/master/examples?utm_source=platformio.org&utm_medium=docs)

## Debugging

[Debugging](../plus/debugging.md#piodebug) - “1-click” solution for debugging with a zero configuration.

> * [Tools & Debug Probes](#tools-debug-probes)
>   * [On-Board Debug Tools](#on-board-debug-tools)
>   * [External Debug Tools](#external-debug-tools)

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

| Name                                                                                                                                                | Platform                                                         | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------------|---------|-------|
| [Espressif ESP-WROVER-KIT](../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Kaluga-1 Kit](../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-DevKitM-1](../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-USB-OTG](../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Lion:Bit S3 STEM Dev Board](../boards/espressif32/lionbits3.md#board-espressif32-lionbits3)                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB |

#### External Debug Tools

Boards listed below are compatible with [Debugging](../plus/debugging.md#piodebug) but **DEPEND ON**
external debug probe. They **ARE NOT READY** for debugging.
Please click on board name for the further details.

| Name                                                                                                                                                        | Platform                                                         | MCU     | Frequency   | Flash   | RAM    |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------------|---------|--------|
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [AI Thinker ESP32-CAM](../boards/espressif32/esp32cam.md#board-espressif32-esp32cam)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [AZ-Delivery ESP-32 Dev Kit C V4](../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 520KB  |
| [Adafruit ESP32 Feather](../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Adafruit ESP32-S2 Feather Development Board](../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32 V2](../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S2](../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S2 TFT](../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 No PSRAM](../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Feather ESP32-S3 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Feather ESP32-S3 TFT](../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit FunHouse](../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit ItsyBitsy ESP32](../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit MagTag 2.9](../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit MatrixPortal ESP32-S3](../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Metro ESP32-S2](../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit Metro ESP32-S3](../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Adafruit QT Py ESP32](../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Adafruit QT Py ESP32-C3](../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S2](../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Adafruit QT Py ESP32-S3 No PSRAM](../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Adafruit Qualia ESP32-S3 RGB666](../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Adafruit pyCamera S3](../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Ai-Thinker ESP-C3-M1-I-Kit](../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [AirM2M CORE ESP32C3](../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Arduino Nano ESP32](../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32)                                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [ArtronShop ATD1.47-S3](../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)                                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ArtronShop IOXESP32](../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)                                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ArtronShop IOXESP32PS](../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Aventen S3 Sync](../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [BPI-Leaf-S3](../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Blinker WiFiduino32S3](../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Blinker WiFiduinoV2 (ESP32-C3)](../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3)                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Connaxio’s Espoir](../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Cytron Maker Feather AIoT S3](../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [D-duino-32](../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DFRobot Beetle ESP32-C3](../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [DFRobot Firebeetle 2 ESP32-E](../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DFRobot Firebeetle 2 ESP32-S3](../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [DFRobot Romeo ESP32-S3](../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [DOIT ESP32 DEVKIT V1](../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [DOIT ESPduino32](../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart](../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart 1A](../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart 1A v2](../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2)                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Deneyap Kart G](../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)                                                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Deneyap Mini](../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Deneyap Mini v2](../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Department of Alchemy MiniMain ESP32-S2](../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2)                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Dongsen Tech Pocket 32](../boards/espressif32/pocket_32.md#board-espressif32-pocket-32)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32 FM DevKit](../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32 Pico Kit](../boards/espressif32/pico32.md#board-espressif32-pico32)                                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESP32-S3 PowerFeather](../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ESP32S3 CAM LCD](../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [ESP32vn IoT Uno](../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESPectro32](../boards/espressif32/espectro32.md#board-espressif32-espectro32)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [ESPino32](../boards/espressif32/espino32.md#board-espressif32-espino32)                                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [EspinalLab ATMegaZero ESP32-S2](../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2)                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [Espressif ESP32 Dev Module](../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C3-DevKitC-02](../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C3-DevKitM-1](../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-C6-DevKitM-1](../boards/espressif32/esp32-c6-devkitm-1.md#board-espressif32-esp32-c6-devkitm-1)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S2-Saola-1](../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Espressif ESP32-S3-Box](../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [FireBeetle-ESP32](../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 16MB    | 520KB  |
| [Franzininho WiFi](../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Franzininho WiFi Board](../boards/espressif32/esp32-s2-franzininho.md#board-espressif32-esp32-s2-franzininho)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Franzininho WiFi MSC](../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2)                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Freenove ESP32-Wrover](../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Frog Board ESP32](../boards/espressif32/frogboard.md#board-espressif32-frogboard)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [HONEYLemon](../boards/espressif32/honeylemon.md#board-espressif32-honeylemon)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Heltec WiFi Kit 32 (V3)](../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Heltec WiFi LoRa 32](../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Heltec WiFi LoRa 32 (V2)](../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Heltec WiFi LoRa 32 (V3)](../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3)                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Heltec Wireless Stick](../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 8MB     | 320KB  |
| [Hornbill ESP32 Dev](../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)                                                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Hornbill ESP32 Minima](../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima)                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Kinetic Dynamics Nebula S3](../boards/espressif32/nebulas3.md#board-espressif32-nebulas3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [LOGISENSES Senses Weizen](../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen)                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Lilka v2](../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2)                                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [LilyGo T-Display-S3](../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [LilyGo T3-S3](../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Lion:Bit Dev Board](../boards/espressif32/lionbit.md#board-espressif32-lionbit)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack AtomS3](../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack CoreS3](../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [M5Stack StampS3](../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [MH ET LIVE ESP32DevKIT](../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MH ET LIVE ESP32MiniKit](../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit)                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MakerAsia KB32-FT](../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft)                                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [MotorGo Mini 1 (ESP32-S3)](../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1)                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Munich Labs RedPill ESP32-S3](../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Namino Arancio](../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Namino Rosso](../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [Node32s](../boards/espressif32/node32s.md#board-espressif32-node32s)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [NodeMCU-32S](../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-DevKit-LiPo](../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo)                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-EVB](../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [OLIMEX ESP32-GATEWAY](../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy](../boards/espressif32/lopy.md#board-espressif32-lopy)                                                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy4](../boards/espressif32/lopy4.md#board-espressif32-lopy4)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [Pycom WiPy3](../boards/espressif32/wipy3.md#board-espressif32-wipy3)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [RYMCU ESP32-C3-DevKitM-1](../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [RYMCU ESP32-DevKitC](../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SG-O AirMon](../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SQFMI Watchy v2.0](../boards/espressif32/watchy.md#board-espressif32-watchy)                                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Seeed Studio Edgebox-ESP-100](../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Seeed Studio XIAO ESP32C3](../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Seeed Studio XIAO ESP32C6](../boards/espressif32/seeed_xiao_esp32c6.md#board-espressif32-seeed-xiao-esp32c6)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [Seeed Studio XIAO ESP32S3](../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Silicognition wESP32](../boards/espressif32/wesp32.md#board-espressif32-wesp32)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Smart Bee Data Logger](../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger)                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Smart Bee Motion](../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Smart Bee Motion Mini](../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini)                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Smart Bee Motion S3](../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Smart Bee S3](../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [SparkFun ESP32 IoT RedBoard](../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing](../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [SparkFun ESP32 Thing Plus](../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus)                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32 Thing Plus C](../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 16MB    | 320KB  |
| [SparkFun ESP32-S2 Thing Plus](../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [SparkFun LoRa Gateway 1-Channel](../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TAMC DPU ESP32](../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 8MB     | 320KB  |
| [TAMC Termod S3](../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [TTGO LoRa32-OLED V1](../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED V2](../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)                                                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED v2.1.6](../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T-Beam](../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [TTGO T1](../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T7 V1.4 Mini32](../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)                                                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [Trueverit ESP32 Universal IoT Driver](../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Trueverit ESP32 Universal IoT Driver MK II](../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Trueverit ESP32 Universal IoT Driver MK III](../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3)                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker FeatherS2](../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker FeatherS2 Neo](../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker FeatherS3](../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker NanoS3](../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Unexpected Maker PROS3](../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                                                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [Unexpected Maker RMP](../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker TinyS2](../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [Unexpected Maker TinyS3](../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [Valetron Systems VALTRACK-V4MVF](../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3)                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [Valetron Systems VALTRACK-V4VTS](../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3)                             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [VintLabs ESP32 Devkit](../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS D1 MINI ESP32](../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32)                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS D1 R32](../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)                                                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN C3 Mini](../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN D32](../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN D32 PRO](../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S2 Mini](../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S2 PICO](../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S3](../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [WEMOS LOLIN S3 Mini](../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)                                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN S3 PRO](../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [WEMOS LOLIN32](../boards/espressif32/lolin32.md#board-espressif32-lolin32)                                                                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WEMOS LOLIN32 Lite](../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)                                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [WeAct Studio ESP32C3CoreBoard](../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C3 | 160MHz      | 384KB   | 400KB  |
| [WeMos WiFi and Bluetooth Battery](../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)                                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [Wireless-Tag WT32-ETH01 Ethernet Module](../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01)                                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [XinaBox CW02](../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02)                                                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [cezerio dev ESP32C6](../boards/espressif32/cezerio_dev_esp32c6.md#board-espressif32-cezerio-dev-esp32c6)                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [cezerio mini dev ESP32C6](../boards/espressif32/cezerio_mini_dev_esp32c6.md#board-espressif32-cezerio-mini-dev-esp32c6)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32C6 | 160MHz      | 4MB     | 320KB  |
| [microS2](../boards/espressif32/micros2.md#board-espressif32-micros2)                                                                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 16MB    | 320KB  |
| [oddWires IoT-Bus Io](../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                                                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [oddWires IoT-Bus Proteus](../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus)                                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [senseBox MCU-S2 ESP32-S2](../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S2 | 240MHz      | 4MB     | 320KB  |
| [uPesy ESP32 Wroom DevKit](../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [uPesy ESP32 Wrover DevKit](../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover)                                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 7](../boards/espressif32/unphone7.md#board-espressif32-unphone7)                                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 8](../boards/espressif32/unphone8.md#board-espressif32-unphone8)                                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 7.94MB  | 2.31MB |
| [unPhone 9](../boards/espressif32/unphone9.md#board-espressif32-unphone9)                                                                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | ESP32S3 | 240MHz      | 7.94MB  | 8.31MB |

## Boards

#### NOTE
* You can list pre-configured boards by [pio boards](../core/userguide/cmd_boards.md#cmd-boards) command
* For more detailed `board` information please scroll the tables below by horizontally.

### 4D Systems

| Name                                                                                                                                                 | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [4D Systems GEN4-ESP32 16MB (ESP32S3-R8N16)](../boards/espressif32/4d_systems_esp32s3_gen4_r8n16.md#board-espressif32-4d-systems-esp32s3-gen4-r8n16) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### AI Thinker

| Name                                                                                 | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [AI Thinker ESP32-CAM](../boards/espressif32/esp32cam.md#board-espressif32-esp32cam) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### AZ-Delivery

| Name                                                                                                                      | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [AZ-Delivery ESP-32 Dev Kit C V4](../boards/espressif32/az-delivery-devkit-v4.md#board-espressif32-az-delivery-devkit-v4) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 520KB |

### Adafruit

| Name                                                                                                                                                        | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Adafruit ESP32 Feather](../boards/espressif32/featheresp32.md#board-espressif32-featheresp32)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Adafruit ESP32-S2 Feather Development Board](../boards/espressif32/featheresp32-s2.md#board-espressif32-featheresp32-s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32 V2](../boards/espressif32/adafruit_feather_esp32_v2.md#board-espressif32-adafruit-feather-esp32-v2)                                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [Adafruit Feather ESP32-S2](../boards/espressif32/adafruit_feather_esp32s2.md#board-espressif32-adafruit-feather-esp32s2)                                   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S2 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s2_reversetft.md#board-espressif32-adafruit-feather-esp32s2-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S2 TFT](../boards/espressif32/adafruit_feather_esp32s2_tft.md#board-espressif32-adafruit-feather-esp32s2-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S3 2MB PSRAM](../boards/espressif32/adafruit_feather_esp32s3.md#board-espressif32-adafruit-feather-esp32s3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S3 No PSRAM](../boards/espressif32/adafruit_feather_esp32s3_nopsram.md#board-espressif32-adafruit-feather-esp32s3-nopsram)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Adafruit Feather ESP32-S3 Reverse TFT](../boards/espressif32/adafruit_feather_esp32s3_reversetft.md#board-espressif32-adafruit-feather-esp32s3-reversetft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit Feather ESP32-S3 TFT](../boards/espressif32/adafruit_feather_esp32s3_tft.md#board-espressif32-adafruit-feather-esp32s3-tft)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit FunHouse](../boards/espressif32/adafruit_funhouse_esp32s2.md#board-espressif32-adafruit-funhouse-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit ItsyBitsy ESP32](../boards/espressif32/adafruit_itsybitsy_esp32.md#board-espressif32-adafruit-itsybitsy-esp32)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [Adafruit MagTag 2.9](../boards/espressif32/adafruit_magtag29_esp32s2.md#board-espressif32-adafruit-magtag29-esp32s2)                                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit MatrixPortal ESP32-S3](../boards/espressif32/adafruit_matrixportal_esp32s3.md#board-espressif32-adafruit-matrixportal-esp32s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Adafruit Metro ESP32-S2](../boards/espressif32/adafruit_metro_esp32s2.md#board-espressif32-adafruit-metro-esp32s2)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit Metro ESP32-S3](../boards/espressif32/adafruit_metro_esp32s3.md#board-espressif32-adafruit-metro-esp32s3)                                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Adafruit QT Py ESP32](../boards/espressif32/adafruit_qtpy_esp32.md#board-espressif32-adafruit-qtpy-esp32)                                                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [Adafruit QT Py ESP32-C3](../boards/espressif32/adafruit_qtpy_esp32c3.md#board-espressif32-adafruit-qtpy-esp32c3)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Adafruit QT Py ESP32-S2](../boards/espressif32/adafruit_qtpy_esp32s2.md#board-espressif32-adafruit-qtpy-esp32s2)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Adafruit QT Py ESP32-S3 (4M Flash 2M PSRAM)](../boards/espressif32/adafruit_qtpy_esp32s3_n4r2.md#board-espressif32-adafruit-qtpy-esp32s3-n4r2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Adafruit QT Py ESP32-S3 No PSRAM](../boards/espressif32/adafruit_qtpy_esp32s3_nopsram.md#board-espressif32-adafruit-qtpy-esp32s3-nopsram)                  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Adafruit Qualia ESP32-S3 RGB666](../boards/espressif32/adafruit_qualia_s3_rgb666.md#board-espressif32-adafruit-qualia-s3-rgb666)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Adafruit pyCamera S3](../boards/espressif32/adafruit_camera_esp32s3.md#board-espressif32-adafruit-camera-esp32s3)                                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Ai-Thinker

| Name                                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Ai-Thinker ESP-C3-M1-I-Kit](../boards/espressif32/esp32-c3-m1i-kit.md#board-espressif32-esp32-c3-m1i-kit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Ai-Thinker NodeMCU-32S2 (ESP-12K)](../boards/espressif32/nodemcu-32s2.md#board-espressif32-nodemcu-32s2)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### AirM2M

| Name                                                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [AirM2M CORE ESP32C3](../boards/espressif32/airm2m_core_esp32c3.md#board-espressif32-airm2m-core-esp32c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### Aiyarafun

| Name                                                                  | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Node32s](../boards/espressif32/node32s.md#board-espressif32-node32s) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Anderson & friends

| Name                                                                     | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Lilka v2](../boards/espressif32/lilka_v2.md#board-espressif32-lilka-v2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### April Brother

| Name                                                                                | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [April Brother ESPea32](../boards/espressif32/espea32.md#board-espressif32-espea32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Arduino

| Name                                                                                                   | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Arduino Nano ESP32](../boards/espressif32/arduino_nano_esp32.md#board-espressif32-arduino-nano-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### ArtronShop

| Name                                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ArtronShop ATD1.47-S3](../boards/espressif32/atd147_s3.md#board-espressif32-atd147-s3)   | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [ArtronShop IOXESP32](../boards/espressif32/ioxesp32.md#board-espressif32-ioxesp32)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ArtronShop IOXESP32PS](../boards/espressif32/ioxesp32ps.md#board-espressif32-ioxesp32ps) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### Aventen

| Name                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Aventen S3 Sync](../boards/espressif32/aventen_s3_sync.md#board-espressif32-aventen-s3-sync) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |

### BPI Tech

| Name                                                                              | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [BPI-Bit](../boards/espressif32/bpi-bit.md#board-espressif32-bpi-bit)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 160MHz      | 4MB     | 320KB |
| [BPI-Leaf-S3](../boards/espressif32/bpi_leaf_s3.md#board-espressif32-bpi-leaf-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Blinker

| Name                                                                                                     | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Blinker WiFiduino32](../boards/espressif32/wifiduino32.md#board-espressif32-wifiduino32)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [Blinker WiFiduino32S3](../boards/espressif32/wifiduino32s3.md#board-espressif32-wifiduino32s3)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Blinker WiFiduinoV2 (ESP32-C3)](../boards/espressif32/wifiduino32c3.md#board-espressif32-wifiduino32c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### CNRS

| Name                                                                              | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [CNRS AW2ETH](../boards/espressif32/cnrs_aw2eth.md#board-espressif32-cnrs-aw2eth) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Connaxio

| Name                                                                                            | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Connaxio’s Espoir](../boards/espressif32/connaxio_espoir.md#board-espressif32-connaxio-espoir) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Cytron Technologies

| Name                                                                                                                                 | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Cytron Maker Feather AIoT S3](../boards/espressif32/cytron_maker_feather_aiot_s3.md#board-espressif32-cytron-maker-feather-aiot-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### DFRobot

| Name                                                                                                                                | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [DFRobot Beetle ESP32-C3](../boards/espressif32/dfrobot_beetle_esp32c3.md#board-espressif32-dfrobot-beetle-esp32c3)                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [DFRobot Firebeetle 2 ESP32-E](../boards/espressif32/dfrobot_firebeetle2_esp32e.md#board-espressif32-dfrobot-firebeetle2-esp32e)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [DFRobot Firebeetle 2 ESP32-S3](../boards/espressif32/dfrobot_firebeetle2_esp32s3.md#board-espressif32-dfrobot-firebeetle2-esp32s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [DFRobot Romeo ESP32-S3](../boards/espressif32/dfrobot_romeo_esp32s3.md#board-espressif32-dfrobot-romeo-esp32s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [FireBeetle-ESP32](../boards/espressif32/firebeetle32.md#board-espressif32-firebeetle32)                                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 16MB    | 520KB |

### DOIT

| Name                                                                                                       | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [DOIT ESP32 DEVKIT V1](../boards/espressif32/esp32doit-devkit-v1.md#board-espressif32-esp32doit-devkit-v1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [DOIT ESPduino32](../boards/espressif32/esp32doit-espduino.md#board-espressif32-esp32doit-espduino)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### DSTIKE

| Name                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [D-duino-32](../boards/espressif32/d-duino-32.md#board-espressif32-d-duino-32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Denky

| Name                                                                                  | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Denky D4 (PICO-V3-02)](../boards/espressif32/denky_d4.md#board-espressif32-denky-d4) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 8MB     | 320KB |
| [Denky32 (WROOM32)](../boards/espressif32/denky32.md#board-espressif32-denky32)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Department of Alchemy

| Name                                                                                                                    | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Department of Alchemy MiniMain ESP32-S2](../boards/espressif32/minimain_esp32s2.md#board-espressif32-minimain-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### Dongsen Technology

| Name                                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Dongsen Tech Pocket 32](../boards/espressif32/pocket_32.md#board-espressif32-pocket-32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### DycodeX

| Name                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESPectro32](../boards/espressif32/espectro32.md#board-espressif32-espectro32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ESP32vn

| Name                                                                                          | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESP32vn IoT Uno](../boards/espressif32/esp32vn-iot-uno.md#board-espressif32-esp32vn-iot-uno) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### ETBoard

| Name                                                                  | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ETBoard](../boards/espressif32/etboard.md#board-espressif32-etboard) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Electronic SweetPeas

| Name                                                                                    | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Electronic SweetPeas ESP320](../boards/espressif32/esp320.md#board-espressif32-esp320) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### EspinalLab

| Name                                                                                                               | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [EspinalLab ATMegaZero ESP32-S2](../boards/espressif32/atmegazero_esp32s2.md#board-espressif32-atmegazero-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |

### Espressif

| Name                                                                                                                                    | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESP32 Pico Kit](../boards/espressif32/pico32.md#board-espressif32-pico32)                                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [ESP32S3 CAM LCD](../boards/espressif32/esp32s3camlcd.md#board-espressif32-esp32s3camlcd)                                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP-WROVER-KIT](../boards/espressif32/esp-wrover-kit.md#board-espressif32-esp-wrover-kit)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32 Dev Module](../boards/espressif32/esp32dev.md#board-espressif32-esp32dev)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-C3-DevKitC-02](../boards/espressif32/esp32-c3-devkitc-02.md#board-espressif32-esp32-c3-devkitc-02)                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-C3-DevKitM-1](../boards/espressif32/esp32-c3-devkitm-1.md#board-espressif32-esp32-c3-devkitm-1)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-C6-DevKitC-1](../boards/espressif32/esp32-c6-devkitc-1.md#board-espressif32-esp32-c6-devkitc-1)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32C6 | 160MHz      | 8MB     | 320KB |
| [Espressif ESP32-C6-DevKitM-1](../boards/espressif32/esp32-c6-devkitm-1.md#board-espressif32-esp32-c6-devkitm-1)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Kaluga-1 Kit](../boards/espressif32/esp32-s2-kaluga-1.md#board-espressif32-esp32-s2-kaluga-1)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S2-Saola-1](../boards/espressif32/esp32-s2-saola-1.md#board-espressif32-esp32-s2-saola-1)                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Espressif ESP32-S3-Box](../boards/espressif32/esp32s3box.md#board-espressif32-esp32s3box)                                              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Espressif ESP32-S3-DevKitC-1-N8 (8 MB QD, No PSRAM)](../boards/espressif32/esp32-s3-devkitc-1.md#board-espressif32-esp32-s3-devkitc-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-DevKitM-1](../boards/espressif32/esp32-s3-devkitm-1.md#board-espressif32-esp32-s3-devkitm-1)                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Espressif ESP32-S3-USB-OTG](../boards/espressif32/esp32s3usbotg.md#board-espressif32-esp32s3usbotg)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Espressif Systems

| Name                                                                                                                   | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Espressif ESP32-PICO-DevKitM-2](../boards/espressif32/esp32-pico-devkitm-2.md#board-espressif32-esp32-pico-devkitm-2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 8MB     | 320KB |

### Fishino

| Name                                                                                             | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Fishino Piranha ESP-32](../boards/espressif32/piranha_esp32.md#board-espressif32-piranha-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Franzininho

| Name                                                                                                                         | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Franzininho WiFi](../boards/espressif32/franzininho_wifi_esp32s2.md#board-espressif32-franzininho-wifi-esp32s2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Franzininho WiFi Board](../boards/espressif32/esp32-s2-franzininho.md#board-espressif32-esp32-s2-franzininho)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Franzininho WiFi MSC](../boards/espressif32/franzininho_wifi_msc_esp32s2.md#board-espressif32-franzininho-wifi-msc-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### Fred

| Name                                                                               | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Frog Board ESP32](../boards/espressif32/frogboard.md#board-espressif32-frogboard) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Freenove

| Name                                                                                                                                               | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Freenove ESP32-S3 WROOM N8R8 (8MB Flash / 8MB PSRAM)](../boards/espressif32/freenove_esp32_s3_wroom.md#board-espressif32-freenove-esp32-s3-wroom) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Freenove ESP32-Wrover](../boards/espressif32/freenove_esp32_wrover.md#board-espressif32-freenove-esp32-wrover)                                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### HONEYLemon

| Name                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [HONEYLemon](../boards/espressif32/honeylemon.md#board-espressif32-honeylemon) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Hardkernel

| Name                                                                              | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ODROID-GO](../boards/espressif32/odroid_esp32.md#board-espressif32-odroid-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### Heltec

| Name                                                                                                                 | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Heltec WiFi Kit 32 (V3)](../boards/espressif32/heltec_wifi_kit_32_V3.md#board-espressif32-heltec-wifi-kit-32-v3)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Heltec WiFi LoRa 32 (V3)](../boards/espressif32/heltec_wifi_lora_32_V3.md#board-espressif32-heltec-wifi-lora-32-v3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Heltec Automation

| Name                                                                                                                           | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Heltec WiFi Kit 32](../boards/espressif32/heltec_wifi_kit_32.md#board-espressif32-heltec-wifi-kit-32)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [Heltec WiFi Kit 32 (V2)](../boards/espressif32/heltec_wifi_kit_32_v2.md#board-espressif32-heltec-wifi-kit-32-v2)              | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec WiFi LoRa 32](../boards/espressif32/heltec_wifi_lora_32.md#board-espressif32-heltec-wifi-lora-32)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Heltec WiFi LoRa 32 (V2)](../boards/espressif32/heltec_wifi_lora_32_V2.md#board-espressif32-heltec-wifi-lora-32-v2)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec Wireless Stick](../boards/espressif32/heltec_wireless_stick.md#board-espressif32-heltec-wireless-stick)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 8MB     | 320KB |
| [Heltec Wireless Stick Lite](../boards/espressif32/heltec_wireless_stick_lite.md#board-espressif32-heltec-wireless-stick-lite) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### Hornbill

| Name                                                                                                  | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Hornbill ESP32 Dev](../boards/espressif32/hornbill32dev.md#board-espressif32-hornbill32dev)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Hornbill ESP32 Minima](../boards/espressif32/hornbill32minima.md#board-espressif32-hornbill32minima) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### INEX

| Name                                                                              | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [INEX OpenKB](../boards/espressif32/inex_openkb.md#board-espressif32-inex-openkb) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Imbrios

| Name                                                                                                         | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Imbrios LogSens V1P1](../boards/espressif32/imbrios-logsens-v1p1.md#board-espressif32-imbrios-logsens-v1p1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### IntoRobot

| Name                                                                            | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [IntoRobot Fig](../boards/espressif32/intorobot.md#board-espressif32-intorobot) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### KITS

| Name                                                                           | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [KITS ESP32 EDU](../boards/espressif32/kits-edu.md#board-espressif32-kits-edu) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Kinetic Dynamics

| Name                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Kinetic Dynamics Nebula S3](../boards/espressif32/nebulas3.md#board-espressif32-nebulas3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### LOGISENSES

| Name                                                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [LOGISENSES Senses Weizen](../boards/espressif32/sensesiot_weizen.md#board-espressif32-sensesiot-weizen) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Labplus

| Name                                                                                          | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Labplus mPython](../boards/espressif32/labplus_mpython.md#board-espressif32-labplus-mpython) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### LilyGo

| Name                                                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [LilyGo T-Display](../boards/espressif32/lilygo-t-display.md#board-espressif32-lilygo-t-display)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [LilyGo T-Display-S3](../boards/espressif32/lilygo-t-display-s3.md#board-espressif32-lilygo-t-display-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [LilyGo T3-S3](../boards/espressif32/lilygo-t3-s3.md#board-espressif32-lilygo-t3-s3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Lion:Bit

| Name                                                                                         | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Lion:Bit Dev Board](../boards/espressif32/lionbit.md#board-espressif32-lionbit)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Lion:Bit S3 STEM Dev Board](../boards/espressif32/lionbits3.md#board-espressif32-lionbits3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 4MB     | 320KB |

### M5Stack

| Name                                                                                                               | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM    |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [M5Stack AtomS3](../boards/espressif32/m5stack-atoms3.md#board-espressif32-m5stack-atoms3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack Core ESP32](../boards/espressif32/m5stack-core-esp32.md#board-espressif32-m5stack-core-esp32)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack Core ESP32 16M](../boards/espressif32/m5stack-core-esp32-16M.md#board-espressif32-m5stack-core-esp32-16m) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 520KB  |
| [M5Stack Core2](../boards/espressif32/m5stack-core2.md#board-espressif32-m5stack-core2)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack CoreS3](../boards/espressif32/m5stack-cores3.md#board-espressif32-m5stack-cores3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB  |
| [M5Stack FIRE](../boards/espressif32/m5stack-fire.md#board-espressif32-m5stack-fire)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack GREY ESP32](../boards/espressif32/m5stack-grey.md#board-espressif32-m5stack-grey)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 520KB  |
| [M5Stack StampS3](../boards/espressif32/m5stack-stamps3.md#board-espressif32-m5stack-stamps3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB  |
| [M5Stack Station](../boards/espressif32/m5stack-station.md#board-espressif32-m5stack-station)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 4.31MB |
| [M5Stack Timer CAM](../boards/espressif32/m5stack-timer-cam.md#board-espressif32-m5stack-timer-cam)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack-ATOM](../boards/espressif32/m5stack-atom.md#board-espressif32-m5stack-atom)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stack-Core Ink](../boards/espressif32/m5stack-coreink.md#board-espressif32-m5stack-coreink)                     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stamp-Pico](../boards/espressif32/m5stamp-pico.md#board-espressif32-m5stamp-pico)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |
| [M5Stick-C](../boards/espressif32/m5stick-c.md#board-espressif32-m5stick-c)                                        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB  |

### MECT SRL

| Name                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Namino Arancio](../boards/espressif32/namino_arancio.md#board-espressif32-namino-arancio) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Namino Rosso](../boards/espressif32/namino_rosso.md#board-espressif32-namino-rosso)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### MGBOT

| Name                                                                                        | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [MGBOT IOTIK 32A](../boards/espressif32/mgbot-iotik32a.md#board-espressif32-mgbot-iotik32a) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |
| [MGBOT IOTIK 32B](../boards/espressif32/mgbot-iotik32b.md#board-espressif32-mgbot-iotik32b) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MH-ET Live

| Name                                                                                                    | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [MH ET LIVE ESP32DevKIT](../boards/espressif32/mhetesp32devkit.md#board-espressif32-mhetesp32devkit)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [MH ET LIVE ESP32MiniKit](../boards/espressif32/mhetesp32minikit.md#board-espressif32-mhetesp32minikit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Magicblocks.io

| Name                                                                     | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [MagicBit](../boards/espressif32/magicbit.md#board-espressif32-magicbit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MakerAsia

| Name                                                                            | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [MakerAsia KB32-FT](../boards/espressif32/kb32-ft.md#board-espressif32-kb32-ft) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [MakerAsia Nano32](../boards/espressif32/nano32.md#board-espressif32-nano32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### Microduino

| Name                                                                                                            | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Microduino Core ESP32](../boards/espressif32/microduino-core-esp32.md#board-espressif32-microduino-core-esp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### MotorGo

| Name                                                                                                  | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [MotorGo Mini 1 (ESP32-S3)](../boards/espressif32/motorgo_mini_1.md#board-espressif32-motorgo-mini-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |

### Munich Labs

| Name                                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Munich Labs RedPill ESP32-S3](../boards/espressif32/redpill_esp32s3.md#board-espressif32-redpill-esp32s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### NodeMCU

| Name                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [NodeMCU-32S](../boards/espressif32/nodemcu-32s.md#board-espressif32-nodemcu-32s) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Noduino

| Name                                                                          | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Noduino Quantum](../boards/espressif32/quantum.md#board-espressif32-quantum) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### OLIMEX

| Name                                                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [OLIMEX ESP32-DevKit-LiPo](../boards/espressif32/esp32-devkitlipo.md#board-espressif32-esp32-devkitlipo) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-EVB](../boards/espressif32/esp32-evb.md#board-espressif32-esp32-evb)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-GATEWAY](../boards/espressif32/esp32-gateway.md#board-espressif32-esp32-gateway)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PRO](../boards/espressif32/esp32-pro.md#board-espressif32-esp32-pro)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PoE](../boards/espressif32/esp32-poe.md#board-espressif32-esp32-poe)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |
| [OLIMEX ESP32-PoE-ISO](../boards/espressif32/esp32-poe-iso.md#board-espressif32-esp32-poe-iso)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB |

### OROCA

| Name                                                                                 | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [OROCA EduBot](../boards/espressif32/oroca_edubot.md#board-espressif32-oroca-edubot) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Onehorse

| Name                                                                                                | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Onehorse ESP32 Dev Module](../boards/espressif32/onehorse32dev.md#board-espressif32-onehorse32dev) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### PowerFeather

| Name                                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [ESP32-S3 PowerFeather](../boards/espressif32/esp32s3_powerfeather.md#board-espressif32-esp32s3-powerfeather) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### ProtoCentral

| Name                                                                                         | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [ProtoCentral HealthyPi 4](../boards/espressif32/healthypi4.md#board-espressif32-healthypi4) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Pycom Ltd.

| Name                                                                        | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM    |
|-----------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|--------|
| [Pycom GPy](../boards/espressif32/pycom_gpy.md#board-espressif32-pycom-gpy) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32 | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy](../boards/espressif32/lopy.md#board-espressif32-lopy)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB  |
| [Pycom LoPy4](../boards/espressif32/lopy4.md#board-espressif32-lopy4)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 1.25MB |
| [Pycom WiPy3](../boards/espressif32/wipy3.md#board-espressif32-wipy3)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 1.25MB |

### Qmobot LLP

| Name                                                            | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Qchip](../boards/espressif32/qchip.md#board-espressif32-qchip) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### RYMCU

| Name                                                                                                                                                | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [RYMCU ESP32-C3-DevKitM-1](../boards/espressif32/rymcu-esp32-c3-devkitm-1.md#board-espressif32-rymcu-esp32-c3-devkitm-1)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [RYMCU ESP32-DevKitC](../boards/espressif32/rymcu-esp32-devkitc.md#board-espressif32-rymcu-esp32-devkitc)                                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [RYMCU ESP32-S3-DevKitC-1-N8R2 (8 MB QD, 2 MB PSRAM)](../boards/espressif32/rymcu-esp32-s3-devkitc-1.md#board-espressif32-rymcu-esp32-s3-devkitc-1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | On-board | ESP32S3 | 240MHz      | 8MB     | 320KB |

### RoboHeart

| Name                                                                                                   | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [RoboHeart Hercules](../boards/espressif32/roboheart_hercules.md#board-espressif32-roboheart-hercules) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### S.ODI

| Name                                                                                 | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [S.ODI Ultra v1](../boards/espressif32/s_odi_ultra.md#board-espressif32-s-odi-ultra) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### SG-O

| Name                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SG-O AirMon](../boards/espressif32/sg-o_airMon.md#board-espressif32-sg-o-airmon) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### SQFMI

| Name                                                                          | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SQFMI Watchy v2.0](../boards/espressif32/watchy.md#board-espressif32-watchy) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Seeed Studio

| Name                                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Seeed Studio Edgebox-ESP-100](../boards/espressif32/edgebox-esp-100.md#board-espressif32-edgebox-esp-100)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Seeed Studio XIAO ESP32C3](../boards/espressif32/seeed_xiao_esp32c3.md#board-espressif32-seeed-xiao-esp32c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Seeed Studio XIAO ESP32C6](../boards/espressif32/seeed_xiao_esp32c6.md#board-espressif32-seeed-xiao-esp32c6) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB |
| [Seeed Studio XIAO ESP32S3](../boards/espressif32/seeed_xiao_esp32s3.md#board-espressif32-seeed-xiao-esp32s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### Silicognition

| Name                                                                             | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Silicognition wESP32](../boards/espressif32/wesp32.md#board-espressif32-wesp32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Smart Bee

| Name                                                                                                | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Smart Bee Data Logger](../boards/espressif32/bee_data_logger.md#board-espressif32-bee-data-logger) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Smart Bee Motion](../boards/espressif32/bee_motion.md#board-espressif32-bee-motion)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Smart Bee Motion Mini](../boards/espressif32/bee_motion_mini.md#board-espressif32-bee-motion-mini) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Smart Bee Motion S3](../boards/espressif32/bee_motion_s3.md#board-espressif32-bee-motion-s3)       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Smart Bee S3](../boards/espressif32/bee_s3.md#board-espressif32-bee-s3)                            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### SparkFun

| Name                                                                                                                                          | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [SparkFun ESP32 IoT RedBoard](../boards/espressif32/sparkfun_esp32_iot_redboard.md#board-espressif32-sparkfun-esp32-iot-redboard)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 MicroMod](../boards/espressif32/sparkfun_esp32micromod.md#board-espressif32-sparkfun-esp32micromod)                           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 Thing Plus C](../boards/espressif32/sparkfun_esp32s2_thing_plus_c.md#board-espressif32-sparkfun-esp32s2-thing-plus-c)         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 16MB    | 320KB |
| [SparkFun ESP32-S2 Thing Plus](../boards/espressif32/sparkfun_esp32s2_thing_plus.md#board-espressif32-sparkfun-esp32s2-thing-plus)            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [SparkFun LoRa Gateway 1-Channel](../boards/espressif32/sparkfun_lora_gateway_1-channel.md#board-espressif32-sparkfun-lora-gateway-1-channel) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### SparkFun Electronics

| Name                                                                                                    | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [SparkFun ESP32 Thing](../boards/espressif32/esp32thing.md#board-espressif32-esp32thing)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [SparkFun ESP32 Thing Plus](../boards/espressif32/esp32thing_plus.md#board-espressif32-esp32thing-plus) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 16MB    | 320KB |

### T3 Foundation

| Name                                                                                             | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Deneyap Kart](../boards/espressif32/deneyapkart.md#board-espressif32-deneyapkart)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart 1A](../boards/espressif32/deneyapkart1A.md#board-espressif32-deneyapkart1a)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart 1A v2](../boards/espressif32/deneyapkart1Av2.md#board-espressif32-deneyapkart1av2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [Deneyap Kart G](../boards/espressif32/deneyapkartg.md#board-espressif32-deneyapkartg)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Deneyap Mini](../boards/espressif32/deneyapmini.md#board-espressif32-deneyapmini)               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Deneyap Mini v2](../boards/espressif32/deneyapminiv2.md#board-espressif32-deneyapminiv2)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### TAMC

| Name                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [TAMC DPU ESP32](../boards/espressif32/dpu_esp32.md#board-espressif32-dpu-esp32)           | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 8MB     | 320KB |
| [TAMC Termod S3](../boards/espressif32/tamc_termod_s3.md#board-espressif32-tamc-termod-s3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### TTGO

| Name                                                                                                       | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM    |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [TTGO LoRa32-OLED V1](../boards/espressif32/ttgo-lora32-v1.md#board-espressif32-ttgo-lora32-v1)            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED V2](../boards/espressif32/ttgo-lora32-v2.md#board-espressif32-ttgo-lora32-v2)            | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO LoRa32-OLED v2.1.6](../boards/espressif32/ttgo-lora32-v21.md#board-espressif32-ttgo-lora32-v21)      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T-Beam](../boards/espressif32/ttgo-t-beam.md#board-espressif32-ttgo-t-beam)                          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T-OI PLUS RISC-V ESP32-C3](../boards/espressif32/ttgo-t-oi-plus.md#board-espressif32-ttgo-t-oi-plus) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB  |
| [TTGO T-Watch](../boards/espressif32/ttgo-t-watch.md#board-espressif32-ttgo-t-watch)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 16MB    | 320KB  |
| [TTGO T1](../boards/espressif32/ttgo-t1.md#board-espressif32-ttgo-t1)                                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [TTGO T7 V1.3 Mini32](../boards/espressif32/ttgo-t7-v13-mini32.md#board-espressif32-ttgo-t7-v13-mini32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 1.25MB |
| [TTGO T7 V1.4 Mini32](../boards/espressif32/ttgo-t7-v14-mini32.md#board-espressif32-ttgo-t7-v14-mini32)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 1.25MB |

### ThaiEasyElec

| Name                                                                     | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESPino32](../boards/espressif32/espino32.md#board-espressif32-espino32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Trueverit

| Name                                                                                                                                        | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Trueverit ESP32 Universal IoT Driver](../boards/espressif32/trueverit-iot-driver.md#board-espressif32-trueverit-iot-driver)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Trueverit ESP32 Universal IoT Driver MK II](../boards/espressif32/trueverit-iot-driver-mk2.md#board-espressif32-trueverit-iot-driver-mk2)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [Trueverit ESP32 Universal IoT Driver MK III](../boards/espressif32/trueverit-iot-driver-mk3.md#board-espressif32-trueverit-iot-driver-mk3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Turta

| Name                                                                                       | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Turta IoT Node](../boards/espressif32/turta_iot_node.md#board-espressif32-turta-iot-node) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 4MB     | 320KB |

### Unexpected Maker

| Name                                                                                                           | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Unexpected Maker FeatherS2](../boards/espressif32/um_feathers2.md#board-espressif32-um-feathers2)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker FeatherS2 Neo](../boards/espressif32/um_feathers2_neo.md#board-espressif32-um-feathers2-neo) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker FeatherS3](../boards/espressif32/um_feathers3.md#board-espressif32-um-feathers3)             | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker NanoS3](../boards/espressif32/um_nanos3.md#board-espressif32-um-nanos3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |
| [Unexpected Maker PROS3](../boards/espressif32/um_pros3.md#board-espressif32-um-pros3)                         | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [Unexpected Maker RMP](../boards/espressif32/um_rmp.md#board-espressif32-um-rmp)                               | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyPICO](../boards/espressif32/tinypico.md#board-espressif32-tinypico)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No       | ESP32   | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyS2](../boards/espressif32/um_tinys2.md#board-espressif32-um-tinys2)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [Unexpected Maker TinyS3](../boards/espressif32/um_tinys3.md#board-espressif32-um-tinys3)                      | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 8MB     | 320KB |

### University of Sheffield

| Name                                                                      | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM    |
|---------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|--------|
| [unPhone 7](../boards/espressif32/unphone7.md#board-espressif32-unphone7) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB  |
| [unPhone 8](../boards/espressif32/unphone8.md#board-espressif32-unphone8) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 7.94MB  | 2.31MB |
| [unPhone 9](../boards/espressif32/unphone9.md#board-espressif32-unphone9) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 7.94MB  | 8.31MB |

### Unknown

| Name                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [ESP32 FM DevKit](../boards/espressif32/fm-devkit.md#board-espressif32-fm-devkit) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### Valetron Systems

| Name                                                                                                                            | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [Valetron Systems VALTRACK-V4MVF](../boards/espressif32/valtrack_v4_mfw_esp32_c3.md#board-espressif32-valtrack-v4-mfw-esp32-c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [Valetron Systems VALTRACK-V4VTS](../boards/espressif32/valtrack_v4_vts_esp32_c3.md#board-espressif32-valtrack-v4-vts-esp32-c3) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |

### VintLabs

| Name                                                                                                      | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [VintLabs ESP32 Devkit](../boards/espressif32/vintlabs-devkit-v1.md#board-espressif32-vintlabs-devkit-v1) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### WEMOS

| Name                                                                                              | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [WEMOS D1 MINI ESP32](../boards/espressif32/wemos_d1_mini32.md#board-espressif32-wemos-d1-mini32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS D1 R32](../boards/espressif32/wemos_d1_uno32.md#board-espressif32-wemos-d1-uno32)          | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN C3 Mini](../boards/espressif32/lolin_c3_mini.md#board-espressif32-lolin-c3-mini)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 4MB     | 320KB |
| [WEMOS LOLIN D32](../boards/espressif32/lolin_d32.md#board-espressif32-lolin-d32)                 | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN D32 PRO](../boards/espressif32/lolin_d32_pro.md#board-espressif32-lolin-d32-pro)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S2 Mini](../boards/espressif32/lolin_s2_mini.md#board-espressif32-lolin-s2-mini)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S2 PICO](../boards/espressif32/lolin_s2_pico.md#board-espressif32-lolin-s2-pico)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S3](../boards/espressif32/lolin_s3.md#board-espressif32-lolin-s3)                    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [WEMOS LOLIN S3 Mini](../boards/espressif32/lolin_s3_mini.md#board-espressif32-lolin-s3-mini)     | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN S3 PRO](../boards/espressif32/lolin_s3_pro.md#board-espressif32-lolin-s3-pro)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S3 | 240MHz      | 16MB    | 320KB |
| [WEMOS LOLIN32](../boards/espressif32/lolin32.md#board-espressif32-lolin32)                       | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WEMOS LOLIN32 Lite](../boards/espressif32/lolin32_lite.md#board-espressif32-lolin32-lite)        | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |
| [WeMos WiFi and Bluetooth Battery](../boards/espressif32/wemosbat.md#board-espressif32-wemosbat)  | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32   | 240MHz      | 4MB     | 320KB |

### WeAct Studio

| Name                                                                                                                                  | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [WeAct Studio ESP32C3CoreBoard](../boards/espressif32/weactstudio_esp32c3coreboard.md#board-espressif32-weactstudio-esp32c3coreboard) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C3 | 160MHz      | 384KB   | 400KB |

### Widora

| Name                                                                           | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [Widora AIR](../boards/espressif32/widora-air.md#board-espressif32-widora-air) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### Wireless-Tag

| Name                                                                                                        | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [Wireless-Tag WT32-ETH01 Ethernet Module](../boards/espressif32/wt32-eth01.md#board-espressif32-wt32-eth01) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### XinaBox

| Name                                                                                 | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [XinaBox CW02](../boards/espressif32/xinabox_cw02.md#board-espressif32-xinabox-cw02) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### YeaCreate

| Name                                                                                     | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [YeaCreate NSCREEN-32](../boards/espressif32/nscreen-32.md#board-espressif32-nscreen-32) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 16MB    | 320KB |

### cezerio

| Name                                                                                                                     | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|--------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [cezerio dev ESP32C6](../boards/espressif32/cezerio_dev_esp32c6.md#board-espressif32-cezerio-dev-esp32c6)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB |
| [cezerio mini dev ESP32C6](../boards/espressif32/cezerio_mini_dev_esp32c6.md#board-espressif32-cezerio-mini-dev-esp32c6) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32C6 | 160MHz      | 4MB     | 320KB |

### microS2

| Name                                                                  | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|-----------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [microS2](../boards/espressif32/micros2.md#board-espressif32-micros2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 16MB    | 320KB |

### oddWires

| Name                                                                                               | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [oddWires IoT-Bus Io](../boards/espressif32/iotbusio.md#board-espressif32-iotbusio)                | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [oddWires IoT-Bus Proteus](../boards/espressif32/iotbusproteus.md#board-espressif32-iotbusproteus) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |

### senseBox

| Name                                                                                                             | Platform                                                         | Debug    | MCU     | Frequency   | Flash   | RAM   |
|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|---------|-------------|---------|-------|
| [senseBox MCU-S2 ESP32-S2](../boards/espressif32/sensebox_mcu_esp32s2.md#board-espressif32-sensebox-mcu-esp32s2) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32S2 | 240MHz      | 4MB     | 320KB |

### u-blox

| Name                                                                                   | Platform                                                         | Debug   | MCU   | Frequency   | Flash   | RAM   |
|----------------------------------------------------------------------------------------|------------------------------------------------------------------|---------|-------|-------------|---------|-------|
| [u-blox NINA-W10 series](../boards/espressif32/nina_w10.md#board-espressif32-nina-w10) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | No      | ESP32 | 240MHz      | 2MB     | 320KB |

### uPesy

| Name                                                                                              | Platform                                                         | Debug    | MCU   | Frequency   | Flash   | RAM   |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------|-------|-------------|---------|-------|
| [uPesy ESP32 Wroom DevKit](../boards/espressif32/upesy_wroom.md#board-espressif32-upesy-wroom)    | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
| [uPesy ESP32 Wrover DevKit](../boards/espressif32/upesy_wrover.md#board-espressif32-upesy-wrover) | [Espressif 32](../platforms/espressif32.md#platform-espressif32) | External | ESP32 | 240MHz      | 4MB     | 320KB |
