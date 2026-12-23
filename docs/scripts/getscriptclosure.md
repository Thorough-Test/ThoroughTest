---
summary: Builds a function from a script's bytecode.
---

# getscriptclosure

```luau
getscriptclosure(script: LuaSourceContainer) -> function
```

Builds a new function from a script's bytecode. It's the script's main function, but a separate copy from the one that's running, so you can look through it with the [debug](../debug/index.md) functions without waiting for the script to do anything.

## Parameters

- `script`: The script.

## Example

```luau
local Closure = getscriptclosure(game.Players.LocalPlayer.Character.Animate)

for _, Constant in debug.getconstants(Closure) do
    print(Constant)
end
```

## Must

- Return a Luau closure with the script's constants in it.
- Work on LocalScripts and ModuleScripts.
- Set `script` in the closure's environment to the script it came from.
- Never return a value for a script with no bytecode.
- Never return a value for an Instance that isn't a script.

## Should

- Return a new closure on each call.
- Error when given something that isn't an Instance.
