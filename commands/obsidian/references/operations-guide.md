# Obsidian Operations Guide

## CLI Quick Reference (most used)

### Reading & Writing
```bash
obsidian read path="PRDs/My PRD.md"
obsidian create path="PRDs/New PRD.md" content="---\ntitle: New PRD\ntags:\n  - project\n  - prd\n---\n\n# New PRD"
obsidian create path="Notes/Note.md" template="My Template"
obsidian append path="Notes/Note.md" content="\n## New Section\nContent here"
obsidian prepend path="Notes/Note.md" content="Added to top"
```

### Search
```bash
obsidian search query="payment gateway" path="PRDs"
obsidian search:context query="API integration" limit=5
obsidian search query="payment" total               # just count
```

### Graph Data
```bash
obsidian backlinks file="My PRD" counts              # who links to this?
obsidian links file="My PRD"                         # what does this link to?
obsidian orphans                                     # no incoming links
obsidian orphans total                               # count only
obsidian deadends                                    # no outgoing links
obsidian unresolved counts                           # broken wikilinks
```

### Properties / Frontmatter
```bash
obsidian property:set name=status value="Draft" path="PRDs/My PRD.md"
obsidian property:read name=tags path="PRDs/My PRD.md"
obsidian property:remove name=draft path="PRDs/My PRD.md"
obsidian properties sort=count counts                # vault-wide property usage
```

### Tags
```bash
obsidian tags counts sort=count                      # all tags with counts
obsidian tag name=project total                      # how many notes have #project
obsidian tag name=prd verbose                        # list files with #prd
```

### Tasks
```bash
obsidian tasks todo                                  # incomplete tasks
obsidian tasks done                                  # completed tasks
obsidian tasks todo verbose                          # grouped by file with line numbers
obsidian task ref="PRDs/My PRD.md:42" toggle         # toggle task at line 42
```

### Daily Notes
```bash
obsidian daily:read                                  # read today's daily note
obsidian daily:append content="- Meeting with team"  # append to daily
obsidian daily:path                                  # get daily note path
obsidian daily                                       # open daily note in Obsidian
```

### Templates
```bash
obsidian templates                                   # list available templates
obsidian template:read name="PRD Template" resolve   # preview with vars expanded
obsidian template:insert name="PRD Template"         # insert into active file
```

### History & Versions
```bash
obsidian history file="My PRD"                       # list versions
obsidian history:read file="My PRD" version=1        # read old version
obsidian history:restore file="My PRD" version=1     # restore old version
```

### Bases
```bash
obsidian bases                                       # list all .base files
obsidian base:views path="Projects.base"             # list views
obsidian base:query path="Projects.base" format=json
obsidian base:create path="Projects.base" name="New Item"
```

### File Management
```bash
obsidian move path="Old/Note.md" to="New/"
obsidian rename path="Notes/Note.md" name="Better Name"
obsidian delete path="Old Note.md"                   # moves to trash
obsidian files folder="PRDs" total                   # count files in folder
obsidian folders folder="Notes"                      # list subfolders
```

### Navigation
```bash
obsidian open path="PRDs/My PRD.md"                  # open in Obsidian
obsidian open path="PRDs/My PRD.md" newtab           # open in new tab
obsidian recents                                     # recently opened files
obsidian random folder="Notes"                       # random note
```

### Plugin Management
```bash
obsidian plugins:enabled                              # list enabled plugins
obsidian plugins:enabled filter=community             # community plugins only
obsidian plugin:install id=dataview enable             # install + enable
obsidian plugin:reload id=dataview                     # reload for dev
obsidian plugin:disable id=dataview                    # disable
```

### Dev Tools
```bash
obsidian dev:errors                                   # captured errors
obsidian dev:console                                  # console messages
obsidian dev:screenshot path="/tmp/screenshot.png"    # take screenshot
obsidian eval code="app.vault.getFiles().length"      # execute JS
obsidian dev:dom selector=".mod-active" text           # query DOM
obsidian dev:css selector=".workspace" prop="background"
```

### Vault Info
```bash
obsidian vault                                        # name, path, file/folder count, size
obsidian vault info=files                             # just file count
obsidian vaults                                       # list all known vaults
```

## MCPVault Quick Reference (fallback)

```
mcp__obsidian__read_note          path="Notes/Note.md"
mcp__obsidian__write_note         path="Notes/Note.md" content="..."
mcp__obsidian__patch_note         path="Notes/Note.md" find="old" replace="new"
mcp__obsidian__search_notes       query="keyword"            # BM25 ranked
mcp__obsidian__get_frontmatter    path="Notes/Note.md"
mcp__obsidian__update_frontmatter path="Notes/Note.md" updates={...}  # AST-aware YAML
mcp__obsidian__manage_tags        action="add" tags=["project"] paths=["Notes/Note.md"]
mcp__obsidian__get_vault_stats
mcp__obsidian__list_directory     path="Notes"
mcp__obsidian__move_note          from="old.md" to="new.md"
mcp__obsidian__delete_note        path="Notes/Note.md"
mcp__obsidian__read_multiple_notes paths=["a.md","b.md"]
```

## Known Pitfalls

1. **Paths with spaces:** Quote paths: `path="Claude Code/CLAUDE.md"`
2. **CLI requires Obsidian running:** If CLI fails with connection error, fall back to MCPVault
3. **`obsidian create` without `overwrite`:** Won't overwrite existing files (safe default)
4. **`\n` in content:** CLI interprets `\n` as newlines in content values — use this for multi-line
5. **MCPVault vault path:** Points to the vault root. Adjust paths accordingly if you work in a subfolder.
6. **Tags in frontmatter:** Use YAML list format, not inline. CLI `property:set` handles this.
7. **Template variables:** Only resolved by CLI `template:read resolve` and `template:insert` — MCPVault writes raw content.
