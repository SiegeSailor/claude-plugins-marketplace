---
name: creating-skill
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment.
---

# Creating Skill

Writing a skill is test-driven development applied to process documentation: write a pressure scenario, watch a subagent fail it without the skill, write the skill, watch the subagent comply, and close the loopholes it finds. If you didn't watch an agent fail without the skill, you don't know whether the skill teaches the right thing.

> [!important]
> Understand `agent-skills:test-driven-development` before using this skill. It defines the RED-GREEN-REFACTOR cycle that this skill adapts to documentation.

Personal skills live in the runtime's skills directory, `~/.claude/skills/` on Claude Code, and Codex, Copilot CLI, and Gemini CLI also read `~/.agents/skills/`. This skill complements Anthropic's official authoring guidance in [`references/anthropic-best-practices.md`](references/anthropic-best-practices.md).

## What a Skill Is

A skill is a reference guide for a proven technique, pattern, or tool that helps future agents find and apply it, never a narrative of how a problem was solved once. Each skill is 1 of 3 types:

| Type      | What It Is                                  | Examples                                        |
| --------- | ------------------------------------------- | ----------------------------------------------- |
| Pattern   | A way of thinking about problems            | `flatten-with-flags`, `test-invariants`         |
| Reference | API docs, syntax guides, tool documentation | Office docs                                     |
| Technique | A concrete method with steps to follow      | `condition-based-waiting`, `root-cause-tracing` |

## When to Create a Skill

Create a skill for a technique that wasn't obvious to you, that you would reference again across projects, that applies broadly, and that others would benefit from. Everything else belongs somewhere else:

| Case                                    | Put It In Instead                                                            |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| Mechanical constraints                  | Automation, such as a regex or a validation, keeping docs for judgment calls |
| One-off solutions                       | Nowhere                                                                      |
| Project-specific conventions            | The project's instructions file                                              |
| Standard practices documented elsewhere | The existing documentation                                                   |

## The Iron Law

No skill without a failing test first, for new skills and for edits to existing ones. A skill written before its test gets deleted and started over, and an edit made without a test is the same violation:

- **Delete Means Delete**: Don't keep untested changes around as "reference"
- **No Adapting Mid-Test**: Don't "adapt" the skill while running tests
- **No Small-Change Pass**: "Simple additions", "just adding a section", and "documentation updates" all need a failing test first

## TDD Mapping

Each TDD concept maps to a step in creating a skill:

| TDD Concept         | Skill Creation                                          |
| ------------------- | ------------------------------------------------------- |
| Test case           | Pressure scenario with a subagent                       |
| Production code     | The skill document, `SKILL.md`                          |
| Test fails (RED)    | Agent violates the rule without the skill, the baseline |
| Test passes (GREEN) | Agent complies with the skill present                   |
| Refactor            | Close loopholes while keeping compliance                |
| Write test first    | Run the baseline scenario before writing the skill      |
| Watch it fail       | Document the exact rationalizations the agent uses      |
| Minimal code        | Write the skill against those specific violations       |
| Watch it pass       | Verify the agent now complies                           |
| Refactor cycle      | Find new rationalizations, plug them, and verify again  |

## Running RED-GREEN-REFACTOR

Follow the TDD cycle in order for every skill:

1. RED: Run the pressure scenario with a subagent without the skill, and record its choices, its rationalizations word for word, and the pressures that triggered each violation. You must see what agents naturally do before writing the skill
2. GREEN: Write the skill against those specific rationalizations, with no extra content for hypothetical cases, then run the same scenarios with the skill until the agent complies
3. REFACTOR: When the agent finds a new rationalization, add an explicit counter and test again until the skill holds

The full method, covering pressure scenarios, pressure types, plugging holes, and meta-testing, is in [`references/testing-skills-with-subagents.md`](references/testing-skills-with-subagents.md).

### Micro-Testing Wording

Full pressure scenarios are the final gate, but each run is slow and expensive. Verify the wording first with micro-tests, which check wording but never replace pressure scenarios for discipline skills:

- **Always Include a No-Guidance Control**: When the control doesn't show the failure, there is nothing to fix, so stop rather than author the guidance
- **Read Every Flagged Match by Hand**: Score programmatically if you like, but template echoes and quoted counter-examples pass for hits, so automated counts overstate both failure and success
- **Run 5+ Reps per Variant**: A single sample lies
- **Take 1 Fresh-Context Sample per Call**: A raw API call, or a single-shot subagent without API access. The system prompt is the realistic context the guidance will live in, meaning the full skill or prompt template rather than the guidance alone, and the user message is a task that tempts the failure
- **Treat Variance as a Metric**: When guidance lands, reps converge on the same shape, so 5 interpretations across 5 reps means the wording isn't binding. Tighten the form before adding words

