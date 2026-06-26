---
name: triangulated-build
description: >-
  MANUAL-INVOCATION ONLY. A heavyweight three-model-family ("triangulated")
  build pipeline for ONE work item: Opus orchestrates and synthesizes, a second
  family authors the plan/code/fixes as worker subagents, Claude personas + Codex
  + a same-author-family reviewer cross-check at the plan and code gates, and a
  closing retrospective tunes the pipeline itself. INVOKE ONLY when the user
  explicitly asks for it by name -- "/triangulated-build", "triangulated build",
  the "tri-engine / multi-engine / three-model pipeline", or "run this through the
  pipeline". Do NOT auto-trigger from generic "build X", "implement X", "ship X",
  or feature-request phrasing -- this is an expensive ceremony the user opts into
  deliberately. When in doubt, do NOT consult this skill; wait for the explicit
  invocation.
---

# Triangulated Build

A per-work-item build pipeline that triangulates across **three independent
model families** so no single model is both the sole author and the sole judge
of its own work. It builds on the compound-engineering ceremony (worktree ->
plan -> review -> work -> review -> PR) and adds a second and third engine at the
points where independent scrutiny pays off most.

> **Reference engines:** this skill ships with **Opus** as the orchestrator,
> **Fable 5** as the author/worker, and **Codex + Claude personas + a Fable
> reviewer** at the gates. The framework is engine-agnostic — the "author"
> family and the "third reviewer" family are swap points. Anywhere this file
> says *Fable*, read *your chosen author family*; anywhere it says *Codex*, read
> *your chosen different-family reviewer*. See the README for why the reference
> build used Fable specifically.

## Why three engines

A model reviewing its own output shares its own blind spots. A panel of personas
that authored the work — or that share a family with the author — tends to
converge on the same gaps and rubber-stamp them. The load-bearing catches in a
triangulated build repeatedly come from the **different-family** engine flagging
exactly the hole a same-family panel passed. (A representative pattern: an
eight-persona same-family review panel — correctness, security, adversarial
included — all pass a money-parsing control, and the different-family engine is
the one that catches the real bug.)

The cost is more agents per item; the return is defects caught before they reach
production. Spend it where the change is risky; trim it where the change is
trivial (see Calibration).

## The three roles

| Engine | Role | How it shows up |
|---|---|---|
| **Opus** (this session) | **Orchestrator + synthesizer.** Drives the ce-skill discipline, runs the worktree/verification/migration mechanics, and COMBINES every review's findings into one decision. Never the sole author. | The main loop — you. |
| **Author family** (reference: Fable 5) | **Author / worker.** Writes the plan document, implements the code in the worktree, and applies the agreed fixes. | `Agent(model:"fable")` worker subagents. |
| **Claude personas + Codex + author-family reviewer** | **Reviewers** at both gates. | `/ce-doc-review` & `/ce-code-review` (Claude personas) + a Codex pass + an author-family reviewer subagent. |

**The mechanic (locked):** the session model stays **Opus** the whole time — you
orchestrate and synthesize. The author family is injected **only** as
`Agent(model:"…")` subagents. There is **no `/model` toggling** — that would make
the orchestrator itself the author family and collapse the role separation, and
`/model` is the user's command anyway.

## Model policy (locked)

Every subagent THIS skill dispatches runs at **Opus (latest) minimum or the
author family** — never a cheaper tier. Concretely: the orchestrator is Opus (the
in-session loop); the author/implementer/fixer and the author-family reviewer are
`Agent(model:"…")`; any other subagent this skill spawns directly (e.g. a
synthesis validator) takes **no model override**, so it inherits the session
model (Opus). The ONLY sub-Opus models permitted are those the `ce-*` plugin
skills choose internally for their own reviewer personas — those are outside this
skill's control and exempt. Do **not** introduce a cheaper model to save cost:
the cost lever this skill pulls is **measuring** author-family spend (see Token &
cost tracking), not downgrading models.

## Stage sequence (one work item)

Run these in order. Each item gets its own worktree and its own PR.

