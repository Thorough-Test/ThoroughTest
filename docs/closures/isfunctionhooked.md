---
summary: Checks whether a function is hooked with hookfunction.
---

# isfunctionhooked

```luau
isfunctionhooked(target: function) -> boolean
```

Returns `true` when `target` is hooked with [hookfunction](hookfunction.md) and hasn't been restored. Use it to avoid hooking the same function twice, or to see whether another script already hooked it.

## Parameters

- `target`: The function to check.

## Example

```luau
local function GetCoins()
    return 500
end

print(isfunctionhooked(GetCoins)) -- false

local Original = hookfunction(GetCoins, function()
    return 2500
end)
print(isfunctionhooked(GetCoins)) -- true
print(isfunctionhooked(Original)) -- false

restorefunction(GetCoins)
print(isfunctionhooked(GetCoins)) -- false
```

## Must

- Return `true` for a hooked Luau function, C function or `newcclosure`.
- Return `false` once the function is restored with [restorefunction](restorefunction.md).
- Return `false` for functions that aren't hooked, including `print` and the original that `hookfunction` returns.
- Never return `true` for something that isn't a function.

## Should

- Error when `target` isn't a function.
