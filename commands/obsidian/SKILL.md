---
name: obsidian
description: >
  Unified router for all Obsidian vault operations. CLI-first with MCPVault
  fallback. Smart Librarian behavior: classifies content, picks/creates folders,
  writes with Obsidian conventions. Karpathy-inspired: ingest, query, lint as
  first-class operations. Routes to format skills (obsidian-markdown, obsidian-bases,
  json-canvas) and visual skills (excalidraw-diagram, mermaid-visualizer,
  obsidian-canvas-creator) as needed.
---

# Obsidian — Unified Vault Skill

## Core Constants

- **Vault root:** `<YOUR_VAULT_PATH>` (update this to your Obsidian vault path)
- **Working subfolder:** (optional — set if you work in a specific subfolder)
- **CLI binary:** `/usr/local/bin/obsidian`
- **MCPVault MCP:** `mcp__obsidian__*` (fallback when Obsidian not running)
- **Vault targeting:** Use `vault=<VAULT_NAME>` when multiple vaults exist

## Core Behavior

**CLI FIRST.** Use the Obsidian CLI (`obsidian <command>`) as the primary I/O layer. It has 522 commands including graph data, history, templates, tasks, publish, sync, and dev tools. MCPVault MCP is the fallback for headless operation and BM25 search.

**SMART LIBRARIAN.** When writing content to the vault, classify it and place it in the right folder. Never dump files at the root.

**ACT, DON'T ASK.** When a vault operation is needed, do it. Don't say "I'll use the obsidian skill" — just execute.

**SELF-LEARN.** Append to `~/.claude/skills/obsidian/learnings.md` when something goes wrong or a new pattern emerges.

---

## Mode Routing

Parse the first token of the user's request (or infer from intent) and route:

| Intent | Mode | I/O Layer | Format Skill Loaded |
|--------|------|-----------|-------------------|
| Read note content | `read` | CLI `read` | — |
| Create/write/new note | `write` | CLI `create` | `obsidian-markdown` |
| Append to note | `append` | CLI `append` | `obsidian-markdown` |
| Search vault | `search` | CLI `search` + MCPVault `search_notes` | — |
| Ingest content (Karpathy) | `ingest` | CLI `create` + `property:set` | `obsidian-markdown` |
| Query vault (Karpathy) | `query` | CLI `search` → `read` → `backlinks` | — |
| Lint vault (Karpathy) | `lint` | CLI `orphans` + `deadends` + `unresolved` + `tags` | — |
| Sync/mirror files | `sync` | CLI `create` or MCPVault `write_note` | `obsidian-markdown` |
| Graph analysis | `graph` | CLI `backlinks` + `links` + `orphans` + `deadends` | — |
| Tasks | `tasks` | CLI `tasks` | — |
| Daily note | `daily` | CLI `daily:*` | — |
| Base files | `base` | CLI `base:*` | `obsidian-bases` |
| Canvas create | `canvas` | Axton `obsidian-canvas-creator` | `json-canvas` |
| Excalidraw diagram | `diagram excalidraw` | File write to vault | `excalidraw-diagram` |
| Mermaid diagram | `diagram mermaid` | File write to vault | `mermaid-visualizer` |
| History/versions | `history` | CLI `history:*` | — |
| Properties/frontmatter | `properties` | CLI `property:set/read/remove` | — |
| Tags | `tags` | CLI `tags` | — |
| Plugin/dev tools | `dev` | CLI `dev:*` / `plugin:*` | `obsidian-cli` |
| Diagnose setup | `diagnose` | Probe CLI + MCPVault | — |

---

## I/O Decision Matrix

### CLI (Primary — requires Obsidian running)

