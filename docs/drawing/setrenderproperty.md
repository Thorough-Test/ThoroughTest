---
summary: Sets a property on a drawing.
---

# setrenderproperty

```luau
setrenderproperty(drawing: Drawing, property: string, value: any) -> ()
```

Same as `drawing[property] = value`. Use [getrenderproperty](getrenderproperty.md) to read one.

## Parameters

- `drawing`: The drawing to change.
- `property`: The property's name.
- `value`: The new value.

## Example

```luau
local Circle = Drawing.new("Circle")

for Property, Value in { Radius = 147, Visible = true } do
    setrenderproperty(Circle, Property, Value)
end
```

## Must

- Change the property.
- Never accept a property that doesn't exist.
- Never accept a table that isn't a drawing.

## Should

- Error on a property that doesn't exist or a table that isn't a drawing.
