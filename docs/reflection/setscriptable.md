---
summary: Makes a hidden property readable like a normal one.
---

# setscriptable

```luau
setscriptable(object: Object, property: string, state: boolean) -> boolean
```

Turns scripting on or off for a property, so you can read it with `Part.Property` instead of [gethiddenproperty](gethiddenproperty.md). It returns the state the property had before.

> **Note:** Only your scripts should be able to read the property. Game scripts still have to get an error.

## Parameters

- `object`: The instance, or another Object like an `EditableImage`.
- `property`: The property's name.
- `state`: `true` to make it readable, `false` to hide it again.

## Example

```luau
local Part = Instance.new("Part")

local Before = setscriptable(Part, "MaterialVariantSerialized", true)
print(Before) -- false
print(Part.MaterialVariantSerialized)

setscriptable(Part, "MaterialVariantSerialized", false)
```

### What a game script sees

This only changes what your scripts can read, so a game script reading the same property on the same instance still gets an error.

## Must

- Return the previous state.
- Make the property readable, and hidden again when turned off.
- Only change the instance it was given, so other instances and game scripts can't read the property.
- Return `true` for a property that was already scriptable.
- Never make a property from another class readable.

## Should

- Work on Objects that aren't Instances, like `EditableImage`.
- Error when given something that isn't an Object.
