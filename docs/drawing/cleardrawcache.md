---
summary: Destroys every drawing.
---

# cleardrawcache

```luau
cleardrawcache() -> ()
```

Removes every drawing at once, so you can clean up without keeping track of everything you made (this includes drawings from your other scripts).

## Example

```luau
local Circle = Drawing.new("Circle")

cleardrawcache()

print(Circle.__OBJECT_EXISTS) -- false
```

## Must

- Destroy every drawing, of any type, right away.
- Work when deferred, and leave drawings in place until the call runs.
