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

<a id="cmd-team-update"></a>

# pio team update

> ##### Contents
> 
> * [pio team update](#pio-team-update)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)
>   * [Examples](#examples)
>   * [See Also](#see-also)

## Usage

```bash
pio team update [OPTIONS] ORGNAME:TEAMNAME
```

## Description

Rename a team or update the existing details.

### Options

### --name

A new team name. Team name must only contain alphanumeric characters, single hyphens,
underscores, spaces. It can not begin or end with a hyphen or a underscore and must
not be longer than 20 characters.

### --description

A team description.

## Examples

```bash
> pio team update platformio:dev --description "Developers team"
The team "dev" has been successfully updated.
```

## See Also

* [pio team list](cmd_list.md#cmd-team-list)
* [pio team remove](cmd_remove.md#cmd-team-remove)