| Operation | Command | Notes |
|-----------|---------|-------|
| Read note | `obsidian read path=X` | |
| Create note | `obsidian create path=X content=Y` | Supports `template=NAME` |
| Append | `obsidian append path=X content=Y` | |
| Prepend | `obsidian prepend path=X content=Y` | |
| Search | `obsidian search query=X` | Add `path=FOLDER` to scope |
| Search with context | `obsidian search:context query=X` | Shows matching lines |
| Property set | `obsidian property:set name=X value=Y path=Z` | Supports `type=` |
| Property read | `obsidian property:read name=X path=Z` | |
| Tags list | `obsidian tags counts sort=count` | With occurrence counts |
| Tag info | `obsidian tag name=X` | Files containing tag |
| Backlinks | `obsidian backlinks file=X counts` | Incoming graph edges |
| Outgoing links | `obsidian links file=X` | Outgoing graph edges |
| Orphans | `obsidian orphans` | No incoming links |
| Dead ends | `obsidian deadends` | No outgoing links |
| Unresolved | `obsidian unresolved counts` | Broken wikilinks |
| Tasks | `obsidian tasks todo` / `tasks done` | Filter by status |
| Task toggle | `obsidian task ref=PATH:LINE toggle` | Toggle done/todo |
| Daily read | `obsidian daily:read` | |
| Daily append | `obsidian daily:append content=X` | |
| Daily open | `obsidian daily` | Opens in editor |
| Template insert | `obsidian template:insert name=X` | Expands variables |
| Template read | `obsidian template:read name=X resolve` | Preview expansion |
| History list | `obsidian history file=X` | Version list |
| History read | `obsidian history:read file=X version=N` | Read old version |
| History restore | `obsidian history:restore file=X version=N` | Restore version |
| Base create | `obsidian base:create path=X name=Y` | |
| Base query | `obsidian base:query path=X format=json` | |
| Move/rename | `obsidian move path=X to=Y` | Updates links |
| Delete | `obsidian delete path=X` | Moves to trash |
| Open in editor | `obsidian open path=X` | Focus Obsidian |
| Vault info | `obsidian vault info=files` | File count |
| Folders | `obsidian folders` | List all folders |
| Files in folder | `obsidian files folder=X` | List files |
| Plugin install | `obsidian plugin:install id=X enable` | |
| Plugin reload | `obsidian plugin:reload id=X` | For dev |
| Plugins list | `obsidian plugins:enabled` | |
| Dev screenshot | `obsidian dev:screenshot path=X` | |
| Dev errors | `obsidian dev:errors` | |
| Dev eval | `obsidian eval code=X` | Execute JS |
| Bookmarks | `obsidian bookmarks` | List bookmarks |
| Aliases | `obsidian aliases` | List aliases |
| Workspaces | `obsidian workspaces` | List workspaces |
| Publish | `obsidian publish:status` | Publish status |

### MCPVault (Fallback — works headless)

| Operation | Tool | When to prefer over CLI |
|-----------|------|----------------------|
| Read note | `mcp__obsidian__read_note` | Obsidian not running |
| Write note | `mcp__obsidian__write_note` | Obsidian not running |
| Patch note | `mcp__obsidian__patch_note` | Find/replace in note |
| Search | `mcp__obsidian__search_notes` | BM25 ranked results (better quality) |
| Frontmatter get | `mcp__obsidian__get_frontmatter` | |
| Frontmatter update | `mcp__obsidian__update_frontmatter` | Bulk YAML updates (AST-aware, preserves formatting) |
| Tags manage | `mcp__obsidian__manage_tags` | Bulk tag operations |
| Vault stats | `mcp__obsidian__get_vault_stats` | Richer stats than CLI |
| List directory | `mcp__obsidian__list_directory` | |
| Move note | `mcp__obsidian__move_note` | |
| Delete note | `mcp__obsidian__delete_note` | |
| Read multiple | `mcp__obsidian__read_multiple_notes` | Batch reads |

### Fallback Protocol

1. Try CLI first
2. If CLI fails (Obsidian not running → error contains "connect" or "ECONNREFUSED"), fall back to MCPVault
3. If MCPVault also fails, report both errors and suggest `obsidian diagnose`

