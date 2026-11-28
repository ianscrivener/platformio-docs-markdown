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

<a id="unit-testing-test-runner"></a>

# Test Runner

**PlatformIO Test Runner** is a powerful unit testing tool. It runs
your unit tests located in the [test_dir](../../projectconf/sections/platformio/options/directory/test_dir.md#projectconf-pio-test-dir), navigates
through tests, and facilitates the processing of test results. Test Runner
supports the most popular [Testing Frameworks](frameworks/index.md#unit-testing-frameworks).

Test Runner allows you to run specific project environments or filter
tests using the “Glob patterns”. Once tests are finished, Test Runner
provides a rich report with the status of all test suites and test cases
(passed, failed, ignored/skipped).

> * [Local Test Runner](#local-test-runner)
> * [Remote Test Runner](#remote-test-runner)
> * [Test Types](#test-types)
>   * [Native](#native)
>   * [Embedded](#embedded)
>   * [Hybrid](#hybrid)

## Local Test Runner

**Local Test Runner** allows you to run a test on a local host machine
or on a local target device (board). In this case, you need to use
the [pio test](../../core/userguide/cmd_test.md#cmd-test) command.

<a id="unit-testing-runner-remote"></a>

## Remote Test Runner

**Remote Test Runner** allows you to run test on the remote machine or
on the remote target device (board) without having to depend on OS software,
extra software, SSH, VPN or opening network ports. Remote Unit Testing
works in pair with [Remote Development](../../plus/pio-remote.md#pioremote). In this case, you need to use the
special command [pio remote test](../../core/userguide/remote/cmd_test.md#cmd-remote-test).

PlatformIO supports multiple [Continuous Integration](../../integration/ci/index.md#ci) systems where you can run unit tests
at each integration stage.

<a id="unit-testing-runner-test-types"></a>

## Test Types

Before writing a test, you need to decide where it will be executed later:
on the host machine or on the target device connected to the host machine.
Tests that are written for the target device typically will not work on
your host machine due to the missing peripheral and other connectivity.

Using the [Test Hierarchy](structure/hierarchy.md#unit-testing-test-hierarchy) allows you to organize tests
by types and later skip an incompatible group of tests using
[test_filter](../../projectconf/sections/env/options/test/test_filter.md#projectconf-test-filter) or [test_ignore](../../projectconf/sections/env/options/test/test_ignore.md#projectconf-test-ignore) options
in [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf).

### Native

Native tests are intended for the project components that are independent
of physical hardware. You can also use them in pair with Mocking frameworks.

PlatformIO provides you a [Native](../../platforms/native.md#platform-native) development platform to
build and run tests on the local host machine or using [Continuous Integration](../../integration/ci/index.md#ci) VM instance.

#### WARNING
PlatformIO does not install automatically any toolchains
for the [Native](../../platforms/native.md#platform-native) development platform. It depends
on the system `GCC` toolchain that must be added to the `PATH`
system environment variable.

Please check the “Installation” guide for the [Native](../../platforms/native.md#platform-native)
development platform.

### Embedded

Embedded tests are intended for the target devices (boards, hardware). They allow
you to deeply test all project components that are part of your firmware.

How does PlatformIO Unit Testing Runner process embedded tests?

1. It builds a special firmware intended for your target using a compatible
   embedded development platform
2. Uploads a firmware to the end target (flashes device)
3. Connects to the target using a Serial interface and [test_port](../../projectconf/sections/env/options/test/test_port.md#projectconf-test-port)
4. Gathers Serial output from the target and parses test result on the
   host machine
5. Provides test results.

Please check [Testing Frameworks](frameworks/index.md#unit-testing-frameworks) documentation and learn
how to provide a custom configuration or to get full control of
PlatformIO Unit Testing Runner using [Custom Testing Framework](frameworks/custom/index.md#unit-testing-frameworks-custom)
implementation.

### Hybrid

The tests that work on a host machine and on the embedded target are hybrid tests.
You can run them using [Native](../../platforms/native.md#platform-native) development platform or
embedded development [Development Platforms](../../platforms/index.md#platforms).
