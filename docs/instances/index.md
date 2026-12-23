---
summary: Work with instances in ways normal scripts can't.
---

# Instances

When a script has an instance, what it really has is a reference to it (a userdata). You normally get the same reference every time, but [cloneref](cloneref.md) can make a new one, and the `cache` functions let you change which one you get.

You can also find instances that are parented to `nil`, hide your UI from game scripts, and fire clicks, prompts and touches without your character having to be there.
