---
summary: Makes a copy of a function that hooks on the original don't affect.
---

# clonefunction

```luau
clonefunction(target: function) -> function
```

Returns a new function that runs the same code and shares the same upvalues. Hooking the original doesn't affect the copy, so clone a function first if you still need a working one after you (or another script) hook it.

## Parameters

- `target`: The function to copy. Can be a Luau or a C function.

## Example

```luau
local function GetName()
    return "real"
end

local SafeGetName = clonefunction(GetName)

hookfunction(GetName, function()
    return "hooked"
end)

print(GetName()) -- hooked
print(SafeGetName()) -- real
```

### What a game script sees

A clone of a C function has to look the same as the original. `debug.info` returns the same thing for both, and calling them with a bad argument raises the same error.

## Must

- Return a new function, not the one it was given.
- Keep the same environment, and share upvalues with the original.
- Keep the same constants and `debug.info` details.
- Run the same as the original, including yielding.
- Return a new C closure for a C function, which looks the same as the original in a game script's `debug.info` and errors the same way.
- Work on Roblox methods and on other clones.
- Keep the clone separate: `setfenv` on the clone doesn't change the original, and hooking the original doesn't change the clone.

## Should

- Error when given something that isn't a function.
