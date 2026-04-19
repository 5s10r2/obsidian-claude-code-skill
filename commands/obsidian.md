---
description: Unified Obsidian vault operations — read, write, search, ingest, query, lint, graph, sync, daily, tasks, canvas, diagram, diagnose
argument-hint: <command or natural language request>
---

Load the Obsidian skill from `~/.claude/skills/obsidian/SKILL.md` and its operations guide from `~/.claude/skills/obsidian/references/operations-guide.md`. Also load the self-learning journal from `~/.claude/skills/obsidian/learnings.md` — learnings override default behavior.

Parse the user's argument: `$ARGUMENTS`

Route to the appropriate mode per the SKILL.md mode routing table. Use CLI-first I/O with MCPVault fallback. Follow Smart Librarian conventions for any write operations. Append to learnings.md when something unexpected happens.
