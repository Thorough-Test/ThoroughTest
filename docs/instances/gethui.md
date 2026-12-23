---
summary: Gets a container for UI that game scripts can't find.
---

# gethui

```luau
gethui() -> Instance
```

Returns a container for your UI that game scripts can't find. `PlayerGui` doesn't count, and neither does plain `CoreGui`, since a game script can still find what's in there.

## Example

```luau
local Screen = Instance.new("ScreenGui")
Screen.Parent = gethui()
```

### What a game script sees

Game scripts can't read `CoreGui` directly, but `ContentProvider:PreloadAsync({ game })` goes through everything under `game` (`CoreGui` too) and reports each image it finds. That's enough to find UI in plain `CoreGui`. To try it, put this LocalScript in a place you own:

```luau
local ContentProvider = game:GetService("ContentProvider")
task.wait(10)
ContentProvider:PreloadAsync({ game }, function(Content)
    if Content == "rbxassetid://8126452931" then
        print("found it")
    end
end)
```

Then run this from the executor within 10 seconds:

```luau
local Screen = Instance.new("ScreenGui")
local Image = Instance.new("ImageLabel")
Image.Image = "rbxassetid://8126452931"
Image.Parent = Screen
Screen.Parent = gethui()
```

Nothing should print. If you hook `PreloadAsync` to do that, a game script shouldn't be able to find the hook either, whether it calls `ContentProvider:PreloadAsync()` or `ContentProvider.PreloadAsync()`.

## Must

- Return the same container every time, one that can hold UI.
- Accept UI as children.
- Not be `PlayerGui`.
- Hide its contents from a game script calling `game:GetDescendants()`, listening to `game.DescendantAdded` or calling `ContentProvider:PreloadAsync({ game })`.
- If `PreloadAsync` is hooked to hide UI, leave no trace a game script can see: the same errors, raised by the same function, with no Luau code in its stack. Hide only your own UI, keep the other items in the list, and keep reporting the images Roblox puts in `CoreGui`.
