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

# Configuration

**Static Code Analysis** can be configured from [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf)
using the next options:

* [Check options](../../projectconf/sections/env/options/check/index.md)
  * [`check_tool`](../../projectconf/sections/env/options/check/check_tool.md)
  * [`check_flags`](../../projectconf/sections/env/options/check/check_flags.md)
  * [`check_severity`](../../projectconf/sections/env/options/check/check_severity.md)
  * [`check_skip_packages`](../../projectconf/sections/env/options/check/check_skip_packages.md)
  * [`check_src_filters`](../../projectconf/sections/env/options/check/check_src_filters.md)

You can also override some options using [pio check](../../core/userguide/cmd_check.md#cmd-check) command.

Custom tool version can be configured using [platform_packages](../../projectconf/sections/env/options/platform/platform_packages.md#projectconf-env-platform-packages) option.
Check [PlatformIO Registry](https://registry.platformio.org/) for the available versions.

**Example**

```ini
[env:myenv]
platform = ...
board = ...
check_tool = cppcheck
platform_packages = tool-cppcheck@1.260.0
```
