---
summary: Hashes a function's code, so you can recognize it without comparing references.
---

# getfunctionhash

```luau
getfunctionhash(target: function) -> string
```

Returns a SHA384 hash of a Luau function's code, as 96 hex characters. Two functions with the same code have the same hash, even if they're different closures, so you can save one and find the same game function again later (after rejoining, for example).

The hash covers the function's instructions and constants. It doesn't work on C functions, since they don't have either.

## Parameters

- `target`: A Luau function.

## Example

```luau
local function MakeCounter()
    local Count = 0
    return function()
        Count += 1
        return Count
    end
end

print(getfunctionhash(MakeCounter()) == getfunctionhash(MakeCounter())) -- true
```

## Must

- Return a SHA384 hash as a 96 character hex string.
- Return different hashes for functions with different instructions or constants.
- Return the same hash for identical functions, closures of one function, clones, and the same source compiled twice.
- Never return a made up hash for a C function. A `newcclosure` can return nothing or the hash of the function it wraps.

## Should

- Error when given something that isn't a function.
