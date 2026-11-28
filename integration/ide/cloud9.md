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

<a id="ide-cloud9"></a>

# Cloud9

[Cloud9](https://c9.io/) combines a powerful online code editor with a full
Ubuntu workspace in the cloud.
Workspaces are powered by Docker Ubuntu containers that give you full freedom
over your environment, including sudo rights. Do a git push, compile SASS, see
server output, and Run apps easily with the built-in Terminal and Runners.

> ##### Contents
> 
> * [Cloud9](#cloud9)
>   * [Demo](#demo)
>   * [Integration](#integration)
>   * [Quick Start](#quick-start)
>   * [PlatformIO Build System](#platformio-build-system)
>   * [Remote Device Manager](#remote-device-manager)
>   * [Remote Firmware Uploading](#remote-firmware-uploading)
>   * [Remote Serial Port Monitor](#remote-serial-port-monitor)
>   * [Multi-Project workspace](#multi-project-workspace)

#### NOTE
1. Please make sure to read [Remote Development](../../plus/pio-remote.md#pioremote) guide first.
2. You need [PlatformIO Account](../../plus/pio-account.md#pioaccount) if you don’t have it. Registration is FREE.
3. You should have a running [PlatformIO Remote Agent](../../core/userguide/remote/cmd_agent.md#cmd-remote-agent) on a remote machine
   where hardware devices are connected physically or accessible for the
   remote operations. See **Remote Development** [Quick Start](../../plus/pio-remote.md#pio-remote-quickstart) for details.

## Demo

[![image](_static/images/ide/cloud9/ide-cloud9-demo.jpg)](https://www.youtube.com/watch?v=NX56_0Ea_K8)

## Integration

1. [Sign in to Cloud9](https://c9.io/dashboard.html). A registration is FREE
   and gives you for FREE 1 private workspace (where you can host multiple
   PlatformIO Projects) and unlimited public workspaces.
2. Create a new workspace using **Blank** template

![image](_static/images/ide/cloud9/ide-cloud9-new-workspace.png)
1. Install [PlatformIO Core (CLI)](../../core/index.md#piocore) using Cloud IDE Terminal. Paste a next command

```bash
sudo python -c "$(curl -fsSL https://raw.githubusercontent.com/platformio/platformio/develop/scripts/get-platformio.py)"
```

![image](_static/images/ide/cloud9/ide-cloud9-install-pio-cli.png)
1. Log in to [PlatformIO Account](../../plus/pio-account.md#pioaccount) using [pio account login](../../core/userguide/account/cmd_login.md#cmd-account-login) command.

## Quick Start

Let’s create our first PlatformIO-based Cloud9 Project

1. Initialize new PlatformIO-based Project. Run a next command in Cloud IDE
   Terminal:
   ```bash
   pio project init --board <ID>

   # initialize project for Arduino Uno
   pio project init --board uno
   ```

   To get board `ID` please use [pio boards](../../core/userguide/cmd_boards.md#cmd-boards) command or
   [Embedded Boards Explorer](https://platformio.org/boards).
2. Create new source file named `main.cpp` in `src` folder using
   Project Tree (left side). Please make right click on `src` folder,
   then “New File” and insert a next content:
   ```c
   #include <Arduino.h>

   int i = 0;

   void setup() {
       Serial.begin(9600);
       Serial.println("Hello Cloud9!");
   }

   void loop() {
       /*  serial echo */
       while (Serial.available()) {
           Serial.write(Serial.read());
       }

       i++;
       Serial.println(i);
       delay(100);
   }
   ```

![image](_static/images/ide/cloud9/ide-cloud9-init-project.png)
1. If you prefer to work with [PlatformIO Core (CLI)](../../core/index.md#piocore) CLI, then you can process project
   using Cloud IDE Terminal and the next commands:
   * [pio run](../../core/userguide/cmd_run.md#cmd-run) - build project locally (using Cloud IDE’s virtual machine)
   * [pio run -t clean](../../core/userguide/cmd_run.md#cmd-run) - clean project
   * [pio remote run -t upload](../../core/userguide/remote/cmd_run.md#cmd-remote-run) - upload firmware (program) to a remote device
   * [pio remote device list](../../core/userguide/remote/cmd_device.md#cmd-remote-device-list) - list available remote devices
   * [pio remote device monitor](../../core/userguide/remote/cmd_device.md#cmd-remote-device-monitor) - Remote Serial Port Monitor

   If you are interested in better integration with Cloud9 and GUI, please
   read guide below where we will explain how to create custom Build System
   for PlatformIO and own Runners.

## PlatformIO Build System

Cloud9 allows one to create own build system and use hotkey or command
(Menu: Run > Build) to build a project.

Let’s create PlatformIO Build System that will be used for C/C++/H/INO/PDE
files by default. Please click on `Menu: Run > Build System > New Build System`
and replace all content with the next:

```js
{
    "cmd" : ["pio", "run", "-d", "$file"],
    "info" : "Building $project_path/$file_name",
    "selector": "^.*\\.(cpp|c|h|hpp|S|ini|ino|pde)$"
}
```

Save new Build System and give a name `PIOBuilder`. Now, you can select it
as default Build System using `Menu: Run > Build System > PIOBuilder`.

## Remote Device Manager

Remote Device Manager works in pair with [Remote Development](../../plus/pio-remote.md#pioremote).
You can list remote devices that are connected to host machine where
[PlatformIO Remote Agent](../../core/userguide/remote/cmd_agent.md#cmd-remote-agent) is started or are visible for it.

Let’s create New Run Configuration (shortcut) that will be used for Remote Device Manager.
Please click on `Menu: Run > Run Configurations > Manage...`, then
“Add New Config” and specify the next values:

* **First Blank Input**: a name of runner. Please set it to “PIO: Remote Devices”
* **Command**: set to `pio remote device list`
* **Runner**: set to “Shell command”

![image](_static/images/ide/cloud9/ide-cloud9-runner-ota-devices.png)

<a id="ide-cloud9-ota-updates"></a>

## Remote Firmware Uploading

Remote Firmware Uploading works in pair with [Remote Development](../../plus/pio-remote.md#pioremote).
You can deploy firmware (program) to any devices which are visible for [PlatformIO Remote Agent](../../core/userguide/remote/cmd_agent.md#cmd-remote-agent).

Let’s create New Run Configuration (shortcut) that will be used for Remote Firmware Uploading.
Please click on `Menu: Run > Run Configurations > Manage...`, then
“Add New Config” and specify the next values:

* **First Blank Input**: a name of runner. Please set it to “PIO: Remote Upload”
* **Command**: set to `pio remote run -t upload`
* **Runner**: set to “Shell command”

![image](_static/images/ide/cloud9/ide-cloud9-runner-ota-uploading.png)

## Remote Serial Port Monitor

Remote Serial Port Monitor works in pair with [Remote Development](../../plus/pio-remote.md#pioremote).
You can read or send data to any device that is connected to host machine
where [PlatformIO Remote Agent](../../core/userguide/remote/cmd_agent.md#cmd-remote-agent) is started.
To list active agents please use this command [pio remote agent list](../../core/userguide/remote/cmd_agent.md#cmd-remote-agent-list).

Let’s create New Run Configuration (shortcut) that will be used for Remote Serial Port Monitor.
Please click on `Menu: Run > Run Configurations > Manage...`, then
“Add New Config” and specify the next values:

* **First Blank Input**: a name of runner. Please set it to “PIO: Remote Serial Monitor”
* **Command**: set to `pio remote device monitor`
* **Runner**: set to “Shell command”

![image](_static/images/ide/cloud9/ide-cloud9-runner-ota-serial-monitor.png)

## Multi-Project workspace

You can have multiple PlatformIO-based Projects in the same workspace. We
recommend a next folders structure:

```default
├── project-A
│   ├── lib
│   │   └── README
│   ├── platformio.ini
│   └── src
│       └── main.ino
└── project-B
    ├── lib
    │   └── README
    ├── platformio.ini
    └── src
        ├── main.cpp
        └── main.h
```

In this case, you need to create 2 “New Run Configuration” for
[Remote Firmware Uploading](#ide-cloud9-ota-updates) with using the next **commands**:

* `pio remote run --project-dir project-A -t upload` for Project-A
* `pio remote run -d project-B -t upload` for Project-B

See documentation for [`pio remote run --project-dir`](../../core/userguide/remote/cmd_run.md#cmdoption-pio-remote-run-d) option.
