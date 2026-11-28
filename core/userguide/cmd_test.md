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

<a id="cmd-test"></a>

# pio test

Helper command for local [Unit Testing](../../advanced/unit-testing/index.md#unit-testing).

> ##### Contents
> 
> * [pio test](#pio-test)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [Examples](#examples)

## Usage

```bash
pio test [OPTIONS]
```

## Description

Run project tests on host (local) machine using PlatformIO [Unit Testing](../../advanced/unit-testing/index.md#unit-testing).

## Options

### -e, --environment

Process specified project environment. Multiple environments are allowed.

### -f, --filter

Process only test suites whose path relative to the
[test_dir](../../projectconf/sections/platformio/options/directory/test_dir.md#projectconf-pio-test-dir) matches the specified pattern.
See documentation for the [test_filter](../../projectconf/sections/env/options/test/test_filter.md#projectconf-test-filter)
project configuration option for more details.

Example, `pio test --filter "test_common" -f "native/*"`

### -i, --ignore

Ignore test suites whose path relative to the
[test_dir](../../projectconf/sections/platformio/options/directory/test_dir.md#projectconf-pio-test-dir) matches the specified pattern.
See documentation for the [test_ignore](../../projectconf/sections/env/options/test/test_ignore.md#projectconf-test-ignore)
project configuration option for more details.

For example, `pio test --ignore "embedded/*" -i "test_suite[13]"`

### --upload-port

A port that is intended for firmware uploading. To list available ports
please use the [pio device list](device/cmd_list.md#cmd-device-list) command.

If the upload port is not specified, PlatformIO will try to detect it automatically.

### --test-port

A Serial/UART port that PlatformIO uses as a communication interface between
PlatformIO Unit Test Engine and target device. To list available ports
please use [pio device list](device/cmd_list.md#cmd-device-list) command.

If test port is not specified, PlatformIO will try to detect it automatically.

### -d, --project-dir

Specify the path to the project directory. By default, `--project-dir` is equal
to a current working directory (`CWD`).

### -c, --project-conf

Process project with a custom [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

### --without-building

Skip the building stage.

### --without-uploading

Skip the uploading stage.

### --without-testing

Skip the testing stage.

### --no-reset

Disable software reset via `Serial.DTR/RST` before test running. In this case,
need to press the “reset” button manually after firmware uploading.

#### WARNING
If the board does not support software reset via `Serial.DTR/RTS` you
should add >2 seconds delay before `UNITY_BEGIN()`.
We need that time to establish a `Serial` communication between the host
machine and the target device. See [Unit Testing](../../advanced/unit-testing/index.md#unit-testing).

### --monitor-rts

Set initial `RTS` line state for Serial Monitor (`0` or `1`),
default `1`. We use it to gather test results via a Serial connection.

### --monitor-dtr

Set initial `DTR` line state for Serial Monitor (`0` or `1`),
default `1`. We use it to gather test results via a Serial connection.

### -a, --program-arg

Pass an extra argument to the testing program. Multiple arguments are allowed.

If you need to pass extra arguments permanently per a testing environment,
please take a look at the [test_testing_command](../../projectconf/sections/env/options/test/test_testing_command.md#projectconf-test-testing-command).

**Example**

```shell
> pio test --program-arg "--abort-after=1" --program-arg="-s"
# or short format
> pio test -a "-aa=1" -a "-s"
```

### --list-tests

List project tests without processing.
The [`pio test --json-output-path`](#cmdoption-pio-test-json-output-path) or [`pio test --junit-output-path`](#cmdoption-pio-test-junit-output-path)
options can be used for dumping available test suites.

### --json-output

Return the output in [JSON](http://en.wikipedia.org/wiki/JSON) format.

### --json-output-path

Generate a unit testing report in the [JSON](https://en.wikipedia.org/wiki/JSON)
format and save it to the specified path. If the only folder path is provided,
the file name will be generated automatically.
Please note that the parent folder must exist before.

### --junit-output-path

The same as [`pio test --json-output-path`](#cmdoption-pio-test-json-output-path) but generates a report in the
[JUnit XML](https://www.ibm.com/docs/en/developer-for-zos/14.1.0?topic=formats-junit-xml-format)
format.

### -v, --verbose

Control verbosity level.

| Level   | Description                                       |
|---------|---------------------------------------------------|
| (none)  | Normal verbosity (**default**)                    |
| `-v`    | Show a raw output from a testing framework        |
| `-vv`   | Base verbosity for building and uploading stages  |
| `-vvv`  | Extra verbosity for building and uploading stages |

## Examples

For the examples please follow to [Unit Testing](../../advanced/unit-testing/index.md#unit-testing) page.
