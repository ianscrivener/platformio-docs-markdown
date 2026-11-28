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

<a id="envvars"></a>

# Environment Variables

[Environment variables](http://en.wikipedia.org/wiki/Environment_variable)
are a set of dynamic named values that can affect the way running processes
will behave on a computer. PlatformIO handles variables which start with
`PLATFORMIO_` prefix.

How to set environment variable?

```bash
# Windows
set VARIABLE_NAME=VALUE

# Windows GUI -> https://www.youtube.com/watch?v=bEroNNzqlF4

# Unix (bash, zsh)
export VARIABLE_NAME=VALUE

# Unix (fish)
set -x VARIABLE_NAME VALUE
```

> ##### Contents
> 
> * [General](#general)
> * [Directories](#directories)
> * [Building](#building)
> * [Uploading](#uploading)
> * [Settings](#settings)

## General

PlatformIO uses *General* environment variables for the common
operations/commands.

### CI

PlatformIO handles `CI` variable which is setup by
[Continuous Integration](http://en.wikipedia.org/wiki/Continuous_integration)
(Travis, Circle and etc.) systems.
PlatformIO uses it to disable prompts and progress bars. In other words,
`CI=true` automatically setup [`PLATFORMIO_DISABLE_PROGRESSBAR`](#envvar-PLATFORMIO_DISABLE_PROGRESSBAR) to
`true`.

### PLATFORMIO_AUTH_TOKEN

Allows one to specify Personal Authentication Token that could be used for
automatic login in to [PlatformIO Account](plus/pio-account.md#pioaccount). It is very useful for [Continuous Integration](integration/ci/index.md#ci)
systems and [Remote Development](plus/pio-remote.md#pioremote) operations where you are not able manually authorize.

You can get own Personal Authentication Token using [pio account token](core/userguide/account/cmd_token.md#cmd-account-token)
command.

### PLATFORMIO_FORCE_ANSI

Force to output ANSI control character even if the output is a `pipe` (not a `tty`).
The possible values are `true` and `false`. Default is `PLATFORMIO_FORCE_ANSI=false`.

### PLATFORMIO_NO_ANSI

Do not print ANSI control characters.
The possible values are `true` and `false`. Default is `PLATFORMIO_NO_ANSI=false`.

You can also use [`pio --no-ansi`](core/userguide/index.md#cmdoption-pio-no-ansi) flag for [PlatformIO Core (CLI)](core/index.md#piocore).

### PLATFORMIO_DISABLE_PROGRESSBAR

Disable progress bar for package/library downloader and uploader. This is
useful when calling PlatformIO from subprocess and output is a `pipe` (not a `tty`).
The possible values are `true` and `false`. Default is `PLATFORMIO_DISABLE_PROGRESSBAR=false`.

### PLATFORMIO_DISABLE_UPGRADE_CHECK

Disable upgrade availability checks.
The possible values are `true` and `false`. Default is `PLATFORMIO_DISABLE_UPGRADE_CHECK=false`.

### PLATFORMIO_SYSTEM_TYPE

This environment variable allows you to manually specify the system type, overriding the automatic detection.
Examples:

* `windows_amd64`
* `windows_arm64`
* `linux_x86_64`
* `linux_armv7l`
* `darwin_arm64`

### PLATFORMIO_RUN_JOBS

Allows one to override [`pio run --jobs`](core/userguide/cmd_run.md#cmdoption-pio-run-j).

## Directories

### PLATFORMIO_CORE_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [core_dir](projectconf/sections/platformio/options/directory/core_dir.md#projectconf-pio-core-dir).

It may need to re-install [PlatformIO Core (CLI)](core/index.md#piocore) (remove default core directory) to take effect.

### PLATFORMIO_GLOBALLIB_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [globallib_dir](projectconf/sections/platformio/options/directory/globallib_dir.md#projectconf-pio-globallib-dir).

### PLATFORMIO_PLATFORMS_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [platforms_dir](projectconf/sections/platformio/options/directory/platforms_dir.md#projectconf-pio-platforms-dir).

### PLATFORMIO_PACKAGES_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [packages_dir](projectconf/sections/platformio/options/directory/packages_dir.md#projectconf-pio-packages-dir).

### PLATFORMIO_CACHE_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [cache_dir](projectconf/sections/platformio/options/directory/cache_dir.md#projectconf-pio-cache-dir).

### PLATFORMIO_BUILD_CACHE_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [build_cache_dir](projectconf/sections/platformio/options/directory/build_cache_dir.md#projectconf-pio-build-cache-dir).

### PLATFORMIO_WORKSPACE_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [workspace_dir](projectconf/sections/platformio/options/directory/workspace_dir.md#projectconf-pio-workspace-dir).

### PLATFORMIO_INCLUDE_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [include_dir](projectconf/sections/platformio/options/directory/include_dir.md#projectconf-pio-include-dir).

### PLATFORMIO_SRC_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [src_dir](projectconf/sections/platformio/options/directory/src_dir.md#projectconf-pio-src-dir).

### PLATFORMIO_LIB_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [lib_dir](projectconf/sections/platformio/options/directory/lib_dir.md#projectconf-pio-lib-dir).

### PLATFORMIO_LIBDEPS_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [libdeps_dir](projectconf/sections/platformio/options/directory/libdeps_dir.md#projectconf-pio-libdeps-dir).

### PLATFORMIO_BUILD_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [build_dir](projectconf/sections/platformio/options/directory/build_dir.md#projectconf-pio-build-dir).

### PLATFORMIO_DATA_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [data_dir](projectconf/sections/platformio/options/directory/data_dir.md#projectconf-pio-data-dir).

### PLATFORMIO_TEST_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [test_dir](projectconf/sections/platformio/options/directory/test_dir.md#projectconf-pio-test-dir).

### PLATFORMIO_BOARDS_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [boards_dir](projectconf/sections/platformio/options/directory/boards_dir.md#projectconf-pio-boards-dir).

### PLATFORMIO_MONITOR_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [monitor_dir](projectconf/sections/platformio/options/directory/monitor_dir.md#projectconf-pio-monitor-dir).

### PLATFORMIO_SHARED_DIR

Allows one to override [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [shared_dir](projectconf/sections/platformio/options/directory/shared_dir.md#projectconf-pio-shared-dir).

### PLATFORMIO_REMOTE_AGENT_DIR

Allows one to override [`pio remote agent start --working-dir`](core/userguide/remote/cmd_agent.md#cmdoption-pio-remote-agent-start-d).

## Building

### PLATFORMIO_BUILD_FLAGS

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [build_flags](projectconf/sections/env/options/build/build_flags.md#projectconf-build-flags).

Examples:

```bash
# Unix:
export PLATFORMIO_BUILD_FLAGS=-DFOO
export PLATFORMIO_BUILD_FLAGS=-DFOO -DBAR=1 -Wall

# Windows:
SET PLATFORMIO_BUILD_FLAGS=-DFOO
SET PLATFORMIO_BUILD_FLAGS=-DFOO -DBAR=1 -Wall
```

#### WARNING
Consider using [Interpolation of Values](projectconf/interpolation.md#projectconf-interpolation) instead of `PLATFORMIO_BUILD_FLAGS`
environment variable if additional build flags contain preprocessor directive with
special characters (`$`, `&`, `~`, etc) in its value.

### PLATFORMIO_BUILD_SRC_FLAGS

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [build_src_flags](projectconf/sections/env/options/build/build_src_flags.md#projectconf-build-src-flags).

### PLATFORMIO_BUILD_SRC_FILTER

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [build_src_filter](projectconf/sections/env/options/build/build_src_filter.md#projectconf-build-src-filter).

### PLATFORMIO_EXTRA_SCRIPTS

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [extra_scripts](projectconf/sections/env/options/advanced/extra_scripts.md#projectconf-extra-scripts).

### PLATFORMIO_DEFAULT_ENVS

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [default_envs](projectconf/sections/platformio/options/generic/default_envs.md#projectconf-pio-default-envs).

## Uploading

### PLATFORMIO_UPLOAD_PORT

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [upload_port](projectconf/sections/env/options/upload/upload_port.md#projectconf-upload-port).

### PLATFORMIO_UPLOAD_FLAGS

Allows one to set [“platformio.ini” (Project Configuration File)](projectconf/index.md#projectconf) option [upload_flags](projectconf/sections/env/options/upload/upload_flags.md#projectconf-upload-flags).

## Settings

Allows one to override PlatformIO settings. You can manage them via
[pio settings](core/userguide/cmd_settings.md#cmd-settings) command.

### PLATFORMIO_SETTING_CHECK_PLATFORMIO_INTERVAL

Allows one to override setting [check_platformio_interval](core/userguide/cmd_settings.md#setting-check-platformio-interval).

### PLATFORMIO_SETTING_CHECK_PRUNE_SYSTEM_THRESHOLD

Allows one to override setting [check_prune_system_threshold](core/userguide/cmd_settings.md#setting-check-prune-system-threshold).

### PLATFORMIO_SETTING_ENABLE_CACHE

Allows one to override setting [enable_cache](core/userguide/cmd_settings.md#setting-enable-cache).

### PLATFORMIO_SETTING_ENABLE_TELEMETRY

Allows one to override setting [enable_telemetry](core/userguide/cmd_settings.md#setting-enable-telemetry).

### PLATFORMIO_SETTING_FORCE_VERBOSE

Allows one to override setting [force_verbose](core/userguide/cmd_settings.md#setting-force-verbose).

### PLATFORMIO_SETTING_PROJECTS_DIR

Allows one to override setting [projects_dir](core/userguide/cmd_settings.md#setting-projects-dir).

### PLATFORMIO_SETTING_ENABLE_PROXY_STRICT_SSL

Allows one to override setting [enable_proxy_strict_ssl](core/userguide/cmd_settings.md#setting-enable-proxy-strict-ssl).

### PLATFORMIO_SETTING_DISABLE_UDEV_RULES_CHECK

Allows one to override setting [disable_udev_rules_check](core/userguide/cmd_settings.md#setting-disable-udev-rules-check).
