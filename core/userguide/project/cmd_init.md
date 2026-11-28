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

<a id="cmd-project-init"></a>

# pio project init

> ##### Contents
> 
> * [pio project init](#pio-project-init)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [Examples](#examples)

## Usage

```bash
pio project init [OPTIONS]
```

## Description

Initialize a new PlatformIO based project or update existing with new data.

This command will create:

* [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf)
* [include_dir](../../../projectconf/sections/platformio/options/directory/include_dir.md#projectconf-pio-include-dir), put project header files here
* [src_dir](../../../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir), put project source files here
  (`*.h, *.c, *.cpp, *.S, *.ino, etc.`)
* [lib_dir](../../../projectconf/sections/platformio/options/directory/lib_dir.md#projectconf-pio-lib-dir), put project specific (private) libraries here.
  See also [Library Dependency Finder (LDF)](../../../librarymanager/ldf.md#ldf)
* [test_dir](../../../projectconf/sections/platformio/options/directory/test_dir.md#projectconf-pio-test-dir), put project tests here. More details [Unit Testing](../../../advanced/unit-testing/index.md#unit-testing)
* Miscellaneous files for VCS and [Continuous Integration](../../../integration/ci/index.md#ci) support.

## Options

### -d, --project-dir

A path to a directory where *PlatformIO* will initialize new project.

### -b, --board

If you specify board `ID` (you can pass multiple `--board` options), then
*PlatformIO* will automatically generate environment for [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf) and
pre-fill these data:

* [platform](../../../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform)
* [framework](../../../projectconf/sections/env/options/platform/framework.md#projectconf-env-framework)
* [board](../../../projectconf/sections/env/options/platform/board.md#projectconf-env-board)

The full list with pre-configured boards is available here [Development Platforms](../../../platforms/index.md#platforms).

### --ide

Initialize PlatformIO project for the specified IDE which can be imported later
via “Import Project” functionality.

A list with supported IDE is available within `pio project init --help` command.
Also, please take a look at [Cloud & Desktop IDEs](../../../integration/ide/index.md#ide) page.

### -e, --environment

Update project using existing environment.

### -O, --project-option

Initialize project with additional options from [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf). For example,
`pio project init --project-option="lib_deps=ArduinoJSON"`.
Multiple options are allowed.

### --env-prefix

An environment prefix which will be used with pair in [board](../../../projectconf/sections/env/options/platform/board.md#projectconf-env-board) ID.
For example, the default environment name for [Teensy 3.1 / 3.2](../../../boards/teensy/teensy31.md#board-teensy-teensy31)
board will be `[env:teensy31]`.

### --no-install-dependencies

Do not resolve project dependencies and do not install missed packages.

### --sample-code

#### Versionadded
Added in version 6.1.7.

Include sample code in the newly created project. The availability of
sample code depends on the [Development Platforms](../../../platforms/index.md#platforms) being used.

### -s, --silent

Suppress progress reporting.

## Examples

1. Initialize new project in a current working directory

```default
> pio project init

The current working directory *** will be used for the new project.
You can specify another project directory via
`pio project init -d %PATH_TO_THE_PROJECT_DIR%` command.

The following files/directories will be created in ***
platformio.ini - Project Configuration File. |-> PLEASE EDIT ME <-|
src - Put your source files here
lib - Put here project specific (private) libraries
Project has been successfully initialized!
Useful commands:
`pio run` - process/build project from the current directory
`pio run --target upload` or `pio run -t upload` - upload firmware to embedded board
`pio run --target clean` - clean project (remove compiled files)
```

1. Initialize new project in a specified directory

```default
> pio project init -d %PATH_TO_DIR%

The following files/directories will be created in ***
 platformio.ini - Project Configuration File. |-> PLEASE EDIT ME <-|
...
```

1. Initialize project for Arduino Uno

```default
> pio project init --board uno

The current working directory *** will be used for the new project.
You can specify another project directory via
`pio project init -d %PATH_TO_THE_PROJECT_DIR%` command.
...
```

1. Initialize project for Teensy 3.1 board with custom [Mbed](../../../frameworks/mbed.md#framework-mbed)

```default
> pio project init --board teensy31 --project-option "framework=mbed"

The current working directory *** will be used for the new project.
You can specify another project directory via
`pio project init -d %PATH_TO_THE_PROJECT_DIR%` command.

...
```

1. Initialize a new project passing working environment name and its options

```default
> pio project init --environment native --project-option="platform=native" --project-option="build_flags=-DRELEASE=1"

The current working directory *** will be used for the new project.
...
```
