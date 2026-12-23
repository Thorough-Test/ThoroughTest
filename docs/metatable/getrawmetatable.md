---
summary: Gets a metatable, ignoring the __metatable lock.
---

# getrawmetatable

```luau
getrawmetatable(object: any) -> table?
```

`getmetatable` returns the `__metatable` field if there is one. This ignores it and returns the real metatable.

## Parameters

- `object`: Anything.

## Example

```luau
local Metatable = getrawmetatable(game)

print(Metatable.__index(game, "Workspace")) -- Workspace
```

## Must

- Bypass the `__metatable` field without changing what `getmetatable` returns.
- Return a working metatable for `game`.
- Return the metatable of proxies, strings and Vector3s.
- Return `nil` for values with no metatable, like plain tables and numbers.
