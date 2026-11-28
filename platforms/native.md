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

<a id="platform-native"></a>

# Native

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/native](https://registry.platformio.org/platforms/platformio/native)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/native`

Native development platform is intended to be used for desktop OS. This platform uses built-in toolchains (preferable based on GCC), frameworks, libs from particular OS where it will be run.

For more detailed information please visit [vendor site](https://registry.platformio.org/platforms/platformio/native?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Installation](#installation)
> * [Running of Program](#running-of-program)
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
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

## Installation

PlatformIO does not install automatically any toolchains
for the **native** development platform. It depends
on the system `GCC` toolchain that must be added to the `PATH`
system environment variable.

Please open the system terminal and type `gcc --version`. If the
`gcc` command is not found, you have to install the GCC toolchain
manually depending on your operating system:

* **Windows** - follow the [MSYS2](https://www.msys2.org/)
  installation guide and add the following paths to the `PATH`
  system environment variable:
  ```default
  C:\msys64\mingw64\bin
  C:\msys64\ucrt64\bin
  C:\msys64\usr\bin
  ```
* **Linux** - open the system terminal and run the following commands:
  ```shell
  sudo apt update
  sudo apt install build-essential
  ```
* **macOS** - open the system terminal and install Xcode Command Line Tools
  ```shell
  xcode-select --install
  ```

## Running of Program

To execute a native program, you need to use `exec` target for the
[`pio run --target`](../core/userguide/cmd_run.md#cmdoption-pio-run-t) command. Extra program arguments can be
passed using the [`pio run --program-arg`](../core/userguide/cmd_run.md#cmdoption-pio-run-a) option.

**Example**

```shell
> pio run -t exec

# extra args
> pio run -t exec --program-arg "arg1" --program-arg="--option1=value1"

# or short format
> pio run -t exec -a "arg1" -a "--option1=value1"
```

## Examples

Examples are listed from [Native development platform repository](https://github.com/platformio/platform-native/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [hello-world](https://github.com/platformio/platform-native/tree/master/examples/hello-world?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-native/releases)
of Native development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = native

; Specific version
[env:custom_stable]
platform = native@x.y.z
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-native.git
```
