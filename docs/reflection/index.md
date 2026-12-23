---
summary: Read hidden properties and change what a thread is allowed to do.
---

# Reflection

Instances have more properties than scripts can normally read (some are only there for saving and loading). These functions read and change them, and they work on Objects that aren't Instances too, like the `ImageData` of an `EditableImage`.

There's also **thread identity**, a number that decides which APIs a thread can use. Game scripts run at 2, and executors generally run higher so they can use things like `CoreGui`.
