---
summary: Reads a callback property, like OnInvoke.
---

# getcallbackvalue

```luau
getcallbackvalue(instance: Instance, property: string) -> function?
```

Roblox lets you set a callback like `OnInvoke`, but not read it. This returns the function, including ones game scripts set (or `nil` if there isn't one).

## Parameters

- `instance`: The instance.
- `property`: The callback's name.

## Example

```luau
local Bindable = Instance.new("BindableFunction")
Bindable.OnInvoke = function()
    return "hello"
end

print(getcallbackvalue(Bindable, "OnInvoke")()) -- hello
```

## Must

- Return a working callback, for your own and for game scripts' callbacks.
- Return `nil` for an unset or cleared callback.

## Should

- Error when given something that isn't an instance.
