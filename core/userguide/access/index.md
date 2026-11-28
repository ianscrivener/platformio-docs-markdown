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

<a id="cmd-access"></a>

# pio access

Set access level on published resources (packages) in the registry.

You must have privileges to set the access of a resource:

* You are an owner of published resources
* You are a member of the team that owns a resource
* You have been given “maintainer” privileges for a package, either as a member of a team or directly as an owner.

Management of teams and team memberships is done with the [pio team](../team/index.md#cmd-team) command.

To print all available commands and options use:

```bash
pio access --help
pio access COMMAND --help
```

* [pio access grant](cmd_grant.md)
  * [Usage](cmd_grant.md#usage)
  * [Description](cmd_grant.md#description)
  * [Examples](cmd_grant.md#examples)
  * [See Also](cmd_grant.md#see-also)
* [pio access list](cmd_list.md)
  * [Usage](cmd_list.md#usage)
  * [Description](cmd_list.md#description)
  * [Examples](cmd_list.md#examples)
* [pio access private](cmd_private.md)
  * [Usage](cmd_private.md#usage)
  * [Description](cmd_private.md#description)
  * [Examples](cmd_private.md#examples)
  * [See Also](cmd_private.md#see-also)
* [pio access public](cmd_public.md)
  * [Usage](cmd_public.md#usage)
  * [Description](cmd_public.md#description)
  * [Examples](cmd_public.md#examples)
  * [See Also](cmd_public.md#see-also)
* [pio access revoke](cmd_revoke.md)
  * [Usage](cmd_revoke.md#usage)
  * [Description](cmd_revoke.md#description)
  * [Examples](cmd_revoke.md#examples)
  * [See Also](cmd_revoke.md#see-also)
