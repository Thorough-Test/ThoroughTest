---
summary: Run code inside Actors and send messages between Luau states.
---

# Actors

Every Actor in a game runs in its own Luau state, with its own globals and its own copy of everything. Games and anti-cheats can run inside them too, and code you execute normally can't touch any of it.

These functions let you find Actors, run your code inside them and talk to that code from outside.

> **Note:** Code you send to an Actor can't use your variables, since it runs in a separate state. Use a [comm channel](create_comm_channel.md) to pass data back and forth.
