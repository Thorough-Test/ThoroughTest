---
summary: Reach the garbage collector, the registry and the global tables.
---

# Environment

Normal scripts can only use their own functions and tables, plus whatever is shared with them. These functions let you reach the rest: `getgc` and `filtergc` find functions and tables that are still in memory, and `getreg` returns the Luau registry.

`getgenv` and `getrenv` return the two global tables (yours and the game's). They're separate, so a global you set in yours doesn't show up in the game's.
