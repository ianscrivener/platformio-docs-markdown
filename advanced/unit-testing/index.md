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

<a id="unit-testing"></a>

# Unit Testing

Unit Testing is a software testing technique that reduces defects in the
newly developed features or reduces bugs when changing the existing functionality.

**PlatformIO Unit Testing** allows you to segregate each part of the firmware/program
and test that the individual parts are working correctly. Using PlatformIO you
can execute the same tests on the local host machine (native), on the multiple
local embedded devices/boards (connected to local host machine), or on both.
When testing both, PlatformIO builds firmware on the host machine, uploads it into
a target device, starts tests and collects the test results into test reports.
The final information will be shown on the host side with informative output
and statistics.

Using [Remote Development](../../plus/pio-remote.md#pioremote) you can start unit tests on the **Remote Device** from
anywhere in the world or integrate with [Continuous Integration](../../integration/ci/index.md#ci) systems.

* [Introduction](introduction.md)
* [Test Runner](runner.md)
  * [Local Test Runner](runner.md#local-test-runner)
  * [Remote Test Runner](runner.md#remote-test-runner)
  * [Test Types](runner.md#test-types)
* [Project Structure](structure/index.md)
  * [Best Practices](structure/best-practices.md)
  * [Test Hierarchy](structure/hierarchy.md)
  * [Shared Code](structure/shared-code.md)
* [Configuration](configuration.md)
  * [Testing options](../../projectconf/sections/env/options/test/index.md)
* [Testing Frameworks](frameworks/index.md)
  * [Doctest](frameworks/doctest.md)
  * [GoogleTest](frameworks/googletest.md)
  * [Unity](frameworks/unity.md)
  * [Custom](frameworks/custom/index.md)
* [Simulators](simulators/index.md)
  * [QEMU](simulators/qemu.md)
  * [Renode](simulators/renode.md)
  * [SimAVR](simulators/simavr.md)
* [Semihosting](semihosting.md)
  * [Introduction](semihosting.md#introduction)
  * [Configuration](semihosting.md#configuration)
  * [Example](semihosting.md#example)
  * [Testing](semihosting.md#testing)
* [CLI Guide](cli.md)
  * [pio test](../../core/userguide/cmd_test.md)
  * [pio remote test](../../core/userguide/remote/cmd_test.md)
