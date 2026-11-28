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

<a id="unit-testing-frameworks-custom"></a>

# Custom Testing Framework

* **Configuration:**
  [test_framework](../../../../projectconf/sections/env/options/test/test_framework.md#projectconf-test-framework) = `custom`

#### SEE ALSO
We welcome you to provide a PR to the
[https://github.com/platformio/platformio-core/pulls](https://github.com/platformio/platformio-core/pulls) with support
for the missing testing framework or file a new request at
[https://github.com/platformio/platformio-core/issues](https://github.com/platformio/platformio-core/issues)

If you found a testing framework that is not supported by PlatformIO
or the existing runner has limitations, this guide will help you to
implement a custom Unit Test Runner and get full control of the
testing process.

* [Custom Test Runner](runner.md)
* [Test Runner API](api.md)
  * [TestStatus](api.md#teststatus)
  * [TestCase](api.md#testcase)
  * [TestCaseSource](api.md#testcasesource)
  * [CustomTestRunner](api.md#customtestrunner)
* [Examples](examples/index.md)
  * [Custom Unity Library](examples/custom_unity_library.md)
