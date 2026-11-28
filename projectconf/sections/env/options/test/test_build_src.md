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

<a id="projectconf-test-build-src"></a>

# `test_build_src`

Type: `Bool (yes or no)` | Multiple: `No` | Default: `no`

Setting `test_build_src` to `yes` will force [Unit Testing](../../../../../advanced/unit-testing/index.md#unit-testing) engine
to build the main source code from [src_dir](../../../platformio/options/directory/src_dir.md#projectconf-pio-src-dir) in pair
with a test code. See [Shared Code](../../../../../advanced/unit-testing/structure/shared-code.md#unit-testing-shared-code) for details.

**Example**

```ini
[env:myenv]
platform = ...
test_build_src = yes
```
