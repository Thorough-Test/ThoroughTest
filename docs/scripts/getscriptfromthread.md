---
summary: Gets the script a thread belongs to.
---

# getscriptfromthread

```luau
getscriptfromthread(thread: thread) -> LuaSourceContainer?
```

Returns the script that owns a thread. Use it with [getreg](../environment/getreg.md) to find out which scripts the running threads belong to.

## Parameters

- `thread`: The thread.

## Example

```luau
for _, Value in getreg() do
    if type(Value) == "thread" then
        print(getscriptfromthread(Value))
    end
end
```

## Must

- Return the script that owns a game script's thread.
- Return `nil` for executor threads and new coroutines.

## Should

- Error when given something that isn't a thread.
