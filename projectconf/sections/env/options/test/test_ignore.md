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

<a id="projectconf-test-ignore"></a>

# `test_ignore`

Type: `String (Pattern)` | Multiple: `Yes`

Ignore test suites whose path relative to the
[test_dir](../../../platformio/options/directory/test_dir.md#projectconf-pio-test-dir) matches the specified pattern.
See [Test Hierarchy](../../../../../advanced/unit-testing/structure/hierarchy.md#unit-testing-test-hierarchy) for more details.

Also, you can override this option using the [`pio test --ignore`](../../../../../core/userguide/cmd_test.md#cmdoption-pio-test-i) command.

| Pattern   | Meaning                          |
|-----------|----------------------------------|
| `*`       | matches everything               |
| `?`       | matches any single character     |
| `[seq]`   | matches any character in seq     |
| `[!seq]`  | matches any character not in seq |

**Example**

```ini
[env:myenv]
platform = embedded
test_ignore =
  embedded/*
  test_suite[13]
```
