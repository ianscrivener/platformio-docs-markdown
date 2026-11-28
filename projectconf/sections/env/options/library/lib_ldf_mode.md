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

<a id="projectconf-lib-ldf-mode"></a>

# `lib_ldf_mode`

#### SEE ALSO
Please make sure to read [Library Dependency Finder (LDF)](../../../../../librarymanager/ldf.md#ldf) guide first.

Type: `String` | Multiple: `No` | Default: `chain`

This option specifies how does Library Dependency Finder should analyze
dependencies (`#include` directives). See [Dependency Finder Mode](../../../../../librarymanager/ldf.md#ldf-mode) for details
and available options.

Example:

```ini
[env:myenv]
; evaluate C/C++ Preprocessor conditional syntax
lib_ldf_mode = chain+
```
