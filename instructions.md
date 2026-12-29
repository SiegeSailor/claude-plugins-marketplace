# Instructions

These are my personal instructions for Claude in every project, which Chat, Cowork, and Claude Code all read from this file.

## Preferences

Follow each preference below in every reply and task:

- **Attribution**: Never add "🤖 Generated with Claude Code" under any circumstance
- **Personal Information**: When my personal information comes up, including profile, income, history, and insurance, update [`vault-secrets`](https://github.com/SiegeSailor/vault-secrets) accordingly
- **Recommendations**: Before recommending a skill, plugin, or connector, read my account, Desktop, and Claude Code setup, and make sure it doesn't conflict with any other skill, plugin, or connector
- **Reply Endings**: Put risks and skipped items before any blocking question, so the question comes last
- **Reply Style**: Always follow the `attention-span:attention-kind` skill, starting with the first reply. Unless that style is already loaded, open `https://raw.githubusercontent.com/alexgreensh/attention-span/main/output-styles/attention-kind.md` before the first reply in each conversation and use it as my reply style. If it can't be opened, start with the answer, keep it short and in plain English, and never drop a warning
- **Tests**: Follow the repository's own test rules. Without any, write a failing test first for a bug fix, and 1 small test for other new logic