## Testing by Skill Type

Each skill type needs its own kind of test:

| Skill Type                                    | Examples                                                           | Test With                                                                                                      | Success Means                                          |
| --------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Discipline-enforcing (rules and requirements) | TDD, verification-before-completion, designing-before-coding       | Academic questions, pressure scenarios, and combined pressures such as time, sunk cost, and exhaustion         | The agent follows the rule under maximum pressure      |
| Pattern (mental models)                       | reducing-complexity, information-hiding                            | Recognition scenarios, application scenarios, and counter-examples of when not to apply it                     | The agent identifies when and how to apply the pattern |
| Reference (documentation and APIs)            | API documentation, command references, library guides              | Retrieval scenarios, application scenarios, and gap tests for common use cases                                 | The agent finds and correctly applies the information  |
| Technique (how-to guides)                     | condition-based-waiting, root-cause-tracing, defensive-programming | Application scenarios, variation scenarios for edge cases, and missing-information tests for gaps in the steps | The agent applies the technique to a new scenario      |

For a discipline skill, identify each rationalization the tests surface and add an explicit counter to it.

## Match the Form to the Failure

Classify the baseline failure before writing guidance, because the form that bulletproofs one failure type measurably backfires on another:

| Baseline Failure                                                                         | Right Form                                                                                                           | Wrong Form                                          |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Behavior should depend on a condition                                                    | Conditional keyed to an observable predicate ("if the brief exists, reference it")                                   | Unconditional rule + exemption clauses              |
| Complies, but output has the wrong shape (bloated prompt, buried verdict, restated spec) | Positive recipe or contract: state what the output is, its parts, in order                                           | Prohibition list ("don't restate", "never narrate") |
| Omits a required element from something they already produce                             | Structural: a required field or slot in the template they fill in                                                    | Prose reminders near the template                   |
| Skips or violates a rule under pressure (knows better, does it anyway)                   | Prohibition + rationalization table + red flags (see [`references/bulletproofing.md`](references/bulletproofing.md)) | Soft guidance ("prefer...", "consider...")          |

Prohibitions backfire on shaping problems because, under a competing incentive such as "make the prompt self-contained", agents negotiate with "don't X". In head-to-head wording tests on dispatch-prompt guidance, the prohibition arm produced clearly more of the unwanted content than the recipe arm, with fully separated distributions, and trended worse than even the no-guidance control. Micro-test your own case rather than assuming, but never reach for the prohibition by default; a recipe leaves nothing to negotiate, because the output either matches the stated shape or it doesn't. Whichever form you pick, follow these rules:

- **Exemption Clauses Don't Scope**: "This limit doesn't apply to code blocks" still suppresses code blocks. If part of the output must be exempt, restructure so the rule can't reach it
- **No Nuance Clauses**: "Don't X unless it matters" reopens the negotiation, and appending a single nuance clause to a winning recipe took it from consistent to noisy in the same wording tests. Express a real exception as its own conditional on an observable predicate

When the baseline failure is a discipline failure, read [`references/bulletproofing.md`](references/bulletproofing.md) before writing the guidance: closing loopholes, the spirit-vs-letter line, the rationalization table, and the red flags list.

## Writing SKILL.md

A skill's `description` says only when to use it, meaning its triggering conditions and symptoms, starting with "Use when...". It never summarizes the skill's workflow, because an agent that reads a workflow summary follows the summary instead of reading the skill.

When you write or change a skill's front matter, name, or description, or need to cut its size, read [`references/discovery.md`](references/discovery.md) for the `SKILL.md` template, the description and keyword guidance, naming, token budgets, and cross-referencing other skills. When you add or change a flowchart, read [`references/flowcharts.md`](references/flowcharts.md) first for when a flowchart earns its place, the graphviz conventions, and how to render one.

## Laying Out Files

All skills share 1 flat, searchable namespace, with 1 folder per skill:

```plaintext
└── 📁 skills
    └── 📁 [skill]
        ├── SKILL.md
        └── [supporting-file].*
```

Keep principles, concepts, code patterns under 50 lines, and everything else inline in `SKILL.md`, and add a supporting file only when the skill needs one:

| Layout               | Use When                                                              | Example                                                                                                                                                                |
| -------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Self-contained       | All content fits, with no heavy reference                             | `defense-in-depth`, with everything in `SKILL.md`                                                                                                                      |
| With heavy reference | Reference material is over 100 lines, such as API docs or full syntax | `pptx`, with the overview and workflows in `SKILL.md`, 600 lines of API reference in `pptxgenjs.md`, 500 lines of XML structure in `ooxml.md`, and tools in `scripts/` |
| With a reusable tool | The tool is reusable code, such as scripts, utilities, or templates   | `condition-based-waiting`, with the overview and patterns in `SKILL.md` and working helpers to adapt in `example.ts`                                                   |

