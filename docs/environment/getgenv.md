---
summary: Gets the executor's global table, shared by all your scripts.
---

# getgenv

```luau
getgenv() -> { [any]: any }
```

Returns the table your executor's globals are in. Every script you run can read what you put here as a global, so use it to share data between them.

## Example

```luau
getgenv().Coins = 1038

loadstring("print(Coins)")() -- 1038
```

### What a game script sees

Nothing. Game scripts get their globals from [getrenv](getrenv.md), so anything you store here is `nil` for them, and so are executor functions like `hookfunction`.

## Must

- Return the same table every time.
- Make its values readable as globals, in other threads and `loadstring` chunks too.
- Keep each script's own globals out of it.
- Stay out of game scripts' environments, so they can't read its values or executor functions as globals.
- Fall back to `getgenv` when a script clears a global of the same name.
- Have every function from the game's environment, checked at run time.
