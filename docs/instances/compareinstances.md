---
summary: Checks whether two references point at the same instance.
---

# compareinstances

```luau
compareinstances(first: Instance, second: Instance) -> boolean
```

`==` only compares references, so it's `false` for an instance and a [cloneref](cloneref.md) of it. This compares the real instances.

## Parameters

- `first`: An instance.
- `second`: Another instance.

## Example

```luau
local Part = Instance.new("Part")
local Clone = cloneref(Part)

print(Part == Clone) -- false
print(compareinstances(Part, Clone)) -- true
```

## Must

- Return `true` for the same instance and for a cloneref of it.
- Return `false` for different instances.
- Never return `true` unless given two instances.
