# Claude Plugins Marketplace

Personal [Claude Code](https://claude.com/claude-code) plugins, published as a marketplace.

## Install

Add the marketplace to make every plugin in [Plugins](#plugins) available, then install a plugin to enable its skills in the session:

```shell
/plugin marketplace add SiegeSailor/claude-plugins-marketplace
/plugin install conventions@siegesailor
```

## Plugins

Each plugin lives in its own folder under `plugins/`:

- [`conventions`](./plugins/conventions/): Follow shared conventions for best practices in a human-readable way
- [`harnesses`](./plugins/harnesses/): Write and pressure-test the skills that shape how Claude works, adapted from [Superpowers](https://github.com/obra/superpowers) under its [MIT](./plugins/harnesses/skills/creating-skill/LICENSE.md) license

## File Structure

The marketplace and the plugins it serves live in the same repository, because `.claude-plugin/marketplace.json` lists each plugin by a relative `source` path. [`instructions.md`](./instructions.md) is not part of any plugin, and holds the personal instructions my Claude apps read by URL:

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

## Adding a Plugin

Name the plugin and its skills by the patterns in [Naming Claude Files](./plugins/conventions/skills/documenting/SKILL.md#naming-claude-files), then follow these steps:

1. Create `plugins/[plugin]/.claude-plugin/plugin.json` with `name`, `version`, and `description`
2. Add each skill as `plugins/[plugin]/skills/[skill]/SKILL.md` with `name` and `description` front matter, where the description states **when** to use the skill, not what it does
3. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/[plugin]"`
4. Record it in [Plugins](#plugins)

## License

This repository is released under the [MIT](./LICENSE.md) license.
