---
summary: Bypass metatable locks and change read-only tables.
---

# Metatable

Instances have a locked metatable, so `getmetatable` won't return the real one, and you normally can't change a frozen table either. These functions let you do both.

If you want to hook a metamethod, use [hookmetamethod](../closures/hookmetamethod.md) instead of writing to the metatable yourself (it's generally just safer).
