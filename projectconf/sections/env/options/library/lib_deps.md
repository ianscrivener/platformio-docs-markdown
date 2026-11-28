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

<a id="projectconf-lib-deps"></a>

# `lib_deps`

Type: `Package Specification` | Multiple: `Yes`

#### SEE ALSO
Please make sure to read [Dependency Management](../../../../../librarymanager/dependencies.md#librarymanager-dependencies) guide first.

Specify project dependencies using [Package Specifications](../../../../../core/userguide/pkg/cmd_install.md#cmd-pkg-install-specifications)
that should be installed automatically to the
[libdeps_dir](../../../platformio/options/directory/libdeps_dir.md#projectconf-pio-libdeps-dir) before environment processing.

If you have multiple build environments that depend on the same libraries,
you can use [Section [env]](../../index.md#projectconf-section-env) or [Interpolation of Values](../../../../interpolation.md#projectconf-interpolation)
to use the common configuration.

Check the [PlatformIO Registry](https://registry.platformio.org)
for the available libraries and the installation instructions.

**Example**

```ini
[env:myenv]
lib_deps =
  ; name-based (built-in library in framework)
  SPI

  ; owner-based declaration
  knolleary/PubSubClient

  ; SemVer specification
  bblanchon/ArduinoJson @ ~5.6,!=5.4

  ; external Git resource
  https://github.com/gioblu/PJON.git#v2.0

  ; custom name
  IRremoteESP8266=https://github.com/markszabo/IRremoteESP8266/archive/master.zip
```
