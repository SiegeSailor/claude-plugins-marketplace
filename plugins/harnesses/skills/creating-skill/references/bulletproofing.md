# Bulletproofing Skills Against Rationalization

Part of `harnesses:creating-skill`, for discipline failures, where the agent knows the rule and skips it under pressure. Skills that enforce discipline, like TDD, have to resist rationalization, because agents are smart and find loopholes under pressure.

> [!important]
> For wrong-shaped output or omitted elements, prohibition-based bulletproofing backfires. Use the forms in [Match the Form to the Failure](../SKILL.md#match-the-form-to-the-failure) instead.

Understanding why persuasion techniques work helps you apply them systematically. [`persuasion-principles.md`](persuasion-principles.md) covers the research behind authority, commitment, scarcity, social proof, and unity (Cialdini, 2021; Meincke et al., 2025).

## Closing Every Loophole Explicitly

Stating the rule alone leaves room to negotiate:

```markdown
Write code before test? Delete it.
```

Forbid each specific workaround instead:

```markdown
Write code before test? Delete it. Start over.

**No exceptions:**

- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete
```

## Addressing Spirit vs Letter Arguments

State the foundational principle early, which cuts off the whole class of "I'm following the spirit" rationalizations:

```markdown
**Violating the letter of the rules is violating the spirit of the rules.**
```

## Building the Rationalization Table

Every excuse agents make in baseline testing, per [`testing-skills-with-subagents.md`](testing-skills-with-subagents.md), goes in the table:

```markdown
| Excuse                           | Reality                                                                 |
| -------------------------------- | ----------------------------------------------------------------------- |
| "Too simple to test"             | Simple code breaks. Test takes 30 seconds.                              |
| "I'll test after"                | Tests passing immediately prove nothing.                                |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
```

## Creating the Red Flags List

A red flags list makes it easy for agents to catch themselves rationalizing:

```markdown
## Red Flags - STOP and Start Over

- Code before test
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
```

## Describing the Violation Symptoms

Add the symptoms of being about to violate the rule to the description, per the discovery guidance in [`discovery.md`](discovery.md):

```yaml
description: use when implementing any feature or bugfix, before writing implementation code
```
