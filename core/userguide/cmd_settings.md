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

<a id="cmd-settings"></a>

# pio settings

Manage PlatformIO settings

> ##### Contents
> 
> * [pio settings](#pio-settings)
>   * [pio settings get](#pio-settings-get)
>     * [Usage](#usage)
>     * [Description](#description)
>     * [Settings](#settings)
>       * [`check_platformio_interval`](#check-platformio-interval)
>       * [`check_prune_system_threshold`](#check-prune-system-threshold)
>       * [`enable_cache`](#enable-cache)
>       * [`force_verbose`](#force-verbose)
>       * [`projects_dir`](#projects-dir)
>       * [`enable_proxy_strict_ssl`](#enable-proxy-strict-ssl)
>       * [`disable_udev_rules_check`](#disable-udev-rules-check)
>       * [`enable_telemetry`](#enable-telemetry)
>     * [Examples](#examples)
>   * [pio settings set](#pio-settings-set)
>     * [Usage](#id1)
>     * [Description](#id2)
>     * [Examples](#id3)
>   * [pio settings reset](#pio-settings-reset)
>     * [Usage](#id4)
>     * [Description](#id5)
>     * [Examples](#id6)

<a id="cmd-settings-get"></a>

## pio settings get

### Usage

```bash
pio settings get [NAME]
```

### Description

#### NOTE
* The `Yes` value is equal to: `True`, `Y`, `1` and is not case sensitive.
* You can override these settings using [Environment Variables](../../envvars.md#envvars).

Get/List existing settings

### Settings

<a id="setting-check-platformio-interval"></a>

#### `check_platformio_interval`

* **Default:**
  7
* **Values:**
  Days (Number)

An interval for checking for the new version of PlatformIO Core.

<a id="setting-check-prune-system-threshold"></a>

#### `check_prune_system_threshold`

* **Default:**
  1024
* **Values:**
  Megabytes (Number)

Check for pruning unnecessary data threshold (megabytes). You can list unnecessary
PlatformIO system data using [`pio system prune --dry-run`](system/cmd_prune.md#cmdoption-pio-system-prune-dry-run) command. See
[pio system prune](system/cmd_prune.md#cmd-system-prune) for the other options.

Do disable checking for unnecessary data, please set threshold to `0` using
[pio settings set](#cmd-settings-set) command.

<a id="setting-enable-cache"></a>

#### `enable_cache`

* **Default:**
  Yes
* **Values:**
  Yes/No

Enable caching for Package Manager and for API requests.

<a id="setting-force-verbose"></a>

#### `force_verbose`

* **Default:**
  No
* **Values:**
  Yes/No

Force verbose output when processing environments. This setting overrides

* [`pio run --verbose`](cmd_run.md#cmdoption-pio-run-v)
* [`pio ci --verbose`](cmd_ci.md#cmdoption-pio-ci-v)
* [`pio test --verbose`](cmd_test.md#cmdoption-pio-test-v)

<a id="setting-projects-dir"></a>

#### `projects_dir`

* **Default:**
  ~/Documents/PlatformIO/Projects
* **Values:**
  Path to folder

Default location for PlatformIO projects (PlatformIO Home).

<a id="setting-enable-proxy-strict-ssl"></a>

#### `enable_proxy_strict_ssl`

* **Default:**
  Yes
* **Values:**
  Yes/No

Verify the proxy server certificate against the list of supplied CAs.
See also PlatformIO Core [Proxy Configuration](../installation/proxy-configuration.md#piocore-install-proxy-configuration).

<a id="setting-disable-udev-rules-check"></a>

#### `disable_udev_rules_check`

* **Default:**
  No
* **Values:**
  Yes/No

Disable check for udev rules on Linux.
See [99-platformio-udev.rules](../installation/udev-rules.md#platformio-udev-rules) for more details about udev rules and
how to install them.

<a id="setting-enable-telemetry"></a>

#### `enable_telemetry`

* **Default:**
  Yes
* **Values:**
  Yes/No

Share minimal diagnostics and usage information to help us make PlatformIO better.

The source code of telemetry service is [open source](https://github.com/platformio/platformio-core/blob/develop/platformio/telemetry.py).
You can make sure that we **DO NOT SHARE PRIVATE** information or
source code of your project. All information shares **ANONYMOUSLY**.

Which data do we collect and why?

* **A version of Python Interpreter**. [PlatformIO Core (CLI)](../index.md#piocore) is written in [Python language](https://www.python.org/),
  including development [Development Platforms](../../platforms/index.md#platforms). We need to know which Python version produces
  such type of exceptions (see below), which is more popular, which version we should
  drop and focus on a new one
* [PlatformIO Core (CLI)](../index.md#piocore) **errors/exceptions**. We report automatically fatal exceptions raised
  by [PlatformIO Core source code](https://github.com/platformio/platformio-core) but NOT by your project
* **The name of the used platform, board, framework**. We collect this type of information
  to have a clear picture which software products are the most widely used by our
  Community and for the which we should provide frequent updates and add new features (
  for example, “atmelavr”, “arduino”, “uno”, etc.)
* **The name of CLI command**. It helps us to improve our CLI. For example, “run”,
  “lib list”)
* The name of [Cloud & Desktop IDEs](../../integration/ide/index.md#ide). This is very important information for us. We create native
  extensions based on the popularity of IDEs (for example, [PlatformIO IDE for VSCode](../../integration/ide/vscode.md#ide-vscode), [CLion](../../integration/ide/clion.md#ide-clion))

**Thanks a lot that you keep this setting enabled!**

### Examples

1. List all settings and theirs current values

```default
> pio settings get

Name                            Value [Default]   Description
------------------------------------------------------------------------------------------
check_platformio_interval       7                 Check for the new PlatformIO Core interval (days)
check_prune_system_threshold    1024              Check for pruning unnecessary data threshold (megabytes)
enable_cache                    Yes               Enable caching for HTTP API requests
enable_telemetry                Yes               Telemetry service <https://bit.ly/pio-telemetry> (Yes/No)
force_verbose                   No                Force verbose output when processing environments
projects_dir                    ~/Documents/PlatformIO/Projects Default location for PlatformIO projects (PlatformIO Home)
```

1. Show specified setting

```bash
> pio settings get check_prune_system_threshold
Name                            Value [Default]   Description
------------------------------------------------------------------------------------------
check_prune_system_threshold    1024              Check for pruning unnecessary data threshold (megabytes)
```

<a id="cmd-settings-set"></a>

## pio settings set

### Usage

```bash
pio settings set NAME VALUE
```

### Description

Set new value for the setting

### Examples

Change to check for the new PlatformIO Core each day

```bash
> pio settings set check_platformio_interval 1
The new value for the setting has been set!
Name                            Value [Default]   Description
------------------------------------------------------------------------------------------
check_platformio_interval       1 [7]             Check for the new PlatformIO interval (days)
```

<a id="cmd-settings-reset"></a>

## pio settings reset

### Usage

```bash
pio settings reset
```

### Description

Reset settings to default

### Examples

```bash
> pio settings reset
The settings have been reset!

Name                            Value [Default]   Description
------------------------------------------------------------------------------------------
check_platformio_interval       7                 Check for the new PlatformIO Core interval (days)
check_prune_system_threshold    1024              Check for pruning unnecessary data threshold (megabytes)
enable_cache                    Yes               Enable caching for HTTP API requests
enable_telemetry                Yes               Telemetry service <https://bit.ly/pio-telemetry> (Yes/No)
force_verbose                   No                Force verbose output when processing environments
projects_dir                    ~/Documents/PlatformIO/Projects Default location for PlatformIO projects (PlatformIO Home)
```
