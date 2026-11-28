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

<a id="piocore"></a>

# PlatformIO Core (CLI)

**PlatformIO Core** (CLI tool) is the heart of the entire PlatformIO ecosystem and consists of

* Multi-platform Build System
* Unified Package Manager
* [Library Management](../librarymanager/index.md#librarymanager)
* [Library Dependency Finder (LDF)](../librarymanager/ldf.md#ldf)
* [Serial Port Monitor](userguide/device/cmd_monitor.md#cmd-device-monitor)
* Integration components ([Cloud & Desktop IDEs](../integration/ide/index.md#ide) and [Continuous Integration](../integration/ci/index.md#ci)).

**PlatformIO Core** is written in [Python](https://www.python.org/downloads/)
and works on Windows, macOS, Linux, FreeBSD and *ARM*-based credit-card sized
computers ([Raspberry Pi](http://www.raspberrypi.org),
[BeagleBone](http://beagleboard.org),
[CubieBoard](http://cubieboard.org),
[Samsung ARTIK](https://www.artik.io), etc.).

**PlatformIO Core** provides a rich and documented Command Line Interface (CLI).
The other PlatformIO-based software and IDEs are based on **PlatformIO Core CLI**,
such as [PlatformIO IDE](../integration/ide/pioide.md#pioide). In other words, they wrap **PlatformIO Core** with own GUI.

#### NOTE
Please note that you do not need to install **PlatformIO Core** if you are going
to use [PlatformIO IDE](../integration/ide/pioide.md#pioide). **PlatformIO Core** is built into
PlatformIO IDE and you will be able to use it within PlatformIO IDE Terminal.

If you need **PlatformIO Core** commands outside PlatformIO IDE, please [Install Shell Commands](installation/shell-commands.md#piocore-install-shell-commands).

* [Installation](installation/index.md)
  * [System Requirements](installation/requirements.md)
  * [Installation Methods](installation/methods/index.md)
  * [Development Version](installation/development-version.md)
  * [Install Shell Commands](installation/shell-commands.md)
  * [99-platformio-udev.rules](installation/udev-rules.md)
  * [Integration with custom applications (extensions, plugins)](installation/integration.md)
  * [Proxy Configuration](installation/proxy-configuration.md)
  * [Troubleshooting](installation/troubleshooting.md)
  * [Uninstall PlatformIO Core and dependent packages](installation/uninstall.md)
* [Quick Start](quickstart.md)
  * [Setting Up the Project](quickstart.md#setting-up-the-project)
  * [Board Identifier](quickstart.md#board-identifier)
  * [Initialize Project](quickstart.md#initialize-project)
  * [Process Project](quickstart.md#process-project)
  * [Further Reading](quickstart.md#further-reading)
* [CLI Guide](userguide/index.md)
  * [Usage](userguide/index.md#usage)
  * [Options](userguide/index.md#options)
  * [Commands](userguide/index.md#commands)
