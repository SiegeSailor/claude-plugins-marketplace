# Persuasion Principles for Skill Design

LLMs respond to the same persuasion principles as humans. Understanding the psychology helps you design skills that keep critical practices followed under pressure, not skills that manipulate. Meincke et al. (2025) tested 7 persuasion principles across 28,000 AI conversations, and persuasion techniques more than doubled compliance, from 33% to 72% (p < .001).

## The 7 Principles

Each principle works through its own mechanism, and only some belong in a skill:

| Principle    | What It Is                                                         | How It Works in Skills                                                                                                                       | Use When                                                                                                           |
| ------------ | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Authority    | Deference to expertise, credentials, or official sources           | Imperative language ("YOU MUST", "Never", "Always") and non-negotiable framing ("No exceptions") remove decision fatigue and rationalization | Discipline-enforcing skills such as TDD or verification, safety-critical practices, and established best practices |
| Commitment   | Consistency with prior actions, statements, or public declarations | Required announcements ("Announce skill usage"), explicit choices ("Choose A, B, or C"), and tracking with todos for checklists              | Making sure skills are followed, multi-step processes, and accountability                                          |
| Liking       | Preference for cooperating with those we like                      | Never use it for compliance, because it conflicts with an honest feedback culture and creates sycophancy                                     | Never, and always avoid it for discipline enforcement                                                              |
| Reciprocity  | Obligation to return benefits received                             | Rarely needed, and it can feel manipulative, so use it sparingly                                                                             | Almost never, since the other principles work better                                                               |
| Scarcity     | Urgency from time limits or limited availability                   | Time-bound requirements ("Before proceeding") and sequential dependencies ("Immediately after X") prevent procrastination                    | Immediate verification, time-sensitive workflows, and preventing "I'll do it later"                                |
| Social Proof | Conformity to what others do or what is considered normal          | Universal patterns ("Every time", "Always") and failure modes ("X without Y = failure") establish norms                                      | Documenting universal practices, warning about common failures, and reinforcing standards                          |
| Unity        | Shared identity, "we-ness", in-group belonging                     | Collaborative language ("our codebase", "we're colleagues") and shared goals ("we both want quality")                                        | Collaborative workflows, team culture, and non-hierarchical practices                                              |

Each usable principle reads like this in a skill:

| Principle    | Good                                                                          | Bad                                                            |
| ------------ | ----------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Authority    | "Write code before test? Delete it. Start over. No exceptions."               | "Consider writing tests first when feasible."                  |
| Commitment   | "When you find a skill, you MUST announce: "I'm using [Skill Name]""          | "Consider letting your partner know which skill you're using." |
| Scarcity     | "After completing a task, IMMEDIATELY request code review before proceeding." | "You can review code when convenient."                         |
| Social Proof | "Checklists without todo tracking = steps get skipped. Every time."           | "Some people find a todo list helpful for checklists."         |
| Unity        | "We're colleagues working together. I need your honest technical judgment."   | "You should probably tell me if I'm wrong."                    |

## Principle Combinations by Skill Type

Combine principles by skill type:

| Skill Type           | Use                                   | Avoid               |
| -------------------- | ------------------------------------- | ------------------- |
| Collaborative        | Unity + Commitment                    | Authority, Liking   |
| Discipline-enforcing | Authority + Commitment + Social Proof | Liking, Reciprocity |
| Guidance/technique   | Moderate Authority + Unity            | Heavy authority     |
| Reference            | Clarity only                          | All persuasion      |

## Why This Works

3 mechanisms explain why these principles work on LLMs:

| Mechanism                                           | Why It Works                                                                                                                                                                           |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bright-line rules reduce rationalization            | "YOU MUST" removes decision fatigue, absolute language removes "is this an exception?" questions, and explicit anti-rationalization counters close specific loopholes                  |
| Implementation intentions create automatic behavior | Clear triggers with required actions execute automatically, "When X, do Y" beats "generally do Y", and compliance costs less effort                                                    |
| LLMs are parahuman                                  | Trained on human text full of these patterns, models see authority language precede compliance, commitment sequences from statement to action, and social proof that establishes norms |

## Ethical Use

Use persuasion only where it serves the user, and ask whether the technique would serve the user's genuine interests if they fully understood it:

| Legitimate                               | Illegitimate                   |
| ---------------------------------------- | ------------------------------ |
| Creating effective documentation         | Creating false urgency         |
| Ensuring critical practices are followed | Guilt-based compliance         |
| Preventing predictable failures          | Manipulating for personal gain |

## Research Citations

The principles and the LLM results come from 2 sources:

- **Cialdini, R. B. (2021)**: _Influence: The Psychology of Persuasion (New and Expanded)_, Harper Business. The 7 principles of persuasion, and the empirical foundation for influence research
- **Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025)**: _Call Me A Jerk: Persuading AI to Comply with Objectionable Requests_, University of Pennsylvania. Tested the 7 principles across 28,000 LLM conversations, raised compliance from 33% to 72%, found authority, commitment, and scarcity most effective, and validated the parahuman model of LLM behavior

## Quick Reference

Ask these questions when designing a skill:

1. What type is it: discipline, guidance, or reference?
2. What behavior am I trying to change?
3. Which principles apply? Usually authority and commitment for discipline
4. Am I combining too many? Never use all 7
5. Is this ethical, serving the user's genuine interests?
