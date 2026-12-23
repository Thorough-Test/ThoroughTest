---
summary: Sets the method name for the next __namecall.
---

# setnamecallmethod

```luau
setnamecallmethod(method: string) -> ()
```

Changes the method name of the current `__namecall`. If you call another method inside a hook, the name changes to that one, so use this to set it back before you call the original.

## Parameters

- `method`: The method name.

## Example

```luau
local OriginalNamecall
OriginalNamecall = hookmetamethod(game, "__namecall", function(self, ...)
    local Method = getnamecallmethod()
    if self == workspace and not checkcaller() then
        print(self:GetFullName())
        setnamecallmethod(Method)
    end
    return OriginalNamecall(self, ...)
end)
```

## Must

- Change what `getnamecallmethod` returns, even on a thread that hasn't made a namecall yet.
- Make `game`'s `__namecall` run the method that was set.
- Let a hook call another method and restore the name.

## Should

- Error when the name isn't a string.
