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

<a id="pioremote"></a>

# Remote Development

**Your devices are always with you!**

> ##### Contents
> 
> * [Features](#features)
> * [Use Cases](#use-cases)
> * [Technology](#technology)
> * [Installation](#installation)
> * [Quick Start](#quick-start)
> * [CLI Guide](#cli-guide)

**PlatformIO Remote Development Solution** allows you to work remotely with devices from
*Anywhere In The World*. No matter where are you now! Run a small and
cross-platform [PlatformIO Remote Agent](../core/userguide/remote/cmd_agent.md#cmd-remote-agent) on a remote machine and you are able to
list active devices (wireless + wired), to upload firmware (program),
to process remote unit tests, or to start remote debugging session via
**Remote Serial Port Monitor**.

Using **PlatformIO Remote Development Solution** you can share your devices with colleagues across your
organization or friends. In combination with [Cloud IDEs](../integration/ide/index.md#ide-cloud), you can create
awesome things at any time when inspiration comes to you.

You must have an [PlatformIO Account](pio-account.md#pioaccount) to use **PlatformIO Remote Development Solution**.
A registration is **FREE**.

## Features

* [Remote Device Manager](../core/userguide/remote/cmd_device.md#cmd-remote-device)
* [Remote Serial Port Monitor](../core/userguide/remote/cmd_device.md#cmd-remote-device-monitor)
* [Remote Firmware Updates](../core/userguide/remote/cmd_run.md#cmd-remote-run)
* Share devices with your team members
* Continuous Deployment
* Continuous Delivery
* Remote Unit Testing

## Use Cases

* **Cloud IDE:**
  Program your devices from anywhere in the world using the most popular
  [Cloud IDEs](../integration/ide/index.md#ide-cloud). You do not need to install any extra software, no need to
  have static IP or open network ports. Everything works out of the box.
* **Devices behind card sized PC:**
  Work with your favorite development environment and program devices connected
  to card-sized PC (Raspberry Pi, Cubie Board, etc.). You do not need to open
  SSH ports, install any extra Linux packages, toolchains.
* **Remote Unit Testing:**
  Instruct any of [Continuous Integration](../integration/ci/index.md#ci) services to run remote tests on a physical device.
  See the documentation for [Remote Test Runner](../advanced/unit-testing/runner.md#unit-testing-runner-remote).

  How does it work?
  - You commit new changes to your source code repository
  - [Continuous Integration](../integration/ci/index.md#ci) service deploys unit tests to a remote agent
  - [Unit Testing](../advanced/unit-testing/index.md#unit-testing) engine runs tests on a physical device, process them,
    and send results
  - [Continuous Integration](../integration/ci/index.md#ci) service prints results in human readable format
  - If one test fails, current CI build will fail too.
* **Board Farm:**
  A similar concept as described in “Remote Unit Testing” above. Let’s imagine
  that you need to test some logic on the unlimited number of target devices.
  Very often it can be the same hardware prototype but with different factory
  revisions.

  You connect these devices via USB hub to PC and instruct **PlatformIO Remote Development Solution** to
  process your test on ALL targets connected to a specific agent. See
  documentation below.
* **Remote Serial Monitor:**
  Sometimes you don’t have physical access to a target device but you need to
  read data from some serial port. **PlatformIO Remote Development Solution** allows you to connect to a
  remote agent and list connected devices with their serial ports. See
  [pio remote device monitor](../core/userguide/remote/cmd_device.md#cmd-remote-device-monitor) command for details.

## Technology

![image](_static/images/pio-remote-architecture.png)

**PlatformIO Remote Development Solution** is an own PlatformIO technology
for remote solutions without external dependencies to
operating system or its software based on [client-server architecture](https://en.wikipedia.org/wiki/Client–server_model).
The Server component (PlatformIO Cloud) plays a role of coupling link between
[PlatformIO Remote Agent](../core/userguide/remote/cmd_agent.md#cmd-remote-agent) and Client ([PlatformIO Remote CLI](../core/userguide/remote/index.md#cmd-remote), [Cloud IDEs](../integration/ide/index.md#ide-cloud),
[Continuous Integration](../integration/ci/index.md#ci), SDKs, etc.).
When you start [PlatformIO Remote Agent](../core/userguide/remote/cmd_agent.md#cmd-remote-agent), it connects over the Internet with
PlatformIO Cloud and listen for the actions/commands which you can send in Client
role from anywhere in the world.

**PlatformIO Remote Development Solution** is multi-agents and multi-clients system. A single agent can be
shared with multiple clients, where different clients can use the same agent.
This approach allows one to work with distributed hardware located in the different
places, networks, etc.

This technology allows one to work with remote devices in generic form as you
do that with local devices using PlatformIO ecosystem. The only one difference
is a prefix “remote” before each generic PlatformIO command. For example,
listing of local and remote devices will look like [pio device list](../core/userguide/device/cmd_list.md#cmd-device-list) and
[pio remote device list](../core/userguide/remote/cmd_device.md#cmd-remote-device-list).

## Installation

**PlatformIO Remote Development Solution** is built into [PlatformIO IDE](../integration/ide/pioide.md#pioide). Please open PlatformIO IDE Terminal
and run `pio remote --help` command for usage (see [PlatformIO Remote CLI](../core/userguide/remote/index.md#cmd-remote)).

If you do not have [PlatformIO IDE](../integration/ide/pioide.md#pioide), or use [Cloud IDEs](../integration/ide/index.md#ide-cloud) or a card-sized PC
(Raspberry Pi, BeagleBoard, etc.), please install [PlatformIO Core (CLI)](../core/index.md#piocore).

<a id="pio-remote-quickstart"></a>

## Quick Start

1. Start **PlatformIO Remote Development Solution** Agent using [pio remote agent start](../core/userguide/remote/cmd_agent.md#cmd-remote-agent-start) command on a
   **remote machine** where devices are connected physically or are accessible
   via network. **PlatformIO Remote Development Solution** **Agent works on Windows, macOS, Linux and Linux ARMv6+**.
   It means that you can use desktop machine, laptop or credit card sized PC
   (Raspberry Pi, BeagleBoard, etc).

   You can share own devices/hardware with friends, team or other developers
   using [`pio remote agent start --share`](../core/userguide/remote/cmd_agent.md#cmdoption-pio-remote-agent-start-s) option.
2. Using **host machine** ([PlatformIO Remote CLI](../core/userguide/remote/index.md#cmd-remote), [Cloud IDEs](../integration/ide/index.md#ide-cloud) Terminal in
   a browser, SDKs, etc.), please authorize via [pio account login](../core/userguide/account/cmd_login.md#cmd-account-login)
   command with the same credentials that you used on the previous step.
   Now, you can use [PlatformIO Remote CLI](../core/userguide/remote/index.md#cmd-remote) commands to work with
   **remote machine** and its devices.

   You don’t need to have networking or other access to **remote machine**
   where **PlatformIO Remote Development Solution** Agent is started.

   If you use **PlatformIO Remote Development Solution** in pair with [Continuous Integration](../integration/ci/index.md#ci) or want automatically authorize,
   please set [`PLATFORMIO_AUTH_TOKEN`](../envvars.md#envvar-PLATFORMIO_AUTH_TOKEN) system environment variable
   instead of using [pio account login](../core/userguide/account/cmd_login.md#cmd-account-login) command.

#### NOTE
In case with [Cloud IDEs](../integration/ide/index.md#ide-cloud), your browser with Cloud IDE’s VM is a
“host machine”. The machine where devices are connected physically (your
real PC) is called “remote machine” in this case. You should run
**PlatformIO Remote Development Solution** Agent here (not in Cloud IDE’s Terminal).

#### NOTE
Please use local IP as “upload port” when device is not connected directly
to a remote machine where **PlatformIO Remote Development Solution** Agent is started but supports natively
Over-the-Air (OTA) updates. For example, [Espressif 8266](../platforms/espressif8266.md#platform-espressif8266) and
[Over-the-Air (OTA) update](../platforms/espressif8266.md#platform-espressif-ota). In this case, the final command for remote
OTA update will look as `pio remote run -t upload --upload-port 192.168.0.255`
or `pio remote run -t upload --upload-port myesp8266.local`.

## CLI Guide

* [PlatformIO Remote CLI](../core/userguide/remote/index.md)
  * [PlatformIO Remote Agent](../core/userguide/remote/cmd_agent.md)
    * [pio remote agent list](../core/userguide/remote/cmd_agent.md#pio-remote-agent-list)
    * [pio remote agent start](../core/userguide/remote/cmd_agent.md#pio-remote-agent-start)
  * [pio remote device](../core/userguide/remote/cmd_device.md)
    * [pio remote device list](../core/userguide/remote/cmd_device.md#pio-remote-device-list)
    * [pio remote device monitor](../core/userguide/remote/cmd_device.md#pio-remote-device-monitor)
  * [pio remote run](../core/userguide/remote/cmd_run.md)
    * [Usage](../core/userguide/remote/cmd_run.md#usage)
    * [Description](../core/userguide/remote/cmd_run.md#description)
    * [Options](../core/userguide/remote/cmd_run.md#options)
    * [Example](../core/userguide/remote/cmd_run.md#example)
  * [pio remote test](../core/userguide/remote/cmd_test.md)
    * [Usage](../core/userguide/remote/cmd_test.md#usage)
    * [Description](../core/userguide/remote/cmd_test.md#description)
    * [Options](../core/userguide/remote/cmd_test.md#options)
    * [Examples](../core/userguide/remote/cmd_test.md#examples)
  * [pio remote update](../core/userguide/remote/cmd_update.md)
    * [Usage](../core/userguide/remote/cmd_update.md#usage)
    * [Description](../core/userguide/remote/cmd_update.md#description)
    * [Options](../core/userguide/remote/cmd_update.md#options)
    * [Examples](../core/userguide/remote/cmd_update.md#examples)