1. **Worktree + PR intent.** Create a git worktree off `main` on a meaningful
   branch (`feat/<thing>` or `fix/<thing>`), per the project's worktree pattern.
   This is also what makes the pipeline safe when another session shares the
   working directory — isolate, don't stash. You'll open a PR for this item at
   the end.

2. **Brainstorm — conditional.** Run `/ce-brainstorm` ONLY when the scope or
   premise is genuinely unclear (an unresolved data-model/UX/grain question). If
   the item is already tightly scoped, skip it — a brainstorm that just restates
   known scope is wasted ceremony. State which way you went and why.

3. **Plan — author family writes it.** Produce a `/ce-plan`-quality plan, but the
   plan DOCUMENT is written by an author-family subagent. Spawn `Agent(model:"…")`
   and give it: the work-item spec, the brainstorm doc (if any), the project
   conventions to honor (`AGENTS.md`, `CLAUDE.md`, `CONCEPTS.md`, `LEARNINGS.md`,
   and any project-specific access/role docs), and the `ce-plan` SKILL.md + its
   references as the structure to follow. It writes
   `docs/plans/YYYY-MM-DD-NNN-<type>-<name>-plan.md` and returns the path. (You
   set up the research context; the author writes.)

4. **Plan review — 2 engines in parallel** (Codex is NOT used at the plan gate —
   it is unreliable on plan-document review; it earns its slot at the CODE gate
   only). Launch both so they overlap:
   - **(a)** `/ce-doc-review` on the plan (Claude personas — fans out its own panel).
   - **(b)** an **author-family** reviewer subagent doing a code-grounded
     adversarial read of the plan — instruct it to verify every claim against the
     real files (that is where it earns its keep).
   Start (b) as a background agent first, then run (a) inline so the Claude
   personas run while the reviewer works.

5. **Synthesize + fix the plan.** YOU (Opus) combine both review outputs — dedup,
   resolve disagreements toward the more conservative call, drop a reviewer's
   finding only with a reason. Then an author-family subagent implements the
   agreed plan edits. Re-read the plan once after the fixes land. **Before leaving
   the plan gate, write down the feature's load-bearing invariant(s), one line
   each** — taken from the plan's requirements, not invented. They are handed to
   every Stage-7 reviewer, become the Codex `adversarial-review` focus text (Stage
   7b), and drive Synthesis rule 2 (invariant re-rating).

6. **Work — author family implements.** Run the `/ce-work` discipline as
   orchestrator: you own the worktree, the task loop, the migration gate, and
   verification (tests + lint + build-gate). The CODE is authored by an
   author-family worker subagent operating inside the prepared worktree (pass it
   the worktree's absolute path, the plan, and the patterns to follow). After it
   returns, you run the project's local gate (`npm test` + lint; the preview build
   is the real build gate if the local build is broken).

