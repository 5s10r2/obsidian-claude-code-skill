# Obsidian Skill for Claude Code

A unified slash command skill that makes Claude Code a smart, reliable Obsidian vault operator. CLI-first architecture with MCPVault fallback, Smart Librarian content classification, Karpathy-inspired ingest/query/lint operations, graph analysis, and visual diagram generation.

## What it does

Type `/obsidian` in Claude Code and it routes your request through a unified protocol:

- **Reads** notes via CLI or MCPVault (headless fallback)
- **Writes** notes with Smart Librarian classification — auto-picks the right folder, adds frontmatter, wikilinks, and tags
- **Searches** the vault using CLI full-text search or MCPVault BM25 ranking
- **Ingests** content Karpathy-style — extracts entities, cross-references existing notes, flags missing links
- **Queries** the vault like a wiki — searches, reads, checks backlinks, synthesizes answers with `[[wikilink]]` citations
- **Lints** vault health — orphan pages, dead ends, broken wikilinks, orphan tags, missing frontmatter
- **Analyzes graphs** — backlinks, outgoing links, orphans, dead ends, unresolved references
- **Generates diagrams** — Excalidraw (hand-drawn), Mermaid (code), Canvas (freeform)
- **Self-learns** from failures, appending new patterns to a living learnings file

## Architecture

```
/obsidian (unified router)
    ├── I/O Layer
    │   ├── Obsidian CLI (522 commands) ← PRIMARY
    │   └── MCPVault MCP (mcp__obsidian__*) ← FALLBACK
    ├── Format Skills (content rules)
    │   ├── obsidian-markdown (wikilinks, callouts, embeds)
    │   ├── obsidian-bases (.base files)
    │   └── json-canvas (.canvas spec)
    ├── Visual Skills (diagram generation)
    │   ├── excalidraw-diagram (.excalidraw.md)
    │   ├── mermaid-visualizer (Mermaid code blocks)
    │   └── obsidian-canvas-creator (.canvas with layout)
    └── Community Plugins
        ├── dataview (database queries over frontmatter)
        ├── obsidian-excalidraw-plugin (renders diagrams)
        └── templater-obsidian (dynamic templates)
```

## Prerequisites

