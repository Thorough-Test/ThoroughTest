---
summary: Draw shapes, text and images on top of the game.
---

# Drawing

Draws straight on the screen, above the game and its UI. It's mostly used for ESPs and overlays, since drawings aren't Instances and game scripts can't find them in the game.

New drawings start hidden, so set `Visible` to `true` once they're ready.

> **Note:** Drawings stay on screen until you destroy them, even after your script ends. Clean up with `Destroy` or [cleardrawcache](cleardrawcache.md).
