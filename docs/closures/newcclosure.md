---
summary: Wraps a Luau function so it acts like a C function.
---

# newcclosure

```luau
newcclosure(target: function, debugName: string?) -> function
```

Wraps a Luau function in a C closure. Game scripts shouldn't be able to tell it from a real C function (even while it yields or is canceled), so it has to show `[C]` and 0 parameters in `debug.info`, and your Luau function can't show up in their stack.

Executor debug functions can still show the wrapped function as the wrapper's upvalue. That's fine, since game scripts can't read upvalues.

## Parameters

- `target`: The function to wrap.
- `debugName`: Optional. The name shown by `debug.info`.

## Example

```luau
local function Secret()
    return "ok"
end

local Wrapped = newcclosure(Secret)

print(iscclosure(Wrapped)) -- true
print(debug.info(Wrapped, "s")) -- [C]
print(Wrapped()) -- ok
```

### What a game script sees

A game script can run `debug.info` on the wrapper, and it has to get the same as for a real C function: source `[C]`, line `-1`, 0 parameters and a vararg. If the wrapper calls something that errors, the game's error handler can also go through the call stack, and your Luau function can't be in it. Same for game code your function calls, like the `__tostring` of a value a game script passed in.

## Must

- Return a new function that counts as a C closure and shows `[C]` in `debug.info`, for game scripts too.
- Show 0 parameters and a vararg in a game script's `debug.info`, like a real C function.
- Keep the wrapped Luau function out of a game script's stack, including the stack of game code it calls, like a `__tostring` metamethod.
- Keep every argument and return value, nils included.
- Run on the caller's thread.
- Let the function yield, and pass values through `coroutine.yield`.
- Keep error messages and error objects the same, including errors after a yield.
- Stop when `task.cancel` cancels a thread yielding inside it.
- Work as a metamethod and as a signal handler.
- Work when wrapped again, and inside 150 nested `coroutine.wrap` calls.

## Should

- Let a `pcall` inside the function catch errors, the same as in a normal call.
- Keep line numbers out of error messages, since real C functions don't have them.
- Wrap C functions too.
- Show the debug name in `debug.info`.
- Error when given something that isn't a function.
