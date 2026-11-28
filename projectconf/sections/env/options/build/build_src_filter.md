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

<a id="projectconf-build-src-filter"></a>

# `build_src_filter`

Type: `String (Templates)` | Multiple: `Yes`

This option allows one to specify which source files should be
included or excluded from [src_dir](../../../platformio/options/directory/src_dir.md#projectconf-pio-src-dir) for a build process.
Filter supports two templates:

* `+<PATH>` include template
* `-<PATH>` exclude template

`PATH` is relative to [src_dir](../../../platformio/options/directory/src_dir.md#projectconf-pio-src-dir). All patterns will
be applied in their order of definition.
[GLOB Patterns](http://en.wikipedia.org/wiki/Glob_(programming)) are allowed.

By default, `build_src_filter` is predefined to `+<*> -<.git/> -<.svn/>`,
meaning “include ALL files, then exclude the `.git` and `.svn` repository folders.

This option can also be set by the global environment variable
[`PLATFORMIO_BUILD_SRC_FILTER`](../../../../../envvars.md#envvar-PLATFORMIO_BUILD_SRC_FILTER).

**Example**

Include all `.c` and `.cpp` files recursively (`**` means ANY path)
to the build process but exclude assembly files `.S` and `.asm`:

```ini
[env:myenv]
build_src_filter =
  +<**/*.c>
  +<**/*.cpp>
  -<**/*.S>
  -<**/*.asm>
```
