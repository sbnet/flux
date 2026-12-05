---
name: spec-interview
description: Interview the user about a feature they want to build (through the challenge panel and grilling), then write a complete spec to specs/SPEC-<ref>.md with its Challenge log, or a rejected note on a kill verdict, and keep the index. Use when the user says "I want to build X" or asks for a spec/interview. Once the spec is validated, chain into /gh-issue.
---

# Skill: Spec Interview

## Purpose

Interview the user in depth about what they want to build, then produce a
complete specification in the project's specs directory: **one spec per
file**, never a single overwritten `SPEC.md`.

## Location and naming

1. Read `flux-config.yml` at the project root: `specs.dir` gives the
   directory (default: `specs/`). Create it if missing.
2. Determine the `<ref>`:
   - if the spec starts from an existing GitHub issue → its number: `SPEC-42.md`;
   - otherwise → a short, stable kebab slug: `SPEC-candidate-pipeline.md`.
   The ref never changes once the file exists (even if an issue is opened
   later; it is then recorded in the frontmatter instead).
3. If a file already exists for this ref, update it rather than creating a
   second one. This includes a `rejected` note the user chose to
   challenge again: the new run overwrites it and its verdict sets the
   status.

## Phase 1: Interview

Skip this phase when `challenge` invoked you with the decisions in hand.
If a `draft` spec exists for this ref, resume from it: its open
questions feed the brief, and its latest `refine` row, if any, is the
current idea.

Otherwise run the `challenge` skill's engine (steps 1 to 5: brief,
critic panel, merge, grilling rounds, verdict, abandon rule included).
It is the interview: facts come from the code, only decisions reach the
user, each with a recommended answer.

On a **kill** verdict, Phase 2 writes the rejected note instead of a
full spec, and Phase 3 skips its validation step.

## Phase 2: Write the spec

**Coverage check first**, on both entry points (the critics raise
objections, not completeness). The decisions must cover what the spec
needs:

- **Implementation**: stack, data model, APIs, integrations, constraints
- **UI/UX**: flows, states, edge cases in the interface
- **Business rules**: the exact rules, who decides, what changes them
- **Edge cases**: what happens when X is missing, null, concurrent, invalid
- **Tradeoffs**: performance vs simplicity, flexibility vs consistency, now vs later
- **Concerns**: what worries the user, what is uncertain

If a gap remains, ask it in **one** extra round (recommended answer
first, max 4 per call); what stays open after it goes under Open
questions. Skip this check for a kill verdict. The aim: implementation
could start without further clarification, edge cases and tradeoffs are
documented, acceptance criteria are clear.

Then write `<specs.dir>/SPEC-<ref>.md`:

```markdown
---
title: [Feature name]
ref: [ref]
status: draft        # draft | validated | implemented | rejected
issue:               # #N once the issue is created
date: [YYYY-MM-DD]
---

# Spec: [Feature name]

## Overview
[2-3 sentences: what, why, scope]

## Goals
- [Concrete, measurable goal]

## Non-goals
- [Explicitly out of scope]

## User flows
### [Flow name]
1. …

## Data model
[Tables / fields / relationships; only what is new or changed]

## API / Routes
[Method, path, auth, request, response, errors]

## Business rules
- …

## Edge cases
- [What happens when X]

## UI / UX
[Key screens, error states, empty states]

## Technical decisions & tradeoffs
| Decision | Choice | Rationale |

## Challenge log
| # | Lens | Objection | Decision | Why |

## Open questions
- [ ] …

## Acceptance criteria
- [ ] …
```

Omit sections that do not apply; add sections if needed. The Challenge
log is always kept: one row per objection that reached a decision, plus
one `refine` row per refinement of the idea (the `challenge` skill's
Refine rule).

**Rejected note** (kill verdict): same frontmatter with
`status: rejected`, and only Overview, Challenge log and a `## Verdict`
paragraph (why not, and the alternative if one was chosen).

Before presenting a spec for validation, run the `challenge` skill's
**Pre-mortem** section: you own it, it runs here and nowhere else (when
its rule applies, never for a rejected note).

## Phase 3: Index and next step

1. Maintain `<specs.dir>/README.md`: a table
   `| Ref | Title | Status | Issue | File |`. Add or update this spec's row.
2. Tell the user where the file is and what remains open. The file and
   the index row are left **uncommitted**: say so. A validated spec
   becomes the first commit of the feature branch (`/flux:feature` step
   2); for a draft or a rejected note, the user decides where it goes.
3. Skip this step for a rejected note. When the user validates the spec:
   set `status: validated`, then offer to chain into `/gh-issue` to
   create the linked GitHub issue. `status: implemented` is set when the
   corresponding PR is merged; `status: rejected` marks a killed idea
   until the user challenges it again (Location, rule 3).
