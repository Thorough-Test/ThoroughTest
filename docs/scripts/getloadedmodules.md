---
summary: Lists the ModuleScripts that have been required.
---

# getloadedmodules

```luau
getloadedmodules() -> { ModuleScript }
```

Returns every ModuleScript that's been required. If nothing has required a module yet, it isn't in the list.

## Example

```luau
for _, Module in getloadedmodules() do
    print(Module:GetFullName())
end
```

## Must

- Include modules game scripts have required.
- Leave out modules that were never required.
- Only list ModuleScripts.
