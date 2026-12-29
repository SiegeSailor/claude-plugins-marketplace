---
name: documenting
description: Use whenever writing, editing, or reviewing a Markdown document, such as a README.md, CONTRIBUTING.md, CLAUDE.md, or a skill, and when naming an agent, plugin, rule, or skill, in any repository without its own documentation skill, such as `standards:documenting`. Takes priority over general skills such as `agent-skills:documentation-and-adrs`.
---

# Documenting

Documentation is all about explicating the facts in a human-readable way following consistent styles, and reducing the repeated contents across documents by referencing the facts by links. Every document has 1 audience and 1 purpose, which its name says, so a fact is written where its reader looks for it:

| Document               | Audience | Purpose                             |
| ---------------------- | -------- | ----------------------------------- |
| `.claude/rules/*.md`   | Agent    | What are the relevant rules?        |
| `**/skills/*/SKILL.md` | Agent    | What can I reuse deterministically? |
| `**/CLAUDE.md`         | Agent    | What must I follow for this scope?  |
| `**/CONTRIBUTING.md`   | Human    | How do I work on this scope?        |
| `**/README.md`         | Human    | What is the scope about?            |
| `AGENTS.md`            | Agent    | Everything                          |
| `CLAUDE.md`            | Agent    | What must I follow?                 |
| `CONTRIBUTING.md`      | Human    | How do I contribute?                |
| `README.md`            | Human    | What is this?                       |

> [!important]
> When the repository states its own documentation rules in `CLAUDE.md` or `.claude/rules/*.md`, those rules win over this skill.

> [!important]
> When an agent is about to edit, it can ignore documents that target humans, but still needs to edit the document in a human-readable way. An agent only needs to read and update the documents that target humans when a content is about the human-readable content itself (see **Purpose** above).

## Before Documenting

If a fact belongs to multiple documents across scopes, move it to `.claude/rules/*.md` and link to it from the other documents. If a fact is shared within a scope's documents, state it in that scope's `CLAUDE.md`, which Claude discovers recursively, and have the other documents link to it. Before adding a paragraph anywhere, check that it is not already written down, and make sure it never contradicts another document:

```shell
grep -rn "<phrase>" --include="*.md"
```

## Naming Claude Files

Name each agent, plugin, rule, and skill by its pattern below, so its name tells what it is:

| File   | Pattern                                     | Example                          |
| ------ | ------------------------------------------- | -------------------------------- |
| Agent  | `<singular_noun>`                           | `reviewer`                       |
| Plugin | `<plural_noun>`                             | `conventions`                    |
| Rule   | `<singular_noun>`                           | `security`                       |
| Skill  | `<verb-ing>` with optional `-<description>` | `committing`, `updating-website` |

## List File Structure

When listing the file structure, use the following format to show the hierarchy and the files that matter:

- **Folders**: Use `📁` followed by a space and the folder name
- **Files**: Use the full filename if unique, or regex pattern if not unique, e.g., `[name].md` or `[script].(sh|py)`
- **Indentation**: Use indentation to show the hierarchy
- **Symbols**: Use `└──` for every folder and for the last line of the tree, and `├──` for every other file

```plaintext
└── 📁 plugins
    └── 📁 conventions
        └── 📁 .claude-plugin
            ├── plugin.json
        └── 📁 skills
            └── 📁 committing
                ├── SKILL.md
                ├── [name].md
                ├── [script].(sh|py)
            └── 📁 documenting
                └── SKILL.md
```

## Writing Style

Follow these styles strictly, and prompt the user if any of them conflicts with the content you are writing:

- **Adopt GitHub Markdown**: Use GitHub Markdown syntax, e.g., `> [!important]`
- **Apply Title Case for Headings**: Headings, table headers, and list headers are always in title case
- **Avoid Newlines**: Only use a newline to separate paragraphs; let text wrap naturally
- **Comply with Terminology**: Use consistent terms across documents
- **Fence Code Blocks**: Tag code blocks with the correct language, e.g., `shell` for terminal commands
- **Follow Heading Patterns**: Same pattern for headers in a list or a table, e.g., Do Foo, Amazing Bar
- **Format Items**: Use a table only when 3 or more items share 2 or more short attributes and every raw row fits in 120 characters, a list otherwise
- **Give Minimum Context**: For heading level 1, 2, and 3, give at least 1 sentence of context after the title
- **Link with Relative Paths**: Write relative links when linking to another file, and check that each 1 resolves
- **Mention File Location**: State what the filename and location are when it matters
- **Order Alphabetically**: Lists, tables, and ordered content should follow alphabetical order when applicable
- **State Only the Necessary**: No summary of what the document just said, no conclusion, and no restating a heading
- **Use Actual Numbers**: Use actual numbers instead of words like three, five, e.g., 2 dogs, 7 birds
- **Use Backticks for URLs**: Write a bare URL as `https://example.com`, and link it when it has link text. No raw HTML
- **Use Colons for Items**: Use a colon at the end of a description if the next line is a list, table, or code block
- **Use Double Quotes**: Use double quotes when applicable
- **Use Periods only for Paragraphs**: Headings, lists, and tables do not end with a period
- **Write Short**: Write documents in the length that can be finished within 1 minute unless it is a list/table of items

> [!important]
> This file itself is the example of the documentation style. Ensure all documents look similar to this.
