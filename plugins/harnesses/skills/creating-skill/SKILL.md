---
name: creating-skill
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
---

# Write Skills

**Writing skills IS Test-Driven Development applied to process documentation.**

**Personal skills live in your runtime's skills directory** (`~/.claude/skills/` on Claude Code). Codex, Copilot CLI, and Gemini CLI all also recognize `~/.agents/skills/` as a cross-runtime alias.

You write test cases (pressure scenarios with subagents), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes).

**Core principle:** If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing.

**REQUIRED BACKGROUND:** You MUST understand agent-skills:test-driven-development before using this skill. That skill defines the fundamental RED-GREEN-REFACTOR cycle. This skill adapts TDD to documentation.

**Official guidance:** For Anthropic's official skill authoring best practices, see [references/anthropic-best-practices.md](references/anthropic-best-practices.md). This document provides additional patterns and guidelines that complement the TDD-focused approach in this skill.

## What Is a Skill?

A **skill** is a reference guide for proven techniques, patterns, or tools. Skills help future agents find and apply effective approaches.

**Skills are:** Reusable techniques, patterns, tools, reference guides

**Skills are NOT:** Narratives about how you solved a problem once

## TDD Mapping for Skills

Each TDD concept maps to a step in creating a skill:

| TDD Concept             | Skill Creation                                   |
| ----------------------- | ------------------------------------------------ |
| **Test case**           | Pressure scenario with subagent                  |
| **Production code**     | Skill document (SKILL.md)                        |
| **Test fails (RED)**    | Agent violates rule without skill (baseline)     |
| **Test passes (GREEN)** | Agent complies with skill present                |
| **Refactor**            | Close loopholes while maintaining compliance     |
| **Write test first**    | Run baseline scenario BEFORE writing skill       |
| **Watch it fail**       | Document exact rationalizations agent uses       |
| **Minimal code**        | Write skill addressing those specific violations |
| **Watch it pass**       | Verify agent now complies                        |
| **Refactor cycle**      | Find new rationalizations → plug → re-verify     |

The entire skill creation process follows RED-GREEN-REFACTOR.

## When to Create a Skill

Create a skill only for a technique worth reusing, and leave the rest to instructions files or automation.

**Create When:**

- Others would benefit
- Pattern applies broadly (not project-specific)
- Technique wasn't intuitively obvious to you
- You'd reference this again across projects

**Don't Create For:**

