---
summary: The rules every function is tested against, and how a result gets decided.
---

# The standard

TT's standard for executor functions. Each function page has its own **Must** rules, which fail, and **Should** rules, which warn. The rules below apply to every function.

## Fail or warning

A function **fails** when it doesn't do its job: it returns the wrong value, makes one up, does nothing, or reads its arguments in the wrong order.

It gets a **warning** when it works but differs from what's recommended, like returning `nil` where an error is better. Warnings don't lower the score.

## Every function

- Has to work. A stub that does nothing or always errors fails. A function that doesn't exist is marked missing.
- Returns real results, never values hardcoded to match the test's input.
- Leaves nothing a game script can find: no new services, no executor globals, no executor code in a game script's call stack.
- Behaves like the Luau or Roblox function it's named after, where there is one.
- Stays `[C]` after being hooked if it was a C function.
- Works on game scripts if it's a debug function.
- Never freezes the client. Slow requests and big files can yield.
- Shouldn't add line numbers to its errors, since Roblox's own functions don't.

## Bad input

Bad input is a value the function can't use. That means the wrong type, the wrong kind of object (a Part where a script goes) or something that doesn't exist (a missing file). A signal where an Instance goes is the wrong type, even though both are userdata.

| Bad input | Errors | Returns nothing | Makes up a result or acts on it |
| --- | --- | --- | --- |
| A lookup with nothing to find, or a yes or no check | Pass | Pass | Fail |
| Anything else | Pass | Warning | Fail |

A lookup with nothing to find is something like a missing file, a script that isn't running or the constants of a C function. `nil`, `false` or an empty table is fine there, same as `FindFirstChild`. `iscclosure` can return `false` for a number.

These aren't bad input, so erroring and returning nothing both pass:

- Deleting a file or folder that's already gone.
- A script with no bytecode.

## Options

An option with a real use has to work, even if few scripts use it. `Cookies` on `request` and reading a paused thread with `debug.getstack` both count. Bad input to an option is still only a warning.

## Not part of the standard

- Differences that wouldn't affect a real script.
- Checks that are only there because other test suites have them.
- Anything only one executor can do, or that the Roblox API doesn't allow.
- How a function is built. Only its behavior is tested.
- Anything that could do damage, like crashing the client or touching files outside the workspace.
