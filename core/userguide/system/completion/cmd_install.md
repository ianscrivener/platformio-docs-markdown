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

<a id="cmd-system-completion-install"></a>

# pio system completion install

> ##### Contents
> 
> * [pio system completion install](#pio-system-completion-install)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)
>   * [Examples](#examples)

## Usage

```bash
pio system completion install [OPTIONS] [SHELL]
```

## Description

Install tab completion support for:

* [fish](https://fishshell.com/)
* [zsh](http://www.zsh.org/)
* [bash](https://www.gnu.org/software/bash)

### Options

### --path

Custom installation path of the code to be evaluated by the shell.
The standard installation path is used by default.

## Examples

```default
> pio system completion install

PlatformIO CLI completion has been installed for fish shell to ~/.config/fish/completions/pio.fish
Please restart a current shell session
```
