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

<a id="cmd-remote-agent"></a>

# PlatformIO Remote Agent

Start [PlatformIO Remote Agent](#cmd-remote-agent) on a host machine and work remotely with
your devices **WITHOUT** extra software, services, SSH, VPN, tunneling or
opening incoming network ports.

[Remote Development](../../../plus/pio-remote.md#pioremote) supports wired and wireless devices. Wired devices should be
connected physically to host machine where [PlatformIO Remote Agent](#cmd-remote-agent) is started,
where wireless devices should be visible for [PlatformIO Remote Agent](#cmd-remote-agent) to provide
network operations Over-The-Air (OTA).

> ##### Contents
> 
> * [PlatformIO Remote Agent](#platformio-remote-agent)
>   * [pio remote agent list](#pio-remote-agent-list)
>     * [Usage](#usage)
>     * [Description](#description)
>     * [Example](#example)
>   * [pio remote agent start](#pio-remote-agent-start)
>     * [Usage](#id1)
>     * [Description](#id2)
>     * [Options](#options)

<a id="cmd-remote-agent-list"></a>

## pio remote agent list

### Usage

```default
pio remote agent list
```

### Description

List active [PlatformIO Remote Agent](#cmd-remote-agent) s started using own [PlatformIO Account](../../../plus/pio-account.md#pioaccount)
or shared with you by other PlatformIO developers.

### Example

```default
> pio remote agent list

innomac.local
-------------
ID: 98853d930......788d77375e7
Started: 2016-10-26 16:32:56
```

---

<a id="cmd-remote-agent-start"></a>

## pio remote agent start

### Usage

```bash
pio remote agent start [OPTIONS]
```

### Description

Start [PlatformIO Remote Agent](#cmd-remote-agent) and work remotely with your devices from
anywhere in the world. This command can be run as daemon or added to
autostart list of your OS.

### Options

### -n, --name

Agent name/alias. By default, machine’s `hostname` will be used.
You can use this name later for [pio remote device](cmd_device.md#cmd-remote-device) and [pio remote run](cmd_run.md#cmd-remote-run)
commands. Good names are home, office, lab or etc.

### -s, --share

Share your agent/devices with other PlatformIO developers who have
[PlatformIO Account](../../../plus/pio-account.md#pioaccount): friends, co-workers, team, etc.

The valid value for `--share` option is email address that was used for
[pio account register](../account/cmd_register.md#cmd-account-register) command.

### -d, --working-dir

A working directory where [PlatformIO Remote Agent](#cmd-remote-agent) stores projects data for
incremental synchronization and embedded programs for PlatformIO Process Supervisor.