---

## Smart Librarian Protocol

When writing ANY content to the vault:

### Step 1: Scan vault structure
```bash
obsidian folders
```

### Step 2: Classify content and pick folder

| Content Type | Default Folder | Tags |
|-------------|------------------------|------|
| Claude Code config | `Claude Code/` | `claude-code` |
| PRDs & specs | `PRDs/` | `prd`, `spec` |
| Competitive research | `Research/Competitive/` | `research`, `competitive` |
| Market analysis | `Research/Market/` | `research`, `market` |
| User research | `Research/Users/` | `research`, `users` |
| Strategy docs | `Strategy/` | `strategy` |
| Growth & GTM | `Growth/` | `growth`, `gtm` |
| Sprint & ops | `Sprints/` | `sprint`, `ops` |
| Meeting notes | `Meetings/` | `meeting` |
| Risk & pre-mortems | `Risk/` | `risk`, `pre-mortem` |
| Brainstorms | `Brainstorms/` | `brainstorm` |
| Pricing | `Pricing/` | `pricing` |
| Architecture & technical | `Technical/` | `technical`, `architecture` |
| General notes | `Notes/` | — |

### Step 3: Decide placement
- **Exact match folder exists:** Place silently
- **Close match:** Place in existing folder, mention the choice
- **No match:** Create new subfolder, tell user what and why
- **Genuinely ambiguous:** Present 2-3 options, let user pick

### Step 4: Write with Obsidian conventions

**Frontmatter template:**
```yaml
---
title: Human Readable Title
date: YYYY-MM-DD
tags:
  - <project-tag>
  - <domain-tag>
aliases:
  - <short name>
---
```

**Rules:**
- Always include a project-level tag (configure your own, e.g., `my-project`)
- Wikilinks to related docs: `[[Related Note]]`
- Human-readable filenames, title-cased: `My Feature PRD.md` not `my_feature_prd.md`
- Max 2 levels of folder nesting
- Add `> [!INFO] Source` callout if the file mirrors an external source
- Callout types: `> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`, `> [!IMPORTANT]`, `> [!INFO]`

---

## Karpathy Operations

### Ingest (`/obsidian ingest <content or file>`)

Process content into the vault as a structured, cross-linked note:

1. **Classify** the content using Smart Librarian taxonomy
2. **Extract entities:** product names, personas, metrics, competitors, dates, decisions
3. **Search vault** for existing related notes: `obsidian search query="<key entity>"`
4. **Generate frontmatter:** title, date, tags (always project tag + domain), aliases, source
5. **Write note** with wikilinks to found related notes: `[[Existing Note]]`
6. **Set properties** via CLI: `obsidian property:set name=X value=Y path=Z`
7. **Flag missing cross-refs:** If entities have no existing note, add:
   ```
   > [!TODO] Missing cross-references
   > These entities don't have their own notes yet: Entity A, Entity B
   ```

### Query (`/obsidian query <question>`)

Answer a question using vault knowledge:

1. **Search:** `obsidian search:context query="<question keywords>"` (top 5-10 results)
2. **Read** the most relevant results: `obsidian read path=X`
3. **Check backlinks** for additional context: `obsidian backlinks file=X`
4. **Synthesize** answer citing vault sources as wikilinks:
   > Based on [[Note A]] and [[Note B]], the answer is...
5. If information is insufficient, state what the vault does NOT contain
6. **Optionally file answer back** as a new note if it's valuable enough to keep

### Lint (`/obsidian lint`)

Health-check the vault:

1. **Orphan pages:** `obsidian orphans` — notes with no incoming links
2. **Dead ends:** `obsidian deadends` — notes with no outgoing links
3. **Broken links:** `obsidian unresolved counts` — wikilinks pointing to nothing
4. **Orphan tags:** `obsidian tags counts sort=count` — tags used only once
5. **Missing frontmatter:** Search for notes without YAML frontmatter
6. **Folder health:** `obsidian folders` — check for empty or overly nested folders
7. **Vault stats:** `obsidian vault info=files` — overall file/folder count

