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

<a id="piocore-userguide"></a>

# CLI Guide

> ##### Contents
> 
> * [CLI Guide](#cli-guide)
>   * [Usage](#usage)
>   * [Options](#options)
>   * [Commands](#commands)

## Usage

```bash
pio [OPTIONS] COMMAND
```

## Options

### --no-ansi

Do not print ANSI control characters.

See also [`PLATFORMIO_NO_ANSI`](../../envvars.md#envvar-PLATFORMIO_NO_ANSI) and [`PLATFORMIO_FORCE_ANSI`](../../envvars.md#envvar-PLATFORMIO_FORCE_ANSI)
environment variables.

### --version

Show the version of PlatformIO

### --help, -h

Show help for the available options and commands

```bash
$ pio --help
$ pio COMMAND --help
```

## Commands

* [pio access](access/index.md)
  * [pio access grant](access/cmd_grant.md)
  * [pio access list](access/cmd_list.md)
  * [pio access private](access/cmd_private.md)
  * [pio access public](access/cmd_public.md)
  * [pio access revoke](access/cmd_revoke.md)
* [pio account](account/index.md)
  * [pio account destroy](account/cmd_destroy.md)
  * [pio account forgot](account/cmd_forgot.md)
  * [pio account login](account/cmd_login.md)
  * [pio account logout](account/cmd_logout.md)
  * [pio account password](account/cmd_password.md)
  * [pio account register](account/cmd_register.md)
  * [pio account show](account/cmd_show.md)
  * [pio account token](account/cmd_token.md)
  * [pio account update](account/cmd_update.md)
* [pio boards](cmd_boards.md)
  * [Usage](cmd_boards.md#usage)
  * [Description](cmd_boards.md#description)
  * [Examples](cmd_boards.md#examples)
* [pio check](cmd_check.md)
  * [Usage](cmd_check.md#usage)
  * [Description](cmd_check.md#description)
  * [Options](cmd_check.md#options)
  * [Examples](cmd_check.md#examples)
* [pio ci](cmd_ci.md)
  * [Usage](cmd_ci.md#usage)
  * [Description](cmd_ci.md#description)
  * [Options](cmd_ci.md#options)
  * [Examples](cmd_ci.md#examples)
* [pio debug](cmd_debug.md)
  * [Usage](cmd_debug.md#usage)
  * [Description](cmd_debug.md#description)
  * [Options](cmd_debug.md#options)
  * [Examples](cmd_debug.md#examples)
* [pio device](device/index.md)
  * [pio device list](device/cmd_list.md)
  * [pio device monitor](device/cmd_monitor.md)
* [pio home](cmd_home.md)
  * [Usage](cmd_home.md#usage)
  * [Description](cmd_home.md#description)
  * [Options](cmd_home.md#options)
  * [Examples](cmd_home.md#examples)
* [pio org](org/index.md)
  * [pio org add](org/cmd_add.md)
  * [pio org create](org/cmd_create.md)
  * [pio org destroy](org/cmd_destroy.md)
  * [pio org list](org/cmd_list.md)
  * [pio org remove](org/cmd_remove.md)
  * [pio org update](org/cmd_update.md)
* [pio pkg](pkg/index.md)
  * [pio pkg exec](pkg/cmd_exec.md)
  * [pio pkg install](pkg/cmd_install.md)
  * [pio pkg list](pkg/cmd_list.md)
  * [pio pkg outdated](pkg/cmd_outdated.md)
  * [pio pkg pack](pkg/cmd_pack.md)
  * [pio pkg publish](pkg/cmd_publish.md)
  * [pio pkg search](pkg/cmd_search.md)
  * [pio pkg show](pkg/cmd_show.md)
  * [pio pkg uninstall](pkg/cmd_uninstall.md)
  * [pio pkg unpublish](pkg/cmd_unpublish.md)
  * [pio pkg update](pkg/cmd_update.md)
* [pio project](project/index.md)
  * [pio project config](project/cmd_config.md)
  * [pio project init](project/cmd_init.md)
  * [pio project metadata](project/cmd_metadata.md)
* [pio remote](remote/index.md)
  * [PlatformIO Remote Agent](remote/cmd_agent.md)
  * [pio remote device](remote/cmd_device.md)
  * [pio remote run](remote/cmd_run.md)
  * [pio remote test](remote/cmd_test.md)
  * [pio remote update](remote/cmd_update.md)
* [pio run](cmd_run.md)
  * [Usage](cmd_run.md#usage)
  * [Description](cmd_run.md#description)
  * [Options](cmd_run.md#options)
  * [Examples](cmd_run.md#examples)
* [pio settings](cmd_settings.md)
  * [pio settings get](cmd_settings.md#pio-settings-get)
  * [pio settings set](cmd_settings.md#pio-settings-set)
  * [pio settings reset](cmd_settings.md#pio-settings-reset)
* [pio system](system/index.md)
  * [PlatformIO Shell Completion](system/completion/index.md)
  * [pio system info](system/cmd_info.md)
  * [pio system prune](system/cmd_prune.md)
* [pio team](team/index.md)
  * [pio team add](team/cmd_add.md)
  * [pio team create](team/cmd_create.md)
  * [pio team destroy](team/cmd_destroy.md)
  * [pio team list](team/cmd_list.md)
  * [pio team remove](team/cmd_remove.md)
  * [pio team update](team/cmd_update.md)
* [pio test](cmd_test.md)
  * [Usage](cmd_test.md#usage)
  * [Description](cmd_test.md#description)
  * [Options](cmd_test.md#options)
  * [Examples](cmd_test.md#examples)
* [pio upgrade](cmd_upgrade.md)
  * [Usage](cmd_upgrade.md#usage)
  * [Description](cmd_upgrade.md#description)
  * [Options](cmd_upgrade.md#options)
  * [Examples](cmd_upgrade.md#examples)
