---
summary: Makes a second reference to an instance.
---

# cloneref

```luau
cloneref(instance: Instance) -> Instance
```

Returns a new reference to the same instance. Comparing the two with `==` returns `false`, but anything you do through the new one still happens to the real instance.

It's mostly used on services, so a game script can't tell that you're using one (by checking a weak table, for example). To check whether two references are the same instance, use [compareinstances](compareinstances.md).

## Parameters

- `instance`: The instance.

## Example

```luau
local Part = Instance.new("Part")
local Clone = cloneref(Part)

print(Clone == Part) -- false

Clone.Name = "Renamed"
print(Part.Name) -- Renamed
```

## Must

- Return a new reference that works like the instance.
- Pass reads, writes and method calls through to the real instance.
- Reflect changes made to the real instance, including it being destroyed.
- Fire events on the clone when the real instance changes.
- Work as an argument to methods, like `IsDescendantOf`, and as a value for properties, like `Parent`.
- Stay separate from the original in weak tables.

## Should

- Error when given something that isn't an instance.
