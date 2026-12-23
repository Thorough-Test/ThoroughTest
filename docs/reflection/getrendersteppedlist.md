---
summary: Lists the functions bound with BindToRenderStep.
---

# getrendersteppedlist

```luau
getrendersteppedlist() -> { RenderStepBinding }
```

Returns every function bound with `RunService:BindToRenderStep`, from game scripts and from you. Each entry has the binding's `Name` and `Priority`, the bound `Function`, and the `Thread` that called `BindToRenderStep`. Games often run their camera and input code this way, and you can stop one by passing its `Name` to `UnbindFromRenderStep`.

## Example

```luau
for _, Binding in getrendersteppedlist() do
    local Script = getscriptfromthread(Binding.Thread)
    print(Binding.Name, Binding.Priority, Script and Script:GetFullName())
end
```

## Must

- Return a table with an entry for every function bound with `BindToRenderStep`, including ones a game script bound.
- Set each entry's `Name`, `Priority` and `Function` to the values passed to `BindToRenderStep`.
- Set each entry's `Thread` to the thread that called `BindToRenderStep`.
- Stop listing a function after `UnbindFromRenderStep`.
