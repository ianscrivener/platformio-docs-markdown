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

<a id="cmd-team-create"></a>

# pio team create

> ##### Contents
> 
> * [pio team create](#pio-team-create)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)
>   * [Examples](#examples)
>   * [See Also](#see-also)

## Usage

```bash
pio team create [OPTIONS] ORGNAME:TEAMNAME
```

## Description

Create a new team.

### Options

### --description

A team description.

## Examples

```bash
> pio team create platformio:dev --description "Developers team"
The team "dev" has been successfully created.
```

## See Also

* [pio team list](cmd_list.md#cmd-team-list)
* [pio team remove](cmd_remove.md#cmd-team-remove)
