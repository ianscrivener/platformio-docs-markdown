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

<a id="projectconf-pio-default-envs"></a>

# `default_envs`

Type: `String` | Multiple: `Yes`

The [pio run](../../../../../core/userguide/cmd_run.md#cmd-run) command processes all environments `[env:***]` by default
if the [`pio run --environment`](../../../../../core/userguide/cmd_run.md#cmdoption-pio-run-e) option is not specified.
[default_envs](#projectconf-pio-default-envs) allows one to define which environments that
should be processed by default.

Also, [Debugging](../../../../../plus/debugging.md#piodebug) checks this option when looking for debug environment.

This option can also be configured by the global environment variable
[`PLATFORMIO_DEFAULT_ENVS`](../../../../../envvars.md#envvar-PLATFORMIO_DEFAULT_ENVS).

Example:

```ini
[platformio]
default_envs = uno, nodemcu

[env:uno]
platform = atmelavr
framework = arduino
board = uno

[env:nodemcu]
platform = espressif8266
framework = arduino
board = nodemcu

[env:teensy31]
platform = teensy
framework = arduino
board = teensy31

[env:lpmsp430g2553]
platform = timsp430
framework = arduino
board = lpmsp430g2553
build_flags = -D LED_BUILTIN=RED_LED
```
