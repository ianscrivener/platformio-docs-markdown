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

<a id="ide-emacs"></a>

# Emacs

GNU Emacs is an extensible, customizable text editor - and more. At its core is
an interpreter for Emacs Lisp, a dialect of the
[Lisp programming language](http://en.wikipedia.org/wiki/Lisp_programming_language)
with extensions to support text editing.

Refer to the [Emacs Documentation](https://www.gnu.org/software/emacs/#Manuals)
page for more detailed information.

[![image](_static/images/ide/emacs/ide-platformio-emacs.png)](../../_images/ide-platformio-emacs.png)
> ##### Contents
> 
> * [Emacs](#emacs)
>   * [Integration](#integration)
>     * [Project Generator](#project-generator)
>     * [PlatformIO-Mode](#platformio-mode)
>     * [Code Completion and Navigation](#code-completion-and-navigation)

## Integration

Integration process consists of these steps:

1. Open system Terminal and install [PlatformIO Core (CLI)](../../core/index.md#piocore)
2. Create new folder for your project and change directory (`cd`) to it
3. Generate a project using PlatformIO Core Project Generator ([`pio project init --ide`](../../core/userguide/project/cmd_init.md#cmdoption-pio-project-init-ide))
4. Open project in Emacs.

### Project Generator

Choose board `ID` using [pio boards](../../core/userguide/cmd_boards.md#cmd-boards) or [Embedded Boards Explorer](https://platformio.org/boards)
command and generate project via [`pio project init --ide`](../../core/userguide/project/cmd_init.md#cmdoption-pio-project-init-ide) command:

```shell
pio project init --ide emacs --board <ID>
```

#### WARNING
The libraries which are added, installed or used in the project
after generating process won’t be reflected in IDE. To fix it you
need to reinitialize project using [pio project init](../../core/userguide/project/cmd_init.md#cmd-project-init) (repeat it).

### PlatformIO-Mode

An Emacs minor mode has been written to facilitate building and uploading from within Emacs.
It can be installed from the MELPA repository using `M-x package-install`.
See the MELPA [Getting Started](https://melpa.org/#/getting-started) page for more information.

Setup instructions and an example config can be found at the [Github page](https://github.com/ZachMassia/platformio-mode).

There are 6 predefined targets for building.

* `platformio_build`  - Build project without auto-uploading.        (`C-c i b`)
* `platformio_clean`  - Clean compiled objects.                      (`C-c i c`)
* `platformio_upload` - Build and upload (if no errors).             (`C-c i u`)
* `platformio_programmer_upload` - Build and upload using external programmer (if no errors, see [Upload using Programmer](../../platforms/atmelavr.md#atmelavr-upload-via-programmer)). (`C-c i p`)
* `platformio_spiffs_upload`  - Upload files to file system SPIFFS (see [Using Filesystem](../../platforms/espressif8266.md#platform-espressif-uploadfs)). (`C-c i s`)
* `platformio_update` - Update installed platforms and libraries.    (`C-c i d`)

### Code Completion and Navigation

Please install the next:

* [C/C++/ObjC language server supporting cross references, hierarchies, completion and semantic highlighting](https://github.com/MaskRay/ccls)
* [Emacs client for ccls, a C/C++ language server](https://github.com/MaskRay/emacs-ccls).
