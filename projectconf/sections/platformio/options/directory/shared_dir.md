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

<a id="projectconf-pio-shared-dir"></a>

# `shared_dir`

Type: `DirPath` | Multiple: `No` | Default: “<Project>/`shared`”

[Remote Development](../../../../../plus/pio-remote.md#pioremote) uses this folder to synchronize extra files between remote
machine. For example, you can share [extra_scripts](../../../env/options/advanced/extra_scripts.md#projectconf-extra-scripts).

Please note that these folders are automatically shared between remote machine
with [`pio remote run --force-remote`](../../../../../core/userguide/remote/cmd_run.md#cmdoption-pio-remote-run-r) or
[`pio remote test --force-remote`](../../../../../core/userguide/remote/cmd_test.md#cmdoption-pio-remote-test-r) commands:

- [lib_dir](lib_dir.md#projectconf-pio-lib-dir)
- [include_dir](include_dir.md#projectconf-pio-include-dir)
- [src_dir](src_dir.md#projectconf-pio-src-dir)
- [boards_dir](boards_dir.md#projectconf-pio-boards-dir)
- [data_dir](data_dir.md#projectconf-pio-data-dir)
- [test_dir](test_dir.md#projectconf-pio-test-dir)

The default value is `shared`, meaning a directory named “shared”
located in the root of the project.

This option can also be configured by the global environment variable
[`PLATFORMIO_SHARED_DIR`](../../../../../envvars.md#envvar-PLATFORMIO_SHARED_DIR).
