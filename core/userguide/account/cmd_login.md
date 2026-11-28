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

<a id="cmd-account-login"></a>

# pio account login

> ##### Contents
> 
> * [pio account login](#pio-account-login)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)

## Usage

```bash
pio account login [OPTIONS]
```

## Description

Log in to [PlatformIO Account](../../../plus/pio-account.md#pioaccount). If you are not able to provide authentication
credentials manually you can use [`PLATFORMIO_AUTH_TOKEN`](../../../envvars.md#envvar-PLATFORMIO_AUTH_TOKEN). This is
very useful for [Continuous Integration](../../../integration/ci/index.md#ci) systems and [Remote Development](../../../plus/pio-remote.md#pioremote) operations.

### Options

### --username, -u

Username or email. You can omit this option and enter username or email in Login Wizard
later.

### --password, -p

You can omit this option and enter securely password in Login Wizard later.
