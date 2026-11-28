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

<a id="cmd-pkg-uninstall"></a>

# pio pkg uninstall

> ##### Contents
> 
> * [pio pkg uninstall](#pio-pkg-uninstall)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [See Also](#see-also)

## Usage

```bash
pio pkg uninstall [OPTIONS]
```

## Description

Uninstall the project dependencies or custom packages from the [PlatformIO Registry](https://registry.platformio.org) or
external sources.

If no custom packages (`--library`, `--platform`, or `--tool`) are
specified, the command will uninstall the following project
dependencies based on [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf):

* Library dependencies declared using the [lib_deps](../../../projectconf/sections/env/options/library/lib_deps.md#projectconf-lib-deps) option
* Development platform declared using the [platform](../../../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option
  and its dependencies (toolchain, framework, SDKs, debugging server, etc)
* Custom tools declared using the [platform_packages](../../../projectconf/sections/env/options/platform/platform_packages.md#projectconf-env-platform-packages) option.

See [pio pkg install](cmd_install.md#cmd-pkg-install) command for package specification.

## Options

### -d, --project-dir

Specify the path to project directory. By default, `--project-dir` is equal
to current working directory (`CWD`).

### -e, --environment

Uninstall project dependencies only for the specified environments.
Multiple environments are allowed.

### -p, --platform

Uninstall specified development platform using [Package Specifications](cmd_install.md#cmd-pkg-install-specifications).
Multiple items are allowed.

**Examples**

```shell
pio pkg uninstall -p "aceinna/aceinna_imu@^1.3.8" -p "platformio/atmelavr"
pio pkg uninstall --platform "https://github.com/platformio/platform-sifive.git"
```

### -t, --tool

Uninstall specified tool using [Package Specifications](cmd_install.md#cmd-pkg-install-specifications).
Multiple items are allowed.

**Examples**

```shell
pio pkg uninstall -t "platformio/tool-openocd"
pio pkg uninstall --tool https://github.com/platformio/platform-sifive.git
```

### -l, --library

Uninstall specified library using [Package Specifications](cmd_install.md#cmd-pkg-install-specifications).
Multiple items are allowed.

**Examples**

```shell
pio pkg uninstall -l "bblanchon/ArduinoJson@^6.19.2" -l "milesburton/DallasTemperature@^3.9.1"
pio pkg uninstall --library https://github.com/Makuna/NeoPixelBus.git
```

### --no-save

Prevent removing specified packages from [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf).

### --skip-dependencies

Uninstall a package and keep its dependencies declared in the manifest
[dependencies](../../../manifests/library-json/fields/dependencies.md#manifest-library-json-dependencies) field.

### -g, --global

Uninstall packages from the global storage:

* [platforms_dir](../../../projectconf/sections/platformio/options/directory/platforms_dir.md#projectconf-pio-platforms-dir) - development platforms
* [packages_dir](../../../projectconf/sections/platformio/options/directory/packages_dir.md#projectconf-pio-packages-dir) - tools
* [globallib_dir](../../../projectconf/sections/platformio/options/directory/globallib_dir.md#projectconf-pio-globallib-dir) - libraries.

### --storage-dir

Specify a custom Package Manager storage for global packages.

### -s, --silent

Suppress progress reporting.

## See Also

* [pio pkg install](cmd_install.md#cmd-pkg-install)
* [pio pkg outdated](cmd_outdated.md#cmd-pkg-outdated)
* [library.json](../../../manifests/library-json/index.md#library-json)
