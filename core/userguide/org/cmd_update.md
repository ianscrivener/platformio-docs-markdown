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

<a id="cmd-org-update"></a>

# pio org update

> ##### Contents
> 
> * [pio org update](#pio-org-update)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)
>   * [Examples](#examples)
>   * [See Also](#see-also)

## Usage

```bash
pio org update [OPTIONS] ORGNAME
```

## Description

Rename the organization or update the existing details.

### Options

### --orgname

New organization “orgname”. Must contain only alphanumeric characters or single
hyphens, cannot begin or end with a hyphen, and must not be longer than 38 characters.

### --email

An organization e-mail.

### --displayname

An organization name (company name).

## Examples

```bash
> pio org update platformio --email contact@platformio.org --displayname PlatformIO
The organization "platformio" has been successfully updated.
```

## See Also

* [pio org list](cmd_list.md#cmd-org-list)
* [pio org remove](cmd_remove.md#cmd-org-remove)
