---
summary: Checks whether the current thread is running in parallel.
---

# isparallel

```luau
isparallel() -> boolean
```

Returns `true` when the current thread is running in parallel, which only happens inside an Actor after `task.desynchronize`. Most of the game can't be changed from a parallel thread, so check this before setting properties in code that can run either way.

## Example

```luau
local Actor = getactors()[1]

run_on_actor(Actor, [[
    print(isparallel()) -- false
    task.desynchronize()
    print(isparallel()) -- true
    task.synchronize()
    print(isparallel()) -- false
]])
```

## Must

- Return `false` outside an Actor, including inside `task.spawn`.
- Return `false` in an Actor before `task.desynchronize`.
- Return `true` after `task.desynchronize`, and `false` again after `task.synchronize`.
