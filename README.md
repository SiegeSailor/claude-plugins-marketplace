# Claude Plugins Marketplace

Personal [Claude Code](https://claude.com/claude-code) plugins, published as a marketplace.

## Overview

Each plugin lives in its own folder under `plugins/`:

- [`conventions`](./plugins/conventions/): Follow shared conventions for best practices in a human-readable way
- [`harnesses`](./plugins/harnesses/): Write and pressure-test the skills that shape how Claude works, adapted from [Superpowers](https://github.com/obra/superpowers) under its [MIT](./plugins/harnesses/skills/creating-skill/LICENSE.md) license

## Installation

Add the marketplace to make every plugin in [Overview](#overview) available, then install a plugin to enable its skills in the session:

```shell
/plugin marketplace add SiegeSailor/claude-plugins-marketplace
/plugin install conventions@siegesailor
```

## Adding a Plugin

Name the plugin and its skills by the patterns in [Naming Claude Files](./plugins/conventions/skills/documenting/SKILL.md#naming-claude-files), then follow these steps:

1. Create `plugins/[plugin]/.claude-plugin/plugin.json` with `name`, `version`, and `description`
2. Add each skill as `plugins/[plugin]/skills/[skill]/SKILL.md` with `name` and `description` front matter, where the description states **when** to use the skill, not what it does
3. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/[plugin]"`
4. Record it in [Overview](#overview)

## Instructions

[`instructions.md`](./instructions.md) holds my personal instructions for Claude, written once and read by every Claude app in its own way. Chat, Cowork, and cloud sessions read the copy on `main`, so push an edit before expecting it there.

### Chat and Cowork

Neither app reads a local file, so paste this line into **Instructions for Claude** in the settings of each, and Claude fetches the file by URL:

```text
Read and follow `https://raw.githubusercontent.com/SiegeSailor/claude-plugins-marketplace/main/instructions.md`. If the web fetch tool fails, use curl in the shell.
```

### Local `CLAUDE.md`

Claude Code reads `~/.claude/CLAUDE.md` in every project on this machine, so that file holds only an import of the clone's copy, and an edit applies from the next session without a push:

```markdown
@~/Documents/GitHub/claude-plugins-marketplace/instructions.md
```

### Setup Script

A cloud session of Claude Code runs on Anthropic's machine, which has no `~/.claude/CLAUDE.md`, so put these lines in the **Setup script** of your own cloud environment, which runs before Claude Code starts:

```shell
mkdir -p ~/.claude
curl -fsSL https://raw.githubusercontent.com/SiegeSailor/claude-plugins-marketplace/main/instructions.md -o ~/.claude/CLAUDE.md
```

Anthropic snapshots the environment after the script runs and reuses that snapshot, so a later edit reaches cloud sessions only once the snapshot is rebuilt. Run `/context` in a cloud session to check that `/root/.claude/CLAUDE.md` is listed under the memory files.

## File Structure

The marketplace and the plugins it serves live in the same repository, because `.claude-plugin/marketplace.json` lists each plugin by a relative `source` path. [`instructions.md`](./instructions.md) is not part of any plugin, and [Instructions](#instructions) says how each Claude app reads it:

```plaintext
└── 📁 claude-plugins-marketplace
    └── 📁 .claude-plugin
        ├── marketplace.json
    ├── instructions.md
    └── 📁 plugins
        └── 📁 [plugin]
            └── 📁 .claude-plugin
                ├── plugin.json
            └── 📁 skills
                └── 📁 [skill]
                    └── SKILL.md
```

## License

This repository is released under the [MIT](./LICENSE.md) license.
