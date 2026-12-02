# No Right Click Target

## Lua style and checks

Run the checks from the repository root with StyLua 2.5.2, Selene 0.31.0,
and Lua 5.1.5. The entire addon is in scope. Its only Lua file is
`NoRightClickTarget.lua`.

Use four spaces, LF endings, and an 80-column wrapping guide. Keep nonempty
functions, loops, and multi-branch conditionals multiline. Short single-branch
guards may fit on one line. Group related statements and leave a blank line
between a multiline block and its neighbors at the same scope.

Apply formatting with `stylua --verify .`, then run the checks below.

```sh
stylua --check .
selene .
luac -p NoRightClickTarget.lua
git diff --check
```

Keep `wow.yml` limited to the Blizzard globals this addon calls. Use the
`wow-blizzard-ref` skill and the local Retail export matching the installed
client to review new API usage. Ask in chat for a refreshed export if needed.
Use remote UI-source comparisons only on explicit request and identify both
builds.
