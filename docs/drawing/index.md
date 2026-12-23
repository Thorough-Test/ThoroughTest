---
summary: Draw shapes, text and images on top of the game.
---

# Drawing

Draws straight on the screen, above the game and its UI. Drawings aren't Instances, so game scripts can't find them in the game, which is why ESPs and overlays use them.

`Drawing.new` creates an object, and you change it by setting properties. New drawings start hidden, so set `Visible` to `true` once they're ready.

> **Note:** Drawings stay on screen until you destroy them, even after your script ends. Clean up with `Destroy` or [cleardrawcache](cleardrawcache.md).
