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

<a id="cmd-ci"></a>

# pio ci

> ##### Contents
> 
> * [pio ci](#pio-ci)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [Examples](#examples)

## Usage

```bash
pio ci [OPTIONS] [SRC]
```

## Description

[pio ci](#cmd-ci) command is conceived of as “hot key” for building project with
arbitrary source code structure. In a nutshell, using `SRC` and
[`pio ci --lib`](#cmdoption-pio-ci-l) contents PlatformIO initializes via
[pio project init](project/cmd_init.md#cmd-project-init) new project in [`pio ci --build-dir`](#cmdoption-pio-ci-build-dir)
with the build environments (using [`pio ci --board`](#cmdoption-pio-ci-b) or
[`pio ci --project-conf`](#cmdoption-pio-ci-c)) and processes them via [pio run](cmd_run.md#cmd-run)
command.

[pio ci](#cmd-ci) command accepts **multiple** `SRC` arguments,
[`pio ci --lib`](#cmdoption-pio-ci-l) and [`pio ci --exclude`](#cmdoption-pio-ci-exclude) options
which can be a path to directory, file or
[Glob Pattern](http://en.wikipedia.org/wiki/Glob_(programming)).
Also, you can omit `SRC` argument and set path (multiple paths are allowed
denoting with `:`) to
`PLATFORMIO_CI_SRC` [Environment variable](http://en.wikipedia.org/wiki/Environment_variable)

For more details as for integration with the popular Continuous Integration
Systems please follow to [Continuous Integration](../../integration/ci/index.md#ci) page.

#### NOTE
[pio ci](#cmd-ci) command is useful for library developers. It allows one to build
different examples without creating own project per them.

## Options

### -l, --lib

Source code which will be copied to `<BUILD_DIR>/lib` directly.

If [`pio ci --lib`](#cmdoption-pio-ci-l) is a path to file (not to directory), then
PlatformIO will create temporary directory within `<BUILD_DIR>/lib` and copy
the rest files into it.

### --exclude

Exclude directories and/-or files from [`pio ci --build-dir`](#cmdoption-pio-ci-build-dir). The
path must be relative to PlatformIO project within
[`pio ci --build-dir`](#cmdoption-pio-ci-build-dir).

For example, exclude from project `src` directory:

* `examples` folder
* `*.h` files from `foo` folder

```bash
pio ci --exclude=src/examples --exclude=src/foo/*.h [SRC]
```

### -b, --board

Build project with automatically pre-generated environments based on board
settings.

For more details please look into [`pio project init --board`](project/cmd_init.md#cmdoption-pio-project-init-b).

### --build-dir

Path to directory where PlatformIO will initialise new project. By default it’s
temporary directory within your operating system.

#### NOTE
This directory will be removed at the end of build process. If you want to
keep it, please use [`pio ci --keep-build-dir`](#cmdoption-pio-ci-keep-build-dir).

### --keep-build-dir

Don’t remove [`pio ci --build-dir`](#cmdoption-pio-ci-build-dir) after build process.

### -c, --project-conf

Build project using pre-configured [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

### -O, --project-option

Pass additional options from [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf) to [pio project init](project/cmd_init.md#cmd-project-init) command.
For example, automatically install dependent libraries
`pio ci --project-option="lib_deps=ArduinoJSON"` or ignore specific
library `pio ci --project-option="lib_ignore=SomeLib"`.

#### NOTE
Use multiple `--project-option` to pass multiple options to
[“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf). One option per one argument. For example,
`pio ci --project-option="build_unflags = -std=gnu++11" --project-option="build_flags = -std=c++14"`

### -e, --environment

Process specified environments declared in [`pio ci --project-conf`](#cmdoption-pio-ci-c).
Multiple environments are allowed.

### -v, --verbose

Shows detailed information when processing environments.

This option can also be set globally using [force_verbose](cmd_settings.md#setting-force-verbose) setting
or by environment variable [`PLATFORMIO_SETTING_FORCE_VERBOSE`](../../envvars.md#envvar-PLATFORMIO_SETTING_FORCE_VERBOSE).

## Examples

For the others examples please follow to [Continuous Integration](../../integration/ci/index.md#ci) page.
