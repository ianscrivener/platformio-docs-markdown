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

<a id="projectconf-pio-packages-dir"></a>

# `packages_dir`

Type: `DirPath` | Multiple: `No` | Default: “[core_dir](core_dir.md#projectconf-pio-core-dir)/packages”

Global storage where **PlatformIO Package Manager** installs [Development Platforms](../../../../../platforms/index.md#platforms)
dependencies (toolchains, [Frameworks](../../../../../frameworks/index.md#frameworks), SDKs, upload and debug tools).

This option can also be configured by the global environment variable
[`PLATFORMIO_PACKAGES_DIR`](../../../../../envvars.md#envvar-PLATFORMIO_PACKAGES_DIR).
