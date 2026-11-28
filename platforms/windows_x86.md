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

<a id="platform-windows-x86"></a>

# Windows x86

* **Registry:**
  [https://registry.platformio.org/platforms/platformio/windows_x86](https://registry.platformio.org/platforms/platformio/windows_x86)
* **Configuration:**
  [platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) = `platformio/windows_x86`

Windows x86 (32-bit) is a metafamily of graphical operating systems developed and marketed by Microsoft. Using host OS (Windows, Linux 32/64 or Mac OS X) you can build native application for Windows x86 platform.

For more detailed information please visit [vendor site](https://registry.platformio.org/platforms/platformio/windows_x86?utm_source=platformio.org&utm_medium=docs).

> ##### Contents
> 
> * [Examples](#examples)
> * [Stable and upstream versions](#stable-and-upstream-versions)
> * [Packages](#packages)

## Examples

Examples are listed from [Windows x86 development platform repository](https://github.com/platformio/platform-windows_x86/tree/master/examples?utm_source=platformio.org&utm_medium=docs):

* [hello-world](https://github.com/platformio/platform-windows_x86/tree/master/examples/hello-world?utm_source=platformio.org&utm_medium=docs)

## Stable and upstream versions

You can switch between [stable releases](https://github.com/platformio/platform-windows_x86/releases)
of Windows x86 development platform and the latest upstream version using
[platform](../projectconf/sections/env/options/platform/platform.md#projectconf-env-platform) option in [“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) as described below.

### Stable

```ini
; Latest stable version, NOT recommended
; Pin the version as shown below
[env:latest_stable]
platform = windows_x86

; Specific version
[env:custom_stable]
platform = windows_x86@x.y.z
```

### Upstream

```ini
[env:upstream_develop]
platform = https://github.com/platformio/platform-windows_x86.git
```

## Packages

| Name                                                                                          | Description                        |
|-----------------------------------------------------------------------------------------------|------------------------------------|
| [toolchain-gccmingw32](https://registry.platformio.org/tools/platformio/toolchain-gccmingw32) | MinGW - Minimalist GNU for Windows |
