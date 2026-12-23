---
summary: Searches the garbage collector for a function or table that matches your filters.
---

# filtergc

```luau
filtergc(kind: string, filters: { [string]: any }, returnOne: boolean?) -> any
```

Finds functions or tables in the garbage collector, so you don't have to write a loop around [getgc](getgc.md). A result has to match every filter you give it.

It returns a table of matches, or only the first one with `returnOne` (`nil` if there isn't any).

Tables are read raw, so their metamethods don't run. Otherwise a game could leave a table in memory with an `__index` or `__iter` that logs when something reads it, and `__index` can also make it look like a key is there when it isn't.

## Function filters

Use these with `filtergc("function", ...)`.

| Filter | Matches |
| --- | --- |
| `Name` | The function's name. |
| `IgnoreExecutor` | `true` by default, which leaves out your own functions. |
| `Hash` | The result of [getfunctionhash](../closures/getfunctionhash.md). |
| `Constants` | A list of constants it must have. |
| `Upvalues` | A list of upvalues it must have. |
| `Source` | The script it came from. |
| `Environment` | The function's environment. |
| `StartLine` | The line it's defined on. |
| `UpvalueCount` | How many upvalues it has. |
| `ConstantCount` | How many constants it has. |

## Table filters

Use these with `filtergc("table", ...)`.

| Filter | Matches |
| --- | --- |
| `Keys` | A list of keys it must have. |
| `Values` | A list of values it must have. |
| `KeyValuePairs` | Keys that must have exactly these values. |
| `Metatable` | The table's metatable. |

## Parameters

- `kind`: `"function"` or `"table"`.
- `filters`: The filters to match.
- `returnOne`: Optional. Return the first match instead of a table.

## Example

```luau
local OnDamage = filtergc("function", { Name = "onDamage" }, true)

local Config = filtergc("table", {
    Keys = { "WalkSpeed", "JumpPower" },
}, true)
```

## Must

- Support every filter above, with every filter having to match.
- Find every match without `returnOne`, and one match with it.
- Find the functions and tables of game scripts.
- Leave out the executor's functions unless `IgnoreExecutor` is `false`.
- Return an empty table or `nil` when nothing matches.
- Require all of `Keys`, and require the exact values in `KeyValuePairs`.
- Never return matches for an unknown kind.
- Search with each of `Keys`, `Values`, `KeyValuePairs`, `Metatable`, `Name` and `Constants` no slower than a Luau loop doing the same search over a list from `getgc`, even with lots of big tables in memory. The time `getgc` takes isn't part of the comparison. For `Keys` and `KeyValuePairs`, look each key up instead of going through every entry of every table.
- Never return a function that was never created, whether you search by `Name` or by `Constants`.
- Read tables raw, so no metamethods run on the tables it searches.

## Should

- Error when the filters aren't a table.
