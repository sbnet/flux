# Skills and agents reference

Every skill is invocable as `/flux:<name>` once the plugin is installed.
Claude also invokes them on its own when the conversation matches their
purpose; the "When" sections below describe both triggers. Agents are not
invoked directly: Claude launches them as subagents when their conditions
apply, or when you ask. Exception: `duke` is user-invoked only, Claude
never starts it on its own.

Where each one sits in the cycle:

```
/flux:feature (single entry point, calibrates the path)
  └→ [spec-interview (challenge panel + grilling) → gh-issue]
      (full path only; standard: auto-issue; trivial: neither)
  └→ implementation + gates → qa / reviewer → gh-pr → CI
  └→ review (/flux:review, run locally, on demand) → triage (human, in-session) → human merge
      └→ post-merge: spec status + branch deletion, automated

init = one-time project setup       review = on demand
challenge = stress-test an idea on its own, before deciding to build it
duke = opt-in, chains the whole cycle over the backlog, merge included
```

---

## init

**What.** Sets up flux in the current project: detects the stack, writes
`flux-config.yml`, installs the CI gate script (`.claude/hooks/flux-gate.sh`),
the GitHub workflows (gates CI + spec lifecycle), the `CLAUDE.md`
workflow contract, the specs index, and the GitHub labels. The PR review
is not a workflow: `/flux:review` runs locally, nothing to install for it.

**When.** Once per project, right after installing the plugin. Also safe to
re-run: it refreshes the managed files (e.g. after a plugin update that
changed `flux-gate.sh`).

**Reads.** The project tree (composer.json, package.json…) to infer lint /
static analysis / types / test / build commands.

**Produces.** `flux-config.yml`, `.claude/hooks/flux-gate.sh`,
`.github/workflows/{ci,spec-lifecycle}.yml`, `CLAUDE.md`,
`specs/README.md`. Also enables automatic head-branch deletion on the
repository. The spec-lifecycle workflow flips a merged PR's linked spec to
`status: implemented` and updates the index, deterministically.

**You still have to.** Review the inferred commands in `flux-config.yml`.

```
/flux:init
```

## spec-interview

