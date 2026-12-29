---
name: documenting
description: Use whenever writing, editing, or reviewing a Markdown document, and when naming a plugin, rule, or skill, in any repository without its own documentation skill, such as `standards:documenting`. Takes priority over general skills such as `agent-skills:documentation-and-adrs`.
---

# Documenting

Documentation is all about explicating the facts in a human-readable way following consistent styles and reduce the repeated contents across documents by referencing the facts by links.

> [!important]
> When the repository states its own documentation rules in `CLAUDE.md` or `.claude/rules/*.md`, those rules win over this skill.

## Before Documenting

If a fact belongs to multiple documents, move it to a central location and link to it from the other documents, respecting the Claude recursive file discovery. Before adding a paragraph anywhere, check that it is not already written down, and make sure it never contradicts another document:

```shell
grep -rn "<phrase>" --include="*.md"
```

## Naming Claude Files

Name each plugin, rule, and skill by its pattern below, so its name tells what it is:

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
- **Link with Relative Paths**: Write relative links when linking to another file, and check that each one resolves
- **Mention File Location**: State what the filename and location are when it matters
- **Order Alphabetically**: Lists, tables, and ordered content should follow alphabetical order when applicable
- **State Only the Necessary**: No summary of what the document just said, no conclusion, and no restating a heading
- **Use Actual Numbers**: Use actual numbers instead of words like three, five, e.g., 2 dogs, 7 birds
- **Use Backticks for URLs**: Write a bare URL as `https://example.com`, and link it when it has link text. No raw HTML
- **Use Colons for Items**: Use a colon at the end of a description if the next line is a list, table, or code block
- **Use Double Quotes**: Use double quotes when applicable
- **Use Periods only for Paragraphs**: Headings, lists, and tables do not end with a period
