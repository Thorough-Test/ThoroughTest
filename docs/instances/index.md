---
summary: Work with instances in ways normal scripts can't.
---

# Instances

When a script has an instance, what it really has is a reference to it (a userdata), and Roblox keeps one reference per instance in a cache. That's why `workspace.Part == workspace.Part` is `true`, and it's what [cloneref](cloneref.md) and the `cache` functions get around.

The rest of this library finds instances you couldn't reach otherwise (like ones parented to `nil`), hides your UI, and fires the things players normally trigger by hand: clicks, prompts and touches.