7. **Code review — 3 engines in parallel** (this is Codex's reliable mode — diff
   review). On the diff:
   - **(a)** `/ce-code-review`,
   - **(b)** a **Codex** code review via the codex plugin's tracked-job API
     (`codex-companion.mjs adversarial-review --background`, focus text = the
     feature's load-bearing invariant(s) from Stage 5) — launch detached, collect
     with `status --wait` + `result <job-id>` (see Running the review gates).
   - **(c)** an **author-family** code-reviewer subagent.
   Run (b) and (c) in the background; run (a) inline. Synthesize whatever Codex
   has produced by the time Claude + the author-family reviewer finish — never
   block the gate on it.

8. **Synthesize + fix, then ship.** Combine all findings (auto-apply the safe
   ones, walk the judgment calls), an author-family subagent implements the fixes,
   you re-verify. Then hand off to the project's normal flow: the human radius
   check, the migration gate if migrations changed, `gh pr create`, any required
   reviewer dispatch, squash-merge, deploy verify.

9. **Retrospective — score the pipeline and tune it.** A fixed pipeline is only
   worth having if it learns from each run, so this stage is part of the skill,
   not optional. After the item ships (or after stage 8 if you stop short of
   merge), run a short retrospective and report it to the user:
   - **Per-gate engine tally.** For each review gate, list what each engine raised
     and mark each finding **real** (confirmed / fixed) or **noise** (rejected).
     The number that matters most is **unique catches** — a real finding ONE
     engine raised that the others missed. Unique catches are what justify a third
     engine; pure overlap does not.
   - **Did the separation hold?** Did Opus stay orchestrator/synthesizer, or end
     up authoring or rewriting the author family's work (a role collapse — name it
     if so)? Did the author family author cleanly, or need so much steering that
     "the author family wrote it" was fiction?
   - **Per-model read.** The author family's authoring quality (how much rework
     did the gates force?). Each reviewer's signal-to-noise and unique value. Did
     the author-family reviewer surface anything the author missed, or just
     restate Claude/Codex?
   - **Decide tweaks.** From the above, propose concrete changes to THIS skill —
     trim or add a stage, move the calibration thresholds, drop or reweight a
     reviewer, change what context an author-family subagent is handed. Show the
     proposed SKILL.md edits and apply them only with the user's OK; it's their
     pipeline.
   - **Metered-engine token & cost line.** If the author family is billed
     per-token, report the item's total author tokens, the per-role breakdown
     (author/implement/fix vs reviewer), and the projected cost (see Token & cost
     tracking).
   - **Log it.** Append a dated entry to `retros/<YYYY-MM-DD>-<item>.md` (sibling
     to this SKILL.md) capturing the tally and the decision, so signal accumulates
     across runs. **Also append one fixed-schema row to `retros/LEDGER.md`**
     (create on first use):
     `item | PR | tier | diff (LOC/files) | migration? | plan LOC | dispatches |`
     `author tokens (total / author / reviewer) | projected $ | per-engine real &`
     `unique & FP (C/X/F) | P>=1 shipped to PR | notes`. The prose retro explains;
     the ledger computes — after ~15 rows, recompute per-engine hit rates and the
     author run-cost per tier and revisit composition with data, not anecdote.

## Running the author-family subagents

The author family does three jobs — author the plan (stage 3), implement the code
(stage 6), apply fixes (stages 5 & 8). For each, spawn `Agent(model:"…")` with:

- **Enough context to work unsupervised:** the plan path (or the spec), the
  worktree absolute path, and the specific files/patterns to follow. A worker
  subagent shares your working directory — for worktree edits, pass the worktree
  path explicitly and tell it to operate there.
- **A crisp deliverable:** "write the plan to <path> and return the path",
  "implement units U1-U3 in the worktree and return a summary of files changed",
  "apply these N fixes and return the diff summary".
- For implementation, instruct the author to follow the project's conventions and
  to reuse existing helpers rather than re-rolling them.
- **Record the token usage on return.** Each subagent's completion notification
  carries `subagent_tokens` — capture it the moment the subagent returns, tagged
  with its role (`plan-author` / `plan-fixer` / `implementer` / `code-fixer` /
  `plan-reviewer` / `code-reviewer`), and keep a running per-role tally for the
  item.

If the author's output is weak on a given stage, that is exactly what the next
review gate is for — don't pre-polish it yourself (that would re-collapse the
roles).

## Token & cost tracking (the metered author family)

If your author family is billed on **separate metered API billing** (as Fable is
once it leaves the subscription), the lever this skill pulls is not downgrading
the model but **measuring** what the author family costs, run over run.

- **Capture as you go.** Sum the per-role `subagent_tokens` recorded across stages
  3–8 into an item total plus a per-role breakdown. Author/implement/fix is the
  bulk; the reviewer passes are cheap — the split tells you, over time, whether
  the authoring benefit keeps earning its metered cost.
- **Project the cost at Stage 9.** Convert the item's author tokens to a projected
  dollar figure using the cost model at the top of `retros/LEDGER.md`. Subagent
  notifications give a single token **total** (not the input/output/cache split),
  so the figure is a **blended estimate** — report it as an estimate, not a
  precise charge. Report both the raw tokens and the projection in the Stage-9
  retro, and append the ledger row.
