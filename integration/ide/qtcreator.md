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

<a id="ide-qtcreator"></a>

# Qt Creator

The [Qt Creator](https://github.com/qtproject/qt-creator) is an open source cross-platform integrated development environment. The editor includes such features as syntax highlighting for various languages, project manager, integrated version control systems, rapid code navigation tools and code autocompletion.

Refer to the [Qt-creator Manual](http://doc.qt.io/qtcreator/)
page for more detailed information.

[![image](_static/images/ide/qtcreator/ide-qtcreator-7.png)](../../_images/ide-qtcreator-7.png)
> ##### Contents
> 
> * [Qt Creator](#qt-creator)
>   * [Integration](#integration)
>     * [Project Generator](#project-generator)

## Integration

Integration process consists of these steps:

1. Open system Terminal and install [PlatformIO Core (CLI)](../../core/index.md#piocore)
2. Create new folder for your project and change directory (`cd`) to it
3. Generate a project using PlatformIO Core Project Generator ([`pio project init --ide`](../../core/userguide/project/cmd_init.md#cmdoption-pio-project-init-ide))
4. Import project in IDE.

### Project Generator

The generator will create a [Qt Creator generic project]([https://doc.qt.io/qtcreator/creator-project-generic.html](https://doc.qt.io/qtcreator/creator-project-generic.html)).

Choose board `ID` using [pio boards](../../core/userguide/cmd_boards.md#cmd-boards) or [Embedded Boards Explorer](https://platformio.org/boards)
command and generate project via [`pio project init --ide`](../../core/userguide/project/cmd_init.md#cmdoption-pio-project-init-ide) command:

```shell
pio project init --ide qtcreator --board <ID>

# For example, generate project for Arduino UNO
pio project init --ide qtcreator --board uno
```

Then:

1. Import project via `File > Open File or Project` and select
   `platformio.creator` from the folder where is located [“platformio.ini” (Project Configuration File)](../../projectconf/index.md#projectconf)
2. Switch to `Edit` mode (left panel) and open source file from `src`
   directory (`*.c, *.cpp, *.ino, etc.`)
3. Build project: `Menu: Build > Build All`.

#### WARNING
The libraries which are added, installed or used in the project
after generating process won’t be reflected in IDE. To fix it you
need to reinitialize project using [pio project init](../../core/userguide/project/cmd_init.md#cmd-project-init) (repeat it).
