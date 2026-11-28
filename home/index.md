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

<a id="piohome"></a>

# PlatformIO Home

**PlatformIO Home** is a powerful, modern, and interactive user interface (UI) for PlatformIO
collaborative platform. It’s powered by [PlatformIO Labs’s Modern UI Toolkit](https://piolabs.com/technology/modern-ui-toolkit.html)
and contains the following key instruments:

* [PlatformIO Account](../plus/pio-account.md#pioaccount)
* Project Management
* [Library Management](../librarymanager/index.md#librarymanager)
* [Development Platforms](../platforms/index.md#platforms), [Frameworks](../frameworks/index.md#frameworks), and [Boards](../boards/index.md#boards) Management
* [Device Management](../core/userguide/device/index.md#cmd-device) (serial, logical, and multicast DNS services)
* Static Code Analysis
* Firmware File Explorer
* Firmware Memory Inspection
* Firmware Sections & Symbols Viewer.

> ##### Contents
> 
> * [Installation](#installation)
> * [Quick Start](#quick-start)
>   * [PlatformIO IDE](#platformio-ide)
>   * [PlatformIO Core](#platformio-core)
> * [Demo](#demo)
>   * [Welcome & Project Manager](#welcome-project-manager)
>   * [Project Inspect](#project-inspect)
>     * [Statistics](#statistics)
>     * [Firmware File Explorer](#firmware-file-explorer)
>     * [Firmware Symbols](#firmware-symbols)
>     * [Firmware Sections](#firmware-sections)
>     * [Static Code Analysis](#static-code-analysis)
>   * [Library Manager](#library-manager)
>   * [Board Explorer](#board-explorer)

## Installation

You do not need to install **PlatformIO Home** separately, it’s already built-in in
[PlatformIO IDE](../integration/ide/pioide.md#pioide) and [PlatformIO Core (CLI)](../core/index.md#piocore).

## Quick Start

### PlatformIO IDE

Please open **PlatformIO Home** using (HOME) button on PlatformIO Toolbar:

* **VSCode**: [PlatformIO Toolbar](../integration/ide/vscode.md#ide-vscode-toolbar)

### PlatformIO Core

Please launch **PlatformIO Home** Web-server using [pio home](../core/userguide/cmd_home.md#cmd-home) command and open in
your browser [http://127.0.0.1:8008](http://127.0.0.1:8008).

You can change host and port. Please check [pio home](../core/userguide/cmd_home.md#cmd-home) command for details.

## Demo

### Welcome & Project Manager

![image](_static/images/home/pio-home-welcome.png)

### Project Inspect

#### Statistics

![image](_static/images/home/pio-home-inspect-stats.png)

Only code analysis ([Static Code Analysis](../advanced/static-code-analysis/index.md#check))

![image](_static/images/home/pio-home-inspect-stats-check.png)

#### Firmware File Explorer

![image](_static/images/home/pio-home-inspect-firmware-file-explorer.png)

File Symbols

![image](_static/images/home/pio-home-inspect-firmware-file-explorer-symbols.png)

#### Firmware Symbols

![image](_static/images/home/pio-home-inspect-firmware-symbols.png)

#### Firmware Sections

![image](_static/images/home/pio-home-inspect-firmware-sections.png)

#### Static Code Analysis

![image](_static/images/home/pio-home-inspect-code-defects.png)

### Library Manager

![image](_static/images/home/pio-home-library-stats.png)

### Board Explorer

![image](_static/images/home/pio-home-boards.png)
