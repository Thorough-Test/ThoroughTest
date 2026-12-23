---
summary: Sets the maximum frame rate.
---

# setfpscap

```luau
setfpscap(fps: number) -> ()
getfpscap() -> number
```

Sets the frame rate cap, or removes it with `0`. `getfpscap` returns the current one.

## Parameters

- `fps`: The cap. `0` means no cap.

## Example

```luau
setfpscap(30) -- save power while you're idle
task.wait(60)
setfpscap(0)
```

## Must

- Keep the frame rate near the cap.
- Remove the cap with `0`.
- Never slow the game down when the cap is raised.
- Never accept a negative cap.
- Never change the cap when given a string that isn't a number, like `"fjdks"`. Error or do nothing.
- Set the cap a number string stands for when you accept one: `"144"` sets 144 and `"0x3C"` sets 60.

## Should

- Have `getfpscap`, and return the value that was set, or the highest cap it allows when that's at least 240.
- Accept numbers written as strings, including hex like `"0x3C"`.
- Error on a negative cap.
- Error with no argument, or with a boolean.
