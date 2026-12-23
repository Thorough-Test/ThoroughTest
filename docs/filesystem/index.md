---
summary: Read and write files in the executor's workspace.
---

# Filesystem

Executors have a folder called the workspace where your scripts can save and read files, and every path is relative to it. Scripts can't [get out of it](sandbox.md) or create [files Windows would run](blocked-extensions.md).

For example, to keep settings between runs:

```luau
local Path = "settings.json"
local HttpService = game:GetService("HttpService")

local Settings = isfile(Path) and HttpService:JSONDecode(readfile(Path)) or { Volume = 1 }

Settings.Volume = 0.5
writefile(Path, HttpService:JSONEncode(Settings))
```
