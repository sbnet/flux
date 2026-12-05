---
title: Challenge an idea before building it
ref: challenge
status: implemented
issue: "#20"
date: 2026-12-05
---

# Spec: Challenge an idea before building it

## Overview

A `/flux:challenge` skill that stress-tests an idea before any spec is
written. A panel of read-only critic subagents, each with one lens
(scope, architecture, risk, verification, devil's advocate), attacks the
idea against the real codebase. The orchestrator then grills the user on
the decisions that remain, in dependency-ordered rounds with a
recommended answer per question. The outcome is an explicit verdict
(go, reduce, kill) and, unless killed, a validated spec that
`/flux:feature` builds directly. It becomes the questioning engine behind
`spec-interview`, so the full path of `feature` gets it for free.

## Goals

- Challenge the idea itself, not only clarify it: every run has at least
  one adversarial voice arguing for not building it or for a simpler
  alternative.
- Never ask the user a fact the codebase can answer: critics establish
  facts first, only decisions reach the user.
- Every question carries a recommended answer, and questions are asked
  only once their prerequisites are settled.
- Produce output `/flux:feature` consumes without another interview.
- Keep the token cost bounded and proportional to the size of the idea.

## Non-goals

- No change to `duke`: it runs unattended and cannot grill a human.
- No per-specialty agent files: one agent, several lenses.
- No glossary or ADR files outside the spec (the challenge log lives in
  the spec itself).

## User flows

### Standalone challenge

1. User runs `/flux:challenge <idea>`.
2. The skill writes a short brief (idea as stated, candidate files and
   areas found with a quick search) and picks the lenses: devil's
   advocate always, plus 1 to 3 among scope, architecture, risk,
   verification, chosen by relevance and announced in one line.
3. It launches the `challenger` agents in parallel, one per lens, each
   with the brief and its lens.
4. It merges and deduplicates the objections, records the established
   facts, and builds the decision tree from the open questions.
5. Grilling rounds with `AskUserQuestion` (max 4 questions per call),
   frontier first, recommended option first and labelled
   "(Recommended)". Answers may unlock new questions; the loop continues
   until the frontier is empty.
6. Verdict, stated with its reasons and confirmed by the user:
   - **go**: `spec-interview` writes the spec (with the challenge log)
     and the user validates it;
   - **reduce**: same, with the reduced scope and the cut parts listed in
     Non-goals;
   - **kill**: a short decision note is written (see Data model), no spec,
     nothing is built.
7. For a large or risky idea (the reviewer risk rule: many layers, data
   or schema migration, sensitive area, many acceptance criteria), a
   pre-mortem runs on the drafted spec before validation: the devil's
   advocate lens is told the plan failed three months later and asked
   why. A new blocking objection triggers one more grilling round; then
   the spec is presented for validation.
8. On validation, offer to continue with `/flux:feature` on that spec.

### Through `/flux:feature` (full path)

1. `feature` calibrates to full and runs `spec-interview`.
2. `spec-interview` Phase 1 delegates to the challenge engine (steps 2 to
   6 above), then writes the spec as today and runs the pre-mortem
   (step 7) itself. Standalone, `challenge` invokes `spec-interview` with
   the decisions in hand, which skips its Phase 1.
3. If the verdict is kill, `feature` stops and reports the decision note.
4. If a spec with `status: validated` already exists for the subject,
   `feature` skips the interview and creates the issue from it.

## Components

### `agents/challenger.md` (new)

- Tools: Read, Grep, Glob, Bash (read-only use). Model: sonnet.
- Input from the caller: the brief, one lens, and for the pre-mortem the
  drafted spec.
- Lens definitions live in the agent file so the orchestrator only names
  the lens.
- Output, capped and structured, one entry per objection:
  `lens`, `claim`, `severity` (blocking / significant / minor),
  `evidence` (`file:line` or explicit reasoning), and either
  `fact` (settled from the code) or `question` + `options` +
  `recommended` + `depends_on` (ids of other questions).
- The devil's advocate lens must also state the strongest case for not
  building and the simplest alternative that would meet the need.
- It never writes files and never talks to the user.

### `skills/challenge/SKILL.md` (new)

The orchestration above: brief, lens selection, parallel panel, merge,
decision tree, rounds, verdict, pre-mortem rule, hand-off to
`spec-interview` for writing. Usable standalone and from `spec-interview`.

### `skills/spec-interview/SKILL.md` (changed)

Phase 1 is replaced by a delegation to the challenge engine. Phase 2
gains the Challenge log section. Phases 2 and 3 keep owning the spec
file, its frontmatter and the index.

### `skills/feature/SKILL.md` (changed)

Full path: honour the kill verdict; skip the interview when a validated
spec already covers the subject.

### Docs

`documentation/skills.md`, `README.md` skills table, the cycle diagram,
`templates/CLAUDE.md` line on specs. The version bump ships in the
separate release PR, as for every feature.

## Data model

Spec gains one section, after Technical decisions:

```markdown
## Challenge log
| # | Lens | Objection | Decision | Why |
```

Kill verdict writes `<specs.dir>/SPEC-<ref>.md` with `status: rejected`
and only Overview, the Challenge log and a Verdict paragraph. The index
lists it with that status. (`rejected` is a new status value; the
spec-lifecycle workflow ignores it.)

## Business rules

- Devil's advocate runs on every challenge; total panel size is 2 to 4.
- Facts are never asked; a question whose answer the panel established
  is dropped and the fact is shown in the round summary.
- A question is asked only when all its `depends_on` are answered.
- The verdict is proposed by the agent and confirmed by the user, never
  applied silently.
- Pre-mortem runs at most once per challenge, followed by at most one
  extra grilling round.

## Edge cases

- Idea too small for a challenge (the trivial or standard path of
  `feature`): `feature` does not invoke it; standalone, the skill says so
  and offers to go straight to `/flux:feature`.
- Critics disagree: both positions become the options of one question,
  with the orchestrator's recommendation.
- No code yet (empty repo or greenfield area): critics reason without
  `file:line` evidence and say so.
- User answers "Other" with free text: treat it as a decision and
  re-evaluate dependants.
- User abandons midway: write the spec as `draft` with the open
  questions listed, so it can be resumed.

## Technical decisions & tradeoffs

| Decision | Choice | Rationale |
|---|---|---|
| Relation to existing skills | One engine, spec-interview delegates | No duplicate interview logic; feature unchanged in contract |
| Critic agents | One lens-parameterized agent | One file to maintain, lower token cost (study-02) |
| Verdict | go / reduce / kill | A devil's advocate is only useful if it can win |
| Pre-mortem | Large or risky ideas only | Same risk rule as the reviewer; bounded cost |
| Question UI | `AskUserQuestion`, recommended first | Native "(Recommended)" convention, 4 per call |

## Acceptance criteria

- [ ] `/flux:challenge <idea>` runs a panel of 2 to 4 critics in parallel,
      devil's advocate always included, lenses announced.
- [ ] No question asked to the user is answerable from the codebase.
- [ ] Every question has a recommended option, and no question is asked
      before its dependencies are answered.
- [ ] The run ends with an explicit go / reduce / kill verdict confirmed
      by the user.
- [ ] go and reduce produce a `SPEC-<ref>.md` with a Challenge log;
      kill produces a `rejected` note and nothing is built.
- [ ] The pre-mortem runs for a risky idea and not for a small one.
- [ ] `/flux:feature` full path goes through the challenge, stops on
      kill, and skips the interview when a validated spec exists.
- [ ] Docs updated (version bump in the release PR).
