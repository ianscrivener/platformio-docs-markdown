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

<a id="cmd-pkg-list"></a>

# pio pkg list

> ##### Contents
> 
> * [pio pkg list](#pio-pkg-list)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [See Also](#see-also)

## Usage

```bash
pio pkg list [OPTIONS]
```

## Description

Print to stdout installed packages and their dependencies in a tree structure
based on project dependencies declared in [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf):

* Library dependencies declared using the [lib_deps](../../../projectconf/sections/env/options/library/lib_deps.md#projectconf-lib-deps) option
* Development platform declared using the [platform](../../../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option
  and its dependencies (toolchain, framework, SDKs, debugging server, etc)
* Custom tools declared using the [platform_packages](../../../projectconf/sections/env/options/platform/platform_packages.md#projectconf-env-platform-packages) option.

Globally installed packages can be listed using the [`pio pkg list --global`](#cmdoption-pio-pkg-list-g) option.

## Options

### -d, --project-dir

Specify the path to project directory. By default, `--project-dir` is equal
to current working directory (`CWD`).

### -e, --environment

List installed packages only for the specified environments. Multiple
environments are allowed.

### -p, --platform

Filter installed platform package using [Package Specifications](cmd_install.md#cmd-pkg-install-specifications).
Multiple items are allowed.

### -t, --tool

Filter installed tool package using [Package Specifications](cmd_install.md#cmd-pkg-install-specifications).
Multiple items are allowed.

### -l, --library

Filter installed library package using [Package Specifications](cmd_install.md#cmd-pkg-install-specifications).
Multiple items are allowed.

### -g, --global

List installed packages from the global storage:

* [platforms_dir](../../../projectconf/sections/platformio/options/directory/platforms_dir.md#projectconf-pio-platforms-dir) - development platforms
* [packages_dir](../../../projectconf/sections/platformio/options/directory/packages_dir.md#projectconf-pio-packages-dir) - tools
* [globallib_dir](../../../projectconf/sections/platformio/options/directory/globallib_dir.md#projectconf-pio-globallib-dir) - libraries.

### --storage-dir

Specify a custom Package Manager storage for global packages.

### --only-platforms

Print only installed platform packages.

### --only-tools

Print only installed tool packages.

### --only-libraries

Print only installed library packages.

### -v, --verbose

Print additional package information.

## See Also

* [pio pkg outdated](cmd_outdated.md#cmd-pkg-outdated)
* [pio pkg install](cmd_install.md#cmd-pkg-install)
* [pio pkg update](cmd_update.md#cmd-pkg-update)
* [pio pkg uninstall](cmd_uninstall.md#cmd-pkg-uninstall)
* [library.json](../../../manifests/library-json/index.md#library-json)
