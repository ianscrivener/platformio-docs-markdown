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

<a id="cmd-pkg-publish"></a>

# pio pkg publish

> ##### Contents
> 
> * [pio pkg publish](#pio-pkg-publish)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [See Also](#see-also)

## Usage

```bash
pio pkg publish [<source directory, tar.gz or zip>] [OPTIONS]
```

## Description

Publish a package to the [PlatformIO Registry](https://registry.platformio.org/) so that it can be installed by name.
All files in the package directory are included if `export` field is not declared
in a package manifest (for example, see [export](../../../manifests/library-json/fields/export/index.md#manifest-library-json-export)).
The [next items](https://github.com/platformio/platformio-core/blob/develop/platformio/package/pack.py) are
automatically excluded.

Please check which files will be included in the final package using the
[pio pkg pack](cmd_pack.md#cmd-pkg-pack) command.

Once a package is published with a given name and version, that specific name and
version combination can never be used again, even if it is removed with the
[pio pkg unpublish](cmd_unpublish.md#cmd-pkg-unpublish) command.

If no arguments are supplied, then PlatformIO packs the current package folder.

To list published packages, please use the [pio access list](../access/cmd_list.md#cmd-access-list) command.

## Options

### --owner

[PlatformIO Account](../../../plus/pio-account.md#pioaccount) username (can be organization username). The default is set to a
username of the authorized [PlatformIO Account](../../../plus/pio-account.md#pioaccount).

### --type

Set a custom package type. See supported [Package Types](cmd_install.md#cmd-pkg-install-types).

### --released-at

Custom release date and time in the next format (UTC): 2014-06-13 17:08:52

The permission to set custom release dates and times is only available in the [Enterprises](https://registry.platformio.org/pricing) plan.

### --private

Restrict access to a package (will not be available publicly). The default is to publish
a package publicly.

Please check [PlatformIO Registry Plans](https://registry.platformio.org/pricing) where private packages are allowed.

### --no-notify

Do not notify by email when a package is processed. The default behavior is to notify.

### --no-interactive

Do not show an interactive prompt.

## See Also

* [library.json](../../../manifests/library-json/index.md#library-json)
* [pio pkg pack](cmd_pack.md#cmd-pkg-pack)
* [pio access list](../access/cmd_list.md#cmd-access-list)
* [pio pkg unpublish](cmd_unpublish.md#cmd-pkg-unpublish)
