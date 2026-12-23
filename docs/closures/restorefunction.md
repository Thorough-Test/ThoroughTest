---
summary: Removes every hook from a function.
---

# restorefunction

```luau
restorefunction(target: function) -> ()
```

Puts a hooked function back the way it was, no matter how many hooks are on it. Its upvalues keep their values, your other hooks stay, and you can hook it again later. A restored game script function is still the game's, so [isexecutorclosure](isexecutorclosure.md) returns `false` for it.

## Parameters

- `target`: The hooked function.

## Example

```luau
local function Greet()
    return "hello"
end

hookfunction(Greet, function()
    return "hooked"
end)
print(Greet()) -- hooked

restorefunction(Greet)
print(Greet()) -- hello
```

## Must

- Remove every hook on the function at once.
- Work on C closures.
- Keep the function's upvalues.
- Only affect the function it was given.
- Allow hooking and restoring the same function again.
- Leave nothing behind. A restored game script function still returns `false` from `isexecutorclosure`.

## Should

- Error when given something that isn't a function.
