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

<a id="platform-linux-i686"></a>

# Linux i686

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/linux_i686](https://registry.platformio.org/platforms/platformio/linux_i686)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/linux_i686`

Linux i686 (32-bit) is a Unix-like and mostly POSIX-compliant computer operating system (OS) assembled under the model of free and open-source software development and distribution. Using host OS (Mac OS X or Linux 32-bit) you can build native application for Linux i686 platform.

For more detailed information please visit [vendor site](https://registry.platformio.org/platforms/platformio/linux_i686?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)

## Examples

Examples are listed from [Linux i686 development platform repository](https://github.com/platformio/platform-linux_i686/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [hello-world](https://github.com/platformio/platform-linux_i686/tree/master/examples/hello-world?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-linux_i686/releases)
of Linux i686 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = linux_i686

; Specific version
[env:custom_stable]
platform = linux_i686@x.y.z
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-linux_i686.git
```

## Packages

| Name                                                                                          | Description                           |
|-----------------------------------------------------------------------------------------------|---------------------------------------|
| [toolchain-gcclinux32](https://registry.platformio.org/tools/platformio/toolchain-gcclinux32) | GCC Toolchain for Linux i686 machines |