**What.** Interviews you in depth about a feature (implementation, UX,
business rules, edge cases, tradeoffs), then writes one spec file per
feature: `specs/SPEC-<ref>.md` with a status frontmatter
(`draft → validated → implemented`, or `rejected` for a killed idea), and
maintains the `specs/README.md` index. The interview itself is the
[challenge](#challenge) panel and grilling.

**When.** At the start of any non-trivial feature, before any code.
Usually launched by the feature skill on its full path; invoke it directly to
write a spec without starting the build. The spec's acceptance criteria
become the contract that `qa`, `reviewer` and the PR review all check
against.

**Produces.** `specs/SPEC-<ref>.md` (`<ref>` = issue number or stable
slug), updated index. On your validation the status moves to `validated`
and the skill offers to chain into `/flux:gh-issue`.

```
/flux:spec-interview candidate management (CRUD)
```

## challenge

**What.** Stress-tests an idea before any code. A panel of 2 to 4
`challenger` subagents runs in parallel, one lens each: the devil's
advocate always (argues for not building it and for the simplest
alternative), plus the most relevant among scope, architecture, risk and
verification. They settle every fact from the code; only decisions reach
you, in rounds ordered by dependency, each question with a recommended
answer first. It ends on a verdict you confirm: **go**, **reduce** (the
cut parts become non-goals) or **kill** (a `rejected` note, nothing
built). Otherwise `spec-interview` writes the spec with a **Challenge
log** (each objection, its decision, why). For large or risky ideas, a
pre-mortem attacks the drafted spec once before you validate it.

**Refining.** When you answer a question with "Other" and your text
reshapes the idea rather than deciding within it (a different mechanism,
target or scope, often against the opening question or a kill), the
skill offers to re-challenge the refined idea. On your confirmation the
panel runs again on a rewritten brief: decisions that still hold are not
asked again, and the Challenge log records the refinement. You can also
ask to refine at any point.

**When.** Standalone when you want an idea challenged before deciding to
build it; a validated spec from it lets `/flux:feature` skip the
interview. On the full path of `/flux:feature` it runs anyway: it is
`spec-interview`'s interview. Not worth it for small, clear changes, and
it says so.

**Produces.** `specs/SPEC-<ref>.md` (`validated` with a Challenge log, or
`rejected`), updated index.

```
/flux:challenge let recruiters merge duplicate candidates
```

## gh-issue

**What.** Writes and creates a GitHub issue (context, observable goal,
acceptance criteria, spec reference) with the project labels, and
back-links the issue number into the spec's frontmatter and index row.

**When.** Usually automatic: the feature skill creates the issue itself on its
standard and full paths. Invoke it standalone for bugs and tasks that need
tracking without building right away.

**Reads.** `flux-config.yml` (`github.labels`), the spec if one exists.

**Produces.** The GitHub issue (one issue = one deliverable; several if the
spec implies independent work streams), updated spec frontmatter.

```
/flux:gh-issue
```

## feature

**What.** The single entry point to build anything. Calibrates the path to
the change and announces it: **trivial** (no spec, no issue), **standard**
(issue auto-generated from your description), **full** (challenge
interview → spec → auto-issue; stops on a kill verdict, skips the
interview when a validated spec already exists). Then drives
everything: branch → implementation (tests included) → gates → local
verification (`qa` when there are user flows; `reviewer` per the risk
rule) → PR → CI watch-and-fix. Review is on
request, never automatic: it tells you how to launch one (`/flux:review`,
run locally) and runs the triage in the same session if you do. Stops only
for scope changes, destructive operations, or after 3 failed attempts on
one error.

**When.** Any "build / fix / implement X" request. This is the standard way
to work; the other skills remain available standalone. For the full
picture read the [walkthrough](walkthrough.md).

**Never does.** Merge, approve, bypass a gate, address review comments
without the human triage.

```
/flux:feature implement SPEC-candidate-management
```

## gh-pr

**What.** Opens the PR for the current branch: conventional-commit title,
body built from the real diff (summary, `Closes #N`, spec link, test plan,
review notes), then watches CI and fixes failures autonomously (3-attempt
cap per error). Ends by pointing you to `/flux:review` for a review
before the human triage.

**When.** Implementation done and pushed, either invoked by the feature skill
or standalone if you drove the implementation manually.

**Reads.** `git diff main...HEAD`, `flux-config.yml` (`github.labels`),
the linked issue/spec.

```
/flux:gh-pr
```

## gh-address-comments

**What.** The review-triage step. The `comment-triage` subagent collects
all PR comments (top-level and inline) and gives **its own assessment of
each finding** (it reads the code first and may disagree with the
reviewer); you pick what to address in one multi-choice question, then the
retained items are fixed autonomously and every comment gets a reply:
addressed (with commit) or declined (with your reason).

**When.** Inside a `/flux:feature` session, this flow runs as soon as a
review you requested (`/flux:review`) lands. Invoke it standalone when
the review arrived after your session ended. Either way the triage itself
is **always human**: it is the step that gives the merge decision its
substance.

```
/flux:gh-address-comments
```

## review

**What.** Reviews the current branch's PR (not a GitHub Actions job): the
`reviewer` subagent reads the real PR diff and the surrounding code, then
the findings get posted as comments on the PR, same shape as a human
reviewer would leave. Nothing reviews a PR on its own, so this is the only
way to get one, and also how you ask for another pass after further
changes.

**When.** Any time a review is wanted: once CI is green and before
merging, or again after addressing comments.

```
/flux:review
```

## duke

**What.** Unattended mode over a fully written backlog. For each open
flux issue, in ascending order: branch, implementation, gates, PR, CI,
review, **automatic** triage (only duke's own and collaborators'
comments; every comment gets a reply: fixed or dismissed with a reason), then **merge**, then the next issue. It is the
only place where flux merges and triages without you, so it is guarded:

- entry checks: clean default branch, no open `feat/*`/`fix/*` PR, CI
  configured, every flux issue has acceptance criteria and, when
  non-trivial, a validated spec. Any failure refuses entry and lists what
  is missing;
- a plan, then you type exactly `I am the duke`. Anything else cancels;
- a merge guard per PR: CI green, no blocking finding left, every
  acceptance criterion verified, nothing under `duke.sensitive_paths`
  (nor migrations, auth, payments, data deletion by judgment). A
  configured list extends the built-in one; matching ignores case.

The first failed guard, 3 failed attempts on one error, a merge conflict
or a scope ambiguity **stops the whole session**: the PR stays open with
a comment explaining why, and you get a report. The mode never survives
the session.

The skill sets `disable-model-invocation`, so only you can start it by
typing the command.

**Reads.** `flux-config.yml` (`github.labels`, `duke.max_issues`,
`duke.merge_method`, `duke.sensitive_paths`), the issues and their specs.

**Never does.** Enter without the typed phrase, skip a failing issue,
approve, merge with `--admin`, bypass a gate.

```
/flux:duke
/flux:duke 3
```

---

## Agents

### reviewer

Reviews a diff: logic, architecture, security, spec conformance, never
what the gates already enforce. One agent, two uses: the caller states
the diff source (the open PR via `gh pr diff`, or the local branch via
`git diff <default-branch>...HEAD`) and the spec, and gets the same
structured findings (file, line, blocking/confusing/polish, failure
scenario) either way.

- **PR review**: launched by `/flux:review` (and duke), whose findings get
  posted as PR comments.
- **Local pre-PR review**, **conditional by design**. Run it when a
  post-PR finding would be expensive: diff spanning many files/layers,
  schema or data migration, sensitive area (auth, payments, permissions,
  files), spec with many criteria. Skip it for small contained changes,
  which the PR review (`/flux:review`) covers.
  Rationale and a worked example: [walkthrough](walkthrough.md), part 2
  step 5.

### qa

Runs the app for real and walks the spec's user flows (curl, or
playwright-cli when the flow needs a browser), cleans up after itself, and
reports pass/fail per acceptance criterion with reproduction commands.
**Unconditional** whenever the feature has observable flows; nothing else
in the cycle actually runs the app. Two depths: **quick** (default) walks
the happy path only; **deep** also probes unhappy paths (invalid input,
missing auth, empty states, double submission), triggered by asking for
it or when the flow touches auth, payments, permissions, or a mutation
with no automated coverage for its unhappy path.

### challenger

Critiques an idea or a drafted spec through one lens: `scope`,
`architecture`, `risk`, `verification`, `devil` (the case against, and
the simplest alternative), or `pre-mortem` (the plan failed, why).
Read-only: it settles facts from the code with `file:line` evidence and
turns the rest into questions with options, a recommended answer and
dependencies. One agent file, the lens passed by the caller. Launched in
parallel by `challenge`; not invoked directly.

### comment-triage

Collects a PR's review comments through `scripts/flux-pr-comments.sh`
(compact JSON lines: unresolved threads with their resolution state from
GitHub, top-level comments, review bodies), drops what's already addressed,
and assesses each remaining one against the actual code
(agree/disagree/unclear, with why). Launched by `/flux:gh-address-comments`
to prepare the human triage; not invoked directly.
