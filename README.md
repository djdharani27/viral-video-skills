# Viral Video System

A complete rule set for turning any topic into a YouTube video: brief, research, title/thumbnail, script, narration, music, audio timeline, footage mapping, motion graphics, editing, subtitles, QC, publishing, analytics and a 0→1M growth playbook.

## Install with one command

```bash
npx skills add <your-github-user>/viral-video-skills@viral-video -g -y
```

Works with Claude Code, Cursor, Codex, GitHub Copilot, Windsurf, Gemini, Cline, OpenCode and other agents supported by the Skills CLI.

## Manual install (OpenCode)

Copy `skills/viral-video/` into `~/.config/opencode/skills/` (global) or `.opencode/skills/` (project), then add a command file:

```md
<!-- .opencode/commands/makevideo.md -->
---
description: Make a viral explainer video on a topic
---
Use the viral-video skill to make a video about $ARGUMENTS. Follow the full pipeline in SKILL.md. Do not copy the inspiration video.
```

Run it with `/makevideo your topic` or load the skill directly with `@viral-video`.

## Contents

`skills/viral-video/SKILL.md` is the entry point. The 24 rule files live in `skills/viral-video/references/`, including `TEMPLATES.md` with ready-to-fill documents.

License: MIT.