1. **Claude Code** installed and working
2. **Obsidian** desktop app running (for CLI commands)
3. **Obsidian CLI** installed (`/usr/local/bin/obsidian`) — see [Obsidian CLI docs](https://github.com/obsidianmd/obsidian-cli)

### Optional: MCPVault MCP Server (headless fallback)

Add to your Claude Code MCP config (`~/.claude.json`):

```json
{
  "mcpServers": {
    "obsidian": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@bitbonsai/mcpvault@latest", "/path/to/your/obsidian/vault"],
      "env": {}
    }
  }
}
```

Then add MCP permissions in `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["mcp__obsidian"]
  }
}
```

### Optional: Community Plugins

Install via CLI for enhanced functionality:

```bash
obsidian plugin:install id=dataview enable
obsidian plugin:install id=obsidian-excalidraw-plugin enable
obsidian plugin:install id=templater-obsidian enable
```

## Installation

### Option A: Symlink (recommended — stays in sync with repo updates)

```bash
git clone git@github.com:5s10r2/obsidian-claude-code-skill.git
ln -s "$(pwd)/obsidian-claude-code-skill/commands/obsidian.md" ~/.claude/commands/obsidian.md
ln -s "$(pwd)/obsidian-claude-code-skill/commands/obsidian" ~/.claude/commands/obsidian
```

For visual skills (optional):

```bash
ln -s "$(pwd)/obsidian-claude-code-skill/skills/excalidraw-diagram" ~/.claude/skills/excalidraw-diagram
ln -s "$(pwd)/obsidian-claude-code-skill/skills/mermaid-visualizer" ~/.claude/skills/mermaid-visualizer
ln -s "$(pwd)/obsidian-claude-code-skill/skills/obsidian-canvas-creator" ~/.claude/skills/obsidian-canvas-creator
```

### Option B: Copy

```bash
git clone git@github.com:5s10r2/obsidian-claude-code-skill.git
cp obsidian-claude-code-skill/commands/obsidian.md ~/.claude/commands/obsidian.md
cp -r obsidian-claude-code-skill/commands/obsidian ~/.claude/commands/obsidian
cp -r obsidian-claude-code-skill/skills/* ~/.claude/skills/
```

### Configuration

After installation, update your vault path in `commands/obsidian/SKILL.md`:

```markdown
- **Vault root:** `/path/to/your/obsidian/vault/`
```

### Verify

Run `/obsidian diagnose` in Claude Code. You should see:

```
CLI (/usr/local/bin/obsidian): CONNECTED
MCPVault (mcp__obsidian__*): CONNECTED (or NOT CONFIGURED)
```

## Usage

```
/obsidian read <note path>
/obsidian search <query>
/obsidian create <title or path> [content]
/obsidian ingest <content or file>
/obsidian query <question>
/obsidian lint
/obsidian sync
/obsidian graph <note>
/obsidian tasks [todo|done]
/obsidian daily [read|append]
/obsidian diagram mermaid <description>
/obsidian diagram excalidraw <description>
/obsidian canvas <description>
/obsidian history <note>
/obsidian diagnose
```

### Examples

```
/obsidian read PRDs/Island Search PRD.md
/obsidian search payment gateway
/obsidian ingest <paste a meeting transcript or research findings>
/obsidian query What do we know about competitor pricing?
/obsidian lint
/obsidian graph Island Search PRD
/obsidian diagram mermaid user authentication flow
/obsidian daily append "- Shipped Island Search v2"
```

## Smart Librarian

When writing content, the skill automatically:

1. **Scans** your vault folder structure
2. **Classifies** the content type (PRD, research, strategy, meeting notes, etc.)
3. **Picks** the best existing folder or creates a new one
4. **Writes** with Obsidian conventions — frontmatter, wikilinks to related notes, proper tags

## Karpathy Operations

Inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):

- **Ingest**: Extract entities, search for related notes, write with cross-references, flag missing links
- **Query**: Search vault, read top results, check backlinks for context, synthesize with `[[wikilink]]` citations
- **Lint**: Orphan pages, dead ends, broken wikilinks, orphan tags, missing frontmatter — full health report

## File Structure

```
commands/
  obsidian.md                              # Router — mode routing, Smart Librarian, Karpathy ops
  obsidian/
    SKILL.md                               # Brain — full routing tables, I/O matrix, protocols
    references/
      operations-guide.md                  # Authority — CLI + MCPVault command reference, pitfalls
    learnings.md                           # Journal — self-learning, grows over time
skills/
  excalidraw-diagram/                      # Visual — .excalidraw.md generation
  mermaid-visualizer/                      # Visual — Mermaid code block generation
  obsidian-canvas-creator/                 # Visual — .canvas generation with layout algorithms
```

## CLI vs MCPVault

| Feature | CLI (primary) | MCPVault (fallback) |
|---------|--------------|-------------------|
| Requires Obsidian running | Yes | No |
| Graph data (backlinks, orphans) | Yes | No |
| History/versioning | Yes | No |
| Templates | Yes | No |
| Tasks | Yes | No |
| Daily notes | Yes | No |
| Search ranking | Basic | BM25 (better) |
| Frontmatter updates | Single property | AST-aware bulk YAML |
| Plugin management | Yes | No |
| Dev tools | Yes | No |

## Credits

- **Visual Skills**: Based on [Axton's Obsidian Visual Skills](https://github.com/axtonliu/axton-obsidian-visual-skills)
- **LLM Wiki Philosophy**: Inspired by [Andrej Karpathy's LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- **MCPVault**: [@bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault)

## Contributing

The learnings file is designed to grow. When you hit a new edge case:

```
/obsidian learn "CLI search doesn't support regex, use MCPVault search_notes for pattern matching"
```

This appends a structured entry that future sessions will reference.
