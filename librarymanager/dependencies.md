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

<a id="librarymanager-dependencies"></a>

# Dependency Management

Modern software projects rarely work in isolation. In most cases, a project
relies on reusable functionality in the form of libraries or is broken up into
individual components to compose a modularized system. Dependency management
is a technique for declaring, resolving, and using dependencies required by the
project in an automated fashion.

PlatformIO is the missing solution in the embedded system industry which has
built-in support for dependency management and lives up to the task of
fulfilling typical scenarios encountered in modern software projects.

> ##### Contents
> 
> * [Library Registry](#library-registry)
> * [Library sources](#library-sources)
> * [Dependency specifications](#dependency-specifications)
> * [Declaring dependencies](#declaring-dependencies)
> * [Declaring practices](#declaring-practices)
>   * [Good practice](#good-practice)
>   * [Bad practice](#bad-practice)
> * [Installing dependencies](#installing-dependencies)
> * [Updating dependencies](#updating-dependencies)

## Library Registry

[PlatformIO Registry](https://registry.platformio.org) contains a rich set of popular libraries with examples and
instructions on how to add them to your project. Libraries in PlatformIO
are isolated between projects and project environments. This helps you
to avoid conflicts or break existing projects when you update libraries
to the newest versions.

If you prefer using [PlatformIO Core (CLI)](../core/index.md#piocore) instead of web browsing, the
[pio pkg search](../core/userguide/pkg/cmd_search.md#cmd-pkg-search) command allows you to search for libraries matching
the search query.

## Library sources

PlatformIO supports different library sources which you can use for
declaring dependencies. The most popular are:

- Versioned libraries from [PlatformIO Registry](https://registry.platformio.org)
- VCS repositories (Git, Hg, SVN)
- Remote or local library as a TAR or ZIP archive
- Local library as a source folder.

## Dependency specifications

Please check [Package Specifications](../core/userguide/pkg/cmd_install.md#cmd-pkg-install-specifications) for the available
options.

## Declaring dependencies

[“platformio.ini” (Project Configuration File)](../projectconf/index.md#projectconf) and the [lib_deps](../projectconf/sections/env/options/library/lib_deps.md#projectconf-lib-deps) is the only place
for declaring project dependencies. There are 2 sections where dependencies
can be declared:

1. [Section [env]](../projectconf/sections/env/index.md#projectconf-section-env) - declare common dependencies for all
   environments
2. [Working [env:NAME]](../projectconf/sections/env/index.md#projectconf-section-env-named) - declare specific dependencies for
   the working environment.

Please take a look at the example below. The `dep_1` and `dep_2` dependencies
are common to the `release` and `debug` working environments, whereas
the `dep_3` is a specific only for the `debug` working environment.
The `[env:debug]` section overrides common `lib_deps` option, and the
`${env.lib_deps}` ([Interpolation of Values](../projectconf/interpolation.md#projectconf-interpolation) technique) is used to merge
the common and custom dependencies.

```ini
; Common dependencies declared in the common "[env]" section
[env]
platform = ...
board = ...
framework = ...
lib_deps =
  dep_1
  dep_2

[env:release]
build_flags = -D RELEASE=1

; Specific dependencies that extend the common dependencies
[env:debug]
lib_deps =
  ${env.lib_deps}
  dep_3
```

#### NOTE
If some libraries are not visible in [PlatformIO IDE](../integration/ide/pioide.md#pioide) and Code Completion or
Code Linting does not work properly, please perform

* **VSCode**: “Menu: View > Command Palette... > PlatformIO: Rebuild C/C++
  Project Index”

## Declaring practices

### Good practice

```ini
[env:myenv]
lib_deps =
  ; Depend on the latest 6.x stable version of ArduinoJson.
  ; The minimum required version is 6.19.4.
  ; New functionality (backward-compatible) and bug-fixed are allowed
  bblanchon/ArduinoJson @ ^6.19.4

  ; Depend on the exact 1.1.1 version
  ; No new functionality (backward-compatible) or bug fixes.
  ; Recommended for safety-critical projects
  me-no-dev/AsyncTCP @ 1.1.1

  ; Depend on the particular tag (v2.13) of a Git repository
  https://github.com/username/HelloWorld.git#v2.13
```

### Bad practice

#### WARNING
**NOT RECOMMENDED**

```ini
[env:myenv]
lib_deps =
  ; Omit library package owner (<owner>/<name>) and depend on the library by name.
  ; Lead to the conflicts when there are multiple libraries with the same name
  OneWire

  ; Depend on ANY/Latest version of the development platform
  ; allowing breaking changes
  me-no-dev/AsyncTCP

  ; Depend on the development branch of the Git repository,
  ; allow breaking changes, and untested commits
  https://github.com/username/HelloWorld.git
```

## Installing dependencies

PlatformIO automatically resolves and installs project dependencies when you
build, debug, or test a project. If you want to install project dependencies
manually, please use [PlatformIO Core (CLI)](../core/index.md#piocore) and the [pio pkg install](../core/userguide/pkg/cmd_install.md#cmd-pkg-install) command.

## Updating dependencies

PlatformIO does not update project dependencies automatically. You need to use
[PlatformIO Core (CLI)](../core/index.md#piocore) and the [pio pkg update](../core/userguide/pkg/cmd_update.md#cmd-pkg-update) command to update all project
dependencies or for the specified environment. It is also possible to update
the specified dependency.

We recommend using the [pio pkg outdated](../core/userguide/pkg/cmd_outdated.md#cmd-pkg-outdated) command, checking available updates,
and avoiding versions that introduce breaking changes.
