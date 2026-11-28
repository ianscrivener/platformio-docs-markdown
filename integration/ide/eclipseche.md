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

<a id="ide-eclipseche"></a>

# Eclipse Che

[Eclipse Che](https://www.eclipse.org/che/) is an open-source Java based
developer workspace server and cloud integrated development environment (IDE)
which provides a remote development platform for multi-user purpose. The
workspace server comes with a RESTful webservice and provides high flexibility.
It also contains a SDK which can be used to create plug-ins for languages,
frameworks or tools.

> ##### Contents
> 
> * [Eclipse Che](#eclipse-che)
>   * [Demo](#demo)
>   * [Integration](#integration)
>   * [Quick Start](#quick-start)
>   * [Multi-Project workspace](#multi-project-workspace)

#### NOTE
1. Please make sure to read [Remote Development](../../plus/pio-remote.md#pioremote) guide first.
2. You need [PlatformIO Account](../../plus/pio-account.md#pioaccount) if you don’t have it. Registration is FREE.
3. You should have a running [PlatformIO Remote Agent](../../core/userguide/remote/cmd_agent.md#cmd-remote-agent) on a remote machine
   where hardware devices are connected physically or accessible for the
   remote operations. See **Remote Development** [Quick Start](../../plus/pio-remote.md#pio-remote-quickstart) for details.

## Demo

![image](_static/images/ide/eclipseche/ide-eclipseche-demo.png)

## Integration

1. [Sign in to Codenvy (based on Eclipse Che)](https://codenvy.com). A
   registration is FREE and gives you unlimited private projects.
2. Open [Workspaces](https://codenvy.io/dashboard/#/workspaces) tab
3. Click on “Add Workspace”, then switch to “Runtime” tab.
   * **Name** set to “PlatformIO”
   * **Stack** search for `PLATFORMIO`
   * Click on “Create” button, then “Open”.

![image](_static/images/ide/eclipseche/ide-eclipseche-new-workspace.png)
1. Using opened Terminal, please log in to [PlatformIO Account](../../plus/pio-account.md#pioaccount) using
   [pio account login](../../core/userguide/account/cmd_login.md#cmd-account-login) command.

## Quick Start

Let’s create our first PlatformIO-based Codenvy Project

1. Click on `Menu: Workspace > Create New Project` and select
   `platformio-arduino-blink` sample. Set “Name” to “Arduino Blink” and
   press “Create”.

![image](_static/images/ide/eclipseche/ide-eclipseche-create-project.png)
1. Now you can use dropdown Commands menu and process project with “run” command

![image](_static/images/ide/eclipseche/ide-eclipseche-run-project.png)
1. If you prefer to work with [PlatformIO Core (CLI)](../../core/index.md#piocore) CLI, then you can process project
   using Cloud IDE Terminal and the next commands:
   * [pio run](../../core/userguide/cmd_run.md#cmd-run) - build project locally (using Cloud IDE’s virtual machine)
   * [pio run -t clean](../../core/userguide/cmd_run.md#cmd-run) - clean project
   * [pio remote run -t upload](../../core/userguide/remote/cmd_run.md#cmd-remote-run) - upload firmware (program) to a remote device
   * [pio remote device list](../../core/userguide/remote/cmd_device.md#cmd-remote-device-list) - list available remote devices
   * [pio remote device monitor](../../core/userguide/remote/cmd_device.md#cmd-remote-device-monitor) - Remote Serial Port Monitor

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

In this case, you need to use `-d, --project-dir` option for [pio run](../../core/userguide/cmd_run.md#cmd-run)
or [pio remote run](../../core/userguide/remote/cmd_run.md#cmd-remote-run) commands:

* `pio remote run --project-dir project-A -t upload` build Project-A
* `pio remote run --project-dir project-A -t upload` remote firmware uploading
  : using Project-A
* `pio remote run -d project-B -t upload` remote firmware (program) uploading
  : using Project-B

See documentation for [`pio remote run --project-dir`](../../core/userguide/remote/cmd_run.md#cmdoption-pio-remote-run-d) option.
