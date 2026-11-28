<a id="projectconf-debug-tool"></a>

# `debug_tool`

Type: `String` | Multiple: `No`

A name of debugging tool. This option is useful when board supports more than
one debugging tool (adapter, probe) or you want to create [Custom](../../../../../plus/debug-tools/custom.md#debugging-tool-custom)
debugging configuration.

See available tools in [Tools & Debug Probes](../../../../../plus/debugging.md#debugging-tools).

**Example**

```ini
[env:debug]
platform = ...
board = ...
debug_tool = custom
```
