---
summary: Reads a property from a drawing.
---

# getrenderproperty

```luau
getrenderproperty(drawing: Drawing, property: string) -> any
```

Same as `drawing[property]`, but as a function, so you can pass it straight to `pcall`.

## Parameters

- `drawing`: The drawing to read.
- `property`: The property's name.

## Example

```luau
local Circle = Drawing.new("Circle")
Circle.Radius = 147

print(getrenderproperty(Circle, "Radius")) -- 147
```

## Must

- Return the property's value.
- Never return a value for a property that doesn't exist.
- Never return a value for a table that isn't a drawing.
