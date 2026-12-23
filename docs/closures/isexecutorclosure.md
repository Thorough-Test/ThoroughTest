---
summary: Checks whether a function came from the executor instead of the game.
---

# isexecutorclosure

```luau
isexecutorclosure(target: function) -> boolean
```

Returns `true` for functions made by the executor or by your scripts, and `false` for functions from Roblox or the game. It's handy when you're going through [getgc](../environment/getgc.md) and want to skip your own functions.

## Parameters

- `target`: The function to check.

## Example

```luau
print(isexecutorclosure(getgenv)) -- true
print(isexecutorclosure(function() end)) -- true
print(isexecutorclosure(newcclosure(function() end))) -- true
print(isexecutorclosure(loadstring("return 1"))) -- true

print(isexecutorclosure(print)) -- false
print(isexecutorclosure(game.IsA)) -- false
```

### Game script functions

A function from a game script is still the game's when you reach it from the executor, so this returns `false` for it (also after you've hooked and restored it).

```luau
local Animate = game:GetService("Players").LocalPlayer.Character.Animate
local OnClimbing = getsenv(Animate).onClimbing
print(isexecutorclosure(OnClimbing)) -- false
```

## Must

- Return `true` for functions you write, `newcclosure` wrappers, `loadstring` chunks and executor functions.
- Return `false` for Roblox globals, Roblox methods and functions from game scripts.
- Never return `true` for something that isn't a function.

## Should

- Return `true` for the result of `getscriptclosure`, since the executor created that closure.
