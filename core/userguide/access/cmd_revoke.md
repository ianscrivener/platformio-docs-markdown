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

<a id="cmd-access-revoke"></a>

# pio access revoke

> ##### Contents
> 
> * [pio access revoke](#pio-access-revoke)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)
>   * [Examples](#examples)
>   * [See Also](#see-also)

## Usage

```bash
pio access revoke [OPTIONS] <ORGNAME:TEAMNAME>|<USERNAME> URN
```

## Description

Remove the ability of users and teams to have access to a resource.

You can revoke access for the team members using the next format `orgname:teamname`.

See the examples below.

### Options

### --urn-type

Resource type in [URN](https://en.wikipedia.org/wiki/Uniform_Resource_Name) form.
Default is set to `prn:reg:pkg` which means to grant an access to the package in
the registry.

## Examples

1. Revoke access from a resource for the “bob” user:

```bash
> pio access revoke bob prn:reg:pkg:8036:platform
Access for resource "prn:reg:pkg:8036:platform" has been revoked for "bob"
```

1. Add the ability of PlatformIO’s “developer” team to have “admin” access to a resource.

```bash
> pio access revoke platformio:developers prn:reg:pkg:8036:platform
Access for resource "prn:reg:pkg:8036:platform" has been revoked for "platformio:developers"
```

## See Also

* [pio access grant](cmd_grant.md#cmd-access-grant)
