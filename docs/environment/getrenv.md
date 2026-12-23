---
summary: Gets the game's global table.
---

# getrenv

```luau
getrenv() -> { [any]: any }
```

Returns the globals that game scripts use. That includes their `_G` and `shared`, so you can read (and change) what they've stored there.

## Example

```luau
getrenv()._G.PlayerCoins = 460

for Key, Value in getrenv()._G do
    print(Key, Value)
end
```

### What a game script sees

All of it. A global you write here can be read by any game script right away, so only put something in it if you want the game to have it. That's also why executor functions can't be in this table.

## Must

- Return the real table, with `print`, `game`, `_G` and `shared`.
- Have the same `_G` and `shared` tables that game scripts use.
- Be a different table from `getgenv`.
- Keep executor globals out of it.
- Keep values written to it, and make them readable as globals in game scripts.
