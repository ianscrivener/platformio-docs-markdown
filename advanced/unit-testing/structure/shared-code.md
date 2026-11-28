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

<a id="unit-testing-shared-code"></a>

# Shared Code

By default, PlatformIO does not build the main source code from the [src_dir](../../../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir)
folder in pair with a test source code. If you have a shared/common code
between your “main” and “test” programs, you have 2 options:

1. We recommend splitting the source code into multiple
   components and placing them into the [lib_dir](../../../projectconf/sections/platformio/options/directory/lib_dir.md#projectconf-pio-lib-dir) (project’s
   private libraries and components). [Library Dependency Finder (LDF)](../../../librarymanager/ldf.md#ldf) will find and include these libraries
   automatically in the build process. You can include any library/component header file
   in your test or main application source code using `#include <MyComponent.h>`.

   See [Local & Embedded: Calculator](https://github.com/platformio/platformio-examples/tree/develop/unit-testing/calculator)
   for an example, where we have a “calculator” component in the
   [lib_dir](../../../projectconf/sections/platformio/options/directory/lib_dir.md#projectconf-pio-lib-dir) folder and include it in the tests and
   the main application using `#include <calculator.h>`.
2. **NOT RECOMMENDED**. Manually instruct PlatformIO to build the main source code
   from the [src_dir](../../../projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir) folder in pair with a test source code using
   the [test_build_src](../../../projectconf/sections/env/options/test/test_build_src.md#projectconf-test-build-src) option in [“platformio.ini” (Project Configuration File)](../../../projectconf/index.md#projectconf):
   ```ini
   [env:myenv]
   platform = ...
   test_build_src = true
   ```

   This is very useful if you unit test independent libraries where you
   can’t split source code.

   #### WARNING
   Please note that you will need to use `#ifndef PIO_UNIT_TESTING` and `#endif`
   guard to hide non-test related source code. For example, own `main()`,
   `setup() / loop()`, or `app_main()` functions.