- **Why:** capturing this while the author family is still cheap (or
  in-subscription) means that once the meter starts, the monthly cost at the
  current cadence is a known multiplication, not a surprise — and if the author
  family ever stops paying for itself, the per-role split shows exactly which role
  to revisit first (the bulk is authoring, not review).

## Running the review gates

- **Parallelize for wall-clock.** Background the Codex and author-family
  reviewers, then run the Claude `ce-*-review` skill inline so all three are
  working at once.
- **Codex runs through the codex plugin's tracked-job API.** A generic task
  *forwarder* returns "still polling" placeholders by design; the plugin's review
  path stores results per job, so use it. Launch detached at the code gate:
  `node "<codex-plugin-root>/scripts/codex-companion.mjs" adversarial-review --background --base <merge-base> "<load-bearing invariant(s) from Stage 5>"`
  — `adversarial-review` accepts focus text (plain `review` does not), which is
  where the invariants go so Codex hunts exactly the holes the feature exists to
  prevent. Capture the job id from the launch output, let Claude + the
  author-family reviewer run, then collect with `status <job-id> --wait
  --timeout-ms <N>` and `result <job-id>`. Never block the gate: if the job is
  still running at synthesis time, synthesize without it and fold the result into
  the author's fix pass.
- **Reviewers inspect the worktree FILES, not just the diff hunks.** Diff-only
  reads produce false "missing test / missing handling" findings when the behavior
  is covered in an unchanged region or an existing test. Tell every reviewer to
  read the actual files in the worktree, not only the diff.
- **Synthesis is Opus's job, not a vote count** — see the Synthesis rules section
  below. Then the author family implements the agreed fixes.

## Synthesis rules (Opus)

Synthesis is where the real saves happen — it is the product, not a formality.
Ensembles of similar models converge on shared blind spots and out-vote
minority-correct findings, so agreement is *corroborating evidence, never a
filter*. Apply in order:

1. **Dedup by fingerprint** (`file + line ±3 + normalized title`). On a match keep
   the highest severity and note which engines agree — 2+ engine agreement
   strengthens a finding; it never demotes a lone one.
2. **Invariant re-rating.** A finding any engine files as a "residual risk" /
   "edge case" that violates a load-bearing invariant named in the plan (Stage 5)
   is a **P-finding** — re-rate it. Never inherit a persona's severity label when
   it conflicts with the safety contract.
3. **Minority-report rule.** One engine alone flagging a safety/data/auth issue is
   the expected shape of a real cross-family catch, not noise. Engage it on
   evidence; never drop it because the others were silent.
4. **Confirmation is a deliverable on security-critical diffs.** Independent
   cross-family verification that a trust boundary holds is the second family
   doing its job — record it as such, not as "0 unique catches".
5. **No drop without verification.** Before dismissing any engine's P-finding as a
   false positive, verify it against the worktree files directly; for a judgment
   call, dispatch one validator subagent (no model override → Opus) rather than
   adjudicating alone. Log every drop + reason in the retro.
6. **Conservative on disagreement** — never widen severity/scope downward silently.

## Calibration

Match the ceremony to the risk — the pipeline is a default, not a straitjacket.

- **Full triple-engine** (both gates, all three engines): medium/large/risky
  items — schema + migration, auth/RBAC, payments/financial reporting, anything
  touching multiple files or business rules.
- **Trimmed** (gates run `ce-*-review` + the author-family grounded reviewer;
  **Codex skipped**): fires when ALL hold — ≤ ~50 changed code lines, ≤ 2 code
  files, no migration, no new attack surface (endpoint / input path / secret
  handling), and no business-rule math. **Domain beats size:** a tiny auth /
  payments / data diff stays FULL (a 9-line auth change is small but auth). Codex
  is skipped on trimmed items because its value lives in cross-cutting state/safety
  semantics that the trim conditions structurally exclude. (The author-family
  reviewer is kept even when trimmed: grounding/doc-drift issues are independent of
  diff size.)
