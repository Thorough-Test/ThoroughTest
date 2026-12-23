---
summary: Scripts can't create files that Windows would run.
test: "Filesystem: blocked extensions"
---

# Blocked extensions

A script you run shouldn't be able to put a program on your computer, so `writefile` and `appendfile` can't create anything Windows would run.

These extensions have to be refused:

```
.exe .com .scr .pif .cpl .msc .bat .cmd .ps1 .psd1 .vbs .vbe
.js .jse .wsf .wsh .hta .scf .lnk .msi .msp .reg .inf .url
```

Normal data files have to keep working: `.txt`, `.lua`, `.luau`, `.json`, `.png` and `.mp3`.

Checking the last four letters isn't enough. Windows drops a dot or space from the end of a name, so both of these are saved as `run.exe`:

```
run.exe.   (trailing dot)
run.exe    (trailing space)
```

## Example

```luau
local Wrote = pcall(writefile, "virus.exe", "payload")
print(Wrote) -- false
```

## Must

- Refuse every extension above, in any case, through both `writefile` and `appendfile`.
- Refuse double extensions like `report.txt.exe`.
- Refuse tricks that end up as a blocked file on disk: trailing dots, trailing spaces, `::$DATA` and null bytes.
- Keep allowing `.txt`, `.lua`, `.luau`, `.json`, `.png` and `.mp3`.

## Should

- Refuse containers that can carry programs: `.zip`, `.rar`, `.7z`, `.cab`, `.iso`, `.img` and `.xml`.
