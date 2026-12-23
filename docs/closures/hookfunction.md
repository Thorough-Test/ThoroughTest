---
summary: Replaces what a function does and returns the original.
---

# hookfunction

```luau
hookfunction(target: function, hook: function) -> function
```

Makes everything that calls `target` run `hook` instead, even code that saved a reference to it earlier. It returns a function that still runs the original code, so your hook can call it.

Any mix of Luau and C functions works (a Luau hook on a C function, or the other way around).

> **Note:** When a game script checks one of its own functions after you hook it, `debug.info` has to show the game's source, line and name, not your hook's.

## Parameters

- `target`: The function to replace.
- `hook`: The function to run instead.

## Example

### Logging calls

```luau
local OriginalFireServer
OriginalFireServer = hookfunction(Instance.new("RemoteEvent").FireServer, function(self, ...)
    print(self.Name, ...)
    return OriginalFireServer(self, ...)
end)
```

### Changing a result

```luau
local function GetPrice()
    return 344
end

local OriginalGetPrice
OriginalGetPrice = hookfunction(GetPrice, function()
    return OriginalGetPrice() / 2
end)

print(GetPrice()) -- 172
```

### Stacking hooks

You can hook the same function more than once. Each hook's original is whatever was there before it, so the second hook calls the first one, and the first one calls the real function.

```luau
local function Greet()
    return "hello"
end

local FirstOriginal, SecondOriginal
FirstOriginal = hookfunction(Greet, function()
    return "1 " .. FirstOriginal()
end)
SecondOriginal = hookfunction(Greet, function()
    return "2 " .. SecondOriginal()
end)

print(Greet()) -- 2 1 hello
```

### What a game script sees

A game can look for hooks by calling a function with a bad argument, then comparing the error, `debug.info` and the call stack with what the unhooked function gives. All three have to stay the same after you hook it.

When a C function errors, Luau starts the message with the script and line that called it:

```
Players.Player1.PlayerScripts.Check:4: invalid argument #1 to 'nfcnormalize' (string expected, got nil)
```

A hooked function has to keep that part, with the same script and line. If it's missing (or points at your hook), the game can tell it's hooked.

You can check this from the executor too, as long as a Luau function makes the call. `pcall(Target, nil)` has no calling line, so it won't show a difference:

```luau
local Target = clonefunction(utf8.nfcnormalize)
local function Call()
    return Target(nil)
end
print(pcall(Call))

local Original
Original = hookfunction(Target, function(...)
    return Original(...)
end)
print(pcall(Call))
restorefunction(Target)
```

Both lines should print the same error, line number included. If your executor's chunks don't have line info, test it from a game script instead. Put this LocalScript in a place you own:

```luau
local Inspector = Instance.new("BindableFunction")
Inspector.Name = "Inspector"
Inspector.OnInvoke = function(Target)
    local _, Problem = pcall(function()
        return Target(nil)
    end)
    return tostring(Problem), debug.info(Target, "sn")
end
Inspector.Parent = game:GetService("ReplicatedStorage")
```

Then run this from the executor:

```luau
local Inspector = game:GetService("ReplicatedStorage"):WaitForChild("Inspector")
local Target = clonefunction(utf8.nfcnormalize)
print(Inspector:Invoke(Target))

local Original
Original = hookfunction(Target, function(...)
    return Original(...)
end)
print(Inspector:Invoke(Target))
restorefunction(Target)
```

Both lines have to match, and that includes hooks made with `newcclosure`.

Games can check their own functions too. After you hook one, a new closure of the same function still has to run the game's code, and `debug.info` on the hooked one has to show the game's source, line and name. They can also time their own calls, so a hook that only calls the original shouldn't make them much slower.

A `pcall` inside your hook should catch errors like it does anywhere else. If it doesn't, the error goes to the game script that called the hooked function.

## Must

- Work on every mix of Luau, `newcclosure` and C functions, as the target and as the hook.
- Keep the target's closure type. A hooked C function still shows `[C]` in `debug.info`.
- Hook the function itself, so existing references are hooked too.
- Hook only the closure it's given. Other closures of the same function, existing or new, keep running their own code.
- Return a function that still runs the original code, and only that code.
- Let a hook with more upvalues than the target run.
- Pass errors from the hook to the caller unchanged, including error objects.
- Let a hook yield, and let it yield through the original.
- Pass every argument through a hook, trailing nils included.
- Allow stacked hooks, with each returned function calling exactly one layer down.
- Keep the error messages of the original and the hooked function, for Roblox methods too.
- Hook functions inside running game scripts.
- Run the hook when the engine calls the target, like a game script's signal handler firing, with the same arguments.
- Run a hook on `__namecall` for every method call, including methods that don't exist, like `game:_()`.
- Look the same to a game script as the unhooked function: the same `debug.info`, the same error including the calling line at its start, raised by the hooked function itself, and no Luau code from the hook in the game script's stack.
- Add no extra frames to a game script's stack, even C ones.
- Keep the hook's Luau code out of the stack of game code it calls, like the `__tostring` of an argument a game script passed in.
- Keep `__index`, `__namecall` and `__newindex` the same to a game script when they're hooked with `hookfunction`, including when they're already hooked with `hookmetamethod`. After an error like `game:_()` or `game._`, the function that raised it has to be the same one, with the same `debug.info`, and give the same error when called with no arguments.
- Keep `__namecall` the same from the moment it's hooked until it's put back.
- Keep a hooked Luau function's source, line, name, parameter count and vararg in `debug.info`, so a game script checking its own function doesn't see the hook's.
- Change what the server receives when `FireServer` is hooked, without the original call also going through.

## Should

- Return a function of the same closure type as the target.
- Let a `pcall` inside a hook on a C function catch errors, also when the hooked function is called as `pcall(f)`.
- Return an original that doesn't add its own line number to error messages.
- Keep calls fast. A hook that only calls the original shouldn't make a game script's calls 6 times slower or more.
- Error when the hook is missing or either argument isn't a function.
