---
summary: Turns a script back into readable Luau.
---

# decompile

```luau
decompile(script: LuaSourceContainer) -> string
```

Turns a script's bytecode back into source code. It won't look exactly like the original, since comments and local names aren't in the bytecode, but it should do the same thing.

The output has to run and behave like the original. Code that only looks right isn't enough.

## Parameters

- `script`: The script to decompile.

## Example

```luau
local Module = game.ReplicatedStorage.Config

writefile("Config.lua", decompile(Module))
```

## Must

- Return code for ModuleScripts, LocalScripts and Scripts with `RunContext` set to `Client`.
- Keep strings, numbers and method names in the output.
- Give different output for different scripts.
- Produce a module that compiles, runs and returns its table.
- Keep the module's behavior: math, loops, `break`, conditions, `nil` and `false` handling, closures, varargs, methods and tables.

## Should

- Produce output that compiles for LocalScripts as well as modules.
- Error when given something that isn't an Instance.
