---
summary: Hook, clone and identify functions.
---

# Closures

A closure is a function plus the outside variables it uses. There are two kinds: **Luau closures** (anything written in Luau) and **C closures** (written in C++, like `print` or `game.IsA`).

Game scripts and anti-cheats can tell the two apart, so a function still has to look like the same kind after you hook it.
