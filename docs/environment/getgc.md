---
summary: Lists everything the garbage collector is tracking.
---

# getgc

```luau
getgc(includeTables: boolean?) -> { any }
```

Returns every function that's still in memory, including ones in game scripts you couldn't reach any other way. Pass `true` to get tables too. Other values (like userdata) can also be in the list, so check the type before you use one.

It's a big list, so if you know what you're looking for, [filtergc](filtergc.md) is faster and easier.

## Parameters

- `includeTables`: Optional. Include tables as well. `false` by default.

## Example

```luau
for _, Value in getgc() do
    if type(Value) == "function" and debug.info(Value, "n") == "onDamage" then
        print("Found it:", Value)
    end
end
```

## Must

- Return a non-empty table with live functions in it, including the functions of game scripts.
- Leave tables out by default and with `false`.
- Include live tables and functions with `true`, including the tables of game scripts.
- Never list a function that was never created. A function written inside another function only exists once that code runs, so before that there's nothing to return.
