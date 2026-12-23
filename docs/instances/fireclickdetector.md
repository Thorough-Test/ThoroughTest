---
summary: Clicks a ClickDetector from anywhere.
---

# fireclickdetector

```luau
fireclickdetector(detector: ClickDetector, distance: number?, event: string?) -> ()
```

Fires a ClickDetector as if you clicked it, no matter how far away you are. The event can be `MouseClick`, `RightMouseClick`, `MouseHoverEnter` or `MouseHoverLeave`.

## Parameters

- `detector`: The ClickDetector.
- `distance`: Optional. The distance to click from.
- `event`: Optional. The event to fire. `"MouseClick"` by default.

## Example

```luau
for _, Detector in workspace:GetDescendants() do
    if Detector:IsA("ClickDetector") and Detector.Parent.Name == "Button" then
        fireclickdetector(Detector)
    end
end
```

### What a game script sees

Only the click. Raising `MaxActivationDistance` or moving the part for a frame would also work from far away, but a game script can catch both by listening for property changes.

## Must

- Fire `MouseClick` from any distance, passing the local player.
- Work on a ClickDetector inside a Model as well as one directly in a part.
- Fire only the event asked for, whether it's `MouseClick`, `RightMouseClick`, `MouseHoverEnter` or `MouseHoverLeave`.
- Fire without changing `MaxActivationDistance` or moving the part.
- Reach the server.

## Should

- Error when given anything that isn't a ClickDetector, like the Part it's in.
