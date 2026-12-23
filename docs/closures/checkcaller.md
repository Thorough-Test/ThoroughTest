---
summary: Tells you whether the code that's running came from the executor.
---

# checkcaller

```luau
checkcaller() -> boolean
```

Returns `true` when the current thread belongs to the executor, and `false` when it belongs to the game.

Mostly used inside hooks, so you can change what game scripts get without breaking your own calls.

## Example

```luau
local OriginalIndex
OriginalIndex = hookmetamethod(game, "__index", function(self, Key)
    if Key == "WalkSpeed" and not checkcaller() then
        return 16 -- only game scripts receive this
    end
    return OriginalIndex(self, Key)
end)
```

## Must

- Return `true` on the executor's own thread.
- Return `true` inside `task.spawn`, `task.delay`, `task.defer` and the executor's own signal connections.
- Return `true` in a metamethod hook when the executor made the call.
- Return `false` in a metamethod hook when a game script made the call.
- Return `false` in a hook on a game script's signal handler when the signal fires it.
