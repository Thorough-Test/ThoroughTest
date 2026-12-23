---
summary: Lists the Actors running in the game.
---

# getactors

```luau
getactors() -> { Actor }
```

Returns every running Actor, wherever it is in the game. Pass one to [run_on_actor](run_on_actor.md) to run code in it.

## Example

```luau
for _, Actor in getactors() do
    print(Actor:GetFullName())
end
```

## Must

- Return a table.
- Include Actors that are running in the game.
- Only list Actors.
