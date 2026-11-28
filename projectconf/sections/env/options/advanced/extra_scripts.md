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

<a id="projectconf-extra-scripts"></a>

# `extra_scripts`

Type: `FilePath` | Multiple: `Yes`

A list of PRE and POST extra scripts. Paths are relative to the project
folder. See details and examples in the [Advanced Scripting](../../../../../scripting/index.md#scripting) and
[Launch Types](../../../../../scripting/launch_types.md#scripting-launch-types) sections.

If you plan to share these scripts with [Remote Development](../../../../../plus/pio-remote.md#pioremote) machine, please
put them to [shared_dir](../../../platformio/options/directory/shared_dir.md#projectconf-pio-shared-dir).

This option can also be set by the global environment
variable [`PLATFORMIO_EXTRA_SCRIPTS`](../../../../../envvars.md#envvar-PLATFORMIO_EXTRA_SCRIPTS).
