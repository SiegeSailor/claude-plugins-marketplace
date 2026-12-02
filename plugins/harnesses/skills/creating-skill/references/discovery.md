# Writing SKILL.md for Discovery

Part of `harnesses:creating-skill`, for the `SKILL.md` template and for how to name, describe, and size a skill so agents find it and read it.

## SKILL.md Structure

A `SKILL.md` starts with YAML front matter, at most 1024 characters in total, with 2 required fields. [The specification](https://agentskills.io/specification) lists every supported field:

| Field         | Rule                                                                                                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `description` | Third person, saying only when to use the skill and never what it does: starts with "Use when...", names specific symptoms, situations, and contexts, and stays under 500 characters if possible |
| `name`        | Letters, numbers, and hyphens only, named per [Descriptive Naming](#descriptive-naming)                                                                                                          |

> [!important]
> Never summarize the skill's process or workflow in the description. [Rich Description Field](#rich-description-field) explains why.

The body follows this template:

```markdown
---
name: <verb-ing>-<description>
description: Use when [specific triggering conditions and symptoms].
---

# Skill Name

What this is and its core principle, in 1-2 sentences.

## When to Use

[Small inline flowchart if the decision is not obvious]

The symptoms and use cases, and when not to use it.

## Core Pattern

Before-and-after code comparison, for techniques and patterns.

## Quick Reference

A table or list for scanning common operations.

## Implementation

Inline code for simple patterns, and a link to a file for heavy reference or reusable tools.

## Common Mistakes

What goes wrong, and the fixes.

## Real-World Impact

Concrete results, when there are any.
```

## Skill Discovery Optimization (SDO)

Future agents need to find your skill, and these 5 levers decide whether they do.

### Rich Description Field

Your agent reads the description to decide which skills to load for a task, so it has to answer "Should I read this skill right now?" Start it with "Use when..." and describe only the triggering conditions, never the skill's process or workflow.

Testing showed why: when a description summarizes the workflow, an agent may follow the description instead of reading the skill. A description saying "code review between tasks" made an agent do 1 review, even though the skill's flowchart clearly showed 2, spec compliance and then code quality. Changed to just "Use when executing implementation plans with independent tasks", with no workflow summary, the description let the agent read the flowchart and follow the 2-stage review. A description that summarizes the workflow creates a shortcut agents take, and the skill body becomes documentation they skip:

| Description                                                                              | Verdict                                                                    |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `Use when executing plans - dispatches subagent per task with code review between tasks` | Bad: summarizes the workflow, so agents may follow it instead of the skill |
| `Use for TDD - write test first, watch it fail, write minimal code, refactor`            | Bad: too much process detail                                               |
| `Use when executing implementation plans with independent tasks in the current session`  | Good: triggering conditions only, with no workflow summary                 |
| `Use when implementing any feature or bugfix, before writing implementation code`        | Good: triggering conditions only                                           |

The content of a good description follows these rules:

- **Describe the Problem**: Name the problem, such as race conditions or inconsistent behavior, not language-specific symptoms such as `setTimeout` or `sleep`
- **Keep Triggers Technology-Agnostic**: Unless the skill itself is technology-specific, and then make that explicit in the trigger
- **Use Concrete Triggers**: Name the symptoms and situations that signal the skill applies
- **Write in Third Person**: The description is injected into the system prompt

For example:

| Description                                                                             | Verdict                                                          |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `For async testing`                                                                     | Bad: too abstract and vague, with no when-to-use                 |
| `I can help you with async tests when they're flaky`                                    | Bad: first person                                                |
| `Use when tests use setTimeout/sleep and are flaky`                                     | Bad: names a technology the skill isn't specific to              |
| `Use when tests have race conditions, timing dependencies, or pass/fail inconsistently` | Good: starts with "Use when", describes the problem, no workflow |
| `Use when using React Router and handling authentication redirects`                     | Good: a technology-specific skill with an explicit trigger       |

### Keyword Coverage

Use the words an agent would search for:

| Keyword Type   | Examples                                            |
| -------------- | --------------------------------------------------- |
| Error messages | "Hook timed out", "ENOTEMPTY", "race condition"     |
| Symptoms       | "flaky", "hanging", "zombie", "pollution"           |
| Synonyms       | "timeout/hang/freeze", "cleanup/teardown/afterEach" |
| Tools          | Actual commands, library names, file types          |

### Descriptive Naming

Name a skill by the action it teaches or its core insight, in active voice with the verb first, following the pattern in [Naming Claude Files](../../../../conventions/skills/documenting/SKILL.md#naming-claude-files). A gerund describes the action you're taking, so it works well for processes:

| Good                      | Instead Of                   |
| ------------------------- | ---------------------------- |
| `condition-based-waiting` | `async-test-helpers`         |
| `creating-skill`          | `skill-creation`             |
| `flatten-with-flags`      | `data-structure-refactoring` |
| `root-cause-tracing`      | `debugging-techniques`       |
| `using-skills`            | `skill-usage`                |

### Token Efficiency

Getting-started and frequently referenced skills load into every conversation, so every token counts. Aim for these word counts:

| Skill Type                | Target                        |
| ------------------------- | ----------------------------- |
| Frequently loaded skills  | <200 words total              |
| Getting-started workflows | <150 words each               |
| Other skills              | <500 words, and still concise |

Never explain what is obvious from a command, include several examples of the same pattern, or repeat what a cross-referenced skill already says. Check the count with `wc`:

```shell
wc -w skills/path/SKILL.md
# getting-started workflows: aim for <150 each
# Other frequently-loaded: aim for <200 total
```

#### Moving Details to Tool Help

Point to `--help` rather than documenting every flag:

```shell
# Bad: Document all flags in SKILL.md
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# Good: Reference --help
search-conversations supports multiple modes and filters. Run --help for details.
```

#### Using Cross-References

Reference another skill rather than repeating its workflow:

```markdown
# Bad: Repeat workflow details

When searching, dispatch subagent with template...
[20 lines of repeated instructions]

# Good: Reference other skill

Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

#### Compressing Examples

Cut an example to the words that carry it:

```markdown
# Bad: Verbose example (42 words)

your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[Dispatch subagent with search query: "React Router authentication error handling 401"]

# Good: Minimal example (20 words)

Partner: "How did we handle auth errors in React Router?"
You: Searching...
[Dispatch subagent → synthesis]
```

### Cross-Referencing Other Skills

Point to another skill by name only, with an explicit requirement marker, so agents load it only when they need it:

| Reference                                                                                | Verdict                         |
| ---------------------------------------------------------------------------------------- | ------------------------------- |
| `**REQUIRED SUB-SKILL:** Use agent-skills:test-driven-development`                       | Good                            |
| `**REQUIRED BACKGROUND:** You MUST understand agent-skills:debugging-and-error-recovery` | Good                            |
| `See skills/testing/test-driven-development`                                             | Bad: unclear if required        |
| `@skills/testing/test-driven-development/SKILL.md`                                       | Bad: force-loads, burns context |

Never use an `@` link, because the syntax force-loads the file immediately and consumes 200k+ of context before you need it.
