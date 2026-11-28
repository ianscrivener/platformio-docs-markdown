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

<a id="manifest-library-json-schema"></a>

# `$schema`

*Optional* | Type: `String`

A [JSON Schema](https://json-schema.org/) to annotate and validate the `library.json` manifest.
The [PlatformIO IDE for VSCode](../../../integration/ide/vscode.md#ide-vscode) has built-in support for JSON Schema validation.

You can also validate the `library.json` manifest file using the [pio pkg pack](../../../core/userguide/pkg/cmd_pack.md#cmd-pkg-pack) command.

The `library.json` Schema URL:

```shell
https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/schema/library.json
```

**Example**

```javascript
{
  "$schema": "https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/schema/library.json",
  "name": "Foo",
  "version": "1.0.0"
}
```
