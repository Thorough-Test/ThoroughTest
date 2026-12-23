---
summary: Lists every instance, even ones parented to nil.
---

# getinstances

```luau
getinstances() -> { Instance }
```

Returns every instance Luau has a reference to, whether it's in the game or not. If you only want the ones outside of it, use [getnilinstances](getnilinstances.md).

## Example

```luau
for _, Item in getinstances() do
    if Item:IsA("ModuleScript") then
        print(Item:GetFullName())
    end
end
```

## Must

- Return a non-empty list of instances.
- Include instances in the game, like `workspace`.
- Include instances parented to `nil`.

## Should

- Include instances no script has used yet, like the children of a cloned instance. A list of only the instances Lua has already seen misses these.
