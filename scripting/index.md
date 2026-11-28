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

<a id="scripting"></a>

# Advanced Scripting

#### WARNING
Advanced Scripting is recommended for Advanced Users and requires
knowledge of the Python language.

The PlatformIO Build System allows the user to extend the build process with
custom scripts using the Python interpreter and
the [SCons](http://www.scons.org) construction tool.
Build flags, upload flags, targets, toolchains data and other information are
available for modification as [SCons Construction Environments](http://www.scons.org/doc/production/HTML/scons-user.html#chap-environments).
Custom scripts are included with [extra_scripts](../projectconf/sections/env/options/advanced/extra_scripts.md#projectconf-extra-scripts).

#### WARNING
Please note that you can not run or debug these scripts independently
with Python interpreter. They will be loaded automatically when the
[pio run](../core/userguide/cmd_run.md#cmd-run) command processes the project environment.

* [Launch Types](launch_types.md)
* [Construction Environments](construction_environments.md)
* [Pre & Post Actions](actions.md)
* [Build Middlewares](middlewares.md)
* [Custom Targets](custom_targets.md)
  * [Build System API](custom_targets.md#build-system-api)
  * [Examples](custom_targets.md#examples)
* [Examples](examples/index.md)
  * [Custom options in `platformio.ini`](examples/platformio_ini_custom_options.md)
  * [Split C/C++ build flags](examples/split_build_flags.md)
  * [Extra linker flags without `-Wl,` prefix](examples/extra_linker_flags.md)
  * [Upload to Cloud (OTA)](examples/upload_to_cloud.md)
  * [Custom firmware/program name](examples/custom_program_name.md)
  * [Asking for input (prompts)](examples/asking_for_input.md)
  * [Override package files](examples/override_package_files.md)
  * [Override board configuration](examples/override_board_configuration.md)
  * [Extra Python packages](examples/extra_python_packages.md)
  * [Build external sources](examples/external_sources.md)
