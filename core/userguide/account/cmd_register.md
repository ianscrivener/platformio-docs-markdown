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

<a id="cmd-account-register"></a>

# pio account register

> ##### Contents
> 
> * [pio account register](#pio-account-register)
>   * [Usage](#usage)
>   * [Description](#description)
>     * [Options](#options)

## Usage

```bash
pio account register [OPTIONS]
```

## Description

Create a new [PlatformIO Account](../../../plus/pio-account.md#pioaccount).

### Options

You can omit these options and enter them later in Register Wizard.

### --username, -u

A username. You can use it later for [pio account login](cmd_login.md#cmd-account-login),
[pio account update](cmd_update.md#cmd-account-update), and [pio account forgot](cmd_forgot.md#cmd-account-forgot) commands.

The username must contain at least 4 characters including single hyphens, and cannot
begin or end with a hyphen.

### --email, -e

An email. Please enter existing email, you will receive a confirmation letter.

### --password, -p

A password. You will need it for [pio account login](cmd_login.md#cmd-account-login),
[pio account password](cmd_password.md#cmd-account-password), [pio account token](cmd_token.md#cmd-account-token), and [pio account update](cmd_update.md#cmd-account-update)
commands.

### --firstname

A first name.

### --lastname

A last name.
