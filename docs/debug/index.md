---
summary: Look inside running functions and change their upvalues, constants and locals.
---

# Debug

Roblox's own `debug` library only tells you a function's name and line. These functions let you read and change its upvalues and constants, get the functions nested inside it and edit the locals of a paused thread.

They work on game scripts as well as your own code, but not on C functions.