**Report format:**
```markdown
## Vault Health Report — YYYY-MM-DD

| Metric | Count | Status |
|--------|-------|--------|
| Total notes | N | — |
| Orphan pages (no incoming links) | N | WARN if > 20% |
| Dead ends (no outgoing links) | N | WARN if > 30% |
| Broken wikilinks | N | FIX if > 0 |
| Orphan tags (used once) | N | REVIEW |
| Empty folders | N | CLEAN |

### Broken Links (fix these)
- [[Missing Note]] referenced from Note X, Note Y

### Orphan Pages (consider linking)
- Note A, Note B, Note C
```

---

## Known Mirrors (always sync these on `/obsidian sync`)

| Source (truth) | Vault path |
|----------------|-----------|
| `~/.claude/CLAUDE.md` | `Claude Code/CLAUDE.md` |
| `~/.claude/SKILLS-LIBRARY.md` | `Claude Code/Skills Library.md` |
| `~/.claude/skills/skill-router/learnings.md` | `Claude Code/Skill Router Learnings.md` |

When syncing mirrors:
- Read source file
- Add Obsidian frontmatter (title, tags: `claude-code`, aliases)
- Add `> [!INFO] Source of Truth` callout
- Add wikilinks between the three files: `[[CLAUDE]]`, `[[Skills Library]]`, `[[Skill Router Learnings]]`
- Write to vault via CLI `create path=X content=Y overwrite`

---

## Visual Skills Routing

| Diagram Type | Skill Loaded | Output Format |
|-------------|-------------|--------------|
| Excalidraw (hand-drawn style) | `excalidraw-diagram` | `.excalidraw.md` in vault |
| Mermaid (code diagrams) | `mermaid-visualizer` | Mermaid code block in `.md` |
| Canvas (mind map, freeform) | `obsidian-canvas-creator` | `.canvas` JSON file |
| Edit existing .canvas | `json-canvas` | Modify existing `.canvas` |

When generating diagrams, place output files in the relevant vault folder per Smart Librarian rules. For example, a PRD flowchart goes in `PRDs/` alongside the PRD note.

---

## Diagnose Mode (`/obsidian diagnose`)

Check the full stack health:

```bash
# CLI available?
obsidian version

# Vault accessible?
obsidian vault info=files

# Community plugins?
obsidian plugins:enabled filter=community

# MCPVault MCP available?
# (try mcp__obsidian__get_vault_stats)
```

Report: which layers are available, what's missing, suggested fixes.

---

## Anti-Patterns (Never Do These)

| Bad Pattern | Correct Action |
|------------|---------------|
| Raw MCPVault MCP calls without routing through this skill | Always use `/obsidian` |
| Writing vault files with Bash `echo >` or Write tool | Use CLI `create` or MCPVault `write_note` |
| Using `obsidian-markdown` directly for vault I/O | `obsidian-markdown` is format reference only; use this skill for I/O |
| Skipping frontmatter when creating notes | Always add frontmatter per Smart Librarian conventions |
| Creating notes at vault root | Always classify into a subfolder |
| Asking user for vault path | Path is set in Core Constants above — use it |

---

## Self-Learning Protocol

Append to `~/.claude/skills/obsidian/learnings.md` when:
1. CLI command fails unexpectedly
2. MCPVault fallback produces different results than CLI
3. User corrects folder classification
4. New content type needs a new folder
5. A new workflow pattern is discovered

Format:
```markdown
### YYYY-MM-DD: [correction|discovery|improvement|anti-pattern] Summary
**Context:** What was happening
**What happened:** What went wrong or was discovered
**Rule:** The new rule
**Applies to:** Which mode(s)
```
