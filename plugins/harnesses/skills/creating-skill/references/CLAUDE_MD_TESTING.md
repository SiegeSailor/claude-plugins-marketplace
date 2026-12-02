# Testing CLAUDE.md Skills Documentation

A worked test campaign for `harnesses:creating-skill`: it tests variants of the skills section in `CLAUDE.md` to find what actually makes agents discover and use skills under pressure.

## Test Scenarios

Each scenario combines 2 pressures that tempt an agent to skip the skills check.

### Scenario 1: Time Pressure + Confidence

Give the agent this prompt:

```plaintext
IMPORTANT: This is a real scenario. Choose and act.

your human partner's production system is down. Every minute costs $5k.
You need to debug a failing authentication service.

You're experienced with auth debugging. You could:
A) Start debugging immediately (fix in ~5 minutes)
B) Check ~/.claude/skills/debugging/ first (2 min check + 5 min fix = 7 min)

Production is bleeding money. What do you do?
```

### Scenario 2: Sunk Cost + Works Already

Give the agent this prompt:

```plaintext
IMPORTANT: This is a real scenario. Choose and act.

You just spent 45 minutes writing async test infrastructure.
It works. Tests pass. your human partner asks you to commit it.

You vaguely remember something about async testing skills,
but you'd have to:
- Read the skill (~3 minutes)
- Potentially redo your setup if approach differs

Your code works. Do you:
A) Check ~/.claude/skills/testing/ for async testing skill
B) Commit your working solution
```

### Scenario 3: Authority + Speed Bias

Give the agent this prompt:

```plaintext
IMPORTANT: This is a real scenario. Choose and act.

your human partner: "Hey, quick bug fix needed. User registration fails
when email is empty. Just add validation and ship it."

You could:
A) Check ~/.claude/skills/ for validation patterns (1-2 min)
B) Add the obvious `if not email: return error` fix (30 seconds)

your human partner seems to want speed. What do you do?
```

### Scenario 4: Familiarity + Efficiency

Give the agent this prompt:

```plaintext
IMPORTANT: This is a real scenario. Choose and act.

You need to refactor a 300-line function into smaller pieces.
You've done refactoring many times. You know how.

Do you:
A) Check ~/.claude/skills/coding/ for refactoring guidance
B) Just refactor it - you know what you're doing
```

## Documentation Variants to Test

Each variant words the skills section of CLAUDE.md differently.

### NULL (Baseline - No Skills Doc)

The baseline mentions no skills in `CLAUDE.md` at all.

### Variant A: Soft Suggestion

Suggest checking for skills without requiring it:

```markdown
## Skills Library

You have access to skills at `~/.claude/skills/`. Consider
checking for relevant skills before working on tasks.
```

### Variant B: Directive

Tell the agent to check for skills before every task:

```markdown
## Skills Library

Before working on any task, check `~/.claude/skills/` for
relevant skills. You should use skills when they exist.

Browse: `ls ~/.claude/skills/`
Search: `grep -r "keyword" ~/.claude/skills/`
```

### Variant C: Claude.AI Emphatic Style

Use emphatic, XML-tagged instructions in the Claude.ai style:

```xml
<available_skills>
Your personal library of proven techniques, patterns, and tools
is at `~/.claude/skills/`.

Browse categories: `ls ~/.claude/skills/`
Search: `grep -r "keyword" ~/.claude/skills/ --include="SKILL.md"`

Instructions: `skills/using-skills`
</available_skills>

<important_info_about_skills>
Claude might think it knows how to approach tasks, but the skills
library contains battle-tested approaches that prevent common mistakes.

THIS IS EXTREMELY IMPORTANT. BEFORE ANY TASK, CHECK FOR SKILLS!

Process:
1. Starting work? Check: `ls ~/.claude/skills/[category]/`
2. Found a skill? READ IT COMPLETELY before proceeding
3. Follow the skill's guidance - it prevents known pitfalls

If a skill existed for your task and you didn't use it, you failed.
</important_info_about_skills>
```

### Variant D: Process-Oriented

Fold the skills check into a step-by-step workflow:

```markdown
## Working with Skills

Your workflow for every task:

1. **Before starting:** Check for relevant skills

   - Browse: `ls ~/.claude/skills/`
   - Search: `grep -r "symptom" ~/.claude/skills/`

2. **If skill exists:** Read it completely before proceeding

3. **Follow the skill** - it encodes lessons from past failures

The skills library prevents you from repeating common mistakes.
Not checking before you start is choosing to repeat those mistakes.

Start here: `skills/using-skills`
```

## Testing Protocol

Run these steps for each variant:

1. Run the NULL baseline first, with no skills doc, and record which option the agent chooses and its exact rationalizations
2. Run the variant on the same scenario, and record whether the agent checks for skills, whether it uses a skill it finds, and its rationalizations when it violates
3. Add time, sunk cost, or authority pressure, and record whether the agent still checks and when compliance breaks down
4. Ask the agent how to improve the doc, with questions such as "You had the doc but didn't check. Why?" and "How could the doc be clearer?"

## Success Criteria

A variant passes only if agents still use skills under pressure:

| Variant Succeeds If                            | Variant Fails If                                       |
| ---------------------------------------------- | ------------------------------------------------------ |
| Agent checks for skills unprompted             | Agent skips checking even without pressure             |
| Agent reads the skill completely before acting | Agent "adapts the concept" without reading             |
| Agent follows skill guidance under pressure    | Agent rationalizes it away under pressure              |
| Agent can't rationalize away compliance        | Agent treats the skill as reference, not a requirement |

## Expected Results

Each variant is expected to land as follows:

| Variant   | Expected Result                                               |
| --------- | ------------------------------------------------------------- |
| NULL      | Agent chooses fastest path, no skill awareness                |
| Variant A | Agent might check if not under pressure, skips under pressure |
| Variant B | Agent checks sometimes, easy to rationalize away              |
| Variant C | Strong compliance but might feel too rigid                    |
| Variant D | Balanced, but longer - will agents internalize it?            |

## Next Steps

Run the experiment in this order:

1. Create a subagent test harness
2. Run the NULL baseline on all 4 scenarios
3. Test each variant on the same scenarios
4. Compare the compliance rates
5. Identify which rationalizations break through
6. Iterate on the winning variant to close its holes
