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

<a id="cmd-account-token"></a>

# pio account token

> ##### Contents
> 
> * [pio account token](#pio-account-token)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)

## Usage

```bash
pio account token
```

## Description

Get or regenerate Personal Authentication Token. It is very useful for [Continuous Integration](../../../integration/ci/index.md#ci)
systems, [Remote Development](../../../plus/pio-remote.md#pioremote) operations where you are not able to authorize manually.

PlatformIO handles Personal Authentication Token from environment variable
[`PLATFORMIO_AUTH_TOKEN`](../../../envvars.md#envvar-PLATFORMIO_AUTH_TOKEN).

### Options

### --regenerate

If this option is specified a new authentication token will be generated.

### --json-output

Return the output in [JSON](http://en.wikipedia.org/wiki/JSON) format
