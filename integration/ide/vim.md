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

<a id="ide-vim"></a>

# Vim

[Vim](http://www.vim.org/) is an open-source, powerful and configurable text
editor. Vim is designed for use both from a command-line interface and as a
standalone application in a graphical user interface.

![image](_static/images/ide/vim/ide-platformio-vim.png)
> ##### Contents
> 
> * [Vim](#vim)
>   * [Integration](#integration)
>     * [Project Generator](#project-generator)
>   * [Articles / Manuals](#articles-manuals)

## Integration

Integration process consists of these steps:

1. Open system Terminal and install [PlatformIO Core (CLI)](../../core/index.md#piocore)
2. Create new folder for your project and change directory (`cd`) to it
3. Generate a project using PlatformIO Core Project Generator ([`pio project init --ide`](../../core/userguide/project/cmd_init.md#cmdoption-pio-project-init-ide))
4. Import project in IDE.

### Project Generator

Choose board `ID` using [pio boards](../../core/userguide/cmd_boards.md#cmd-boards) or [Embedded Boards Explorer](https://platformio.org/boards)
command and generate project via [`pio project init --ide`](../../core/userguide/project/cmd_init.md#cmdoption-pio-project-init-ide) command:

```shell
pio project init --ide vim --board <ID>
```

#### WARNING
The libraries which are added, installed or used in the project
after generating process won’t be reflected in IDE. To fix it you
need to reinitialize project using [pio project init](../../core/userguide/project/cmd_init.md#cmd-project-init) (repeat it).

Recommended bundles:

* [C/C++/ObjC language server supporting cross references, hierarchies, completion and semantic highlighting](https://github.com/MaskRay/ccls)
* [Async language server protocol plugin for vim and neovim](https://github.com/prabirshrestha/vim-lsp)
* [“vim-pio” Plugin](https://github.com/normen/vim-pio)
* [“Neomake-PlatformIO” Plugin](https://github.com/coddingtonbear/neomake-platformio)

Put to the project directory `Makefile` wrapper with contents:

```make
# Uncomment lines below if you have problems with $PATH
#SHELL := /bin/bash
#PATH := /usr/local/bin:$(PATH)

all:
        pio -f -c vim run

upload:
        pio -f -c vim run --target upload

clean:
        pio -f -c vim run --target clean

program:
        pio -f -c vim run --target program

uploadfs:
        pio -f -c vim run --target uploadfs

update:
        pio -f -c vim update
```

Pre-defined targets:

+ `Build` - Build project without auto-uploading
+ `Clean` - Clean compiled objects.
+ `Upload` - Build and upload (if no errors)
+ `Upload using Programmer` see [Upload using Programmer](../../platforms/atmelavr.md#atmelavr-upload-via-programmer)
+ `Upload SPIFFS image` see [Using Filesystem](../../platforms/espressif8266.md#platform-espressif-uploadfs)

Now, in VIM `cd /path/to/this/project` and press `Ctrl+B` or `Cmd+B`
(Mac). *PlatformIO* should compile your source code from the `src` directory,
make firmware and upload it.

#### NOTE
If hotkey doesn’t work for you, try to add this line
`nnoremap <C-b> :make<CR>` to `~/.vimrc`

## Articles / Manuals

* [コマンドラインでArduino開発 : vim + platformio (Arduino development at the command line: VIM + PlatformIO, Japanese)](http://qiita.com/caad1229/items/7b5fb47f034ae6e0baf2)
