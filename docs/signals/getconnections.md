---
summary: Lists a signal's connections, with control over each one.
---

# getconnections

```luau
getconnections(signal: RBXScriptSignal) -> { Connection }
```

Returns an object for each connection on a signal, so you can read it, fire it or turn it off.

> **Note:** `Disable` only stops the connection from running. It's still connected, so a game script reading `Connected` still gets `true`.

| Field | What it holds |
| --- | --- |
| `Enabled` | Whether the connection runs when the signal fires. `false` once it's disconnected. |
| `Function` | The connected function. `nil` for `:Wait` and C connections, and usually for `ForeignState` connections. |
| `Thread` | The thread that made the connection. For `:Wait`, the waiting thread. `nil` for C connections, and usually for `ForeignState` connections. |
| `LuaConnection` | `true` if the connection was made from Luau, including with `:Once` and `:Wait`. |
| `ForeignState` | `true` if it belongs to another Luau state, like an Actor. |

| Method | What it does |
| --- | --- |
| `Fire(...)` | Calls the connection. For `:Wait`, resumes the waiting thread with the arguments. |
| `Defer(...)` | Calls it with `task.defer`. |
| `Disable()` | Stops it from running. |
| `Enable()` | Lets it run again. |
| `Disconnect()` | Removes it for good. |

## Parameters

- `signal`: The signal.

## Example

### Blocking anti-idle kicks

```luau
for _, Connection in getconnections(game.Players.LocalPlayer.Idled) do
    Connection:Disable()
end
```

### Reading what's connected

```luau
for _, Connection in getconnections(workspace.ChildAdded) do
    if Connection.Function then
        print(debug.info(Connection.Function, "sl"))
    end
end
```

### What a game script sees

A game script still has its own reference to each connection it made, and `Connected` on it has to stay `true` through `Disable` and `Enable`. When `Fire` runs one of its connections, the handler runs at the game's identity with none of your Luau code in its call stack, same as when the signal fires for real.

## Must

- List every connection, including ones from `:Once`, `:Wait`, `GetPropertyChangedSignal` and game scripts.
- Stop listing connections once they're gone.
- Set `Enabled` to `false` once a connection is gone, like after `Disconnect` or when a `:Once` or `:Wait` connection fires.
- Give correct values for every field, and leave `Function` and `Thread` as `nil` for C connections.
- Leave `Function` and `Thread` as `nil` for foreign states, unless they're the real ones. A `Function` has to have the handler's source and line in `debug.info` and run the handler in its Actor when called. A `Thread` has to show the Actor thread's real status, like `suspended` while it waits.
- Make `Fire` and `Defer` call the function with the arguments, with `Defer` using `task.defer`.
- On a `:Wait` connection, make `Fire` and `Defer` resume the waiting thread with the arguments, or error.
- Make `Disable` and `Enable` work, including on game scripts, and on a `:Wait` connection without resuming its thread.
- List connections made in another Luau state, like inside an Actor, and make `Disable` and `Enable` work on them. `Fire` and `Defer` on them have to run the handler or error.
- Leave the real connection's `Connected` as `true` through `Disable` and `Enable`, including when the game script that made it reads it.
- Make `Fire` run a game script's connection at the game's identity, with no Luau code from the caller in its stack.
- Add no extra frames to a game script's connection stack when `Fire` runs it, even C ones.
- Make `Disconnect` disconnect the real connection. On a `:Wait` connection, it can error instead.
- Let `hookfunction` on `Function` change what runs.

## Should

- Error when given an Instance instead of one of its signals, like `workspace` instead of `workspace.ChildAdded`.
