---
summary: Reach the garbage collector, the registry and the global tables.
---

# Environment

Normal scripts can only use their own functions and tables, plus whatever is shared with them. With `getgc` and `filtergc` you can find pretty much any function or table that's still in memory, and `getreg` returns the Luau registry.

`getgenv` and `getrenv` return the two global tables (yours and the game's).