- **Declare the tier at Stage 1, before creating the worktree, with the trigger
  values** ("FULL — migration + business-rule math" / "TRIMMED — 12 lines, 1 file,
  no migration"). An undeclared tier is a silent default, not calibration. Record
  the declared tier in the retro ledger.
- **The author-family reviewer is first-class.** A *different* instance of the
  author family, told to verify every claim against the real files and hunt the
  author's blind spots, concentrates its value in verification-grounded niches
  diff-scoped reviewers skip — plan-conformance, doc drift, storage shape, deploy
  reality, latent sibling bugs via clone comparison — so **brief it for those
  niches explicitly.** Two guards: (1) its leverage is grounding, not opinion — the
  self-preference-bias literature penalizes same-family *judgment*, not same-family
  *tool-grounded fact-checking*, so always instruct it to verify against real code;
  (2) severity and taste calls stay anchored to the cross-family engines (Claude
  personas + Codex) — the author-family reviewer proposes facts, synthesis weighs
  them.

## Resuming after a /compact or interruption — VERIFY LIVENESS FIRST (never two builds on one tree)

A background build **survives a `/compact` session restart** — compaction
summarizes context, it does NOT kill detached background processes. So after a
compaction (or any resume where a build "was running"), the prior run may STILL BE
RUNNING. Before you conclude it died or launch ANY resume/relaunch:

- **These do NOT prove a run is dead:** an empty `TaskList` (it does not track
  detached background workflows across a session restart), and a missing completion
  journal `workflows/<runId>.json` (an in-progress run has none yet either).
- **LIVENESS CHECK (do this):** inspect the run's agent transcripts at
  `<session>/subagents/workflows/<runId>/agent-*.jsonl`. If ANY file's mtime is
  ~now and its size is growing, the run is **ALIVE** — do not relaunch; let it
  finish, or `TaskStop` it deliberately. Treat a run as dead ONLY when its agent
  files are frozen (mtime well in the past) AND/OR a completion journal exists.
- **NEVER run two builds against one git working tree.** Two agents editing the
  same tree corrupt git + file state (and a duplicate may re-apply a migration to a
  shared DB) — exactly what worktree isolation prevents. One tree, one run.
- **Prefer not to `/compact` mid-workflow.** If you must, the handoff prompt MUST
  instruct the resumer to run the liveness check above BEFORE concluding anything
  or relaunching — never assume death.

## Defer to the project's own workflow

This skill is portable; the project owns the specifics. Read and honor the target
repo's `AGENTS.md` / `CLAUDE.md` for: the worktree path convention, the migration
gate (e.g. apply the production migration BEFORE the squash-merge), the
reviewer-dispatch and radius-check steps, the deploy/verify flow, and any env
caveats (blank local DB URLs, "don't `npm ci`", broken local build -> preview
build is the gate). When the project's documented workflow and this skill disagree
on a project-specific gate, the project wins.

## Quick checklist (per item)

```
[ ] 0. if RESUMING / after a /compact: LIVENESS-CHECK any prior run
       (subagents/workflows/<id>/agent-*.jsonl mtimes — ALIVE if growing) BEFORE
       any relaunch; never two builds on one working tree
[ ] 1. declare tier (FULL / TRIMMED) + worktree off main on a meaningful branch
[ ] 2. /ce-brainstorm  (only if scope/premise is genuinely open)
[ ] 3. plan authored by the author family  -> docs/plans/...-plan.md  [capture tokens]
[ ] 4. plan review x2  (ce-doc-review + author-family reviewer; Codex NOT at plan gate)
[ ] 5. Opus synthesizes -> author family fixes the plan -> re-read -> note invariant(s)
[ ] 6. /ce-work discipline; author family implements in the worktree; Opus verifies
[ ] 7. code review x3  (ce-code-review + Codex job-API + author-family reviewer, parallel)
[ ] 8. Opus synthesizes (Synthesis rules) -> author family fixes -> re-verify -> radius
       check -> migration gate if migrations -> PR -> merge -> deploy verify
[ ] 9. retrospective: per-gate tally + unique catches; roles held?; per-model read;
       metered-engine token & projected-cost line; propose + apply tweaks; log retro + LEDGER row
```
