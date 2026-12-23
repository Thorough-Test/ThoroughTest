---
summary: What ThoroughTest is, who it's for and where to start.
---

# ThoroughTest docs

ThoroughTest (TT) tests the functions in a Roblox executor and shows you which ones work the way scripts expect. Every function it tests has a page here, with what it does and what it has to do to pass.

## Who this is for

**Script developers** can use these pages as a reference. The rules on a function's page are what you can count on in an executor that passes it, so you don't have to write a workaround for each one.

**Executor developers** can use them as a spec. If TT fails your function, the message says what went wrong and the page has everything the function should do.

## What makes TT different

TT checks that a function works, not only that it exists. The tests run on real game scripts, remotes and Actors, so if a hook is supposed to change what the server receives, it has to actually reach the server.

A function that doesn't do its job fails. If it works but does something a bit differently, it gets a warning at most, and [the standard](standard.md) explains where that line is.

## Where to start

- [Running the test](running.md) to test an executor.
- [Reading results](results.md) for what a result page means.
- [Settings](settings.md) to test one function at a time.
- [The standard](standard.md) for how TT decides what's right.

## Libraries

| Library | What it covers |
| --- | --- |
| [Actors](../actors/index.md) | Running code inside Actors and talking between Luau states |
| [Closures](../closures/index.md) | Hooking, cloning and telling function types apart |
| [Debug](../debug/index.md) | Reading and changing upvalues, constants, stacks and protos |
| [Drawing](../drawing/index.md) | Drawing on the screen outside of the game's UI |
| [Encoding](../encoding/index.md) | base64, lz4, zstd, hashing and AES |
| [Environment](../environment/index.md) | The garbage collector, the registry and the global tables |
| [Filesystem](../filesystem/index.md) | Files in the executor's workspace |
| [Instances](../instances/index.md) | The instance cache, hidden UI and firing clicks, prompts and touches |
| [Metatable](../metatable/index.md) | Raw metatables, read-only tables and namecall |
| [Miscellaneous](../miscellaneous/index.md) | Executor identity, HTTP requests and FPS caps |
| [Reflection](../reflection/index.md) | Hidden properties and thread identity |
| [Scripts](../scripts/index.md) | Decompiling, bytecode and finding scripts |
| [Signals](../signals/index.md) | Firing signals and reading their connections |
| [WebSocket](../websocket/index.md) | Talking to WebSocket servers |
