---
summary: Gets the method name of the current __namecall.
---

# getnamecallmethod

```luau
getnamecallmethod() -> string?
```

A `__namecall` hook runs for every method call, and this tells you which method it was (like `"Kick"`). Outside of a `__namecall`, it returns `nil`.

## Example

```luau
local OriginalNamecall
OriginalNamecall = hookmetamethod(game, "__namecall", function(self, ...)
    if getnamecallmethod() == "Kick" and self == game.Players.LocalPlayer then
        return
    end
    return OriginalNamecall(self, ...)
end)
```

## Must

- Return the right name inside `__namecall`, for proxies and for `game`.
- Return `nil` outside of a `__namecall`.
