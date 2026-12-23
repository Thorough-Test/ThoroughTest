---
summary: Runs a signal's connections.
---

# firesignal

```luau
firesignal(signal: RBXScriptSignal, ...any) -> ()
```

Runs every connection on a signal with the arguments you pass. It only happens on your client, so nothing goes to the server and the real event doesn't happen (firing `Touched` doesn't touch anything).

It doesn't wait for handlers to finish, so a handler that yields won't block the call.

## Parameters

- `signal`: The signal to fire.
- `...`: Arguments for the handlers.

## Example

```luau
local Button = game.Players.LocalPlayer.PlayerGui.Shop.BuyButton

firesignal(Button.MouseButton1Click)
```

### What a game script sees

If a game script made the connection, its handler can check how it was called. It has to run at the game's identity, so `game:GetService("CoreGui"):GetChildren()` still errors, and none of your Luau code can be in its call stack. Same as when the signal fires for real.

## Must

- Run every connection, game scripts' included.
- Run a game script's connection at the game's identity, with no Luau code from the caller in its stack.
- Add no extra frames to a game script's connection stack, even C ones.
- Pass all arguments, including `nil`, and nothing when none are given.
- Work on `GetPropertyChangedSignal` signals.
- Return without waiting for a handler that yields, and let it finish.
- Do nothing on a signal with no connections, without erroring.

## Should

- Start handlers right away when the game's own signals do. In games with deferred signals, waiting is fine.
- Error when given an Instance or a table instead of a signal.
