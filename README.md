# claude-kit

Add-ons that make Claude Code work better. Built by Alex.

There are **three** things here. The first (two skills) installs by pasting two lines —
no terminal. The second (the cockpit — the gauge + to-do list at the bottom of your
screen) is one terminal command. The third (the background health check) is optional.

---

## What you get

| # | Tool | What it does | How to get it |
|---|---|---|---|
| 1 | **caveman** | Claude answers short and to-the-point. Same info, way less reading. | Plugin — paste 2 lines |
| 1 | **grill-me** | Before you build/plan anything, Claude interviews you one sharp question at a time so you don't miss a hole. | Plugin — paste 2 lines |
| 2 | **the cockpit** | A live bar at the **bottom of Claude Code**: how full the context window is (🧠 NN%) **and your running to-do list**. The thing that keeps you oriented. | One terminal command |
| 3 | **dream-machine doctor** | A quiet background check that warns when your setup drifts (memory file too big, broken links, dead jobs). Detect-only. | Optional, more technical |

---

## 1. The two skills (no terminal)

Open Claude Code and paste these **two lines**, one at a time:

```
/plugin marketplace add alexlacroix613-creator/claude-kit
```

```
/plugin install codemaster@claude-kit
```

Now type `/codemaster:caveman` for short answers, or `/codemaster:grill-me` before you plan something.

Update later with: `/plugin marketplace update claude-kit`

---

## 2. The cockpit — gauge + to-do list at the bottom

This is the bar that shows how full Claude's memory is and what's on your to-do list,
right at the bottom of the window. It needs a terminal (one time) because it changes a
setting on your machine. It backs everything up first and can be undone with one command.

```bash
git clone https://github.com/alexlacroix613-creator/dream-machine.git
cd dream-machine
./wire-cockpit.sh
```

Then **start a new Claude Code session** — the bar appears at the bottom.

- Want the pop-out kanban board too? `./wire-cockpit.sh --with-kanban` (Mac only).
- Changed your mind? `./wire-cockpit.sh --unwire` puts your settings back.
- One requirement: `jq`. If the script says it's missing, run `brew install jq` and try again.

---

## 3. dream-machine doctor (optional, more technical)

Same project as the cockpit. This part is a small program that runs quietly and tells you
when your Claude setup has drifted — it **only reports, never changes your files**. Needs
Python 3.11+.

```bash
cd dream-machine        # (from step 2, or git clone it)
./install.sh
dream run
```

Full notes live in that project's own README.

---

## Questions?

Ask Alex. Or just type `/codemaster:grill-me` and let Claude figure out what you actually want. 🙂
