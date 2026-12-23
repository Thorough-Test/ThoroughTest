---
summary: Creates a folder.
---

# makefolder

```luau
makefolder(path: string) -> ()
```

Creates a folder, along with any parent folders it needs. If the folder already exists, nothing happens to it.

## Parameters

- `path`: The folder to create.

## Example

```luau
makefolder("saves/profiles")
writefile("saves/profiles/main.json", "{}")
```

## Must

- Create the folder.
- Leave an existing folder and its files alone.
- Never destroy a file when given its path.

## Should

- Create parent folders.
