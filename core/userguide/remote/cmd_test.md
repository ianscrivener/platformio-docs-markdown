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

<a id="cmd-remote-test"></a>

# pio remote test

Helper command for remote [Unit Testing](../../../advanced/unit-testing/index.md#unit-testing).

> ##### Contents
> 
> * [pio remote test](#pio-remote-test)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [Examples](#examples)

## Usage

```bash
pio remote test [OPTIONS]

# run tests on specified PlatformIO Remote Agent
pio remote --agent NAME test [OPTIONS]
```

## Description

Run remotely tests from PlatformIO based project. More details about PlatformIO
[Unit Testing](../../../advanced/unit-testing/index.md#unit-testing).

This command allows you to apply the tests for the environments specified
in [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf).

## Options

### -e, --environment

Process specified environments. More details [`pio run --environment`](../cmd_run.md#cmdoption-pio-run-e)

### -f, --filter

Process only the tests where the name matches specified patterns. More than one
pattern is allowed. If you need to filter some tests for a specific
environment, please take a look at [test_filter](../../../projectconf/sections/env/options/test/test_filter.md#projectconf-test-filter) option from
[“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf).

| Pattern   | Meaning                          |
|-----------|----------------------------------|
| `*`       | matches everything               |
| `?`       | matches any single character     |
| `[seq]`   | matches any character in seq     |
| `[!seq]`  | matches any character not in seq |

For example, `pio test --filter "mytest*" -i "test[13]"`

### -i, --ignore

Ignore tests where the name matches specified patterns. More than one
pattern is allowed. If you need to ignore some tests for the specific
environment, please take a look at [test_ignore](../../../projectconf/sections/env/options/test/test_ignore.md#projectconf-test-ignore) option from
[“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf).

| Pattern   | Meaning                          |
|-----------|----------------------------------|
| `*`       | matches everything               |
| `?`       | matches any single character     |
| `[seq]`   | matches any character in seq     |
| `[!seq]`  | matches any character not in seq |

For example, `pio remote test --ignore "mytest*" -i "test[13]"`

### --upload-port

A port that is intended for firmware uploading. To list available ports
please use [pio device list](../device/cmd_list.md#cmd-device-list) command.

If upload port is not specified, PlatformIO will try to detect it automatically.

### --test-port

A Serial/UART port that PlatformIO uses as communication interface between
PlatformIO Unit Test Engine and target device. To list available ports
please use [pio device list](../device/cmd_list.md#cmd-device-list) command.

If test port is not specified, PlatformIO will try to detect it automatically.

### -d, --project-dir

Specify the path to project directory. By default, `--project-dir` is equal
to current working directory (`CWD`).

### -r, --force-remote

By default, [Remote Development](../../../plus/pio-remote.md#pioremote) processes project on a host machine and deploy
final testing firmware (program) to remote device (embedded board).

If you need to process project on remote machine, please use
[`pio remote test --force-remote`](#cmdoption-pio-remote-test-r) option. In this case,
[Remote Development](../../../plus/pio-remote.md#pioremote) will automatically synchronize your project with remote machine,
install required toolchains, frameworks, SDKs, etc., and process project.

### --without-building

Skip building stage.

### --without-uploading

Skip uploading stage

### -v, --verbose

Shows detailed information when processing environments.

This option can also be set globally using [force_verbose](../cmd_settings.md#setting-force-verbose) setting
or by environment variable [`PLATFORMIO_SETTING_FORCE_VERBOSE`](../../../envvars.md#envvar-PLATFORMIO_SETTING_FORCE_VERBOSE).

## Examples

For the examples please follow to [Unit Testing](../../../advanced/unit-testing/index.md#unit-testing) page.
