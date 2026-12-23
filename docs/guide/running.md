---
summary: How to run ThoroughTest and get a result you can trust.
---

# Running the test

TT only runs in its own place, so every run has the same setup.

## Steps

1. Join the [test place](https://www.roblox.com/games/136884250234141).
2. Run this in your executor:

```luau
loadstring(game:HttpGet("https://thoroughtest.lol/script"))()
```

3. Leave the game alone until the console says it finished.
4. Open your result. The link is copied to your clipboard and shown on a small card in the game.

## Watching the run

Press F9 to open the developer console. TT replaces the Log tab with its own log: one line per test, colored by result, with fail and warning messages under the test. Output from other scripts still shows (except what they print while a test is running).

- Click a failed test to copy its messages.
- Click an area's name to fold it.
- The console's search box filters tests and output by text.
- `copy` copies the Discord invite or the results link.

## Getting a clean result

- Run it before anything else. Other scripts can change the functions TT is testing, and that includes ones in your auto-execute folder.
- Use a fresh server if you already ran something else. TT marks a result as [sub-optimal](results.md#verdicts) when it finds something in the way.
- Don't touch your character during the run. A few tests click, touch and fire things in the world.

## If it doesn't start

| What you see | What to do |
| --- | --- |
| `TT only runs in its own place` | You're in another game. The place link is copied for you. |
| `couldn't reach TT's server` | Wait a few seconds and run it again. A new run can't start right after the last one. |
| `couldn't upload the results` | The run still counted, and the full output is in your console. Try again later for a link. |
| `Xeno does not support Luraph` | TT is protected with Luraph, so it doesn't run on Xeno. |

## If your client crashes

Turn on `crashLog` and run it again. TT saves where it is to a file during the run, so the next run tells you which test and check the last one stopped on (it works for freezes too).

```luau
getgenv().TTConfig = { crashLog = true }
loadstring(game:HttpGet("https://thoroughtest.lol/script"))()
```

Then leave that test out with `skip` to see the rest of your result. [Settings](settings.md) has the details.
