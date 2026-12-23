---
summary: Gets a script's compiled bytecode.
---

# getscriptbytecode

```luau
getscriptbytecode(script: LuaSourceContainer) -> string
```

Returns the Luau bytecode your client received for a script. It's what decompilers use, and you can search it for strings without decompiling anything.

## Parameters

- `script`: The script.

## Example

```luau
local Bytecode = getscriptbytecode(game.Players.LocalPlayer.Character.Animate)

print(#Bytecode)
```

## Must

- Return the script's real bytecode, with its strings in it.
- Work on LocalScripts, ModuleScripts and Scripts with `RunContext` set to `Client`.
- Return the same bytes every time.
- Never return a value for a script with no bytecode.
- Never return a value for an Instance that isn't a script.

## Should

- Error when given something that isn't an Instance.
