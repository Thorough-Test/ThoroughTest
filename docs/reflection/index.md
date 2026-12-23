---
summary: Read hidden properties and change what a thread is allowed to do.
---

# Reflection

Instances have more properties than scripts can normally read (some are only there for saving and loading). These functions read and change them, and they work on Objects that aren't Instances too, like the `ImageData` of an `EditableImage`.

The other half of this library is **thread identity**, a number every thread has that decides which APIs it can use. Game scripts run at 2, and executors run higher so they can reach things like `CoreGui`.