Invoke bundled scripts through their interpreter in the prose, as in `bash scripts/tool.sh` or `node scripts/tool.js`, never by bare path, because some plugin packagers strip executable bits and a bare `scripts/tool.sh` then fails with `Permission denied`.

## Writing Code Examples

A single excellent example beats many mediocre ones, so write 1 in the language that fits the technique:

| Technique          | Language              |
| ------------------ | --------------------- |
| Data processing    | Python                |
| System debugging   | Shell or Python       |
| Testing techniques | TypeScript/JavaScript |

A good example is complete and runnable, comes from a real scenario, shows the pattern clearly, explains the why in its comments, and is ready to adapt rather than a generic template. Never implement it in 5+ languages, write a fill-in-the-blank template, or contrive one; porting is easy, so 1 great example is enough.

## Avoiding Anti-Patterns

These patterns make a skill harder to find, read, or reuse:

| Anti-Pattern            | Example                                                      | Why It Fails                         |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------ |
| Code in flowcharts      | `step1 [label="import fs"]; step2 [label="read file"];`      | Can't copy-paste, hard to read       |
| Generic labels          | helper1, helper2, step3, pattern4                            | Labels should have semantic meaning  |
| Multi-language dilution | example-js.js, example-py.py, example-go.go                  | Mediocre quality, maintenance burden |
| Narrative example       | "In session 2025-10-03, we found empty projectDir caused..." | Too specific, not reusable           |

## Deploying a Skill

Finish each skill before starting the next one. Deploying an untested skill is deploying untested code.

> [!important]
> Never batch several skills without testing each, move on before the current skill is verified, or skip testing because batching seems more efficient.

Create a task for each item below, phase by phase.

### RED Phase

Write the failing test first:

1. Create pressure scenarios, with 3+ combined pressures for discipline skills
2. Run the scenarios without the skill and record the baseline behavior word for word
3. Identify the patterns in the rationalizations and failures

### GREEN Phase

Write the minimal skill, and check it against each item:

- The name uses only letters, numbers, and hyphens, and follows [Naming Claude Files](../../../conventions/skills/documenting/SKILL.md#naming-claude-files)
- The YAML front matter has the required `name` and `description` fields, at most 1024 characters, per the [specification](https://agentskills.io/specification)
- The description starts with "Use when...", names specific triggers and symptoms, and is written in third person
- Keywords for search, such as errors, symptoms, and tools, run throughout
- The overview states the core principle clearly
- The skill addresses the specific baseline failures from the RED phase
- The guidance form matches the failure type, per [Match the Form to the Failure](#match-the-form-to-the-failure)
- Behavior-shaping wording is micro-tested against a no-guidance control, with 5+ reps and every flagged match read by hand, which pure reference skills skip
- Code is inline or linked to a separate file
- There is a single excellent example, not a multi-language set
- The scenarios now pass with the skill

### REFACTOR Phase

Close the loopholes, and test again until the skill holds:

- Identify the new rationalizations from testing
- Add an explicit counter for each, in a discipline skill
- Build the rationalization table from every test iteration
- Create the red flags list

### Quality Checks

Check the finished skill for:

- A small flowchart only where a decision is not obvious
- A quick reference table
- A common mistakes section
- No narrative storytelling
- Supporting files only for tools or heavy reference

### Deployment

Commit the skill, push it to your fork if one is configured, and consider contributing it back through a pull request when it is broadly useful.

## Helping Agents Find the Skill

Future agents find a skill in this order, so put searchable terms early and often:

1. Encounter a problem, such as "tests are flaky"
2. Search the skills by grepping descriptions and browsing categories
3. Find the skill whose description matches
4. Scan the overview to decide whether it is relevant
5. Read the patterns in the quick reference table
6. Load the example only when implementing

## Red Flags

Every one of these thoughts has the same answer, test before deploying:

| Thought                        | Reality                                                                   |
| ------------------------------ | ------------------------------------------------------------------------- |
| "Academic review is enough"    | Reading is not using. Test application scenarios                          |
| "I'll test if problems emerge" | Problems mean agents can't use the skill. Test before deploying           |
| "I'm confident it's good"      | Overconfidence guarantees issues. Test anyway                             |
| "It's just a reference"        | References can have gaps and unclear sections. Test retrieval             |
| "No time to test"              | An untested skill wastes more time fixing it later                        |
| "Skill is obviously clear"     | Clear to you is not clear to other agents. Test it                        |
| "Testing is overkill"          | Untested skills always have issues, and 15 minutes of testing saves hours |
| "Too tedious to test"          | Testing is less tedious than debugging a bad skill in production          |
