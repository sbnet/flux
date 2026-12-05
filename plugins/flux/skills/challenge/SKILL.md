---
name: challenge
description: Stress-test an idea before building it. A panel of critic subagents (devil's advocate always included) attacks it against the codebase, then the user is grilled on the remaining decisions with a recommended answer each, ending on a go / reduce / kill verdict and, unless killed, a validated spec. Use when the user asks to challenge, grill or stress-test an idea or plan; spec-interview delegates its interview to it.
---

# Skill: challenge

## Purpose

Challenge the idea itself, not only clarify it. Critics establish the
facts from the code and argue against the idea; the user only decides.
The result is an explicit verdict and, unless killed, a spec that
`/flux:feature` builds without another interview.

Two entry points:

- **standalone**: `/flux:challenge <idea>`. Run every step, then hand the
  writing to `spec-interview` (step 6).
- **from spec-interview**: its Phase 1 runs steps 1 to 5 here, then
  writes the spec itself and comes back for step 6 (pre-mortem) before
  validation.

If the idea is small and clear (the trivial or standard path of
`feature`), say so and offer `/flux:feature` directly instead of a
challenge.

## Step 1: Brief

Write a short brief: the idea as the user stated it, and the files and
areas it touches (a quick Grep/Glob pass, not a full read). Keep it
under 30 lines: every critic receives it.

## Step 2: Panel

Pick the lenses: `devil` always, plus 1 to 3 among `scope`,
`architecture`, `risk`, `verification`, by relevance (2 to 4 critics in
total). Announce them in one line with the reason for each.

Launch one `challenger` subagent per lens **in parallel** (one message,
several Agent calls), each with the brief and its lens name.

## Step 3: Merge

From the reports:

1. Collect the **facts**. They are never asked; show them once, briefly,
   in the first round's preamble.
2. Deduplicate the questions across lenses. When two critics disagree,
   make one question whose options are their positions, with your own
   recommendation.
3. Build the decision tree from `depends_on`. A question whose answer
   follows from another decision is dropped once that decision is taken.
4. Keep `case_against` and `simplest_alternative` from the devil: they
   are the first question of round 1 whenever they are serious (build as
   planned, the simpler alternative, or don't build).

## Step 4: Grilling rounds

Each round asks the **frontier**: the open questions whose dependencies
are all answered. Use `AskUserQuestion`, max 4 questions per call,
blocking first. Every question:

- stands on its own (the user may only see the dialog): say which
  objection raised it, in one sentence;
- has the recommended option first, labelled "(Recommended)";
- has 2 to 4 options.

After each round, re-evaluate: an answer may settle, drop or unlock
other questions, and a free-text "Other" answer is a decision like any
other. Continue until the frontier is empty. Never ask a fact the code
can answer; if one surfaces, check it yourself.

## Step 5: Verdict

Propose a verdict with its reasons and ask the user to confirm it:

- **go**: build as decided.
- **reduce**: build a smaller scope; the cut parts become Non-goals.
- **kill**: don't build.

Never apply a verdict the user has not confirmed.

## Step 6: Write, pre-mortem, validate

**go / reduce**: `spec-interview` writes `SPEC-<ref>.md` (its Phases 2
and 3) from the decisions, including the **Challenge log**: one row per
objection that reached a decision.

```markdown
## Challenge log
| # | Lens | Objection | Decision | Why |
```

Then, if the idea is **large or risky** (spans many layers, schema or
data migration, sensitive area such as auth, payments or data deletion,
or many acceptance criteria), run the **pre-mortem** once: one
`challenger` with lens `pre-mortem`, the brief and the drafted spec. A
new blocking objection gets one more grilling round and the spec is
updated; nothing more after that. Then present the spec for validation.

**kill**: write `<specs.dir>/SPEC-<ref>.md` with `status: rejected` and
only Overview, Challenge log and a `## Verdict` paragraph, add it to the
index with that status, and stop. Nothing is built, no issue is created.

**Abandoned midway**: write the spec as `draft` with the remaining
questions under Open questions, so a later run can resume from it.

## Step 7: Next

Standalone, once the spec is validated: offer to continue with
`/flux:feature` on it. From `feature`, its full path continues by
itself.
