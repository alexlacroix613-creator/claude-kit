# Codemaster for Claude Cowork (Alex's dog-food copy)

Cowork installs plugins differently than Claude Code — it's **UI-driven**, not a
`/plugin marketplace add` command. It either browses Anthropic's library or lets you
**upload a custom plugin file you built yourself**. This folder is that file.

## Install in Cowork

1. Open **Claude Desktop** → the **Cowork** tab.
2. Left sidebar → **Customize**.
3. **Browse plugins** → look for the option to **upload a custom plugin**.
4. Upload **`codemaster-plugin.zip`** (in this folder).
5. You should now have `caveman` and `grill-me` available in Cowork.

## What's in the zip

The exact same `codemaster` plugin teammates get in Claude Code:

```
codemaster/
  .claude-plugin/plugin.json
  skills/caveman/SKILL.md
  skills/grill-me/SKILL.md
```

## Two unknowns to confirm while dog-fooding

1. **Upload format.** Cowork's docs say "upload a custom plugin file" but don't state
   whether it wants a `.zip`, an unzipped folder, or something else. If the zip is
   rejected, try uploading the unzipped `codemaster/` folder from `../plugins/codemaster/`.
2. **Command names.** In Claude Code these fire as `/codemaster:caveman`. Confirm whether
   Cowork namespaces the same way or exposes them as plain `/caveman` / `/grill-me`.

## Why dream-machine isn't here

dream-machine is a *local* system doctor — it reads your machine's `~/.claude/MEMORY.md`,
`CLAUDE.md` file paths, and scheduled jobs. Cowork is a cloud/async surface with none of
that to inspect, so dream-machine has nothing to do there. It stays a Claude Code tool.
