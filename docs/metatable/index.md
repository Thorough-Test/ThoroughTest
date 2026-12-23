---
summary: Bypass metatable locks and change read-only tables.
---

# Metatable

Everything you do with an instance goes through its metatable: reading a property runs `__index`, and calling a method runs `__namecall`. Roblox locks it so normal scripts can't read or change it, and these functions get around that.

If you want to hook a metamethod, use [hookmetamethod](../closures/hookmetamethod.md) instead of writing to the metatable yourself (it's safer).
