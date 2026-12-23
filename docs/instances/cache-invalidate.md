---
summary: Removes an instance's reference from the cache.
---

# cache.invalidate

```luau
cache.invalidate(instance: Instance) -> ()
```

Removes an instance's reference from the cache. The next time you look the instance up you get a new reference, so comparing it to your old one with `==` returns `false`, even though they're the same instance.

## Parameters

- `instance`: The instance to remove from the cache.

## Example

```luau
local Folder = Instance.new("Folder")
local Part = Instance.new("Part", Folder)

cache.invalidate(Folder.Part)

print(Part == Folder.Part) -- false
```

## Must

- Make the next lookup return a new reference.
- Leave the instance in its parent.
- Keep the old reference working, so changes through it still reach the instance.

## Should

- Error when given something that isn't an instance.
