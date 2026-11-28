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

<a id="projectconf-section-env"></a>

# Section `[env]`

> * [Common `[env]`](#common-env)
> * [Working `[env:NAME]`](#working-env-name)
> * [Options](#options)

Each project may have multiple *configuration environments* defining
the available project tasks for building, programming, debugging, unit
testing, device monitoring, library dependencies, etc. The
configuration environments are declared using `[env]` sections in
[“platformio.ini” (Project Configuration File)](../../index.md#projectconf).

The allowed options are listed under [Options]().

## Common `[env]`

An optional configuration environment with common options that will be
shared between all `[env:NAME]` environments in the platformio.ini
file. It is very useful if the configuration file has a lot of
environments `[env:NAME]` and they share common settings.

For example:

```ini
[env]
platform = ststm32
framework = stm32cube
board = nucleo_l152re
lib_deps = Dep1, Dep2

[env:release]
build_flags = -D RELEASE
lib_deps =
    ${env.lib_deps}
    Dep3

[env:debug]
build_type = debug
build_flags = -D DEBUG
lib_deps = DepCustom
```

In this example we have two configuration environments `release`
and `debug`. This is equivalent to duplicating all options as shown below:

```ini
[env:release]
platform = ststm32
framework = stm32cube
board = nucleo_l152re
build_flags = -D RELEASE
lib_deps = Dep1, Dep2, Dep3

[env:debug]
platform = ststm32
framework = stm32cube
board = nucleo_l152re
build_type = debug
build_flags = -D DEBUG
lib_deps = DepCustom
```

<a id="projectconf-section-env-named"></a>

## Working `[env:NAME]`

A working environment in PlatformIO is defined using the `[env:NAME]` syntax.
This environment is used by various PlatformIO commands such as [pio run](../../../core/userguide/cmd_run.md#cmd-run),
[pio test](../../../core/userguide/cmd_test.md#cmd-test), [pio check](../../../core/userguide/cmd_check.md#cmd-check), [pio debug](../../../core/userguide/cmd_debug.md#cmd-debug), and others.
Every project must define at least one working environment.

You can define multiple working environments in your project by using different
names for the `[env:NAME]` section. It’s important to note that each
environment must have a unique name. The name should only include lowercase
letters `a-z`, numbers `0-9`, and special characters `_` (underscore) and
`-` (hyphen). For example, `[env:hello_world]` is a valid name.

If you have defined multiple working environments and you only want to process
a subset of them, you can use the `-e` or `--environment` option with the
PlatformIO commands mentioned above. You can specify the name of the environment
you want to process using this option.

In addition to using the `-e` option, you can define a default set of working
environments for the PlatformIO commands to process by using the `[platformio]`
[default_envs](../platformio/options/generic/default_envs.md#projectconf-pio-default-envs) option. This can be useful if you frequently
work with a specific set of environments and don’t want to specify them
every time you run a command.

## Options

* [Platform options](options/platform/index.md)
  * [`platform`](options/platform/platform.md)
  * [`platform_packages`](options/platform/platform_packages.md)
  * [`framework`](options/platform/framework.md)
  * [`board`](options/platform/board.md)
  * [`board_build.mcu`](options/platform/board_build.mcu.md)
  * [`board_build.f_cpu`](options/platform/board_build.f_cpu.md)
  * [`board_build.ldscript`](options/platform/board_build.ldscript.md)
  * [More options](options/platform/index.md#more-options)
* [Build options](options/build/index.md)
  * [`build_type`](options/build/build_type.md)
  * [`build_flags`](options/build/build_flags.md)
  * [`build_src_flags`](options/build/build_src_flags.md)
  * [`build_unflags`](options/build/build_unflags.md)
  * [`build_src_filter`](options/build/build_src_filter.md)
  * [`targets`](options/build/targets.md)
* [Library options](options/library/index.md)
  * [`lib_deps`](options/library/lib_deps.md)
  * [`lib_ignore`](options/library/lib_ignore.md)
  * [`lib_extra_dirs`](options/library/lib_extra_dirs.md)
  * [`lib_ldf_mode`](options/library/lib_ldf_mode.md)
  * [`lib_compat_mode`](options/library/lib_compat_mode.md)
  * [`lib_archive`](options/library/lib_archive.md)
* [Upload options](options/upload/index.md)
  * [`upload_port`](options/upload/upload_port.md)
  * [`upload_protocol`](options/upload/upload_protocol.md)
  * [`upload_speed`](options/upload/upload_speed.md)
  * [Common baud rates](options/upload/upload_speed.md#common-baud-rates)
  * [`upload_flags`](options/upload/upload_flags.md)
  * [`upload_resetmethod`](options/upload/upload_resetmethod.md)
  * [`upload_command`](options/upload/upload_command.md)
* [Monitor options](options/monitor/index.md)
  * [`monitor_port`](options/monitor/monitor_port.md)
  * [`monitor_speed`](options/monitor/monitor_speed.md)
  * [`monitor_parity`](options/monitor/monitor_parity.md)
  * [`monitor_filters`](options/monitor/monitor_filters.md)
  * [`monitor_rts`](options/monitor/monitor_rts.md)
  * [`monitor_dtr`](options/monitor/monitor_dtr.md)
  * [`monitor_eol`](options/monitor/monitor_eol.md)
  * [`monitor_raw`](options/monitor/monitor_raw.md)
  * [`monitor_echo`](options/monitor/monitor_echo.md)
  * [`monitor_encoding`](options/monitor/monitor_encoding.md)
* [Check options](options/check/index.md)
  * [`check_tool`](options/check/check_tool.md)
  * [`check_flags`](options/check/check_flags.md)
  * [`check_severity`](options/check/check_severity.md)
  * [`check_skip_packages`](options/check/check_skip_packages.md)
  * [`check_src_filters`](options/check/check_src_filters.md)
* [Testing options](options/test/index.md)
  * [`test_framework`](options/test/test_framework.md)
  * [`test_filter`](options/test/test_filter.md)
  * [`test_ignore`](options/test/test_ignore.md)
  * [`test_port`](options/test/test_port.md)
  * [`test_speed`](options/test/test_speed.md)
  * [`test_build_src`](options/test/test_build_src.md)
  * [`test_testing_command`](options/test/test_testing_command.md)
* [Debugging options](options/debug/index.md)
  * [`debug_tool`](options/debug/debug_tool.md)
  * [`debug_build_flags`](options/debug/debug_build_flags.md)
  * [`debug_init_break`](options/debug/debug_init_break.md)
  * [`debug_init_cmds`](options/debug/debug_init_cmds.md)
  * [`debug_extra_cmds`](options/debug/debug_extra_cmds.md)
  * [`debug_load_cmds`](options/debug/debug_load_cmds.md)
  * [`debug_load_mode`](options/debug/debug_load_mode.md)
  * [`debug_server`](options/debug/debug_server.md)
  * [`debug_port`](options/debug/debug_port.md)
  * [`debug_speed`](options/debug/debug_speed.md)
  * [`debug_svd_path`](options/debug/debug_svd_path.md)
  * [`debug_server_ready_pattern`](options/debug/debug_server_ready_pattern.md)
  * [`debug_test`](options/debug/debug_test.md)
* [Advanced options](options/advanced/index.md)
  * [`extends`](options/advanced/extends.md)
  * [`extra_scripts`](options/advanced/extra_scripts.md)