- Mechanical constraints (if it's enforceable with regex/validation, automate it—save documentation for judgment calls)
- One-off solutions
- Project-specific conventions (put in your instructions file)
- Standard practices well-documented elsewhere

## Skill Types

Each skill is 1 of 3 types:

| Type      | What It Is                                  | Examples                                        |
| --------- | ------------------------------------------- | ----------------------------------------------- |
| Pattern   | Way of thinking about problems              | `flatten-with-flags`, `test-invariants`         |
| Reference | API docs, syntax guides, tool documentation | Office docs                                     |
| Technique | Concrete method with steps to follow        | `condition-based-waiting`, `root-cause-tracing` |

## Directory Structure

Each skill gets its own folder with a required `SKILL.md`, plus supporting files only if needed:

```plaintext
└── 📁 skills
    └── 📁 [skill]
        ├── SKILL.md
        └── [supporting-file].*
```

**Flat namespace** - all skills in one searchable namespace

**Separate Files For:**

- **Heavy Reference**: API docs and comprehensive syntax, 100+ lines
- **Reusable Tools**: Scripts, utilities, templates

**Keep Inline:**

- Code patterns (< 50 lines)
- Principles and concepts
- Everything else

## Writing SKILL.md

A skill's `description` says only when to use it: triggering conditions and symptoms, starting with "Use when...". It never summarizes the skill's workflow, because an agent that reads a workflow summary follows it instead of reading the skill.

When you write or change a skill's frontmatter, name or description, or need to cut its size, read [references/discovery.md](references/discovery.md): the SKILL.md template, description and keyword guidance, naming, token budgets, and cross-referencing other skills.

## Flowcharts

When you add or change a flowchart in a skill, read [references/flowcharts.md](references/flowcharts.md) first: when a flowchart earns its place, the graphviz conventions, and how to render one.

## Code Examples

A single excellent example beats many mediocre ones. Choose the most relevant language:

| Technique          | Language              |
| ------------------ | --------------------- |
| Data processing    | Python                |
| System debugging   | Shell/Python          |
| Testing techniques | TypeScript/JavaScript |

**Good Example:**

- Complete and runnable
- From real scenario
- Ready to adapt (not generic template)
- Shows pattern clearly
- Well-commented explaining WHY

**Don't:**

- Create fill-in-the-blank templates
- Implement in 5+ languages
- Write contrived examples

You're good at porting - a single great example is enough.

## File Organization

Pick the layout that matches how much the skill carries.

### Self-Contained Skill

Use when all content fits and no heavy reference is needed, with everything inline in `SKILL.md`:

```plaintext
└── 📁 defense-in-depth
    └── SKILL.md
```

### Skill with Reusable Tool

Use when the tool is reusable code, not just narrative. `SKILL.md` holds the overview and patterns, and `example.ts` holds working helpers to adapt:

```plaintext
└── 📁 condition-based-waiting
    ├── SKILL.md
    └── example.ts
```

### Skill with Heavy Reference

Use when reference material is too large for inline. `SKILL.md` holds the overview and workflows, `pptxgenjs.md` holds 600 lines of API reference, `ooxml.md` holds 500 lines of XML structure, and `scripts` holds executable tools:

```plaintext
└── 📁 pptx
    ├── SKILL.md
    ├── ooxml.md
    ├── pptxgenjs.md
    └── 📁 scripts
```

Invoke bundled scripts through their interpreter in the prose (`bash scripts/tool.sh`, `node scripts/tool.js`), never by bare path: some harness plugin packagers strip executable bits, and a bare `scripts/tool.sh` fails there with `Permission denied`.

## The Iron Law (Same as TDD)

This applies to NEW skills AND EDITS to existing skills:

```plaintext
NO SKILL WITHOUT A FAILING TEST FIRST
```

Write skill before testing? Delete it. Start over.

Edit skill without testing? Same violation.

**No Exceptions:**

- Not for "simple additions"
- Not for "just adding a section"
- Not for "documentation updates"
- Don't keep untested changes as "reference"
- Don't "adapt" while running tests
- Delete means delete

**REQUIRED BACKGROUND:** The agent-skills:test-driven-development skill explains why this matters. Same principles apply to documentation.

## Testing All Skill Types

Different skill types need different test approaches.

### Discipline-Enforcing Skills (Rules/Requirements)

**Examples:** TDD, verification-before-completion, designing-before-coding

**Test With:**

| Test                        | What It Checks                |
| --------------------------- | ----------------------------- |
| Academic questions          | Do they understand the rules? |
| Multiple pressures combined | Time + sunk cost + exhaustion |
| Pressure scenarios          | Do they comply under stress?  |

Identify rationalizations and add explicit counters.

**Success criteria:** Agent follows rule under maximum pressure

### Technique Skills (How-To Guides)

**Examples:** condition-based-waiting, root-cause-tracing, defensive-programming

**Test With:**

| Test                      | What It Checks                          |
| ------------------------- | --------------------------------------- |
| Application scenarios     | Can they apply the technique correctly? |
| Missing information tests | Do instructions have gaps?              |
| Variation scenarios       | Do they handle edge cases?              |

**Success criteria:** Agent successfully applies technique to new scenario

### Pattern Skills (Mental Models)

**Examples:** reducing-complexity, information-hiding concepts

**Test With:**

| Test                  | What It Checks                          |
| --------------------- | --------------------------------------- |
| Application scenarios | Can they use the mental model?          |
| Counter-examples      | Do they know when NOT to apply?         |
| Recognition scenarios | Do they recognize when pattern applies? |

**Success criteria:** Agent correctly identifies when/how to apply pattern

### Reference Skills (Documentation/APIs)

**Examples:** API documentation, command references, library guides

**Test With:**

| Test                  | What It Checks                          |
| --------------------- | --------------------------------------- |
| Application scenarios | Can they use what they found correctly? |
| Gap testing           | Are common use cases covered?           |
| Retrieval scenarios   | Can they find the right information?    |

**Success criteria:** Agent finds and correctly applies reference information

## Common Rationalizations for Skipping Testing

Every excuse for skipping tests has the same answer:

| Excuse                         | Reality                                                         |
| ------------------------------ | --------------------------------------------------------------- |
| "Academic review is enough"    | Reading ≠ using. Test application scenarios                     |
| "I'll test if problems emerge" | Problems = agents can't use skill. Test BEFORE deploying        |
| "I'm confident it's good"      | Overconfidence guarantees issues. Test anyway                   |
| "It's just a reference"        | References can have gaps, unclear sections. Test retrieval      |
| "No time to test"              | Deploying untested skill wastes more time fixing it later       |
| "Skill is obviously clear"     | Clear to you ≠ clear to other agents. Test it                   |
| "Testing is overkill"          | Untested skills have issues. Always. 15 min testing saves hours |
| "Too tedious to test"          | Testing is less tedious than debugging bad skill in production  |

**All of these mean: Test before deploying. No exceptions.**

## Match the Form to the Failure

Before writing guidance, classify the baseline failure. The form that bulletproofs one failure type measurably backfires on another:

| Baseline Failure                                                                         | Right Form                                                                                                         | Wrong Form                                          |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| Behavior should depend on a condition                                                    | Conditional keyed to an observable predicate ("if the brief exists, reference it")                                 | Unconditional rule + exemption clauses              |
| Complies, but output has the wrong shape (bloated prompt, buried verdict, restated spec) | Positive recipe or contract: state what the output IS — its parts, in order                                        | Prohibition list ("don't restate", "never narrate") |
| Omits a required element from something they already produce                             | Structural: REQUIRED field or slot in the template they fill in                                                    | Prose reminders near the template                   |
| Skips/violates a rule under pressure (knows better, does it anyway)                      | Prohibition + rationalization table + red flags (see [references/bulletproofing.md](references/bulletproofing.md)) | Soft guidance ("prefer...", "consider...")          |

**Why prohibitions backfire on shaping problems:** under a competing incentive ("make the prompt self-contained"), agents negotiate with "don't X". In head-to-head wording tests on dispatch-prompt guidance, the prohibition arm produced clearly more of the unwanted content than the recipe arm (fully separated distributions), and trended worse than even the no-guidance control — micro-test your own case rather than assuming, but never reach for the prohibition by default. A recipe leaves nothing to negotiate: the output matches the stated shape or it doesn't.

**Rules for Whichever Form You Pick:**

- **Exemption Clauses Don't Scope**: "This limit doesn't apply to code blocks" still suppresses code blocks. If part of the output must be exempt, restructure so the rule can't reach it
- **No Nuance Clauses**: "Don't X unless it matters" reopens the negotiation — appending a single nuance clause to a winning recipe degraded it from consistent to noisy in the same wording tests. Express a real exception as its own conditional on an observable predicate

## Bulletproofing Against Rationalization

When the baseline failure is a discipline failure, read [references/bulletproofing.md](references/bulletproofing.md) before you write the guidance: closing loopholes, the spirit-vs-letter line, the rationalization table, and the red-flags list.

## RED-GREEN-REFACTOR for Skills

Follow the TDD cycle.

### RED: Write Failing Test (Baseline)

Run pressure scenario with subagent WITHOUT the skill. Document exact behavior:

- What choices did they make?
- What rationalizations did they use (verbatim)?
- Which pressures triggered violations?

This is "watch the test fail" - you must see what agents naturally do before writing the skill.

### GREEN: Write Minimal Skill

Write skill that addresses those specific rationalizations. Don't add extra content for hypothetical cases.

Run same scenarios WITH skill. Agent should now comply.

### REFACTOR: Close Loopholes

Agent found new rationalization? Add explicit counter. Re-test until bulletproof.

### Micro-Test Wording Before Full Scenarios

Full pressure-scenario runs are the final gate, but they are slow and expensive per iteration. Verify the wording itself first with micro-tests:

1. **One Fresh-Context Sample per Call**: A raw API call, or a single-shot subagent if you don't have API access. System prompt = the realistic context the guidance will live in (the full skill or prompt template, not the guidance in isolation); user message = a task that tempts the failure
2. **Always Include a No-Guidance Control**: If the control doesn't exhibit the failure, there is nothing to fix — stop, don't author the guidance
3. **5+ Reps per Variant**: Single samples lie
4. **Manually Read Every Flagged Match**: Score programmatically if you like, but template echoes and quoted counter-examples masquerade as hits; automated counts alone overstate both failure and success
5. **Variance Is a Metric**: When guidance lands, reps converge on the same shape. 5 different interpretations across 5 reps means the wording isn't binding — tighten the form before adding words

Micro-tests verify wording; they do not replace pressure scenarios for discipline skills.

**Testing methodology:** See [references/testing-skills-with-subagents.md](references/testing-skills-with-subagents.md) for the complete testing methodology:

- How to write pressure scenarios
- Meta-testing techniques
- Plugging holes systematically
- Pressure types (time, sunk cost, authority, exhaustion)

## Anti-Patterns

Avoid these 4 anti-patterns:

| Anti-Pattern            | Example                                                      | Why Bad                              |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------ |
| Code in Flowcharts      | `step1 [label="import fs"]; step2 [label="read file"];`      | Can't copy-paste, hard to read       |
| Generic Labels          | helper1, helper2, step3, pattern4                            | Labels should have semantic meaning  |
| Multi-Language Dilution | example-js.js, example-py.py, example-go.go                  | Mediocre quality, maintenance burden |
| Narrative Example       | "In session 2025-10-03, we found empty projectDir caused..." | Too specific, not reusable           |

## STOP: Before Moving to Next Skill

**After writing ANY skill, you MUST STOP and complete the deployment process.**

**Do NOT:**

- Create multiple skills in batch without testing each
- Move to next skill before current one is verified
- Skip testing because "batching is more efficient"

**The deployment checklist below is MANDATORY for EACH skill.**

Deploying untested skills = deploying untested code. It's a violation of quality standards.

## Skill Creation Checklist (TDD Adapted)

**IMPORTANT: Create a todo for EACH checklist item below.**

**RED Phase - Write Failing Test:**

- [ ] Create pressure scenarios (3+ combined pressures for discipline skills)
- [ ] Run scenarios WITHOUT skill - document baseline behavior verbatim
- [ ] Identify patterns in rationalizations/failures

**GREEN Phase - Write Minimal Skill:**

- [ ] Name uses only letters, numbers, hyphens (no parentheses/special chars)
- [ ] YAML frontmatter with required `name` and `description` fields (max 1024 chars; see [spec](https://agentskills.io/specification))
- [ ] Description starts with "Use when..." and includes specific triggers/symptoms
- [ ] Description written in third person
- [ ] Keywords throughout for search (errors, symptoms, tools)
- [ ] Clear overview with core principle
- [ ] Address specific baseline failures identified in RED
- [ ] Guidance form matches the failure type (see [Match the Form to the Failure](#match-the-form-to-the-failure))
- [ ] For behavior-shaping guidance: wording micro-tested against a no-guidance control (5+ reps, every flagged match read manually) — N/A for pure reference skills
- [ ] Code inline OR link to separate file
- [ ] A single excellent example (not multi-language)
- [ ] Run scenarios WITH skill - verify agents now comply

**REFACTOR Phase - Close Loopholes:**

- [ ] Identify NEW rationalizations from testing
- [ ] Add explicit counters (if discipline skill)
- [ ] Build rationalization table from all test iterations
- [ ] Create red flags list
- [ ] Re-test until bulletproof

**Quality Checks:**

- [ ] Small flowchart only if decision non-obvious
- [ ] Quick reference table
- [ ] Common mistakes section
- [ ] No narrative storytelling
- [ ] Supporting files only for tools or heavy reference

**Deployment:**

- [ ] Commit skill to git and push to your fork (if configured)
- [ ] Consider contributing back via PR (if broadly useful)

## Discovery Workflow

How future agents find your skill:

1. **Encounters Problem** ("tests are flaky")
2. **Searches Skills** (greps descriptions, browses categories)
3. **Finds SKILL** (description matches)
4. **Scans Overview** (is this relevant?)
5. **Reads Patterns** (quick reference table)
6. **Loads Example** (only when implementing)

**Optimize for this flow** - put searchable terms early and often.
