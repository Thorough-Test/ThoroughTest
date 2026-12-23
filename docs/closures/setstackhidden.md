---
summary: Hides a function from the call stack.
---

# setstackhidden

```luau
setstackhidden(target: function, hidden: boolean) -> ()
```

Hides `target` from the call stack while it runs, so `debug.info`, `getfenv`, `debug.traceback` and error locations skip over it. Use it on hooks that run game code. For example, a remote spy that turns arguments into text runs the game's `__tostring`, and that can go through the call stack and find your hook.

## Parameters

- `target`: The function to hide or show.
- `hidden`: `true` to hide it, `false` to show it again.

## Example

```luau
local function Inner()
    return debug.info(2, "f")
end

local function Hook()
    local Caller = Inner()
    return Caller
end

print(Hook() == Hook) -- true
setstackhidden(Hook, true)
print(Hook() == Hook) -- false
```

### What a game script sees

A game script can go through the stack with `debug.info` from any of its own functions that a hidden function calls (like a `__tostring` or `__index` metamethod), and the hidden function can't be there. Same when a game script calls the hidden function itself and checks the stack in its error handler.

## Must

- Skip the hidden function in `debug.info` stack levels, for game scripts too.
- Skip it in `getfenv` stack levels.
- Leave it out of `debug.traceback`.
- Leave the location out of errors raised at the hidden function's level, so the message stays as written.
- Keep its arguments and return values.
- Show the function on the stack again when given `false`.

## Should

- Report the hidden state through `isstackhidden`, when the executor has it.
