---
summary: How to fix a page, what a good one looks like and how the standard changes.
---

# Contributing

Every page is one Markdown file, and the edit link at the bottom of each page opens it on GitHub. Fixes for mistakes, unclear wording and weak examples are welcome.

## Two kinds of changes

**Fixing the docs.** Typos, clearer wording, better examples, a parameter that's described wrong. Open a pull request.

**Changing the standard.** Adding or removing a rule, or moving one between Must and Should, changes how every executor is scored. These start as an issue. See [Changing the standard](#changing-the-standard).

If the change would make an executor pass or fail differently, it's the second kind.

## Where things live

Each library is a folder, and each function is a file.

```
docs/
  guide/              pages like this one
  closures/
    index.md          the library's intro
    hookfunction.md   one function
  debug/
    getinfo.md        debug.getinfo
```

GitHub shows these files the same way the site does, so the Preview tab on GitHub is all you need to check your work. Links are normal relative links to other `.md` files, like `[newcclosure](newcclosure.md)`.

## What a function page looks like

Copy this and fill it in. Every function page has the same shape so people can find what they need without reading it all.

````markdown
---
summary: One sentence. This also shows up when you hover the function on the tests page.
---

# functionname

```luau
functionname(first: string, second: number?) -> boolean
```

A paragraph or two on what it does and why someone would use it.

## Parameters

- `first`: What this is.
- `second`: Optional. What this is, and what happens if you leave it out.

## Example

```luau
print(functionname("rimuru")) -- true
```

### What a game script sees

What a game script could check, and what it has to find.

## Must

- A rule TT fails the function for.

## Should

- A rule TT warns about.
````

- The `#` title has to be the function's exact name.
- Leave out **Parameters** if there aren't any, and **Should** if there's nothing to prefer.
- Add **What a game script sees** when a game script could notice the function, like a hook changing an error message. Leave it out otherwise.
- The `summary` has to make sense on its own, because the hover shows nothing else.

## Writing

Write for someone who writes scripts but hasn't used this function.

- Start with what it does, then why you'd want it. If Roblox has its own version, saying where that one falls short is a good way in.
- Don't start with a definition or an explanation of how Roblox works inside. If a term needs explaining, do it in a few words where it's used.
- Cut anything the reader would already guess from the sentence before it.
- Write it how you'd say it. A row of tiny sentences reads like a list, so join the ones that belong together with "and," "but," "so" or "since."
- Use parentheses for examples and side notes (like this one). The grammar doesn't have to be perfect, and small words like "generally" or "just" are fine if the sentence sounds better with them (not in rules though).
- Use contractions and American spelling: "doesn't" and "behavior," not "does not" and "behaviour."
- Write "returns a table," not "a table is returned to the caller."
- Cut filler like "simply" and "please note that," and don't sell it with words like "powerful" or "seamless."
- Skip setup lines like "the tricky part is" and clever closing lines.
- Leave out numbers that go out of date, like how many executors pass something.
- Write each page for its own function. A sentence that fits every page in a library probably belongs on none of them.

## Examples

An example should show something someone would do, like logging every remote call, not `hookfunction(a, b)`.

- It should run as written when pasted into an executor.
- Put what prints in a comment, like `print(1 + 1) -- 2`.
- Keep it under 15 lines or so. Longer usually means it's two examples.
- Use names that say what they hold: `OriginalIndex`, not `Old` or `X`.
- Use PascalCase for names you make up, like `PlayerCoins`. Real API names and fields stay exactly as they are.

A before and after shows a change better than comments do:

```luau
local function Greet()
    return "hello"
end
print(Greet()) -- hello

hookfunction(Greet, function()
    return "bye"
end)
print(Greet()) -- bye
```

## Changing the standard

Open an issue and answer these four things:

1. **What should change?** The function and the rule, in plain words.
2. **Who does it help?** A real script that breaks or gets harder without it.
3. **Can a game notice it?** If a game script could tell the executor is there, say how.
4. **Can executors do it?** If it's only possible on one, it probably doesn't belong.

The project owner makes the final call on the standard, so back it up with a real example. "Another test does it" isn't a reason on its own.

The test code and anti-tamper checks stay private. Describing the rule is enough. If it's accepted, the test is written and the page is updated together.

## Credit

There's no contributors page, but the GitHub history shows who changed what.
