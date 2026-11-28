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

<a id="projectconf-lib-extra-dirs"></a>

# `lib_extra_dirs`

#### Deprecated
Deprecated since version 6.0: The `lib_extra_dirs` option has been deprecated and will be removed
in the next major release.

If you need to use an external local library that is not part of
the project, please utilize the [Local Folder](../../../../../core/userguide/pkg/cmd_install.md#cmd-pkg-install-local-folder)
and “Symbolic Link” features.

```ini
[env:myenv]
lib_deps =
    FooLib=symlink://../../shared-libraries/FooLib
```

---

Type: `DirPath` | Multiple: `Yes`

A list with extra directories/storages where [Library Dependency Finder (LDF)](../../../../../librarymanager/ldf.md#ldf) will
look for dependencies.

#### WARNING
This is a not direct path to a library with source code. It should be a path
to storage that contains libraries grouped by folders. For example,
`D:\PlatformIO\extra\libraries` but not `D:\PlatformIO\extra\libraries\FooLibrary`.

Example:

```ini
[env:myenv]
lib_extra_dirs =
    /common/libraries
    /iot/libraries
```
