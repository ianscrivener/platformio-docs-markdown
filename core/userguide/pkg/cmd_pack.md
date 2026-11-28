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

<a id="cmd-pkg-pack"></a>

# pio pkg pack

> ##### Contents
> 
> * [pio pkg pack](#pio-pkg-pack)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [Files included in package](#files-included-in-package)
>   * [See Also](#see-also)

## Usage

```bash
pio pkg pack [<source directory, tar.gz or zip>] [OPTIONS]
```

## Description

Create a tarball from a package (library, [Development Platforms](../../../platforms/index.md#platforms), or tool). If no arguments
are supplied, then platformio packs the current package folder.

A source of a package must contain a manifest (should be located in a root of a package)
depending on a package type:

* **Library:**
  A [library.json](../../../manifests/library-json/index.md#library-json) is a manifest file of a library package.
* **Platform:**
  A `platform.json` is a manifest file of a development platform package. See [Manifest File platform.json](../../../platforms/creating_platform.md#platform-creating-manifest-file).
* **Tool:**
  A `package.json` is a manifest file of a tool package. It is intended for toolchains,
  flashers, debugging servers, simulators, and other tools.

See a [manifest validation scheme](https://github.com/platformio/platformio-core/blob/develop/platformio/package/manifest/schema.py).

## Options

### -o, --output

Specify a destination path (folder or a full path to file) where to store a tarball.
The default is to create a tarball in the current working directory.

## Files included in package

All files are included by default, with the following exceptions:

* Certain files that are relevant to package installation and distribution are always
  included. For example, `library.json`, `README.md`, `LICENSE`, etc.
* If the [export](../../../manifests/library-json/fields/export/index.md#manifest-library-json-export) field is not declared in the manifest, the [next default filters](https://github.com/platformio/platformio-core/blob/develop/platformio/package/pack.py#L35) will be applied
* If the [export](../../../manifests/library-json/fields/export/index.md#manifest-library-json-export) field is not declared in the manifest and there is a
  `.gitignore` file, then ignored files in that and all child directories will be
  excluded from the package.

## See Also

* [library.json](../../../manifests/library-json/index.md#library-json)
* [pio pkg publish](cmd_publish.md#cmd-pkg-publish)
