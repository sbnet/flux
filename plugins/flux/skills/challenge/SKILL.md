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

One owner per step: this skill runs the interview (steps 1 to 5, the
**engine**) and defines the pre-mortem; `spec-interview` writes every
output (spec or rejected note), runs the pre-mortem and maintains the
index. Two entry points:

- **standalone**: `/flux:challenge <idea>`. Run the engine, then step 6.
- **from spec-interview**: its Phase 1 runs the engine and continues with
  its own Phase 2. Step 6 does not apply.

## Step 1: Brief

If the idea is small and clear (the trivial or standard path of
`feature`), say so and offer `/flux:feature` directly instead of a
challenge; stop unless the user insists. This applies to both entry
points.

Otherwise write a short brief: the idea as the user stated it, and the files and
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
   in a short message sent just before the first question call (the
   question dialog has no room for them).
2. Deduplicate the questions across lenses. When two critics disagree,
   make one question whose options are their positions, with your own
   recommendation.
3. Build the decision tree from `depends_on`. A question whose answer
   follows from another decision is dropped once that decision is taken.
4. Keep `case_against` and `simplest_alternative` from the devil.
   Whenever they are serious, they become the **opening question**
   (build as planned, the simpler alternative, or don't build), asked
   alone, before any other round: every other question depends on it.
   "Don't build" goes straight to step 5 with a kill proposal; "the
   simpler alternative" re-scopes the tree, dropping the questions it
   makes moot. The answer pre-fills the verdict of step 5.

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
other, unless it reshapes the idea itself (see **Refine** below).
Continue until the frontier is empty. Never ask a fact the code can
answer; if one surfaces, check it yourself.

**Refine.** A free-text answer, on any question including the opening
one and the verdict, sometimes does not decide within the idea but
reformulates it: a different mechanism, target or scope. The user may
also ask to refine the idea at any point. Then ask one question, alone:
re-challenge the refined idea (recommended when the critics' objections
no longer target what would be built), or keep the answer as a decision
in the current run. Never relaunch without that confirmation.

On a re-challenge, go back to step 1 with a rewritten brief: the
refined idea, the decisions taken so far that still hold (they are not
asked again), and the previous objections in one line each, so the
critics say whether they still apply. Steps 2 to 5 run again; the lens
choice may change. The ref stays the same. In the Challenge log, add one
row per refinement (lens `refine`, the objection or answer that
prompted it, the refined idea as decision) and keep earlier rows only
when their decision still holds.

**Abandon.** If the user stops before the verdict (on any entry point),
`spec-interview` writes the spec as `draft`, with the decisions taken so
far and the remaining questions under Open questions. A later run on the
same ref resumes from it: step 1 reads it as part of the brief, and its
open questions become the starting frontier.

## Step 5: Verdict

Propose a verdict with its reasons and ask the user to confirm it (if
round 1 already settled it, confirm in one line rather than asking the
same question again):

- **go**: build as decided.
- **reduce**: build a smaller scope; the cut parts become Non-goals.
- **kill**: don't build.

Never apply a verdict the user has not confirmed. A free-text answer
here that proposes a different idea (typically against a kill) goes
through **Refine** (step 4) before any output is written.

## Step 6: Hand over (standalone only)

Invoke `spec-interview` with the decisions in hand: it skips its
Phase 1 and writes the output for the verdict (go and reduce: the spec
with its Challenge log, then the pre-mortem when it applies, then
validation; kill: the rejected note). When a validated spec results,
offer to continue with `/flux:feature` on it.

## Pre-mortem

Defined here, run by `spec-interview` once the spec is drafted, before
validation, **only** for a large or risky idea, by the same rule as the
`reviewer`'s local run: diff likely to span many files or layers, schema
or data migration, sensitive area (auth, payments, permissions, data
deletion), or many acceptance criteria. Otherwise skip it.

Launch one `challenger` with lens `pre-mortem` and the drafted spec
(the spec alone is enough; add the brief only if you still have it). A
new blocking objection gets **one** extra round of questions, asked the
step 4 way (recommended first, max 4 per call) but not repeated until a
frontier empties: whatever stays open after it goes under Open
questions. Then update the spec. The pre-mortem runs at most once per
challenge, refinements included (on the final spec), and never for a
kill verdict.
