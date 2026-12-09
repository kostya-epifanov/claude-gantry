# Changelog

## Unreleased

## 0.10.2

Patch: no new skill or flag. #77, merged directly, and integration PRs #67, #69, #71, #73 and #76 (#66, #68, #70, #72, #74, #75).

- **`scripts/check_pr_body.sh` no longer exhausts memory under mawk.** Its thematic-break pattern used a repeated group, which makes mawk 1.3.4 (the default awk on Debian and Ubuntu) allocate without limit on any line starting with `-`, `*` or `_`. One ordinary bullet list took an awk process to 23.8 GB and the machine down with it. The pattern also relied on a `\1` backreference, which awk does not define. Both are replaced by a small `is_rule()` function. Tested in `tests/cases/check_pr_body.sh`.
- **A guard-blocked review is no longer recorded as clean** (BASE-459). `lib/detect_stage.sh` reports `REVIEW:partial` when `review.md`'s `## Address now` is `None.` but a header line reads `Guard blocks: <text>` (`none`/empty and the same words in a body section do not count); it routes to ship like `clean`. `gantry:ship` quotes the line under `## Not proven by this run` when the review is current, and both drivers and `gantry:review --fix` treat `partial` as nothing-to-fix while reporting reduced coverage. Tested in `tests/cases/stage_phases.sh`.
- **`lib/risk_floor.sh` understands `**/<name>` floor keys** (BASE-371). A key such as `**/pyproject.toml` or `**/conftest.py` used to be compared as an exact path and never matched, so ship floored `bot/pyproject.toml` lower than CI's pr-risk check and wrote a `Risk level:` CI rejected. `**/<name>` now matches `<name>` at the repo root or at any depth, in both the lens matcher and the lens-file floor, so `FILE:` lines, `FLOOR:`, the lens trigger and `## Guarded changes` agree with CI. Documented in the script header, `skills/review/SKILL.md` and `docs/SKILLS.md`. Tested in `tests/cases/risk_floor.sh`.
- **`gantry:auto` and `gantry:auto-unattended` re-review once before ship when `review.md` is stale** (BASE-487). Four runs shipped `Risk level: unassessed` because the fix child was killed, timed out or the lead edited by hand, so `lib/review_fresh.sh` reported stale. New stage 5c (after QA, before ship): the driver gates the tree whenever the fix child did not finish or `review_fresh.sh` says stale, and stops on red; on `FRESH:stale` it then launches one read-only review child at `--tier medium` (once per run, guarded by `.claude/artifacts/review-first.md` as well as the journal), rechecks `review_fresh.sh` (the success test, not the launcher's exit) and carries unapplied `## Address now` items into `handover.md` so the PR body discloses them, whether or not the re-review finished; they are never applied, `review-fix` is never launched after it, a failed re-review restores the first `review.md` so its partial level is never published, and a second stale result ships `unassessed` with the reason. A fix child's launcher exit `1`/`3` no longer stops the run on its own; a red `GATE_EXIT:` or `STATUS:blocked` still does, otherwise it continues to 5c. Wording-only in the two driver skills, `docs/SKILLS.md` and `skills/auto/references/orchestration.md`. Tested in `tests/cases/rereview_before_ship.sh`.
- **`gantry:ship` publishes `Risk level: unassessed` when `risk_floor.sh` exits 2** (BASE-364). A malformed lens, or a script that could not run, used to leave the level to the review alone, so a broken lens plus a low review shipped `low` with no floor and no `guarded` label, and integrate would merge it. It now fails closed exactly as when no review ran: integrate skips the PR until the lens is fixed on the base branch (lenses are read from the base ref) and ship runs again. Wording-only, in `skills/ship/SKILL.md`, `skills/integrate/SKILL.md` and `docs/SKILLS.md`.
- **Review probes run in a throwaway clone, never in the real worktree** (BASE-466, BASE-392 part 2). New `lib/probe_clone.sh`: `create [--base <ref>]` makes a `git clone --local --no-hardlinks` of the worktree under review (never `--shared`) in a temp directory, applies the uncommitted tracked changes and the untracked files, drops the remote and records `<BASE>`, and prints `PROBE_DIR:<path>`; `remove <path>` deletes it, and each `create` sweeps clones older than a day. `gantry:review` makes it once (step 2a) and hands the path to the source-2 reviewer and every lens reviewer, removes it before the status is written, and when it cannot be made records `Probe coverage: reduced coverage` and tells reviewers to run no probe; it never falls back to the real worktree. `gantry-reviewer` runs every probe only in the clone path it is given. Not covered: source 1 (`/code-review`'s own finders take no brief), and a sub-agent that ignores the rule. The headless launcher allowlists `probe_clone.sh`. Tested in `tests/cases/probe_clone.sh`.
- **A lens file in the diff is guarded on its own** (BASE-365). `lib/risk_floor.sh` now prints `LENS_IN_DIFF:<path> <level>` — the strictest level any base lens assigns the path — or `LENS_IN_DIFF:<path> critical no-base-lens` when no base lens covers it, including a base with no lens at all. `gantry:ship` counts that level in `Risk level:` and `Floor:` (as `lens-file: <path>`), lists the file under `## Guarded changes` and adds the `guarded` label even when no lens fired, so a PR that only weakens a lens, or adds the first one, is no longer unguarded; a `no-base-lens` file is never described as judged by the base's version. `gantry:review` records it under `review.md`'s `## Risk`. Integrate's `--commits` use is unchanged. Tested in `tests/cases/risk_floor.sh`.

## 0.10.1

Patch: no new skill or flag. Integration PR #64 (#61, #62, #63).

- **`/gantry:integrate --unattended` records every in-lane stop** (BASE-471). Once the run's lane exists, a stop writes a three-line `integrate-stop.txt` (rule, reason, date) at the lane root, git-excluded and deleted on publish; the `lane` stop of a later run reads it and repeats the original cause instead of only "merge or remove". Tested in `tests/cases/integrate_unattended.sh`.
- **`lib/risk_floor.sh` keeps firing on a large file set, and fails loud when its matcher fails** (BASE-363). The changed-file list now reaches awk through a temp file rather than the environment, so a diff of several thousand paths no longer hits `argument list too long` and reads as "no lens fired"; any non-zero awk exit is now exit 2. Tested in `tests/cases/risk_floor.sh`.
- **`gantry:ship` keeps a launcher-written `## Guarded changes` section on refresh** (BASE-474). A section carrying `<!-- homebase-launcher-guarded -->` is never replaced by `None — no lens fires`; `lib/splice_pr_section.sh` leaves the body unchanged (apart from the CR / trailing-newline normalisation every splice applies), or appends only the lens bullets not already present. Tested in `tests/cases/guarded_launcher_section.sh`.

## 0.10.0

Minor: one new flag (`/gantry:integrate --unattended`) and a change to which PRs integrate takes. #58 (BASE-428) and #60 (BASE-429), each merged directly after its CI went green.

- **`/gantry:integrate --unattended` prepares an integration and publishes a draft without asking** (BASE-429). It reverses the earlier decision to ship no such flag, for the preparing half only. Every question the supervised skill asks has one fixed rule (`skills/integrate/SKILL.md`, *Unattended mode*): the computed queue is taken as printed, the lane's parent is the base, a conflict the PRs' intents do not settle skips that PR as `unresolved-conflict (unattended)`, and a `NO-GATES` baseline, an open lane the run is not on, a force-pushed PR already in the lane, a base-into-lane conflict, a lens that cannot run or a reset of a published merge stop the run. The PR opens with `gh pr create --draft`, is never marked ready or merged, and no comments are posted on the source PRs. The report opens with `UNATTENDED: published draft <url>` or `UNATTENDED: stopped — <rule> — <reason>`. Supervised behaviour is unchanged. Tested in `tests/cases/integrate_unattended.sh`.

- **`list_candidates.sh` judges CI on the latest run per check, and skips `hold`** (BASE-428). A re-run adds a second entry with the same check name to `statusCheckRollup`; only the newest (by `startedAt`, else `completedAt`) now counts, so a stale red `pr-risk` run no longer skips a PR whose later run passed. A re-run still in flight — including one queued with no timestamp yet — makes the class `pending`, which is a candidate, where it was `failing` before. `hold` joins `blocked`/`wip`/`do-not-merge` as a blocking label. Tested in `tests/cases/integrate_candidates.sh`.
- Known limits of BASE-428, not fixed here: push and pull_request runs of one workflow share a key, so a newer green push run hides an older red pull_request run; same-named checks from different GitHub Apps share one key too.

## 0.9.1

Patch: one new wrapper, no new skill or flag. #52, merged directly after its CI went green.

- **A box-wide heavy-slot lock around every gate** (BASE-405, #52). `lib/run_gates.sh` re-execs itself through the new `lib/heavy_slot.sh`, which takes one of `GANTRY_HEAVY_SLOTS` slots (default 1; 0 disables) before any check runs and releases it on exit, waiting while all slots are busy. Exit codes pass through unchanged. A nested gate inherits `GANTRY_HEAVY_SLOT_HELD` and does not wait on its outer gate's slot. Slot files live in `GANTRY_HEAVY_SLOT_DIR` (default `/tmp/gantry-heavy-slots-<uid>`); a process with a private `/tmp` must point it at a shared directory or the lock is per-sandbox. Each acquire prints `== heavy-slot: acquired slot=<i> slots=<N> waited=<s>s ==`. Documented in `docs/ARCHITECTURE.md`; tested in `tests/cases/heavy_slot.sh`.

## 0.9.0

Minor: one new flag (`run_gates.sh --fast`) and one new script (`lib/review_fresh.sh`), plus reviewer and prune fixes. Integration PR #55 (#49, #50, #51, #53, #54). #52 (BASE-405, heavy-slot lock) is not in this release: its CI failed shellcheck.

- **A reviewer stops and reports when a guard blocks a command** (BASE-403, #49). `agents/gantry-reviewer.md` and the briefs `/gantry:review` gives its source-2 reviewer and each lens sub-agent say: stop and report, never rebuild, split or encode a blocked command; an attempt to is a finding about the review. A block goes in the report and one `Guard blocks:` line in `review.md`'s header, never under `## Address now`.
- **`/gantry:prune-worktrees` counts a head merged into an `origin/integration/*` branch as merged** (BASE-407, #53). `detect_candidates.sh` names that branch in `merged_into` when no develop/master/main matched; a lane's own integration branch never counts as merged into itself. Tested in `tests/cases/prune_integration_merged.sh`.
- **`--model` now reaches a review child's sub-agents** (BASE-370). `lib/run_phase_headless.sh` exports `CLAUDE_CODE_SUBAGENT_MODEL` from `--model` (unset without it), `/gantry:review` passes it as `model` on each dispatch, and a `MODEL:` naming more than one model is a `NOTE:`.

**A stale review no longer sets the PR's risk level** (BASE-346). `gantry:ship` quoted `Risk level:` and
the blast radius from `review.md` without checking they still described the branch, so content changes landing
after the review left the old level on the PR — and `/gantry:integrate`'s `## Risk` summary took its
maximum from it. A review of an older diff now counts as a missing one.

- **`lib/review_fresh.sh` (new).** `FRESH:yes|stale|absent|error` for `review.md` against the tree: the
  branch, and the token `diff_fingerprint.sh` prints for `base:`. `gantry:ship` runs it before reading the
  review (stale or unverifiable → `Risk level: unassessed`, bullets say the risk was not assessed, nothing
  quoted from the file, so the pr-risk check fails and integrate skips the PR until `/gantry:review` runs
  again); `/gantry:review --fix` runs the same comparison (`--findings`). Tested in
  `tests/cases/review_fresh.sh`; added to the review children's allowlist.
- **`review.md`'s `applied:` line gains `diff=<token>`**, the tree after the fixes, so a fixed review
  reads fresh and an unfixed one stale.
- **`lib/diff_fingerprint.sh` is now content-keyed**: the token hashes each changed path's content against
  the merge-base, not `git status` or diff text, so committing the reviewed tree (ship does) and a
  fetch that moves the base leave it alone. Any `review.md` written before this release carries the old
  token and reads stale: re-run `/gantry:review`.

**An optional fast in-run gate for unattended runs, recorded in the journal** (BASE-420). A
detached run paid for the full suite after implement and again after review fixes, though a full
gate runs before merge anyway.

- **`lib/run_gates.sh --fast`.** Hands `GANTRY_GATE_MODE=fast` to a repo-owned `.claude/gates.sh`,
  which decides what its fast gate runs (`examples/gates.sh` documents the variable). Without the
  flag the gate is handed `full` — set from the flag only, never inherited, so the readiness hook
  and `/gantry:integrate` keep the full suite even inside an environment that carries the variable.
  With no `.claude/gates.sh` there is nothing to narrow and the full detected suite runs. Every
  exit path prints `== gate mode=<fast|full> requested=<fast|full> seconds=<n> ==`. Exit codes are
  unchanged. Tested in `tests/cases/gate_fast_mode.sh`.
- **The unattended chain uses it.** `/gantry:implement` and `/gantry:review --fix` run
  `--strict --fast` under `mode: unattended`; supervised runs, qa, integrate and the hook do not.
  `review.md`'s closing line gains `mode=<m> seconds=<n>`, beside BASE-346's `diff=`:
  `applied: <date> gate=<exit> mode=<m> seconds=<n> diff=<token>`.
- **The journal records it.** The `gate` event gains optional `gate_mode` and `seconds`
  (`journal_append.sh --gate-mode fast|full --seconds <n>`), absent on older lines. `gate_mode` is
  the mode handed to the gate, not proof that a repo gate narrowed anything.

## 0.8.0

**Review lenses, a `## Risk` section on every PR, and guarded changes** (BASE-341). The protection a
guarded path needs is a careful read of the diff before merge, by a reader pointed at the right
lines — not a supervised session where the approach was never in question. Every PR now carries a
risk assessment that the agent which wrote the change never writes.

- **`lib/risk_floor.sh` (new).** A target repo may keep `.claude/review-lenses/<name>.md`: `floors`
  (path keys — a trailing `/` is a directory prefix, anything else an exact path — each with a
  level `low < medium < high < critical`), an optional `defer: never`, and a prompt body. The
  script reads the lenses **from the base ref**, never the worktree, matches them against the diff
  from the merge-base (committed, working-tree and untracked changes), and prints each fired lens's
  matched files and floor. No model is involved. `--commits` does the same for a set of commits (a
  merge counts only the files its resolution wrote), and `--body` prints a lens's prompt from the
  base. A malformed lens is exit 2, never a silently unguarded path. Tested in
  `tests/cases/risk_floor.sh`.
- **`/gantry:review`** runs each fired lens as its own fresh-context reviewer sub-agent, in
  addition to `/code-review`, and writes `## Lens: <name>` (findings, then a *what to look at* note
  per matched file) and, on every review, `## Risk`: `Risk level:` and a blast radius of exactly
  *Breaks if wrong*, *Live after merge* and *Rollback*. A `defer: never` lens's findings are never
  handed over: each is fixed, or recorded as an `Open risk:`.
- **`/gantry:ship`** writes `## Risk` (the highest of the review's level and every fired floor,
  one step higher for an open risk; `unassessed` when no review ran) and, when a lens fired,
  `## Guarded changes` — every matched file from `risk_floor.sh` with its note, and every open risk
  — and labels the PR `guarded`, creating the label if needed and never failing the PR over it. The
  refresh of an open PR's body now covers these sections too (`handover_body_state.sh --section
  risk`), so a PR opened before this release gains them on the next `/gantry:review` +
  `/gantry:ship`.
- **`/gantry:integrate`** skips a PR whose body has no `## Risk` or no assessed level
  (`list_candidates.sh`: `RISK:` line, skips `no-risk-section` and `risk-level:<word>`), and its
  PR carries `## Risk summary` (overall level, a `PR | Risk level | Guarded files` table, the union
  of blast radii), `## Guarded changes` per source PR, and `## Lines written by the integration` —
  the lenses run on exactly the integration's own commits, or `None.`.
- **`lib/run_phase_headless.sh`** allows the review child `risk_floor.sh`, the fifth read-only
  script on its allowlist.
- **`scripts/check_pr_body.sh`** treats the `## Risk` block's labeled lines (`Risk level:`,
  `Floor:`, `Lenses:`, `Blast radius:`) as structure, so the block ship writes no longer reads as
  a hard-wrapped paragraph.

**Upgrading.** PRs already open have no `## Risk`, so `/gantry:integrate` skips them until
`/gantry:review` and then `/gantry:ship` run on their branch.

**`/gantry:auto --explain` opens a supervised run with a plain-language explainer of the task**
(BASE-332). A run started from a bare tracker id never said what it was about, so the person
watching had to leave the session and read the issue. With the flag, the first thing the run
prints, before it creates the worktree and also under `--here`, is a short explainer written for
someone who has not read the issue. Nothing is written to disk and nothing is asked. `auto` only:
`auto-unattended` does not recognise it. `tests/cases/auto_explain_order.sh` checks that the step
sits ahead of the worktree stage.

**`/gantry:auto` stops once, at the grill, and opens a draft PR** (BASE-333). The checkpoint in
front of ship ("Commit, push, and open the PR?") is gone: by then the gate is green and review and
QA are done, and nobody had ever answered no. The plan approval at the end of the grill is now the
run's only human stop, and ship is invoked with `--draft`, because nobody confirmed the commit, the
push or the PR. Under `--lead` the PR is a draft too. Stages after QA are renumbered: Ship is
stage 6, Report stage 7.

## 0.7.1

**`/gantry:ship` checks that the tree is clean after every commit it makes, before it pushes**
(BASE-141, #36). A commit takes only what was staged when it ran, so a file edited later, or left
out by partial staging, used to be pushed without that change and without a word. This happened
on a real lane. The new `skills/ship/scripts/assert_clean_tree.sh` runs after stage 2's commit and
after the `--review-fix` commit. If anything is outstanding, ship names every path, including files
left out on purpose, and stops with no push and no PR. A check that cannot run is a stop too. A
clean tree changes nothing. `tests/test_ship_clean_tree.sh` covers it, and `tests/run.sh` now also
runs `tests/test_*.sh`.

**A headless review child leaves the worktree as it found it** (BASE-142, #35). Its finder
sub-agents share the worktree, so `skills/review/SKILL.md` now says that what is pre-existing is
only the diff and the `git status` from the start of the review. Nothing the child's own agents
create or delete is reported as a lane defect. Throwaway scripts go to the harness's scratchpad, or
are not written at all. The rule is prose only; nothing enforces it yet.

**`lib/ensure_excluded.sh` takes its lock with `noclobber`, not `mkdir`** (#43). GitHub's Ubuntu
runner now ships uutils coreutils, whose `mkdir` can report success to more than one racing caller.
Two lanes could then rewrite `.git/info/exclude` at once, and one would lose the other's pattern.
That turned CI red on PRs that never touched the script. The lock is now a file created under
`set -C`, and a directory lock left behind by the old version is still cleaned up as stale.

**Smaller fixes**
- `gantry:auto-unattended` journals its stage-3 transition as `critique → implement`, not
  `grill → implement`. Unattended runs have no grill phase (BASE-145, #37).
- `docs/SKILLS.md` gives `/gantry:plan`'s full usage, including `--task <id>` (BASE-146, #38).
- `/gantry:integrate`'s stage 9 example uses the lane-scoped `refs/integrate/<lane-branch>/pr/<n>`
  ref, which the rest of the skill fetches. The old unscoped ref made stage 9 fail with exit 2
  (BASE-147, #39).
- `/gantry:integrate` briefs its reviewer with `origin/<BASE>..HEAD` instead of the local base, so a
  stale local branch no longer hands the reviewer the wrong set of merges (BASE-148, #40).
- **A first eval suite scores `gantry-critic` and `gantry-reviewer` instead of reading them.**
  `tests/` proves that the scripts keep their exit-code guarantees and says nothing about whether the
  agents produce good work: every edit to an agent's prose so far has been judged by reading the
  prompt, which is an opinion about a prompt rather than a measurement of its output. `evals/` holds
  five `claude plugin eval` cases — two seeded and one control for the critic, one seeded and one
  control for the reviewer. Each seeded case plants a defect with a known right answer (a plan step
  calling a helper the source does not have, an acceptance criterion no step touches, a stale caller
  outside the diff) and its grader names that defect, so it fails when the defect is not reported. A
  control's grader names the absence of one, so an agent that always finds something is caught. No
  case needs `--allow-tools` or a scaffold script, and every case declares a turn and time bound, so
  a full run has a known cost ceiling. It is a floor, not a benchmark, and the instrument for the
  later topology questions that need a score to answer.

  A run spends API credit, so the gate does not run one. `scripts/check_evals.sh` is the free half:
  it reads every `case.yaml` without the CLI, a credential or the network, and fails on a tool outside
  the ungated set, a scaffold script, a missing bound, a grader the harness would silently ignore, or a
  `change.diff` that no longer applies to its fixture. `scripts/verify.sh` runs it, and
  `tests/cases/check_evals.sh` holds each of those failures to a red exit. `evals/results/` is
  git-ignored. `docs/EVALS.md` states how to run the suite, what it costs roughly, how to add a case,
  and what the scores do and do not prove.

## 0.7.0

**`/gantry:integrate` reconciles the docs for the combined tree before the review** (BASE-71).
Each source PR documents its own change alone, against the base it was cut from, so a merge that
goes through cleanly can still leave the docs wrong: two PRs that each added a skill leave the
count one short, two changelog entries describe one change, a flags list names a flag the other PR
renamed. Nobody saw that drift until a human read the integration PR.

A new stage 7 sits between the merge loop and the reviewer. It collects the doc surfaces each
included PR touched or should have — `git diff --stat origin/<BASE>..HEAD` over the markdown, plus
each PR's *What this change is for*, re-read rather than remembered because a resumed run is
usually a different session — and checks the combined tree against the docs the repo keeps: the
skill-count line, the skills table and the shared-flags list in `docs/SKILLS.md`, the README
sections that name a skill or a flag, a `CHANGELOG.md` entry per included PR. A surface the repo
does not keep is nothing to check, never something to create. Any fix is one `integrate: docs`
commit of its own, staged by path (never `git add -A`, which would sweep the readiness hook's log
in), with the gate run after it like after any other commit: two fix attempts in separate commits,
then `status: blocked`. The reviewer is given the docs commit with the resolutions, and the PR body
carries a `## Docs` section that is never skipped — `no docs change needed` is information.

**Changed**
- **`skills/integrate/SKILL.md`** — the docs stage; Review, Checkpoint, Publish and Report are now
  stages 8–11. The reviewer's brief names the `integrate: docs` commit; the report lists it.
- **`skills/integrate/references/pr-body.md`** — the `## Docs` section, after *Fixes made during
  integration*.
- **`skills/integrate/references/merge-loop.md`** — `NEXT:nothing` routes a re-run through the
  docs stage, which gates first, rather than straight to the review: a lane that stopped on a red
  docs gate has nothing in git marking it.
- **`tests/cases/integrate_flat_commands.sh`** — cuts the docs stage out by heading, proves every
  column-zero command there sits inside a fence (the scanner skips an unfenced line, so a `;`
  appended to each command must be reported exactly as many times as there are commands), and runs
  the same scanner over the region, so a non-flat command there is named as such.
- **`tests/cases/integrate_docs_stage.sh`** — the stage order, the stage numbers running 0–11
  without a gap, the specific column-zero commands in the docs region (and no `git add -A`), the
  report line, the `## Docs` heading, the re-run row, and the `docs/SKILLS.md` description.

**`/gantry:plan-grill` becomes two phases: `/gantry:plan-critique` and `/gantry:grill`.** The old
phase did two jobs that pull in opposite directions. It dispatched a cold critic — the one read in
the chain not written from inside the plan's own assumptions — and then compressed what came back
into a count ("4 findings, 2 folded in, 1 noted") and asked a binary *"Proceed with this plan?"*.

A critic attacks a plan from inside the plan's approach: it hunts steps that will fail, missing
migrations, unfalsifiable criteria. Every one of those presupposes the approach is right. Nobody
asked *is this the way to get what the task came for* — the question with the most leverage at plan
time, and the one a human can answer and a critic cannot. Meanwhile the reasoning that lets an
owner catch a wrong premise in a sentence, why approach A loses to approach B, was exactly what got
thrown away.

So the split is along mechanism versus interface. **`/gantry:plan-critique`** is the old phase minus
every `AskUserQuestion`: headless, dispatches `gantry-critic` on every path, records the pass under
`## Critique`, sets the new `status: critiqued`, and leaves every fork open. **`/gantry:grill`** is
new and human-only: it explains the problem, asks in up to `--rounds N` rounds (default 3, or 1
under `--lead`) where every question leads with a recommendation and every option is priced by what
it costs — the recommended one included — then writes a `## Decisions` section into `task.md` and
closes with a terminal question that **is** the plan approval. A reply meaning "go with your
recommendation" ends the dialogue in one step, and each remaining fork is recorded as *decided by
recommendation, unconfirmed* rather than as a confirmation nobody gave.

**`gantry:auto` now has exactly one `AskUserQuestion` checkpoint**, the one before the side effects.
Grill's terminal question replaces the plan-confirmation checkpoint, and both of the driver's fork
rounds are gone — `plan` records forks instead of asking them, and grill is the one asking moment.
Removing a stage renumbered the rest: ship is stage 7 and the report stage 8.

**`gantry:auto-unattended` loses the conversation and keeps the critique.** `grill` is human-only
and absent from that chain; `plan-critique` is headless and stays. Dropping both would have left
`plan → implement` with nothing in between, and made the first independent read of anything happen
after the code was written. Those runs reach `implement` at `critiqued`, which it accepts without a
warning for that reason; `planned` still warns, and now names `/gantry:grill` as the cheaper path.

**The reasoning finally reaches the reviewer.** `gantry:ship` quotes `task.md`'s `## Decisions` into
the pull request body. The old `## Grilled` log lived in `plan.md`, which ship does not quote, so
the argument behind an approach never left the worktree.

**New status: `critiqued`, between `planned` and `grilled`.** The three now say who has read the
plan — `planned` drafted, `critiqued` a critic read it, `grilled` a human agreed and every fork is
closed — and only the last is an approval. `lib/detect_stage.sh` maps
`planned → PHASE:critique → NEXT:/gantry:plan-critique` and
`critiqued → PHASE:grill → NEXT:/gantry:grill`. The readiness hook is untouched: it still arms on
exactly `implementing`, and `tests/cases/hook_inert_unless_armed.sh` now proves `critiqued` leaves
it inert. `tests/cases/stage_phases.sh` covers the new status and, for the first time, the `NEXT:`
mapping — a correct `PHASE` with a stale `NEXT` sends someone to a command that does not exist.

`plan`'s own rule changed with it: it sets `status: planned` once the draft is complete, **whether
or not a fork is open**, where through 0.6.x an open fork held it at `planning`. It had to move,
because `planning` routes to `NEXT:/gantry:plan` — the chain's signpost pointing back at the phase
that just finished. Dispatch is still protected by `/gantry:implement`'s unchanged `FORKS:open`
refusal and by grill, which will not reach its approval while an entry is unchecked: two guards
that read the forks directly rather than a status standing in for them.

**Breaking, with no alias.** `/gantry:plan-grill` is gone — muscle memory and anything scripted
against the command name both need updating. And note the name reuse: before 0.4.x `/gantry:grill`
*was* the cold critique, which is why it was renamed to `plan-grill` in the first place. It now
means the conversation. An alias would have made that ambiguity permanent instead of loud once.

The always-on context budget rose from ~2,124 to **~2,230 tokens** (6,612 characters across 17
components, measured with `claude --plugin-dir . plugin details gantry`), and
`scripts/context_budget.sh`'s ceiling from 6,600 to 6,950. Most of that was not the new skill: both
driver descriptions name the chain in prose, so one command name becoming two grew `auto` as well —
the second-order drift that ceiling exists to make visible.

**A task that carries a tracker id carries it everywhere.** When the task text starts with an id
(`BASE-71 integrate should update docs`), names a tracker URL, or is given `--task <id>`, the
drivers name the branch and worktree `<type>/<ID>-<slug>`, `task.md`'s `id:` is the tracker id, the
journal's `task` field is that same id, and `gantry:ship` puts `<ID>: ` at the front of the PR
title and a `Tracker:` line in the body so Linear's GitHub integration links the PR to the issue.
A task with no id is named exactly as before, and `--branch <name>` still wins verbatim.

The id and the explicit branch come from a script rather than prose: `lib/task_id.sh` reads the
driver's argument string from a file, the way `lib/lead_reply.sh` reads a reply, and reports
`ID:`, `SOURCE:`, `BRANCH:` and the remaining `TEXT:`. A tracker id is `[A-Z][A-Z0-9_]*-[0-9]+`,
uppercase on purpose, so `utf-8` and `covid-19` in a task description stay words — and `--task`
and `--branch` are flags only ahead of the task text, so a task that mentions them in prose keeps
its words.
`tests/cases/task_id.sh` covers the sources, the precedence, the copied URL shapes and the
refusals.

**A `qa` phase runs the task's e2e scenarios against the built app — repo-first, reported, never
enforced.** The gate proves the tree with an exit code and the review reads the diff; neither one
runs the product, and for a mobile or web app the question a reviewer still answered by hand was
"does the feature work when I tap through it?". `task.md` has declared `verification.automated.e2e.scenarios`
since 0.2 and no phase consumed the block. Now `/gantry:qa` does, between `review` and `ship`. The
plugin does not know the word Maestro: the repo supplies the driver (`.claude/agents/qa.md`, whose
`tools:` line is the boundary) and the environment (`.claude/qa-env.sh`, with the gate's exit-code
shape), and gantry supplies the contract. There is deliberately **no default `gantry-qa` agent** — a
published plugin cannot pick a stack, and a reviewer must never hold a tool that taps real UI — so a
repo with neither file gets one `no-agent` line and the chain continues, the same stance as the
`gantry-profile` contract. The verdict blocks nothing on its own; what blocks is `.claude/gates.sh`,
which is also where a flow file the qa agent wrote ends up, so a scenario explored once by judgment
is enforced from then on by a script.

**Added**
- **`skills/qa/SKILL.md`** — detect the stage (stops on `implementing`, skips on no contract); resolve
  the role (`no-agent`, or `unrunnable` when the agent has no env script beside it); read the
  task's declared scenarios or derive two to four from the acceptance criteria the diff touches,
  saying which; run `.claude/qa-env.sh` (`0` up · `1`+ setup failed · `2` could not run — non-zero
  is `unrunnable`, never a fail); dispatch the repo's `qa` agent with paths and take back one
  verdict per scenario (`pass`, `fail`, `could-not-reach`) plus the evidence and any flow files;
  triage failures through `review`'s own steps 3, 4 and 6 by reference; `--fix` repairs in scope,
  re-runs the gate and re-runs the failed scenarios once; ask (or hand over, unattended) about flow
  files; write `qa.md`. Blocks on exactly one thing: a verified failure that falsifies a stated
  acceptance criterion and was not repaired.
- **`qa.md`** — the fifth artifact: `outcome:` (`exercised`, `unrunnable`, `no-agent`,
  `no-scenarios`), the agent's `tools:` line, the env exit, one line per scenario with its verdict
  and observation, the flow files, and an `applied:` line after `--fix`. Written on every run that
  got past the stage check, never committed.
- **`lib/detect_stage.sh`**: `QA:absent|exercised|unrunnable|no-agent|no-scenarios|unknown` from
  `qa.md`; `E2E:present|none|absent` from the task's `e2e.scenarios` block, with the same
  permissive-toward-`present` rules as `HUMAN_ONLY:`; `QA_ROLE:` and `QA_ENV:` for the two opt-ins.
  `PHASE` and `NEXT` are unchanged — the verdict is not a state on the chain's machine.
- **`gantry:ship`** composes a second fixed heading, **`## Exercised by this run`**: on
  `QA:exercised` the scenario lines of `qa.md` verbatim with the agent's `tools:` line; on any other
  value one line saying why not. Declared scenarios that were not run land under the existing
  `## Not proven by this run`, verbatim, with the reason — the contract promised them and the run
  did not keep them.
- **Drivers**: `gantry:auto` stage 5b invokes `/gantry:qa --fix` after the review children and
  before the side-effects checkpoint; `gantry:auto-unattended` stage 5b invokes `/gantry:qa`
  without `--fix` (a UI-driven fix nobody watched is the wrong kind of autonomy), journals a `qa`
  stage and phase, escalates `qa-criterion-false` on a block, and journals `unexercised-e2e`
  disclosures from ship's report. Both run it in their own session — the heavy context is the
  sub-agent's, and there is no author bias to shed.
- **`examples/qa-env.sh`** and **`examples/agents/qa.md`** — the two starters a repo copies in.
- **Tests:** `tests/cases/stage_qa.sh` (the e2e parser's three states including the template's
  commented sample, the block sequence at the key's own indentation, a `scenarios:` key under
  another parent, every `QA:` value, the opt-in lines, and `PHASE:` still last).

**Changed**
- The artifact set is five: every `ensure_excluded.sh` call that named `/review.md` now names
  `/qa.md`, `.gitignore` lists it, `lib/gate_coverage.sh` sets it aside, and `scripts/verify.sh`
  requires a call naming any of `/task.md`, `/review.md`, `/qa.md` to name all three.
- The task template's sample e2e scenario is **commented out**, like `human_only`'s placeholder: a
  live one would have put a scenario called "scenario name" under *Not proven* on every pull
  request now that something reads the block.
- `scripts/context_budget.sh` ceiling 6,950 → 7,600 characters. On its own branch qa measured
  6,809 against 7,150 (its description is 551 of it); combined with the `plan-grill` split above,
  the 0.7.0 tree measures 7,227 across 18 components, and always-on reads ~2,456 tokens, qa ~180
  of it.
- `lead.md` gains `qa`'s two questions (an ambiguous failure, the flow files), both `fork`.

**The review phase runs in a fresh headless child session.** `gantry:auto` and
`gantry:auto-unattended` invoked every phase in the driver's own session, so by the time
`/gantry:review` ran that session carried the plan, the critique and the whole implementation — in
the one `auto` run on disk, `/code-review` started at 187k tokens of context and ran inline, with
`Bash` and `Edit`, dispatching no sub-agent. The diff was reviewed by the model that wrote it. Both
drivers, and `gantry:ship --review`, now launch `claude -p "/gantry:review --headless …"` in the
worktree through a launcher, wait for it, and read its results from disk. The child can write only
the chain's artifacts, by a path-scoped allowlist the harness enforces; the fix is a second child
running `gantry:review --fix`, which applies what the first one recorded instead of reviewing again.
The phase skill keeps carrying the procedure — only where it runs changes.

**The chain's artifacts survive a prune, and a handover reaches the pull request whenever it was
written.** Two failures with one root. `git status --porcelain` does not list ignored files, so a
worktree holding `task.md`, `plan.md`, `handover.md`, `review.md`, its journal and its gate logs
reports **clean** — and `git worktree remove` deletes the directory with rc 0 and no warning
(verified on git 2.55: an ignored file goes silently, a non-ignored untracked file aborts the
removal). The exclusion that keeps the artifacts out of the diff is what makes git willing to
destroy them. Meanwhile the pull request body was write-once, composed at `gh pr create`, while
`handover.md` is normally written *after* that because `/gantry:review` is what produces one: PR #30
here was opened at 2026-10-21T23:48Z, its handover written an hour later, and the body still read
*"No `handover.md` was written"* while the file held two verified findings — with the worktree one
merge away from a prune that would have deleted the only copy. Now `detect_candidates.sh` reports
per worktree what it is holding, `prune-worktrees` shows that in its summary and in the question it
asks and archives it outside the repo before each removal, `sync` names it in the report that hands
off, and `ship` refreshes a stale handover section in an existing body.

**Added**
- **`lib/run_phase_headless.sh`** — builds and launches the child (`--output-format json`,
  `--name gantry-<phase>-<branch>`, `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`, `--permission-prompts
  none`, `dontAsk` with `Edit(<artifact>)` and `Edit(//<root>/<artifact>)` for `review.md`,
  `handover.md` and `task.md` plus `Skill(gantry:handover)` for the review child — the absolute form
  because a `cd` inside one Bash call persists and the relative rule then misses the root; the Skill
  rule because a plugin skill is denied under `dontAsk` without one, both observed in a real run —
  `acceptEdits` plus the Skill rule for the fix child, and Bash rules in both quote forms for `run_gates.sh`,
  `ensure_excluded.sh`, `detect_stage.sh` and `diff_fingerprint.sh`), removes an earlier run's result
  files first, writes the child's JSON under `.claude/artifacts/headless/`, verifies the artifact
  the phase promises, and prints fixed labeled lines — session id, model, effort, turns, cost, every
  permission denial, `GATE_EXIT:` after the fix child — with the child's result text last inside
  delimiters. Exit `0` only when the child completed and left its artifact; denials are reported and
  never fatal on their own. `--plugin-dir` is forwarded so a checkout's skills run in the child.
  The child is launched **detached**, in a session of its own (`setsid`), with
  `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP=1`: a Claude Code session reaps its own background
  tasks on a `memoryPressure` event from its runtime, and a driver runs the launcher as one of
  those. Measured over an A/B run of five lanes, that reaper killed review children at 0.6, 0.8,
  0.9, 1.1 and 2.9 GiB host memory free against one survivor at 1.6 GiB — host memory does not
  predict it, the message ("stopped because the system is running low on memory") names the wrong
  cause, and two lanes running the identical command went 6-for-6 killed and 0-for-1 killed. Only
  this topology was exposed: an in-session review has no background task to reap. Because the
  variable is read in the driver's process, where a skill cannot set it, the fix is the detach. A
  launcher that is itself reaped leaves the child running, and re-running the same command
  **attaches** to it by its `.pid` instead of paying for a second review of the same diff.
  `--timeout <seconds>` (default 7200) bounds the wait and stops the child it was waiting on.
  With no `setsid` on `PATH` the child runs inline and a `NOTE:` line says it is exposed.
- **The child is told the one way to call a gantry script that the tool boundary can match**, and
  the rules now carry the variable spelling too. A Bash rule matches the **literal text** of a
  command, while `skills/review/SKILL.md` tells the child to run `bash "$GANTRY/lib/x.sh"` — a
  spelling no emitted rule matched. Children that passed did so because they happened to expand the
  variable and write the absolute path themselves; it was luck, not a contract. In the A/B run one
  lane's review followed the skill's own `cd … && GANTRY=… && bash "$GANTRY/…"` idiom, took **19
  denials**, lost `diff_fingerprint.sh`, and wrote HEAD/base SHAs into `review.md` where the
  fingerprint belongs — an artifact `--fix` must refuse — while the launcher still exited `0`. Now:
  the prompt names the resolved `lib/` path and states the convention (whole command, absolute path,
  no `cd` prefix, no assignment prefix, no variable), the skill's headless section says the same and
  tells the child to report a denied script rather than substitute a value for it, each script's
  rule is additionally emitted in both literal `$GANTRY` forms, and a `review.md` whose `diff:` line
  is not a fingerprint raises a `NOTE:` saying `--fix` will refuse it as stale. A compound command
  is still undeniably deniable — nothing can rescue that — which is why the convention is stated to
  the child rather than worked around.
- **`NOTE:<line>`** in the launcher's output, after `RESULT_FILE:` and before `REASON:` — zero or
  more: the detach or the lack of it, an attach to a child an earlier launcher left running, and
  the one a caller most needs to see, that **no `--model` was given**. A child without `--model`
  does not inherit the driver's model: it takes the user default from `settings.json`. In the same
  A/B run a driver pinned to Sonnet reviewed on Opus because a `/model` command in an unrelated
  session had just saved that default. The three drivers now pass `--model` on every launch —
  `--review-model`'s alias when given, otherwise their own model.
- **`lib/diff_fingerprint.sh <base>`** — one token for the diff plus untracked state, including
  the content of untracked files. `review.md` records it; apply mode refuses on a mismatch.
- **`review.md`** — the fourth artifact: branch, base, fingerprint, source, tier, the two tallies,
  and the address-now findings (or `None.`). Written on every review, never committed, never quoted.
- **`REVIEW:absent|pending|applied|clean`** from `lib/detect_stage.sh`, permissive toward `pending`;
  a `reviewed` task with a `pending` file reports `PHASE:review` and `NEXT:/gantry:review --fix`.
- **`--headless`** on `gantry:review`: defer an ambiguous finding instead of asking, in every mode.
- **`--review-model <alias>`** and **`--review-effort <level>`** on `auto`, `auto-unattended` and
  `ship`, reaching the child as `--model` and `--effort`; absent, the child inherits the user's
  defaults.
- **`session`** on the journal's `phase` event, and `review-fix` as a phase name;
  `headless-child-failed` as an escalation reason.
- **`scripts/verify.sh`** checks that every `ensure_excluded.sh` call under `skills/` naming
  `/task.md` also names `/review.md`, and that `review.md` is not tracked at the root.
- **Tests:** `tests/cases/headless_launcher.sh` (a fake `claude` that records its argv
  NUL-delimited; exact-element checks of the prompt and every allowlist rule per phase; success,
  success without the artifact, `is_error`, `max_turns`, a non-zero exit, denials, stale `.done`
  removal), `tests/cases/diff_fingerprint.sh`, `tests/cases/verify_artifact_set.sh`, and the
  `REVIEW:` and `session` cases in `stage_phases.sh` and `journal_append.sh`.
- **`docs/ARCHITECTURE.md` § Headless phases** — why review is first, how the read/write split is
  preserved by an allowlist on the child, what the orchestrator's context holds afterwards, and the
  limits.
- **`lib/worktree_artifacts.sh`** — which chain artifacts a worktree holds, from the filesystem,
  because git cannot answer it. Two arrays: the contract's four root artifacts, and the run state
  (`journal.jsonl`, a non-empty `.claude/artifacts/`). `-` for none, exit 2 for a path that is not a
  readable **and traversable** directory — `-x`, not just `-r`, because the `-f` tests need
  traversal: a mode-400 worktree would otherwise answer `-` and be removed with its handover in it.
- **`lib/archive_artifacts.sh`** — copies them to
  `~/.claude/sessions/<repo-slug>/worktrees/<date>-<branch-slug>-<sha8>/` and prints `ARCHIVE=` plus
  a `COPIED=` line per item. Exit 0 covers "nothing to copy", so a worktree with no artifacts stays
  prunable; non-zero names what failed, and `prune-worktrees` then refuses to remove that path. The
  directory is reused and overwritten on a retry by design: the `<sha8>` distinguishes two tips, not
  two prunes.
- **`lib/session_paths.sh`** — `slugify`, `repo_slug` and `sessions_dir`, so the archive and
  `gantry:preserve` cannot drift apart on where "outside the repo" is.
  `skills/preserve/scripts/doc_path.sh` sources it; its own output is unchanged, error paths
  included, which is why the lib defines functions and sets no shell options. The source itself is
  the one exception to doc_path's print-the-lines-anyway rule: without `-e` bash walks past a failed
  `.`, and the script used to print `DOC=/<date>-session.md` — the filesystem root — and exit 0, so
  a missing lib is now exit 2.
- **`lib/handover_body_state.sh`** — `CURRENT` | `STALE` | `MISSING` | `NO-HANDOVER` for a body
  against a handover file, decided by a digest marker ship leaves in the body as an HTML comment.
  `--marker` prints that line, so the digest has one definition. Only an equal marker is `CURRENT`:
  a crude rule that rewrites each pre-marker body once and then converges, chosen over an earlier
  design that tried to infer currency from each item's file citations — which `skills/handover`
  guarantees no item has. Marker and heading are both matched **outside fenced blocks**: this repo
  documents the marker, so a body explaining the mechanism is where one gets quoted, and the scan
  stops at its first hit — a quoted wrong digest would pin the body to `STALE` and have every run
  re-splice over a hand-edit, a quoted right one would suppress the refresh entirely.
- **`lib/splice_pr_section.sh`** — replaces one `## ` section and prints the result, with the
  boundary rules in its header: the first match outside a fence, ending at the next `## ` outside a
  fence; more than one match is exit 1 with nothing printed; an absent heading inserts before
  `## Not proven by this run` or appends. `\r` is stripped unconditionally — the premise that GitHub
  can return CRLF is recorded as **unverified**, and the mitigation costs one line either way.
- **Six new test cases** — `session_paths`, `worktree_artifacts`, `archive_artifacts`,
  `prune_candidates_artifacts` (the first test of `detect_candidates.sh` at all) and
  `handover_pr_body`, plus the array-vs-exclusions controls in `verify_artifact_set`.
- **Three `scripts/verify.sh` checks** — `ROOT_ARTIFACTS` against the `ensure_excluded.sh`
  arguments under `skills/`; `prune-worktrees` running `archive_artifacts.sh` before
  `git worktree remove`, judged on fenced lines only; and the literal row format appearing in both
  consumers and in the script that emits it.

**Changed**
- Where review runs: `auto` stage 5, `auto-unattended` stage 5 and `ship --review` /
  `--review-fix` launch headless children and never invoke `/gantry:review` in their own session.
  The "commit the review's edits separately" rule and the re-detect in ship are unchanged.
- `gantry:review --fix` is stage-aware: with `REVIEW:pending` and `status: reviewed` it applies the
  listed findings, re-runs the gate, and appends `applied: <date> gate=<exit>`; with `pending` and
  any other status, or a fingerprint mismatch, it stops and names `/gantry:review`. It also stops
  on `status: implementing` in every mode.
- The artifact set is four: every call that asserted `/task.md /plan.md /handover.md` now names
  `/review.md` too, `.gitignore` lists it, and `lib/gate_coverage.sh` sets it aside with the others.
- `PHASE` and `NEXT` for `status: reviewed` depend on `REVIEW:`: `pending` keeps the task at the fix
  step; anything else moves it to ship.
- The allowlist names two more read-only scripts than first planned — `detect_stage.sh` and
  `diff_fingerprint.sh` — because a `dontAsk` child was probed to deny `bash <abs>/lib/detect_stage.sh`
  with only the gate rules present, and the review child needs both to find its stage and to
  fingerprint the diff it records.
- **`detect_candidates.sh`'s row gains a seventh field**:
  `path|branch|status|days_idle|merged_into|head_sha|artifacts`. Appended, because both consumers
  parse positionally. `-` is "holds nothing" and `?` is "could not be read" — kept distinct,
  because the call is guarded with `|| echo '?'` precisely so a worktree git still lists but whose
  directory is gone cannot truncate the row stream under `set -e`, and a truncation with no marker
  is how a partial candidate list gets bucketed and approved. **No classification changed**: the
  `git status --porcelain` test keeps its exact meaning, so a clean worktree holding only artifacts
  is still `candidate`/`keep` and never `dirty`.
- **`gantry:prune-worktrees`** names each candidate's artifacts in the printed summary, in the
  per-candidate option and preview, and counts the artifact-bearing candidates in the question it
  asks — which the "prune all N" fast path needs, since it never reaches the per-candidate options.
  Its removal loop is now **per path**: archive, re-check `git status --porcelain`, remove, one
  worktree at a time, in **three separate fenced blocks** because each one's result decides whether
  the next may run — one block listing all three reads as a single call, and `worktree remove` would
  then run whatever the archive exited. Archiving every worktree between the re-checks and the
  removals would reopen the window the re-check exists to close. A `?` row lands on the archive's
  failure branch and is reported as already vanished: there is nothing to copy and nothing to
  remove, and step 9's `git worktree prune` is what clears it.
- **`gantry:sync`**'s Stage 6 names the artifacts of each candidate it reports; bucket 3 keeps its
  one-line-with-a-count shape and gains a count of how many carry artifacts. Stage 7 is unchanged —
  sync still removes nothing, so the archive belongs to the skill that does the removing.
- **`gantry:ship`'s Stage 4 branches on `PR`.** `PR:none` composes and creates as before; anything
  else goes to a refresh sub-stage, which Stage 5 also enters before its status read. That fixes a
  pre-existing defect as well: `detect_state.sh` routes a dirty or ahead tree to `commit`/`push`
  whether or not a PR exists, so "write the handover, commit once more, ship" used to arrive at a
  stage whose only fenced commands were `gh pr create`. The create path now also writes the digest
  marker, so a body born under this release is comparable on the next run. The refresh fetches the
  live body through a `.tmp` it promotes with `mv` only on success: a plain redirect truncates its
  target before `gh` runs, so a failed fetch left an **empty** body file, which reads as `MISSING`
  and would have had the refresh replace the pull request's entire body with the handover section
  alone. It also `mkdir -p`s `.claude/artifacts/` (`ensure_excluded.sh` creates the directory
  holding the *exclude file*, not that one, and this is the only place the first write there is a
  shell redirect rather than a Write call), cleans up its three files only after `gh pr edit`
  succeeded, and runs once per ship rather than twice on the PR-already-open path.
- `tests/cases/pr_body_file_in_tree.sh` raises ship's body-file floor from 2 to 3, so losing the
  refresh command would be noticed.


**A flow file `qa` keeps is gated before anything ships it, and ship refreshes the QA section of an
existing body.** Found by running the 0.7.0 chain on a real repo. `qa` ran the gate before its agent
wrote a flow file; the run kept it, `ship` — which runs no gate — committed and pushed it, and it
failed the repo's lint on the pushed branch. `qa` now runs the gate over every kept flow file, fixes
only the flow file (two attempts), and parks one that stays red under
`.claude/artifacts/qa/<task-id>/flows/` with a handover item rather than leaving it in the tree. Its
`applied:` line is written only when `--fix` changed the app, with a real timestamp — a run that
fixed nothing had written one, which ship reads as "a fix landed after the review". And
`lib/handover_body_state.sh --section qa` gives `## Exercised by this run` the same digest marker
and refresh the handover section has, so a `qa` re-run after the PR opened no longer leaves a body
saying "no qa agent" over scenarios that passed.

## 0.6.1

**`/gantry:ship` sends the pull-request body from a file inside the worktree.** Ship documented an
inline `--body "<body>"`, which a real body cannot survive, so the model wrote the body to `/tmp` or
its scratchpad and passed `--body-file` from there. A body file from outside the repository is an
upload by path, and a privileged-command gate asks a human about it — once per pull request. Ship
now writes the body to the git-excluded `.claude/artifacts/pr-body.md`, checks that file, passes it
by a relative path from the worktree root, and removes it once the PR is open. `/gantry:integrate`,
which already used `.claude/artifacts/`, now removes its body file too. The body itself is
unchanged. `tests/cases/pr_body_file_in_tree.sh` holds every documented `gh pr create` /
`gh pr edit` to that shape.

## 0.6.0

**A lead session can steer `/gantry:auto` lanes by message.** Every question in the supervised chain
was an `AskUserQuestion` dialog: the two checkpoints, the fork rounds, and the questions the phases
ask themselves. A lead that dispatched several lanes could answer one only by typing keys into the
lane's pane. The lane cannot tell those keys from the owner's, the harness refuses the attempt, and
stray keys have queued prompts and moved a dialog's highlight.

`/gantry:auto --lead <session>` puts every one of those questions to the lead with `SendMessage`
instead. The reply is not read. It is classified, and only four things are accepted: an option label
from the question asked, `stop`, `proceed` at a checkpoint, or a file inside the worktree, which is
read as data and then asked again. Anything else is rejected and re-asked, and after three rejections
the question goes to the owner. A lead may direct the run as far as an open PR. Merge stays the
owner's, and a lead's message never stands in for a permission prompt or any other privileged
approval, whatever it says.

Enforcement sits in the lane rather than the lead. A lead reads untrusted lane output such as PR
bodies and CI logs, then writes into other lanes, so relayed free text must be unable to decide
anything on arrival. `skills/auto/references/lead.md` states what that does and does not cover.

**`/gantry:integrate` — N open pull requests into one whose combined tree passes the checks.**
`gantry:auto-unattended` leaves a stack of drafts, each cut from the base and each checked only on
its own, and they collide on exactly the shared surfaces you would expect: a docs table, a skill
count, the version in `plugin.json`, a script in `lib/`. A green check on one of those PRs says
nothing about the combined tree, and merging them by hand is slow enough that it does not happen.

The skill reads the open PRs, states why each unready one is out, plans a merge order from a
pairwise conflict matrix **before touching anything**, then merges the rest one at a time with
`--no-ff` into a fresh `integration/<date>` branch. Conflicts are resolved from what each PR is
*for*, taken from its body, and recorded in the merge commit. The gate runs after every merge, so a
red result belongs to that PR or to its meeting with the ones already in. Two fix attempts, in
separate commits, then that merge is reset out and the PR is skipped with the reason. An independent
reviewer reads `git show --remerge-diff` of each resolution, not just the diff. It ends at one pull
request carrying the included table, every skip and its reason, every resolution, and the source
PRs' combined *Not proven by this run* and *Deliberately not done* sections.

Supervised only, with two checkpoints: the queue, and the pull request. There is deliberately no
`--unattended` flag — `docs/SKILLS.md` says why, and a headless variant is written up in the
handover rather than shipped.

**Added**
- **`skills/auto/references/lead.md`** — the protocol: every question it replaces and whether
  `proceed` can answer it, what the message carries (paths, never payload), the authority tiers, the
  relay rule and its limits, how the run leaves lead mode, and
  `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1` for lanes spawned from a lead, which otherwise inherit
  transcript saving switched off.
- **`lib/lead_reply.sh`** — classifies a reply with an exit code. The reply and the option labels
  both arrive as files, never argv. Comparison is by plain case-insensitive string equality, never a
  pattern. A reply containing a NUL byte is rejected, because the shell would otherwise silently cut
  it short at the NUL. A path must be a regular, non-symlink file physically inside the worktree, and it may not
  be in a sibling lane or under `.claude/worktrees/`. A label that collides with `stop` or `proceed`
  is a usage error, so `stop` always means stop.
- **`tests/cases/lead_reply.sh`** — the near misses: a label inside a sentence, glob characters in a
  label, multi-line and NUL-bearing replies, approval claims, command substitutions, `../` and symlink escapes, a
  prefix-named sibling, another lane's worktree.
- **`scripts/verify.sh` checks the tools the protocol needs.** A skill that points at `lead.md` and
  restricts `allowed-tools` must list `SendMessage` and `Write`. `plan-grill` lacked `Write` and could
  not have written the reply file.
- **`skills/integrate/scripts/list_candidates.sh`** — `gh` JSON, or a `--json <file>` fixture, to one
  labeled line per field plus a verdict per PR. A draft is a candidate (unattended runs open
  drafts); `CI:none` is a candidate too, and is carried as its own class rather than blurred into
  `passing`, because it means the PR's own checks never ran.
- **`skills/integrate/scripts/order_queue.sh`** — the conflict matrix via
  `git merge-tree --write-tree`, and the queue: stacked parents first, then what overlaps nothing,
  then the smallest overlapping, then the oldest. It creates no commit and moves no ref.
- **`skills/integrate/scripts/integration_state.sh`** — a re-run's memory, read from git alone:
  `integrated` by ancestry, `stale` when the PR grew, `rewritten` when it was force-pushed,
  `unverified` when a leftover pre-merge ref shows a merge whose gate never went green, `STRAY_PRE:`
  when such a ref guards a merge that never landed, plus an unconcluded merge and how far base has
  moved. Its refs are lane-scoped: `refs/` lives in the git directory every worktree shares, so two
  lanes on one `refs/integrate/pre/21` would each delete the other's only undo ref.
- **Four test cases** — the classifier against a JSON fixture with a stubbed `gh` proved uncalled;
  the queue, with every fixture built so the alphabetical tie-break would give the wrong answer;
  the state machine including the two died-mid-run states; and one that holds every command in
  `skills/integrate/` to a single flat invocation, which is what a worktree-isolated session will
  actually run.

**Changed**
- `worktree`, `plan`, `plan-grill`, `review` and `ship` send their questions to the lead when one is
  set. `plan` takes `--lead <session>` and records `lead:` in `task.md`'s frontmatter.
  `plan`, `plan-grill`, `review` and `ship` gain `SendMessage`, and `plan-grill` gains `Write`.
- `gantry:auto-unattended` refuses `--lead` rather than folding it into the task text.
- **`scripts/context_budget.sh`'s ceiling, 6,250 to 6,600 characters.** Thirteen skills and three
  agents come to exactly 6,250, and a ceiling with no headroom stops holding the cost down — it just
  means the next edit trims whichever description is easiest rather than whichever is least useful.
  The raise quotes a fresh reading in the script: `claude --plugin-dir . plugin details gantry` puts
  this tree at **~2,124 always-on tokens** for thirteen skills and three agents, `integrate` being
  ~100 of it, against ~2,024 for v0.5.1's twelve on the same CLI. `README.md` and `docs/SKILLS.md`
  carry that reading rather than a swapped word.
- `docs/SKILLS.md`, `README.md` and `docs/ARCHITECTURE.md` — the skill counts, the command table,
  the component map, and where `integrate` sits: after `ship`, on the pull requests the chain
  opened.

## 0.5.1

**Pull request bodies stop arriving as a ragged column.** GitHub renders a body in *comment* mode,
where a single newline inside a paragraph becomes a `<br>`. Every markdown file in this repository
is hard-wrapped at 100 columns, `gantry:ship` composed bodies in the same habit, and nothing said
the two renderers disagree — so a body written as prose arrived broken mid-sentence. Nine of this
repository's first sixteen pull requests shipped that way, 315 spurious breaks between them.

`gantry:ship` now says to put each paragraph, list item and table row on one line and let the
browser wrap it, and says plainly that this is the **opposite** of the rule for a commit message
one stage earlier — a commit message is read in a terminal that does not wrap for you.

**Added**
- **`scripts/check_pr_body.sh`** — exit code `1` on a body that was hard-wrapped, naming each line.
  A sentence in a `SKILL.md` is what already failed here, so the rule is a script: fenced code,
  tables, headings, rules, raw HTML and one list item following another are exempt, because none of
  them produce a `<br>`; a line ending in two spaces asked for its break. Blockquote markers are
  stripped before any of that is decided, so a quoted list is judged as the list it is.
- **A `pr-body-renders-as-prose` CI job**, on `pull_request` only — the only event carrying a body.
  The body reaches the script through `env:` rather than interpolation, because it is
  attacker-controlled text that must never be pasted into a shell script.
- **`tests/cases/check_pr_body.sh`** — thirteen assertions, each shape confirmed against GitHub's
  own renderer before it was written down. The checker was also run against all sixteen of this
  repository's pull request bodies and agrees with that renderer on every one.

## 0.5.0

**The chain's own files stop landing in your repository.** `task.md`, `plan.md` and `handover.md`
were written at the worktree root and committed with the branch, on the reasoning that a reviewer
needs the contract and not just the diff. The reasoning was right and the mechanism was wrong. They
are working state, not the change, and nothing ever deleted them — so every merged pull request
left the previous task's contract sitting in the base branch, two lanes running at once collided on
paths belonging to neither change, and gantry's own repository published three of its dogfooding
artifacts to everyone who installed the plugin.

**Breaking.** The three files are now excluded, in `.git/info/exclude` via `lib/ensure_excluded.sh`
— never `.gitignore`, which is tracked and would put an edit to your file in your own pull request.
Patterns are anchored (`/task.md`), so a `docs/task.md` or a `specs/plan.md` of yours is untouched.
`gantry:worktree` asserts them when it cuts the lane and `gantry:plan` again before it writes the
first one, so the file is excluded from the moment it exists rather than after `ship` has had a
chance to sweep it in with `git add -A`.

**What the reviewer gets instead.** `gantry:ship` now composes the contract into the pull request
body: a `## What this change is for` heading quoting `task.md`'s Goal and Acceptance criteria, and
a `## Deliberately not done` heading quoting `handover.md`'s items. `plan.md` is named but not
quoted — it is how the work got done rather than what it promised, and it is usually long. The body
is a better channel than the file ever was: it is read rather than scrolled past, and an unattended
run already treated it as the reviewer's entire interface.

**Upgrading.** Nothing happens to files git already tracks — an exclude pattern does not untrack
anything. If you ran 0.4.x, your base branch still carries a merged `task.md` and `plan.md`; remove
them from the index once and you are done. Until you do, `TASK:inherited` keeps working and
`gantry:plan` still starts clean rather than revising a finished contract, so an un-migrated repo
degrades to the old, correct behaviour instead of breaking. That detection is **kept deliberately**
and is documented as transitional in `lib/detect_stage.sh`; it is not dead code to sweep up.

**Added**
- **`scripts/verify.sh` asserts the rule on gantry itself** — the repo is a target repo of its own
  plugin, so `task.md`, `plan.md` and `handover.md` being tracked at its root is now a red gate. The
  check tests *tracked*, not *ignored*: a `.gitignore` entry does nothing to a file git already
  tracks, which is precisely how these three sat in this repo for four releases.

**Changed**
- `docs/ARCHITECTURE.md` § *The artifact contract* — the Committed column is now `no` for all
  three, with the reasoning and the replacement channel.
- `gantry:handover` no longer claims the file is committed with the branch.
- `gantry:auto` and `gantry:auto-unattended` no longer claim the artifacts ship with the change.
- `gantry:ship` no longer tells a bare `--review` to commit `handover.md`. With the file excluded
  that `git add -A` stages nothing and the commit fails on an empty index, so the instruction is
  gone and the re-detect it justified now belongs to `--review-fix` alone.

**Removed**
- The three files from this repository's index. They remain on disk, untracked, and in history.

## 0.4.1

**Reviewing is now something you ask `ship` for.** `gantry:ship` ran `/code-review --fix` on its
default path, which made the slowest, most expensive step in the chain the one you got by accident:
a caller who wanted a branch pushed paid for a review they had not asked for, and the documented
escape was `--reviewed`, a flag whose whole meaning was "assert a review happened so this one
stops". A step most invocations want to skip is not a default; it is a tax with an opt-out.

**Breaking.** `/gantry:ship` no longer reviews anything unless asked, and **`--reviewed` is
removed** rather than deprecated — it existed only to suppress a stage that no longer exists, so a
run still passing it is passing a flag ship does not document. Both drivers were updated in the
same change. If you type `/gantry:ship` expecting a review, you now want `--review`.

**Two breaking changes ship together.** The second is the rename of `/gantry:grill` to
`/gantry:plan-grill`, described under *Changed*. They were developed in separate worktrees and
resolved against each other here; the only place they touched the same line was the chain the
drivers type, which now reads `plan → plan-grill → implement → review --fix`.

**Added**
- **`ship --review` and `ship --review-fix`** — the only ways a reviewer runs from ship. `--review`
  reviews and reports without touching the code; `--review-fix` also applies what triage keeps. The
  tier rides on the flag (`--review=xhigh`), bare forms meaning `high`, and ship forwards it
  **unvalidated**: `gantry:review` owns the valid-value list, and a second copy is how two skills
  come to disagree about it. A review you asked for can block the ship — a missing reviewer, as
  before, never does.
- **`review --tier <medium|high|xhigh|max>`**, default `high`, replacing a hardcoded `high`. An
  out-of-set value stops the run and names the valid values rather than falling back, because an
  errored invocation is exactly what this skill reads as "`/code-review` is unavailable" — so a
  typo'd tier would have silently downgraded the run to a sub-agent. `ultra` is refused by name,
  keeping the existing reason: it is billed and user-triggered, and an unattended run has nobody
  present to authorise it.
- **`review --fix`, and a read-only default.** Review now makes no change to the code under review
  unless asked. It still writes gantry's own artifacts — `task.md`'s status *always*, because that
  is what `detect_stage.sh` reads to move the chain on, and `handover.md` when something was
  deferred. Gating the status write on `--fix` would have stranded a read-only review outside the
  state machine. Both drivers pass `--fix`, so the chains behave exactly as they did.
- **A verification step in `review`, before findings are reported.** Checking findings against the
  repo was one clause scoped to "before acting". It is now its own step, and it covers reporting:
  in read-only mode the report is the entire output, so an unverified finding is the whole of what
  the caller receives. The report carries two tallies — what came back, and what survived.
- Two sweeps in `scripts/verify.sh`: `skills/ship/SKILL.md` contains no `/code-review` invocation,
  and `--reviewed` appears nowhere. Both were confirmed to fail against the pre-change tree before
  being trusted. They prove the file contains no invocation, not that a model executing it performs
  no review — a weaker claim, honestly weaker, and still the difference between a regression
  failing CI and one shipping.

**Changed**
- **BREAKING — `/gantry:grill` is now `/gantry:plan-grill`.** The critique phase is the second
  half of planning: it reads `task.md` and `plan.md`, revises `plan.md`, and produces nothing
  else. The new name says so, and sorts it beside `/gantry:plan` at the point where a user picks
  a command. There is no alias, because gantry has no alias mechanism — the old command simply
  stops resolving. Update anything that types it.

  **The phase vocabulary deliberately did not move.** `status: grilled`, the detector's
  `PHASE=grill`, and the journal's `--phase grill` are all unchanged, so the command is now
  `plan-grill` while the state it drives is still `grill`. The asymmetry is the price of not
  invalidating data that already exists: those tokens are written into every `task.md` on disk
  and into every journal line already recorded, and renaming them would have broken
  `lib/detect_stage.sh`'s status map, the readiness hook's status vocabulary, and
  `tests/cases/stage_phases.sh` in exchange for nothing.
- `ship`'s stages renumbered: the review stage is gone, so push, PR and done are now 3, 4 and 5.
  Roughly fourteen in-file references to stage numbers moved with them, including two that would
  otherwise have routed `--no-pr` past the disclosure checks.
- `ship` re-detects after **either** review flag, not just the fixing one. A read-only review can
  still write `handover.md`, and everything downstream branches on `AHEAD` and `DIRTY`.
- `ship`'s `allowed-tools` gains `Agent` and `AskUserQuestion`. Frontmatter restricts rather than
  grants, so without them `--review` would have degraded to self-review and review's triage round
  could not have asked anything.
- `review`'s three **sources** are no longer called "tiers", which now means effort. The two were
  different axes sharing one word, in the line whose job is recording how independent a review was.

## 0.4.0

**Six changes developed in parallel, merged as one release.** Each was planned, grilled,
implemented, reviewed and shipped in its own worktree against its own contract, and each opened its
own pull request; this version is those six resolved against each other. Two of them turned out to
disagree, and the conflicts were not textual — `git` merged both files cleanly. They are recorded
under *Changed* below, and finding them is the argument for integrating a batch deliberately rather
than merging six green branches in sequence.

The theme across the six is the same one 0.3.0 started: a claim the pipeline makes about itself has
to be established by something that can fail. A gate that never read the changed files, a detector
reporting a guarantee it could not see, a run whose own journal it could not write, sub-agents
asserting facts about an environment they never queried — each was true-sounding prose, and each is
now a value some script produces or refuses.

**Added**
- `lib/journal_append.sh` — the documented journal idiom was a `printf` of a command substitution
  wrapping `jq`, with a nested one supplying the timestamp. A worktree-isolated session refuses to
  run that: the harness cannot verify such a command stays inside the worktree, and five of six
  lanes in one parallel batch hit the refusal. The retries were not the damage — one lane worked
  around it by calling `date -u` once and hand-writing the rest of its timestamps as estimates,
  producing an accurate event ordering with a fictional clock that nothing downstream could
  detect. The substitution now lives inside a script, so the caller's argv stays flat, and `ts` is
  no longer a parameter: `--ts` is refused rather than ignored. The script validates each of the
  five event shapes, so a field the shape does not carry, or a required one left out, is exit 2
  instead of a malformed line.
- `lib/ensure_excluded.sh` — stage 1 excluded `journal.jsonl` and `.claude/artifacts/` with a
  `grep -q … || echo … >>` against `.git/info/exclude`. Git maps `info/` into the *common* git dir,
  so that file is shared by every linked worktree and there is no per-worktree copy to write
  instead — measured, not assumed: `git rev-parse --git-path info/exclude` from inside a linked
  worktree resolves to the main repository's file, and a pattern written to the per-worktree path
  leaves `git status` still reporting the file as untracked. Six lanes interleaving that read and
  write produced double-appended entries. The write is now locked, whole-line matched, and repairs
  duplicates an earlier writer left. `skills/worktree` adopts it too — fixing only the
  orchestrator would have left the same race in the most concurrent moment of a batch.
- `lib/gate_coverage.sh`, and a coverage transcript from `lib/run_gates.sh` — an answer to "did
  the gate read anything this change touched?". `run_gates.sh` now emits a `COVERAGE root=… check=…`
  line per check and one `== coverage roots=… ==` summary; `gate_coverage.sh` reads that transcript,
  compares the roots against the changed paths, and prints a verdict of `overlap` · `no-overlap` ·
  `undeclared` · `no-checks` · `no-changes` · `unknown`. `implement` runs it at step 5b and reports
  the verdict beside the exit code. A green gate that read none of the changed paths exits `0`
  exactly like one that proved something, and this is what makes the two distinguishable after the
  fact.

  It **reports and never refuses**: no exit code changes, nothing is blocked, and low overlap is not
  a failure. The comparison is a heuristic and says so in every place it is emitted — a root is the
  directory a check *ran in*, never the set of files it *read*, and it errs in both directions.
  Refusing on it would fire on every documentation-only change and needs an override design first;
  that refusal was in the ticket and is deliberately not in this release.

  Its motivating case is one gantry cannot reproduce on itself: this repo gates through a
  repo-owned `.claude/gates.sh`, whose roots the script cannot attribute, so gantry's own runs
  report `undeclared` — honestly, and without pretending to a measurement.
- `lib/detect_stage.sh` prints **`HUMAN_ONLY:present|none|absent`** — whether `task.md`'s
  `human_only` block, the acceptance criteria no automated gate can check, holds any entries. It
  was decorative before this: it appeared in the template, the worked example and this repo's own
  `task.md`, and no script parsed it, no skill read it and no journal event carried it. The signal
  is a printed fact rather than a prose instruction because four recorded runs read a clear prose
  rule to check that block and all four ignored it. A separate reader from `frontmatter_status()`,
  which stays byte-identical to the hook's copy; permissive in every case toward reporting
  `present`, since a missed disclosure is the failure and a spurious one costs a heading.
- A `disclosure` event in the unattended journal, with `kind` as its extension point, recording
  that a run shipped with unproven acceptance criteria or an unexercised plugin change. The driver
  copies it from ship's report rather than re-deriving it.
- `tests/cases/verify_untracked.sh` — the assertion that the above stays fixed. A fixture repo with
  an untracked `task.md` carrying a citation, an untracked script with a syntax error, and two
  copies of the citation in files excluded by the tracked `.gitignore` and by `.git/info/exclude`
  respectively. It asserts the first two are caught, the last two are not, and that removing the
  offenders returns both checks to clean. Negative-tested: three of its nine assertions fail
  against the pre-fix script, and the other six — the ones guarding an over-correction that would
  start sweeping the run's own journal and gate logs — pass either way.
- `tests/cases/journal_append.sh` — covers both scripts. The assertions that matter are that a
  caller cannot choose the timestamp, that a line lands in the worktree the call was made from
  rather than the main checkout, and that eight concurrent writers **each asking for a different
  pattern** all survive. The distinctness is the whole point: eight writers asking for the *same*
  pattern prove nothing, because each rewrites through a temp file and renames atomically, so no
  interleaving can leave a duplicate whether the lock works or not — that version of the assertion
  passed with the lock deleted. What the lock prevents is a lost update, and it is only visible
  when the writers want different things: measured at 4 of 8 patterns surviving without the lock
  and 8 of 8 with it. Every documented invocation of the helper is executed by the case, so a
  flag name in the docs cannot drift from the script and fail only in a headless run.
- `tests/cases/gate_coverage.sh` — the verdict table over a fixture repo: every verdict value,
  the run-artifact exclusion, and a transcript from a gate that died mid-run reported as `unknown`
  rather than as zero coverage.
- Six cases in `tests/cases/stage_phases.sh` covering `TASK:inherited` and each degradation, plus
  a clone fixture whose local base lags `origin` — the case that decides whether the feature fires
  in gantry's own worktree workflow at all, and the one every all-local fixture passes either way.
- `tests/cases/stage_human_only.sh` — fifteen assertions over the new line. The load-bearing one is
  a YAML block sequence at its key's own indentation, which the first draft of the parser reported
  as `none`: valid YAML, used by none of the three existing blocks, and silent in the one direction
  this must never fail in. Confirmed non-vacuous — deleting the new `echo` fails the case.

**Fixed**
- **`scripts/verify.sh` could not see the files a run had just written.** All six of its
  enumerations were a bare `git ls-files`, which lists tracked files only — so at gate time
  `task.md` and `plan.md` were invisible to the line-number-citation check, the forbidden-string
  sweep and the relative-link check. `implement` runs the gate; `ship` commits minutes later; CI
  then runs the identical script with those files tracked. Green locally, red in CI, on the
  pipeline's own artifacts — and not hypothetically: `plan` tells you to paste the explorer's
  output into *Affected areas*, and the explorer returns citations in exactly the form the citation
  check forbids. A lane in this repo hit it and stripped them by hand. The same hole covered a
  `lib/*.sh` written during `implement`, which was never parsed or shellchecked until after it was
  pushed. Every site now enumerates with `git ls-files --cached --others --exclude-standard`
  through one named helper, so a seventh site cannot be added without the flags.

  The change is a **no-op in CI**, where a fresh checkout has no untracked files at all. All of the
  new coverage is local, which is the asymmetry it set out to close.

  Two limits, both documented rather than designed around. A red local run no longer implies a red
  CI run — an untracked virtualenv or scratch directory is now inspected, and the remedy is to
  ignore the path, not to narrow the enumeration; this is written up in CONTRIBUTING where a
  contributor will meet it. And `scripts/secret-scan.sh` still enumerates tracked files only, on
  purpose: it is the publish gate, its header reasons about the choice explicitly, and widening it
  is a separate judgement with its own false-positive risk.
- **`scripts/verify.sh` ran `rm -f` and `cp` against `/task.md`, and `git init` in the repository
  itself, whenever `mktemp -d` failed.** `fixdir="$(mktemp -d)"` was unguarded, and every line of
  the `detect_stage.sh` fixture block then operated on the empty string. `cd ""` **succeeds** in
  bash, so the subshell kept the repository as its cwd; the assertions went on to rerun the detector
  against the repository's own `task.md`, which is a false green as readily as a false red, and the
  EXIT trap became `rm -rf ""`. Three of the six lanes hit it independently in one batch and all
  three deferred it as outside their contracts — correctly, and it is why it is fixed here instead.
  Nothing was damaged only because the sandbox that triggered it also denied the writes. The block
  now exits 2, *the gate could not run*, rather than exit 1, *the gate found a defect*.
- `skills/auto-unattended/SKILL.md` — every journal call site, and the stage 0 roster preflight,
  are now flat commands. The preflight was itself a shape the guard refuses, so a lane could fail
  before reaching the stage the journal fix was for.
- **`gantry:ship` now discloses what the run did not prove, before it opens the PR.** On
  `HUMAN_ONLY:present` the body carries a fixed `## Not proven by this run` heading with the
  entries verbatim, so the heading's *absence* is itself information. Under `--draft` the body
  states what draft status does not mean: unwatched, not unverified. These reach the report under
  `--no-pr` too, where there is no body to carry them.
- **Ship names the plugin version that actually executed** when the repo is a plugin and the diff
  touches `skills/`, `lib/`, `hooks/` or `agents/`. The harness loads skills from the *installed*
  plugin, so a change to them is not exercised by the run that makes it — a measured case shipped a
  PR whose headline feature was never once executed by the run that produced it, reported as
  success. Resolved from the installed-plugins registry, never guessed; an undeterminable version
  is disclosed as undeterminable. The disclosure distinguishes `skills/` and `agents/` (loaded by
  the harness, genuinely unexercised) from `lib/` and `hooks/` (run from the worktree by the repo's
  own suite), and is suppressed entirely when the plugin root and the repo are the same tree — the
  `--plugin-dir` shape, where the edits did execute.
- **Ship re-reads its own prose** before `gh pr create`: the title, the body, and the commit
  subject, which are the only text no phase reads. One rule — a claim about how something works
  either cites the file that establishes it or does not go in the body — because two false
  mechanism claims once reached a PR body and cost three commits and two rewrites to correct. The
  subject is additionally checked in the commit stage, the only point at which amending is free.
  `/gantry:review` is deliberately **not** extended to cover this, and the reason is recorded in
  `skills/ship/SKILL.md` so it is not "fixed" back: review runs against the diff, before ship has
  composed anything.
- **`gantry-explorer` was documented to produce exactly what `scripts/verify.sh` is documented to
  reject.** The explorer returns `path:line` citations, `skills/plan` tells the author to paste that
  summary into *Affected areas*, and the citation check fails any `.md:<line>` — which, now that the
  gate enumerates untracked files, fires on the still-uncommitted `task.md` at the next gate rather
  than in CI after the push. Two lanes in this batch hit the CI half and stripped the numbers by
  hand. Markdown paths are now cited by path alone; non-markdown paths keep their line numbers,
  since the check is `\.md:[0-9]+` and `lib/run_gates.sh:40` was never at issue. `skills/plan`
  carries the same instruction, because the explorer is not the only thing whose output lands there.

- **Sub-agents asserted facts about the environment they had never established.** An explorer
  reported "the `claude` CLI is absent" from a sandboxed `command -v`, and a critic told its caller
  which files it need not check. `agents/*.md` now require a claim about the environment to name
  what established it, and the requirement is phrased per role rather than uniformly: an explorer
  and a critic hold only `Read`, `Grep` and `Glob`, so they cite a *search* — the pattern and its
  scope, a glob, a file and a line range — while a reviewer, which also holds `Bash`, cites the
  command. Telling a read-only agent to "name the command that established it" invites exactly the
  fabricated provenance the rule exists to stop. A negative claim is additionally scoped to what was
  searched, and an explorer is explicitly barred from telling its caller what *not* to check: it
  reports what it found, and the caller decides what that means. Nothing enforces this, and
  `docs/METHOD.md` says so rather than implying an unenforced rule is a guarantee.

**Changed**

**`lib/detect_stage.sh`'s output contract.** Two of its lines now report what the script
can establish rather than what a reader might infer. Anything parsing this output needs updating.

- **`HOOK:armed|inert` is now `HOOK:conditions-met|conditions-unmet`.** The line is computed from
  `.claude/gates.sh` and `task.md`'s status alone — the hook's *firing conditions*. Whether the
  hook is **registered** is invisible to the script, so `armed`, which reads as "the gate is
  enforced on this run", was a claim it could not back. Renaming was chosen over detecting
  registration because that detection cannot be made reliable: the manifest lives in the plugin
  root while the detector resolves the repo root, gantry's own repository *is* the plugin source
  and carries `hooks/hooks.json` at its root, and even the right manifest would not say whether the
  plugin is enabled. A second overstatement is not an improvement on the first. Updated in
  `skills/auto/references/orchestration.md`, `skills/auto/SKILL.md`,
  `skills/auto-unattended/SKILL.md`, `skills/implement/SKILL.md`, `docs/SKILLS.md` and
  `tests/cases/stage_phases.sh`. The word stays where it describes the *hook* rather than the
  detector's claim about it — `hooks/readiness-gate.sh`, `README.md`, `docs/METHOD.md`.
- **`TASK:` gained a third value, `inherited`.** `task.md` is committed with every pull request, so
  a worktree freshly cut from the base branch is born holding the *previous, merged* contract. The
  detector reported `TASK:present STATUS:shipped`, and `skills/plan/SKILL.md` routed that to "a
  task is already under way — never clobber either file", which told every unattended run on a
  clean branch to revise a finished, unrelated contract. `inherited` is now established as a fact:
  `task.md` byte-identical to the copy at the merge-base with the base branch **and** carrying
  `status: shipped`. Every condition the script cannot establish — a detached `HEAD`, no resolvable
  base, no merge-base, no `task.md` at the merge-base, any git error — degrades to `present`,
  because reading a live task as inherited destroys work while reading an inherited task as present
  costs one supersede. `skills/plan/SKILL.md` routes it to a clean start;
  `skills/handover/SKILL.md` and `skills/auto-unattended/SKILL.md` were updated so the new value
  does not fall through their `present`-only branches.

  `PHASE:` and `NEXT:` are deliberately unchanged: an inherited task still resolves to `done`,
  since deriving the phase from the new value would change how `implement`, `review` and `ship`
  route. See `handover.md` on the branch.

**`skills/plan/SKILL.md` writes *Out of scope* after the code study.** It was written in
step 2 "before studying code", with the study in step 3 — but out-of-scope is the section that most
needs code knowledge, since what a change touches is what tells you what it will not. It is also
load-bearing downstream, where `gantry:review` triages findings against it and `gantry:handover`
quotes it, so a guess there is read as a decision. A new step 4 now writes *Out of scope* and
*Affected areas* together from what the study found; later steps renumber. `docs/ARCHITECTURE.md`
and `docs/SKILLS.md` updated to match.

**`lib/journal_append.sh` carries what the other lanes journal.** Two of the six wrote
into the journal a shape the third had just made impossible, and both merged clean because neither
touched the other's file.

- The **`gate` event's `coverage` object** is now emitted through `--coverage-verdict`,
  `--coverage-changed`, `--coverage-covered` and a repeatable `--coverage-root`. The coverage lane
  documented that object and the journal lane, landing separately, wrote a validator that permits
  only the fields its shape names — so the documented gate line could be written by nothing except
  the hand-built `jq` the shim exists to replace. The flags are all-or-nothing, the verdict must be
  one of `gate_coverage.sh`'s six words, and a root is refused under the three verdicts that have
  none to attribute. `heuristic` is **not** a flag: it is always `true`, and `--coverage-heuristic`
  is refused for the same reason `--ts` is — a caller able to drop the caveat could publish the
  count as a proof, which is the single thing the field exists to prevent.
- **`disclosure` is now a sixth event.** Ship's new disclosure had a documented shape, an
  extension point and a driver instructed to journal it, against a script whose event whitelist
  would have refused it with exit 2. `--kind` is deliberately unenumerated, matching
  `escalation`'s `--reason`, because both are documented as the place a new value goes; `--pr` is
  `null` rather than absent under `--no-pr`, since the disclosure was still made, into the report.

Both are asserted in `tests/cases/journal_append.sh`, including the check that every invocation
documented in `skills/auto-unattended/` is *executed* by the case — which is what would have caught
either of them at the point the second lane wrote its docs.

- The `human_only` placeholder in the task template and `examples/task.md` is commented out. Live,
  it would have made every `task.md` written from the template report `present`, putting the new
  heading on every pull request with placeholder prose beneath it — which destroys the property the
  fixed heading exists for. Same reasoning as fencing the fork checkbox in the same file.

## 0.3.0

**The first released version.** 0.1.0 and 0.2.0 were developed in the open but never tagged or
published, so there is no upgrade path from them and nothing to migrate; they are recorded below as
history.

The theme is that the plugin's one claim is now demonstrable rather than argued. gantry says a
guarantee belongs in a script's exit code rather than in prose — and until this release, prose was
the only thing that had ever checked the two scripts carrying that guarantee.

**Added**
- `tests/` — a fixture-repo suite over `lib/run_gates.sh`, `hooks/readiness-gate.sh` and
  `lib/detect_stage.sh`. Ten cases, no framework: build a throwaway repo, run the script, compare
  one integer. Covers the block-on-red dispatch, all three firing conditions against every status
  value, `stop_hook_active` and its jq-failure path, the frontmatter parser's six documented
  tolerances and its rejections, a broken install failing red, the kill switch, gate resolution
  order, the 2-and-3-normalise-to-1 rule, `NO-GATES` lenient versus `--strict`, and a monorepo
  subproject failure. Run with `bash tests/run.sh`; `scripts/verify.sh` runs it too, so CI needs no
  change. Confirmed non-vacuous: changing the hook's red dispatch from `exit 2` to `exit 0` is
  caught by five of the ten cases.
- `tests/cases/hook_worktree_root.sh` — the case the suite above could not express. Every other
  case runs through `lib.sh`'s `run_hook()`, which points `CLAUDE_PROJECT_DIR` and the payload's
  `cwd` at the *same* directory; under that shape the worktree bug is invisible, so a suite written
  to prove the guarantee would have passed in full while the guarantee never fired. This case makes
  the two disagree on purpose. Negative-tested: three of its seven assertions fail against the
  pre-fix hook and the other four — the ones guarding an over-correction — still pass.
- `scripts/context_budget.sh` — the always-on context cost as an exit code, wired into
  `verify.sh`. It counts description characters as a proxy (stated as one) because the enforced
  check cannot depend on the `claude` CLI that CI runners lack; the CLI remains the authority.
- A CI job on tags asserting the tag matches `plugin.json`'s `version`, so a release and its
  manifest cannot disagree.

**Fixed**
- **The readiness hook could never arm on a worktree run** — which is gantry's own default
  workflow, and every shape `/gantry:worktree` and the drivers produce. `hooks/readiness-gate.sh`
  took its `ROOT` from `$CLAUDE_PROJECT_DIR`, which stays pinned to the checkout the session
  launched from, while `lib/detect_stage.sh` took it from `git rev-parse --show-toplevel`. The two
  therefore read *different* `task.md` files, so the hook saw whatever status the main checkout was
  left on, skipped, and logged `decision=skip reason=status:shipped` forever. The hook now resolves
  the worktree containing the payload's `cwd` first, falling back to the old chain when there is no
  cwd or it is not in a repo.

  This also fixes `detect_stage.sh`'s `HOOK:` line, which was reporting `armed` on exactly the runs
  where the hook could not fire — the detector resolved to the worktree and saw `implementing`
  while the hook resolved elsewhere and saw something else. That line exists so a skill can say
  whether the gate is really enforced rather than imply it; it was doing the implying. One root,
  one answer, both sides.

  `tests/cases/hook_worktree_root.sh` asserts the behaviour: a worktree marked `implementing` over a red gate
  must block, the same worktree marked `shipped` must stay inert, and a payload with no cwd must
  still fall back to `$CLAUDE_PROJECT_DIR`.
- **The readiness hook logged nothing on the one path where the gate is silently bypassed.** Every
  `log_line` on the firing path ran after `run_gates.sh` returned, while the hook's own header
  documents that a hung gate is killed by the harness at its 300s limit with no `exit 2` produced
  and the stop proceeding un-gated. The single case the audit trail exists for was the single case
  it missed. An `arm` line is now written before the gate starts, so a killed hook leaves a dangling
  `arm` with no outcome. The claims in `README.md` and `docs/METHOD.md` are corrected to match.
- **The readiness hook created `.claude/artifacts/` in every repo you opened.** `mkdir -p` ran
  before any firing condition, and the hook is registered on `Stop` and `SubagentStop` with matcher
  `*` — so installing gantry meant every repository acquired a directory and a skip line per stop,
  once per sub-agent, for a plugin it never opted into. The `task.md` and `.claude/gates.sh` tests
  now run first and a repo failing either exits inert and silent. Ordering them ahead of
  `stop_hook_active` is safe: a repo that never runs the gate cannot produce the block a later stop
  would be caused by.

**Removed**
- **`gantry-verifier`.** It shipped in both prior versions and nothing ever dispatched it, which
  three documents said while defending it as an open question. It was not one: the gate is a script
  so that "did it pass" is an exit code rather than a model's judgment, and an agent that cannot be
  wired in without contradicting that argument is just ~70 always-on tokens per session with no
  caller. The roster is now `gantry-explorer`, `gantry-critic` and `gantry-reviewer`, all read-only.

**Changed**
- Always-on context is **measured** at ~1,464 tokens rather than derived — twelve skills and three
  agents, read from `claude --plugin-dir . plugin details gantry`. v0.2 published ~1,545 scaled from
  v0.1's reading. `README.md` and `docs/SKILLS.md` carry the read figures, and the budget script now
  enforces them.

## 0.2.0 — developed, never released

The pipeline comes apart into phases. v0.1 had two monolithic pipeline skills; v0.2 has one chain
of individually invocable phase skills and two drivers that invoke them. You can now type the
chain yourself, drop out of it to work by hand, and pick it back up.

**Added**
- Five phase skills: `plan`, `grill`, `implement`, `review`, `handover`. Each is invocable on its
  own and resolves its own position from disk rather than from the conversation.
- `grill` — the critique step v0.1 had nothing equivalent to. It **always** dispatches a fresh
  critic sub-agent, in every mode, because a context that wrote a plan cannot grill it.
- `handover` — writes `handover.md` at the worktree root: what a change deliberately left, why, and
  the next action. Committed with the branch, so it reaches the PR. Distinct from `preserve`, which
  records conversation reasoning outside the repo.
- Two agents: `gantry-critic` and `gantry-reviewer`, both read-only.
- `lib/detect_stage.sh` — one read-only reader of "where is this task", shared by every phase.
- `ship --draft`, which `auto-unattended` always passes.
- `.claude/gates.sh` for this repo, execing `scripts/verify.sh`. gantry shipped a hard gate and did
  not apply it to itself: with nothing to auto-detect here, `run_gates.sh --strict` reported
  NO-GATES and refused to push, so an unattended run on gantry had to drop `--strict` or supply the
  file by hand. It also arms the readiness hook on this repo.

- **`ship` reviews before it pushes.** A stage between the commit and the push invokes
  `/code-review --fix` over the branch diff, commits what it applies as its own commit, and
  re-runs the gate over the result — a red gate there stops the push. It exists for the caller who
  types `/gantry:ship` directly on a small change: previously that opened a PR nothing had read.
  Skipped by `--no-pr`, and by the new **`ship --reviewed`**, which both drivers always pass so a
  chain that already ran `/gantry:review` is not reviewed twice.
- **An open fork blocks the plan stage.** `lib/detect_stage.sh` reports a new `FORKS:` line
  (`open` | `none` | `unknown` | `absent`) from `task.md`'s *Open questions*, and the phases route
  on it: `plan` and `grill` will not mark a task ready while a fork is undecided, `auto` puts the
  open forks to you in one `AskUserQuestion` round after plan *and* after grill, and
  `auto-unattended` journals an `escalation`, sets `status: blocked`, and stops. `implement`
  refuses outright when a driver dispatched it, and warns when you typed it yourself.
  `scripts/verify.sh` asserts the parser against fixtures.
- `journal.jsonl`'s `escalation` event, reserved since v0.2's first draft, is now emitted — by the
  unattended open-fork stop.

**Changed**
- `factory` is renamed **`auto-unattended`**, and `--autonomous` is gone. A flag that silently
  removes every checkpoint is too easy to append to a command you meant to supervise; typing the
  unattended command is a deliberate act.
- `auto` and `auto-unattended` contain **no phase logic**. They invoke the same skills you would
  type, so the three ways of running cannot drift into three pipelines.
- **Delegation moved one level down.** The drivers no longer wrap each phase in a sub-agent; they
  invoke the phase skill, and the phase dispatches its own scoped agent for the sub-job — `plan` the
  explorer, `grill` the critic, `review` the reviewer. Wrapping a phase in an agent forced a choice
  between a writable agent (no boundary) and a phase that could not write its own artifacts; this
  way every shipped agent is read-only and the writing stays where you can see it.
- `gantry-planner` and `gantry-implementer` are **removed**. They existed to be the sandbox a driver
  dispatched a phase into, and that job no longer exists. The roster is now `gantry-explorer`,
  `gantry-critic`, `gantry-reviewer`, and `gantry-verifier`.
- `journal.jsonl`'s `agent` event becomes **`phase`**, with an `agents` array recording which
  sub-agents the phase actually dispatched. That array is the delegation roll-call the final report
  is checked against.
- **An unattended run no longer resolves a design fork by guessing.** It used to record the fork
  under *Open questions* and "take the conservative reading" — but an assumption written into a
  plan is indistinguishable from a decision, and by the time it surfaced there was an
  implementation on top of it. A genuine fork now stops the run and escalates. Judgement calls
  inside a plan still take the conservative reading; the distinction is whether two answers would
  send the work in materially different directions.
- **`task.md` and `plan.md` are now written in every mode**, not just the delegated one. This
  closes a real hole: the readiness hook arms on `task.md`, so in v0.1 the hook could never fire
  under `auto` — the headline skill's gate was unenforced. The hook's arming condition is unchanged.
- `run_gates.sh` moved from `skills/auto/scripts/` to `lib/`, now that the gate belongs to
  `implement` rather than `auto`. The hook's resolution was updated to match.
- `task.md`'s `status` vocabulary gains `planning`, `grilled`, `implemented`, and `reviewed`. The
  hook still arms on exactly `implementing` and ignores the rest.
- Always-on context is roughly **a third higher** (~1,157 → ~1,550 tokens, derived rather than
  measured). The phase skills carry deliberately terse descriptions to hold it down.

**Fixed**
- The hook sequence diagram in `docs/METHOD.md` failed to render on GitHub: mermaid treats `;` as a
  statement separator, and one message contained a semicolon. Found by parsing every diagram in the
  repo with mermaid itself — the check that was missing when the previous diagram bug shipped.
- `auto` used `AskUserQuestion` without declaring it in `allowed-tools`.
- `ship` pointed at a `status` skill that had already been removed.
- `scripts/verify.sh` now proves the frontmatter parser duplicated between the hook and
  `detect_stage.sh` has not drifted, and that the task template and its example stay identical.
**Not done, deliberately** — `auto-unattended` was considered for rebuild on Claude Code's Workflow
tool and rejected for now: workflows are plan-gated, and whether `Stop`/`SubagentStop` hooks fire
for workflow-spawned agents is undocumented. If they don't, the unattended mode loses the
unskippable gate in the one mode where nobody is watching. See `docs/ARCHITECTURE.md` § "Why the
unattended runner isn't a Workflow".

## 0.1.0 — developed, never released

The extraction itself: a workflow that had been running privately, made portable and packaged as a
Claude Code plugin.

**Added**
- Seven skills: `auto`, `factory`, `ship`, `worktree`, `sync`, `prune-worktrees`, `preserve`.
- A four-agent roster (`gantry-explorer`, `gantry-planner`, `gantry-implementer`,
  `gantry-verifier`), shipped with the plugin so `factory` works with no setup.
- The readiness hook, registered on `Stop` and `SubagentStop`, inert until armed by a
  `.claude/gates.sh` plus a `task.md` at `status: implementing`. Kill switch:
  `GANTRY_READINESS_GATE=off`.
- `docs/METHOD.md`, `docs/ARCHITECTURE.md`, `docs/SKILLS.md`, and `examples/gates.sh`.

**Changed from the private original**
- `factory` no longer stops when a repo has no `.claude/agents/`. Roster resolution is now per
  role, repo first, falling back to the shipped agents.
- The readiness hook resolves `run_gates.sh` by self-location rather than two hardcoded paths.
- `sync`'s external profile lookup is documented as an optional integration you can implement
  yourself, rather than as a dependency.

**Known limitations** — see `docs/METHOD.md` § "Where this is wrong". In short: the hook's arming
condition is a file the model can write; `gantry-verifier` ships but is not dispatched; and
auto-detection can report `NO-GATES` on a repo whose real checks it cannot see.
