# uhmm-acktually.md

This repo is **just one markdown file** — the [Claude Code](https://claude.com/claude-code)
skill `SKILL.md` for [uhmm-acktually](https://github.com/vedantforsure/uhmm-acktually),
a tiny session logger that records what you and Claude did each session as plain
text in your repo, so the next session starts already caught up.

It's self-installing. You drop in this one file, run the skill once, and it fetches
the per-turn hook and wires up `settings.json` for you. Nothing else to copy.

## Install

```bash
mkdir -p .claude/skills/uhmm-acktually
curl -fsSL -o .claude/skills/uhmm-acktually/SKILL.md \
  https://raw.githubusercontent.com/vedantforsure/uhmm-acktually.md/main/SKILL.md
```

Then in Claude Code:

```
/uhmm-acktually
```

That first run downloads the `Stop` hook, registers it, and logs the session. After
that, logging is automatic after every turn. Only requirement: **Node.js** on your PATH.

## Full project

Hook source, the optional dev-only Next.js web viewer, and manual install live in
the main repo: **https://github.com/vedantforsure/uhmm-acktually**
