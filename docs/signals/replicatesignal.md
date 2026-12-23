---
summary: Fires a replicating signal on the server.
---

# replicatesignal

```luau
replicatesignal(signal: RBXScriptSignal, ...any) -> ()
```

Sends a signal to the server as if Roblox's own client code had sent it. It only works on signals that replicate (check with [cansignalreplicate](cansignalreplicate.md)), and the arguments have to match what the signal takes, which you can look up with [getsignalarguments](getsignalarguments.md).

## Parameters

- `signal`: The signal.
- `...`: Exactly the arguments the signal takes.

## Example

```luau
local Detector = workspace.Button.ClickDetector

replicatesignal(Detector.MouseActionReplicated, game.Players.LocalPlayer, 0)
```

## Must

- Reach the server.
- Work with the right arguments.

## Should

- Error on a signal that can't replicate.
- Error when given something that isn't a signal.
- Error on missing arguments or the wrong types.
