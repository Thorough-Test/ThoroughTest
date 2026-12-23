---
summary: Triggers a ProximityPrompt instantly from anywhere.
---

# fireproximityprompt

```luau
fireproximityprompt(prompt: ProximityPrompt) -> ()
```

Triggers a prompt without walking to it, looking at it or holding the key.

## Parameters

- `prompt`: The ProximityPrompt.

## Example

```luau
local Prompt = workspace.Door:FindFirstChildOfClass("ProximityPrompt")

fireproximityprompt(Prompt)
```

### What a game script sees

Setting `HoldDuration` to 0 and raising `MaxActivationDistance` for a frame also works, but a game script can catch that with `GetPropertyChangedSignal`, so the prompt's properties can't change at all.

## Must

- Trigger from any distance, passing the local player.
- Work on a prompt inside an Attachment as well as one directly in a part.
- Skip `HoldDuration`.
- Fire without changing the prompt's properties, even for a moment, or moving the part.
- Reach the server.

## Should

- Error when given anything that isn't a ProximityPrompt, like the Part it's in.
