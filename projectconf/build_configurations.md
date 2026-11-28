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

<a id="build-configurations"></a>

# Build Configurations

There are 3 types ([build_type](sections/env/options/build/build_type.md#projectconf-build-type)) of build configuration in
PlatformIO:

* **`release`:**
  **Default configuration**. A “release” configuration of your firmware/program
  does not contain symbolic debug information and is optimized for the firmware
  size or speed (depending on [Development Platforms](../platforms/index.md#platforms))
* **`test`:**
  A “test” configuration extends a build environment with `PIO_UNIT_TESTING`
  macro and with extra flags provided by the [Unit Testing](../advanced/unit-testing/index.md#unit-testing) framework
* **`debug`:**
  A “debug” configuration of your firmware/program is compiled with full
  symbolic debug information and no optimization. Optimization complicates
  debugging because the relationship between source code and generated
  instructions is more complex.

#### NOTE
If you need to control build flags that are specific for debug configuration please
refer to [debug_build_flags](sections/env/options/debug/debug_build_flags.md#projectconf-debug-build-flags).

If you need to build a project in `debug` configuration, please use one of
these options:

* In [PlatformIO IDE for VSCode](../integration/ide/vscode.md#ide-vscode): Use build option **Pre-Debug** or **Pre-Debug All** in the `Project Tasks` menu.
* Add [build_type](sections/env/options/build/build_type.md#projectconf-build-type) with `debug` value to [“platformio.ini” (Project Configuration File)](index.md#projectconf)
* Use [pio debug](../core/userguide/cmd_debug.md#cmd-debug) command.

#### NOTE
[Debugging](../plus/debugging.md#piodebug) automatically switches to `debug` configuration when you do
project debugging from [PlatformIO IDE](../integration/ide/pioide.md#pioide) or use the [pio debug](../core/userguide/cmd_debug.md#cmd-debug) command.

To avoid having [Debugging](../plus/debugging.md#piodebug) rebuild the project, please create a
separate build environment that defines `build_type = debug`. See
the example below where the `mydebug` build environment will be used
automatically by [Debugging](../plus/debugging.md#piodebug):

```ini
[env]
platform = ...
board = ...
framework = ...
... other common configuration

[env:myrelease]
some_extra_options = ...

[env:mydebug]
build_type = debug
some_extra_options = ...
```

Please note that you can set a default build environment per a project using the
[default_envs](sections/platformio/options/generic/default_envs.md#projectconf-pio-default-envs) option in [Section [platformio]](sections/platformio/index.md#projectconf-section-platformio).
