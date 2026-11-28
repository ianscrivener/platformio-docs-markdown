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

<a id="unit-testing-frameworks"></a>

# Testing Frameworks

PlatformIO supports the most popular testing frameworks and allows you to
easily switch between them using the [test_framework](../../../projectconf/sections/env/options/test/test_framework.md#projectconf-test-framework)
option in [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf).

You can mix different frameworks in the same project. For example, use a
more advanced C++ testing framework with Mocks for the [Native](../../../platforms/native.md#platform-native)
development platform to run desktop tests on a host machine and a lightweight
framework, such as [Unity](unity.md#unit-testing-frameworks-unity), for running tests on the
target embedded device with constrained resources.

**Compatibility**

| Framework                                                      | [Test Types](../runner.md#unit-testing-runner-test-types)   | [Development Platforms](../../../platforms/index.md#platforms)                                                                                                                                                   | Mocking   |
|----------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| [Doctest](doctest.md#unit-testing-frameworks-doctest)          | Native                                                      | [Native](../../../platforms/native.md#platform-native)                                                                                                                                                           | No        |
| [GoogleTest](googletest.md#unit-testing-frameworks-googletest) | Any                                                         | [Native](../../../platforms/native.md#platform-native), [Espressif 8266](../../../platforms/espressif8266.md#platform-espressif8266),<br/>[Espressif 32](../../../platforms/espressif32.md#platform-espressif32) | Yes       |
| [Unity](unity.md#unit-testing-frameworks-unity)                | Any                                                         | Any                                                                                                                                                                                                              | No        |

#### TIP
We highly recommend using the [Unity](unity.md#unit-testing-frameworks-unity) testing
framework if you plan to run tests on the target devices with constrained
resources. The [Unity](unity.md#unit-testing-frameworks-unity) has minimal requirements
and works even on the 8-bit AVR MCUs.

See supported testing frameworks:

* [Doctest](doctest.md)
* [GoogleTest](googletest.md)
* [Unity](unity.md)
* [Custom](custom/index.md)
