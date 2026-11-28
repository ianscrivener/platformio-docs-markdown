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

<a id="library-json"></a>

# library.json

`library.json` is a manifest file of a library package. It allows developers
to keep a project in its own structure and define:

* compatible frameworks and platforms
* external dependencies
* advanced build settings.

Information in `library.json` should be represented in [JSON-style](http://en.wikipedia.org/wiki/JSON)
via [associative array](http://en.wikipedia.org/wiki/Associative_array)
(name/value pairs). The order doesn’t matter. The allowable fields
(names from pairs) are described below.

You can validate `library.json` manifest file using the [pio pkg pack](../../core/userguide/pkg/cmd_pack.md#cmd-pkg-pack) command
or [$schema](fields/schema.md#manifest-library-json-schema).

* [`$schema`](fields/schema.md)
* [`name`](fields/name.md)
* [`version`](fields/version.md)
* [`description`](fields/description.md)
* [`keywords`](fields/keywords.md)
* [`homepage`](fields/homepage.md)
* [`repository`](fields/repository.md)
* [`authors`](fields/authors.md)
* [`license`](fields/license.md)
* [`frameworks`](fields/frameworks.md)
* [`platforms`](fields/platforms.md)
* [`headers`](fields/headers.md)
* [`examples`](fields/examples.md)
* [`dependencies`](fields/dependencies.md)
* [`export`](fields/export/index.md)
  * [`include`](fields/export/include.md)
  * [`exclude`](fields/export/exclude.md)
* [`scripts`](fields/scripts.md)
* [`build`](fields/build/index.md)
  * [`flags`](fields/build/flags.md)
  * [`unflags`](fields/build/unflags.md)
  * [`includeDir`](fields/build/includedir.md)
  * [`srcDir`](fields/build/srcdir.md)
  * [`srcFilter`](fields/build/srcfilter.md)
  * [`extraScript`](fields/build/extrascript.md)
  * [`libArchive`](fields/build/libarchive.md)
  * [`libLDFMode`](fields/build/libldfmode.md)
  * [`libCompatMode`](fields/build/libcompatmode.md)
  * [`builder`](fields/build/builder.md)
