---
summary: Runs your code inside an Actor's own Luau state.
---

# run_on_actor

```luau
run_on_actor(actor: Actor, code: string, ...any) -> ()
```

Runs code in the Actor's Luau state, with the full executor API. It's like executing a script from inside that Actor, so hooks you make there affect that state's functions (not the ones in yours).

Anything after `code` is passed to it as `...`. States can't share functions or tables, so stick to simple values (like strings and numbers).

## Parameters

- `actor`: The Actor to run in.
- `code`: The source to run.
- `...`: Values for the code to read with `...`.

## Example

```luau
local Actor = getactors()[1]

run_on_actor(Actor, [[
    local Name = ...
    print("in actor", Name)
]], game.Players.LocalPlayer.Name)
```

### What a game script sees

A game script can watch `DescendantAdded` and the Actor's children, so running code can't add anything there, like a script or a BindableEvent.

## Must

- Run the code in the Actor's own Luau state.
- Make `checkcaller` return `true` there.
- Give the code access to the executor API, including `getgc`, `getgenv`, `getrawmetatable`, `getrenv`, `hookfunction`, `hookmetamethod`, `loadstring`, `newcclosure` and `restorefunction`.
- Make `getrenv` return that state's game environment, with the `_G` the Actor's own scripts use.
- Make hooking and restoring the Actor's functions work, and hooking `game`'s metamethods.
- Let the code yield, like with `task.wait`.
- Keep working after earlier code errored or failed to compile.
- Add no instances that fire a game script's `DescendantAdded`.

## Should

- Pass extra arguments to the code.
- Error when given anything that isn't an Actor.
