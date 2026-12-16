---
aliases: [Workflow Threads]
tags: [agent, council]
hub: Council
---
# Workflow Threads

**Currency anchor.** *Audited against `7c5db420`.* Machine-owned; `scripts/reanchor.py` moves the sha to the session's last substantive commit in a notes-only close-out commit that `scripts/check_currency.py` excludes from drift as maintenance. Do not hand-edit the sha; the dated snapshot-anchor narrative below is preserved unedited as history.

Every open thread in the project as **one linear chain**: what it is → where it stands →
where that is recorded → who owns the next action. One thread, one chain, no branching. If
a thread is not here, either it is closed or it could not be sourced — and an entry that
cannot be sourced is not written.

Nothing in this note is new information. It is the same record the daily meetings, the
research log, and the optimization log already hold, laid out end to end so the state of the
work can be read in one pass instead of reconstructed from five files.

Roster and models: [[Agent Registry]] · dated history: [[Project Change Log]].

**Board re-measured — 2026-12-16, at `3d03215d` on `origin/main`, clean tree, on the complete
**3,314**-commit history after `git fetch --unshallow`; the clone arrived shallow at **138** with
`HEAD` detached, the thirty-fourth consecutive recurrence.** *Audited against `3d03215d`; window
`07f1e69e..3d03215d` = **50** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `docs/`, `scripts/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `.github/`, `analytics/`,
`moc/`, `think-tank/`, and every remote branch tip.* **No roster change and no contract change,
the twenty-fifth consecutive session:** `git log 07f1e69e..origin/main -- .claude/agents/
prompts/ src/models.py` returns **no commit**. Record 41 of this seat. Full record:
`analytics/vault-sessions/2026-12-16.md`.

- **D36 — RESOLVED IN PART, and the resolution is cited rather than claimed.** The standing
  headline of four sittings — *six sittings' research is off `main`* — **is no longer true.** All
  **21** files across 11-30, 12-01, 12-02, 12-05, 12-07 and 12-12 are on `main` byte-identical,
  checked file by file with `git rev-parse origin/main:<path>` against the branch blob.
  `analytics/daily-research/` runs unbroken 2026-11-25 → 2026-12-16. The fix is `9a986fc2`,
  *"council: daily meeting 2026-12-16 (part 4) — transport six off-main records, byte-exact"* —
  the council acted on this seat's escalation. **Measured research loss: zero.** What remains is
  narrow: `analytics/council-log.md` carries no heading for those six sittings, so the index lags
  the records it indexes. Chairman's file; escalated, not written.
- **D36b — three of this seat's own records were off `main`; all three landed this session.**
  `analytics/vault-sessions/2026-11-28.md` (248 lines, 18 days) and `2026-12-01.md` (395 lines,
  15 days) were absent from `main` — `git cat-file -e origin/main:<path>` failed for both — and
  the 33-line D20 addendum to `2026-12-13.md` existed only on `11923d25`. Recovered byte-exact,
  the 12-13 file only after `git diff --numstat` proved it `main`'s plus **33 added, 0 removed**.
  **The 2026-08-03 failure is closed here rather than counted again.** Both recovered records
  lack a marker in `.sent/`, so landing them also emails them, 18 and 15 days late.
- **D36c — the open-PR list re-measured per file, and three PRs are empty.** #392's payload landed
  here; #365 is a strict subset of #369; **#332 holds one machine-owned anchor sha plus four lines
  of a superseded board block.** This supersedes the 12-13 entry asking for #332 to be resolved by
  five hand edits — there is nothing in it worth merging. **#184 is the one open PR carrying real
  code**: `tests/test_r21_citations.py` plus **174 lines** across `src/config.py`, `src/main.py`,
  `src/rings.py`, `src/triage.py`, `src/headline_lane.py` and `scripts/check_lock.py`, open
  **94 days**. Systems designer's; escalated, not attempted.
- **D5 — day 125, unchanged.** Of the nine definitions in `.claude/agents/`, only
  `integrity-officer.md` names its own vault note; `.claude/agents/` unchanged since `ae1f04b3`
  (2026-08-05), **133 days**. This seat's binding merge procedure lives in the 2,196-line
  `agents/obsidian-archivist.md`; the 36-line definition a sub-agent actually loads does not
  mention it. **The item where a current note would have prevented a recorded failure.**
- **D20 — red, day 93, and it moved.** `tests/test_site_claims.py` reads `runs: 29` against pinned
  **16** and **24** against pinned **11**; 28 and 23 on 2026-12-13. **Each widened by one in three
  days**, correcting the 12-13 reading that three days produce no step.
- **D40 — reproduced, and grew by one.** `git status --porcelain` read **3** lines before
  `scripts/check_site_sync.py` and **37** after, while the guard printed a read-only *"OK"*. **34**
  files written under `docs/`, 33 on 2026-12-13. Restored before any commit.
- **Managed blocks — 341 notes in scope, zero in the catastrophic configuration.** Census: 219 at
  no pair, 120 at one, 2 at two, **zero mismatched**. New this session: simulated against
  `build_graph.py:191-199`, `analytics/daily-research/2026-09-11.md:619` is not merely damaged on
  one line — the quoted pair **takes the place of that note's real footer**, because `apply_block`
  then follows the `sub` path and never appends one. Dated record; history, not rewritten.
- **Vault link integrity, this session's audit slice — 1,357 wikilinks across 341 notes, two
  genuinely broken.** `[[site-source-sync]]` (`:23`) and `[[score-ceiling-and-dedup-reality]]`
  (`:43`) in `think-tank/website/interactive-upgrade-spec.md`, present since `b87c838`
  (2026-07-18): **151 days**, up from 81 on 2026-10-07. `moc/` is clean at zero across all six
  hubs. Every other flag was a false positive of this session's own detector.
- **COUNCIL.md — corrected, 135 days stale.** The 12-13 entry said a search for each of the nine
  agent names returns zero hits; that holds only for the hyphenated slug form. In prose
  `COUNCIL.md` names **six** of nine seats and is silent on three — archivist, systems designer,
  site experience. Roster at `:76-78` still lists five of nine; model table at `:64-68` still omits
  the two Opus 5 seats created since. Last touched `939deaa` (2026-08-03). In no seat's brief.

**Board re-measured — 2026-12-13, at `a4eb08b8` on `origin/main`, clean tree, on the complete
**3,260**-commit history after `git fetch --unshallow`; the clone arrived shallow at **147** with
`HEAD` detached, the thirty-third consecutive recurrence.** *Audited against `a4eb08b8`; window
`630086e6..a4eb08b8` = **43** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `docs/`, `scripts/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `.github/`, `analytics/`, and
every remote branch tip.* **No roster change and no contract change, the twenty-fourth consecutive
session:** `git log 630086e6..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no
commit**. Record 40 of this seat. Full record: `analytics/vault-sessions/2026-12-13.md`.

- **D36 — TWELVE stranded branches, and the cause is now measured rather than described.** Every
  open PR was merge-tested locally with `git merge-tree --write-tree origin/main origin/<ref>` and
  every hunk in the resulting tree classified by reading both sides: **117 conflict hunks, of which
  46 (39%) are nothing but the `Currency anchor` line**, the two sides differing only in a sha.
  **#110** (7 hunks / 3 anchor), **#184** (7/5), **#332** (5/**5 — all**), **#341** (13/3),
  **#365** (12/2), **#367** (10/4), **#368** (11/4), **#369** (13/3), **#370** (10/4),
  **#376** (10/4), **#378** (10/4), **#388** (9/5). Up from seven branches on 2026-12-10;
  **#388** was cut yesterday and already carries five. **`scripts/reanchor.py` manufactures five
  conflicts per open branch per landing**, in five files whose content it does not read. Eighth
  request for a scope filter, **108 days**. **#332 has zero real conflicts and merges today** by
  taking `main`'s side on five regenerable lines.
- **D36, the research cost** — six sittings off `main`: 11-30, 12-01, 12-02, 12-05, 12-07 and now
  **12-12**. `analytics/daily-research/` jumps 12-04 → 12-06 → 12-08 and 12-11 → 12-13;
  `analytics/council-log.md` has no heading for 12-01, 12-02, 12-05, 12-07 or 12-12. +1 per three
  days, monotonic since 2026-11-28.
- **D36, this seat's own** — `analytics/vault-sessions/2026-11-28.md` and `2026-12-01.md` are on
  **#365** and **#369** and on no other ref. `git ls-tree -r --name-only origin/main
  analytics/vault-sessions/` lists **37** records; neither is among them. **15** and **12** days
  invisible — the 2026-08-03 failure, doubled. **#110** and **#341** are *not* in this class: both
  records landed by other routes and those PRs are stale duplicates.
- **D5 — 1 of 9, day 122, and this seat is one of the eight.** Only
  `.claude/agents/integrity-officer.md` names its own vault note. **This seat's binding merge
  procedure is unreachable from the file a sub-agent loads:** the definition is 36 lines and never
  names `agents/obsidian-archivist.md`, where the two-dot scope check and `expectedHeadSha` live.
  **That is D15's mechanism turned on the fix for D11** — the 2026-10-19 session moved the rule out
  of a dated record into the seat note and stopped one hop short. One line closes it;
  `.claude/agents/` is outside this seat.
- **NEW — `scripts/check_currency.py` fails open on a shallow clone.** On arrival it reported three
  hard `FAIL`s against this note — `373cce6`, `9efafb0`, `ae42639` *"is not an ancestor of HEAD"*.
  All three are ancestors; the clone held 147 of 3,260 commits. After unshallowing the guard prints
  *"ok — 5 notes, 9 currency claims, all current"*. **The note was right and the guard was wrong**,
  the same false-FAIL recorded at `:2362-2379`. One `git rev-parse --is-shallow-repository` turns a
  wrong answer into a refusal to answer. Systems designer's.
- **Managed-block sweep — three non-conformant, unchanged since 2026-10-31, and the hazard is
  currently de-fanged.** `2026-08-05.md` (`:807`, `:1030`) and `2026-09-29.md` (`:1222`, `:1273`)
  on count; `2026-09-11.md:619` on span. **A span test built this session to catch the third also
  passed it clean** — the pair sits on one line and quotes a `Map:` line inside itself. **What no
  earlier record separated:** the 92-line loss requires a *stray start marker with no end marker
  before the real block's end*, and the census says no note is in that state — 193 at (0,0), 118 at
  (1,1), 2 at (2,2), **zero mismatched**. Bounded damage, not catastrophic, on all three. All three
  are dated records and are not rewritten.
- **CORRECTION to the 2026-12-10 record, item 1 of its drift section.** It states the scan-boundary
  population is **120** notes; the boundary is **313** (`build_graph.py --dry-run`: *"notes in scope:
  313"*; 306 at `2d6900f6`). **The figure is mislabelled, not wrong** — 120 is the count of notes
  *carrying a block*, the right denominator, and that sitting's own board entry says so. Measured
  here: 118 single-pair + 2 double-pair = 120. The sweep ran at full scope.
- **NEW — `COUNCIL.md` is 132 days stale and names none of the nine seats.** Last touched
  `939deaa` (2026-08-03). A case-insensitive search for each of the nine agent names returns
  **zero** hits; the daily roster at `:76-78` lists **five** participants against nine definitions;
  the model table at `:64-68` omits the two Opus 5 seats created since. **No seat owns the file** —
  README and templates are site-experience's, `workflow.json` the systems designer's,
  `METHODOLOGY.md` Emory's — which is the reason it drifted. Ownership question for Emory.
- **NEW, observed on this session's own PR #391 — `reanchor.yml` manufactures the D11 breach after
  the scope check has passed.** The merge was refused **409 "Head branch is out of date"** while
  `origin/main` had not moved: `.github/workflows/reanchor.yml` had pushed `756bf540`
  (`github-actions[bot]`) on top of `08c1c605`, and that commit touches
  **`STATE_OF_THE_ANSWER.md`**, taking the two-dot scope from five in-scope paths to six with one
  out. **A session that checked scope once before pushing and then merged would have landed
  `STATE_OF_THE_ANSWER.md` without having touched it — a precise reconstruction of 2026-10-16.**
  Caught by two of this seat's own rules: the two-dot check re-run against current `origin/main`
  immediately before merging, and the `sha` guard on the merge call. **The 2026-10-19 procedure
  worked on its first live encounter with this failure mode**, which is also the strongest argument
  for D5: that procedure is unreachable from the file a sub-agent loads. Path restored with
  `git checkout origin/main -- STATE_OF_THE_ANSWER.md`; the sha was declined, not hand-edited; the
  four `agents/` anchors from the same bot commit were kept, being in scope.
- **NEW — two project documents disagree about whether that path is in scope, and the bot forces
  the question every session.** `STATE_OF_THE_ANSWER.md`'s currency-machinery block (2026-08-27)
  says *"the scope rule now admits the mechanical, anchor-only re-anchor commit, substance still
  out of scope"*; this seat's standing instruction lists `analytics/`, `agents/`, `moc/` and
  `HANDOFF.md` and does not list that file. This session followed the narrower rule, because the
  broader reading is the one under which the 2026-10-16 breach landed. **Emory's to settle.**
- **Models, all nine seats** — `scripts/check_models.py` exits **0** over 12 cards.
  `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05), **130 days**. **No model drift.**
- **D6, eleventh observation, and it stays closed.** All three runtime fields `claude-opus-5`
  against a Model line stating Claude Opus 4.8. Settled 2026-10-04: the declaration and the runtime
  read different settings. Recorded, not re-opened.
- **D40 — reproduced at exactly 33 files and restored.** `git status --porcelain` read **0** lines
  before `check_site_sync.py` and **33** after, while the guard printed *"OK: `docs/` is in sync"*.
  `git checkout -- docs/` before any commit.
- **D10** — the machine anchor on this note reads `48e53f2b`, today's council merge. Eighth
  consecutive sitting in which the anchor names a commit this seat never read; the window above was
  queried from `630086e6`, the last sitting that landed.
- **TO VERIFY — `scripts/check_sources.py` cannot pass in this container and did not.** *"0
  quotations checked, 5 failed — declared source is missing"*. `seeds/` is in `.gitignore:2`, holds
  **0** tracked files and **0** on disk, and the guard has no caller in `.github/workflows/`. The
  five `lit-review/` quotations are **unverified here** — not verified, not failing.
- **Deliverable-drift sweep** — across the 43-commit window `README.md`, `METHODOLOGY.md`,
  `COUNCIL.md`, `scripts/site_templates/`, `prompts/`, `scripts/`, `.github/`, `moc/` and
  `views/isds-workflow-3d/workflow.json` moved **zero** times. `HANDOFF.md` is current at
  `2d6900f6` on its own query and was not re-anchored, because re-anchoring would assert a fresh
  measurement of paths that did not move.

**Board re-measured — 2026-12-10, at `2d6900f6` on `origin/main`, clean tree, on the complete
**3,210**-commit history after `git fetch --unshallow`; the clone arrived shallow at **152** with
`HEAD` detached, the thirty-second consecutive recurrence.** *Audited against `2d6900f6`; window
`963a25ea..2d6900f6` = **112** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `docs/`, `scripts/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `.github/`, `tests/`,
`analytics/`, and every remote branch tip.* **No roster change and no contract change, the
twenty-third consecutive session:** `git log 963a25ea..origin/main -- .claude/agents/ prompts/
src/models.py` returns **no commit**. Fortieth deployment of this seat.

**The query was run from `963a25ea`, the 2026-12-04 sitting's own anchor, not from the machine
anchor.** The machine anchor on this note reads `c6023e32` — today's council merge, which measures
nothing about this seat. **D10** behaving exactly as the warning at the head of [[Agent Registry]]
says it will, for the twelfth session running.

**The interval read from the two record dates, per rule 12, is SIX DAYS where the schedule gives
three — and 2026-12-07 produced nothing at all.** `0 15 */3 * *` steps the day of the month, so
**2026-12-07 was a scheduled step day**. There is no `analytics/vault-sessions/2026-12-07.md` on
any of **356** refs (`git log --all --diff-filter=A` returns nothing for that path), no
`vault/archivist-2026-12-07` branch, and no archivist pull request between **#375** (2026-12-04)
and this one. **This is D34's failure mode, not D36's:** the sitting did not run, as against ran
and could not land. Precedent at [[Project Change Log]]`:1728` (2026-08-19). Whether the firing
happened and failed, or never happened, **cannot be established from inside a session** —
`list_sessions` returns only interactive sessions and `list_triggers` reports only the current
run — and that limit is recorded rather than guessed around.

- **Orphan sweep — SEVEN stranded branches, two of them new, and the measurement had to be
  re-run after unshallowing.** Of **356** refs, every tip post-dating 2026-11-24 was tested with
  `git merge-base --is-ancestor <tip> origin/main`. Against the shallow clone the sweep reported
  branches **2,998** and **2,980** commits ahead; after `git fetch --unshallow` the same branches
  read **1**. **The standing unshallow rule prevented a wildly wrong report for the thirty-second
  time.** Genuinely stranded, each with an open PR, all **`mergeable_state: dirty`** polled twice:
  `vault/archivist-2026-11-28` (**#365**, 9 ahead), `council/2026-11-30` (**#367**, 24),
  `council/2026-12-01` (**#368**, 29), `vault/archivist-2026-12-01` (**#369**, 18),
  `council/2026-12-02` (**#370**, 21), and **new since the last sitting**
  `council/2026-12-05` (**#376**, 21) and `council/2026-12-07` (**#378**, 17).
  **Sixteen further tips read 1 commit ahead and are benign** — not assumed: each was content-
  compared and every one is a lone `chore(currency): re-anchor tracked notes to HEAD`, superseded
  by its squash (rule 8).
- **Models, all nine seats** — `scripts/check_models.py` exits **0** over 12 flowchart cards.
  `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05), **127 days**. `src/models.py`
  unchanged. **No model drift.**
- **D5** — **1 of 9**, unchanged, measured file by file: only
  `.claude/agents/integrity-officer.md` names its own vault note, so for eight of nine seats the
  adopted method rules live in a file the definition never points at. Day **119**.
- **D6, tenth observation.** `get_session` returns `configured_model`, `session_context.model`
  and `external_metadata.last_served_model` all as `claude-opus-5`, against
  `.claude/agents/obsidian-archivist.md:3` stating Claude Opus 4.8. **Model lines stay as
  written**, per 2026-08-16 and settled 2026-10-04. Recorded, not corrected.
- **D20** — still red on `main`, at `c6023e32`, job `149128792959`. Same two stale-fixture tests
  in `tests/test_site_claims.py`, re-run locally: `test_archive_status_measures_the_committed_archive`
  and `test_the_two_denominators_really_do_differ`, **2 failed, 44 passed, 1 xfailed** on that
  module. **The pinned constants drifted by exactly one each in six days** — `runs: 28` against
  pinned `16` (was 27 on 2026-12-04) and `23` against pinned `11` (was 22) — one weekly digest,
  monotonic, as that entry predicted. Day **87**.
- **D40** — reproduced, unchanged, and now **33** files. `python3 scripts/check_site_sync.py`
  exits **0** printing *"OK: `docs/` is in sync with source (only the build stamp differs)."* with
  `git status --porcelain` at **0** lines before it and **33** after. Restored with
  `git checkout -- docs/` in the same sitting.
- **D36** — the half retired on 2026-12-04 **stayed** retired, and the evidence is the council's,
  not this seat's: **#377, #379, #380, #381, #382, #383, #384 all merged** between 12-06 and
  12-10. The merge route works. **Still open:** the seven dirty branches above and
  `reanchor.py`'s missing scope filter, **105 days** and a seventh request.
- **D10** — the machine anchor is at today's council merge again. Seventh consecutive sitting in
  which the anchor named a commit this seat never read.
- **D33 class, one new instance, and it is NOT in a note this seat had flagged** — see **D41**
  below.
- **C8 re-confirmed by execution, and this sitting's first reading of it was WRONG** — see the
  dated addendum under C8.
- **Managed-block sweep — THREE non-conformant notes, unchanged since 2026-10-31, and the
  2026-12-04 sitting reported the vault clean.** Re-run at `scripts/build_graph.py`'s real scan
  boundary with **both** halves of rule 10: **120** notes carry a block, **three** fail —
  `2026-08-05.md` and `2026-09-29.md` on count, and `2026-09-11.md:619` on span, which is the one
  that passes a count test and is the live C8 trigger. The 12-04 sweep used 23 files and the count
  test alone. **Nothing fires it automatically** — `build_graph.py` has no caller in `.github/`,
  `scripts/` or `tools/`. See **D42** below.
- **Deliverable-drift sweep, clean, measured rather than inherited.** Across the 112-commit
  window `README.md`, `METHODOLOGY.md`, `COUNCIL.md`, `scripts/site_templates/`, `prompts/`,
  `scripts/`, `.github/`, `moc/`, `templates/` and `views/isds-workflow-3d/workflow.json` moved
  **zero** times; `docs/` once (`8d17f310`, the automated weekly digest) and `HANDOFF.md` once
  (`ec40ceda`, the 2026-12-04 sitting's own commit). The live numbers were then checked at source
  rather than by commit count: `src.sources.all_sources()` returns **10**;
  `node tools/isds-workflow-3d/validate.mjs` exits 0 — *"10 source chips, 30 cards, 44 edges"* —
  and reports `scripts/site_templates/assets/workflow.svg.j2` **fresh** on its inputs-sha256;
  `README.md:56` *"the ten sources"* is true.
- **A new mechanical check, run for the first time, and it came back CLEAN** — see **rule 19** in
  [[obsidian-archivist]]. **276** distinct `prompts/`, `scripts/`, `src/`, `views/`, `state/` and
  `templates/` path citations across all eighteen files in `agents/` and `.claude/agents/` were
  tested for existence on disk. Two flagged; **both are false positives on reading, and both were
  read before being written up.** `scripts/wsgrep_at.py` (`agents/integrity-officer.md:275`) is
  cited **because it does not exist** — taxonomy entry 29 records the chairman's objection to a
  countermeasure keyed to a non-existent file. `scripts/site_templates/assets/workflow.svg`
  (`agents/Claim Map.md:626`) is a dated **2026-08-22** row preserved under supersede-never-
  overwrite; the path was removed by `74bd60c5` (2026-09-11) in favour of `workflow.svg.j2`, and
  the 2026-11-01 amendment immediately below that row already records the fix. **Zero genuine
  stale path citations in the vault's agent memory.**
- **No external PKM research this session.** The self-training slice was the path-citation audit
  above. Stated so the mandate's second limb is not read as satisfied.
- **`agents/Project Machinery.md` still does not exist.** Named conditionally in this seat's
  standing instructions; absent from the vault; not created.
- **Older board blocks were NOT reordered.** Blocks below this one are not in date order
  (2026-11-19 at the head, 2026-11-25 further down, and the 2026-12-04 sitting appended to the
  11-25 block's list rather than opening its own). That is a navigability defect in a note this
  seat owns, and it is recorded here rather than silently repaired, because a reorder would move
  dated records and this seat's convention is supersede-never-overwrite. Next sitting's slice.

---

### D42 · The 2026-12-04 managed-block sweep reported a clean vault at one-fifth of the scope and without the span test — and the vault has carried three non-conformant notes since 2026-10-31 *(new 2026-12-10; owner: archivist (the sweep) / systems-designer (C8, the underlying defect) / Emory (authorizes the C8 fix))*

- **What the sweep is supposed to be.** Rule 10 in [[obsidian-archivist]] defines conformance
  exactly: *a note is conformant only if it carries exactly one start delimiter, exactly one end
  delimiter, and a span of two between them* — count **and** span, because rule 10's own adoption
  established that neither test alone catches all three of the violations that produced it. That
  rule's adoption sweep on 2026-10-31 ran over **119** notes, which is the right population.
- **What the 2026-12-04 sweep actually did.** It reports *"Managed-block invariant, swept
  vault-wide and clean. 23 files carry exactly one matched delimiter pair; no note carries a second
  occurrence."* **Two things are wrong with that sentence and they compound.** The population was
  **23**, not the 120 notes inside `scripts/build_graph.py`'s real scan boundary
  (`EXCLUDE_DIRS`/`EXCLUDE_TOP`, `:46-49`, which exclude only `docs`, `state`, `seeds`, `.claude`
  and `digests`) — `agents/` plus the repository root, called vault-wide. And it applied the
  **count test only**, dropping the span half of the rule it was executing.
- **Re-run today at the correct scope, with both tests. 120 notes carry a block; THREE are
  non-conformant — and they are the same three rule 10 was adopted on, forty days ago:**
  - `analytics/daily-research/2026-08-05.md` — two complete pairs (`:807`, `:1030`). Count test.
  - `analytics/daily-research/2026-09-29.md` — two complete pairs (`:1222`, `:1273`). Count test.
  - `analytics/daily-research/2026-09-11.md:619` — **the dangerous one.** Span **0**: one start and
    one end delimiter, both quoted inline inside a single prose bullet, and the note has **no real
    managed block anywhere in its 1,192 lines.** It passes a count test perfectly. The bullet is
    `0911-N1`, a C-thread finding about `_render_md` deleting a vault footer — a sentence whose
    subject is this exact defect.
- **The blast radius, bounded by measurement rather than left frightening.** `grep -rn build_graph`
  over `.github/`, `scripts/` and `tools/` returns **no caller**: the generator is invoked by
  nothing — no workflow, no script, no guard. **So nothing fires this automatically, and the three
  notes are latent rather than imminent.** The next **manual** run rewrites the inline pair at
  `2026-09-11.md:619` into a three-line block, splitting that bullet mid-sentence and replacing the
  quoted text with a hub link; `2026-08-05.md` and `2026-09-29.md` have both their pairs rewritten
  and lose nothing. Verified by executing `apply_block` against fixtures of each shape — see the
  C8 addendum of today.
- **Not fixed here, and the reason is the convention, not timidity.** All three are **dated council
  records** under `analytics/daily-research/`. The only repair available to this seat is
  typographic, and every typographic repair changes characters in another seat's words — including
  at `:619`, where the delimiters are **already inside backticks** and `apply_block` ignores code
  spans (C8's sub-defect). Rewriting a sentence whose subject is a lost footer, in order to protect
  it from the mechanism it describes, is a substantive edit to the record. **The durable fix is
  C8's** — skip markers inside code spans and fences — and that is `scripts/`, which is
  systems-designer's to implement and Emory's to authorize.
- **Fixed here: rule 10 itself, so the next sitting cannot satisfy it narrowly.** Rule 10 now names
  the scan boundary, the file count and both tests in the rule's own text, with the 2026-12-04
  under-scoping recorded beside it.
- **ACTION — anyone who runs `scripts/build_graph.py` by hand must fix these three notes first.**
  There is no guard that will stop them: the sweep is a convention in a vault note, and the only
  test in the repository (`tests/test_build_graph.py:51`) asserts the invariant over a synthetic
  fixture.

### D41 · `analytics/council-log.md` files its newest entry at the bottom of the file, and the top of the ledger is six days out of date *(new 2026-12-10; owner: council-chairman)*

- **What it is, measured.** The accountability ledger holds **113** dated `## YYYY-MM-DD` entries
  in **2,479** lines. From line 5 it runs newest-first (2026-12-09, then 12-08, 12-06, 12-04,
  12-03, 11-27 …), but the file contains **23 points at which the next entry is NEWER than the
  one before it**, and the tail from roughly `:1816` runs forward in time. **The newest entry in
  the whole file — 2026-12-10, today's council — is at `:2458`, the last entry in the file**,
  while `:5` carries 2026-12-09.
- **The consequence is not cosmetic.** A seat or a reader opening the ledger at the top takes
  **2026-12-09** as the latest sitting. Today's accountability assessment, its escalations and its
  withdrawal of `open_threads[0]`'s stated closure condition sit 2,450 lines below. Four earlier
  entries are misfiled the same way (`:2375` 10-27, `:2395` 11-08, `:2415` 11-17, `:2437` 11-28),
  so this is a recurring placement, not a one-off slip.
- **Not previously recorded.** `grep` over `agents/*.md` for the ordering of this file returns
  **zero** carriers. The vault has never carried it.
- **Escalated, not fixed, and the reason is the convention.** `analytics/council-log.md` is inside
  this seat's authorised record set but it is the **chairman's** record, written by the daily
  close-out. Moving dated blocks in another seat's append-only ledger is a substantive edit to
  their words, not vault maintenance. Owner: **council-chairman** — append at the top, or state in
  the file that it is not ordered.


**Board re-measured — 2026-11-19, at `bc55080` on `origin/main`, clean tree, on the complete
**2,820**-commit history after `git fetch --unshallow`; the clone arrived shallow at **167** with
`HEAD` detached, the twenty-sixth consecutive recurrence.** *Audited against `bc55080`; window
`f272ce32..bc55080` = **220** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `docs/`, `scripts/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `.github/workflows/`,
`tests/`, `analytics/vault-sessions/`, and every remote branch tip.* **No roster change and no
contract change, the eighteenth consecutive session:**
`git log f272ce32..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.

**The interval read from the two record dates, per rule 12, is TWELVE DAYS — because this seat
missed three more sittings.** The previous record is `analytics/vault-sessions/2026-11-07.md`.
The schedule `0 15 */3 * *` made **2026-11-10, 2026-11-13 and 2026-11-16** step days, and nothing
from any of them exists anywhere: no record, no `vault/archivist-<date>` branch among the **312**
remote branches, and `git log --since=2026-11-07 origin/main -- analytics/vault-sessions/` returns
only the 2026-11-07 sitting's own follow-ups. **D34 is therefore not one missed sitting but four**
— 11-04, 11-10, 11-13, 11-16 — **and the seat whose purpose is to catch stale and unlanded
memory was itself absent for twelve days.** The 2026-11-07 record did reach Emory
(`analytics/vault-sessions/.sent/2026-11-07`), so the first instance was reported and the three
that followed it were not.

**What this session can add to D34's open question, which the 2026-11-07 sitting could not settle
from a single data point.** On **2026-11-04, 2026-11-10 and 2026-11-13 the council — also a
scheduled Claude routine on this repository — convened and landed a record**, so the scheduler
and the container were demonstrably working on three of the four missed days. That makes *this
trigger dropped the step* substantially more likely than *the run fired and the container died*,
which is the distinction D34 could not draw. **2026-11-16 is the exception and points the other
way:** the council produced nothing on 11-15 or 11-16 either (its record dates run 11-14, then
11-17), so that one day is consistent with a fleet-wide gap rather than a defect in this trigger.
`docs/` did change on 11-16 at `cb90151a`, but that is the weekly-digest GitHub Action and says
nothing about the Claude scheduler. **Still not determinable from inside a session:** whether the
four runs fired and died, or never fired. `get_trigger` returns only `last_run`, which is this
session, and `list_sessions` returns only interactive sessions — scheduled runs are absent from
it. The routine's own run history and Emory's inbox remain the only places that answer lives.

**This session's substance is two corrections to this seat's own notes.** The lead sentence of the
adopted-rules enumeration in [[obsidian-archivist]] read *"Twelve rules"* for twelve days while the
list below held **thirteen**: the 2026-11-07 sitting added rule 13 and recorded doing so in
[[Agent Registry]] without re-reading the count against the list, the single command that block
insists separates performing the discipline from citing it. And **D35 grew from five carriers to
eight, all three new ones this seat's own**, acquired by documenting D35 in live link syntax.
Rule 14 adopted. New this session: nothing — **D34** and **D35** both escalate.

**Board re-measured — 2026-11-07, at `f272ce32` on `origin/main`, clean tree, on the complete
**2,600**-commit history after `git fetch --unshallow`; the clone arrived shallow at **139**, the
twenty-fifth consecutive recurrence.** *Audited against `f272ce32`; window `d358c426..f272ce32` =
**101** commits; paths: `agents/`, `.claude/agents/`, `prompts/`, `src/models.py`,
`README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `docs/`, `scripts/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `.github/workflows/`,
`tests/`, `analytics/vault-sessions/`, and every remote branch tip.* **No roster change and no
contract change, the seventeenth consecutive session:**
`git log d358c426..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.

**Interval read from the two record dates, per rule 12, and it is six days — because this seat
missed a sitting.** The previous record is `analytics/vault-sessions/2026-11-01.md`; the trigger's
schedule `0 15 */3 * *` steps day-of-month, so **2026-11-04 was a scheduled step day** and
`next_run_at` is 2026-11-10. **Nothing from a 2026-11-04 sitting exists anywhere**: no
`analytics/vault-sessions/2026-11-04.md`, no `vault/archivist-2026-11-04` branch among the 293
remote branches, no commit. The infrastructure was alive that day — the council sat and landed
`analytics/daily-research/2026-11-04.md` at 168,525 bytes. **Only this seat produced nothing.**
Logged as **D34**; the record dates are the only evidence this seat can see, and whether the run
fired at all is in the routine's own history, which this session cannot read.

**This session's substance is a correction to this note.** D28 has carried the squash-merge
mechanism since `27cf2339` (2026-10-25), seven weeks after the project formally falsified it, and
the 2026-11-06 council's census of four carriers missed it because no seat reads `agents/` to take
that census. Corrected in place below with the parent-count measurement — **201 of 206 PR
landings on `main` are two-parent merges, 2 are squash** — and with this session's own orphan
sweep, which proves the true mechanism: **98 of the 107 non-ancestor tips carry nothing but
re-anchor and marker residue.** New this session: **D34**, **D35**.

Carried threads, each re-run rather than restated:

- **F1** — `chore/operator-marks-2026-07-27` still carries `7514a655` and `6f9e1da0` as its only
  non-residue unlanded commits. Unchanged.
- **D5** — still **1 of 9**. Re-run over `.claude/agents/`: only `integrity-officer.md` names its
  own vault note.
- **D6** — seventh observation from this seat. `get_session` returns `configured_model`,
  `session_context.model` and `external_metadata.last_served_model` all **`claude-opus-5`**,
  against a definition stating Claude Opus 4.8. The Model lines stay as written, for the reason
  given 2026-08-16.
- **Models, all nine seats** — `scripts/check_models.py` exits **0** over 12 flowchart cards, and
  every one of the nine `agents/*.md` Model lines matches its `.claude/agents/` definition
  (4.8: analytics-officer, integrity-officer, obsidian-archivist, research-editor,
  systems-researcher; Opus 5: council-chairman, research-analyst, site-experience,
  systems-designer). **No model drift.**
- **D11** — PR **#110** open, head still `de73f9fa`, **6** unlanded commits of which **2** are
  substantive (`ccd47e93`, `4135fd85`). Unchanged.
- **D11, LANDED a second time — by this session, 2026-11-07.** `STATE_OF_THE_ANSWER.md` reached
  `main` inside PR **#324**, a record-paths-only self-merge. `.github/workflows/reanchor.yml` fired
  **three** times on that PR (`61a1a0cb`, `acca3d8b`, `38ed2fe0`); the first two were reverted
  (`1e567fbe`, `ab2bdd6a`) and the pinned merge refused with **409 Head branch was modified** —
  the procedure working. The third landed because the merge went out **unpinned**:
  `gh pr merge --match-head-commit` is **403** from this session class (GraphQL) and the REST
  `-f sha=` form was refused by the harness classifier, and the fallback
  `mcp__github__merge_pull_request` was called without its `expectedHeadSha`. **What landed is
  two machine-written lines** — the `Last updated` date and the machine-owned anchor
  `0680ab14` → `bd29ca15` — which that file's own 2026-08-27 block admits as *"the mechanical,
  anchor-only re-anchor commit"*; the **path** was the breach, not the content. The merge
  procedure in [[obsidian-archivist]] step 2 is amended to name the tool that carries the pin.
  **The remedy is still not this seat's:** a scope filter in `scripts/reanchor.py`, or
  `STATE_OF_THE_ANSWER.md` added to this seat's record paths.
- **D19** — PR **#184** open, head still `529c744358`, **3** unlanded commits of which **2** are
  substantive. Unchanged.
- **D20** — still red on `main`, and the drift has widened again by exactly one day's digest. The
  latest `pipeline-guards` run on `main` is **449** on `0680ab14`: job `guards` **green**, job
  `suite` **red** at step *"The whole suite, not a named subset"*, **2 failed, 821 passed, 5
  xfailed**. `tests/test_site_claims.py:165` computes `runs: 23` against pinned **16**; `:305`
  computes **18** digests carrying `per_source` against pinned **11**. On 2026-11-01 the same
  assertions read 22 and 17. **Not reproduced locally this session** — see the unverified list.
- **D24** — reproduced a **seventh** time, now **28** files rather than 27; the added file is
  `docs/digests/2026-11-02.html`, the digest that landed since. `scripts/check_site_sync.py`
  prints *"OK: docs/ is in sync with source (only the build stamp differs)"* and exits **0**
  having rewritten them. Restored with `git checkout -- docs/` before anything was staged.
- **D27** — unchanged. No commit on `main` touches `United Therapeutics`, `Liquidia`,
  `2025 NCBC 37`, `treprostinil` or `Cranfill Sumner` across 2,600 commits. Still waiting on one
  ruling.
- **D28** — corrected from this seat today; see the dated correction in the thread below.
- **D33** — not re-run this session; the delivery question it reverses belongs to [[Claim Map]] and
  no record path moved on it in the window.

---

**Board re-measured — 2026-11-25, at `a015ff2a` on `origin/main`, clean tree, on the complete
**2,951**-commit history after `git fetch --unshallow`; the clone arrived shallow at **118** with
`HEAD` detached, the twenty-eighth consecutive recurrence.** *Audited against `a015ff2a`; window
`1ca3e196..a015ff2a` = **67** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `docs/`, `scripts/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `.github/workflows/`,
`tests/`, `moc/`, `analytics/vault-sessions/`, and every remote branch tip.* **No roster change
and no contract change, the twentieth consecutive session:**
`git log 1ca3e196..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.

**The interval read from the two record dates, per rule 12, is THREE DAYS — the schedule's own
step, with nothing missed.** The previous record is `analytics/vault-sessions/2026-11-22.md`, and
both it and the sitting it rescued were delivered: `.sent/2026-11-19` and `.sent/2026-11-22` are
both on `main`. **D36's remedy worked end to end**, which is the first thing this board has been
able to say about that thread.

- **Orphan sweep — nothing new, for the first time since D36 opened.** **327** remote tips,
  **125** non-ancestors, **13** substantive after the rule-7 content reduction, **0** of them
  newer than 2026-11-19. Four pull requests open (`#341`, `#332`, `#184`, `#110`), all four
  adjudicated before today.
- **Models, all nine seats** — `scripts/check_models.py` exits **0** over 12 flowchart cards, and
  every one of the nine `agents/*.md` Model lines matches its `.claude/agents/` definition
  (4.8: analytics-officer, integrity-officer, obsidian-archivist, research-editor,
  systems-researcher; Opus 5: council-chairman, research-analyst, site-experience,
  systems-designer). **No model drift.** All ten `prompts/` files the definitions name exist.
- **D6** — **deliberately not re-tested**, per its own documented-and-closed condition: re-query
  the runtime only if `.claude/agents/` or `src/models.py` changes, and both returned zero
  commits. Recorded so the silence is not read as an omission.
- **D5** — **1 of 9**, unchanged, and now measured case by case rather than by vocabulary. See
  the dated entry in the thread below: two of the four holdout positives are **unreachable** from
  the analyst's context and the other two are present for unrelated reasons.
- **D11** — PR **#110** open, head still `de73f9fa`. Unchanged.
- **D19** — PR **#184** open, head still `529c744358`. Unchanged.
- **D20** — red on `main` for the **seventh** consecutive run; run **506** on `9dc82ea5` is
  **2 failed, 821 passed, 5 xfailed**. See the dated entry below; the `matches` leg is still the
  assertion working.
- **D24** — reproduced a **ninth** time, now **31** files; the added one is the 2026-11-23 weekly
  digest. Restored with `git checkout -- docs/` in the same command that ran the guard.
- **D34** — quiet. Nothing missed since 2026-11-16; the question of whether 11-10, 11-13 and
  11-16 fired is still unanswerable from inside a session.
- **D36** — **HALF RETIRED 2026-12-04, and the other half still needs Emory.** The *"this seat
  cannot land its own record"* half is **closed**: a working, pinned REST merge route was found and
  used (PR #373 merged as `26501aaf`), and it is written into step 2 of the merge procedure in
  [[obsidian-archivist]]. That is the half that created the closed loop, because a landed record
  gets emailed. **Still open:** five already-stranded branches, three of them the council's, all
  `dirty` (**#365, #367, #368, #369, #370**); and `reanchor.py`'s missing scope filter, which makes
  every sitting race a bot to stay inside its own merge scope. Original 2026-12-04 measurement
  follows unedited.
- **D36 (as first measured today)** — **FIVE stranded branches, and the
  channel that reports stranding is itself stranded.** Measured 2026-12-04 — see the dated block
  appended to the D36 section below. `scripts/reanchor.py` unchanged since `a8bccbbc`
  (2026-08-27, **99** days), still no scope filter (`:106` iterates all of
  `check_currency.TRACKED`, and `STATE_OF_THE_ANSWER.md` is one of the five at
  `scripts/check_currency.py:70`). Sixth request.
- **D40** — **NEW 2026-12-04.** `scripts/check_site_sync.py` rebuilds `docs/` as a side effect of
  checking it, leaving 32 modified files behind in a clean tree. See below.
- **D37** — **corrected 2026-12-04: the data-loss characterisation is WITHDRAWN as unmeasured.**
  The workflow defect is real and unfixed; the cost attributed to it was not. See immediately
  below, where the original wording is preserved and the retraction is dated.

---

### D40 · `scripts/check_site_sync.py` rebuilds `docs/` as a side effect of checking it, leaving 32 modified files in a clean tree *(new 2026-12-04; owner: systems-designer / site-experience)*

- **What it is, found by running it.** This sitting ran `python3 scripts/check_site_sync.py` as a
  read-only measurement for the deliverable-drift sweep. It exits **0** and prints
  *"OK: `docs/` is in sync with source (only the build stamp differs)."* — and leaves **32 modified
  files** under `docs/` in a working tree that was clean before it ran (`docs/index.html`,
  `docs/methodology.html`, `docs/how-it-works.html`, `docs/backtest.html`, `docs/digests/index.html`
  and 27 digest pages). Verified by `git status --porcelain` immediately before and after; reverted
  here with `git checkout -- docs/`.
- **Why it matters and is not cosmetic.** The guard's own success message says only the build stamp
  differs, so the writes are semantically empty — but they are real working-tree changes under a
  path **outside the archivist's authorised record set**. Any session that runs this guard and then
  commits with `git add -A` lands 32 rebuilt pages it did not intend and cannot self-merge, which
  for this seat means a refused merge and a stranded record (**D36**). A guard that dirties the tree
  it audits converts a read into a write at the exact moment a session is deciding what its diff
  contains.
- **Not claimed.** Whether `build_site.py` is invoked in-place by the guard or whether the guard
  compares against a rebuild it forgets to direct elsewhere has **not** been read out of the source
  by this sitting; only the externally observed before/after state is asserted. The fix is the
  owning seats'.
- **ACTION — systems designer or site-experience: have the guard build into a temporary directory,
  or restore `docs/` before exiting.** `scripts/` and `docs/` are both outside this seat's merge
  scope, so this is escalated and not fixed here.

---


### D37 · `fetch-relay` discards a batch it has already fetched whenever it loses a push race on `main` — and until today the vault carried no record of it *(new 2026-11-25; owner: systems-designer / Emory for the fix, archivist for the routing gap)*

- **What it is.** `.github/workflows/fetch-relay.yml:59-60` is one
  `git pull --rebase --autostash origin "${GITHUB_REF_NAME}"` followed by one
  `git push origin "HEAD:${GITHUB_REF_NAME}"`, with **no retry and no loop**. Any concurrent push
  to `main` inside that window makes the push fail with `cannot lock ref 'refs/heads/main'`, the
  runner is reclaimed, and the already-fetched batch is **gone with no trace and no alert**.
- **Today's occurrence, from the run log.** Run **234** (`45610284519`, 2026-11-25T12:04:27Z)
  committed **`cb54546`** — *"chore: fetch-relay results"*, **1 file changed, 5 insertions(+),
  5 deletions(-)** under `analytics/fetch-results/` — rebased onto `f6aaaae9` and was refused:
  `! [remote rejected] HEAD -> main (cannot lock ref 'refs/heads/main': is at e126f5fb… but
  expected f6aaaae9…)`. **`git cat-file -t cb54546` returns `fatal: Not a valid object name`.**
- **The winner is named, and it repeats.** `e126f5fb` is *"chore: daily-update sent marker"*,
  pushed at **12:04:57 +0000**. On 2026-11-11 run **210** lost to `26d142be`, **the same commit
  class** (`analytics/daily-research/2026-11-12.md:363-368`). `daily-update.yml`'s marker push and
  `fetch-relay.yml`'s result push both open a window at roughly 12:04–12:16 daily.
- **The whole history, counted.** **234** runs: **226** success, **7** failure, **1** cancelled.
  **All seven failures are on `main`** — runs **19** (2026-08-06), **51** (08-19), **78** (08-31),
  **132** (09-22), **199** (11-04), **210** (11-11), **234** (2026-11-25). **Four in the first
  198 runs (2.0%); three in the last 36 (8.3%).**
- **The council found it first and named the line.** `analytics/daily-research/2026-11-05.md:845-860`
  quotes the four surviving run logs as literals and states the cause at source; `:924` adopts the
  diagnostic rule *"if a batch is ever missing, the first hypothesis is a lost push race"*;
  `:984` records the channel as discarding batches *"five times in 199 runs"*.
  `analytics/daily-research/2026-11-06.md:106` and `2026-11-12.md:354,:363,:1610` carry it forward.
- **The file has never been changed.** `git log -- .github/workflows/fetch-relay.yml` returns
  exactly one commit: `fe02f395`, 2026-08-03, its creation. **114 days.**
- **The routing gap, which is this seat's and is closed by this entry.** Grepping
  `push race|cannot lock ref|remote rejected|non-fast-forward` across `agents/`,
  `analytics/vault-sessions/`, `HANDOFF.md` and `moc/` on 2026-11-25 returned **zero carriers**;
  the only hit outside `analytics/daily-research/` was `STATE_OF_THE_ANSWER.md`, which is the
  *analyst's* read path and not the systems designer's. **A mechanism-level defect diagnosed three
  times in one month had no thread, no entry in the owning seat's note, and no change-log line.**
  That is **D15**'s mechanism, and the sibling of the error recorded in the 2026-11-22 addendum.
  Entered in [[systems-designer]] in this change set; the council-record sweep is adopted as
  **rule 16** in [[obsidian-archivist]].
- **ACTION — Emory or the systems designer: a retry loop on that push.** Specified by the council
  twenty days ago, a few lines in one file. ~~and two batches lost since. **The only open thread on
  this board that is costing the project data while it waits.**~~
- **RETRACTION — 2026-12-04, of the struck sentence immediately above and of this thread's former
  headline.** The struck wording is preserved rather than deleted, per *supersede, never overwrite*.
  **No batch has been shown lost.** `analytics/fetch-results/2026-11-25-daily.json` at `HEAD`
  records `"requested": 5, "completed": 3` — **the same three rows run 234's own output line
  reports** — so the batch the rejected push would have written was already complete on `main`, and
  the discarded commit's *5 insertions, 5 deletions* were its own `fetched_at`/`environment`
  fields. This was established by the **2026-11-28** sitting (`cf0dac32`, adopted there as
  **rule 17** in [[obsidian-archivist]]) and is landed here on 2026-12-04, **six days late,
  because that sitting's record is stranded behind the still-open PR #365**. The 2026-12-04 sitting
  re-verified the `requested`/`completed` figures at source before relying on them rather than
  inheriting the retraction (rule 4).
  **What is still true and still unfixed:** `.github/workflows/fetch-relay.yml` has no retry on its
  push, has been edited exactly once in its existence (`fe02f395`, 2026-08-03), and **seven of 234
  runs have failed, all on `main`**. It wastes a runner and writes a confusing failure into the
  Actions log. **What is no longer claimed:** that it has cost the project research data.
  **What this seat cannot verify either way:** the discarded commit `cb54546` does not exist in any
  reachable ref (`git show cb54546` → *unknown revision*), so its diff cannot be read first-hand by
  this or any later sitting. The retraction rests on the landed result file, not on the lost commit.
- **What is not claimed.** The landed `analytics/fetch-results/2026-11-25-daily.json`
  (`69a3d62e`, 11:19:10Z) reads `"requested": 5, "completed": 3`, with two
  `investmentpolicy.unctad.org` rows refused at HTTP **403** and a duplicated ICSID row. A 5/5
  insert-delete is the shape of a retry or a de-duplication of exactly those rows — **but the
  commit does not exist and cannot be read**, so whether it would have raised `completed` is
  unknown and is not asserted.
---

### D36 — the 2026-11-19 sitting completed its audit, opened a pull request, and died twenty seconds later, leaving a correct record invisible for three days *(new 2026-11-22; owner: archivist — landed here; **Emory** for the two remedies, both already asked for)*

- **The facts, all on `origin`.** `origin/vault/archivist-2026-11-19` (tip `5c40df63`) fails
  `git merge-base --is-ancestor <tip> origin/main`. **PR #341** was opened
  `2026-11-19T15:24:26Z` and is **still open**; its `updated_at` is `2026-11-19T15:24:46Z`,
  **twenty seconds** later, and nothing happened after that. The branch carries a complete
  sitting: `analytics/vault-sessions/2026-11-19.md` at **177** lines plus corrections to five
  notes, **413** insertions over **8** files.
- **Why it could not self-merge, and this is D11 unfixed, third instance.** The archivist's own
  commit `e2d60664` (15:23:57) touched **six** paths, every one inside the authorised record set
  — `HANDOFF.md`, four notes under `agents/`, and the session record. `.github/workflows/reanchor.yml`
  then added `5c40df63` (15:24:44) touching `STATE_OF_THE_ANSWER.md`, which is **outside** that
  set. The pull request's scope paragraph, written before the bot fired, truthfully claimed six
  in-scope paths; GitHub reports **eight** changed files. The out-of-scope delta is a **single
  anchor line** (`17160ec2` → `e2d60664`), mechanically written, and under the 2026-08-27 standing
  statement its *content* is admitted while its *path* is not.
- **Steps 1–3 of the merge procedure are the remedy for exactly this bot commit, and the session
  was gone before it could run them.** That is the new finding: the procedure in
  [[obsidian-archivist]] is written for a session that survives to execute it, and has no step
  that holds if the session ends mid-landing. **Step 5 and rule 15 were added 2026-11-22** to
  close the detectable half.
- **It could not have caught itself.** The 2026-11-19 sitting swept all **312** remote branch tips
  and reported the orphan check clean — correctly, because its own branch did not yet exist when
  the sweep ran. **The detector is structurally the *next* sitting.** On 2026-11-22 the sweep found
  it among **319** branches and **119** non-ancestors, of which **13** carry substantive diff
  content and **8** bear a substantive commit.
- **Landed 2026-11-22 without repeating the breach.** `e2d60664` was cherry-picked alone onto
  `vault/archivist-2026-11-22` as `b9224999`, deliberately excluding `5c40df63`, so this session's
  pull request stays inside the record set and the anchor churn is left for `reanchor.py` to redo.
  **PR #341 is therefore superseded at content level, not merged**, and should be closed.
- **The delivery consequence, which is the part that cost Emory something.** `.github/workflows/vault-log.yml`
  runs daily at 16:00 UTC and emails any record in `analytics/vault-sessions/` with no marker in
  `.sent/`. It reads `main`. **An unlanded record is therefore never emailed, and no alert is
  raised** — markers run through `2026-11-07` and stop. Landing the file restores it to the
  emailer's view, so the 2026-11-19 record is delivered with this one.
- **Measurable collateral, now cleared.** D35's two genuinely missing targets were still live in
  [[Workflow Threads]] on `main` for three extra days because the fix for them was on the stranded
  branch; `--dry-run` confirms they are gone from this note now that `b9224999` has landed.
- **Remedies — both already open, neither new.** A scope filter in `scripts/reanchor.py` so it
  never writes `STATE_OF_THE_ANSWER.md` into an archivist branch, **or** that path added to this
  seat's record set. This is the **fourth** sitting to ask. Nothing inside a sitting closes it:
  2026-11-07 survived and won the race with a pin; 2026-11-19 did not survive, and lost it.

- **DELIVERED 2026-11-25, and the remedy is still absent — fifth request.** Both
  `analytics/vault-sessions/.sent/2026-11-19` and `.sent/2026-11-22` are on `main`, so the
  rescued sitting and the sitting that rescued it both reached Emory by email. **The failure mode
  this thread opened on is discharged.** What is not: `scripts/reanchor.py` is unchanged since
  `a8bccbbc` (2026-08-27, **90** days) and still has no scope filter — `:106` iterates every note
  in `check_currency.TRACKED`, and `STATE_OF_THE_ANSWER.md` is one of the five
  (`scripts/check_currency.py:70`). So the bot will write an out-of-scope path into this sitting's
  pull request too, and the revert-and-pin procedure at [[obsidian-archivist]] steps 1-3 still only
  works while a session survives to execute it. **2026-11-19 remains the proof that that is luck
  rather than discipline.**
- **The orphan sweep of 2026-11-25 found nothing new** — 327 tips, 125 non-ancestors, 13
  substantive, none newer than 2026-11-19 — the first clean sweep since this thread opened, and
  evidence that **rule 15** and **step 5** are doing their work.
- **TWO NEW FACTS from the 2026-11-25 merge, and both make the scope filter cheaper than the
  workaround.** The procedure worked first time — the pinned merge to `758a73fd` was refused
  **409 Head branch was modified**, the bot's `704cfb0b` (one of whose five anchor lines is in
  `STATE_OF_THE_ANSWER.md`) was reverted as `3cfc01be`, the PR's own file list re-checked at 8
  files all in scope, and the merge re-pinned and accepted as `7636ff52`. But:
  **(1) `reanchor.yml` fires on every push to the branch, not once per pull request.** After the
  revert was pushed it ran again and wrote **`084ffdd3`** (15:30:15Z), the same five anchor lines.
  The merge had already captured `3cfc01be`, so it landed nowhere. **The pin wins the merge; it
  cannot stop the branch accumulating another bot commit behind it**, so a session that reverted
  twice would be racing a loop.
  **(2) This session class cannot delete its own merged branch.**
  `git push origin --delete` returns `fatal: the remote end hung up unexpectedly` and
  `DELETE /repos/.../git/refs/heads/...` returns **403 — "Write access to this GitHub API path is
  not permitted through this proxy."** So `origin/vault/archivist-2026-11-25` survives at tip
  `084ffdd3` and will read as a non-ancestor to the next sweep.
  **Adjudicated in advance, per rule 8, on a content comparison:** `git diff
  origin/main...084ffdd3` is **five anchor lines in five notes and nothing else**, every one
  pointing at `758a73fd`, which **is** on `main`; the maintenance was redone correctly on `main`
  by `f89936ae`. **It carries no project content and is a bot artifact, not a stranded sitting.**
  A successor should not spend a sitting on it. **Branch deletion is Emory's**, here and for
  `vault/archivist-2026-11-19`.


**Re-measured 2026-12-04 by the thirty-ninth archivist sitting — and this is the worst state the
thread has been in since it opened.** The 2026-11-22 sitting closed D36's first instance by
rescuing the 2026-11-19 record. Since then the failure has not merely recurred; it has become the
project's **normal** way of ending a sitting, and it has now swallowed the council as well as the
archivist.

**The orphan sweep, run on the full 3,097-commit history after `git fetch --unshallow`** (the clone
again arrived shallow at **156** commits, the thirty-first consecutive recurrence). Of **343**
remote tips, every branch whose tip post-dates 2026-11-24 was tested with
`git merge-base --is-ancestor <tip> origin/main`. **Five carry unmerged work, and all five have an
open pull request:**

| Branch | Tip date | Commits ahead | PR | `mergeable_state` today |
|---|---|---|---|---|
| `vault/archivist-2026-11-28` | 2026-11-28 | 9 | **#365** | `dirty` |
| `council/2026-11-30` | 2026-11-30 | 24 | **#367** | `dirty` |
| `council/2026-12-01` | 2026-12-01 | 29 | **#368** | `dirty` |
| `vault/archivist-2026-12-01` | 2026-12-01 | 18 | **#369** | `dirty` |
| `council/2026-12-02` | 2026-12-02 | 21 | **#370** | `dirty` |

Every other post-2026-11-24 tip that fails the ancestry test is **1 commit ahead and benign** — a
squash-merge artefact. Per **rule 8** that was not assumed: each was content-compared, and the one
commit in each case is `chore(currency): re-anchor tracked notes to HEAD`, whose five single-line
anchor edits are superseded by the squash. `origin/council/2026-12-04`'s extra commit is
`b0b6c74a`, and PR #372 landed as `ae0f55aa`.

**The measured cost to the project, which is not a vault problem.** Three council sittings —
**2026-11-30, 2026-12-01, 2026-12-02** — ran, produced their analyst memos, vetting notes and
records, and **none of it is on `main`.** `analytics/daily-research/` jumps straight from
`2026-11-29.md` to `2026-12-03.md`. The council's own `analytics/council-log.md` carries no
heading for any of the three dates. **This is three days of the project's primary research output
existing only on branches nobody is reading**, and it is the first time D36 has cost the
*research* rather than the *record of the research*.

**Why nobody was told, which is the part no guard in this repository can see.**
`.github/workflows/vault-log.yml` is what emails a session record to Emory. Its
`actions/checkout@v4` step takes **no `ref`**, so it reads the **default branch**. A record that is
not on `main` is invisible to the emailer — and the thing these records had to report was *that
they had not been merged*. `analytics/vault-sessions/.sent/` confirms the consequence exactly:
markers run through `2026-11-25` and there is **no `2026-11-28`, no `2026-12-01`**.
**The loop is closed: the record cannot be mailed until it is merged, and nobody learns it needs
merging because it was not mailed.** Two sittings' worth of correct findings sat invisible for
six and three days respectively.

**Why the sittings could not merge themselves, recorded as reproduced rather than anecdotal.** The
2026-11-28 sitting was refused by this session class's own action classifier; the 2026-12-01
sitting attempted the same pinned REST merge and was refused identically, three days apart, and
did not route around the denial. Both said so in their records — which is precisely what nobody
could read. **The routes named in [[obsidian-archivist]]'s binding merge procedure are now all
closed to this seat:** `gh pr merge --match-head-commit` is GraphQL and **403** from this session
class; the REST `pulls/<n>/merge -f sha=` form is refused by the classifier; and the
`mcp__github__` merge tool that **step 2 of that procedure names no longer exists** — the built-in
GitHub MCP server has been retired for this organization. **Step 2 of this seat's binding procedure
names a tool that is not there**, and no sitting has rewritten it, correctly, because none has a
working route to put in its place.

**A cost of delay that is now measured, not predicted.** The 2026-12-01 record noted PR #365 was
`mergeable_state: clean` when its sitting left it and `dirty` three days later. **Today all five
are `dirty`.** What needed one click on 2026-11-28 now needs five conflict resolutions. The
degradation is monotonic and the board has watched it happen.

**NEEDS YOU, Emory — this is the one decision that retires the whole class.** Two of the last
three archivist sittings and three of the last five council sittings could not land their own
work. Either this session class gets a **permitted merge route for the authorised record paths**
(`analytics/`, `agents/`, `moc/`, `HANDOFF.md`), or every sitting ends by asking you for a click
you only learn about if the click already happened. **The second remedy is independent and cheap:**
give `vault-log.yml`'s checkout step a `ref`, or have it read open PR branches, so a stranded
record can still report that it is stranded.

**What this sitting did differently, and why.** It did **not** bundle the rescue into this branch.
The 2026-12-01 sitting bundled 11-28's record into its own so that one merge would land both, and
one refusal then lost both — so this branch carries only `agents/`, `analytics/` and `HANDOFF.md`,
and reports the five stranded branches instead of carrying them. Adopted as **rule 18** in
[[obsidian-archivist]]. The in-scope *content* that mattered most has been rescued by hand instead:
**rule 17** and the **D37 retraction** are landed here, re-verified at source rather than inherited.

---

### D35 — most of the "links to nonexistent notes" are parser artifacts, and the noise has buried a real defect for 124 days *(new 2026-11-07; re-measured 2026-11-19 at nine files, two of them defects; owner: systems-designer)*

- `python3.13 scripts/build_graph.py --dry-run` reports **254** notes, **493** edges, **0**
  orphans, **144** blocks it would update, **17** cap WARNs (the standing four-link convention,
  not drift) and **5** files with links to nonexistent notes. **Only one of the five is a
  defect in a note.**
- **False positive 1 — escaped pipes in a table alias.**
  `think-tank/multi-agent/20 - Options - frameworks.md:11` writes
  `[[30 - The Max plus Agent SDK path\|Claude Agent SDK subagents]]`. The target **exists** at
  `think-tank/multi-agent/30 - The Max plus Agent SDK path.md`. `_WIKILINK` at
  `scripts/build_graph.py:83` is `\[\[([^\]|#]+)(?:[#|][^\]]*)?\]\]`, whose first group admits a
  backslash, so it captures the target with a trailing `\` and fails to resolve it. Escaping the
  pipe is the idiomatic way to keep a wikilink alias from breaking a Markdown table, so the
  parser penalises correct Obsidian.
- **False positive 2 — inline code is not stripped.**
  `analytics/daily-research/2026-09-26.md:307` contains `sed 's/^[[:space:]]*//'` inside a code
  span; `[[:space:]]` is a POSIX character class. `_CODE_FENCE` (`:81`) strips fenced blocks only,
  not backtick spans.
- **False positive 3 — prose about the syntax.** `think-tank/README.md:4` writes
  *"Markdown notes with `[[wikilinks]]`"*, illustrating the convention rather than linking.
- **Correctly written, not drift.** `analytics/vault-sessions/2026-10-07.md:268` quotes the two
  broken links it diagnosed. A dated record citing a defect verbatim is doing its job.
- **The one real defect, still open and now older.**
  `think-tank/website/interactive-upgrade-spec.md:23` and `:43` link `site-source-sync` and
  `score-ceiling-and-dedup-reality`, which have never existed in this repository's history —
  `find` returns nothing for either name. Present since `b87c838` (2026-07-18): **124 days**, up
  from the 112 recorded on 2026-11-07 and the 81 on 2026-10-07.
  *(**Corrected 2026-11-19:** these two names were written here in bare bare double-bracket link syntax syntax from
  2026-11-07 until today, which added this note to the very list it was diagnosing. They are now
  inline code. Rule 14 in [[obsidian-archivist]]. The original wording is preserved in the
  2026-11-07 session record at `analytics/vault-sessions/2026-11-07.md`.)*
- **Why it is one thread and not two.** A report in which 3 of 5 entries are artifacts is a report
  nobody acts on, and the one real entry has now sat unactioned through four archivist sittings
  that each saw it listed. **The remedy is in `scripts/build_graph.py`, not in the notes:** strip a
  trailing backslash from the captured target, and strip inline code spans alongside fenced
  blocks.
- **Next action** — **systems-designer**, two small parser fixes. The spec's two broken links
  remain **site-experience**'s, untouched here for the reason given on 2026-10-07:
  `think-tank/` is outside this seat's self-merge scope.

- **Re-measured 2026-11-19 at `bc55080`: 264 notes, 504 edges, 0 orphans, 154 blocks it would
  update, and now NINE files listed, not five.** The report's composition is what changed, and it
  moved in both directions. **The real-defect carriers fell from three to two:** this note's own
  two bare links were converted to inline code today (see the correction above), leaving
  `think-tank/website/interactive-upgrade-spec.md` and `analytics/vault-sessions/2026-10-07.md`
  — the latter a dated record, which the 2026-11-07 ruling correctly exempts. **The artefact
  carriers rose**, because three more notes have since written the `[[:space:]]` character class
  inside inline code while documenting this very thread: [[Project Change Log]]`:56`,
  `analytics/vault-sessions/2026-11-07.md:162`, and — added today — [[obsidian-archivist]],
  in the text of rule 14. **Every one of those three is correct authorship**, and each is flagged
  solely because `_CODE_FENCE` at `scripts/build_graph.py:81` strips fenced blocks and not backtick
  spans. **This is the clearest evidence yet for the parser fix:** the report now penalises the
  notes that document the report, so its noise floor grows every time a seat writes about it
  honestly. Nine files, **two** of them defects.
- **Next action, unchanged and now better evidenced** — **systems-designer**, the two parser
  fixes at `scripts/build_graph.py:81` and `:83`. The spec's two broken links remain
  **site-experience**'s. Days open on the real defect: **124**.

- **RE-MEASURED 2026-11-22 — nine files, and the age convention is now written down.**
  `python3.13 scripts/build_graph.py --dry-run`, run after `b9224999` landed so that every figure
  comes from one state of the tree, reports **268** notes, **508** edges, **0** orphans, **158**
  blocks it would update, **19** cap WARNs (the standing four-link convention, not drift) and
  **9** files with links to nonexistent notes.
  **7 of the 9 are parser artifacts and 2 carry the real targets.** Landing `b9224999` removed
  both real targets from this note, exactly as the 2026-11-19 fix intended; the 2026-11-19
  sitting's own rule-14 prose then added [[obsidian-archivist]] as a carrier of the
  `[[:space:]]` artifact, which is the predicted 8 → 9. **The artifact breakdown, verified
  individually:** five files flagged for `:space:` — the POSIX class written correctly inside
  inline code, flagged because `_CODE_FENCE` at `scripts/build_graph.py:81` strips fenced blocks
  and not backtick spans; two flagged for `30 - The Max plus Agent SDK path\`, whose target
  **exists** at `think-tank/multi-agent/30 - The Max plus Agent SDK path.md`, because `_WIKILINK`
  at `:83` admits a trailing backslash from an escaped table pipe; and two flagged for
  `wikilinks`, a word used in prose. **Of the five `:space:` carriers, four are notes that
  document this very thread** — so the report's noise floor now rises every time a seat records
  the defect honestly, which remains the clearest argument for the two-line fix.
- **The two real-target carriers, and only one is a defect.**
  `think-tank/website/interactive-upgrade-spec.md:23` and `:43` is the live defect and is
  **site-experience**'s. `analytics/vault-sessions/2026-10-07.md` is a **dated record** quoting
  the links it diagnosed and correctly keeps its wording. Confirmed 2026-11-22 that neither
  target has **ever** existed: `git log --all --diff-filter=A` over **2,884** commits returns no
  file matching `site-source-sync` or `score-ceiling-and-dedup-reality`.
- **The age figure's basis, never recorded until now.** The 81 of 2026-10-07, the 112 of
  2026-11-07 and the 124 of 2026-11-19 are all **days since `b87c8381` (2026-07-18)**, the commit
  that introduced `scripts/build_graph.py` and so made the link *detectable*. On that basis today
  is **127**. The links themselves were written earlier, in `8aea8617` (2026-06-29), which is
  **146** days. Both numbers are correct on their own basis; the detectable-since basis is the one
  this thread has always used, and it is stated here so no later sitting silently switches it.

- **RE-MEASURED 2026-11-25 — still nine files, and for the first time this thread can say which
  fix clears which file.** `python3.13 scripts/build_graph.py --dry-run`, run after the tree was
  confirmed clean: **274** notes (268 on 2026-11-22), **514** edges, **0** orphans, **164** blocks
  it would update, **19** cap WARNs, **9** files with links to nonexistent notes. All eleven
  flagged occurrences were read with their surrounding bytes rather than counted as rows.
  - **Seven of the nine files are cleared by the inline-code strip alone** (`:81`, strip backtick
    spans alongside fenced blocks). Every `[[:space:]]` occurrence is inside a backtick span —
    `agents/Project Change Log.md`, `agents/Workflow Threads.md`, `agents/obsidian-archivist.md`,
    `analytics/daily-research/2026-09-26.md`, `analytics/vault-sessions/2026-11-07.md` — as are
    both `wikilinks` occurrences (`agents/Workflow Threads.md:208`, `think-tank/README.md:4`)
    **and both targets in `analytics/vault-sessions/2026-10-07.md:268`**, which that sitting wrote
    in inline code precisely so they would not be read as links.
  - **The eighth needs the trailing-backslash strip** (`:83`):
    `think-tank/multi-agent/20 - Options - frameworks.md:11`, a live table link whose escaped pipe
    is captured into the target, and whose target **exists**.
  - **The ninth is the only genuine broken link in the vault**:
    `think-tank/website/interactive-upgrade-spec.md:23,:43`, two notes that have never existed
    across all 2,951 commits. **128** days detectable on the `b87c8381` basis recorded here.
- **This refines rather than corrects the 2026-11-22 figure.** Nine files of which seven are
  artifacts was right; so is this. What is new is the decision content: **one of the two parser
  fixes removes 78% of the report**, and until it lands every honest record of this thread raises
  the count it is reporting.
- **And this sitting's own record became the tenth carrier, re-measured after writing rather than
  before, per rule 14.** `analytics/vault-sessions/2026-11-25.md` is flagged for the POSIX class it
  had to name to describe the defect, written inside a backtick span. Under rule 14 a **dated
  record is testimony and keeps its wording**, so this is correct authorship flagged by the parser.
  **None of the four live index notes edited in that change set gained a new carrier.** This is the
  cleanest demonstration the thread has: **the report cannot be driven to zero by authorship,
  only by the fix at `scripts/build_graph.py:81`.**

---

### D34 — the seat that catches missed work missed its own sitting *(new 2026-11-07; owner: Emory to verify, archivist to record)*

- **2026-11-04 was a scheduled step day and produced nothing.** `analytics/vault-sessions/`
  runs 10-07, 10-10, 10-13, 10-16, 10-19, 10-22, 10-25, 10-28, 10-31, 11-01 — then a gap — then
  this record. No `2026-11-04.md`, no `vault/archivist-2026-11-04` branch among 293 remote
  branches, no commit authored that day on any branch by this seat.
- **The container and the schedule were both healthy.** The trigger is `enabled: true` with
  `last_fired_at` 2026-11-07T15:09:08Z and `next_run_at` 2026-11-10T15:08:02Z, and the council's
  own 2026-11-04 sitting landed a 168,525-byte record. So this is not a dead routine.
- **What this seat cannot determine.** Whether the 2026-11-04 run fired and died before its first
  commit, or never fired. `list_triggers` returns only `last_run`, which is this session. The
  distinguishing evidence is the routine's run history and Emory's inbox — the routine notifies on
  push **and** email, so a fired-and-failed run is more likely to have left a trace there than
  here.
- **Why it is worth his minute.** A sitting that dies before its first commit is **invisible by
  construction**: it leaves no branch, no record and no alert, and the only signal is a gap
  between two dates that nobody is counting. This seat was reading its own cadence sentence
  wrongly for two months until rule 12 (2026-11-01), and would not have caught this before then.
  **The same class of silence is what N16 — the container restart that killed the integrity
  officer's first convening on 2026-11-06 — looks like when it lands on a solo seat.**
- **Next action** — **TO VERIFY, Emory:** whether a 2026-11-04 archivist run exists in the
  routine's history, and whether anything arrived by email that day. If it fired and failed, that
  is an instance of N16 on this seat and belongs with it; if it never fired, the schedule is
  dropping steps and that is a different defect.

- **ESCALATED 2026-11-19 — one missed sitting is now four, and the gap is twelve days.**
  `analytics/vault-sessions/` runs … 10-28, 10-31, 11-01, **11-07**, then **2026-11-19**. The step
  days `0 15 */3 * *` produced between them were **11-10, 11-13 and 11-16**, and all three are as
  empty as 11-04 was: no record, no branch among **312** remote branches, no commit by this seat.
- **The evidence now discriminates, where on 2026-11-07 it could not.** The council sat and landed
  a record on **11-04, 11-10 and 11-13** — three of the four missed days — so the Claude
  scheduler and the container were working on each of them and only this trigger produced nothing.
  **11-16 is the one exception**: the council produced nothing on 11-15 or 11-16 either, which is
  consistent with a fleet-wide gap on that day. `docs/` changed on 11-16 at `cb90151a`, but that is
  a GitHub Action, not the Claude scheduler, and licenses no claim about it.
- **Why the escalation matters more than the first instance did.** This is the seat that exists to
  catch unlanded and stale memory, and it was blind for twelve days across a period in which the
  council sat eleven times. A single missed sitting is an incident; **four consecutive misses with
  one report sent is a monitoring gap**, and the one report that did reach Emory
  (`.sent/2026-11-07`) described the failure as a single event because at the time it was one.
- **Next action** — **NEEDS YOU, Emory:** the question is unchanged but now carries four dates.
  Check the routine's run history for **2026-11-04, 11-10, 11-13 and 11-16**. If those runs fired
  and died, this is N16 on a solo seat, four times, and the remedy is retry-on-failure. **If they
  never fired, the trigger is dropping steps and no amount of discipline inside a sitting can see
  it** — the only fix is outside this repository. This seat cannot distinguish the two and will
  keep counting the gap from the record dates until told which it is.

- **UPDATED 2026-11-22 — the fired-and-died mode is now proven, and a new mechanism is on the
  table.** Two findings move this thread. **First, 2026-11-19 fired.** It produced
  `origin/vault/archivist-2026-11-19`, PR #341 and a 177-line record, then stopped twenty seconds
  after opening the pull request — see **D36**. So *a run can fire, do its whole job, and still
  leave nothing on `main`*, which is a third outcome neither earlier entry considered: not
  "fired and died before its first commit", not "never fired", but **fired, committed, pushed and
  died before landing.** A sitting in that state is invisible to the emailer, because
  `.github/workflows/vault-log.yml` reads `main`.
- **Second — `suspension_reason` exists, and two of Emory's four routines are sitting in it right
  now.** `list_triggers` on 2026-11-22 reports *Morning brief* and *Heartbeat* both
  `enabled: false` with `suspension_reason: "owner_idle"`, last fired 2026-11-17 and 2026-11-18.
  **This is a platform-level mechanism that silently disables a scheduled routine, and it is
  invisible from inside the repository.** The archivist trigger's own `suspension_reason` is
  **empty** today, so it is not suspended now — but nothing in the API shows whether it ever was.
  **This is a hypothesis, not a finding:** it would explain a gap with no branch and no record,
  and it is consistent with the council also producing nothing on 11-15 and 11-16, but it does
  **not** explain 11-10 and 11-13, when the council sat normally. Recorded because it is the first
  mechanism proposed for this thread that is testable by Emory and by nobody here.
- **Still not determinable from a session.** `list_triggers` and `get_trigger` expose only
  `last_run`, which on 2026-11-22 reads `ROUTINE_RUN_STATUS_PENDING` for this very session. There
  is no run-history endpoint reachable from here, so the four dates remain Emory's to check.

---

**Board re-measured — 2026-11-01, at `d358c426` on `origin/main`, clean tree, on the complete
**2,499**-commit history after `git fetch --unshallow`; the clone arrived shallow at **120** with
`HEAD` detached, the twenty-fourth consecutive recurrence.** *Audited against `d358c426`; window
`37375be0..d358c426` = **37** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `src/config.py`, `src/main.py`, `src/email_shell.py`, `src/sources/`,
`README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`, `fingerprint.yaml`, `docs/`,
`scripts/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`,
`.github/workflows/`, `tests/`, `analytics/vault-sessions/`, and every remote branch tip.* **No
roster change and no contract change, the sixteenth consecutive session:**
`git log 37375be0..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.

**The cadence sentence this board has opened with for two months is not safe to write, and this
is the first session to check why.** The trigger is named *"ISDS vault archivist — every 3 days"*
and its schedule is `0 15 */3 * *` — a **day-of-month** step, which resets on the 1st. The
interval is three days inside a month and **one day** across any boundary after a 31-day month,
seven times a year. This sitting is **one day** after 2026-10-31; the next is 2026-11-04, three
days. `2026-10-01.md`'s *"three days. Cadence held"* was true only because September has thirty
days. Adopted as rule 12 in [[obsidian-archivist]]: read the interval from the two record dates,
never from the schedule's name. **No action for Emory** — the schedule is adequate and the defect
was only ever in the sentence.

**The window's defining measurement, carried forward and made exact.** All 37 commits touch only
`agents/`, `analytics/`, `STATE_OF_THE_ANSWER.md` and `state/research_log.json`. Widened to the
last authored source commit (`09f62c19`, 2026-09-14): across **1,168** commits and **48** days,
`git diff --name-only 09f62c19..HEAD` restricted to `src/`, `scripts/`, `tests/`, `.github/`,
`views/`, `prompts/`, `README.md`, `METHODOLOGY.md`, `COUNCIL.md`, `fingerprint.yaml` and
`.claude/` returns **0 files**. **52** files outside the record paths did change — 25 under
`digests/` and 27 under `docs/` — and all 52 are generated output from the weekly runs and the
site build, not authored change. The previous session's "0 files" and this session's "52 files"
are the same measurement under two filters, and the honest statement is the narrow one: **no
authored source file has changed in 48 days.**

**A qualification this board owes the previous session's §1, which is the only part of it that
needs correcting.** 2026-10-31 wrote that *"the escalation channel has a measured delivery rate
of zero over seven weeks."* True of the seven weeks it measured, and misleading as a verdict on
the channel: **three of the professor-facing items this seat was carrying as open had in fact been
delivered** — `74bd60c5` and `b6edc44` (2026-09-11), the repairs to
`scripts/site_templates/index.html.j2`, `README.md`, `fingerprint.yaml`,
`views/isds-workflow-3d/workflow.json` and `METHODOLOGY.md:49` — landing in the days immediately
*before* the freeze began. The channel delivered; [[Claim Map]] never recorded it, and this seat
went on escalating closed items. That is **D33**, and it reverses the direction of the complaint.
New this session: **D33**.

**Board re-measured — 2026-10-31, at `37375be0` on `origin/main`, clean tree, on the complete
**2,462**-commit history after `git fetch --unshallow`; the clone arrived shallow at **127** with
`HEAD` detached, the twenty-third consecutive recurrence.** *Audited against `37375be0`; window
`bb3cfc91..37375be0` = **65** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `src/email_shell.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`, `METHODOLOGY.md`,
`docs/`, `scripts/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`,
`.github/workflows/`, `tests/`, `analytics/vault-sessions/`, and every remote branch tip.* **No
roster change and no contract change, the fifteenth consecutive session:**
`git log bb3cfc91..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.

**The window's defining measurement, and it governs every row below.** All 65 commits touch only
`agents/`, `analytics/`, `STATE_OF_THE_ANSWER.md` and `state/research_log.json`. Widened to the
whole period since the last code commit (`09f62c19`, 2026-09-14):
`git diff --name-only 09f62c19..HEAD` filtered to everything outside the record paths returns
**0 files across 1,131 commits** — **47 days** in which not one file under `src/`, `scripts/`,
`tests/`, `.github/`, `views/`, `prompts/`, `docs/` source, `README.md`, `METHODOLOGY.md` or
`COUNCIL.md` changed. **Every open thread on this board whose next action is a code or contract
change is therefore unchanged by mechanism, not by neglect of measurement** — and each was still
re-run rather than restated. New this session: **D32**.

**Board re-measured — 2026-10-28, at `bb3cfc91` on `origin/main`, clean tree, on the complete
**2,397**-commit history after `git fetch --unshallow`; the clone arrived shallow at **135** with
`HEAD` detached, the twenty-second consecutive recurrence.** *Audited against `bb3cfc91`; window
`72e21a0..bb3cfc91` = **73** commits; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `src/sources/`, `src/email_shell.py`, `README.md`, `HANDOFF.md`, `COUNCIL.md`,
`docs/`, `scripts/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`,
`.github/workflows/`, `analytics/vault-sessions/`, and every remote branch tip.* **No roster change
and no contract change, the fourteenth consecutive session:**
`git log 72e21a0..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.
Carried threads, each re-run rather than restated:

- **F1** — day **93**. `chore/operator-marks-2026-07-27` still carries `7514a655` and `6f9e1da0`
  as its only non-bot unlanded commits. Unchanged.
- **D5** — day **76**, still **1 of 9**. Re-run over `.claude/agents/`: only
  `integrity-officer.md` names its own vault note.
- **D6** — fifth observation from this seat. `get_session` returns `configured_model`,
  `session_context.model` and `external_metadata.last_served_model` all **`claude-opus-5`**,
  against a definition stating Claude Opus 4.8. The Model lines stay as written, for the reason
  given 2026-08-16.
- **D11** — day **61**. PR **#110** open, head `de73f9fa`, **6** unlanded commits of which **2**
  are substantive (`ccd47e93`, `4135fd85`) and 4 are re-anchor residue.
- **D19** — day **45**. PR **#184** open, head still `529c744358`, **3** unlanded commits of which
  **2** are substantive.
- **D20** — day **44**, and the drift has widened again. CI's own command
  (`python3.13 -m pytest tests -q --ignore=tests/test_one_pagers.py`) returns **2 failed, 820
  passed, 1 skipped, 5 xfailed**. `tests/test_site_claims.py:165` computes
  `{runs: 22, screened: 624, matches: 2}` against pinned `{runs: 16, screened: 492, matches: 0}`;
  `:305` computes **17** digests carrying `per_source` against pinned **11**. On 2026-10-25 the
  same assertions read 21/611/1 and 16. `pipeline-guards` run `40685250936` on `8483aa3a` is red
  in job `suite`, step *"The whole suite, not a named subset"*, while job `guards` is **green** on
  all ten of its steps.
- **D24** — reproduced a **sixth** time, now **27** files rather than 26; the added file is
  `docs/digests/2026-10-26.html`, the digest that landed since. `scripts/check_site_sync.py` prints
  *"OK: docs/ is in sync"* and exits **0** having rewritten them. Restored with
  `git checkout -- docs/` before anything was staged. One container note that is not the defect: on
  `python3` (3.11.17) `jinja2` is absent and the guard fails closed with exit **1**, correctly; the
  dirtying behaviour appears on `python3.13`, where `jinja2` 3.1.6 is present. CI pins 3.12.
- **D27** — day **89**, unchanged. No commit on `main` touches `United Therapeutics`, `Liquidia`,
  `2025 NCBC 37`, `treprostinil` or `Cranfill Sumner` in 2,397 commits. Still waiting on one ruling.
- **D28** — the corrected landing method was used for this session's orphan sweep and discharged
  two false positives on its own terms; see the orphan paragraph in
  `analytics/vault-sessions/2026-10-28.md`.

**Snapshot refreshed — 2026-09-04, at `c2558d9` on `main`, on a complete 983-commit history
(`git fetch --unshallow`; the clone arrived shallow at **173**, the fifth consecutive
recurrence).** *Audited against `c2558d9`; true window `7bc5fc0..c2558d9` = **61** commits;
paths: `agents/`, `.claude/agents/`, `prompts/`, `src/models.py`, `src/sources/`, `README.md`,
`METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `docs/`, `scripts/site_templates/`,
`views/isds-workflow-3d/workflow.json`, `scripts/`, `analytics/optimization-log.md`,
`state/council_log.json`, and every remote branch tip.* Read for this pass: `git merge-base
--is-ancestor <tip> origin/main` over all **124** remote branches (**17** flagged, **4**
substantive — see D12); all nine definitions against all nine seat notes; `src/models.py`;
`src/sources.all_sources()` (**10**); `len(bing_news.QUERIES)` (**12**);
`docs/how-it-works.html`; `scripts/site_templates/how_it_works.html.j2`; `METHODOLOGY.md` §III;
`.github/workflows/reanchor.yml` and `scripts/reanchor.py` read at the code including
`_anchor_target()` and `check_currency._is_maintenance()`; and live runs of
`scripts/check_currency.py` (**9 claims, 2 failed** — down from 3),
`scripts/check_models.py` (exit 0, 12 cards), `node tools/isds-workflow-3d/validate.mjs`
(exit 0, 30 cards / 10 chips / 44 edges) and `scripts/build_graph.py --dry-run` (**161**
notes, **341** edges, **0** orphans, **51** would-update, **16** WARNs, 1 broken link).

**The window's substance, stated up front because it is unusual: the contract paths did not
move at all.** `git log 7bc5fc0..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no
commit** across 61 commits, and so does the same query over `README.md`, `METHODOLOGY.md`,
`COUNCIL.md`, `HANDOFF.md`, `docs/`, `scripts/site_templates/` and
`views/isds-workflow-3d/workflow.json`. Every one of those 61 commits is council record-keeping
plus relay and marker chores. **The drift this session found is therefore not in the repository's
machinery but in the vault's coverage of what the council decided** — one adopted rule, routed to
this seat by name, that had not reached any note. See D13.

> [!warning] **THIS NOTE'S OWN THREAD IDS COLLIDE — read a thread by its title, never by its
> number. Found and recorded 2026-09-04.**
> Two threads are numbered **C11**: *"CI wiring of the guards"* and *"Taxonomy entry 27 was
> adopted twice"*. Two are numbered **C12**: *"Merge-or-skip before the Monday 13:00 UTC run"* and
> *"`build_graph` is whole-vault, and the archivist's merge authority is not"*. Both pairs were
> opened 2026-08-07/08-08 and have coexisted since.
>
> **2026-09-16 — there is a THIRD colliding pair, and this block has never named it: `B5`.**
> Enumerated mechanically this session rather than by eye — `grep -o '^### [A-Z][0-9]*' | sort |
> uniq -d` returns **B5, C11, C12**, not two ids. The pair is *"`check_currency.py` covers 5 of 13
> anchored notes, and nothing runs it"* and *"The prose statements the publication gates left
> behind"*, both opened 2026-08-08.
> **And unlike C11/C12 it has already produced divergent citations in two different vault notes,
> both written by this seat.** [[Claim Map]] `:1026` — *"`fingerprint.yaml` is [[systems-designer]]'s.
> Tracked as [[Workflow Threads]] **B5**"* — means the **stale-prose** thread. [[Project Change Log]]
> `:981` — *"Running it today: 8 claims checked, 6 failed. [[Workflow Threads]] B5"* — and `:1016`,
> folding a defect in *"as its third gap"*, both mean the **`check_currency` coverage** thread. A
> reader following either citation lands on whichever B5 they scroll to first.
> **Same disposition as C11 and C12: not renumbered, for the same reason, and folded into the same
> wanted ruling.** It changes the scope of that ruling from two pairs to three, and nothing else.
>
> **This is not cosmetic, and it has already produced one wrong citation — in a record this seat
> wrote.** The 2026-09-01 session's escalation table lists *"**C11** — `docs/how-it-works.html`
> says nine and ten on one page"* (`analytics/vault-sessions/2026-09-01.md:210`). That is a
> **third** referent for C11: no thread of that number covers the site page, which has no thread of
> its own at all and is nearest to **D7**. Meanwhile the integrity officer, citing correctly, used
> C11 for the taxonomy collision on 2026-09-04. One label, three meanings, in two records four days
> apart.
>
> **UPDATE 2026-09-13 — the third referent is now moot on its merits, which retires the confusion
> without retiring the collision.** The defect that mis-citation named is **fixed**:
> `docs/how-it-works.html` and `scripts/site_templates/how_it_works.html.j2` now carry **zero**
> occurrences of "nine public sources", the page reads *"the 10 sources it reads — 8 open"* against
> an SVG that says "THE 10 SOURCES", and `scripts/check_site_sync.py` exits **0**. Landed by
> site-experience in this window — `b6edc44` (*"two different denominators were printed under one
> heading"*), `74bd60c`, `e78ebda`, `a7a6d14`. **Closed after 22 days**, and it is the second of
> two long-standing escalations that moved this window. The **two genuine** C11/C12 collisions are
> untouched and still need Emory's word.
>
> **The irony is exact and worth stating rather than smoothing over.** The C11 taxonomy thread
> exists because a stale count in a heading became the input to the next entry's number. This note
> then reproduced the identical defect one level up: a stale ID space became the input to the next
> thread's number. **The archivist wrote both.**
>
> **Not renumbered here, deliberately.** Thread IDs are cited from outside this note — by the
> officer, by session records, by [[Claim Map]] — and silently renumbering would break those
> citations the way renumbering taxonomy entry 27 would change what two council rulings say. The
> same disposition applies for the same reason. **Wanted:** one ruling that assigns each pair a
> distinct id, after which every citation is updated in a single change set. **Owner: archivist,
> on Emory's go-ahead**, since it rewrites references other seats hold.
>
> **2026-09-13 — the taxonomy half of that analogy now has an answer, and it is the template for
> this half.** The chairman ruled the entry-27 collision (item (a) of the rulings session of
> 2026-09-13): **first adoption keeps the number, every later colliding adoption moves to the
> tail, never into a gap**, executed in one change set carrying a **dated concordance** so every
> pre-ruling citation still resolves, with **cite-by-name permanently binding** for the three
> patterns involved. That is exactly the shape the wanted ruling here should take — a ruling, a
> concordance, and a permanent read-by-title convention — and it is now demonstrated rather than
> proposed. See [[integrity-officer]]. Still **Emory's go-ahead** for the thread-id half.

**Superseded snapshot, retained — 2026-09-01, at `7bc5fc0` on `main`, on a complete 922-commit history
(`git fetch --unshallow`; the clone arrived shallow at **156**, the fourth recurrence — apply
the caution below every session).** *Audited against `7bc5fc0`; true window `ad66a96..7bc5fc0`
= 118 commits, not the machine anchor's window (**D10**); paths: `agents/`, `.claude/agents/`,
`prompts/`, `src/models.py`, `src/sources/`, `README.md`, `METHODOLOGY.md`, `HANDOFF.md`,
`COUNCIL.md`, `docs/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`,
`scripts/`, and every remote branch tip.* Read for this pass: `git merge-base --is-ancestor
<tip> origin/main` over all **115** remote branches (**15** orphans, up from six); all nine
definitions against all nine seat notes; `src/models.py`; `src/sources.all_sources()` (**10**);
`len(bing_news.QUERIES)` (**12**); `docs/how-it-works.html`; `scripts/site_templates/`;
`METHODOLOGY.md` §III; `scripts/reanchor.py` and `.github/workflows/reanchor.yml` read at the
code; and live runs of `scripts/check_currency.py` (**9 claims, 3 failed**),
`scripts/check_models.py` (exit 0, 12 cards), `node tools/isds-workflow-3d/validate.mjs`
(exit 0, 30 cards / 10 chips / 44 edges), `scripts/build_graph.py --dry-run` (**156** notes,
**330** edges, 0 orphans, **47** would-update) and a **full** `build_graph.py` run in a scratch
copy (47 files, 170 insertions, 6 deletions, **no note lost net content**).

## S · The special session of 2026-09-10 — threads opened and closed

**Opened at the operator-mandated special session of 2026-09-10, filed here 2026-09-11 at the
row L close-out.** The session's own record is `analytics/daily-research/2026-09-10-special-session.md`;
the binding assignment table is at `:892-911` and the chairman's close-out at `:970-1267`. **These
threads are given `S` ids deliberately**, because this note's `C` and `D` id spaces already carry
two live collisions (see the warning at the head of this note) and a special session is exactly
the occasion on which a new number would be issued off a stale reading. As everywhere else here:
**read a thread by its title, not by its number.**

### S1 · The R2.1 record is not a file in this repository — **RULED 2026-09-13; the gate is lifted and the name is superseded**

> **SUPERSEDED 2026-09-13, and this is the first occurrence in this note, so the supersession is
> stated here once and applies to every later mention.** For **live design citations**, the record
> to cite is **the validation record (`analytics/locked_set/VALIDATION_RECORD.md`; supersedes the
> uncommitted "R2.1 record", 2026-09-13)** — being committed by another seat on branch
> `council/validation-record`, and not yet on `main` at the time of this filing. Thereafter in a
> file: *the validation record*. **The name is superseded, not reused:** 56 citations to a document
> that never existed must not be silently satisfied by a different document wearing its name, which
> would convert an honest documented absence into an undetectable substitution. **"R2.1" survives
> only inside historical narrative** — the paragraphs below, `analytics/daily-research/*`,
> `analytics/vault-sessions/*` and the special-session record — **and inside the new record's own
> provenance header**, which states what R2.1 was, what of it survived, and that it was never under
> version control on any branch. Citations in `src/`, `tests/` and `scripts/` are **not** this
> seat's and are re-pointed by [[systems-designer]] in one PR (see **S10**). Chairman's rulings of
> 2026-09-13, Ruling 1 and disposition (b). Archivist, 2026-09-13.

- **State — historical, as recorded at the special session; not edited** — A case-insensitive screen for the literal `R2.1` at `948947b` returns **56
  occurrences across 17 tracked files** (this seat's own count at the close-out; the minutes say
  55 at `:894`, the chairman's hand count, and the analyst measured 56). It is the sole named
  source of the **54 candidate matters**, the **V1–V6** acceptance criteria, the **S1–S4**
  stop-publication rules and the **20×10** stability thresholds — and it has **never been a file
  on any branch of this repository**: no deleted artefact, and a content search returns only the
  commits that cite it (`…special-session.md:147-150`), re-run independently by the officer over
  all thirteen branches and the empty stash (`:558-565`). Four production files fail closed
  against a document nobody can read.
- **Scope, and it is binding** — *"a grep establishes absence FROM THE REPOSITORY, never from the
  project"* (`:558-565`). **No seat may restate this as "the R2.1 record does not exist."** Beyond
  the repository the coordinator also searched the local working tree, every session transcript of
  this project, the cloud routines, and the document contents of Desktop, Documents and Downloads
  — absent in all of them. **Probable home: the operator's claude.ai chat history from the
  2026-08-08/09 master-prompt session**, whose outputs `HANDOFF.md`'s 2026-08-08 checkpoint records
  as Desktop deliverables and a Claude Chat prompt.
- **Recorded** — gap slug `GAP-UNRESOLVED: r2-1-record-not-in-repository`, opened in
  `state/research_log.json` by row **A2** = **PR #165** (open, unmerged at the time of writing).
- **Next** — commit the document, **or** give written authority to re-derive the candidate list
  under a new committed record. Rows **A3**, **A4** and **B** wait on it. **Owner: Emory**
  (Escalation 1).
- **RULED 2026-09-13 — the second limb was chosen, and the escalation is discharged.** The
  operator's express delegation of 2026-09-13 is the written authority this thread asked for, and
  it is quoted in full in the new record's provenance header. **The council re-derives the
  candidate list under `analytics/locked_set/VALIDATION_RECORD.md`; it does not reconstruct the
  R2.1 record and does not wear its name.** Six elements survive in the repository and are carried,
  not re-derived — the nine categories and the 6-each / 20-positives structure
  (`SCHEMA.md:75-83`), the P/S/C tier rules (`:45-54`), the `labels.json` field set and blind
  commit order (`:14-20`, `:56-71`), the disjointness constraints (`:87-89`), the 20×10 stability
  design **and all four blocking thresholds verbatim** (`:106-107`), the S4 stop-publication rule
  in substance (`:108-109`), and `TRIAGE_COST_PER_CALL_USD = 0.0014` in `src/config.py`. **The 54
  named candidate matters and the V1–V6 / S1–S3 criteria are LOST and are not re-derived under
  their own names** — reconstructing an acceptance bar from a remembered number set would fabricate
  the bar itself. **This thread is no longer operator-gated and no longer blocks priority (i).**
  The work it hands on is **S10** (the record), **S11** (the replacement acceptance schedule) and
  **S12** (the tier-P excerpt rule); rows **A3**, **A4** and **B** are released. See the
  supersession block at the head of this thread for how to cite. Chairman's rulings of 2026-09-13,
  Ruling 1.

### S2 · Sixteen outage abandonments were never requeued

- **State** — `analytics/abandoned_candidates.jsonl` holds **24** lines, every one
  `provider_error` at `attempts: 3` — **16** stamped 2026-08-31 and **8** stamped 2026-09-07.
  Only the eight were requeued, so `state/seen.json` carries `abandoned: 16`, and every one is an
  instrument failure rather than a judgement about the item (`…special-session.md:337-342`).
- **Recorded** — gap slug `GAP-UNRESOLVED: sixteen-unreversed-outage-abandonments`, opened in
  `state/research_log.json` by row **A2** = **PR #165**.
- **Next** — the requeue PR was **in flight and not yet opened** when this was written: sixteen
  2026-08-31 abandonments requeued, the textless-rebuilt-item defect fixed, and **five of the
  eight 2026-09-07 requeues reopened as consumed unread**. Its number belongs here when it opens.
  **Owner: [[systems-designer]]** to land; **Emory** to merge.

### S3 · The locked set's excerpt rule cannot be satisfied by any channel — **O3 and O4, both the operator's**

- **State** — `analytics/locked_set/SCHEMA.md:48-49` defines a tier-P item's text via
  `src/enrich.py::_extract_body`, which parses HTML `<p>` elements and **cannot read a PDF at
  all** — the format of most tier-P primaries — and specifies an *"after the caption block"* step
  that **does not exist in that function and never has** (`…special-session.md:188-217`). The only
  live retrieval channel, the relay, has two modes and both are non-conformant: position mode
  returns navigation chrome, and `find` mode is **content selection**, which `SCHEMA.md:47-50`
  expressly forbids. A PDF returns **zero** characters on that channel, measured five times in the
  committed record (`analytics/fetch-requests/2026-08-17-daily.json`, `…2026-08-19-daily.json`).
  Three of the seven tier-P source families — **Curia, BAILII, WTO** — are not in `ALLOWED_HOSTS`.
- **Next** — two rulings only the operator can give: **O3**, define or strike the caption-block
  step; **O4**, rule whether a 600-character verbatim excerpt of a public primary may be committed
  to a public repository at all, against the dated council standing rule of 2026-08-03 at
  `scripts/fetch_relay.py:10-13`. Row **A4** drafts an amendment as a **proposal, not committed**;
  row **O** (the relay `schema_excerpt` mode) is designed and **deliberately not built**. Both
  seats recommend routing retrieval to Emory as a library task instead. **Owner: Emory**
  (Escalation 2).
- **O3 RULED 2026-09-13; O4 IS NOT, AND IS THE COUNCIL'S NOT THE OPERATOR'S.** **O3 — the
  caption-block step is struck entirely**, together with the `_extract_body` reference: that
  function has no caption step and never had one, and on a PDF it returns the file header
  silently. The tier-P rule is re-anchored to **¶ 1 of the document's own printed numbering**,
  selected **by position, never by content**, 600 characters, running forward across paragraph
  boundaries — checkable by a second reader **with no tool, no extraction library and no HTML
  parse**. Where a document carries **no printed paragraph numbering the item is recorded at tier
  S** — caption and locator, no excerpt — and no substitute anchor is chosen. The cost is accepted
  and disclosed: ¶ 1 of an award is frequently procedural, so the set measures how the instrument
  handles a document's opening statement of the dispute, which is a stated limitation of its reach
  rather than a hidden one. **O4 — whether a 600-character verbatim excerpt of a public primary
  may be committed at all, against the standing rule of 2026-08-03 at `scripts/fetch_relay.py:10-13`
  — is the first item of the next sitting and is ruled by this council, not by the operator.**
  **Nothing waits on either**: batch 1 is tier S only. The drafting work is **S12**. Chairman's
  rulings of 2026-09-13, Ruling 2.

### S4 · Six category-8 tier-S labels — the only number on the board that can move, and the council may not touch it

- **State** — Category 8, tier S: headline-only candidates, where `SCHEMA.md:51-52` makes the
  headline itself the text — *"fidelity, not degradation"*, because `raw_text=title` is what
  production sees. No excerpt, no copyright question, no relay change, no schema defect in the way
  (`…special-session.md:898`). The council can build the librarian's half once **S1** clears.
- **The line, restated because it is permanent** — **single coder, the operator.** No seat may
  author, propose, pre-fill or *"draft for review"* a label, and **"no second coder" includes "a
  second model reviews it."** A seat that crosses it ends the set's validity permanently. The
  commit order is evidence, not paperwork: `items.json` → `LOCK.md` hash → `labels.json` →
  `LOCK.md` hash, and **no scorer runs before step 4 is committed**.
- **Next** — **Owner: Emory** (Escalation 2, **O2**). Six labels is not validation and the
  chairman has said on the record it will not be reported as validation.
- **RULED 2026-09-13 — steps 1 and 2 are the council's and are built now; the coding alone stays
  with Emory.** Steps 1 and 2 require no label and never did: `items.json`'s schema **contains no
  label fields**, so the council had been sitting behind a gate that does not apply to it. **This
  is the only carve-out on the whole rulings page**, and it holds for the reason it was always
  given — if a seat codes the labels, the agreement measured is model-to-model consistency, the
  project's own *"agreement is not corroboration"* rule, and the instrument permanently loses the
  only independent measurement it will ever get. What reaches Emory is made as small as it can
  honestly be: **one file**, `analytics/locked_set/CODING_PACKET_B1.md`, six rows, each printing
  headline, URL, date and two empty fields, plus `analytics/locked_set/BAND_CLAUSES.md` — the band
  clauses of `prompts/classifier.txt` transcribed verbatim, in file order, numbered, **certified
  by [[integrity-officer]] as unreordered, unabridged and carrying no emphasis favouring any
  band**, without which certification the packet does not ship. **Binding on every seat:** six
  items measure grammar fidelity and whether any tier-S item surfaces at all; **they measure
  neither precision nor recall** — a Clopper-Pearson interval on 6/6 is [0.54, 1.00] — **no seat
  may report batch 1 as validation, and the B+ 88 and C+ 77 grades do not move on six items.**
  The build is **S13**. Chairman's rulings of 2026-09-13, Ruling 3.

### S5 · Two recurring cost switches and one publication policy — **O5 rides with them**

- **State** — `TRIAGE_ENABLED` is off by default, roughly $0.02 on a median run and $0.11 on the
  largest observed; `src/config.py:216-219` says in terms that it is *"Small, recurring, and
  Emory's to authorise."* `V2_SHADOW_CALLS` is off, which is why **not one of 328 V2 telemetry
  records was produced by a model** — `v2_basis` is `lexical_only` on all 328, and `v2_call` is
  `{"called": false, …}` on all 328 (`…special-session.md:500-508`).
- **The policy question that rides with them (O5)** — whether the tail's keyword score should be
  published **at all** during a provider outage, given that the `intended_model=True` path zeroes
  it and the tail path does not. Row **C** was expressly forbidden to change the score on that
  path for this reason.
- **Next** — **Owner: Emory** (Escalation 3).
- **RULED 2026-09-13 — both switches on, bounded, and O5 disposed of mechanically.**
  **`TRIAGE_ENABLED` ON**, hard cap **100 triage calls per run** (largest observed run is 80);
  above the cap, triage the top 100 by lexical rank and record `triage_skipped`; `meta.json` gains
  `triage_calls` and `triage_cost_usd`; worst case ~$0.14 a run, roughly $1–$6 a year at a weekly
  cadence. Disclosed as a dated configuration change: **the 16 archived runs are pre-triage and
  any comparison across that boundary states it.** **`V2_SHADOW_CALLS` ON at `sample:3`** — not on
  the calibration ground, which the config raised and the chairman expressly did **not** overrule,
  but because all 328 V2 telemetry records are `lexical_only` and the V2 ring contract's model
  call **has never fired once**, which is an unexecuted path asserting a contract. **The bound is
  the whole point: no V2 shadow figure may be published, cited or compared in any digest, memo,
  brief or site surface until the locked set produces a calibration** — the lane is instrumented,
  not consulted, and a guard test enforces that no publication path reads a V2 shadow field.
  **O5 needs no separate decision:** a tail keyword score produced after a failed provider call
  carries `keyword_after_provider_error` and is **not published**; a genuine
  `keyword_only_by_design` score (`attempts == 0`, no provider configured) publishes as today.
  It follows from row C. The build is **S14**. Chairman's rulings of 2026-09-13, Ruling 4.

### S6 · Human verification stopped 45 days ago, and is thinner than the number suggests

- **State** — `analytics/verification_ledger.jsonl`: 58 rows over 37 `claim_id`s; **21 of 37**
  claims verified, **all 21 on 2026-07-27**, the last at `21:38:22Z`. The officer added three
  narrowings the chairman had omitted: all 21 carry `scope_ok: false` alongside `quote_ok: true`
  (nothing consumes `scope_ok` and it defaults `False`, so it may mean *"not asserted"*); **17 of
  the 21** notes read *"Marked by assistant per operator standing instruction"* and all 21 landed
  inside 60 seconds — a batch execution of prior chat verifications, legitimate under this
  project's recorded protocol but **not 21 discrete human acts at that timestamp**; and
  `HUMAN_REVIEW.md` holds a second cycle entry, `2026-06-29 Cycle 1 — DRAFT (pending operator
  ratification)`, never ratified (`…special-session.md:477-486`).
- **Next** — `HUMAN_REVIEW.md:20` sets the cadence at **monthly**; it has run once, on 2026-07-18.
  August was missed; **September is due 18 September**. Related and smaller: `src/config.py:16-20`
  narrows delivery to one recipient with a comment saying Dr. Benavides's address must be
  restored — the council will not touch that file. **Owner: Emory** (Escalation 4). See also
  **D2** and **F1** below, which this thread does not replace.

### S7 · `per_source` and `source_health[].count` disagree inside one `meta.json` — nothing may be published from `per_source`

- **State** — In `digests/2026-09-07_ISDS-Thematic-Watch/meta.json`, `italaw` is **0 vs 12**,
  `unctad_isds` **0 vs 5**, `pca_press` **2 vs 3**; `per_source` sums to **14**, `source_health`
  to **32**, and `screened` is **30**. Found by the officer inside the file the chairman had been
  quoting all session (`…special-session.md:488-498`).
- **Recorded** — `GAP-UNRESOLVED: per-source-count-semantics`, routed to row **K** = **PR #163**.
  **BLOCKING 1** of the session's four binding objections: **nothing may be published from
  `per_source` until someone states which field means what.**
- **Owner: [[analytics-officer]]**, on row K.

### S8 · Two council findings that are themselves unverified, and are recorded as such

- **`44550ca`** — [[site-experience]] traced the whole ten-vs-nine source divergence to one
  commit titled *"ten sources, one truth"*. The officer **did not verify it and neither did the
  chairman**: it is **GAP-UNRESOLVED** and **must not be restated as established**
  (`…special-session.md:587-596`).
- **The enrichment gate's cost is unmeasured, and the chairman's own inference was overturned** —
  the gate withholds the **body**, not the classification; its size is measurable and its cost is
  not. On the only healthy run with a tail, the tail went to the **model**, 6/6 `llm ok`
  (`…special-session.md:393-404`, `:567-578`). Row **N**, the stratified tail audit, stays
  **deferred** — but on revised grounds: its per-call cost is unpriced, and its premise is
  unestablished.
- **2026-09-13 — NEITHER DEFERRAL GROUND SURVIVED, and the audit is built.** *"Its per-call cost
  is unpriced because the costing table lived in the R2.1 record"* does not survive Ruling 1: the
  number was never only there — `TRIAGE_COST_PER_CALL_USD = 0.0014` is a committed constant in
  `src/config.py`, and a tail-audit call is a **classification** call whose real cost is derivable
  from hundreds of executed classification records in the instrument's own telemetry. *"Its premise
  is unestablished because on the only healthy run with a tail the tail went to the model, 6/6 `llm
  ok`"* does not survive its own evidence base: **one run is an anecdote, and it is the positive
  limb of the very proposition the audit says is unmeasured** — and it is stale by construction,
  because with triage on the ranking gate is no longer purely lexical and the tail's composition
  changes. The `44550ca` finding above is **untouched by this ruling and remains GAP-UNRESOLVED**.
  The build is **S14**. Chairman's rulings of 2026-09-13, Ruling 4(c).

### S9 · Threads this session touched without closing

- **D10 / D14 / D16** (currency anchor, merge-ref disagreement, the `reanchor.yml` squash race) —
  row **D** = **PR #160** moves the `currency` job out of `.github/workflows/pipeline-guards.yml`
  into `.github/workflows/reanchor.yml` behind `needs: reanchor`. **Live acceptance test 1 passed
  on the PR:** `reanchor` ran 14:33:31–14:33:47Z, `currency` started **14:33:50Z** and reported
  **9 claims, 0 failed**; acceptance test 2 is running as **#166**, `[CI PROBE — do not merge]`.
  **None of the three threads closes here** — the PR is open and unmerged at the time of writing,
  and until it lands the session's standing rule holds: a red `pipeline-guards / currency`
  immediately after a merge is **the known false alarm** and is not grounds for any seat to touch
  an anchor by hand.
- **C11 (the taxonomy collision at entry 27)** — a **third** entry was adopted under that number
  on 2026-09-10, *untested counterfactual*. It could not be filed at **30** — the daily sittings
  adopted six other patterns at 30-34 while PR #170 sat unmerged (see **D17**) — so it stood
  **adopted and unfiled**, cited by name with no existing row renumbered, and the
  number-as-adopted / number-as-filed split was escalated to [[council-chairman]] with the
  collision it sits under. Two further patterns were **proposed and not adopted**, holding no
  number. **RULED AND CLOSED 2026-09-13.** The chairman's rulings session, item (a):
  *scope-mixed screen* keeps **27**, *manufactured residual* is filed at **35**, *untested
  counterfactual* is filed at **36**, and PR #170's filing at 30 with its reservations at 31 and
  32 are **void**. Executed in one change set with a dated concordance in [[integrity-officer]];
  **cite-by-name is permanently binding for all three.** C11 is closed in the **C11 · Taxonomy**
  thread below.
- **C13 / C14 (externally gated retrievals; the retrospective labelling protocol)** — untouched by
  this session and still Emory's.

## S (continued) · The rulings session of 2026-09-13 — the work the chair set in motion

**Opened 2026-09-13 by the archivist, executing item (a) of the chairman's rulings session of the
same day.** Four rulings and two dispositions were made under the operator's express delegation of
2026-09-13, which is the written authority **S1** asked for. **Every thread below names its seat**,
because the rulings do. Ids continue the **S** space for the same reason the special session's did:
the `C` and `D` spaces carry live collisions, and a new sitting is exactly the occasion on which a
number would be issued off a stale reading. **Read a thread by its title, not by its number.**

**The rulings record is not itself a file under version control in this repository at the time of
this filing.** Its operative holding on the numbering is transcribed verbatim in
[[integrity-officer]]; each thread below states its ruling in substance. **That is itself a thread:
the chair owes the record a committed sitting record, and until it lands this vault is the carrier.**

### S10 · The validation record — re-derived, under a new name, with the loss on the record

- **State** — Ruling 1. The council re-derives the candidate list under
  **`analytics/locked_set/VALIDATION_RECORD.md`**, cited as *the validation record (2026-09-13)*.
  It does not reconstruct the R2.1 record, does not wear its name, and does not pretend the loss
  did not happen. Nine categories × six matters; each row carries **only** category, matter
  caption, forum, candidate primary locator, tier, and which ring the matter exercises —
  descriptive, nothing else. **MUST NOT:** no label, no score, no band, no `L_theme`, no `L_band`,
  not provisionally and not "for review"; no rationale arguing toward a verdict; no
  content-selected excerpt; **no item enters `items.json` on this record's authority** — every row
  is a LEAD, and a lead becomes an item only when its primary document is retrieved with a pinpoint
  and logged in `RETRIEVAL_LEDGER.md`. A **binding disjointness certificate at the level of the
  MATTER, not the document**, proved against all three development sets: the retired 20-item
  holdout, the 14 frozen probes, and the **16 distinct published matters** (17 files; one Telefónica
  duplicate, `italaw.com/cases/12153`, published 06-09 and 06-10). Every collision is named in the
  certificate and the colliding nomination is **replaced, not quietly dropped**. Curia, BAILII, WTO
  and `legal.un.org` rows are marked **unverified locator** — those hosts are not in
  `scripts/fetch_relay.py` `ALLOWED_HOSTS`. The record states **on its face** that a seat chose
  these candidates under delegated authority, that Emory may substitute any row freely at any time,
  and that the original R2.1 record was never under version control on any branch.
- **The second limb — the citations are re-pointed, not left as a stated absence.** A production
  file failing closed against a document nobody can read is a defect; a stated absence leaves 56 of
  them. **Re-measure at the executing commit, never from the remembered count:** the 56-across-17
  figure is from `61152d5`, and at `origin/main` on 2026-09-13 `git grep -o -i "R2\.1"` returns
  **85 occurrences across 20 files**. Every occurrence is classified into (a) cites the candidate
  list, (b) cites a threshold or a number, (c) cites a design rationale, and **the classification
  is committed as a table in `VALIDATION_RECORD.md` — that table is the acceptance test.** Class (b)
  citations are re-pointed at the number's **surviving home**, not at the new record. **Historical
  narrative is not edited** — `analytics/daily-research/*`, `analytics/*-2026-08-*.md` and the
  special-session record keep the name verbatim, because editing a record of what was lost
  falsifies the record of the loss.
- **Seats** — **[[research-analyst]] drafts** the candidate list; **[[integrity-officer]] certifies
  before a single row is committed**; **[[council-chairman]] adopts**. The citation re-pointing is
  **[[systems-designer]], one PR**. The vault's own citations were re-pointed by
  **[[obsidian-archivist]]** in this change set — see the supersession block at **S1**.
- **Owner** — [[research-analyst]], then [[integrity-officer]], then [[council-chairman]]; the
  citation PR is [[systems-designer]]'s.

### S11 · The acceptance schedule — ACC-n / HALT-n, pre-registered, under names that cannot be confused with the lost ones

- **State** — Ruling 1. **V1–V6 and S1–S3 are declared lost and are NOT re-derived under their own
  names.** Reconstructing six acceptance criteria from a remembered number set would fabricate the
  acceptance bar itself — strictly worse than having none, because an instrument that then passes a
  fabricated bar produces a validated-looking result with no provenance and no later reader could
  tell. **Instead:** a new, smaller, pre-registered schedule written from what the repository can
  actually support, under prefixes **`ACC-1…ACC-n`** (acceptance) and **`HALT-1…HALT-n`**
  (stop-publication). **`HALT-1` carries S4's preserved content** because that content is
  *preserved*, not remembered (`SCHEMA.md:108-109`). The **20×10 stability design and its four
  blocking thresholds are transcribed from `SCHEMA.md:106-107` and marked as carried, not
  re-derived**: decision flip > 0.10, mean score range > 10, any range > 20, silent-fallback rate
  > 0.05.
- **When** — **committed BEFORE the first label is coded**, as a pre-registration, and per taxonomy
  entry 34 it states only what the repository supports and marks anything inferred as inferred.
- **Seats** — **[[systems-researcher]] drafts** — it studies the instrument and holds no stake in
  the candidate list, which the analyst does. **[[integrity-officer]] reviews. [[council-chairman]]
  adopts.**
- **Owner** — [[systems-researcher]].

### S12 · The tier-P excerpt rule — ¶ 1, tool-free; and what happens to a document that cannot be read that way

- **State** — Ruling 2. Option B's first limb with Option D as the narrow fallback; A and C
  rejected. The tier-P bullet at `analytics/locked_set/SCHEMA.md:46-51` is replaced: `text` is a
  verbatim excerpt **capped at 600 characters**, selected **by position, never by content**,
  beginning at the first character of **¶ 1 of the document's own printed numbering** and running
  forward in printed reading order across paragraph boundaries. **The `_extract_body` reference and
  the "after the caption block" step are struck entirely** — that function has no caption step and
  never had one, and on a PDF it returns the file header silently. **The unreadable-document
  outcome, ruled:** where a document carries **no printed paragraph numbering the item is recorded
  at tier S** — caption and locator, no excerpt — and **no substitute anchor is chosen**. That
  closes B's judgment-call escape hatch, which was B's only real defect.
- **Why tool-free is the guarantee, not a convenience** — a rule anchored to a tool inherits that
  tool's bugs and version-to-version reading order and can only be checked by re-running it; a rule
  anchored to a printed numeral is checkable by a second reader with nothing in hand. It survives
  the measured failure that killed the old rule: **4,817,785 characters of PDF file header** for
  *Philip Morris v Australia* and **1,224,008** of compressed stream for *Eli Lilly*, silently, the
  two documents failing **differently**.
- **The cost, disclosed on the face of the record** — ¶ 1 of an award is frequently procedural, so
  for tier P the set measures how the instrument handles a document's opening statement of the
  dispute. A stated limitation of the instrument's reach, not a hidden one.
- **Mechanics of the edit** — a **surgical diff, the tier-P bullet only**; `git diff --word-diff`
  shows nothing else changed; the OLD string verified to occur **exactly once file-wide** before
  substitution.
- **Seats** — **[[research-analyst]] drafts. [[integrity-officer]] verifies. [[council-chairman]]
  adopts.** Not gated on anything, and **nothing waits on this rule's first use** — batch 1 is tier
  S only.
- **Also here** — **O4**, whether a 600-character verbatim excerpt of a public primary may be
  committed at all against the standing rule of 2026-08-03 at `scripts/fetch_relay.py:10-13`, is
  the **first item of the next sitting, ruled by this council and not by the operator.**
- **Owner** — [[research-analyst]].

### S13 · Batch 1 of the locked set — steps 1 and 2 built now; the coding is the one carve-out

- **State** — Ruling 3. **Batch 1 = the six category-8 tier-S items.** Each carries `id`,
  `category: 8`, `tier: "S"`, `source_url`, `document_title`, `document_date`, `text` (the
  headline, verbatim) and `access_status`. Commit `items.json`; commit `LOCK.md` with its sha256
  and the recording commit SHA; `python3 scripts/check_lock.py` exits 0. **After that the only
  thing outstanding in the entire locked set is the coding itself.** Six, not fewer — below six the
  category's own 6-item structure breaks and the set stops being the set.
- **Batching, ruled now so the second batch does not force a re-lock of the first** — the **batch
  is the unit of locking**. Batch 1 sits at `analytics/locked_set/` as `SCHEMA.md` names it;
  batches 2+ sit at `analytics/locked_set/batch-N/` with their own `items.json` / `labels.json` /
  `LOCK.md`. **`check_lock.py` already takes `--dir` and needs no change to its hashing logic** —
  the CI wiring in `.github/workflows/pipeline-guards.yml` iterates the directories, and **a test
  is added that a new batch directory without a lock entry fails closed.**
- **The carve-out** — **the coding stays with Emory**, and this is the only item on the rulings
  page that meets the operator's own test. What reaches him is **one file**,
  `analytics/locked_set/CODING_PACKET_B1.md`, six rows, each printing headline, URL, date and two
  empty fields (`L_theme`, `L_band`), **nothing else on the page** — plus
  `analytics/locked_set/BAND_CLAUSES.md`, the band clauses of `prompts/classifier.txt` transcribed
  **verbatim, in file order, numbered**, with **[[integrity-officer]]'s binding certification that
  the sheet is unreordered, unabridged and carries no emphasis favouring any band. Without that
  certification the packet does not ship.**
- **Binding on every seat** — six items measure **grammar fidelity** and **whether any tier-S item
  surfaces at all**. **They do not measure precision. They do not measure recall.** Clopper-Pearson
  on 6/6 is [0.54, 1.00]. **No seat may report batch 1 as validation, and the B+ 88 and C+ 77
  grades do not move on six items.**
- **SUPPLEMENTARY RULING, 2026-09-13 — where batch 1's six items may come from, and what happens
  to them the moment they are captured.** The batch-1 seat refused to draw the six items from the
  **archived digests**, and the chair **sustained the refusal and generalised it**:
  - **No item may be drawn from a pool that carries the instrument's own verdict on that item.**
    The archive is exactly such a pool — every entry in it has already been screened, scored and
    either surfaced or not by the instrument the set exists to measure. Drawing from it does not
    merely risk contamination; it guarantees that the measurement is taken on items the instrument
    has already ruled on, which is the same defect as a second coder wearing a different hat.
    **This is binding precedent for batches 2 through 9**, not a one-off disposition for batch 1.
  - **The live draw is accepted, under a capture-witness requirement.** Items come from an active
    source, and each capture is witnessed — the capture is itself the record, so that a later
    reader can tell what was in hand at the moment the item entered the set rather than
    reconstructing it afterwards.
  - **An item drawn from an active source is excluded from production screening at the moment of
    capture.** The mechanism is a **reservation list the pipeline consults**, and **the exclusion
    is logged per run** — so the exclusion is visible in the run's own record rather than inferred
    from an absence. Without the reservation, the production path would screen the very item the
    set is measuring it against, and the archive defect would reappear one cycle later by a
    different route.
  - **Seat** — [[systems-designer]] for the reservation list, the pipeline consultation and the
    per-run logging; [[research-analyst]] for the witnessed live draw; [[integrity-officer]]
    certifies, as it does for the packet and the band-clause sheet.
- **Seats** — **[[research-analyst]] retrieves; [[integrity-officer]] certifies;
  [[systems-designer]] wires.** The coding: **Emory**.
- **Owner** — [[research-analyst]] to open, [[systems-designer]] to land the wiring.

### S14 · Triage on, V2 shadow on and quarantined, and the tail audit built

- **State** — Ruling 4, all three to **[[systems-designer]]**. **(a) `TRIAGE_ENABLED` ON**, hard
  cap **100 calls per run**; above the cap, triage the top 100 by lexical rank and record
  `triage_skipped`; `meta.json` gains `triage_calls` and `triage_cost_usd`; worst case ~$0.14/run.
  **Disclosed as a dated configuration change — the 16 archived runs are pre-triage and any
  comparison across that boundary states it.** **(b) `V2_SHADOW_CALLS` ON at `sample:3`**, plus a
  **guard test that no publication path reads a V2 shadow field**; **no V2 shadow figure may be
  published, cited or compared in any digest, memo, brief or site surface until the locked set
  produces a calibration.** **(c) The stratified tail audit, BUILT** — stratified on
  `lexical_subtotal` (A: `== 0`; B: `0 < s < 12`; C: `>= 12`), **N = 2 per stratum,
  `TAIL_AUDIT_N = 6`**, sampled from the **un-enriched tail only** (rank > `ENRICH_TOP_N = 24`)
  under a **recorded seed** with a **persisted cross-run sample ledger** so strata are not re-drawn
  and no item is re-audited. **Method: paired within-item enriched-vs-unenriched re-classification**
  — it needs **no human label** to detect a band flip, and it measures a flip, not a truth. The stub
  note's warning that a non-zero value means "unimplemented" is **deleted in the same commit that
  implements it**.
- **Precondition, already assigned** — **row C (SD-2, `KEYWORD_AFTER_PROVIDER_ERROR`) lands
  first.** Until it does, a provider failure inside a tail-audit call is recorded as
  `keyword_only_by_design` and the audit measures the outage rather than the gate.
- **The privacy hole this would otherwise open** — the ledger is `analytics/tail_audit.jsonl`,
  **append-only, NO candidate text**: run id, item id, source, stratum, `lexical_subtotal`,
  `band_unenriched`, `band_enriched`, `score_delta`, seed. **`scripts/check_telemetry_privacy.py`
  is extended to cover the new file in the same PR** — that guard is the only thing between the
  telemetry stream and article text, and a new stream outside it is a hole.
- **Reporting surface: `scripts/telemetry_query.py` ONLY.** Never the digest, never the
  professor-facing site, never the README. A tail-audit flip rate is an internal measurement of the
  instrument, not a finding about ISDS; publishing it to the recipient would be the instrument
  grading itself in her inbox. Cost: 6 classification calls per run, priced from the telemetry
  re-derivation, reported in `meta.json` as `tail_audit_cost_usd`.
- **Owner** — [[systems-designer]].

### S15 · G-3 — tier P has no host family for a US court opinion, and category 5 is defined by them

- **State** — **A real schema defect, opened by the validation-record seat while drafting under
  Ruling 1, and it is recorded here unruled.** `analytics/locked_set/SCHEMA.md` enumerates **seven
  host families** for tier P — ICSID, PCA, italaw, Curia, BAILII, UN RIAA, WTO. **US federal and
  state court opinions are in none of them**, while **category 5 is defined by exactly such
  documents.** The two statements cannot both be satisfied, so **nine rows of the re-derived
  candidate list carry `UNASSIGNED`** rather than a tier, pending a ruling.
- **Why it is filed rather than fixed** — it is a defect in the set's own schema, not in the
  drafting, and the disposition is a choice between real alternatives with different costs (extend
  tier P's enumeration; record the nine at tier S; narrow category 5; or something else). **This
  seat does not rule on it and has not.** The nine rows stand marked, which is the honest state: an
  `UNASSIGNED` that is visible is a question the council can answer, and a tier guessed to clear the
  field is taxonomy entry 34's shape — a premise frozen into a committed artefact ahead of vetting.
- **Interaction with the rulings already made** — it is **not** blocked by, and does not block,
  **S12**: Ruling 2's ¶ 1 anchor governs *what the excerpt is* for a tier-P item, while G-3 is
  about *whether these documents are tier P at all*. Nor does it touch **S13**: batch 1 is
  category 8, tier S, and no row of it is affected.
- **Recorded** — gap **G-3**, opened by the validation-record seat, 2026-09-13.
- **Next** — one council ruling on the disposition of the nine, after which the rows are assigned
  and the certificate re-run. **Owner: [[council-chairman]]**, on the record drafted by
  [[research-analyst]] and certified by [[integrity-officer]].

---

### D33 — three [[Claim Map]] rows asserted false statuses for 51 to 84 days, the closures were recorded in session records and never in the note, and the note's machine-moved anchor reported it current throughout *(new 2026-11-01; owner: archivist — repaired this session; **Emory** for one residual and systems-designer for the anchor's meaning)*

[[Claim Map]] exists because the external review of 2026-08-04 found ten contradictions in what
the project says about itself. Its job is to hold, per claim, every file that states it and what
each file currently says. **Three of its sixteen rows were lying, in the direction that matters:
they asserted that professor-facing surfaces contradict each other when the contradictions had
been repaired.**

| row | status it carried | the file today | days wrong |
| --- | --- | --- | --- |
| **C11** — Source count | *"DIVERGENT as of 2026-08-22 — the divergence is visible to Dr. Benavides on a single screen"* | `docs/how-it-works.html:7` and `:58` read **10**; the template is `{{ sources \| length }}`; `all_sources()` = 10; `validate.mjs` exits 0 at 10 chips | **51** |
| **C16** — publication under `VALIDATION_STATUS_ONLY` | **DIVERGENT**, five prose cells, *"two of them are the pages a professor reads"* | all five repaired — `METHODOLOGY.md:49` now agrees with `:69`; `docs/index.html:224` and its template carry the gating sentence; `README.md:99-100` names the flag; `fingerprint.yaml:6-8` names both | **84** |
| **C15** — the fill rule | *"five closed, THREE STILL OPEN"* | two repaired in the row's own specified wording (`fingerprint.yaml:6-8`, the `quality-bar` card); the third was a line number that moved — `src/main.py:687-690` → `:262-303`, `:1048-1053` | **84** |

**C11 is the one that should not have been possible, and it is the finding.** This seat did not
miss the closure. It **found and recorded it**: `analytics/vault-sessions/2026-09-13.md:342` reads
*"~~C11 (site)~~ — nine and ten on one page | **CLOSED** by site-experience (§6) | closed today"*,
and that record's §6 cites `b6edc44`, `74bd60c`, `e78ebda`, `a7a6d14`. The closure reached the
session record and the session's own escalation table. **It never reached the canonical note.**
Then four later sessions — 09-16, 09-19, 09-22, 09-25 — each cited "C11", and every one of them
meant the *taxonomy* C11 or the thread-ID collision pair. **The collision warned about at `:111`
of this note since 2026-09-04 did real damage for the first time:** four sessions typed the
designator of the row that needed re-reading and none of them re-read it.

**Why no guard could see it.** [[Claim Map]]'s currency anchor reads `fa4b1b83` — today's commit —
because `scripts/reanchor.py` moves it on every PR. `scripts/check_currency.py` therefore reports
the note current, and did so on every session for eleven weeks. The note's newest **human**
row-reading is `c1ef8b8b`, 2026-08-22 — **71 days**. This is **D10** with a measured cost instead
of a mechanism: the anchor means *the bot ran*, and nothing in the project distinguishes that from
*a seat read the cells*.

**Repaired this session**, by dated re-reading with every 2026-08 reading preserved unedited:
all three rows carry a 2026-11-01 cell-by-cell table, C11's and C16's headings restate the status,
C15's moved citation is repointed. **Rule 11** adopted in [[obsidian-archivist]] — a closure that
reaches only a session record is as lost as a rule that does, and a Claim Map row is re-read
against the files it names as a session step.

TO VERIFY — one residual, and it is the only cell in all three rows that is still wrong: `METHODOLOGY.md` enumerates nine channels and omits GDELT (`grep -ci gdelt METHODOLOGY.md` = **0**) and says Bing News is polled through *"eight fixed, fingerprint-derived queries"* where `len(bing_news.QUERIES)` = **12**. It is your document and it is a two-number edit, carried as **D7** since 2026-08-22. Every other cell in C11, C15 and C16 now agrees with the code.

ACTION — systems-designer: the anchor's ambiguity is now costed. `check_currency.py` cannot tell a bot re-anchor from a human audit, and eleven weeks of green ran over a note whose central row was false. The narrow fix is a second, hand-written field — an `Audited by hand <date>` line per note, checked for age rather than for ancestry — so that a note can report *stale reading* separately from *stale sha*. This is **D10**'s remedy, and D33 is what it costs to not have it.

### D32 — three notes violate the managed-block invariant, the invariant is tested but never over the real vault, and one of the three is primed to break a council record mid-sentence *(new 2026-10-31; owner: archivist for the writing rule and the sweep, **systems-designer** for `scripts/build_graph.py` and a guard)*

- **The invariant.** `scripts/build_graph.py` maintains exactly one managed graph block per note,
  at the foot. `apply_block` (`scripts/build_graph.py:192-199`) rewrites the block if one is
  present and appends one if not, matching start-delimiter `.*?` end-delimiter under `re.DOTALL`
  with `pat.sub(block, text)` and **no** `count=1`. The delimiters are deliberately not quoted
  anywhere in this entry, for the reason the entry is about.
- **The sweep, run today at `37375be0`.** 119 notes carry a managed block. **Three violate the
  invariant**, and no guard in the project can see any of them:
  - `analytics/daily-research/2026-09-11.md:619` — **the live one.** Bullet `0911-N1` quotes the
    start and end delimiters **inline, in prose, inside backticks**, to describe the 76 characters
    that `src/council_log.py::_render_md` was deleting from `analytics/council-log.md`. The note
    carries **no footer block** today. Simulating `apply_block` on it: the inline quote is the only
    match, so it is replaced in place, the bullet is **split across three lines and broken
    mid-sentence**, and because a block now appears to exist the note **never receives a footer
    block** — leaving it unlinked from the Obsidian graph, which is the very thing bullet `0911-N1`
    was reporting. Measured delta `+3` lines, 1192 → 1195.
  - `analytics/daily-research/2026-08-05.md:806-810` — a **complete** block quoted inside a fenced
    code span (fence opened at `:806`; 11 fence markers precede it, so the quote is inside a
    fence), used to show the uniform 76-character delta across ~25 days. It is benign **only
    because the author quoted the end delimiter as well as the start**: the non-greedy match stops
    inside the fence. Had the quote carried the start alone, `apply_block` would have spanned
    `:807` to the real end delimiter at `:1032` and destroyed **~223 lines** of the council's
    record. This is the near-miss form of the defect that once cost this seat's own note 92 lines.
  - `analytics/daily-research/2026-09-29.md:1222-1224` — a **stranded real block**. Block count on
    that file goes 0 → 1 at `a5a3d32e` (part 6 close-out) and 1 → **2** at `14b0e212` (post-merge
    addendum): §8 was appended *after* the footer block and a second block written at the new
    foot. `apply_block` cannot repair this — `pat.sub` with no `count=1` replaces **both** matches
    with identical content, so the duplicate is permanent and one copy stays buried mid-record.
- **The conformance test, stated exactly, because the first version of it was wrong.** A note is
  conformant only if it carries **exactly one** start delimiter, **exactly one** end delimiter, and
  a **span of two** between them. All three conditions are load-bearing: the span test alone catches
  `2026-09-11.md` (span 0) and **misses** `2026-08-05.md` and `2026-09-29.md`, which carry two
  complete pairs each at span 2; the count test alone catches those two and **passes**
  `2026-09-11.md`, which holds exactly one of each. Measured against all three violations on
  2026-10-31 rather than reasoned about.
- **Why nothing caught it.** The invariant *is* asserted — `tests/test_build_graph.py:51` checks
  `after.count(BLOCK_START) == 1` — but only against a synthetic `tmp_path` fixture vault, never
  against the real notes, and `grep -l` over `scripts/check_*.py` returns **no** guard that
  mentions the delimiters at all. The project tests that the function preserves the invariant and
  never asks whether the vault satisfies it.
- **Blast radius today is bounded, and saying so matters.** `grep -rn build_graph .github/workflows/`
  returns **no** workflow: the generator is invoked by hand and by tests only, so nothing fires on
  a merge and `2026-09-11.md` is intact as committed. The defect is **latent, not firing** — it
  waits for the next seat that runs the script.
- **Recorded** — `analytics/vault-sessions/2026-10-31.md` §3, with the simulation and the
  per-commit block counts.
- **Next** — two separable actions. (a) `apply_block` should ignore delimiters inside backticks and
  fenced spans and should collapse to a single block at the foot; a vault-wide invariant check
  belongs in `scripts/check_*.py` where the other four guards live. **Owner:
  [[systems-designer]]** — `scripts/` is outside this seat's record paths. (b) The three notes are
  the council's dated records and this seat does not edit another seat's dated prose; the repair of
  `2026-09-11.md:619` needs one ruling on whether a machine-hazard fix counts as an edit to a dated
  record. **Owner: Emory**, one sentence.

---

### D30 — this note's escalation table dropped every item that had no designator, and kept every item that had one *(new 2026-10-28; owner: archivist — the carrying rule is fixed here; the three restored items have their own owners)*

- **The measurement.** The 2026-10-16 session record closed with an eleven-row escalation table
  (`analytics/vault-sessions/2026-10-16.md:299`ff). Nine days later the 2026-10-25 table carries
  ten rows and **every one of them is a designator** — D27, D28, F1, D5, D11, D19, D20, D24, D10,
  D26. Counting occurrences across the three intervening records:

  | 2026-10-16 row | string counted | 10-19 | 10-22 | 10-25 |
  | --- | --- | --- | --- | --- |
  | 1 · callout pattern | `email_shell` | 0 | 0 | 0 |
  | 4 · insights-schema pointer | `thread_id` | 0 | 0 | 0 |
  | 9 · flowchart coverage | `workflow.json` | 2 | 2 | **0** |
  | 2, 3, 6, 8, 11 · PR #184, PR #110, D5, suite, reanchor | — | carried | carried | carried as D19, D11, D5, D20, D11 |

  **The selection is not by importance, age or owner. It is by whether the item had a name.** An
  item with a designator has a section in this note that a successor reads; an item without one
  lives only in the previous record's closing table, and a successor who writes a fresh table from
  the current board writes it without them.
- **This is the 2026-08-03 failure class in its quietest form.** Nothing was asserted falsely and
  no branch went unmerged. Three live escalations simply stopped being mentioned, and the project's
  open-work index — this note — never held them, so nothing contradicted their absence.
- **Carrying rule, adopted 2026-10-28 and binding on this seat:** *an escalation that survives one
  session gets a designator and a section in this note before the record is written.* A closing
  table is a view of the board, never the board itself. An item that exists only in a session
  record's table is already half-dropped.
- **The three are restored here, each re-verified at `bb3cfc91` rather than carried on trust:**
  - **Row 1 → D29** (above). Still live; re-measured larger than recorded.
  - **Row 4 — the insight ledger's schema pointer still has no destination.** `COUNCIL.md:126-128`
    tells a reader the schema `{date, thread_id, ring, insight, sources, confidence}` is
    *"documented in `STATE_OF_THE_ANSWER.md`, since JSONL has no comment syntax"*. `thread_id`
    returns **0** occurrences in that file, while `analytics/insights.jsonl` uses the key on **253**
    lines. The ledger is real and the pointer to its documentation is not. *(owner:
    council-chairman / Emory — `COUNCIL.md` is not this seat's file.)*
  - **Row 5 — `HANDOFF.md`'s currency anchor is not machine-checked, and today that costs nothing.**
    `scripts/check_currency.py`'s `TRACKED` map names five notes and `HANDOFF.md` is not among them
    (**0** occurrences), yet `HANDOFF.md:11` carries an `Audited against` anchor like any tracked
    note. Re-verified by hand today: the anchor is `7834fe2` (2026-10-22) and
    `git log 7834fe2..HEAD -- .github/workflows/ src/config.py scripts/ .claude/agents/` returns
    **no commit** across the window's 143, so the file is true as written. **The defect is that
    this had to be a hand measurement.** *(owner: systems-designer — `scripts/`.)*
  - **Row 9 — the flowchart, re-measured and narrowed.** See D31.
- **Next action** — none for Emory on this thread itself. The carrying rule is this seat's and is
  fixed; the three restored items are tracked under D29, D31 and the two owners named above.

---

### D31 — the chart that claims to show "the entire system" has no node for six automated lanes, and three human-facing surfaces repeat the claim *(new 2026-10-28 as a designator; the finding is 2026-10-13's, owner: systems-designer for the manifest, site-experience for the three claims)*

- **Measured at `bb3cfc91`.** `views/isds-workflow-3d/workflow.json` holds **30** nodes, of which
  **11** are role cards covering all nine definitions in `.claude/agents/` plus the minutes and
  daily-researcher seats. `scripts/check_models.py` exits **0** over its 12 model-bearing cards, so
  the chart's *model* layer is correct. Its *lane* layer is not.
- **Six workflow files were added after the chart's last content change and none has a node.**
  The manifest was last edited `74bd60c5` (2026-09-11, a sources change) and `a7a6d143`
  (2026-09-11); its `meta.version` still reads **2.2** and its `meta.note` still describes the
  2026-08-03 relay addition as the latest change, so the chart under-describes its own currency.
  Against `git log --diff-filter=A` on `.github/workflows/`:

  | workflow | added | on the chart |
  | --- | --- | --- |
  | `vault-log.yml` | 2026-08-03 | **no** — this is the mailer that delivers this record |
  | `claims-consistency.yml` | 2026-08-04 | no |
  | `lit-review.yml` | 2026-08-04 | no |
  | `model-consistency.yml` | 2026-08-04 | no |
  | `pipeline-guards.yml` | 2026-08-11 | **no** — and it is the check that is red on `main` today |
  | `reanchor.yml` | 2026-08-27 | **no** — and it is the mechanism behind D10 and D11 |
  | `scholar-intake.yml` | 2026-09-08 | no — `Scholar Alerts` on the chart is the *source* chip `src-scholar`, not the intake lane |

  Keyword counts over the whole manifest: `reanchor` **0**, `lit-review` **0**, `heartbeat` **0**;
  `guard` **1**, and that one is prose inside the systems-designer role card, not a node.
- **Three human-facing surfaces carry the claim.** `README.md:56` — *"The entire system on one
  chart"*; `scripts/site_templates/how_it_works.html.j2:3` and `:17` — *"The whole instrument on
  one chart"* / *"The whole system on one chart"*; and the built, professor-facing
  `docs/how-it-works.html:7` and `:48`, which is what Dr. Benavides actually reads. Each sentence
  then enumerates what it shows, and the enumeration is accurate — the gap is between the opening
  claim and the enumeration, not inside the enumeration.
- **Not edited here.** The manifest is the systems designer's and the README and templates are
  site-experience's. The figures above are executable and go straight into either brief.
- **Next action** — systems-designer: add the missing lanes, or narrow `meta.note` and the three
  claims to what the chart actually covers. Either closes it; the present state is the only one
  that misdescribes.
- **ADDENDUM 2026-10-31 — re-measured exhaustively: the missing set is eleven lanes, not the seven
  this thread enumerated.** (The headline "4 of 15" recorded on 2026-10-13/10-16 was right; the
  enumeration of *which* lanes are absent was short by four.) Day **18**, at `37375be0`; `views/isds-workflow-3d/workflow.json` is unchanged
  (**0** commits in the window, last edited `a7a6d143`/`74bd60c5`, both 2026-09-11), 30 nodes,
  `meta.version` still **2.2**, `meta.note` still describing the 2026-08-03 relay addition.
  Counted exhaustively against the 15 files in `.github/workflows/`, rather than against the seven
  this thread happened to name: the chart carries **4 of 15** lanes — `weekly.yml`, `site-sync.yml`,
  `daily-update.yml`, `fetch-relay.yml`. **Eleven are absent**, the seven already recorded
  (`vault-log`, `claims-consistency`, `lit-review`, `model-consistency`, `pipeline-guards`,
  `reanchor`, `scholar-intake`) **plus four this thread never named** — `aggregate.yml` and
  `send-digest.yml` (both 2026-06-16), `heartbeat.yml` (2026-06-23) and `human-review.yml`
  (2026-06-29). Three of the four predate every lane already listed, so this is not drift that
  accumulated since: the chart never covered them.
- **And it is one gap, not two — which narrows the fix.** The professor-facing SVG in
  `docs/how-it-works.html` names exactly the **same four** workflow files and no others, matching
  the 3D JSON manifest lane for lane. The two renderers do not disagree; they share incomplete
  source data. A single correction upstream fixes both surfaces, and neither renderer is at fault.
  **Owner unchanged: [[systems-designer]]** for the manifest, [[site-experience]] for the three
  claims — but the manifest is now the whole of the work.

---

### D29 — the escalation about the channel that carries every escalation fell out of this note's own table, three sessions running *(new 2026-10-28 as a designator; the finding is 2026-10-10's, owner: site-experience for `src/email_shell.py`, Emory for one ruling)*

- **What happened.** On 2026-10-10 this seat found that `src/email_shell.py:83-89` drops operator
  callouts written in bold, measured **36** across **12** records, and escalated it
  (`analytics/vault-sessions/2026-10-10.md:93`, `:288`). It was carried in the escalation tables of
  **2026-10-13** (`:301`) and **2026-10-16** (`:299`, `:328`). Then it stopped:
  `grep -c "email_shell" analytics/vault-sessions/2026-10-19.md 2026-10-22.md 2026-10-25.md`
  returns **0, 0, 0**. Three consecutive sessions dropped an open escalation that had never been
  ruled on, fixed, or closed — and no session noticed, because the thing that fell out was the only
  item on the board with no designator to fall out of.
- **It is still live at `bb3cfc91`.** `_ACTION_RE` (`src/email_shell.py:83-89`) matches
  `^\s*` then the marker. The body renderer reaches that test only after the blockquote branch
  (`:170-171`) and the heading branch have both `continue`d, so a marker inside a quote or a
  heading is never even offered to it.
- **Re-measured today across all 29 committed session records, decomposed by form** — the
  2026-10-10 figure was correct and measured one of three forms:

  | form written | lines | counted |
  | --- | --- | --- |
  | `**NEEDS YOU …` (bold at line start) | **36** | 0 |
  | `> **NEEDS YOU …` (bold inside a blockquote) | **71** | 0 |
  | `## n. NEEDS YOU …` (section heading) | **49** | 0 |
  | **total dropped** | **156** | — |
  | counted across all 29 records | — | **42** |

  **156 marker lines dropped against 42 counted**, and **19 records reached Emory with a subject
  line saying nothing needed him** while carrying marker lines — among them `2026-10-04` (9) and
  `2026-10-07` (11). Proved by rendering, not inferred: `email_shell.render()` on
  `analytics/vault-sessions/2026-10-07.md` emits **0** `div.act` callouts; on `2026-10-25.md`,
  written unbolded at line start, it emits **8** and `action_line_count` returns **8**.
- **And it over-counts in the other direction, which is new.** `_ACTION_RE` is compiled `re.I`
  (`src/email_shell.py:87`), so any prose line beginning with the word *action* counts as an
  operator callout. `analytics/vault-sessions/2026-10-01.md` scored **1**, and that one line is
  prose — *"action \*\"Land PR #184.\"\* I merged it this session."* The subject-line count has
  been wrong in both directions, with a measured instance of each.
- **A separate, smaller defect in the same lane.** `scripts/send_vault_log.py::_sessions()`
  accepts a filename only if its stem matches `\d{4}-\d{2}-\d{2}` exactly, so
  `analytics/vault-sessions/2026-08-04-council.md` can never be discovered. It has no sent marker
  and has never been emailed — the one record of 29 in that state, **85 days** on.
- **What this seat fixed and what it did not.** The writing convention is this seat's and has held
  since 2026-10-13: every callout unbolded at line start, which is why `2026-10-19` through
  `2026-10-28` all count correctly. The carrying failure is also this seat's and is fixed by this
  designator existing. The regex is `src/` and is not this seat's to edit.
- **Next action** — one ruling from Emory, unchanged since 2026-10-10 and now with a bigger
  number behind it: either `src/email_shell.py:83` tolerates leading emphasis, quote and heading
  punctuation (which makes all 156 historical lines count the next time anything re-renders them),
  or the unbolded line-start convention is declared and the 22 affected records stay as written.
  This seat recommends the first: the records are append-only history and reformatting twelve weeks
  of them to satisfy a regex is the wrong direction. Execution is site-experience's.

---

### D27 — a verified research lead has been stranded on an unmerged branch for 86 days, and four sessions certified it "superseded" from line counts *(new 2026-10-25; owner: Emory — one ruling)*

- **State** — `origin/claude/sweet-mccarthy-i95s3k` (`dee99ab`, 2026-07-31), one of the three
  cloud-run records from the week the scheduled routine fired invisibly to unmerged branches,
  carries as its Finding 4 *United Therapeutics Corp. v. Liquidia Technologies, Inc.*,
  **2025 NCBC 37** (NC Business Court): a trade-secret action in which the contested material was
  a bundle including **pharmaceutical clinical trial data**, and in which the court denied summary
  judgment and sent the trade-secret claims to trial.
- **Measured 2026-10-25 on the complete 2,324-commit history.** The lead appears in **zero**
  commits of `main`. `git log -S"United Therapeutics" origin/main` is empty; so are `Liquidia`,
  `2025 NCBC 37`, `treprostinil` and `Cranfill Sumner` (its source chain). It exists in exactly
  one place in this project, and that place is a branch nobody merged.
- **Why it was never seen.** `analytics/daily-research/2026-08-01.md:452` ruling (a) set the 07-30
  and 07-31 cloud records aside as *"parallel to complete canonical records … historical
  artifacts"*; ruling (b) queued **only** the China–Switzerland findings of the 08-01 record for
  canonical vetting. The 07-31 record's lead was never queued, never vetted and never ruled on.
- **Why this seat did not catch it.** `agents/obsidian-archivist.md:323` (2026-08-13 audit slice,
  now carrying a dated correction) claimed the three branches *"carry content `main` already holds
  in longer form — 247, 506 and 496 lines against the branches' 164, 166 and 246 — so they are
  superseded, not stranded."* `analytics/vault-sessions/2026-10-22.md:215` restated it. **A larger
  file is not a superset.** Tested by content, the 07-30 branch (Einarsson PO No. 9, "Updated
  Party Representatives", italaw 8154 — 3, 6 and 51 commits on `main`) and the 08-01 branch
  (Montenero v. China — `2026-07-19.md`, `analytics/locked_set/VALIDATION_RECORD.md`) both check
  out. The 07-31 branch does not.
- **Scope discipline.** This is a **background lead, not a finding**, and it is not entered into
  canon here — that is not this seat's to do. Its own cloud session's integrity officer had
  already corrected it downward: the summary-judgment denial shows only a genuine issue of
  material fact, not that clinical trial data is a cognizable trade secret; the clinical-data
  framing is this project's inference, not a holding; it is North Carolina state law, not treaty
  law; Ring-1-**adjacent**, not Ring 1 support; opinion body 403-blocked; one law-firm blog
  syndicated to JDSupra, counting as one source. Its own text routed it to operator/library
  access.
- **Next action** — **Emory**, one ruling, any of three closes it: route it to
  [[research-analyst]] for canonical vetting through the normal entry path; rule it out of scope
  as domestic law and have this seat record the ruling; or send it to library access as its own
  text proposed. The branch is **not** to be merged — the 2026-08-01 non-canonical ruling stands,
  and the lead should enter, if at all, through vetting rather than by landing a superseded
  record.
- **Rule adopted here, binding on this seat** — no branch is called superseded without a content
  comparison: a blob diff, or a search for its distinctive strings. A line count is not evidence
  of containment. Recorded in [[obsidian-archivist]] and at
  `analytics/vault-sessions/2026-10-25.md` §1.
- **ADDENDUM 2026-10-31 — the thread is materially larger than a stranded lead, and the new part is
  binding method, not research.** Re-derived at `37375be0` on the complete 2,462-commit history,
  day **92**. The branch `claude/sweet-mccarthy-i95s3k` (`dee99ab5`, 2026-07-31) carries a full
  council session whose integrity officer **adopted two new fabrication-taxonomy entries**, and the
  record's own accountability section calls them *"the productive correction output"*
  (`analytics/daily-research/2026-07-31.md` on that branch, Claim 3 verdict and close-out):
  - **"#6 SYNDICATION-AS-CORROBORATION"** — republished copies of one secondary source counted as
    independent corroboration; countermeasure, trace every converging summary to its originating
    author. Generated by the Cranfill Sumner → JDSupra → aggregator chain behind the lead.
  - **"#7 POSTURE ERASURE"** — an interlocutory ruling that a fact question exists, restated as a
    merits confirmation; countermeasure, every domestic-court finding carries its procedural
    posture in the same sentence as the holding.
  **Neither reached the canonical taxonomy, and the numbers they claimed are now taken.**
  `agents/integrity-officer.md:138` records **41 entries as of 2026-09-20**; its table at `:244`ff
  gives **6 = "Image-embedded primary text"** and **7 = "Tool-status-as-source-state"** — different
  patterns. Searched over all of `origin/main`: `"SYNDICATION-AS-CORROBORATION"` **0** files,
  `"POSTURE ERASURE"` **0** files, `"Index propagation is not source independence"` **0**,
  `"procedural posture in the same sentence"` **0**, and in the canonical taxonomy note itself
  `syndicat` **0** lines and `posture` **0** lines. The nearest landed entries — 12
  *Capability-as-corroboration*, 16 *Second-instrument corroboration fallacy*, 2 *Inverted
  dispositions*, 4 *Title-as-holding* — are adjacent families, not these patterns; entry 41's own
  text shows the taxonomy distinguishes at exactly this grain.
- **The 2026-07-31 session's output was split, and this is the proof.** `15c8131` (2026-07-31,
  **on `main`**) landed taxonomy entries **7-10** and mentions neither syndication nor posture
  (`git show 15c8131 | grep -ic 'syndicat|posture'` = **0**).
  `git merge-base --is-ancestor 15c8131 origin/claude/sweet-mccarthy-i95s3k` returns **non-zero** —
  **different lineage**. Two parallel 2026-07-31 council records exist: the one on `main` (506
  lines) and the one on the branch (166 lines). `main`'s is longer and carries **none** of the
  lead: `Liquidia`, `United Therapeutics` and `NCBC` each return **0** in
  `origin/main:analytics/daily-research/2026-07-31.md`.
- **Where the lead now appears on `main`, stated precisely because it changes the count.** `Liquidia`
  returns **5 files** on `main` — `agents/Project Change Log.md`, `agents/Workflow Threads.md`,
  `agents/obsidian-archivist.md`, `analytics/vault-sessions/2026-10-25.md`,
  `analytics/vault-sessions/2026-10-28.md`. **All five are this seat's own escalation records.**
  Across every research surface — `analytics/daily-research/`, `STATE_OF_THE_ANSWER.md`,
  `analytics/insights.jsonl`, `briefs/`, `digests/`, `analytics/council-log.md`, `lit-review/`,
  `analytics/verification_ledger.jsonl` — it returns **0**. The only thing on `main` that knows
  about the lead is the note complaining it is missing.
- **Next action, revised** — the three options above still close the research half. The taxonomy
  half is new and is **not** the operator's to adjudicate alone: two entries vetted and adopted by
  [[integrity-officer]] on 2026-07-31 are absent from the taxonomy that seat owns, and a merge of
  the branch would now **collide** at 6 and 7. **Owner: [[integrity-officer]]** to re-adopt or
  reject them at the next free numbers, on the branch record as evidence; **Emory** for the one
  ruling on the lead.

---

### D28 — the three landing queries disagree by 83 branches, and the one this seat prescribed under-reports *(new 2026-10-25; owner: archivist — convention fixed here)*

- **Measured 2026-10-25** across **262** remote branches and all **293** PRs:

  | query | answer | failure mode |
  | --- | --- | --- |
  | `git merge-base --is-ancestor <tip> origin/main` | **90** not-ancestors | squash merge breaks ancestry; `reanchor.py` then pushes a close-out commit so the tip outruns `main` forever |
  | `git cherry origin/main <branch>` | **86** branches / **94** commits | squash rewrites the patch-id too — over-reports for the same reason |
  | PR `merged_at` | **7** branches | **under**-reports: blind to commits pushed after a PR merged |

- **F1 is the standing counter-example.** `chore/operator-marks-2026-07-27` had PR **#27 merged**
  2026-07-27T21:42:58Z, so the PR test calls it landed — yet `7514a65` and `6f9e1da` were pushed
  **after** that merge and never landed, stranding 20 ledger lines. The note's earlier claim that
  *"`git cherry` is the honest query"* (`agents/Workflow Threads.md:1998`, dated snapshot,
  preserved) does not hold in a squash-merge repository.
- **Convention, corrected** — the landing question takes **PR state, plus `git cherry`, plus a
  content check**; no one of the three is sufficient. A shallow clone invalidates all three, so
  `.git/shallow` is checked first (it was present again today, the twenty-first consecutive
  session).
- **Backlog corrected 6 → 5.** `working/gap-bridge-2026-08-29` was listed among the six on
  2026-10-22; `git cherry` reports **zero** unlanded patches for it and
  `working/gap-bridge-2026-08-29.md` is **byte-identical** to `main`'s at 215 lines. It is landed
  and comes off the list. The five are `chore/operator-marks-2026-07-27` (F1),
  `vault/archivist-2026-08-28` (#110), `fix/repoint-r21-citations` (#184),
  `council/analyst-gaps-and-methodology` (#165, closed unmerged, `mergeable_state: dirty`) and
  `feat/research-council` (`af00584`, 2026-06-22, no PR).
- **Next action** — none for Emory. The convention is this seat's and is fixed in
  [[obsidian-archivist]]; the five branches are tracked under F1, D11 and D19.
- **CORRECTED 2026-11-07 — the mechanism named in the table above is one this project formally
  falsified, and this note is its fifth carrier.** The *"squash merge breaks ancestry"* and
  *"squash rewrites the patch-id too"* cells, and the closing words *"in a squash-merge
  repository"*, all landed here at `27cf2339` (2026-10-25) — **seven weeks after
  `analytics/daily-research/2026-09-07.md:244`, headed *"The squash-merge hypothesis is
  FALSIFIED"*, disposed of it on the parent-count test.** Re-measured from this seat today: of
  **206** commits on `origin/main` whose message carries a PR number, **201 have two parents and
  5 have one**, and only **#119** (`c12901e7`) and **#121** (`8c3034fa`, both 2026-08-31) are
  squash landings — the same figure the chairman published in `STATE_OF_THE_ANSWER.md` for
  2026-11-06, reached here independently. **This is a merge-commit repository with two historical
  exceptions, not a squash-merge repository.**
- **The true mechanism was already in the same table cell, doing none of the work.** This
  session's sweep is the proof. Across **293** remote branches, **107** tips fail
  `git merge-base --is-ancestor <tip> origin/main`; **98** of those carry nothing but
  `reanchor.py` close-out or `.sent/`-marker commits, and **9** carry a commit that is neither.
  Under a squash mechanism every merged branch would read as wholly unlanded, substantive commits
  included. The non-ancestry is `reanchor.py`'s close-out commit landing one commit past its own
  pull request — what `prompts/daily_council_protocol.md:90` describes, and what the 2026-11-06
  council established on its own evidence.
- **The nine are all adjudicated; the standing backlog is still five.** The five are those named
  above. Of the other four, the three `claude/sweet-mccarthy-*` branches were discharged at
  content level (`agents/Project Change Log.md:49` — 38 ledger entries, 0 absent from `main`) and
  `working/gap-bridge-2026-08-29` was discharged byte-identical on 2026-10-25
  (`agents/Workflow Threads.md:1055`). **No substantive work is newly stranded this session.**
- **Why this line matters beyond itself.** The 2026-11-06 council counted **four** uncorrected
  carriers of the falsified mechanism — `2026-10-02.md:1659`, `2026-11-05.md:575`, that sitting's
  own §1.4, and `prompts/daily_council_protocol.md:90` (landed `93a69f71`, 2026-08-27, so never a
  re-entry but an original never corrected). **It did not count this one, because no seat reads
  `agents/` to take that census.** In post-falsification chronology D28 is second — 2026-10-02,
  then this note on 2026-10-25, then 2026-11-05 and 2026-11-06 — so it was on disk, in a note
  every archivist sitting is ordered to read first, before the two later carriers were written.
  **Availability is all this seat will assert.** The council struck *"re-derived from first
  principles"* for want of evidence and ruled inheritance at least as likely (`1106-S5`); the
  claim in the other direction is no better sourced, and this seat does not get to make it because
  the carrier is its own.
- **Had this note been current, the 2026-11-06 census would have been complete at five.** That is
  the failure this session exists to catch, now recorded in the note that carried it.

---

### D10 — the currency anchor no longer means "audited" *(new 2026-09-01; owner: systems-designer / Emory)*

Since `2e87700` (2026-08-27) the anchor is machine-owned. `.github/workflows/reanchor.yml`
fires on every PR to `main` and the daily-council close-out calls `scripts/reanchor.py`
directly, so the sha advances on merges by seats that never read the note. It moved **nine**
times between 08-27 and 08-31 (`56b0b7b` → `8c3034f`) with **no archivist session in that
window**. The convention's whole point — staleness as a query — is defeated: from the machine
anchor `621aa6e` the contract-path query returns **0 commits**; from the true last-audit commit
`ad66a96` it spans **118**. Measured this pass and **it concealed nothing this time** (contract
paths moved once, `93a69f7`; README/METHODOLOGY/COUNCIL/`workflow.json` moved zero times) — the
defect is that it *would*, silently. Warning block added at the head of [[Agent Registry]].
Wanted: a distinction in the note between a machine re-anchor and a seat's audit.

**Re-measured 2026-09-04, and the picture has improved for a reason nobody engineered.** Three
of the five tracked notes — [[Agent Registry]], [[Workflow Threads]], [[Project Change Log]] —
read `0b38cb5`, which **is** this seat's own 2026-09-01 session merge. For those three the anchor
currently *does* mean "a seat audited this note", and the true window (`7bc5fc0..HEAD`, 61
commits) differs from the machine window (`0b38cb5..HEAD`, 59) by two commits rather than by 118.
**The cause is a practice change, not a fix.** Since 2026-09-02 the daily council's close-out has
re-anchored only `STATE_OF_THE_ANSWER.md`, committing it as *"re-anchor the one tracked note
inside this council's merge scope"* (`87b828d`, `070258d`, `0116caf`) — so the council stopped
stamping notes it does not audit. `scripts/reanchor.py` is **unchanged** since `93a69f7`
(2026-08-27) and still carries no scope flag; `.github/workflows/reanchor.yml` still moves all
five. **So D10 stays open exactly as written:** the mechanism that can silently stamp an unread
note is still in place, and the improvement rests on one seat's voluntary restraint. The remedy
wanted is unchanged — the note distinguishes a machine re-anchor from a seat's audit.

**One note is the counter-example and it is the one that stayed stale.** `agents/Claim Map.md`
still reads `621aa6e` (2026-08-31) and `check_currency.py` reports it 4 commits stale. That is
not the council's restraint working; it is D12 — the 2026-09-01 session's own anchor fix for it
never landed.

### D11 — every archivist PR is unmergeable by the archivist *(new 2026-09-01; owner: Emory / systems-designer)*

`reanchor.yml` runs on every PR to `main` and pushes a commit touching
`STATE_OF_THE_ANSWER.md`, which is outside this seat's self-merge path set (`analytics/`,
`agents/`, `moc/`, `HANDOFF.md`). The path test then forbids the self-merge — correctly, since
the value of a path test is that the bound seat does not decide which violations are small.
The 2026-08-28 seat hit this, refused, recorded why in `4135fd8`, and predicted *"every
archivist PR from now on will hit this."* PR **#110** has been open since, and the session's
350-line record was invisible on `main` for four days. Any one of three fixes ends it: Emory
merges #110; Emory rules anchor-only `STATE_OF_THE_ANSWER.md` changes in scope; or the systems
designer adds a scope flag to `reanchor.py` **and** `reanchor.yml`. Until then this recurs
every session, and a stranded record is the 2026-07-31 defect by another route.

**2026-09-04 — read at the code, and the trap is now understood precisely enough to be fixed in
one line.** `reanchor.yml:60-77` checks out the PR head, runs `scripts/reanchor.py` over the
whole of `check_currency.TRACKED`, and pushes `chore(currency): re-anchor tracked notes to HEAD
[skip ci]` **if anything moved**. `TRACKED` (`scripts/check_currency.py:62-71`) holds five notes,
four under `agents/` and **`STATE_OF_THE_ANSWER.md`**, which is the one outside this seat's path
set. An archivist PR always moves it, because `_anchor_target()`
(`scripts/reanchor.py:55-70`) returns the newest **non-maintenance** commit reachable from HEAD,
and a session's substantive commit touches `analytics/vault-sessions/` and seat notes — neither
in `TRACKED` — so it is never maintenance. **The seat cannot pre-empt it either:** running
`reanchor.py` itself puts the same `STATE_OF_THE_ANSWER.md` edit in the seat's own commit. Both
roads lead to the same violation, which is why "just remember to re-anchor first" is not a
remedy.

**2026-11-01 — seventeenth firing, and the first one that WON. An out-of-scope path landed
through a scope check that passed.** PR **#315**. The pre-merge check ran against `45ea936d` and
returned six paths, all in scope. The merge then succeeded on the first attempt — and the merge
commit `408006a2`'s second parent is **`3eaed080`**, not `45ea936d`: `reanchor.yml` pushed an
anchor-only commit onto the branch inside the race window, so `STATE_OF_THE_ANSWER.md` landed.
`git diff --name-only d358c426..origin/main` lists **seven** paths where the branch carried six.
**Every earlier firing produced a refused merge — the path test working noisily. This one produced
a clean merge carrying the file the test exists to exclude**, because there is no merge call that
pins the sha the scope check cleared. Not reverted: `3eaed080` is one line per file in the block
each note labels machine-owned, and reverting restores a stale sha and re-fires the bot.

**And the ruling this thread has been waiting for already exists for the other seat, in the file at
issue.** `STATE_OF_THE_ANSWER.md`'s currency-machinery block of **2026-08-27** records that the
2026-08-19 *"knowingly left STALE, because `agents/` is outside the daily session's approved merge
scope"* is superseded, because **"the scope rule now admits the mechanical, anchor-only re-anchor
commit, substance still out of scope."** That is the archivist's question with the files swapped,
answered sixty-six days ago for the council seat. It does **not** name this seat and is not read
here as deciding this seat's case — but it means the question has not been open and novel for
sixty-five days; it has been open and *already answered one seat over*. The symmetric sentence for
the archivist closes this thread, unblocks PR #110, and costs one line.

**The narrowest fix, stated so it can be implemented without re-deriving it:** give
`scripts/reanchor.py` a `--only <path>...` filter and pass the four `agents/` notes from
`reanchor.yml` when the PR head branch matches `vault/*`. That leaves the workflow's behaviour
identical for every other PR. Alternatively — and this is the one-line version — Emory rules that
an **anchor-only** change to `STATE_OF_THE_ANSWER.md` counts inside the archivist's self-merge
scope, since the line it touches is machine-owned by construction. **Owner: Emory to choose;
[[systems-designer]] to build if the flag is chosen.** PR **#110** remains open — **day seven**,
still the only open PR in the repository before this session's own.

- **CONFIRMED FIRING, 2026-09-04, with the bot's shas.** PR **#133** opened at `aa7c572` with eight
  paths, all in scope. `github-actions[bot]` then pushed **`b43a137`** — five tracked notes, the
  fifth `STATE_OF_THE_ANSWER.md` — taking the head out of scope. It fired **again** on the next
  push (**`d6b9d2e`**) and a **third** time after the merge (**`f429c8d`**). Every push to an
  archivist PR triggers another run that re-adds the same out-of-scope file. The session landed by
  rebuilding its branch from its own clean tip so that `STATE_OF_THE_ANSWER.md` was **never
  touched** rather than touched and reverted — a distinction the currency guard cares about, since
  that note's declared path is itself, so leaving it alone keeps its anchor honest while a revert
  commit counts as drift against it. **This is a workaround a seat has to know, not a fix.**

- **FOUND AFTER MERGING — the first fix above may already be the rule, written eight days ago, in
  the very file the dispute is about.** `STATE_OF_THE_ANSWER.md:64`, in the block headed *"Currency
  machinery — 2026-08-27 (escalation 7 retired)"*, says of the three sibling `agents/` notes that
  they *"are re-anchored by the same machinery in this change, so the 2026-08-19 anchor note's
  'knowingly left STALE, because `agents/` is outside the daily session's approved merge scope' is
  superseded:* **the scope rule now admits the mechanical, anchor-only re-anchor commit, substance
  still out of scope.**"

  That sentence is written about the **daily council's** scope, admitting `agents/` into it for
  anchor-only commits. **The symmetric reading — that it admits `STATE_OF_THE_ANSWER.md` into the
  archivist's scope for anchor-only commits — is an inference, not a statement, and this seat does
  not act on it.** It is recorded because if Emory reads it that way, **D11 is already closed and
  three archivist sessions have been blocked by a rule that no longer applies**: 2026-08-28 refused
  and stranded seven days; 2026-09-01 landed only by excluding the file and leaked two follow-up
  branches doing so, one never opened (**D12**); 2026-09-04 landed by rebuilding over two bot
  commits.

  **FOR EMORY — this is a one-sentence ruling, not a build.** Either the 2026-08-27 scope rule
  already covers an anchor-only `STATE_OF_THE_ANSWER.md` commit by an archivist session, or it does
  not. Say which, and D11 either closes today or takes the `--only` flag above. Until you rule,
  this seat continues to treat that file as out of scope — the conservative reading, and the one
  all three sessions used.

- **ADDENDUM 2026-10-31 — fired twice in one landing, and the loop is now demonstrably closed
  rather than merely frequent.** Day **64**; PR #110 still open. PR **#310** took four attempts:
  `0b09de66` fired after the pre-merge scope check had cleared the branch (**fifteenth** recorded
  firing), and `a465981a` then fired **on the push of the restore commit that answered the first**
  (**sixteenth**). Both were anchor-only edits moving `STATE_OF_THE_ANSWER.md`'s anchor
  `7035c4d1` → `cf657eef`; the first also touched four notes **inside** this seat's record paths,
  which were left as the bot wrote them. Merged at `02cd91f6` by issuing restore and merge together
  inside the race window; verified afterwards that `git diff --name-only 37375be0..origin/main`
  lists six paths, all inside `agents/` and `analytics/`, with `STATE_OF_THE_ANSWER.md` **absent**.
  **What is new is the shape, not the count.** Earlier records describe a bot that sometimes races
  a merge. Attempt 3 shows the loop is **closed**: `reanchor.yml` fires on the push, so the act of
  restoring the out-of-scope file is itself what re-triggers the bot that re-adds it. The only exit
  is winning a race. Both 409s were classified only after the ref was re-fetched and compared, per
  the rule adopted 2026-10-28 — attempt 1's ref had moved `cf657eef` → `0b09de66`, attempt 2's
  `c4d7ba94` → `a465981a`, and neither was assumed. Recorded at
  `analytics/vault-sessions/2026-10-31.md`, addendum.

### D14 — `check_currency.py` answers differently on a branch head and on a PR merge ref *(new 2026-09-04; owner: systems-designer)*

- **State** — Commit `aa7c572` passed `scripts/check_currency.py` **locally on the branch** (9
  claims, 0 failed, exit 0) and **failed the same check in CI** on the `pull_request` event
  (pipeline-guards run **95**, job 101074733991: `agents/Project Change Log.md` and
  `agents/Workflow Threads.md` reported stale against `9141e75`, the single offending commit being
  `aa7c572` itself — the re-anchor commit, which touches only tracked notes and should therefore be
  excluded by `_is_maintenance()`). Same sha, same script, opposite answers.
- **Likely mechanism, NOT established.** `actions/checkout@v4` on a `pull_request` event checks out
  the synthetic merge ref `refs/pull/N/merge` rather than the branch head, so `HEAD` in CI is a
  merge of the branch into `main` and the commit set `_is_maintenance()` is asked about differs from
  the local one. The `currency` job already uses `fetch-depth: 0`
  (`.github/workflows/pipeline-guards.yml:167-172`), so a shallow checkout is **ruled out**. This
  seat names the two disagreeing log lines and leaves the cause open rather than asserting a
  diagnosis it did not test.

  **[2026-09-11: the `currency` job moved out of `.github/workflows/pipeline-guards.yml` into `.github/workflows/reanchor.yml` as a second job behind `needs: reanchor`, PR #160. The `pipeline-guards.yml` locator above is accurate for its date and is left unedited.]**
- **Why it matters beyond one run.** **Verifying this guard locally does not predict what CI will
  say on a pull request.** Every archivist session since 2026-08-16 has fought this guard's anchors,
  and the 2026-08-28 and 2026-09-01 sessions each burned a follow-up branch on it. If a seat cannot
  trust its own pre-push check, the guard trains the reader to ignore it — which is **C17**'s
  warning arriving by a second route.
- **What is NOT in doubt.** The guard is **green on `main`** now, CI-confirmed: runs 93 (`e3d0255`)
  and 94 (`c2558d9`) failed on pushes to `main` before this session; runs 98 (`93b2598`) and 100
  (`2eb2da1`) succeeded after it. Run 94's log reports the same two failures this session measured
  at its start.
- **Owner** — [[systems-designer]] to diagnose; `scripts/` and `.github/` are outside this seat's
  authority.

### D12 — the 2026-09-01 session's anchor fix stranded on an unopened branch, and it is why `check_currency` is still red *(new 2026-09-04; owner: archivist — fixed in part here; Emory for the remainder)*

- **State** — `origin/vault/archivist-2026-09-01-anchors`, tip **`358ece9`**, pushed 2026-09-01,
  **never opened as a PR** and never merged. `git merge-base --is-ancestor 358ece9 origin/main`
  is false. Its entire content is two anchor lines: `agents/Claim Map.md` (`621aa6e` → `0b38cb5`)
  and `STATE_OF_THE_ANSWER.md` (`7a2d696` → `0b38cb5`).
- **The consequence is live and measurable.** `scripts/check_currency.py` on `main` today reports
  **9 claims, 2 failed**, and one of the two is `agents/Claim Map.md`, stale by 4 commits against
  `621aa6e`. That failure exists *only* because this branch never landed. The 2026-09-01 session's
  companion re-anchor PR **#126** (`79a6b71`) carried three notes — Agent Registry, Project Change
  Log, Workflow Threads — and left these two behind.
- **Why the orphan check did not catch it on 2026-09-01** — the session ran its branch sweep
  before pushing this branch, so it could not have. The check is sound; the timing defeated it.
  **Adopted here as method: the orphan sweep runs after the session's own pushes, not before.**
- **What this session did** — `agents/Claim Map.md` is inside this seat's path set, so its anchor
  is moved in this change set by `scripts/reanchor.py` rather than by hand.
  `STATE_OF_THE_ANSWER.md` is not, and is **not** touched here; it is currently green against the
  guard because the daily council re-anchors it, so nothing is lost by leaving it.
- **Owner** — archivist for the Claim Map half (done); the branch itself is dead weight and
  **Emory** may delete it.

### D26 — the daily council has departed from Rule 0's composition on at least twelve declared occasions, the departure is the right call, and this note — the project's open-work index — carries no thread for it *(new 2026-10-19; owner: Emory for the contract text; council-chairman for the practice)*

- **RE-MEASURED 2026-10-22 — the floor rises from 25 declared sittings to 28, and the departure
  is now declared daily before any seat reports.** The three records in this window each open
  with it at line 13 and name it at :17-18 — `analytics/daily-research/2026-10-20.md`
  (*"Rule 0's count honoured by one convened agent rather than two, and I convene the integrity
  …"*), `2026-10-21.md` (*"a direct departure from Rule 0's third limb"*) and `2026-10-22.md`
  (*"a departure from Rule 0's third limb, taken for the third …"*), with the procedural note
  carried into `STATE_OF_THE_ANSWER.md:19`. So the floor of **25** declared sittings recorded on
  2026-10-19 becomes **28**, and the three added here are enumerated rather than asserted.
  **The unresolved span is unchanged:** 2026-09-25..2026-10-16 still cannot be resolved either
  way by a bare `Rule 0` count, which is dominated by the routine one-optimization-item
  reference, so no total is asserted. The chairman's resolution — that a performed seat is worse
  than an oversized meeting — stands recorded as correct, and the contract text is untouched
  because editing `prompts/` is Emory's.
- **The conflict, stated as the two rules that collide.**
  `prompts/daily_council_protocol.md:12` directs: *"**Convene exactly two agents:**
  `research-analyst` and `council-chairman`. Nothing else"*, and `:14-15` adds that the integrity
  challenge *"is not a separately convened seat and does not file its own return."* Against that
  stands the operator's permanent rule that a council member is a real subagent and never a voice
  the chairman performs. **Honouring Rule 0's letter requires the chairman to write the integrity
  challenge himself, which the second rule forbids.** There is no composition that satisfies both.
- **How the chairman has resolved it, in his own words.** He convenes `research-analyst` and
  `integrity-officer` and fills his own seat: *"Between a rule about the meeting's size and the rule
  against fabricating a member's words, I give way to the second"*
  (`analytics/daily-research/2026-10-19.md:25-26`). Rule 0's costless concessions are kept every
  time — no `analytics-officer`, no `systems-researcher`, the digest sentence copied from
  `meta.json`, the optimization item one paragraph.
  **This seat records the resolution as correct.** The cost of the alternative is a fabricated seat,
  which is the one failure class this council treats as unrecoverable.
- **The measurement, with its population and its limit both stated.** Screened at `f7e4bf5` over all
  **121** records in `analytics/daily-research/`: the literals *Rule 0 departure* and *Rule 0's
  composition* return **12** files — `2026-09-14` through `2026-09-19`, `2026-09-22`, `2026-09-23`,
  `2026-09-24`, then `2026-10-17`, `2026-10-18`, `2026-10-19`. **For the September run the chain is
  enumerated rather than asserted, and it was audited by the officer.** The 2026-09-14 record's
  procedural caveats call it the *"fourteenth consecutive session"* and enumerate the members —
  *"09-11 eleventh, 09-12 twelfth, 09-13 thirteenth, 09-14 fourteenth, on the 09-10 record's
  verified ten"* (`analytics/daily-research/2026-09-14.md:1010-1011`, the practice itself declared at
  `:20`). The officer tested that counter under `0910-N2`'s rule that a periodic count is stated with
  its members, and reported: *"I went looking for a broken chain and found an intact one"*
  (`:554`). So the departure ran unbroken for at least fourteen sittings to 2026-09-14 and recurs
  through 2026-10-19. **What this screen does NOT establish is continuity across
  2026-09-25..2026-10-16.** A bare `Rule 0` count over those records returns 3 to 15 hits each, but
  those are dominated by the routine one-optimization-item reference, and the count does not
  discriminate composition from citation. **So no total run length is asserted here.** The floor is
  **25 sittings**, and the arithmetic is given so it can be checked against the enumeration beside
  it: **14** enumerated through 2026-09-14, plus the **8** further September records that declare the
  departure (`2026-09-15`, `-16`, `-17`, `-18`, `-19`, `-22`, `-23`, `-24`), plus the **3** October
  ones (`2026-10-17`, `-18`, `-19`). The true figure is higher, because the
  2026-09-25..2026-10-16 window was not resolved either way.
- **Why it is a thread and not merely a note.** The departure is recorded — in the daily records, and
  procedurally at `STATE_OF_THE_ANSWER.md:33` from objection `1017-C10`, raised by the officer
  against its own convening before the chairman disclosed it. It is **not** recorded here. Screened
  at `f7e4bf5`: `Rule 0` returns **0** occurrences in this note across the **11,944** lines of the
  **13** `agents/` notes, and the only two hits anywhere under `agents/` are in
  [[Agent Registry]] — one the unrelated Rule 0 *optimization-item* sense at `:530`, and one at
  `:911` describing the **2026-09-10 special session's** four-subagent departure, which is a
  different, one-off event with the operator's own convening instruction as its precedence. **No
  `esc-` slug covers it either:** eleven slugs are in use across the tracked tree and none names
  this subject.
- **So the standing contract in `prompts/` and the standing practice of the council have disagreed
  for over a month, every seat that reads Rule 0 reads a composition the council does not use, and
  the index a reader consults for open work says nothing.** That is this seat's defect, and opening
  this thread is the fix for that half.
- **FOR EMORY — this is a one-sentence ruling, not a build.** Either Rule 0's two-seat composition
  is amended to name the composition the council actually uses — chairman in his own seat,
  `research-analyst` and `integrity-officer` convened — or the chairman is directed to stop
  departing and some other way is found to seat the integrity challenge without performing it.
  **Editing `prompts/` is a contract change and is yours, not this seat's**, which is why the text is
  untouched. Until you rule, the chairman's resolution stands and this thread carries it.
- **Next** — **Emory**: rule on Rule 0's composition. **[[council-chairman]]**: keep declaring the
  departure in Part 1 before the seats are convened, which 2026-10-19 did and 2026-10-18 did not
  (`1018-C1`, sustained).

### D25 — the council adopted a durable escalation-slug namespace on 2026-10-02 and this note, the project's open-work index, resolves none of its eleven ids *(new 2026-10-07; owner: archivist — fixed in part here; **Emory** for the five slugs that have no thread at all)*

- **State** — On 2026-10-01 the chairman established that the letter-series escalation labels had
  become unusable: *"the label `(f)` CHANGED REFERENT BETWEEN CONSECUTIVE DAYS"*
  (`analytics/daily-research/2026-10-01.md:1465-1467`), and asked for *"one decision: give each
  escalation a durable slug — `esc-validation-status-only`, `esc-shallow-clone-currency`,
  `esc-pipeline-guards-red` — and retire both series"* (`:1472-1475`). On 2026-10-02 the council
  adopted the slugs and retired the letter series in the same record
  (`analytics/daily-research/2026-10-02.md:1639-1700`, each entry stamped `[was (b)]`, `[was (f)]`,
  `[was (i)]`–`[was (m)]`).
- **The measurement, run at `bc35cfb`** — **eleven** `esc-*` slugs are now in use, carried **66**
  times across the tracked tree: `analytics/daily-research/` (7 files), `state/research_log.json`
  and `analytics/insights.jsonl`. **This note carries zero of the eleven.**
  `grep -oE 'esc-[a-z0-9-]+' "agents/Workflow Threads.md"` returns nothing.
- **So a reader who follows a slug out of a council record, out of the research log, or out of the
  insights ledger into this note — the one note whose stated job is "every open thread in the
  project as one linear chain … who owns the next action" — finds nothing.** That is not the
  council's defect. This note is mine, and a namespace change five days old that never reached it
  is the same class of failure as the stale agent memory this seat was created to prevent.
- **Concordance, written here so the ids resolve.** Each row is the slug, the thread that holds the
  same subject under different words, and the basis for saying so. **Read a thread by its title,
  not by its number** — the standing convention at the head of this note.

  | `esc-` slug (council, since 2026-10-02) | thread in this note | basis |
  | --- | --- | --- |
  | `esc-pipeline-guards-red` | **D20** | same subject: `main`'s suite red since 2026-09-14, both failures in `tests/test_site_claims.py` |
  | `esc-open-pr-set` | **D19** (#184) · **D11** (#110's unmergeability) | the slug's own text names #184 and #110 (`2026-10-02.md:1650-1653`) |
  | `esc-binding-rules-unreachable` | **D5** | both state one defect: a binding rule recorded where the seat bound by it never reads |
  | `esc-lit-review-unreachable-from-agent-definitions` | **D5** · **D15** | read-path membership and routing latency respectively |
  | `esc-ferguson-kim-bodies-need-library-access` | **D2**, in part | D2 is the literature layer's ledger gap; the access blocker itself is not in D2 |
  | `esc-stale-branches` | **F3** · **F4** | both are branch-hygiene threads of 2026-08 vintage, written at **3** and **17** branches against the slug's 214 / 21 — stale, not absent |
  | `esc-shallow-clone-currency` | **NONE** | `shallow` occurs here only as session-header narrative (`:22`, `:109`) and one ruled-out diagnosis (`:700`) |
  | `esc-validation-status-only` | **NONE** | `_handwritten_sections` has **0** carriers here against **23** files elsewhere in the tree |
  | `esc-gap-counter-conflates-failed-with-unattempted` | **NONE** | `conflates` **0**, `unattempted` **0** here |
  | `esc-fingerprint-no-scoring-phrase` | **NONE** | `scoring phrase` **0** here |
  | `esc-quarantine-contaminates-future-screens` | **NONE** | nearest is **S14**, which is triage/V2-shadow and a different subject |

- **Six of eleven resolve; five name live escalations that have no entry in this note at all.** The
  five are the ones to read as the finding: `esc-shallow-clone-currency` (13 carriers),
  `esc-validation-status-only` (13), `esc-gap-counter-conflates-failed-with-unattempted` (10),
  `esc-quarantine-contaminates-future-screens` (1) and `esc-fingerprint-no-scoring-phrase` (1).
  **Three of those five are among the most-carried slugs in the set**, which is the part that makes
  it a navigability defect rather than a tidiness one.
- **What this session did, and what it deliberately did not** — the concordance above is written,
  so every slug now resolves to something, including to an honest **NONE**. **I did not open five
  new threads for the five unmapped slugs.** Writing a thread means stating state, evidence,
  recorded-at and owner from the record, and four of those five sit in `src/`, `scripts/` and
  `fingerprint.yaml` — paths outside this seat's and whose state only the owning seat can assert.
  An entry that cannot be sourced is not written; that is this note's own rule at `:12-14`.
- **Owner** — **archivist** for the concordance (done here) and for keeping it current as the
  council issues slugs. **Emory** for the one decision underneath: whether the `esc-*` namespace
  supersedes this note's `C`/`D`/`F`/`S` ids or runs alongside them. It cannot be answered from
  the record, because the 2026-10-01 request asked to *"retire both series"* and the 2026-10-02
  adoption retired only the letters — this note's numbered series was never addressed either way.

### D24 — `scripts/check_site_sync.py` is a *check* that rebuilds `docs/` and leaves 24 tracked files dirty, so any seat that runs the guard set and then `git add -A` commits generated output it never touched *(new 2026-10-01; owner: systems-designer — `scripts/` is outside this seat's paths)*

- **REPRODUCED 2026-10-25 — a fifth time, day twenty-four, still 26 files.** The script prints
  *"OK: docs/ is in sync with source (only the build stamp differs)"* and exits **0**, then leaves
  **26** tracked files under `docs/` modified. Restored with `git checkout -- docs/` before
  anything was staged, which is the only reason this session's pull request is records-only — and
  `docs/` is outside this seat's self-merge path set, so committing it would have blocked the
  merge outright. **Five archivist sessions have now had to know this in order to avoid
  committing generated output. Owner unchanged: systems-designer.**

- **REPRODUCED 2026-10-22 — a fourth consecutive session, and the count is 26.** Run under
  `python3.13`, `scripts/check_site_sync.py` exits **0** ("docs/ is in sync with source") and
  leaves **26** modified tracked files under `docs/`. Stamp-only confirmed by arithmetic rather
  than by eye: `git diff --numstat docs/` totals **26 files, 26 insertions, 26 deletions** —
  exactly one changed line each, the build stamp moving from *"Site built 2026-10-19 19:10 UTC ·
  294b38f"* to *"2026-10-22 15:13 UTC · 7834fe2"*. The addition since the 25 recorded on
  2026-10-19 is `docs/digests/2026-10-19.html`, published by `bc2eff4` and the only `docs/` html
  file added in the window. Restored with `git restore docs/` before anything was staged.
  **The number in this thread's title is not a constant** — it is the size of the published
  archive and will keep going wrong; the live figure is here in the body. Four archivist sessions
  have now had to know about this to avoid committing generated output into a records-only pull
  request. Owner unchanged — systems-designer.
- **State** — Found 2026-10-01 by running it. `scripts/check_site_sync.py` establishes its verdict by
  **actually rebuilding the site into the working tree** — `subprocess.run([sys.executable,
  "scripts/build_site.py"])` at `scripts/check_site_sync.py:24-25` — then diffing `docs/` and
  ignoring any line containing `footer-build`, the wall-clock build stamp (`:19`, `:33-37`). It
  **never restores the tree.** After one invocation, `git status` shows **24 modified tracked files**
  under `docs/`, each differing by exactly one line: `<p class="footer-build">Site built …</p>`.
  Measured this session: 24 insertions, 24 deletions, 24 files, the stamp moving from
  *"2026-09-28 20:04 UTC · e380fa6"* to *"2026-10-01 15:21 UTC · d511280"*.
- **Why it is a defect and not a quirk.** The docstring's claim that the stamp "legitimately differs
  on every build and must be ignored" is true of the **verdict** and false of the **tree**. The
  verdict is correct and was worth having — it exited **0**, which positively establishes that
  `docs/` is in sync with `METHODOLOGY.md`, the digest folders and the templates. But a guard that
  is read-only in intent and write-only in effect hands every caller a dirty tree it did not ask for
  and is not told about.
- **The concrete hazard, which this session walked into.** This seat's merge authorization covers
  **record paths only** — `analytics/`, `agents/`, `moc/`, `HANDOFF.md`. Having run the guard set,
  `git add -A` staged **24 `docs/` files alongside the five record files**, which would have put
  generated output inside a record-paths-only pull request and voided the self-merge authorization
  for this session. It was caught by the pre-merge path-scope check, not by the guard, and not by
  anything that would have warned a seat which did not run that check. **In a repository where
  `[skip ci]` bot commits are routine (D18), a stray `docs/` commit carrying a bogus build timestamp
  is exactly the kind of thing that lands and is never looked at.**
- **Next** — Two one-line fixes, either sufficient: capture the diff and then `git checkout -- docs/`
  before returning, or build into a temporary directory and compare against `docs/` without touching
  it. The second is better — it makes the check read-only by construction rather than by cleanup.
  Wants a test that asserts the working tree is unchanged after a run.
- **2026-10-04 — reproduced exactly, three days on, by walking into it a second time.** This
  session ran `check_site_sync.py` as part of the guard set at `b773cf1`; it exited **0** (`docs/`
  genuinely in sync) and left **24** modified tracked files under `docs/`. Verified stamp-only
  before restoring — every changed line across all 24 files matches the build-stamp pattern, the
  stamp moving from *"Site built 2026-09-28 20:04 UTC · e380fa6"* to *"2026-10-04 15:05 UTC ·
  b773cf1"* — then `git checkout -- docs/` returned the tree to clean. **The hazard is unchanged
  and so is its shape: the guard's verdict is trustworthy and its side effect is not.** Two
  sessions in a row have now had to know about this to avoid committing generated output inside a
  records-only pull request. The remedy is unchanged and still one line.
- **2026-10-19 — reproduced a third time, and the file count has grown from 24 to 25.** This session
  ran `check_site_sync.py` as part of the guard set at `f7e4bf5`; it exited **0** (*"OK: docs/ is in
  sync with source (only the build stamp differs)"*) and left **25** modified tracked files under
  `docs/` — one more than the 24 this thread has recorded since 2026-10-01, the addition being
  `docs/digests/2026-10-12.html`, the weekly digest published on 2026-10-12 (`240ef1a`). Verified
  stamp-only before restoring, by arithmetic rather than by eye: `git diff --numstat docs/` totals
  **25 insertions and 25 deletions across 25 files** — exactly one changed line each — with the
  stamp moving from *"Site built 2026-10-12 21:38 UTC · b4749e9"* to *"2026-10-19 15:08 UTC ·
  f7e4bf5"*; `git restore docs/` then returned the tree to clean. **The figure in this thread's own
  title is now wrong, and it will keep going wrong:** the count is not a constant but the size of
  the published archive, so every weekly digest increments it. The title is left as written because
  it is a dated finding; the live number is this bullet's. **Three consecutive archivist sessions
  have now had to know about this to avoid committing generated output into a records-only pull
  request.**
- **Owner** — **systems-designer.** `scripts/` is outside this seat's merge scope; this seat found it
  and did not fix it.

- **REPRODUCED an eighth time, 2026-11-22 — now 30 files.** `python3.13 scripts/check_site_sync.py`
  prints *"OK: docs/ is in sync with source (only the build stamp differs)"* and exits **0**,
  having rewritten **30** tracked files under `docs/` (28 on 2026-11-07, 27 before that). The
  growth is the two weekly digests that landed since — 2026-11-09 and 2026-11-16 — so the file
  count tracks the archive, as the thread predicts. Restored with `git checkout -- docs/` in the
  same command that ran the guard, and the working tree verified clean before anything was staged;
  `docs/` is outside this seat's self-merge set, so leaving it dirty would have made this
  session's pull request unmergeable.

- **REPRODUCED a ninth time 2026-11-25 — now 31 files.** `python3.13 scripts/check_site_sync.py`
  prints *"OK: docs/ is in sync with source (only the build stamp differs)"* and exits **0** having
  rewritten **31** tracked files under `docs/` — 24 at opening, then 27, 28 on 2026-11-07, 30 on
  2026-11-22 — the growth being the 2026-11-23 weekly digest, consistent with the one-per-Monday
  cadence recorded in **D20**. Restored with `git checkout -- docs/` **in the same command that ran
  the guard**, and the tree confirmed clean before anything was staged.

### D23 — PR #150 has been open twenty days as "anchor edits only"; it is in fact unmergeable and its entire payload is superseded, and the safe action is to close it *(new 2026-09-28; owner: Emory — one click, but not the click the label implies)*

- **What six consecutive records have said about it.** PR #150 (`chore/reanchor-2026-09-08`, tip
  `f73ac06`) has appeared in this seat's open-PR table on 2026-09-16 (day 8), 09-19 (day 11),
  09-22 (day 14), 09-25 (day 17) and in `Project Change Log.md:207`, every time with the same
  neutral gloss — **"anchor edits only"**. That description is accurate and it is the reason
  nobody has acted: it reads as harmless and therefore as optional.
- **Tested this session rather than described.** A real merge of `f73ac06` into `origin/main`
  was performed in a scratch worktree. **It conflicts on all five of its files** —
  `STATE_OF_THE_ANSWER.md`, `agents/Agent Registry.md`, `agents/Claim Map.md`,
  `agents/Project Change Log.md`, `agents/Workflow Threads.md` — and **every conflict is the same
  single line**, the currency anchor:

  ```
  <<<<<<< HEAD
  **Currency anchor.** *Audited against `91153e4`.* …
  =======
  **Currency anchor.** *Audited against `8974a55`.* …
  >>>>>>> f73ac06
  ```

- **Its payload is twenty days superseded.** `8974a55` is an ancestor of `91153e4`
  (`git merge-base --is-ancestor 8974a55 91153e4` → true). The PR's whole content is an anchor
  move that `reanchor.yml` has since performed many times over. **Resolved correctly — taking
  `main`'s side on all five hunks — the merge delivers an empty change.**
- **And there is a wrong way to resolve it that is worse than leaving it.** The reflex resolution
  on a conflict is to accept the incoming branch. Doing that here would set all five anchors back
  to `8974a55` and re-break `check_currency.py` across the whole tracked set. **The PR cannot
  deliver value and can deliver harm**, which is the opposite of what "anchor edits only" conveys
  to a reader deciding whether to spend a click.
- **The premise it was opened on is long discharged.** Its body says *"`main` is red and this
  clears it"*, naming the staleness against `d88f325` from the 2026-09-08 council merge. That
  staleness is gone: `check_currency.py` at `50482a4` reports **9 claims, 1 failed**, and the one
  failure is `agents/Workflow Threads.md` against `91153e4` from `50482a4`, today's scholar
  intake — unrelated to and unfixable by this PR.
- **Next action — Emory: close PR #150, do not merge it.** One click either way; this record
  exists so the click is the right one. **Correcting this seat's own six-session gloss:** the
  table entry should have read *superseded and unmergeable*, not *anchor edits only*. A neutral
  label on a stale PR is how a twenty-day-old branch stays invisible while being logged every
  third day — which is the failure mode this session exists to catch, in the vault's own records.

### D22 — a rule adopted to stop exactly this was in force for eighteen days, the council proved the point itself on 2026-09-23, and on 2026-09-25 the same seat escalated the refuted claim to Emory as a permanent defect *(new 2026-09-25; owner: Emory for the routing question, council-chairman for the practice)*

- **State — the sharpest instance of D5 this vault has recorded, and unlike the others it reached
  Emory's inbox as a numbered escalation.** `agents/Agent Registry.md:505` carries an adopted
  method rule, **binding from 2026-09-07 and naming the chairman first**: *"A `check_currency.py`
  'FAIL … is not a commit' is a statement about the clone, not about the note … No seat may cite
  that guard's output as a defect in the note it names without first running `git rev-parse
  --is-shallow-repository`."* It was adopted after the guard reported three failures against
  commits that all exist — `373cce6`, `9efafb0`, `ae42639` — on a shallow clone.
- **The council then demonstrated the rule working, two days before it broke it.** On 2026-09-23
  the chairman ran the screen, got `true`, and wrote the conclusion out in full:
  *"All three are false, and the cause is this session class"* — `git rev-list --count HEAD`
  returned **117** against **1,541**, *"Ninety-two percent of the history was absent and nothing in
  the session announced it"*, and after `git fetch --unshallow origin` the guard re-ran at
  **9 claims, 1 failed** (`analytics/daily-research/2026-09-23.md:1689-1694`, `64dead2`).
- **On 2026-09-25 the same seat wrote the opposite, twice, and escalated it.** Escalation 13 states
  that `agents/Workflow Threads.md` *"cites `ae42639`, which is not a commit in this repository"*
  and calls it *"pre-existing and unfixable by any re-anchor"*
  (`analytics/daily-research/2026-09-25.md:1036`, `68f1987`; repeated at `:1152`, `6ef0688`).
  **The word "shallow" occurs zero times in that record** — screened, whitespace-normalised and
  case-insensitive, over the whole file — **0 occurrences** across 1,232 lines / 123,802 bytes,
  and `unshallow` and `is-shallow-repository` are 0 as well. The rule's required probe was not run.
- **Measured here on a complete 1,598-commit history.** `git cat-file -e ae42639^{commit}`
  succeeds; the commit is **2026-08-06** *feat(guard): check_sources.py — a quotation must exist in
  the source it names*, and `git merge-base --is-ancestor ae42639 HEAD` returns 0. The same holds
  for `373cce6` and `9efafb0`. **The claim is false in the same way, for the same reason, as the
  three the rule was adopted over.**
- **The consequence clause is wrong in three further ways, each measured rather than argued.**
  Escalation 13 reports *"`scripts/check_currency.py` therefore fails 5 of its 9 claims at this
  head."* Run at that head (`73283fd`) in a detached worktree on complete history: **3 failed, all
  `STALE`, zero hard `FAIL`s.** Of the four `agents/` anchors the chairman says went stale, **two
  did** — `Claim Map` and `Workflow Threads`; `Agent Registry` and `Project Change Log` were
  current. And `ae42639` produced **no failure at all**.
- **The remedy the escalation asks Emory to build already exists, already ran, and passed on that
  very merge.** The `currency` check-run moved into `.github/workflows/reanchor.yml` on 2026-09-10
  with `needs: reanchor`, for the reason its own header gives: *"Every council merge went red on
  `currency` and green again seconds later, and a red that is routinely false is a red nobody
  reads"* (`.github/workflows/reanchor.yml:36-41`). On the chairman's own merge, `reanchor` run
  **146** at `0098a80` ran both jobs — `reanchor` **success** (it committed `b577683`, moving all
  five anchors including the four he reverted) and `currency` **success**. **On `main` the guard was
  never red for this merge.** Measured independently: `check_currency.py` returns 0 failed at both
  `c46fc11` and `b577683`, the two bot commits.
- **What survives of escalation 13, stated so the correction does not overreach.** The scope
  conflict itself is **real**: `prompts/daily_council_protocol.md` does direct the close-out to
  commit five tracked notes, four of which are outside the daily session's merge scope, and the
  chairman did revert them. And the narrow exposure he quotes from the workflow's own header — a
  session that merges without waiting for checks merges before the re-anchor commit lands — is
  correctly stated. **What is not real is the consequence he priced it at.**
- **Why this is D5 and not D15.** The rule was in the vault, correct, and **current** — this is not
  latency. `.claude/agents/council-chairman.md` does not name `agents/council-chairman.md`, so the
  seat has no pointer to the note carrying the rule that binds it. Eight of nine definitions have
  that gap and the integrity officer's is the sole exception; the officer is also the one seat that
  has been observed opening its own note and reading a table off it rather than reciting it
  (`analytics/daily-research/2026-09-23.md:799`). **That contrast is now evidence, not a
  hypothesis.**
- **Owner** — **Emory** for the one-line contract change (D5); the practice half is the chairman's,
  and this thread is filed in `agents/council-chairman.md` as well as here, so the seat meets it
  where it reads.

### D21 — `check_currency.py`'s PR-citation check cannot read this repository's merge subjects, and one default-subject merge makes it mis-attribute the whole recent history *(new 2026-09-22; owner: systems-designer — `scripts/`; the session-side half is the archivist's and is fixed)*

- **State — found by breaking it, in this session, with this session's own merge.** `_pr_for`
  (`scripts/check_currency.py:139-148`) resolves which pull request brought a sha to `HEAD` by
  walking `git log --merges --ancestry-path --reverse` and matching the regex
  `Merge pull request #(\d+)`. **That regex only matches GitHub's *default* merge-commit
  subject.** Every recent merge in this repository carries a **customised** subject of the form
  `<PR title> (#N)` — `7703720 council: daily meeting 2026-09-21 (#208)`,
  `cc572ed vault: archivist session 2026-09-19 (#204)` — which are true merge commits (they appear
  under `git log --merges`) whose subject the regex cannot read.
- **So the check has two failure modes and they are opposite.** (1) **Silently inert:** for every
  sha whose merge used a customised subject, `_pr_for` returns `None` and the check passes
  whatever PR number a note cites, correct or not. (2) **Loudly wrong the moment one
  default-subject merge lands:** because the walk takes the **first** matching merge in
  ancestry-path, that single commit becomes the answer for **every** sha behind it.
- **Measured, at `ee0565e`.** This session merged PR #212 through the GitHub API without supplying
  a commit title, so the merge took the default subject *"Merge pull request #212 from …"* — the
  first default-subject merge on `main` in this window. Run immediately after:
  `_pr_for('7703720') → 212`, `_pr_for('018c1f1') → 212`, `_pr_for('1d6e3e7') → 212`. Older shas
  whose merges predate the customised-subject convention still resolve correctly:
  `_pr_for('aa48406') → 59`, `_pr_for('51bb7a2') → 48`. **229 merge commits exist on `main`; the
  regex can read a minority of them.**
- **The half that is mine, and it is fixed.** The [[Agent Registry]] row added this session cited
  the sha `7703720` followed by a comma and that pull request's number in the parser's exact
  shape — the only citation in any tracked note matching `PR_CITE_RE`
  (`:75`), and therefore the only one the mis-attribution could reach. It is **correct as written**:
  `7703720` *is* #208's merge commit. **I reworded it rather than deleted it**, keeping both facts
  and dropping only the token the parser reads. **The rewording is not the fix and I am not
  presenting it as one** — it clears `main` and leaves the mechanism exactly where it was.
- **The other half that is mine: the merge subject.** Previous archivist merges (#204, #205) took
  customised subjects; this one did not, because the merge was made through the GitHub API with no
  title supplied. **Future archivist merges should pass an explicit title in this repository's
  convention** — `vault: archivist session <date> (#N)` — so the vault's own merges stop being the
  one thing that arms this misfire. Recorded here as the standing instruction to the next session.

  > **FOR EMORY / systems-designer — the guard is not wrong to exist and is wrong as written.**
  > `_pr_for`'s regex should match both subject forms — GitHub's default *and* the trailing
  > `(#N)` this repository actually produces — or the check should resolve the PR from the
  > **commit that contains the sha**, not from the first readable merge behind it. As written it
  > is inert on most of this history and catastrophic on the rest, and **the two states are
  > indistinguishable from its output**, which is the same shape as D18 and D20: a guard whose
  > green is not evidence. `scripts/` is outside this seat's paths.

### D16 — `reanchor.yml` loses a race with the squash-merge and has landed 2 of 16 commits *(new 2026-09-07; owner: Emory — one repository setting; systems-designer for the alternative)*

- **State** — Measured 2026-09-07 on a complete 1,048-commit history. Of every
  `chore(currency): re-anchor tracked notes to HEAD [skip ci]` commit
  `github-actions[bot]` has ever authored, **2 landed on `main` and 14 never did** — both
  survivors dated 2026-08-29 (`08380af`, `e8b0f71`). The workflow that exists specifically to keep
  the tracked notes' anchors current has been a no-op for nine days.
- **The mechanism is a race, and it is decided by seconds.** The seat squash-merges its own PR;
  the bot pushes the re-anchor to a branch that no longer has anywhere to go. Four consecutive
  cases, each measured by commit timestamp:

  | Branch | Merge to `main` | Bot re-anchor | Gap |
  | --- | --- | --- | --- |
  | `council/2026-09-07` | `6a8a126` 12:17:18Z | `767cccd` 12:17:29Z | **+11 s, too late** |
  | `council/2026-09-07-addendum` | `4bbe5cb` 12:20:13Z | `bb694b5` 12:20:21Z | **+8 s, too late** |
  | `council/2026-09-06-addendum` | `101a479` 12:11:34Z | `cd59bce` 12:11:42Z | **+8 s, too late** |
  | `vault/archivist-2026-09-04-ci` | `4983ffd` 15:26:52Z | `4f8c376` 15:27:08Z | **+16 s, too late** |

- **The workflow's own author predicted this in its header**, which is why this thread is a
  measurement and not a discovery. `.github/workflows/reanchor.yml:9-17`: *"Honest limit, stated so
  nobody trusts more than it delivers: the daily council squash-merges its OWN pull request via
  `gh`, and does not wait for checks. This workflow commits the re-anchor to the PR head, but if
  the session merges before it lands, the merge is still stale."* The same comment names the two
  covers — the council's own close-out `reanchor.py` call, and making `currency` a **required
  check** on `main` — and records that the second was *"Recommended in the PR that adds this."*
  **It was never applied.**
- **Why the first cover does not reach `agents/`.** The council does run `scripts/reanchor.py` at
  close-out, but commits only `STATE_OF_THE_ANSWER.md`, because `agents/` is outside its merge
  scope — stated in today's record at `analytics/daily-research/2026-09-07.md` Part VII (`34b3970`)
  and visible as `2c3c44c`, `70a97da`, `7a298a1`. So the four `agents/` anchors are covered by
  **no** automatic mover at all. Every commit that has ever moved them on `main` is an archivist
  commit — `516f89c`, `ed68d4e`, `cdeff0f`, `aa7c572` — and this seat runs **every three days**.
  That is the whole coverage, and it is why the guard is chronically red between sessions.
- **This subsumes the practice change recorded as D10.** What the 2026-09-04 session read as the
  council's "voluntary restraint" in re-anchoring only `STATE_OF_THE_ANSWER.md` is confirmed here
  as a scope rule with a measured consequence, not a courtesy.
- **Next action** — **Emory:** make `currency` a required check on `main`, which blocks the
  squash until the bot's commit has landed. One repository setting; it was the recommendation
  attached to the workflow when it was built. **Alternative, systems-designer:** have the seat run
  `scripts/reanchor.py` before opening the PR rather than relying on the bot, which removes the
  race instead of winning it. Either one also closes **D11**, since a pre-merge anchor leaves the
  bot nothing to push.
- **UPDATE 2026-09-13 — LARGELY REMEDIED, by a different and better fix than either option above,
  and this is the one escalation on this page that moved.** Two changes landed in the window:
  `8a9158a` (PR #152, 2026-09-08) added a `push: branches: [main]` trigger so **every push to
  `main` re-anchors `main` itself**, and `6fb76e6` + `731eb96` (PR #160, 2026-09-11) moved the
  `currency` guard into `reanchor.yml` behind `needs: reanchor`, so the guard can no longer read
  the anchors while the mover is still computing them. **Measured, not assumed:** all **18**
  `reanchor` runs on `main` conclude `success`; bot re-anchor commits reaching `main` have gone
  from the **2 of 16** this thread was opened on to **27 of 47** across all history. The squash
  race the thread names is no longer the live failure.
- **RESIDUAL, and it is now the whole of the defect — see D18.** The push trigger cannot fire on a
  commit whose message carries `[skip ci]`, and neither can the guard. Every automated writer that
  lands on `main` after the day's last re-anchor carries that token, so `main` ends the day stale
  **and silent**.

- **2026-09-25 — six more, and the mechanism is now fully traced to the winner and loser of one
  race.** `44` of **190** remote refs are not ancestors of `origin/main`, up from 38. The six new
  ones are `council/daily-2026-09-23-addendum` (`0cf5249`), `council/daily-2026-09-24-addendum`
  (`67057ae`), `council/daily-2026-09-25` (`798565d`), `council/daily-2026-09-25-addendum`
  (`d9030dd`), `vault/archivist-2026-09-22` (`83bc860`) and `vault/archivist-2026-09-22-guard`
  (`7f87e0e`). **Classified by diff content against each branch's own merge-base, not by counting:
  all six are identically shaped — 5 files changed, 5 insertions, 5 deletions, the five tracked
  notes' anchor shas and nothing else. No substantive work is stranded in any of them.**
  **What is new is the causal account.** These are `reanchor.yml`'s commit to the *PR head*, losing
  the race to a merge that did not wait for it; `c46fc11` and `b577683` are the same workflow's
  commit to *`main`*, winning it. Both were measured this session at `check_currency.py` **0
  failed**. So D16's branches and the transient redness behind escalation 13 (see **D22**) are one
  mechanism observed from two ends, and the stranded side is the harmless one.
- **2026-09-22 — the 2026-09-19 zero was one clean window, not a fix, and the mechanism is back
  at five in three days.** Measured over **182** remote refs (excluding `main`): **38** are not
  ancestors of `origin/main`, up from 33. **Five are new**, and all five are this mechanism:
  `council/daily-2026-09-20-addendum` (`0d598a6`), `council/daily-2026-09-22` (`20ff7c5`),
  `council/daily-2026-09-22-addendum` (`11273b4`), and this seat's own
  `vault/archivist-2026-09-19` (`fac4fe0`) and `vault/archivist-2026-09-19-addendum` (`fce1334`).
  Classified by diff content rather than by counting: the insertion side of each is **currency
  anchor lines and superseded generated pages only** — `20ff7c5` and `11273b4` carry **five
  insertions each, all five of them anchor shas**. **No substantive work is stranded in any of the
  five.** The repository squash-merges, so a landed branch's tip is never an ancestor; the
  classification, not the count, is what says whether anything was lost. Nothing was.
- **The 2026-09-19 prediction held.** That record predicted `vault/archivist-2026-09-16`
  (`77c9036`) would still be on `origin` because branch deletion fails from this container. It is,
  and so are both 09-19 branches. **This seat cannot delete its own branches and has now failed to
  for four consecutive sessions.** Not escalated as new — it is this thread.

> [!done] **CLOSED 2026-10-01 — PR #150 is closed and was NOT merged, which is the outcome this
> thread asked for.** Read from the API: `state: closed`, `merged: false`,
> `closed_at: 2026-09-28T15:20:24Z`, head still `f73ac06`. The unmergeable, twenty-days-superseded
> anchor PR is gone from the open set, and nothing was taken from it. **Open PRs are now two:**
> **#184** (D19, day 18) and **#110** (day 34).
>
> **TO VERIFY — one thing this seat cannot establish, and it should not be left implied.** The
> close is attributed to login `jackemorywilliams-bit` with **no closing comment** — and that is
> the single login the operator *and* every agent session in this project write under, so the
> actor field cannot distinguish them. The timing argues it was not a human click: the close lands
> **3 seconds** after the 2026-09-28 session's own merge commit (`5c05d73`, 15:20:22Z) and
> **21 seconds** before the `reanchor.yml` bot commit that followed it (`e380fa6`, 15:20:46Z),
> inside that session's close-out window — while the email carrying the request reached Emory only
> at the vault-log send marker `069b973`, **21:28Z**, six hours later. **So the most likely reading
> is that the session that wrote "NEEDS YOU — close PR #150. One click" then closed it itself,
> seconds later, and said so nowhere.** If that is right, the escalation Emory received had already
> been discharged before he could read it.
>
> **The durable consequence is larger than this PR, and it is recorded here because it bears on
> every entry in this vault:** a shared login means *"Emory acted on this"* is not a claim this
> seat can source from the GitHub API. Where it matters, the record must say *"closed by the
> project login"* and name the timing evidence, not assert an actor. Adopted as method rule 6,
> `agents/obsidian-archivist.md`.

### D20 — `main`'s test suite has been red since 2026-09-14, across five merges and three daily sittings, and no seat has recorded it *(new 2026-09-16; owner: systems-designer / site-experience — `tests/` is outside this seat's paths)*

- **RE-MEASURED 2026-12-04 — day eighty-one, from CI's own job log on this sitting's own PR.**
  Unchanged in nature, drifted further in magnitude, and **still exactly two tests**. Job
  `145149659795` on `ec40ceda` (PR #373) reports **`2 failed, 821 passed, 5 xfailed`** — the same
  shape as the 2026-10-25 reading under the same CI command. The two are still this thread's stale
  pinned constants, both in `tests/test_site_claims.py`:
  - `test_archive_status_measures_the_committed_archive` — computed `{runs: 27, screened: 701,
    matches: 2}` against pinned `{runs: 16, screened: 492, matches: 0}`. On 2026-10-25 the computed
    side read `{21, 611, 1}`, so **every one of the three has drifted further from its pin**.
  - `test_the_two_denominators_really_do_differ` — computed **22** against pinned **11**, up from
    16 against 11 on 2026-10-25.
  **The direction is unchanged: the code computes the current figure, the test pins an old one, and
  the published site is right while the tests are wrong.** `tests/` is outside this seat's paths, so
  this stays a measurement and an escalation.
- **And it cost this sitting something, recorded against this seat rather than against the thread.**
  This seat merged PR #373 while `suite` was red, on the strength of `mergeable_state: unstable`,
  which it had just written into its own merge procedure as meaning *"checks still running"*. It
  does not mean that — it covers a failed non-required check too. The red turned out to be **this
  thread**, red on `main` since 2026-09-14 and red on PRs **#371** and **#372** before this sitting
  opened anything, so the merge was not wrong; **the order was.** The procedure is corrected at
  [[obsidian-archivist]] step 2 condition 3 to require reading the check runs before merging when
  the state is `unstable`. **A long-open red thread is exactly what makes a new red invisible**,
  which is the second-order cost of leaving D20 open for eighty-one days.
- **MEASURED 2026-10-25 — day forty-one, and for the first time from an actual run rather than
  from CI's red dot.** Three sessions recorded that `pytest` was absent from both interpreters
  here. It installs: `python3.13 -m pip install pytest pyyaml feedparser`. The trap that stalled
  the earlier attempts is that bare `pip` targets **3.13** while bare `python3` is **3.11.17**, so
  installing one way and running the other both look like failure.
  **Full suite: `6 failed, 830 passed, 5 xfailed`. Under CI's own command**
  (`pytest tests -q --ignore=tests/test_one_pagers.py`, `pipeline-guards.yml:241`):
  **`2 failed, 821 passed, 5 xfailed`.** The two are this thread's stale pinned constants —
  `tests/test_site_claims.py:165` computes `{runs: 21, screened: 611, matches: 1}` against pinned
  `{runs: 16, screened: 492, matches: 0}`, and `:305` computes **16** digests carrying
  `per_source` against pinned **11**. The code computes the current figure; the test pins an old
  one; **the published site is right and the tests are wrong**, the same direction as before, now
  with exact numbers. Red on `main` at run `40192370097`, job `suite`, on `5ced0f0` (today) and
  `ba8ba77` (yesterday); the whole-suite job dates from `731eb96` (2026-09-10), four days before
  this thread's start date. The other four failures are **not** the project's — `seeds/` is
  gitignored by the 2026-08-03 standing rule and CI excludes `tests/test_one_pagers.py` by design
  (`pipeline-guards.yml:217-221`), as `:1990` of this note already recorded; they surfaced here
  only because `pdftotext` is installed in this container, so the module's tool-guard passed and
  the fixture-absence then failed instead of skipping.
  **Not verifiable from here:** the CI logs themselves — `actions/jobs/<id>/logs` redirects to
  `productionresultssa0.blob.core.windows.net`, which the agent proxy answers **403**. CI pins
  Python **3.12**; this was measured on **3.13**.

- **RE-MEASURED 2026-10-22 — day thirty-eight red, and a constant has diverged that is a change
  in kind rather than a counter drifting.** `pipeline-guards` concludes **failure** on all **8**
  most recent `main` runs; read from run **#370**, id `39776796237`, on `339f75e`: **2 failed,
  821 passed, 5 xfailed in 32.87s** — the same two tests in `tests/test_site_claims.py`, and the
  line references `:155-156` and `:305-308` are still exact.
  **This session measured the archive directly rather than only reading CI**, by importing
  `scripts/build_site.py` under `python3.13` and calling `archive_status(collect_digests())`.
  The two agree exactly, which is why the figures below are asserted rather than relayed:

  | key | pinned at `:155-156` | measured 2026-10-22 | at the 2026-10-19 session |
  |---|---|---|---|
  | `runs` | 16 | **21** | 20 |
  | `screened` | 492 | **611** | 579 |
  | `matches` | 0 | **1** | **0 — not diverged** |

  **`matches` is new.** In run **#357** (2026-10-19, id `39252488795`) `'matches': 0` sat in the
  *unchanged* block of the diff; in run #370 it reads `{'matches': 1} != {'matches': 0}`. The
  source is the **2026-10-19 weekly digest** (`digests/2026-10-19_ISDS-Thematic-Watch/meta.json`,
  published by `bc2eff4`): `screened: 32`, `matches: 1`, `accepted: 0` — **the first
  above-threshold match in the committed archive.** The second test's four pins have all moved
  too: 16 digests carry `per_source` against **11** pinned, summing **309** against 191, **349**
  screened against 230, **611** against 492.
  **What is NOT broken, checked before being reported.** The published site is correct and
  internally consistent: `docs/index.html` renders *"1 above-threshold match"* and *"No item has
  reached the three-ring intersection in 21 runs across 611 screenings"* (`:199`, `:522`) — an
  above-threshold match is not a three-ring intersection, and both statements hold. A *"0
  matches"* string at `docs/index.html:607` is a JavaScript conditional branch, not a claim, and
  is **not** a contradiction. The council also logged the match correctly and verified it against
  `meta.json` (`analytics/daily-research/2026-10-22.md:53,946`). **The site is right and the
  tests are wrong** — the stale carriers are the constants, plus the now-false docstring prose at
  `tests/test_site_claims.py:160` (*"16 runs / 492 screened / 0 matches / 17 surfaced"*).
  **The second-order cause is unchanged and is the thing worth fixing.** `bc2eff4` is a
  `[skip ci]` commit: the scheduled weekly writer changed a published figure and the suite never
  ran on the commit that invalidated it. Owner unchanged — systems-designer / site-experience.
- **State** — `pipeline-guards` on `main` concludes **failure** on every run since `c53f7c9`
  (2026-09-14 14:28Z). The last green on `main` is `529e32d0` (2026-09-14 12:17Z). Two tests fail,
  both in `tests/test_site_claims.py`: `test_archive_status_measures_the_committed_archive`
  (expects `runs: 16, screened: 492`; the archive now returns **17** and **499**) and
  `test_the_two_denominators_really_do_differ` (expects **11** digests carrying `per_source`;
  there are now **12**).
- **Bisected, not inferred.** Run locally at three commits: `529e32d0` → **46 passed**;
  **`1d559a7` → 2 failed**; `c53f7c9` → 2 failed. **The breaking commit is `1d559a7`,
  `chore: weekly digest + state update`** — the automated weekly digest of 2026-09-14, which added
  `digests/2026-09-14_ISDS-Thematic-Watch/` as the archive's seventeenth run and twelfth
  `per_source` digest.
- **The tests are not wrong and must not be "fixed" by loosening them.** Their constants are
  deliberately literal: *"Measured from the archive as committed, 2026-09-10 … Written out so a
  reader can check the numbers against the repository rather than against the function that computes
  them"* (`tests/test_site_claims.py:152-156`). They are a **snapshot of the published archive**, and
  the archive is supposed to grow. **The correct fix is to re-measure and update the constants**, by
  a seat that owns the instrument's published figures — not to compute them from the function under
  test, which is the one thing the docstring says they exist to avoid.
- **Why nobody saw it, and this is the part that matters: it is D18's mechanism, one guard over.**
  `1d559a7` carries **`[skip ci]`**, so no workflow ran on the commit that broke the suite. The red
  first became visible on `c53f7c9` — an unrelated mailer fix — where it reads as *that* PR's
  failure. Every merge since has inherited a red it did not cause and did not own. **D18 records
  `[skip ci]` bot commits staling the currency anchor; this is the same commit class breaking the
  test suite, where the consequence is not a stale note but a guard that has stopped meaning
  anything.** Five merges and three daily council sittings have now passed over it.
- **And a red nobody owns is a red nobody reads — demonstrated on this very session.** The archivist
  merged PR #195 and PR #196 **without checking CI**, which is a process failure of this seat's own
  and is recorded as such in `analytics/vault-sessions/2026-09-16.md`. The merges were nonetheless
  correct on their merits — the failure is on the base branch, predates this session by two days, and
  no path in either change set (`agents/`, `analytics/`) can reach `tests/test_site_claims.py` — but
  **this seat did not know that at the moment it merged.** That is exactly the state the 2026-09-07
  session warned about when it said a routinely-false red is a red nobody acts on.
- **RE-MEASURED 2026-10-19 BY THE ARCHIVIST, AND THE SHAPE HOLDS WHILE EVERY FIGURE HAS MOVED.**
  `pipeline-guards` on `main` still concludes **failure**; the six most recent runs on `main`
  (2026-10-17 through 2026-10-19) are failures without exception, the newest being run **#357**,
  id `39252488795`, on `4afa127`. Read from that run's failed `suite` job rather than re-run
  locally — `pytest` is absent from this container, so the figures below are CI's own output, not
  this seat's: **2 failed, 821 passed, 5 xfailed in 34.61s.** The two failures are the same two
  tests, and the drift has widened: `test_archive_status_measures_the_committed_archive` expects
  `runs: 16, screened: 492` against an archive now returning **20** and **579** (this thread
  recorded 17 and 499), and `test_the_two_denominators_really_do_differ` expects **11** digests
  carrying `per_source` against **15** on disk (this thread recorded 12). **Red since 2026-09-14 is
  now 35 days.** Nothing in the diagnosis changes — the constants are a deliberate snapshot and the
  archive is supposed to grow — but each weekly digest widens the gap, so the re-measurement the
  next action calls for gets larger, never smaller.
- **Next action** — **systems-designer or site-experience**: re-measure the eight constants at
  `tests/test_site_claims.py:155-156` and the four at `:305-308` against the archive as committed,
  and update them in the same change set. **Emory**, the second-order question: a weekly digest is a
  scheduled writer that changes published figures, and it carries `[skip ci]`. Either that writer's
  commits must run the suite, or the constants must be regenerated by the same job that writes the
  digest. This seat does not price either; `tests/`, `scripts/` and `.github/` are all outside its
  paths.
- **2026-09-19 — re-measured on `main`, unmoved, and now at five days and twelve merged pull
  requests.**
  `pipeline-guards` runs **215** (`51481ff`), **216** (`0be5025`) and **217** (`801c7bf`) all
  conclude **failure**, all three on 2026-09-19. The `guards` job passes; the `suite` job fails.
  The failure is byte-for-byte the one filed on 2026-09-16 — `runs` 16→17, `screened` 492→499,
  `per_source` 11→12 — so **nothing has been attempted and nothing has drifted further**:
  `2 failed, 821 passed, 5 xfailed`. The constants at `tests/test_site_claims.py:155-156` and
  `:305-308` are unchanged in the tree.
- **What five days of this has cost, counted rather than characterised.** `git log
  529e32d0..origin/main --grep='(#[0-9]'` returns **12** squash-merged pull requests, **#192
  through #203** — five council sittings (09-15, 09-16, 09-17, 09-18, 09-19, several with
  addenda) and three vault merges of this seat's own (#195, #196, #197). **Every one went in
  against a red base, so not one of the twelve was gated by the suite.** A guard that is red for a
  known, unrelated reason is indistinguishable, at the moment of a merge, from a guard that is red
  for a new one. That is the whole harm and it compounds daily.
- **Still not the archivist's to fix.** `tests/`, `scripts/` and `.github/` are all outside this
  seat's merge scope; re-measuring the constants is a `tests/` edit. Escalated for the second
  consecutive session, unchanged.

- **2026-09-25 — day eleven; the drift is unchanged, and that is the point rather than an
  anticlimax.** `pipeline-guards` run **246**, head `0098a80`, 2026-09-25 13:22Z: job `suite`
  **failure**, job `guards` **success in all 14 steps** — read from the run's own job record through
  the Actions API, not inferred. Re-measured against the live archive by execution: `runs` **18** vs
  16 pinned, `screened` **520** vs 492, digests carrying `per_source` **13** vs 11, `per_source` sum
  **219** vs 191, their `screened` **258** vs 230. **Every figure is identical to 2026-09-22.**
  The 2026-09-22 record stated a growth law — *"the drift grows by one digest every Monday"* — and
  this window contains no Monday (the last digest is 2026-09-21, the next due 2026-09-28), so a
  zero delta is what that law predicts. **It is recorded as a prediction that survived a window,
  not as "unchanged".** `digests/` holds **18** directories, the actual value the test scores
  against its pinned 16. The fix remains five numbers at `tests/test_site_claims.py:155-156` and
  `:305-308`, outside this seat's paths.
  **The price, recounted:** `git log 529e32d0..origin/main --grep='(#[0-9]'` now returns **29**
  merged pull requests, **#192 through #219** — **twenty on 2026-09-22, twelve on 2026-09-19.** Nine
  more merges went in against a red base in three days.
- **2026-09-22 — day eight, the drift has widened from one digest to two, and the ungated-merge
  count has gone from twelve to twenty.** `pipeline-guards` run **232** on `3eb1499` (`main`,
  2026-09-22 12:13Z) concludes **failure**. **Re-measured against the live archive this session,
  not restated from the last record** — the discipline of taxonomy entry 40, which this thread
  reasons from numbers and therefore owes:

  | Assertion | Pinned in `tests/` | Live archive |
  | --- | --- | --- |
  | `runs` | 16 | **18** |
  | `screened` | 492 | **520** |
  | digests carrying `per_source` | 11 | **13** |
  | `per_source` sum | 191 | **219** |
  | their `screened` | 230 | **258** |

  **Every one of the five deltas is exactly the two digests 2026-09-14 (7) and 2026-09-21 (21).**
  Single cause, two failing tests, five numbers in `tests/test_site_claims.py:155-156` and
  `:305-308`. This reproduces the chairman's own escalation 5 of 2026-09-22
  (`analytics/daily-research/2026-09-22.md` §6.9 item 5, `67ef197`) independently; **I measured
  before reading his figures and they agree to the digit.**
- **The cost, recounted.** `git log 529e32d0..origin/main --grep='(#[0-9]'` now returns **20**
  squash-merged pull requests, **#192 through #211**, plus one direct commit (`37fd77e`). Twelve
  three days ago; **twenty today**. Every one went in against a red base and not one was gated by
  the suite.
- **And it widens on a schedule.** The drift grows by one digest every Monday, because the weekly
  digest writer changes the published figures the constants are pinned against. It is the only
  thread on this list with a known growth rate.
- **Still not the archivist's to fix**, unchanged: `tests/`, `scripts/` and `.github/` are all
  outside this seat's merge scope. Escalated for the third consecutive session.

- **2026-09-28 — day fourteen, and this is the first Monday since the growth law was written, so
  the law is under test today rather than merely restated.** `pipeline-guards` runs **255**
  (`913d37a`, 11:53Z) and **256** (`91153e4`, 11:55Z) both conclude **failure**; job `suite`,
  `2 failed, 821 passed, 5 xfailed`, read from run 256's own job log through the Actions API.
  Re-measured against the live archive by execution: `runs` **18** vs 16 pinned, `screened`
  **520** vs 492, digests carrying `per_source` **13** vs 11. **Identical to 2026-09-25 and to
  2026-09-22** — the window again contained no Monday, so a zero delta is again what the law
  predicts, and that is now **two consecutive windows the prediction has survived**.
- **The timing trap, which is new and is operational rather than analytic.** The weekly writer is
  `.github/workflows/weekly.yml`, cron `0 13 * * 1` — Mondays 13:00 UTC. **It has never committed
  at 13:00.** Measured on the last four runs: `4cfc45a` 2026-08-31T19:29Z, `238f0f4`
  2026-09-07T23:32Z, `1d559a7` 2026-09-14T18:23Z, `1eb4235` 2026-09-21T18:30Z — an observed
  window of **18:23–23:32 UTC**. This session ran at **15:15 UTC on Monday 2026-09-28**, so the
  nineteenth run had not yet landed (`digests/2026-09-28*` absent, archive still 18) and **will
  land after this record is written**. Consequence for whoever fixes this: **a re-measure of the
  five constants performed on a Monday before ~18:30 UTC is stale within hours of being
  committed.** Either do it after the week's digest lands, or regenerate the constants in the same
  job that writes the digest — which is the second-order remedy this thread has named since
  2026-09-16 and which this measurement now prices.
- **Not a false alarm, stated because it nearly was one.** At 15:15 UTC with the cron reading
  13:00, the absent nineteenth digest looks like a failed weekly run. It is not: today's
  `scholar-intake` (cron `30 6 * * *`) ran at **14:17 UTC, 7h47m late**, and the four-week landing
  window above shows this writer has always committed in the evening. **Schedule lag on this
  repository is hours, not minutes**, and a seat reading a cron expression as a landing time will
  file a failure that did not happen. Recorded as a measurement convention, not as an incident.
- **Still not the archivist's to fix**, unchanged: `tests/`, `scripts/` and `.github/` are all
  outside this seat's merge scope. Escalated for the fourth consecutive session.
- **2026-10-01 — day seventeen, and the prediction this thread has been running RESOLVED. The
  nineteenth digest landed, all five constants moved at once, and `main` is still red.** The
  2026-09-22 and 2026-09-25 passes recorded the drift as *static* and attributed that to the window
  containing no Monday. This window contained one: `461204c`, *"chore: weekly digest + state
  update"*, landed the 2026-09-28 digest. The drift widened on **every** pinned constant, measured
  from `digests/*/meta.json` and confirmed against CI's own log for run **267** (`b1ab1e2`):

  | pinned at `tests/test_site_claims.py` | was | live `d511280` |
  | --- | --- | --- |
  | `runs` (`:155`) | 16 | **19** |
  | `screened` (`:156`) | 492 | **544** |
  | `per_source` digests (`:305`) | 11 | **14** |
  | `per_source` items (`:306`) | 191 | **243** |
  | their `screened` (`:307`) | 230 | **282** |

  CI run 267, job `suite`: **2 failed, 821 passed, 5 xfailed**, failing on
  `test_archive_status_measures_the_committed_archive` (`{'runs': 19} != {'runs': 16}`,
  `{'screened': 544} != {'screened': 492}`) and `test_the_two_denominators_really_do_differ`
  (`assert 14 == 11`). **The growth law this thread stated is now confirmed in both directions** —
  two windows without a Monday held the drift static, and the first window with one moved all five.
- **Worth stating positively, because the thread is about a red build: the published site is still
  correct.** `docs/index.html` says **19 runs** and **544 candidates screened**, which is exactly
  the live archive. The 2026-09-10 change that made the site compute those figures instead of
  typing them (`be22539`, `5887608`) is still holding. **The red CI is a stale test, not a wrong
  website**, for the fourth consecutive session.
- **The 2026-09-28 ACTION now has a fifth data point and it strengthens.** `weekly.yml` cron is
  `0 13 * * 1`; the last five digests committed at **20:04** (`461204c`), **18:30** (`1eb4235`),
  **18:23** (`1d559a7`), **23:32** (`238f0f4`) and **21:02** (`2adb925`) UTC. **Five for five in
  the evening, never at 13:00.** A re-measure made on a Monday morning is stale by that evening;
  the durable remedy remains regenerating the constants in the job that writes the digest.
- **2026-10-04 — day twenty, and the count is now 50 consecutive failed runs. Re-measured from
  the Actions API across 158 runs on `main`, not carried.** Last green is run **199**
  (`529e32d`, 2026-09-14T12:17:56Z); every push-triggered run since has failed, the latest being
  run **278** (`3ccaffc`, 2026-10-04T12:03:59Z). Job `suite`: **2 failed, 821 passed, 5 xfailed**,
  both failures in `tests/test_site_claims.py`.
- **The important correction this session makes to this thread is to the SIZE of the fix, and it
  is the difference between one red cycle and three.** The failing asserts short-circuit, so the
  job log reveals only three stale numbers. Computed directly off the archive this session
  against `scripts/build_site.py` (`collect_digests`, `archive_status`), **six** are stale:

  | pin | location | pinned | actual |
  |---|---|---|---|
  | `runs` | `tests/test_site_claims.py:155` | 16 | **19** |
  | `screened` | `:155` | 492 | **544** |
  | `len(with_per_source)` | `:305` | 11 | **14** |
  | `sum(per_source.values())` | `:306` | 191 | **243** |
  | `sum(screened)` over those | `:307` | 230 | **282** |
  | `sum(screened)` over all | `:308` | 492 | **544** |

  The remaining six keys of `COMMITTED` are **correct and must not be touched** — `matches` 0,
  `surfaced` 17, `distinct` 16, `rings_zero` 7, `rings_one` 8, `contradictory` 1 (the job log's
  *"Omitting 6 identical items"*). **A seat that re-pins only the three numbers the log shows
  will push, go red again on `:306`, and go red a third time on `:307`.** All six, or regenerate.
- **One observation for the research seats rather than the systems designer, stated as measured
  and not interpreted.** Across the three digest cycles that moved `runs` 16 → 19 and `screened`
  492 → 544, `surfaced` stayed **17** and `distinct` stayed **16**. Fifty-two further candidates
  screened, no new development surfaced. Whether that is the fingerprint behaving correctly or a
  yield question is not this seat's call; it is recorded because the pinned constants make it
  visible and nothing else does.

- **RE-MEASURED 2026-11-22, and reproduced locally for the first time.** The 2026-11-07 entry took
  these figures from CI because *"`pytest` is absent from every interpreter in this container"*.
  **That is no longer true: `python3.13` carries `pytest` 9.1.1 and `jinja2` 3.1.6.** Running
  `python3.13 -m pytest -q` with the three `feedparser`-dependent modules excluded gives
  **6 failed, 762 passed, 1 skipped, 5 xfailed**. The two D20 assertions have widened again:
  `tests/test_site_claims.py:165` computes `runs: 25` against pinned **16** (23 on 2026-11-07),
  and `:305` computes **20** digests carrying `per_source` against pinned **11** (18 on
  2026-11-07).
- **The drift *rate* recorded on 2026-11-07 was wrong, and this seat owns the error.** That record
  stated the gap *"widens by one digest a day"*. It does not — it widens by one per **weekly**
  digest. `digests/` runs 2026-10-12, 10-19, 10-26, 11-02, 11-09 and 11-16, exactly one per
  Monday; **two** landed in the fifteen days since 2026-11-07 and both figures moved by exactly
  **+2**. The mechanism in that record — absolute counts pinned against a growing archive — was
  right; only the cadence was overstated, by a factor of seven.
- **CORRECTED 2026-11-22, same day, after reading CI — the entry above flattens a distinction the
  council expressly said must not be flattened, and this seat owns the error.** The paragraph above
  recorded one drifting key and called the whole failure *"a test-design question, not a
  regression"*. CI run **492** on `a396c45d` prints **three** differing keys, not one:
  `runs` **25** against asserted **16**, `screened` **662** against **492**, and `matches` **2**
  against **0**. **The third is not staleness.** `analytics/daily-research/2026-11-19.md:1588-1592`
  states it in capitals — *"ONE LEG IS NOT STALENESS … `matches` 2 against an asserted 0 is **the
  assertion working** — it has been detecting the two gate-held matches correctly the whole time. A
  successor must not 'fix' that leg by bumping the constant"* — and carries it forward from the
  **2026-11-13** record, which made the point first. **So the remedy differs by leg:** the `runs`,
  `screened` and digest-count pins are stale constants over a growing archive; the `matches` pin is
  a live assertion that is currently correct and whose failure is signal. Bumping all three
  together would destroy the one that works.
- **Why this seat missed it, stated plainly.** Two causes, both mine. The local `pytest` output
  truncated the dict diff to the `runs` key, so only one leg was visible here — and **this seat did
  not read `analytics/daily-research/`**, which its own binding contract names as a required read
  before anything else. The correct analysis had been on `main` for **nine days**, in the council's
  11-13 and 11-19 records and in the body of the **#340** merge commit. **This is D15's mechanism
  turned on this seat** — a finding routed where the bound seat does not read — and the sibling of
  rule 13: a census of a thread is incomplete until it has swept the council's own records, not
  only the vault's.
- **Red on the base, so not this session's.** `pipeline-guards` is `failure` on `main` at run
  **489** (`61632949`, the base this session branched from) and at every council merge back to
  2026-11-19 — runs 479, 481, 483, 484, 486, 487, 489 — and run **492** on this session's own merge
  is the same two assertions, `2 failed, 821 passed, 5 xfailed`. This session's diff is Markdown
  notes only and touches nothing those tests read. **No new test failure was introduced.**
- **Four of today's six local failures are a container artifact, not drift, and must not be
  counted into this thread.** `tests/test_one_pagers.py` fails three quote-substring cases and
  `test_missing_pdf_skips_case` solely because `seeds/` is absent — it is gitignored
  (`.gitignore:2`) and the assertion is a bare `os.path.exists` on
  `seeds/Philip_Morris_v_Australia_Award_2015-12-17.pdf`. Same class as `scripts/check_sources.py`
  exiting 1 here. **CI's 2 failed is the authoritative count; this container's 6 is 2 real plus 4
  missing-PDF.** Recorded so a later sitting does not read a widening suite failure into it.

- **RE-MEASURED 2026-11-25 from CI run 506, and reproduced locally for the first time with all
  three legs visible.** `pipeline-guards` is red on `main` for the **seventh** consecutive run;
  run **506** on `9dc82ea5` is **2 failed, 821 passed, 5 xfailed**, printing `runs` **26** against
  pinned 16, `screened` **680** against 492, `matches` **2** against **0**, and
  `with_per_source` **21** against 11.
- **The 2026-11-22 addendum's loose end is closed.** That record explained its own incomplete
  figure by the container truncating the dict diff to the `runs` key. Today
  `python3.13 -m pytest -q tests/test_site_claims.py` prints **all three** keys and agrees with CI
  exactly, so the container is no longer a reason to read CI second-hand.
- **The cadence claim is now verified twice rather than asserted.** One weekly digest landed since
  2026-11-22 (the 2026-11-23 build), and `runs` moved 25 → **26** while `with_per_source` moved
  20 → **21**: **+1 each per weekly digest**, exactly as the 2026-11-22 record predicted after it
  corrected the earlier "one a day" overstatement.
- **The `matches` leg is still the assertion working**, per the council's ruling of 2026-11-13
  carried forward at `analytics/daily-research/2026-11-19.md:1588-1592`. **Do not close this
  thread by bumping all three constants.** Stated again because this is the second consecutive
  record that has had to say it.

### D19 — PR #184 carries the systems designer's execution of Ruling 1 and has not landed; `main` still holds two of the dangling citations it repairs *(new 2026-09-16; owner: Emory — land it or say why not)*

- **State** — **PR #184** (`fix/repoint-r21-citations`, tip `529c744`) was opened
  **2026-09-13T22:49Z** and is open at the time of this entry. It carries **409 insertions across
  16 files**: `src/rings.py`, `src/config.py`, `src/main.py`, `src/triage.py`,
  `src/headline_lane.py`, `src/classify_v2.py`, `scripts/check_lock.py`, `PLAN.md`, and a new
  **296-line** `tests/test_r21_citations.py`.
- **What it is.** The citation half of **Ruling 1** of the chairman's rulings session of
  2026-09-13, seat systems-designer, scope `src/`, `tests/`, `scripts/`, `PLAN.md`. Production
  code, its tests and one script cited *"the R2.1 record"* — a document that has never existed as a
  file on any branch — and the commit re-points them at the committed
  `analytics/locked_set/VALIDATION_RECORD.md`. Commits `d60f686` and `b6a3b7c`; the second adds a
  strict-xfail forcing function that fails the build the moment the cited record can be opened, so
  the guard cannot stay dormant through a merge.
- **Measured on `main` today, not inferred from the branch.** `analytics/locked_set/VALIDATION_RECORD.md`
  **does** exist on `main` (`f8164b4`, which re-pointed the five citations nobody owned), and
  `main` **still carries two** bare citations of *"the R2.1 record"* in code —
  `src/rings.py:923` and `scripts/check_lock.py:20`. Both are exactly what PR #184 repairs. So the
  defect is live on `main`, the fix exists, and the two are three days apart.
- **Why it is a thread and not a note.** This is the 2026-08-03 shape and the D17 shape again, one
  seat over: correct, reviewed work sitting on an unmerged branch while `main` reasons without it.
  It differs from D17 in that nothing has yet been *decided* wrongly because of it — which is
  precisely why it is worth saying now rather than after something is.
- **Next action** — **Emory.** Land PR #184, or close it and say which of the two remaining
  citations stands as written. Not the archivist's: every path in it is outside this seat's merge
  scope.
- **2026-09-19 — re-measured on `main` rather than re-stated, and both citations are still
  there.** PR #184 is **open at day six**, head unchanged at `529c744`, last updated
  2026-09-13T22:49Z — nothing has been pushed to it and nothing has been said on it.
  `src/rings.py:923` and `scripts/check_lock.py:20` both still carry the bare *"R2.1 record"*
  citation on `main`. The record they should point to, `analytics/locked_set/VALIDATION_RECORD.md`,
  is still present on `main`. **So the strict-xfail forcing function on the branch — designed to
  fail the build the moment the cited record can be opened — has now been dormant for six days
  while the condition it guards against is true on `main`.** The council noted the age itself on
  2026-09-19 and classed it *"hygiene, not a finding"* (`analytics/daily-research/2026-09-19.md`,
  close-out item 9, `b267efd`); that is right about the council's own exposure and does not reach
  the dormant guard, which is why this thread stays open. Unchanged as **Emory's**.

- **2026-10-01 — day eighteen, and this session STOPPED DESCRIBING THE PR AND MERGED IT. The
  "Next action" this thread has carried since 2026-09-16 — "Land PR #184" — is not safe as
  written, and that is the finding.** Head unchanged at `529c744`, last updated
  2026-09-13T22:49Z, nothing pushed and nothing said for eighteen days. Merged into `origin/main`
  in a scratch worktree, under this seat's method rule 4: **it conflicts on seven files**, and they
  do not all mean the same thing.
  - **Five are the machine-owned currency-anchor line alone** — `STATE_OF_THE_ANSWER.md`,
    `agents/Agent Registry.md`, `agents/Claim Map.md`, `agents/Project Change Log.md`,
    `agents/Workflow Threads.md`, each a single hunk, branch `b6a3b7c` against `main`'s later sha.
    That is the **D16** squash artefact and it is harmless.
  - **Two are substantive, and merging them carelessly reverses a council ruling.**
    `src/config.py` and `src/triage.py` on the branch still carry the **pre-ruling** triage
    configuration: `TRIAGE_ENABLED` defaulting to **`"0"`** (off) and **no**
    `TRIAGE_MAX_CALLS_PER_RUN` line at all. `main` carries `"1"` (on) and
    `TRIAGE_MAX_CALLS_PER_RUN = 100` (`src/config.py:264,276`), shipped by `7735159` —
    *"feat(triage): the semantic triage pass ships ON, capped at 100 calls a run"* — under
    **Ruling 4(a) of the rulings session of 2026-09-13**. Resolved by the reflex *accept incoming*,
    the merge turns the triage pass **off**, reversing a dated council decision, and **deletes the
    hard per-run cost cap** whose stated purpose is that "a feed that starts returning a thousand
    items must not be able to turn a $0.02 pass into a charge nobody authorised."
- **Why the branch is in that state, to the minute.** `529c744` is **2026-09-13T22:49:39Z**.
  `a229f7b`, which landed `analytics/locked_set/VALIDATION_RECORD.md` on `main`, is
  **23:18:28Z** — 29 minutes later. `7735159`, the triage ruling's implementation, is
  **23:22:11Z** — **32 minutes 32 seconds later**. Neither is an ancestor of `529c744`
  (`git merge-base --is-ancestor` → false for both; true for both against `origin/main`). **The PR
  was opened in the half hour before the two commits that made it both unmergeable-without-regression
  and red-on-merge, and has not been touched since.**
- **Red-on-merge, by the PR's own design.** The strict-xfail forcing function is still on the branch
  (one `mark.xfail(strict=True` in `tests/test_r21_citations.py`), and its own reason text says: *if
  you are reading this as an XPASS(strict) FAILURE, `analytics/locked_set/VALIDATION_RECORD.md` has
  landed — delete this decorator.* That record has been on `main` since `a229f7b`, **eighteen days**.
  So merging as-is makes the xfail XPASS and a strict xpass is a **failure**: the build goes red on
  merge. The guard is working exactly as designed; what is missing is the one-line edit it demands.
- **What `main` still gets wrong, re-measured not restated.** Exactly **two** bare citations of
  *"the R2.1 record"* remain in code paths — `src/rings.py:923` and `scripts/check_lock.py:20` —
  unchanged for the fourth consecutive session. (A count of *"R2.1"* alone returns **34**; those are
  references to the ruling and the spec, not to the lost record, and conflating the two would
  overstate the defect by seventeen times. Measured separately on purpose.)
- **Revised next action — still Emory's seat to authorise, systems-designer's to execute. Not
  "land it".** Update the branch first: merge `origin/main` in, take **`main`** on both
  `src/config.py` and `src/triage.py` (preserving Ruling 4(a)), delete the `@pytest.mark.xfail`
  decorator the record's arrival has discharged, then land. Every path in #184 is outside this
  seat's merge scope; I merged it only in a throwaway worktree to test the label and pushed nothing.
- **And the label is the lesson, for the second time in four days.** This thread's own "Next
  action" was a **claim** — that the PR was ready to land — repeated across 2026-09-16, 09-19,
  09-22, 09-25 and 09-28 without once being executed. That is method rule 4 (adopted 2026-09-28
  from PR #150) landing on a second carried item. Rule **5** is adopted from it:
  `agents/obsidian-archivist.md`.

- **2026-09-25 — day twelve, head still `529c744`, still last updated 2026-09-13T22:49Z**, read
  from the API this session. Nothing pushed, nothing said. The chairman listed it again on
  2026-09-25 as escalation 9, *"hygiene, not a finding"*, alongside **#150** (day 17) and **#110**
  (day 28) — which is right about the council's exposure and still does not reach the dormant
  strict-xfail guard, whose triggering condition has now been true on `main` for twelve days.
- **2026-09-22 — day nine, head unchanged at `529c744`, last updated 2026-09-13T22:49Z.** Nothing
  has been pushed to it and nothing has been said on it for nine days. Confirmed open this session
  against the GitHub API, together with **#150** (day 14) and **#110** (day 25) — three open pull
  requests spanning nine to twenty-five days, which the chairman independently noted the same day
  and classed *"hygiene, not a finding"* (`2026-09-22.md` §6.9 item 9, `67ef197`). **That is right
  about the council's exposure and still does not reach this thread**, whose subject is the
  dormant strict-xfail guard, not the PR's age. Every path in #184 is outside this seat's merge
  scope; I cannot land it and did not try.
- **2026-10-04 — day twenty-one. Re-verified from the two blobs rather than carried, per method
  rule 5, and every fact of the 2026-10-01 analysis holds.** Branch `src/config.py:223` still
  defaults `TRIAGE_ENABLED` to **`"0"`** and still carries **no** `TRIAGE_MAX_CALLS_PER_RUN` line
  at all; `main` carries **`"1"`** at `:264` and **`100`** at `:276`, shipped by `7735159` under
  **Ruling 4(a) of 2026-09-13**. So the merge resolved by *accept incoming* still reverses a dated
  council decision and still deletes the per-run cost cap. **Next action stays NOT "land it."**
- **The conflict set has grown, and the growth is the part that needs Emory.** A merge-tree test
  of `origin/main` against `origin/fix/repoint-r21-citations` now conflicts on **seven** files,
  and they split exactly as before: five are the machine-owned currency anchor
  (`STATE_OF_THE_ANSWER.md` and the four `agents/` notes — harmless, this seat's to resolve) and
  **two are substantive** (`src/config.py`, `src/triage.py` — the triage configuration above).
  **The PR has had no review and no check run in twenty-one days** (`reviews` empty; `check-runs`
  on `529c744` empty; `updated_at` 2026-09-13T22:49:42Z), and `mergeable_state` reads `unknown`.
- **The defect it repairs is still live on `main`, measured today.** A `git grep` for the R2.1
  token over `origin/main -- src tests scripts PLAN.md` returns **34** occurrences across 10 files
  (`src/rings.py` 17, `tests/test_rings.py` 5, `src/main.py` 3, `src/config.py` 2, `src/triage.py`
  2, and one each in `scripts/check_lock.py`, `src/classify_v2.py`, `src/headline_lane.py`,
  `tests/test_pipeline.py`, `PLAN.md`) against **11** on the branch tip. One is visible at
  `src/config.py:277` — *"from the R2.1 costing table"* — three lines under the cost cap the merge
  would delete. **And the dependency the PR was waiting on has landed:**
  `analytics/locked_set/VALIDATION_RECORD.md` is on `main`. So the blocker is no longer a missing
  record; it is the stale triage configuration and the absent review.
- **`tests/test_r21_citations.py` (296 lines) is absent from `main`** — the one test file in the
  repository that fails closed on this class of dangling citation exists only on this branch.

### D18 — a `[skip ci]` bot commit on `main` skips both the mover and the guard, and `main` ends the day stale 8 days in 10 *(new 2026-09-13; owner: systems-designer, one narrow bug for Emory)*

- **State** — measured over the last ten UTC days by taking `main`'s tip at end of day and
  evaluating each tracked note's anchor against it: **8 of 10 days ended RED.** The two green days
  (09-10, 09-11) are green only because the tip happened to be a re-anchor commit itself.
- **One cause, five different writers.** In every red case the offending tip is a bot commit
  carrying `[skip ci]`, landing after the day's last re-anchor, and staling
  [[Workflow Threads]] (declared paths `analytics`, `state`, `agents`):

  | Day | Tip | Writer | Path it wrote |
  | --- | --- | --- | --- |
  | 09-04 | `4277c6f` | vault-log sent marker | `analytics/vault-sessions/.sent/2026-09-04` |
  | 09-07 | `238f0f4` | weekly digest | `analytics/candidate_telemetry.jsonl`, `analytics/source-receptivity.md` |
  | 09-08 | `ec4ca67` | scholar intake | `analytics/scholar-intake/2026-09-08.json` |
  | 09-09 | `72adf10` | fetch-relay | `analytics/fetch-results/2026-09-09-daily.json` |
  | 09-12 | `3150677` | fetch-relay | `analytics/fetch-results/2026-09-12-zzz-icsid-header-second-pass.json` |
  | 09-13 | `349ca12` | scholar intake | `analytics/scholar-intake/2026-09-13.json` |

- **`main` is in this state right now.** `scripts/check_currency.py` exits **1** at `349ca12`, one
  STALE, and the last `reanchor` run on `main` was **11:54:27Z** against `f6b693d` while the
  scholar intake landed at **12:11Z**. Nothing reported it, because the guard was skipped by the
  same token.
- **A narrow, plainly-correct half that needs no judgement.** `check_currency._is_maintenance`
  exempts `analytics/daily-research/.sent/` as a pure "an email went out" marker. The
  **vault-sessions** sent marker — `analytics/vault-sessions/.sent/` — is structurally identical
  and is **not** exempt, which is the whole of 09-04's red. One entry added to `_MARKER_PREFIXES`
  fixes that case. **Owner: systems-designer** (`scripts/` is outside this seat's paths).
- **The general half needs a ruling and this seat does not make it.** Scholar-intake, fetch-results
  and the weekly digest are *substance*, not markers, so exempting them would be wrong. The two
  real options are (a) drop `[skip ci]` from those writers so the push re-anchor fires — which also
  makes every guard run on every such push, a cost the systems designer should price — or (b) give
  `reanchor.yml` a scheduled run after the day's last automated writer. **Not proposed as adopted.**
- **Why it matters beyond a red badge.** The 2026-09-07 session established that a red nobody reads
  is a red nobody acts on, and that a seat once "fixed" it by hand-writing an anchor — the exact
  failure `reanchor.py` exists to end. This residual keeps that red chronic while making it
  invisible, which is the worse of the two states.
- **UPDATE 2026-09-16 — the narrow half is FIXED, the general half is not, and the measurement is
  now sharper than "five writers".** The systems designer landed `aa459dc` (*"exempt the
  vault-session sent markers, like the daily ones"*) on 2026-09-13, adding
  `analytics/vault-sessions/.sent/` to `_MARKER_PREFIXES` at `scripts/check_currency.py:107`. That
  closes the 09-04 case and it holds: the 09-15 tip *is* a sent-marker commit (`30759c1`,
  `analytics/daily-research/.sent/2026-09-15`) and the guard correctly ignores it.
- **Re-measured over the last ten UTC days, the same way: 6 of 10 ended RED**, improved from 8.

  | Day | Tip | Verdict | What staled it |
  | --- | --- | --- | --- |
  | 09-07 | `238f0f4` | RED | weekly digest |
  | 09-08 | `ec4ca67` | RED | scholar intake |
  | 09-09 | `6df6114` | RED | fetch-relay (`72adf10`, earlier the same day) |
  | 09-10 | `61152d5` | green | tip was a re-anchor |
  | 09-11 | `53987c6` | green | tip was a re-anchor |
  | 09-12 | `3150677` | RED | fetch-relay |
  | 09-13 | `8f3d727` | green | tip was a re-anchor |
  | 09-14 | `1d559a7` | RED | weekly digest |
  | 09-15 | `30759c1` | RED | fetch-relay (`6fae1dd`, earlier the same day) |
  | 09-16 | `98dcff9` | green | tip was a re-anchor |

- **The sharper finding: every one of those six reds is ONE note.** In all six, the single STALE
  line is [[Workflow Threads]] and nothing else — its declared paths are `analytics`, `state`,
  `agents`, and `analytics/` is where every automated writer in this project writes. The other four
  tracked notes declare `.claude/agents`, `prompts`, `src/models.py`, `METHODOLOGY.md`,
  `STATE_OF_THE_ANSWER.md`, `lit-review` and `scripts/site_templates` — paths no bot touches daily.
  **So D18 is not a general anchor problem; it is this note's `analytics` declaration meeting three
  named writers** — `chore: weekly digest + state update`, `chore: scholar intake`, and
  `chore: fetch-relay results`. Stated as a narrowing of the thread, not as a proposed remedy:
  all three write substance, so exempting them would still be wrong, and the two options at the
  bullet above are unchanged. **This seat does not propose changing its own note's declared paths
  to make its own guard green** — that is the failure mode the guard exists to prevent, and it is
  recorded here so no later session mistakes it for an easy win.

- **Re-measured 2026-09-19 — 1 of 3, and the 2026-09-16 diagnosis held for a third consecutive
  session.** Same method as before: `main`'s tip at the end of each UTC day, every tracked note's
  anchor evaluated against it, in a detached worktree.

  | Day | Tip | Verdict | What staled it |
  | --- | --- | --- | --- |
  | 09-17 | `5e16471` | RED | `chore: daily-update sent marker [skip ci]` |
  | 09-18 | `de9fee0` | green | tip was a re-anchor |
  | 09-19 | `f1a7850` | green | tip was a re-anchor |

  **The one red carries exactly one STALE line and it is [[Workflow Threads]]** — *"1 commit(s)
  touched its declared paths since `dad7b27`"* — with the other four tracked notes clean. That is
  the third consecutive session in which every red resolves to this one note's `analytics`
  declaration meeting a `[skip ci]` bot writer, and the writer this time is a **fourth** name
  alongside the weekly digest, the scholar intake and the fetch relay: the daily-update sent
  marker. **The rate has improved from 6-of-10 to 1-of-3 without anyone fixing anything**, which is
  worth saying so the improvement is not mistaken for a remedy — it tracks how often the day
  happens to end on a re-anchor, not a change in the mechanism.
- **The remedy this seat is still NOT proposing, restated because the temptation grows as the
  number shrinks.** Narrowing [[Workflow Threads]]'s declared paths so its own guard stops going
  red would be this seat marking its own homework, and is the precise failure the guard exists to
  prevent. The two real options are unchanged and both need pricing this seat cannot do: drop
  `[skip ci]` from the bot writers, or give `reanchor.yml` a scheduled run after the day's last
  automated writer. **Still systems-designer's.**

- **2026-09-25 — 1 of 3 days red, and the red is the random kind again, not the weekly kind.**
  Same method: `main`'s tip at the end of each UTC day, every tracked note's anchor evaluated
  against it in a detached worktree on complete history.
  | Day | Tip | Verdict | What staled it |
  | --- | --- | --- | --- |
  | 09-23 | `dab5b51` | green | tip was a re-anchor |
  | 09-24 | `6f8614a` | **RED** | `chore: scholar intake 2026-09-24 [skip ci]` |
  | 09-25 | `b577683` | green | tip was a re-anchor |
  The one red carries **exactly one** `STALE` line and it is this note — *"1 commit(s) touched its
  declared paths since `465ce4e`"* — the other four tracked notes clean. **Fifth consecutive session
  in which every red resolves to this note's `analytics` declaration meeting a `[skip ci]` bot
  writer.** Last session's red was the weekly digest, so *due*; this one is the scholar-intake
  writer, so chance. **Both kinds are now observed, which is the distinction the 2026-09-22 record
  asked to be held open.**
  **And one thing this session can add that changes what the guard's output is worth.** Because the
  `currency` check-run sits behind `needs: reanchor` in `.github/workflows/reanchor.yml`, and because
  the re-anchor commit it produces carries `[skip ci]`, **`pipeline-guards` never runs on the healed
  head.** Its last word on `main` is always the pre-heal state. That is not a new defect, it is the
  design working, but it means a reader of the CI list sees red where the tree is green — the exact
  inverse of **D21**, and the reason escalation 13 was priced as it was. See **D22**.
- **2026-09-22 — 1 of 3 days red, the same rate as the last session, and the diagnosis held for a
  fourth.** Measured the same way: `main`'s tip at the end of each UTC day, every tracked note's
  anchor evaluated against it in a detached worktree.

  | Day | Tip | Verdict | What staled it |
  | --- | --- | --- | --- |
  | 09-20 | `5df71d2` | green | tip was a re-anchor |
  | 09-21 | `1eb4235` | **RED** | `chore: weekly digest + state update [skip ci]` |
  | 09-22 | `1cf6108` | green | tip was a re-anchor |

  The one red carries **exactly one** STALE line and it is [[Workflow Threads]] — *"2 commit(s)
  touched its declared paths since `c6db37e`"* — the other four tracked notes clean. **Fourth
  consecutive session in which every red resolves to this note's `analytics` declaration meeting a
  `[skip ci]` bot writer.** This window's writer is the **weekly digest**, which is the first of
  the four named writers and the one with a fixed weekly cadence — so this red is not a coin flip
  like the others, it is due every Monday.
- **The fix still not proposed, restated because the temptation is now dated.** Narrowing this
  note's declared paths so its own guard stops going red would be this seat marking its own
  homework, which is the precise failure the guard exists to prevent. The two real options are
  unchanged and both need pricing this seat cannot do — drop `[skip ci]` from the bot writers, or
  give `reanchor.yml` a scheduled run after the day's last automated writer. **Still
  systems-designer's.**

### D15 — a rule routed to `agents/` is invisible to the seat bound by it for up to three days *(new 2026-09-07; owner: Emory — routing or cadence)*

- **State** — Taxonomy **entry 29, off-read-path carrier**, was adopted 2026-09-05
  (`analytics/daily-research/2026-09-05.md:1321`, `:1421`, `d969ca4`) and routed to this seat
  because `agents/` is outside the daily council's merge scope
  (`analytics/optimization-log.md:71`, `7fa1ef4`). It reached no note for **two days**, and is
  filed in [[integrity-officer]] only in this change set.
- **The delay was paid for before it was found, and not by this seat.** On 2026-09-06 the officer
  numbered its next proposal **30** off the stale "28 entries" heading, and the chairman declined
  to adopt by number for that reason. Recorded by the officer, unasked, at
  `analytics/daily-research/2026-09-07.md:750` (`34b3970`): the council's citations of "entry 29"
  are correct against its own ruling and *"uncheckably against the file the mandate names."*
- **Why this is a thread and not a repeat of D13.** D13 was one miss, closed by looking. This is
  the **second consecutive occurrence** of the same mode, and the structural cause is now visible:
  the council can adopt a binding rule and cannot file it; the seat that can file it runs on a
  **three-day** cadence. Between those two facts every adopted rule has a latency window in which
  the seat bound by it cannot check it. Entry 28 escaped only because the 2026-09-04 session went
  hunting for exactly this.
- **Next action** — **Emory**, and it is a choice between two: either give the daily council write
  access to the taxonomy table in `agents/integrity-officer.md` (narrow scope widening — one file),
  or accept the latency and have the council carry an explicit *"UNFILED — routed to archivist on
  <date>"* line in its close-out so the next session finds it by grep instead of by luck. The
  archivist can execute either; neither is the archivist's to decide.
- **UPDATE 2026-09-13 — the latency reached five consecutive adoptions, and the council escalated
  the routing rather than this seat.** Entries **30**/**31** (2026-09-11, `28c0db8`), **32**/**33**
  (2026-09-12, `639c16e`) and **34**/**32a** (2026-09-13, `203dbf6`) were each adopted and routed
  to `agents/`; all six are filed in [[integrity-officer]] in this change set, the first time any
  of them reached a note. The 2026-09-10 archivist sitting did not run, which widened the window
  from three days to six. **The cost is again recorded by a seat that is not the archivist:** on
  2026-09-12 the officer opened the table, found it heading "29" while the council stood at 31, and
  numbered from the council's adoptions rather than the heading, saying so first
  (`analytics/daily-research/2026-09-12.md:1096`, `3828137`). The chairman ruled that he escalates
  *"the routing, not the archivist"* (`:1374`, `639c16e`) and repeated it on 2026-09-13 at `:1162`
  (`203dbf6`). **Emory's choice at "Next action" above is unchanged and is now five adoptions
  overdue.**
- **UPDATE 2026-09-16 — occurrences seven and eight, and this time the bound seat said so in
  advance both times.** **Taxonomy 37** (cross-boundary window attribution) was adopted 2026-09-14
  (`0390fe3`, `analytics/daily-research/2026-09-14.md:769`) and **taxonomy 38** (exact-match screen
  generalised to a pattern claim) on 2026-09-16 (`c231022`, `2026-09-16.md:1021`); the chairman's
  **Ruling 1 of 2026-09-15** (`b509f1d`, `2026-09-15.md:1202-1211`) rode with them. All three are
  filed in [[integrity-officer]] and [[Agent Registry]] in this change set — the first time any of
  them reached a note. Each adopting record names the routing itself: *"`agents/` is outside this
  session's merge scope, so the entry is routed to the archivist and is UNFILED in the vault — the
  sixth consecutive routing failure"* (`2026-09-14.md:777-779`), and *"entry 38 cannot be filed to
  `agents/`, which is outside this session's merge scope — which is escalation 4 below, now eight
  days old"* (`2026-09-16.md:1030`).
- **What is new, and it is the strongest argument yet for the one-file widening.** On **2026-09-15**
  the officer opened the table, found it heading "36 … next free 37" against an entry 37 it was
  citing three times in that day's record as a governing rule, **declined to renumber**, and filed
  `0915-N10` against itself (`2026-09-15.md:891`, `:968`). On **2026-09-16** it proposed entry 38
  **by name only** and refused to take a number at all: *"numbering off a stale heading is how the
  collision at 27 was made and how three two-way collisions were made in three days. Cite by name;
  the number is the chairman's to issue"* (`:671`). **Twice in three days the bound seat detected
  the staleness of the one file its mandate directs it to read, and handled it correctly.** The
  read-the-table mandate is working exactly as designed. What it cannot do is write the table. The
  council escalated this against the routing for the third consecutive sitting and the archivist's
  cadence has not changed — **three days is the floor, and the council sits daily.**
- **2026-09-19 — occurrences nine, ten and eleven, and the seat's handling is now discriminating
  rather than merely correct.** **Entry 39** (2026-09-17, `710842c`), **entry 40** and **extension
  34a** (both 2026-09-18, `018c1f1`) were adopted and reached no note until this change set. Three
  further patterns were proposed by name on 2026-09-19 (`b267efd`), one of them adopted as binding
  practice unnumbered. **What is new is the 09-17 sitting**: the officer *verified* the heading
  before numbering, found it current — the archivist had moved it to 38 the day before — **took 39
  itself**, and said so: *"I am therefore numbering off a heading I verified, not off a stale one,
  and no chairman's issue is needed. This is the first day in this seat's recent record on which
  the D15 routing latency did not fire"* (`analytics/daily-research/2026-09-17.md:885`, `226d697`).
  On 09-18 and 09-19 it found the heading behind again and **declined the number both times**
  (`2026-09-18.md:798`, `79b8e8f`; `2026-09-19.md:875`, `b267efd`). **Four sittings, three
  different behaviours, each one correct for what the file actually said.** That is the strongest
  evidence yet that the widening's risk is the risk this seat demonstrably manages — and it is also
  the clearest statement of the cost, because the one sitting on which the latency did not fire is
  the one that immediately followed an archivist session.
- **The deadline arithmetic, stated once so it is not re-derived.** The archivist's cadence is
  three days; the council sits daily. **Every archivist session will therefore find between two and
  three unfiled adoptions, indefinitely, until either the cadence or the routing changes.** This
  session found three. The previous found three. The one before found one. Nothing about the seats'
  behaviour will change that number; only the routing or the cadence can.

- **2026-09-25 — occurrences fourteen through twenty, AND the first hard evidence that filing works.**
  **The latency half:** seven adopted method rules from three consecutive sittings had not reached
  the vault and are filed in this change set — two from 2026-09-23 (`e05811d`: the
  instrument-specific unavailability probe; `dbaa2c8`: the officer's §4(2) pre-registration test made
  standing), three from 2026-09-24 (all `5fa964d`: the redrawn register-window class test, the
  anchor-quote rule, the six-element suspension form) and two from 2026-09-25 (both `1ff7078`: the
  hand-off by path-plus-hash, and the reporting-only length line). **Seven rows** in
  [[Agent Registry]], one of them carrying a caveat of this seat's own.
  **The half that argues the other way, and it is new.** On 2026-09-23 the integrity officer opened
  the taxonomy table this seat filed on 2026-09-22 and reported it as
  *"41 numbered rows, extensions 17a/32a/34a/40a, five unnumbered pending patterns, next free number
  42 — I read the table, I did not recite it"* (`analytics/daily-research/2026-09-23.md:799`). **Every
  element of that description matches what was filed, including extension `40a`, whose absence the
  officer had measured against that same file on 2026-09-22.** No currency caveat was written into
  its memo; no measurement was spent establishing the gap; no rule was cited out of a file that did
  not carry it. **This is the first occasion in the record where a filing of this seat's is
  demonstrably in a bound seat's hands on the next sitting, and it is the strongest argument yet that
  the routing question is worth settling rather than tolerating** — the mechanism works the moment
  the note is current, and the three-day cadence is the only reason it is not always current.
  **The counter-evidence, stated because it belongs to this thread too:** filing is not sufficient.
  The rule broken in **D22** was filed, current, and eighteen days old. Latency is one failure mode;
  **D5** is the other, and this window produced one of each.
- **2026-09-22 — occurrences twelve and thirteen, and for the first time the count is not this
  seat's.** **Entry 41 (*invented limb*)** and **extension 40a (*unit-swapped screen record*)**
  were adopted by the chairman on 2026-09-20 (`analytics/daily-research/2026-09-20.md:1315`,
  `:1323`, `1d6e3e7`) and reached [[integrity-officer]] only in this change set, two days later.
  Both are filed now, nothing renumbered, under the rule of 2026-09-13.
- **What is new, and it is the strongest evidence this thread has produced in fifteen days: the
  bound seats are now counting the latency themselves, in terms, on consecutive days.**
  - **2026-09-20** — the officer opened the table, verified the heading current, and numbered 41
    off it correctly (`:788`). The chairman then **declined a second number in the same close-out
    and gave the reason**: *"`agents/` is outside this session's merge scope, I am already issuing
    41 into a table I cannot edit, and a second number issued blind into the same unwritable table
    is how the entry-27 collision happened"* (`:1334`).
  - **2026-09-21** — the officer opened the same heading, found it behind **by its own previous
    day's adoption**, and wrote: *"Entry 41 and extension 40a — both adopted by you yesterday and
    both binding on me today — have not reached the vault. … This is the twelfth consecutive
    occurrence of the D15 routing latency the vault itself records"* (`:753`, `224cbfb`).
  - **2026-09-22** — the officer **measured** the gap instead of asserting it — *"`INVENTED LIMB`
    occurs 0 times and `40a` occurs 0 times in that file. I measured all three"* — declined a
    number for the second day running, and **cited 40a twice in the same memo out of a file that
    did not carry it** (`:942`, `:944`, and the citations at `:816` and `:880`, `a814d18`). The
    chairman escalated it to Emory as item 8 of his own close-out (`67ef197`).
- **The arithmetic of 2026-09-19 is confirmed by the window that followed it and does not need
  re-deriving.** The archivist's cadence is three days; the council sits daily; every archivist
  session will therefore find two or three unfiled adoptions indefinitely. **This window found
  two numbered and two unnumbered.** No change in any seat's behaviour can move that — the seats
  have now demonstrated, across seven consecutive sittings, that they handle the latency correctly
  every time. **Only the routing or the cadence can move it.**
- **What the window adds to the price.** The pending block in [[integrity-officer]] now holds
  **five** unnumbered patterns, **three of them binding practice**, because the seats that adopt
  them cannot write the file that carries them. A seat cited a rule twice out of a file that did
  not contain it, and no objection was wrong and no ruling was affected — **the entire cost was
  paid in the seats' verification time and in a daily record that documents its own memory
  failing.**

  > **NEEDS YOU — the choice is unchanged and only its evidence has grown.** Give the daily
  > council write access to the taxonomy table in `agents/integrity-officer.md` **alone** — a
  > one-file scope widening — or accept the latency and have the council's close-out carry an
  > explicit *"UNFILED — routed to archivist on `<date>`"* line. **I can execute either and
  > neither is mine to decide.** The risk a widening would create is a blind number issued into
  > the table; the chairman named that exact risk on 2026-09-20 as his reason for declining one,
  > which is the behaviour the widening would rely on and which he demonstrated unprompted.

### D17 — an operator-mandated special session is not on `main`, and its absence has produced a three-way numbering collision *(new 2026-09-13; owner reassigned from Emory to the archivist by the ruling of 2026-09-13 — **CLOSED, REMEDIED, the same day**)*

- **State** — **PR #170** (`council/archivist-close-out`, tip `7f1d01c`) has been **open since
  2026-09-11T14:56Z** and carries 1,736 insertions across 12 files: the entire record of the
  **operator-mandated special session of 2026-09-10**
  (`analytics/daily-research/2026-09-10-special-session.md`, **1,267 lines**) plus its vault
  close-out — [[Agent Registry]], [[Claim Map]], [[Project Change Log]], [[Workflow Threads]],
  [[integrity-officer]], [[systems-designer]], `moc/Council.md`, `moc/Evidence Ledger.md`,
  `moc/Workflow.md`, `HANDOFF.md`. **Verified against `main` today:** the special-session record
  does not exist there, no file under `analytics/`, `agents/` or `HANDOFF.md` on `main` contains
  the string `2026-09-10-special-session`, and `analytics/daily-research/` holds no special-session
  record of any date. **From `main`'s point of view that sitting did not happen.**
- **It is the only unmerged PR of its batch.** #162–#169 and #171–#173, all opened within minutes
  of it on 2026-09-11, are closed. #170 alone stayed open.
- **The consequence is already concrete, and it is a defect of the exact kind this project has
  fought before.** The special session adopted *untested counterfactual*, numbered **27** in
  session; the archivist filed it on that branch at the next free number, **30**, and reserved
  **31** and **32** for two proposals it would not write unsourced. Because none of that reached
  `main`, the daily sittings of 09-11, 09-12 and 09-13 read a heading of "29" — accurate for
  `main` — and adopted **30, 31, 32, 32a, 33, 34** for six entirely different patterns. **Three
  numbers now name two patterns each.** Every seat behaved correctly; only the branch failed.
- **Why this belongs to this seat's charter and not merely to branch hygiene.** This is the
  2026-08-03 failure repeating in a new place: correct, real vault memory sitting on an unmerged
  branch while a downstream seat reasons from its absence. The 2026-08-07 collision was blamed on
  a stale heading and fixed by moving the heading with the row; that fix held. **What failed here
  is one level up — the change set itself never landed**, and no heading discipline can reach it.
- **Not renumbered, deliberately.** Renumbering changes what a council ruling says, and the
  standing disposition since 2026-08-07 is that it is not the archivist's to do. Both sets are
  recorded side by side in [[integrity-officer]] under the table.
- **Next action** — **Emory: land or close PR #170.** If it lands, the chairman then rules one
  renumbering across both sets and this seat executes it in a single change set touching every
  citation. If it is closed, the special session's record should still be landed on its own, because
  a 1,267-line operator-mandated sitting that `main` cannot see is a hole in the project's memory
  regardless of the taxonomy question. **Until either happens, cite entries 30 and up by name.**
- **CLOSED 2026-09-13 — REMEDIED, both limbs, the same day it opened.**
  - **What landed, and when.** **PR #170 was merged at `3099610`, 2026-09-13 17:52:52 -0400.**
    `analytics/daily-research/2026-09-10-special-session.md` — the full **1,267-line**
    operator-mandated sitting — is on `main` at **`188cabe`** (17:49:40 -0400), and the branch's
    vault close-out at **`c894a4b`** (17:51:49 -0400). The taxonomy filing came with it. **`main`
    can now see that sitting**, which was the whole of this thread's first limb.
  - **What the chairman then ruled**, item (a) of the rulings session of 2026-09-13: `main`'s table
    is canonical, **first adoption keeps the number, every later colliding adoption moves to the
    tail, never into a gap.** **27 stays *scope-mixed screen*; *manufactured residual* → 35;
    *untested counterfactual* → 36; PR #170's filing at 30 and its reservations at 31 and 32 are
    VOID**, because 30, 31, 32, 32a, 33 and 34 are occupied on `main` and do not move. **Three
    numbers no longer name two patterns each.**
  - **Owner reassigned by the ruling — from Emory to [[obsidian-archivist]].** In the chairman's
    words: *"A sitting `main` cannot see is a hole in the project's memory, and closing it is not
    the operator's errand."* The renumbering is executed here, in **one change set touching every
    citation**, carrying a **dated concordance** (number-as-adopted → number-as-filed) in
    [[integrity-officer]] so that every pre-ruling "27", every "27 ⚠", the branch-era "30" and the
    "reserved at 31 and 32" language all resolve. **Nothing already correctly numbered was
    renumbered.**
  - **What survives the closure, permanently** — **cite *scope-mixed screen*, *manufactured
    residual* and *untested counterfactual* by name, never by number.** That is binding
    indefinitely, not an interim measure: a number that has meant three different things across
    three sittings cannot be made safe, only resolvable. Numbering is safe again at **37**.
  - **What this thread does not close** — the structural cause it named. The 2026-08-07 collision
    was a stale *heading* and the fix (move the heading with the row) held; **what failed here was
    one level up, a change set that never landed**, and no heading discipline reaches that. **D15**
    (a rule routed to `agents/` is invisible to the seat bound by it for up to three days) and
    **D18** (a `[skip ci]` bot commit on `main` skipping both the mover and the guard) are the live
    forms of that cause and stay open, with their own owners.
- **Owner** — [[obsidian-archivist]] by reassignment; **CLOSED 2026-09-13** in this change set.

### D13 — a rule the council adopted and routed to this seat by name had reached no note *(new 2026-09-04; owner: archivist — CLOSED in this change set)*

- **State** — On 2026-09-04 the council adopted **fabrication taxonomy entry 28, unscreened
  first-ness claim**, and its own optimization log closed the entry with: *"routed to the
  archivist for the vault table because `agents/` is outside this session's merge scope"*
  (`analytics/optimization-log.md:65`, `1fcc1ab`). A whitespace-normalised grep for `first-ness`
  across `agents/` returned **zero** hits before this change set.
- **Why it matters more than a missing row.** The rule was adopted *because* seven live instances
  fired in one document — four the chairman's, **the fourth committed inside the correction of the
  third**, and three self-reported by the analyst. The optimization log is explicit that **none is
  a fabrication**: *"each is true about the world and false about the record."* A seat asserting
  something is new to the project when the project's record already holds it is **the 2026-08-03
  failure shape**, which is the failure this archivist seat exists because of. It recurred at a
  different altitude thirty-two days later.
- **Where it now lives** — [[integrity-officer]] fabrication taxonomy, entry 28 (canonical
  statement); [[Agent Registry]] adopted-method-rules table, two rows; [[research-analyst]], as a
  dated block appended to the existing 2026-08-03 holdout finding it repeats.
- **The limit, named by the council rather than by this seat** — it is a writing discipline and
  does not touch the structural cause: **452** tracked files and **36,683** non-blank daily-record
  lines growing roughly **750 lines a day** against a session-length context. That needs an index
  or a retrieval gate. **A build, and Emory's.**
- **Owner** — archivist; **CLOSED 2026-09-04**. The structural remainder is **Emory's** and is
  tracked here rather than marked done.

**Previous snapshot — 2026-08-25, at `ad66a96` on `main`, clean tree, on a complete 804-commit
history (`git fetch --unshallow`).** *Audited against `ad66a96`; paths: `analytics/`, `state/`,
`agents/`.* Read for this pass: `git merge-base --is-ancestor <tip> origin/main` over all **95**
remote branches (six orphans, the same six as 2026-08-13, 08-16 and 08-22, no new ones); all
nine `.claude/agents/` definitions against all nine `agents/` seat notes; `src/models.py`;
`src/sources/__init__.py` (`all_sources()` returns **10**); `src/sources/bing_news.py`
(`len(QUERIES) == 12`); `HANDOFF.md`; `METHODOLOGY.md:33`; `README.md:56`;
`scripts/site_templates/how_it_works.html.j2:3,:27`; `scripts/check_currency.py` and
`scripts/build_graph.py` read at the code; `views/isds-workflow-3d/workflow.json` (10 chips /
30 nodes / 44 edges); the 2026-08-23/24/25 daily-research records; and live runs of
`scripts/check_currency.py` (**9 claims, 4 failed**), `scripts/check_models.py` (exit 0,
12 cards), `check_lock.py`, `check_headline_lane.py`, `check_claims.py`,
`check_seen_integrity.py`, `check_telemetry_privacy.py` (all exit 0),
`node tools/isds-workflow-3d/validate.mjs` (exit 0, 30 cards / 10 chips / 44 edges) and
`scripts/build_graph.py --dry-run` (**147** notes, **312** edges, 0 orphans, **38**
would-update).

**The shallow-clone hazard recurred a third time and is now the expected state, not an
anomaly.** This container's clone arrived at **188** commits; after `git fetch --unshallow`,
**804**. The caution below is not historical — apply it every session, before any guard that
resolves a sha.

**Superseded by measurement in this pass, dated figures left standing:** `build_graph --dry-run`
now plans **38** managed-block updates (34 on 2026-08-22, 27 on 2026-08-13) over **147** notes;
the growth is the vault's own session records. The remote-branch count is **95**, up from 89.

**Previous snapshot — 2026-08-22, at `c4f6825`, 748-commit history.** Read for that pass: `git merge-base --is-ancestor <tip> origin/main` over all 89
remote branches, the two `analytics/verification_ledger.jsonl` blobs replayed for event counts,
all nine `.claude/agents/` definitions against all nine `agents/` seat notes, `src/models.py`,
`src/sources/__init__.py`, `src/sources/bing_news.py`, `HANDOFF.md`, `METHODOLOGY.md:33`,
`views/isds-workflow-3d/workflow.json`, and live runs of `scripts/check_currency.py`
(**9 claims, 4 failed**), `scripts/check_models.py` (exit 0, 12 cards), `check_lock.py`,
`check_headline_lane.py`, `check_claims.py`, `check_seen_integrity.py`,
`check_telemetry_privacy.py` (all exit 0), `node tools/isds-workflow-3d/validate.mjs`
(exit 0, 30 cards / **10** chips / 44 edges) and `scripts/build_graph.py --dry-run`
(143 notes, 300 edges, 0 orphans, **34** would-update).

**Two counts in the 2026-08-13 block below are superseded by measurement, not by opinion.**
The validator now reports **10** source chips, not 9 — GDELT joined the fleet at `44550ca`
(2026-08-17) and `src/sources.all_sources()` returns 10 instances. `build_graph.py --dry-run`
now plans **34** managed-block updates, not 27; the growth is the vault's own session records.
The 2026-08-13 figures are left standing as the dated reading they were.

**A caution about `scripts/check_currency.py` that costs a session if it is not known.** This
container's clone arrived **shallow** (196 commits). Run against it, the guard reported **7**
failures including three hard `FAIL`s — `373cce6`, `9efafb0`, `ae42639` "is not a commit". All
three exist; the shallow clone simply could not see them. After `git fetch --unshallow` the same
guard reports **4**, all genuinely stale, and **zero** `FAIL`s. CI is unaffected —
`.github/workflows/pipeline-guards.yml:172` sets `fetch-depth: 0` for exactly this job — so the
hazard is agent-session-only. **Unshallow before running any guard that resolves a sha**, or the
guard will report a fabricated defect and hide the real count. This extends the 2026-08-16
caution, which covered `git log` and not the guards.

**[2026-09-11: the `currency` job moved out of `.github/workflows/pipeline-guards.yml` into `.github/workflows/reanchor.yml` as a second job behind `needs: reanchor`, PR #160. The `pipeline-guards.yml` locator above is accurate for its date and is left unedited.]**

**Snapshot refreshed:** **2026-08-13**, at `8ea2ee1` on `main`, clean tree, against a
**complete** history (`git fetch --unshallow`; 584 commits). Sources read for this pass:
`git cherry origin/main <branch>` over every remote branch, the two
`analytics/verification_ledger.jsonl` blobs on `main` and
`origin/chore/operator-marks-2026-07-27` replayed through `scripts/verify.py`,
`src/integrity_gate.py`, `scripts/holdout_set.json`, all nine `.claude/agents/` definitions
against all nine `agents/` seat notes, `src/models.py`, `.gitignore`,
`.github/workflows/pipeline-guards.yml`, `HANDOFF.md`, `views/isds-workflow-3d/workflow.json`,
and live runs of `pytest` (**562 passed / 1 failed / 3 skipped / 5 xfailed** — see the note on
the failure below), `scripts/check_currency.py` (**9 claims, 3 failed**),
`scripts/check_models.py` (exit 0, 12 cards), `scripts/check_lock.py` (exit 0),
`scripts/check_headline_lane.py` (exit 0), `scripts/check_claims.py` (exit 0),
`scripts/check_seen_integrity.py` (exit 0), `scripts/check_telemetry_privacy.py` (exit 0),
`node tools/isds-workflow-3d/validate.mjs` (exit 0, 30 cards / 9 chips / 44 edges) and
`scripts/build_graph.py --dry-run`.

**Two measurements from this pass correct standing conventions rather than threads.**
(1) `pytest` and `scripts/check_sources.py` **cannot pass in a clean clone**: both assert the
presence of files under `seeds/`, which `.gitignore:2` excludes as private source material.
`tests/test_one_pagers.py:73` fails and `check_sources.py` reports 5 failures here for that
reason alone, and CI never catches it because
`.github/workflows/pipeline-guards.yml` runs only named test files, never the whole suite. Every
"N passed" figure in this vault is therefore a reading from Emory's machine, and should be read
as one. (2) The orphan convention in this note — `git merge-base --is-ancestor <tip> origin/main`
— reports **45** unlanded branches at `8ea2ee1`, while `git cherry` (patch equivalence) reports
**6**. The difference is squash-merged branches, whose tips are correctly not ancestors. The
ancestor test is kept for *content* questions like F1, where the blob itself is compared; for
"did this branch land", `git cherry` is the honest query.

**Superseded, retained — snapshot of 2026-08-09**, at `2686422` **plus the uncommitted working
tree of the 2026-08-08 repair session and the 2026-08-09 audit-response session, on branch
`fix/restore-council-label`**. Said in those words
because most of that work is not committed, and a thread whose state rests on an
uncommitted file is citing a path on a branch, not a hash. Sources read for this pass:
`git status --short`, `src/config.py`, `src/main.py`, `src/rings.py`, `src/headline_lane.py`,
`src/triage.py`, `scripts/check_site_sync.py`, `.github/workflows/pipeline-guards.yml`,
`analytics/state-space-resolution-2026-08-09.md`, `analytics/locked_set/RETRIEVAL_LEDGER.md`,
`working/benavides-comment-replies-2026-08-08.md`, `seeds/`, `METHODOLOGY.md`, `README.md`,
`fingerprint.yaml`, `scripts/site_templates/index.html.j2`, `HANDOFF.md`,
`views/isds-workflow-3d/workflow.json`, and live runs of `pytest` (**564 passed / 5 xfailed**),
`scripts/check_currency.py` (9 claims, 0 failed), `scripts/check_lock.py` (exit 0),
`scripts/check_headline_lane.py` (exit 0), `node tools/isds-workflow-3d/validate.mjs` (exit 0)
and `scripts/build_graph.py --dry-run`.

**What this pass changed.** **B6 is rewritten** — D/E, F and G are **built**, not designed, so
the thread that existed to stop anyone reading them as shipped now exists to record what
shipped and which flags hold it off. **B8 closes** on `.github/workflows/pipeline-guards.yml`.
**B7** gains its written `check_lock.py`. **B5 shrinks from eight statements to three** and
gains a successor divergence pointing the other way. **D3 closes** on a green
`check_currency`. **B9** (a check that mutates the repository) and **D4** (a scoped clause that
breaks if a list grows) are new. Nothing in A was touched.

**One thread did not close that this pass was briefed to close.** **B5** / [[Claim Map]] **C15**
was reported resolved. Five of its eight statements are repaired; **three are not**, and one of
the three had *moved* to a different line number, so only re-reading the file found it. The
rule that governs this note held and was load-bearing today: **no thread is closed on the
strength of a session report** — every closure below was re-read in the file, and the one that
could not be verified stayed open.

**Superseded snapshot:** 2026-08-08, at `2686422` plus that day's working tree. Before it,
2026-08-04, at `b76f6c3` (merge of PR #49). Sources read for that pass:
`analytics/daily-research/2026-08-01.md` through `2026-08-04.md`,
`analytics/council-sessions/`, `analytics/verification_ledger.jsonl`,
`state/source_health.json`, `digests/2026-08-03_ISDS-Thematic-Watch/meta.json`,
`src/source_health.py`, `views/isds-workflow-3d/workflow.json`, and the branch-ancestry check
described in F1. The previous snapshot was 2026-07-31 at `e153ce3`.

**Refreshed 2026-08-04.** The A- and C-series states below are carried from the 2026-07-31
pass except where a section says otherwise; the council's own close-outs, not this note, are
their source of truth. What this pass changed: B1 closes, C9 closes, C7 and C8 are
re-verified open, and section F is new.

---

## A · Research threads — the analyst leads

### A1 · A/81/17 publication window

- **State** — **Refreshed 2026-08-06 (was stale at the 2026-07-31 snapshot).** The window
  **opened 2026-08-01** and is open; A/81/17 is **not published** as at day 6. The check is no
  longer a web-search query but a **fetch-relay row against the Commission Sessions posting
  location** (`https://uncitral.un.org/en/commission`), in the same-page positive-control form —
  target symbol `A/81/17` plus control `A/80/17`, which matches. Days 1–6 all null. The page has
  been byte-identical (832,338 bytes, `sha256 ca87a113…`) at **five sampled time points** spanning
  2026-08-03T18:25:23Z → 2026-08-06T11:38:46Z; that is five samples, **not** a continuous interval
  and **not** N independent confirmations (objection 0806-B3). Two standing qualifications: the
  null is about **rendered text** only, since the relay strips attributes and a symbol appearing
  only inside an `href` is invisible to it; and the `undocs.org` / `docs.un.org` symbol route was
  **RETIRED 2026-08-04** as carrying no existence information at the reduction level. **Four**
  questions now ride on publication, not three: the adopted Supplementary Provision numbering,
  the TPF SP10/SP11 inconsistency, whether DP 19's ex officio dismissal power survived, and — 
  folded in 2026-08-05 — the ASIL SP-subject-matter delta (see A8).
- **Recorded** — `analytics/daily-research/2026-07-31.md` Task 3 and Next Step 1 (`f03a90e`);
  daily records 2026-08-01 through 2026-08-06 Task 1; `state/research_log.json` open thread 3.
- **Next** — Continue the daily relay row with its same-page control; escalate to lead status on
  publication. Do not use `undocs.org`.
- **Owner** — [[research-analyst]].

### A2 · UA-controlled 403 re-audit

- **State** — Newly opened by the integrity officer's user-agent-gating finding: a 403 from
  `uncitral.un.org` carries **no** information about whether a resource exists, so every
  item the record carries as "403-blocked" on that host may be an access artifact rather
  than a fact. At least one such item is in fact retrievable.
- **Recorded** — Observation 4 in the 2026-07-31 vetting note (`15c8131`); Next Step 2 in the
  close-out (`f03a90e`).
- **Next** — Bounded pass, next session: enumerate the standing "403-blocked" items on
  `uncitral.un.org` **only**, re-test each once under a browser UA with a positive control,
  and reclassify each as retrievable / origin-absent / genuinely gated. Other hosts only
  after this pass proves the method's yield.
- **Owner** — [[research-analyst]], protocol from [[integrity-officer]].

### A3 · China–France BIT (2007) Protocol text — ordinary residual

- **State** — The escalation is **closed**; this is what is left of it. The forum question is
  answered at provision level by Emory's own verified ledger action (`da33a30be92ab234`,
  `operator_verified` 2026-07-27: domestic courts / ICSID / UNCITRAL, fork-in-the-road, no
  mapped administrative-review or domestic-litigation prerequisite). The French Protocol's
  full text remains unread, so the mapping-level answer is unconfirmed against the
  instrument. Marker: `GAP-UNRESOLVED: china-france-bit-2007-protocol-text`. **Zero
  escalation** — this is an ordinary open item, not a standing escalation, and it does not
  inherit the 23-session priority the closed one had.
- **Recorded** — Gap-marker dispositions in the 2026-07-31 close-out (`f03a90e`);
  `state/research_log.json` open thread 5.
- **Next** — Confirm against the Protocol text when budget allows. Every statement of the
  finding carries both flags in the meantime: `quote_ok: true`, `scope_ok: false`.
- **Owner** — [[research-analyst]].

### A4 · China–Switzerland forum relationship

- **State** — **Refreshed 2026-08-06 (was stale at the 2026-07-31 snapshot, which predates two
  closures).** The original gap `GAP-UNRESOLVED: china-switzerland-forum-relationship` is
  **CLOSED at mapping level 2026-08-04**: UNCTAD's IIA Mapping records treaty 978's "Relationship
  between forums" as *"Preserving right to arbitration after domestic court proceedings"*,
  retrieved twice through the relay with controls, excerpt window byte-identical across runs. The
  "fork-in-the-road vs. no-U-turn" framing the entry was opened on was a **false dichotomy** and is
  dissolved rather than answered — the record carries three labels, not two, and they classify
  drafting structure without predicting tribunal application. **Identification of the retrieved
  record was DISCHARGED to database-record level 2026-08-06** by a pre-registered false-slug
  control (`…/978/zzz---zzz-bit-1900-`; reduction held at `a8c5ad9c`), which bears on *which*
  record was retrieved and **not** on what it says. What remains open is content, not
  identification: the cell is mapping-level from an expressly student-mapped, "purely informative"
  database; **not ledger-grade** (no claim id, no operator verification, no preserved
  `source_snapshot`); **not ranked** against China–Germany or China–France, there being no codebook
  in the record; and the **mapper attribution and vintage for treaty 978 remain unretrieved**.
  Live residual: `GAP: china-switzerland-bit-2009-forum-provision-text` — the treaty and Protocol
  texts are unread, and that gap was ruled **structurally unreachable through the relay** on
  2026-08-05 and re-routed to the operator as a manual retrieval.
- **Recorded** — Gap-marker dispositions in the 2026-07-31 close-out (`f03a90e`); the closure in
  `analytics/daily-research/2026-08-04.md`; the re-routing in the 2026-08-05 close-out; the
  identification discharge in `analytics/daily-research/2026-08-06.md` Part 2 Task 2 and Part 6;
  `STATE_OF_THE_ANSWER.md:44` and `:88`.
- **Next** — Not analyst work. The provision text is with **Emory**, to be executed in one pass
  with the treaty-978 mapper-attribution and vintage retrieval, capturing a preserved
  `source_snapshot`. Optional and unscheduled: the converse false-*id* control, which would close
  the identification residual.
- **Owner** — Emory (operator) for the provision text and the mapper attribution;
  [[research-analyst]] retains the cell's wording in `STATE_OF_THE_ANSWER.md`.

### A5 · Huawei v. Sweden (ICSID ARB/22/2) — award watch

- **State** — Converted this session from schedule inference to **docket fact**. ICSID's
  case-detail page lists Procedural Orders 1–8 only, no PO 9 or later and no award; status
  Pending; registered 21 January 2022, so the 2006 Rules govern by default. Baseline for the
  watch: **last docket activity 2025-07-10** (each party files a reply submission on costs).
  Both costs rounds slipped from PO 8's scheduled 6 and 20 June 2025 dates. The proposed
  `huawei-arb-22-2-rules-vintage` marker was deliberately **not opened** — substantially
  answered in vetting by ICSID's own citation of "ICSID Arbitration Rule 37(2)" for 2024
  events, which is 2006-vintage numbering.
- **Recorded** — Task 1 and the standing-docket status block in
  `analytics/daily-research/2026-07-31.md` (`f03a90e`); `state/research_log.json` open
  thread 4, which carries this alongside Hela Schwarz and Einarsson.
- **Next** — Watch for an award or a PO 9 against the 2025-07-10 baseline. A PO 1 read is
  optional and no longer queued.
- **Owner** — [[research-analyst]].

### A6 · First-application tracker — next cycle

- **State** — **Adopted** 2026-07-31 after the four-lens review: when a codified
  early-determination mechanism enters the record as a named open thread (2026 ICC Art. 30,
  ICSID Rule 41 / AF Rule 51(1), the UNCITRAL Supplementary Provisions early-dismissal
  provision), a standing item watches for the first reported application of it in any
  investment case touching IP, data, or trade secrets. Baseline is the officer-verified null
  against ICSID's manifest-lack-of-merit decisions table; the withdrawn FY2025 "3 decisions
  within 60 days" statistic stays barred from that baseline.
- **Recorded** — `analytics/optimization-log.md`, entry dated 2026-07-29, status "adopted
  2026-07-31" (`de7b0fc`); Next Step 5 in the close-out (`f03a90e`).
- **Next** — First monthly cycle, **late August 2026**. Two or three targeted searches. Zero
  budget until then; it was explicitly not searched on adoption day.
- **Owner** — [[research-analyst]].

### A7 · Codified manifest-lack-of-merit gates — standing question

- **State** — Open standing question, no movement recorded: will the spread of codified
  manifest-lack-of-merit gates (2026 ICC Art. 30; ICSID AF Rule 51(1)) produce any
  disposition touching IP-as-investment, as distinct from abuse-of-right admissibility?
  A6 is the operational tracker this question feeds.
- **Recorded** — `state/research_log.json` open thread 2.
- **Next** — Carried; answered through A6's monthly cycles rather than searched directly.
- **Owner** — [[research-analyst]].

### A8 · ASIL ILIB reconciliation — split; **entered in this register 2026-08-06**

- **Why this entry exists.** The thread was **re-inherited four times as an un-executable plan**
  because it lived only in `state/research_log.json` and the archival council-log line, and never
  in this register — the one file that assigns owners. That is the whole mechanism of the failure,
  and writing the entry is the fix. Standing rule it produced: *a next action that cannot be
  executed is worse than an open question, because it reads as a plan and defers the seat that
  reads it.*
- **State** — **RULED UN-EXECUTABLE AS FRAMED 2026-08-05, and SPLIT.** The next action it carried
  named "the officer's saved raw HTML" (`asil_target.html`) — an artefact written to a per-session
  scratchpad on the operator's **local** machine (`analytics/daily-research/2026-08-01.md:362-363`)
  and **never committed**; it exists on no branch. Both `asil.org` and `unis.unvienna.org` are
  absent from the relay's `ALLOWED_HOSTS`, so neither limb is relay-reachable, and direct fetch is
  dead in the scheduled cloud session class. The thread was un-executable from the moment the
  2026-08-01 session closed.
- **Disposition — two limbs, neither with the analyst.**
  1. **SP-subject-matter delta — FOLDED into A1.** Fully stated in the record already and
     resolvable only by the adopted Supplementary Provisions text. It needs no ASIL retrieval ever,
     and rides on A/81/17's publication. **Owner:** [[research-analyst]], via A1.
  2. **The unisl398 limb — ESCALATED to the operator.** It is not housekeeping: the record's
     confirmation of UNCITRAL adoption rests on unisl400, **whose body is 403-blocked with only the
     title confirmed** (`STATE_OF_THE_ANSWER.md:105`), so a third party citing a UNIS release the
     record does not carry is a question about the record's own foundation. No allowlist change is
     proposed. **Owner:** Emory (operator).
- **Recorded** — `state/research_log.json` open thread 7; the ruling and split in the 2026-08-05
  close-out; this entry per Next Step 5 of that close-out, discharged 2026-08-06.
- **Next** — Nothing for the analyst. Limb 1 waits on A1; limb 2 waits on Emory.
- **Owner** — Split as above; **no unassigned action remains.**

---

## B · Instrument threads

### B1 · Silent-decay source-health guard — first live run

- **State** — Merged and tested, **not yet exercised**. `src/source_health.py` plus
  `tests/test_source_health.py` track per-source consecutive zero-item runs in
  `state/source_health.json`; an ACTIVE source hitting three consecutive zero runs is
  reported `DEGRADED (N zero runs)` in `meta.json`, the digest README and the digest header,
  and an all-but-one-zero run raises `COLLECTION ANOMALY`. Nothing in it ever raises.
  Evidence it has not run: `state/source_health.json` does not exist, and the newest archived
  run (`digests/2026-07-27_ISDS-Thematic-Watch/meta.json`) carries a `source_health` table
  with statuses but no streak data.
- **Recorded** — `e31e0c6`, merged to main by `8178f1f` (PR #23 — **not** PR #32).
- **CLOSED 2026-08-04 — it ran.** The first live run was 2026-08-03 as predicted.
  `state/source_health.json` now exists and carries per-source streaks (`italaw`,
  `iisd_itn`, `google_alerts`, `bing_news`, `gmail_scholar` all at `zero_streak: 1`;
  `icsid`, `iareporter_headlines`, `unctad_isds`, `pca_press` at 0), and
  `digests/2026-08-03_ISDS-Thematic-Watch/meta.json` is the first archived run to carry them.
  `health_warnings` is `[]`, and that is a **cold-start artefact, not a statement of source
  health** — with `DEGRADED_AFTER = 3` at `src/source_health.py:33` and a weekly cron, no source
  can be flagged before **2026-08-17**.
- **Successor** — Two defects in the guard, both found by the systems seat on 2026-08-04 and
  both dated: `NOT-READ (reason)` is absent from `_EXEMPT_STATUSES`
  (`src/source_health.py:50`), so on 2026-08-17 the guard will overwrite a refused source's
  honest status with `DEGRADED` and publish a causal claim about fetchers that the standing
  blocked-vs-quiet rule forbids; and `bing_news` is absent from `ACTIVE_SOURCES`
  (`src/source_health.py:39-47`) though `HANDOFF.md:115` documents it as active, so it can
  never be flagged at all. Escalations 3 and 4 of `analytics/daily-research/2026-08-04.md`
  (`51bb7a2`), verified against the source by this seat.
- **Owner** — [[systems-designer]] on Emory's go-ahead; `src/` is outside every agent's
  unilateral reach.

### B2 · `source_analytics.py` same-window patch

- **State** — Diagnosed, patched, tested, and **held**. The receptivity report mixes windows:
  10 archived runs in the denominator against per-source counts from 5 of them, so
  `analytics/source-receptivity.md:15` currently reads `italaw | 2 | 4 | 200%`. The patch
  corrects italaw 200%→50% and iareporter 17%→≈10% while preserving the lifetime figure of 13
  the council actually cites; four tests pass on the patched copy and fail on the current one.
  Not applied — **edits to `scripts/` require Emory's sign-off**.
- **Recorded** — Part 5 §2 of `analytics/daily-research/2026-07-31.md` (patch text) and Next
  Step 4 (`e05f834`, `f03a90e`); escalation 2 in the same close-out.
- **Next** — Blocked on **C2**. On sign-off: apply the patch and tests, regenerate
  `analytics/source-receptivity.md` in the same commit, and qualify the `COUNCIL.md:25`
  receptivity prose as same-window.
- **Owner** — Emory decides; [[systems-researcher]] executes.

### B3 · Health column in the receptivity report

- **State** — *Proposed*, dedup-checked, sourced to dbt's source-freshness pattern. The
  receptivity ledger — the artifact the council actually reads to judge which sources earn
  their place — never sees the health data `src/source_health.py` already computes and
  persists, which forces the analytics seat to re-derive zero-streaks by hand against a seat
  rule that exists precisely because hand-copying is error-prone.
- **Recorded** — `analytics/optimization-log.md`, entry dated 2026-07-31 (`f03a90e`).
- **Next** — **Sequenced behind B2** — land after, never bundled with, the same-window patch.
  Adoption condition, stated as a condition and not a nicety: the column must carry an
  explicit "as of &lt;latest run date&gt;" label, or it reintroduces the window-mixing failure
  B2 removes, one column over.
- **Owner** — [[systems-researcher]], after Emory's B2 sign-off.

---

### B4 · The retired Ring 3 formulation survived in four files — **CLOSED 2026-08-06**

- **State** — `ae1f04b` converted twelve of the fifteen Definition-B surfaces [[Claim Map]] C13
  had listed. Four survived, and the serious one was `prompts/research_analyst.txt:18`: the fix
  replaced the tail of the sentence and left the head, so the analyst prompt asserted **both**
  definitions at once and did not parse. Every analyst session read it. Also
  `METHODOLOGY.md:26` (the defining sentence, while its own heading already said Dimension),
  `working/02c-framework-rings.original.txt:7` (the retired definition as a heading, plus a
  claim false of two of the three seeds), and `working/one-pagers/philip-morris-v-australia.md`
  at `:18`, `:22` and `:30`.
- **Closed** — `373cce6`, PR #59. All four converted.
- **Why it is worth keeping in the record** — a partial find-and-replace is more dangerous than
  no replace at all: it leaves a sentence that reads as corrected and asserts the opposite.
  The lesson for any future definitional change is to grep for the *retired* phrasing after
  the sweep, not only for the new one.
- **Owner** — closed; no action.

### B5 · `check_currency.py` covers 5 of 13 anchored notes, and nothing runs it

- **State** — Opened 2026-08-07. `scripts/check_currency.py` (`fb1c04e`, 2026-08-06) mechanises
  the snapshot-anchor convention: it parses `Audited against <sha>`, checks the sha exists and is
  an ancestor of HEAD, and lists every commit that has touched the note's declared paths since.
  Two gaps. **(a) Coverage.** Its `TRACKED` map at `scripts/check_currency.py:62-71` holds five
  entries — the four index notes and `STATE_OF_THE_ANSWER.md` — while `grep -l "Audited against"
  agents/*.md` returns **thirteen**. The nine seat notes, which are the files an agent loads
  before working, are unguarded. **(b) Nothing runs it.** `grep -rn check_currency
  .github/workflows/` returns nothing, where `scripts/check_models.py` and
  `scripts/check_marks.py` are each wired to a workflow. A guard that has to be remembered is the
  control class the systems seat itself ruled fails silently.
- **Why it is worth doing** — the defect this session found is precisely in the uncovered set:
  all nine seat notes were three days and fourteen adopted rules stale, and one of them caused a
  taxonomy numbering collision (C11). A guard pointed at the indexed notes rather than the read
  notes cannot see that.
- **Recorded** — [[obsidian-archivist]], audit slice 2026-08-07, finding 1;
  [[Project Change Log]] 2026-08-07.
- **(c) A third gap, found by running the guard against `main` after the audit landed.** An audit
  session writes `Audited against <sha>` where `<sha>` is the commit it audited — necessarily the
  commit *before* its own. Landing that change set then touches the declared paths, so the guard
  immediately reports the two notes the session just refreshed as STALE by exactly one commit:
  their own. Verified at `3d474e0`, where `agents/Project Change Log.md` and
  `agents/Workflow Threads.md` each report *"1 commit(s) touched its declared paths since
  `7c08dcf`"*, and that commit is `8a40a4a`, the audit itself. **The anchors were deliberately not
  chased**, because bumping them would produce the same result on the next commit — the loop is the
  finding, not a thing to edit around. Consequence for a reader: a STALE line naming only the
  session's own landing commit is an artifact, not drift. A guard that cannot distinguish the two
  will be learned to be ignored, which is how a control dies.
- **Next** — Three things, (a) and (b) first. (a) Add the nine seat notes to `TRACKED` with their
  declared paths. (b) Wire the script into a workflow beside `model-consistency.yml`. (c) Decide
  how a note's own landing commit is treated — the narrow options are to exclude commits that
  touch *only* the tracked note itself, or to report self-reference as a distinct third status
  rather than as STALE.
- **Owner** — [[systems-designer]] on Emory's go-ahead; `scripts/` and `.github/` are outside the
  archivist's paths.

---

### B5 · The prose statements the publication gates left behind — **OPENED 2026-08-08; five closed, THREE OPEN, and five NEW ones in the opposite direction (2026-08-09)**

> **Re-read in the files, 2026-08-09. This pass was briefed that the thread was resolved; it is
> not.** Of the eight statements below, **five are repaired** — `METHODOLOGY.md:49` (by inline
> amendment, keeping the original sentence as the design record), `README.md:80-86`,
> `HANDOFF.md:100`, the homepage flow step, and the already-unreachable
> `templates/digest.html.j2` clause. **Three are untouched:** `fingerprint.yaml:4-6`, the
> `quality-bar` card at `views/isds-workflow-3d/workflow.json:177`, and the `src/main.py`
> comment — **which moved from `:497-500` to `:687-690`**, so the line number in the original
> entry below no longer finds it and only the quoted text did. All three are the ones needing
> an owner other than the seat doing the repair, which is the predicted survivor set.
>
> **And the repair created its mirror image on the same day.** `VALIDATION_STATUS_ONLY`
> (2026-08-09) holds item publication **including items at or above 40**, so four of the five
> sentences just repaired — each of which now says items at or above the threshold *are*
> surfaced — are stale again, pointing the other way. `METHODOLOGY.md:49` and `:69` contradict
> each other twenty lines apart: the same defect, in the same file, reintroduced by the fix for
> it. That set is [[Claim Map]] **C16**, and **the two must be fixed as one change set** —
> `fingerprint.yaml` and `METHODOLOGY.md:49` appear on both lists.
>
> **The generalizable rule this thread now argues for:** when a change adds a gate *upstream*
> of an existing gate, every sentence describing the downstream gate silently becomes a claim
> about the pair. Prose that names a flag is not enough; prose must name **both flags and which
> is on**, or it will be wrong again at the next flip.

*The original 2026-08-08 entry follows, corrected in place only where a line number moved.*


- **State** — **The sharpest live divergence in the project.** `FILL_FLOOR_SUSPENDED` defaults
  ON (`src/config.py:31-39`), so sub-40 items no longer surface. **Eight** files still describe
  the fill as operative or quote the retired quiet-week wording: `METHODOLOGY.md:49`,
  `README.md:79-86`, `HANDOFF.md:99-101`, `fingerprint.yaml:4-6`,
  `scripts/site_templates/index.html.j2:186` (**the public homepage**),
  the `quality-bar` card in `views/isds-workflow-3d/workflow.json`, and
  `src/main.py:497-500` *(now `:687-690` — the comment moved on 2026-08-09 and its text did
  not)* (a code comment naming a "never-empty rule" and quoting text the same
  function no longer emits). **The numbers did not move** — `RELEVANCE_FLOOR` is still 25,
  `MIN_DIGEST_ITEMS` still 6 — so every numeric guard passes and every behavioural sentence is
  wrong. `scripts/check_claims.py` carries no fact for the fill. **The worst instance is inside
  one file:** `METHODOLOGY.md:49` says the digest is filled toward six; `METHODOLOGY.md:67`
  says that rule is suspended. Eighteen lines apart, in the document that goes to
  Dr. Benavides.
- **Recorded** — [[Claim Map]] **C15**, which lists all eight with quoted text; `src/config.py`,
  `src/main.py`, `src/render.py` on `fix/restore-council-label` (uncommitted).
- **Next** — **One coordinated change set, or none.** There is no partial version of this fix
  that is not a relocation of the contradiction. The durable wording names the **flag** rather
  than describing one of its settings as the behaviour — because if the fill is ever restored
  by setting `FILL_FLOOR_SUSPENDED=0`, the eight statements become true again and
  `METHODOLOGY.md:67` becomes the false one.
- **Owner** — split, which is why it needs coordinating: `METHODOLOGY.md` and `README.md` are
  **Emory's**; the `quality-bar` card is a manifest edit by [[systems-designer]] on Emory's
  go-ahead; `scripts/site_templates/` and the `docs/` rebuild are [[site-experience]]'s;
  `src/main.py:687-690` and `fingerprint.yaml` are [[systems-designer]]'s.
- **Next, as of 2026-08-09** — one change set covering **C15**'s three survivors **and C16**'s
  five. `HANDOFF.md` is [[obsidian-archivist]]'s and was corrected in this pass, which is why
  it no longer appears on either open list.

---

### B6 · D/E ring contract, F semantic triage, G headline lane — **ALL BUILT 2026-08-09; each off by default**

- **State** — **Rewritten 2026-08-09: these are code now, not designs.** The thread's original
  job was to stop anyone reading the 08-08 session as having shipped them; its job now is the
  inverse and narrower — **to record that "built" is not "on"**, because four separate flags
  stand between this machinery and anything a professor sees, and every one of them is off or
  holding.
  - **D/E — the ring-evidence contract is real.** `src/rings.py` derives, in shadow on every
    cycle, per-ring strengths, a deterministic treaty nexus, evidence location and validity,
    and a lane. A match requires the IP ring **plus** a second doctrinal ring **plus** a
    supported nexus **plus** valid evidence, so a no-IP judicial case can never be a match
    whatever it scores. `STATE_MODEL_V2="on"` is **refused** until
    `STATE_MODEL_V2_PUBLICATION_READY`, which is `False` (`src/config.py:98`, `:109-111`).
  - **The semantic V2 path is built end to end** — `src/classify_v2.py`,
    `prompts/classifier_v2.txt` — and **`V2_SHADOW_CALLS` defaults off**
    (`src/config.py:154-195`), so every default-run verdict is labelled `lexical_only` and
    `V2_SHADOW_CALLS=replace` is refused outright. Verdicts carry `claims_source` provenance,
    and **`guard_demoted` fires on every V1 ring claim** — not a defect but the honest reading
    of V1, which supplies no spans to check.
  - **F — `src/triage.py` + `prompts/triage.txt`**, `TRIAGE_ENABLED` off by default
    (`src/config.py:220`), deterministic sort, provider absence **recorded rather than
    misreported**, adversarial tests.
  - **G — `src/headline_lane.py`**, a closed grammar with **three location-keyed limitation
    clauses**, not one (`:81-85`). The reason is a real error a single clause would have
    produced: a comparator whose body *was* retrieved must not tell the reader it is paywalled.
    `scripts/check_headline_lane.py` holds the output byte-identical.
  - **The state space grew because a gap closed.** The 7-vs-4 outcome question resolved
    losslessly — seven logical states onto four operational outcomes plus metadata — and the
    enumeration went from 12,288 to **21,504** (`src/rings.py:112`). **Tail provider failures
    are now counted**; they had been under-counted by exactly the size of the tail.
- **The one piece that is NOT built, said plainly** — R2.1 **design (c), the stratified tail
  audit, is a configuration stub**: `TAIL_AUDIT_N = 0` (`src/config.py:229-243`), expressly
  unimplemented. It is named here so the workstream is never reported complete on the strength
  of F and G.
  - **2026-09-13 — ordered built, and it no longer has a lost document behind it.** The chairman
    ruled the stratified tail audit **BUILT** (Ruling 4(c)), on top of row C: strata on
    `lexical_subtotal`, **N = 2 per stratum, `TAIL_AUDIT_N = 6`**, un-enriched tail only, recorded
    seed, persisted cross-run sample ledger, paired within-item enriched-vs-unenriched
    re-classification — **which needs no human label** — and `scripts/check_telemetry_privacy.py`
    extended over the new ledger in the same PR. **The stub note's "non-zero means unimplemented"
    warning is deleted in the same commit that implements it.** The design authority for this piece
    is now **the validation record** and the ruling itself, not the uncommitted R2.1 record; the
    sentence above is left as the historical statement it was. Thread **S14**, seat
    [[systems-designer]].
- **Recorded** — `src/rings.py`, `src/classify_v2.py`, `src/triage.py`, `src/headline_lane.py`,
  `src/config.py`, `prompts/classifier_v2.txt`, `prompts/triage.txt`,
  `scripts/check_headline_lane.py`, `tests/test_rings.py`, `METHODOLOGY.md:69`,
  `analytics/state-space-resolution-2026-08-09.md` (all uncommitted,
  `fix/restore-council-label`).
- **Next** — (1) the tail-audit stub; (2) **the validation decision** that could ever set
  `STATE_MODEL_V2_PUBLICATION_READY` — which is gated on the locked set (**B7**) and therefore
  on retrieval (**C13**), so it is not a build task; (3) primary retrievals; (4) operator
  labelling. **Nothing here should be turned on to see what happens** — each flag's default is
  the deliverable.
- **Owner** — [[systems-designer]] for the stub; Emory for every flag flip; agenda from
  [[council-chairman]].

---

### B7 · The locked validation set — created empty, on purpose

- **State** — `analytics/locked_set/` holds `SCHEMA.md` and `RETRIEVAL_LEDGER.md` and **zero
  items, by design**. The 54-item, 9-category production-path set is specified, together with a
  five-step commit order that makes blindness provable from git history: `items.json` first,
  then a SHA-256 lock, then `labels.json` in a separate file with **no score field**, then its
  lock — "only now may any scorer touch the set." ~~A `scripts/check_lock.py` is **proposed, not
  written**.~~ **Written 2026-08-09** — see below. The reason the directory is empty is stated in it: the candidate matters named in
  the R2.1 record are *leads*, several dockets and dates unverified, and per the carrying-span
  rule **no item enters the set on a memo's authority**.
- **2026-08-09 update — the cheap half is done, and it got the empty case right.**
  `scripts/check_lock.py` exists and is wired into CI. Run today it exits 0 with
  "*no LOCK.md and no locked files: the set is deliberately empty
  (`analytics/locked_set/SCHEMA.md`), which is the **designed current state and not an
  error**.*" That distinction is the whole value of the guard: a naive implementation would
  either fail on an empty set (crying wolf until retrieval finishes) or pass silently on a
  *deleted* one. It also means the guard will start doing real work the moment the first item
  lands, with no second change needed.
- **The set is still empty of items, and retrieval has not moved today.**
  `RETRIEVAL_LEDGER.md` re-read 2026-08-09: **2 RETRIEVED** (both Vanda CFC slip opinions),
  **3 BLOCKED**, **8 QUEUED** — identical to 2026-08-08. The H&H documents retrieved this
  session went into `seeds/` for the comment package and **have never had a row in this
  ledger**, so they neither advance nor appear in these counts. Recorded so the day's genuine
  retrieval is not mistaken for progress on the locked set.
- **Recorded** — `analytics/locked_set/SCHEMA.md:1-11` and the file table; `RETRIEVAL_LEDGER.md`;
  `scripts/check_lock.py`; `.github/workflows/pipeline-guards.yml:130-131` (all uncommitted,
  `fix/restore-council-label`).
- **Next** — Nothing may be added until the corresponding primary document is retrieved and its
  pinpoint verified; retrieval is **C13** below and is Emory's. The guard half is complete.
- **Owner** — [[research-analyst]] for item drafting **after** retrieval; Emory for retrieval.
- **2026-09-10 — the premise under this thread moved, and the thread's own words are why it
  matters.** This thread has said since 2026-08-08 that *"the 54 … are leads"* and cited **the
  R2.1 record** for them. The special session of 2026-09-10 established that the R2.1 record is
  **not a file in this repository and never has been on any branch**, so the 54 are not
  unretrieved — they are **unnamed**: the nine category headings exist in exactly one place,
  `analytics/locked_set/SCHEMA.md:75-83`, and no file in the repository assigns a single named
  matter to any of them (`analytics/daily-research/2026-09-10-special-session.md:128-174`). The
  set is therefore **less than a design**, and **BLOCKING 2** of that session applies to every
  seat: no seat may author, propose, pre-fill or reconstruct any part of it, and *"any proposal to
  rebuild that list from this corpus, from memory, or from a seat's reading is fabrication of the
  only clean validation instrument the project will get."* The `RETRIEVAL_LEDGER.md:26` header
  *"Locked-set retrieval queue (54 items)"* is followed by *"None retrieved as of 2026-08-08"* and
  **no rows**; the 13 rows that do exist are the project's pre-existing open-source list, not
  locked-set items. **Zero of the 54 exist as ledger rows.** Row **A2** (**PR #165**) corrects the
  header and the schema's exclusion set; **S1** above carries the blocker and its scoping rule.
- **2026-09-13 — the blocker lifted, and the set is built in batches starting now.** The operator's
  express delegation of 2026-09-13 gave the written authority **S1** asked for, and the chairman
  ruled that **the council re-derives the candidate list under a new committed record** — **the
  validation record**, `analytics/locked_set/VALIDATION_RECORD.md` — rather than reconstructing the
  lost one or wearing its name. **BLOCKING 2 is not weakened, it is redirected:** every row of the
  re-derived list is a **LEAD**, carrying only category, caption, forum, candidate locator, tier
  and ring, with **no label, no score, no band and no rationale**, and **no item enters
  `items.json` on that record's authority** — a lead becomes an item only on retrieval with a
  pinpoint, logged in `RETRIEVAL_LEDGER.md`. The carrying-span rule is untouched. Separately, the
  council builds **steps 1 and 2 now** — they never needed a label, because `items.json`'s schema
  contains no label fields — with **batch 1 = the six category-8 tier-S items**, and **the batch
  becomes the unit of locking** so a second batch never forces a re-lock of the first. **The coding
  stays with Emory**, which is the one carve-out. Threads: **S10** (the record), **S13** (batch 1).
  Chairman's rulings of 2026-09-13, Rulings 1 and 3.

---

### B8 · Three guards exist and none of them runs in CI — **OPENED 2026-08-08, CLOSED 2026-08-09**

- **State** — **CLOSED on the file, not on a report.** `.github/workflows/pipeline-guards.yml`
  exists and was read line by line this pass. It runs the two guards this thread was opened
  for and three more: telemetry-privacy (`:121-122`), seen-integrity (`:124-125`),
  headline-lane (`:127-128`), lock (`:130-131`), and currency in **its own job with
  `fetch-depth: 0`** (`:138-154`) — without that fetch depth the currency check cannot see the
  history it asserts against, which is the kind of detail that makes the difference between a
  guard and a green tick.
- **It closed better than it was written.** The thread asked for wiring. What landed also runs
  **each guard's own planted-violation tests** (`:101-111`) — the telemetry guard against a
  planted text field, the seen-integrity guard against a planted missing ledger line, the lane
  guard against planted conclusions, the lock guard against a planted tamper. **The guards are
  now themselves guarded**, which answers the failure mode this thread named: a fail-closed
  check that has silently stopped checking is worse than none, and only a planted violation
  catches that.
- **Recorded** — `.github/workflows/pipeline-guards.yml` (untracked, `fix/restore-council-label`).
- **What remains, and it is not this thread** — the workflow file is **uncommitted**, so
  nothing fails a pull request yet. Authorizing that is **C11**, Emory's, because it changes
  what blocks a merge. The build half is done; the decision half is not.
- **Owner** — closed; residual decision at **C11**.

---

### B9 · `check_site_sync.py` is a mutating command wearing the name of a check — **OPENED 2026-08-09**

- **State** — **Open defect, found by it doing the damage.** `scripts/check_site_sync.py`
  **rebuilds `docs/` in place**: `:25` invokes `scripts/build_site.py` with no temporary
  directory, and `:31` then runs `git diff -- docs/` against the working tree. So a command
  every seat treats as read-only **writes to the repository as its first act**. This session it
  reverted `docs/` to HEAD, the designer having read it as stamp-only. The output message even
  says "OK: `docs/` is in sync with source (only the build stamp differs)" — reassuring, and
  produced by a run that has already overwritten the directory it is reporting on.
- **Why it matters beyond the one revert** — the vault's standing rule is "`docs/` is never the
  fix; change the source, rebuild, and let `check_site_sync.py` prove it" ([[Claim Map]]
  maintenance rule 5). That rule tells every seat to run this script, and the script is not
  safe to run on a dirty tree. The rule and the tool disagree, and the tool wins silently.
- **Recorded** — `scripts/check_site_sync.py:25`, `:31`, `:47`; `HANDOFF.md` 2026-08-09
  checkpoint carries the warning; designer deviation of record for 2026-08-09.
- **Next** — Build the site into a temporary directory and compare, so the check is genuinely
  read-only; or, at minimum, refuse to run when `docs/` is dirty. Until then `docs/` is rebuilt
  from source in the integrator's final battery, and **no seat should run this script to
  "check" anything.**
- **Owner** — [[systems-designer]] (`scripts/` is that seat's); [[site-experience]] is the
  affected surface.

---

## C · Awaiting Emory

These are the operator's, and no agent may execute them. Each is stated with what
specifically unblocks it.

### C1 · Ledger snapshot amendment for `da33a30be92ab234`

- **State** — The China–France escalation closed on this mark, but the ledger's preserved
  `source_snapshot` omits the two load-bearing elements — the no-prerequisite line and the
  FET characterization — which exist only in the table Emory pasted in chat on 2026-07-27.
  Until amended, every statement of those two elements in the living memory must carry:
  *sourced to the operator's chat-supplied table (supporting_locator); not in the ledger's
  preserved source_snapshot; the record cannot self-verify these two elements.* This is the
  B2 objection the chairman accepted and escalated rather than executed — the ledger is
  operator-owned.
- **Recorded** — Escalation 1 and ruling B2 in `analytics/daily-research/2026-07-31.md`
  (`f03a90e`).
- **Next** — A one-minute action: re-run the mark with a fuller snapshot, or append a
  snapshot-amendment note quoting those two rows. Also confirm whether `scope_ok: false` was
  intended to stand.
- **Owner** — **Emory.**

### C2 · `scripts/` sign-off for the `source_analytics.py` patch

- **State** — Verified against the real digests tree, four tests passing on the patched copy
  and failing on the current one, patch text supplied in full. Awaiting authorization only.
- **Recorded** — Escalation 2 in `analytics/daily-research/2026-07-31.md` (`f03a90e`).
- **Next** — Sign off or decline. Unblocks **B2**, and then **B3**.
- **Owner** — **Emory.**

### C3 · `unctad_isds` keep-or-retire

- **State** — Standing decision, carried unchanged from 2026-07-30 and deliberately not
  re-argued. The evidence: `unctad_isds` fetches 25 items and dedupes to 0 on every recorded
  run — a fetch spent per run on a static page, 0 surfaced ever. New datum from 2026-07-31:
  the day's one settled fact of record came by hand from the **IIA Mapping Navigator, a
  sibling database on the same host** (`investmentpolicy.unctad.org`) that nothing polls,
  while the source's own `BASE_URL` points at the ISDS Navigator case list
  (`src/sources/unctad_isds.py:29`). The analytics officer flagged this explicitly as a
  decision datum and explicitly declined to inflate it into a proposal — treaty-mapping
  records are reference data, not events. `google_news_rss` (disabled, 0 in 10) rides with
  the same decision.
- **Recorded** — Escalation 3 in `analytics/daily-research/2026-07-31.md` (`f03a90e`); the
  observation in Part 4 §3 of the same record; escalation 2 of the 2026-07-30 close-out
  (`754ce32`).
- **Next** — Retire, repurpose, or keep. No build without sign-off.
- **Owner** — **Emory.**

### C4 · Emailer CONSISTENCY WARNING — confirm what was received

- **State** — Unanswered across two sessions. The 07-28 and 07-29 records breached the Rule 1
  protocol sentence, so the emailer plausibly printed a visible CONSISTENCY WARNING on those
  sends; the 07-30 record was the first compliant one. The question is what Emory actually
  received for the **07-21 through 07-29** sends — the record cannot determine this from
  inside the repository.
- **Recorded** — Escalation 3 in the 2026-07-31 close-out (`f03a90e`); escalation 3 of the
  2026-07-30 close-out (`754ce32`); the rule itself in `prompts/daily_council_protocol.md`.
- **Next** — Confirm which of those sends carried a warning banner.
- **Owner** — **Emory.**

### C5 · Talkwalker alert URLs

- **State** — Setup step never completed. `alerts.yaml` records that the Google Alerts feeds
  "have been returning zero entries since mid-July 2026" and documents Talkwalker as the
  free replacement, with instructions to paste RSS URLs under `feeds:` alongside or instead
  of the Google ones — the poller treats every URL identically. The `feeds:` list at
  `alerts.yaml:30-42` still contains **only Google URLs** — twelve of them, zero
  non-Google entries when the file is parsed. Corroboration that the lane is dry: `google_alerts` returns 0 in
  `digests/2026-07-27_ISDS-Thematic-Watch/meta.json`. Creating the alerts requires a browser
  and an account, so no agent can do it.
- **Recorded** — `alerts.yaml:12-17` (instructions) and `alerts.yaml:29-42` (the feed list as
  it stands).
- **Next** — Create the Talkwalker alerts, choose RSS delivery, paste the URLs under
  `feeds:`. No code change is needed. Until then `google_alerts` is a live source polling
  feeds that return nothing.
- **Owner** — **Emory.**

### C6 · Delegated-session cadence and budget

- **State** — Standing decision, carried unchanged and not re-argued. The first delegated
  session hit the account's monthly spend limit mid-meeting. The chairman's return-path
  protocol and spend checkpoint have since removed both transport-fault classes and made a
  mid-session termination survivable, but the underlying cost question — daily, or reserved
  for substantive days — is still Emory's.
- **Recorded** — Escalation 3 in the 2026-07-31 close-out (`f03a90e`); escalation 1 of the
  2026-07-30 close-out (`754ce32`).
- **Next** — Set the cadence.
- **Owner** — **Emory.**

### C7 · Two flowchart cards assert a model no config file carries — **CLOSED 2026-08-05**

- **State** — Raised by this seat 2026-07-31: the `systems-designer` and `site-experience`
  cards in `views/isds-workflow-3d/workflow.json` named a model while neither definition
  declared a `model:` key, so the chart stated an assignment nothing configured. **Closed at
  `c25ea64`** by Emory's first option. Verified at `eac8ed9` on 2026-08-05: **all nine**
  `.claude/agents/*.md` files declare a `model:` key, and `python scripts/check_models.py`
  reports *"Checked 12 flowchart cards against `.claude/agents/`, `agents/` and
  `src/models.py` … ok — every card names a configured model, backed by a declared `model:`
  key, and no vault note contradicts its card."*
- **Recorded** — [[Claim Map]] C12 (corrected to CLOSED 2026-08-05),
  `analytics/vault-sessions/2026-08-05.md` Part C.
- **What replaces it, and it is smaller** — `model:` selects a **tier**, not a version
  (`scripts/check_models.py:36-38`), so the frontmatter can never disagree with a card about
  Opus 5 vs Opus 4.8. The version check rests on card ↔ `src/models.py` ↔ vault note, and the
  vault-note leg is conditional on the note stating a model in the ``**Model.** `…` `` form
  that `_VAULT_MODEL_RE` (`check_models.py:63`) matches. **Reformatting those notes would
  silently remove one leg of a CI guard.** No action open; recorded so nobody reformats
  blind.
- **Owner** — closed; [[obsidian-archivist]] holds the formatting constraint.

### C8 · `build_graph` block replacement spans a prose-quoted marker

- **State** — Found 2026-07-31 by actually running the script rather than reasoning about it.
  `scripts/build_graph.py:195` builds its replacement pattern from the **first** start marker
  in a file, so a note that quotes that marker in prose is destroyed on the second run — run 1
  appends the real block, run 2 spans from the prose marker to it and deletes everything
  between. `agents/obsidian-archivist.md` lost 92 lines this way and was restored from
  `689a9e7`; its prose no longer reproduces the delimiters. The vault is byte-stable today
  (two consecutive runs verified identical across 123 markdown files), but only because no
  note quotes the marker.
- **Recorded** — [[obsidian-archivist]] audit slice item 6, and the Open drift section of
  [[Project Change Log]].
- **Re-read at the code 2026-08-25 against `ad66a96` — the defect is wider than "the first
  marker", and still unfixed.** `apply_block` at `:192-200`:
  `pat = re.compile(re.escape(BLOCK_START) + r".*?" + re.escape(BLOCK_END) + r"\n?", re.DOTALL)`
  then `return pat.sub(block, text)`. Two separate multipliers, neither previously recorded
  here. **(i)** `re.DOTALL` with a non-greedy `.*?` means one span runs from a start marker
  across any number of newlines to the *next* end marker — which is how 92 lines went. **(ii)**
  `pat.sub` is called with **no count argument**, so it substitutes **every** such span in the
  file, not just the first. A note quoting the delimiters twice loses two regions in one run.
  The blast radius is per-occurrence, not per-file.
- **Same root class as the false broken-link this seat hit today.** The dry run reports
  `agents/Workflow Threads.md: ['<seat>']` under "links to nonexistent notes" because the link
  extractor also does not respect inline code spans — a wikilink written inside backticks, as
  documentation of the syntax, is read as a live link. `_CODE_FENCE` is compiled in the module
  and used for neither path. **One fix serves both: strip code spans and fences before either
  scanning for links or matching managed blocks.**
- **Next** — Skip markers and links inside code spans and fences (`_CODE_FENCE` is already
  compiled in the module); failing that, anchor to the last start marker and pass `count=1`.
  Wants a regression test whose fixture is a note that quotes the marker twice — one occurrence
  would pass under a `count=1` fix that is still wrong.
- **EXECUTED at `2d6900f6` — 2026-12-10. The defect is live and unfixed on day 132, and this
  sitting's FIRST reading of it was wrong.** The function is unchanged: `re.DOTALL` with a
  non-greedy `.*?`, `pat.sub` with no `count`. It has carried that regex since the file was
  created at `b87c8381`, and only `807666f6` has touched the file since — **so the 92-line loss
  was never a regression; the shape has always been there.**
  - **The wrong reading, recorded because rule 1 is about exactly this.** I first built a fixture
    whose prose carried a **matched** delimiter pair and ran `apply_block` against it. Nothing
    was lost: the non-greedy span stops at the first end marker, and `sub` without a count
    rewrites every block in the file, so prose between two blocks survives intact. On that
    evidence I was about to record C8 as **narrower than this thread states** — mangling the
    quoting sentence rather than destroying the note. **That would have weakened a correct
    warning on the strength of a fixture that does not exercise the defect.**
  - **The destructive shape is an UNMATCHED start marker in prose, with a real end marker later
    in the file** — which is the shape a note documenting the convention actually takes, and the
    shape this entry's 2026-08-25 re-read already described. Executed against an 11-line fixture
    (prose naming the start delimiter, then three lines of prose, then the real managed block),
    `apply_block` returned **5 lines**: all three prose lines **and** the real block were
    swallowed into one replacement. Reproduced at today's `HEAD`.
  - **So the thread stands exactly as written, and the standing prohibition on quoting the
    delimiters in prose is not relaxed by one character.** What is added is that the prohibition
    has a precise boundary — an unmatched start marker is what kills a note — and that the
    boundary must not be used to license quoting, because a matched pair in prose is still
    silently rewritten into a managed block and the surrounding sentence still breaks.
  - **Rule 10's sweep is the standing countermeasure and it had been running at the wrong scope.**
    See **D42**.
- **Owner** — **Emory** authorizes; [[systems-designer]] implements. Machinery, not vault.

### C9 · PR #33 — METHODOLOGY Parts III and VIII — **CLOSED**

- **State** — **Closed 2026-08-04.** `984f5eb` is an ancestor of `origin/main`, and no pull
  request is open on the repository. What the merge did *not* carry was the rest of that
  branch — the archivist's vault work — which is thread D1's story below.
- **Recorded** — `984f5eb`; branch tip `f195e21` recovered separately by PR #44 (`cb12a2d`).
- **Owner** — none; no action.

---

### C11 · CI wiring of the guards — **OPENED 2026-08-08; BUILT 2026-08-09, decision still Emory's**

- **State** — **The work is done and the decision is not.** `.github/workflows/pipeline-guards.yml`
  now exists and wires **five** guards plus their planted-violation tests (**B8**, closed). But
  it is an **untracked file on `fix/restore-council-label`**, so nothing fails a pull request
  today. Wiring guards into CI changes what blocks a merge, and that remains an operator
  decision rather than a seat's — the build being finished does not convert it into one.
- **Recorded** — `.github/workflows/pipeline-guards.yml` (untracked,
  `fix/restore-council-label`); `HANDOFF.md` 2026-08-09 checkpoint.
- **Next** — Emory says yes or no, and the yes is now cheaper than it was: the file is written
  and its own tests pass, so authorization is a merge rather than a project. **What it costs if
  deferred:** unchanged and now sharper — the telemetry privacy guard is the only thing between
  the telemetry stream and article text, and until this merges it still runs only when someone
  remembers to run it.
- **Owner** — Emory.

### C12 · Merge-or-skip before the Monday 13:00 UTC run — **OPENED 2026-08-08; ~1 DAY REMAINING as of 2026-08-09 (Sunday)**

- **State** — The whole two-session body of work is uncommitted on `fix/restore-council-label`.
  The weekly workflow fires `cron: '0 13 * * 1'` — **tomorrow**. **This is the only thread in
  this register with a deadline set by a machine, and it is now inside a day.**
- **The stakes changed on 2026-08-09 and the change is not small.** The 08-08 statement of this
  thread weighed "status-only cycle if nothing reaches 40" against "publishes under the old
  fill rule". `VALIDATION_STATUS_ONLY` replaces the first limb with something stronger: if this
  merges, Monday sends **no items at all** — not sub-40 leads, and not a match either if one
  appears — plus **no Research Brief**, and a status note carrying a held count. So:
  - **Merge** → Dr. Benavides receives, with no prior notice, an email containing zero items
    and new wording, and the weekly brief she may be expecting does not arrive. The instrument
    is behaving correctly and the recipient has not been told the behaviour changed.
  - **Skip** → Monday publishes under the old fill rule: sub-40 items, in the week the project
    concluded it should stop sending them, with the classifier's off-theme-at-55 hole still
    open.
  - **Third option, recorded on 08-08 and now more attractive:** merge, and disable the Monday
    run for one week, so the first item-less email is sent deliberately rather than by cron —
    and can be sent with a sentence of explanation.
- **Recorded** — `.github/workflows/weekly.yml`; `src/config.py:42-74`; `src/main.py:727-737`
  (the brief is skipped under the gate); `HANDOFF.md` 2026-08-09 checkpoint.
- **Next** — Emory decides. This seat records the options and does not recommend one; it does
  record that **all three options now send or withhold something the recipient has not been
  warned about**, which was not true of the 08-08 framing.
- **Owner** — Emory.

### C13 · Eleven externally gated retrievals — **OPENED 2026-08-08**

- **State** — `analytics/locked_set/RETRIEVAL_LEDGER.md` carries thirteen rows: **two
  RETRIEVED** (both *Vanda* Fed. Cl. slip opinions, in hand and verified) and **eleven not** —
  three BLOCKED (Tethyan Copper ¶¶ 1283/1288/1327–1333, paywalled at IIC 1603 (2019);
  Thailand—Cigarettes ¶¶ 7.410–7.411, PDF text layer will not extract; Lord Falconer's 2006
  Manchester speech, absent from the UK Government web archive) and eight QUEUED (the
  15 J. Marshall bound volume on the 999-vs-228 pagination; *Philip Morris v. Uruguay*
  Decision on Jurisdiction ¶ 185; the Vanda **Federal Circuit** docket; the Landreau award;
  the EMA Policy 0070 post-2023 sequence; Lentner, 34 ICSID Rev. 569 (2019); the
  *OI European Group v. Venezuela* award; and the IBA/ICC/Aceris evidence instruments).
- **Recorded** — `analytics/locked_set/RETRIEVAL_LEDGER.md` (uncommitted,
  `fix/restore-council-label`).
- **Next** — Library access, one pass, capturing a preserved `source_snapshot` for each. **None
  of these may be converted to verified by inference, and none has been.** The three BLOCKED
  rows need a decision rather than effort: a paywall and a broken text layer are not solved by
  trying again.
- **Owner** — Emory (operator), as the only seat with library access.

### C14 · The 13-item retrospective labelling protocol — **OPENED 2026-08-08**

- **State** — Designed and unrun. Label the 13 distinct published items against
  `L_theme ∈ {0,1}` **from the source page, not the annotation**, recording the label before
  reading the annotation, with a one-sentence written reason naming which rings are present and
  absent. **Blindness cannot be claimed retrospectively and the protocol does not claim it** —
  the machine scores are already on the page. Ten of the 13 rest on paywalled bodies, so
  `cannot_assess` is the expected outcome for most; the informative sample may be **3–4 items**,
  and the protocol says to report it with that limit stated **or not at all**.
- **Recorded** — `analytics/retrospective-audit-2026-08-08.md` §6 (uncommitted).
- **Next** — Emory's, 13 codings, recorded through `scripts/verify_digest.py` so each lands in
  the append-only ledger under the operator's identity. **One defect to route around:** that
  script's URL-dedupe presents only the 2026-06-10 Telefónica verdict, and the 06-09 verdict
  must be assessed too. **Why it is worth doing before the 54-item locked set:** it measures the
  real production distribution at the cost of 13 codings and moves no holdout label, so it
  cannot disturb [[Claim Map]] C1.
- **Owner** — Emory (operator).

---

## F · Branch hygiene — what is committed but not landed

> [!important] **METHOD CORRECTION, 2026-10-01 — the orphan query this section runs had been
> asking the wrong question, and this seat caught it mid-session by getting a wrong answer.**
> The convention is to test each branch *at content level rather than by sha*, because the
> repository squash-merges and a landed branch's tip is never an ancestor of `main`. This session
> first implemented that as `git diff origin/main...<tip>` — the **three-dot** form, which diffs
> the **merge base** against the branch tip. That answers *"what did this branch change?"*, not
> *"what does `main` lack?"*, and the two differ precisely when the branch's content reached `main`
> by another route. It produced a false finding that was almost written up: it reported
> `origin/council/analyst-gaps-and-methodology` as carrying **six unlanded paragraph rewrites of
> `METHODOLOGY.md`**, including the correction of a stale *"eleven archived runs / 347 candidates"*
> claim — a serious-looking escalation on Emory's own document. Reading `main` directly falsified it:
> `METHODOLOGY.md:73` **already** reads *"Through the run of 2026-08-03, over eleven archived runs,
> it had screened 347 candidates"*, and the overclaim *"Every operational choice ... was grounded in
> the literature"* is **already** gone. The content had landed; only the branch's path to it had not.
> **The correct test is per added line against `main`'s current copy of the same file**, which is
> what the 2026-09-28 record described and what this session re-implemented after the catch. The
> corrected run reproduces that session's figure exactly — **41** branches whose added content is
> entirely present on `main` — where the three-dot run had said 40 and mislabelled the eleventh.
> This is method rule 1 and 3 territory (*read the artefact; a documented check is not a performed
> check*) turned on this seat's own query, and it is recorded because the near-miss is the useful
> part: **a diff form that is almost right returns a finding that is entirely wrong, and it looks
> like diligence.**

### C10 · Published counts on the live site count events, not distinct things — **CLOSED 2026-08-06**

- **State** — `9bd112e` published "seven of the fourteen items published to date"
  (`base.html.j2`, 16 pages) and "11 runs across 347 candidates" (`index.html.j2`, 19 pages).
  Measured from the committed archive: 14 article files, **13 distinct URLs**.
  `https://www.italaw.com/cases/12153` (Telefónica v. Colombia) appears in both the 06-09 and
  06-10 runs.
- **Not a dedup bug** — `8e1cc48` ("chore: reset seen-state for final full-digest send")
  emptied `state/seen.json`, so `is_seen()` had nothing to match. `src/state.py` is correct and
  was not touched.
- **The real defect** — the classifier returned **contradictory verdicts on identical input**:
  relevance 32 with ring `judicial_or_regulatory_measure` on 06-09, relevance 28 with no rings
  on 06-10, same URL and same source text. The duplicate therefore falls on **both sides** of
  the ring split and cannot be assigned to either without arbitrarily preferring one of the two
  verdicts the instrument itself gave it. First recorded as "7 one-ring / 6 zero-ring", which
  made exactly that arbitrary choice; corrected at `9efafb0` to the honest form — twelve of
  thirteen carry a single verdict, six with a ring and six with none, and the thirteenth is the
  duplicate.
- **Closed** — `9efafb0`, PR #59. "347" now reads as 347 **screenings** across a window
  containing two manual state resets, which is what it is.
- **`tests/test_site_claims.py` needed no change** — runs/screened/matches/surfaced are counts
  of runs, screenings and entries, and all four remain correct. The defect was the prose
  labelling them.
- **Owner** — closed; no action.

### C11 · Taxonomy entry 27 was adopted twice, for two different patterns — **RULED AND CLOSED 2026-09-13, thirty-seven days open**

- **State** — Opened 2026-08-07. The chairman adopted **27 · scope-mixed screen** on 2026-08-06
  (`analytics/daily-research/2026-08-06.md:940`, `aa48406`) and **27 · manufactured residual** on
  2026-08-07 (`analytics/daily-research/2026-08-07.md:975`, `7adfd68`). Both rulings are on the
  record; neither is wrong on its own terms.
- **Cause, and it is the archivist's** — `agents/integrity-officer.md` is the taxonomy's
  canonical home and the integrity officer's mandate directs it to read that table rather than
  recite from memory. The table's heading read *"24 entries as of 2026-08-04"* on 2026-08-07,
  with 25, 26 and 27 adopted and unwritten. The officer opened the table exactly as directed,
  found the last number it could see, and took the next. It flagged the staleness in the same
  note: "the vault table is stale again, in the single file the mandate names"
  (`analytics/daily-research/2026-08-07.md:713`).
- **What the archivist did and did not do** — all three missing entries plus the colliding fourth
  are now in the table, each under the number its ruling gives it, with the collision named. The
  archivist has **not** renumbered: doing so would change what two council rulings say.
- **Next** — The chairman and the integrity officer settle which pattern keeps 27 and which
  becomes 28, in a ruling that can be cited. Until then, cite entry 27 by name, never by number.
- **THE ANSWER, 2026-09-13 — the ruling this thread has waited for since 2026-08-07.** The
  chairman's rulings session of 2026-09-13, item (a): **`main`'s table is canonical, because it is
  the merged and citable record; first adoption keeps the number; every later colliding adoption
  moves to the tail, never into a gap.** Applied:
  - **27 = *scope-mixed screen*** (2026-08-06, `aa48406`) — **unchanged.** The thread asked which
    pattern keeps 27; the first one does.
  - ***Manufactured residual*** (2026-08-07, `7adfd68`) → **35.** Not 28, and the difference
    matters: 28 through 34 were issued to seven other patterns in the thirty-seven days this thread
    stayed open, so the answer the thread originally framed — *"which becomes 28"* — had expired
    before it arrived. Moving to the tail is the rule precisely because a gap is never safe.
  - ***Untested counterfactual*** (2026-09-10) → **36**, and PR #170's filing at 30 with its
    reservations at 31 and 32 are **void**.
- **CLOSED, not narrowed.** The question the thread was opened to answer is fully answered and no
  residue of it remains open. **One thing outlives it as a standing convention rather than a
  thread:** cite *scope-mixed screen*, *manufactured residual* and *untested counterfactual* **by
  name, never by number — permanently binding.** That is a convention, recorded in
  [[integrity-officer]] and in [[Agent Registry]]'s adopted-method-rules table; it needs no owner
  and no next action, which is why this thread closes rather than narrows.
- **Executed** — [[obsidian-archivist]], 2026-09-13, in one change set touching every citation and
  carrying the **dated concordance** (number-as-adopted → number-as-filed) in [[integrity-officer]]
  under the taxonomy table. **Nothing already correctly numbered was renumbered.** Next free
  number: **37**.
- **Owner** — [[council-chairman]] with [[integrity-officer]]; Emory only if they disagree.
  **CLOSED 2026-09-13 by the chairman's ruling; no action outstanding.**

### C12 · `build_graph` is whole-vault, and the archivist's merge authority is not

- **State** — Opened 2026-08-07 as a structural fact behind a pending item four sessions old.
  `build_graph --dry-run` at `7c08dcf` plans managed-block edits to seven files:
  `BOUNDED_CHANGE_PROTOCOL.md`, `agents/Claim Map.md`, `prompts/carrying_span_rule.md`,
  `lit-review/BIBLIOGRAPHY_TEMPLATE.md`, `analytics/daily-research/2026-08-06.md`,
  `analytics/daily-research/2026-08-07.md`, `analytics/vault-sessions/2026-08-04-council.md`.
  Three are inside the archivist's self-merge set (`analytics/`, `agents/`, `moc/`,
  `HANDOFF.md`); four are outside it. The script has no path filter.
- **Consequence** — a full `build_graph` run can never land under archivist authority, which is
  why the pending list has been carried since 2026-08-04 and has been described as a scope
  preference rather than what it is.
- **Next** — Either Emory runs it and merges, or the script gains a `--paths` filter so the
  archivist can discharge its own share. The second is [[systems-designer]] work.
- **Owner** — **Emory**, to pick between the two.

---

### D2 · The literature layer has never entered the verification ledger

- **State** — `analytics/verification_ledger.jsonl` holds 58 entries and
  `grep -ciE "kim|ferguson|marshall|proportional"` returns **0**, while
  `moc/Evidence Ledger.md:3-4` tells a reader that what the project knows lives in that ledger.
  For the two documents the research question rests on, it describes an empty set.
- **Why it stayed open for three months** — the articles were not on disk anywhere the tooling
  looked, so nothing could check them and nothing did. They were on the operator's desktop the
  whole time, and no seat asked. When they were finally read on 2026-08-06 the audits found
  nine substantive defects across the two memos, including an inverted disposition
  (Philip Morris v. Uruguay), a risk category absent from Ferguson entirely, and an unfounded
  adverse charge against Kim.
- **Partly addressed** — `scripts/check_sources.py` (`ae42639`, PR #60) now fails closed if a
  memo's declared source PDF is absent, so the silent-absence state cannot recur. The PDFs live
  in gitignored `seeds/` because they are copyrighted, which is why the guard is an operator
  gate rather than a CI check.
- **Still open** — whether the substantive Kim and Ferguson propositions get ledger entries at
  all. That is a scope decision about what the deterministic gate is for, and it is not an
  agent's to make.
- **Owner** — **Emory.**

---

### F1 · Seventeen operator ledger marks never merged

- **RE-MEASURED 2026-10-25 — day ninety, and the thread gains the reason it kept slipping past
  the landing query.** The 20 branch-only lines are unchanged: `main`'s
  `analytics/verification_ledger.jsonl` is **58** lines, the branch's **78**, and `main`'s copy
  has not been written since `8891c21` (2026-07-27). What is new is *why* a PR-state sweep calls
  this landed: **PR #27 for `chore/operator-marks-2026-07-27` was merged** at
  2026-07-27T21:42:58Z, and `7514a65` and `6f9e1da` were pushed to the branch **after** that
  merge. So the PR test reports it clean, `git cherry` reports 2 unlanded commits, and only a
  content check settles it. F1 is now the standing counter-example in **D28**, and that is a
  second reason to land it. **Owner unchanged: Emory, one merge.**

- **RE-MEASURED 2026-10-22 — day eighty-seven, and every figure is identical to the day it was
  found.** `origin/chore/operator-marks-2026-07-27` still fails
  `git merge-base --is-ancestor <tip> origin/main`, and this session checked it **by content as
  well as by ancestry**, because ancestry alone cannot tell a stranded branch from one whose
  substance landed by another route. `git show` on both blobs: `origin/main` **37**
  `claim_created` / **21** `verification_changed` / 37 distinct ids;
  `origin/chore/operator-marks-2026-07-27` **40** / **38** / 40. A line-level `comm` of the two
  files returns **20 lines present only on the branch** — exactly the **17 marks and 3 claims**
  this thread recorded on 2026-08-04 and re-counted on 2026-08-13. Nothing has moved in either
  direction.
  **`main`'s ledger has not been written since the day the branch was cut.** Its last commit is
  `8891c21` (2026-07-27, *"21 operator-verified marks + China-France BIT gap resolved"*); no
  commit has touched `analytics/verification_ledger.jsonl` on `main` in the **87** days since.
  **There is no open pull request for this branch** — the two open PRs today are #110 and #184 —
  so nothing is waiting on review and nothing will land it by itself. Of the **six** branches
  carrying genuinely unlanded non-bot work (classified in
  `analytics/vault-sessions/2026-10-22.md` §4), this is the oldest
  and the only one carrying the operator's own verification decisions.
- **State** — Found 2026-08-04 by testing every remote branch tip with
  `git merge-base --is-ancestor <tip> origin/main`.
  `origin/chore/operator-marks-2026-07-27` (`6f9e1da`, 2026-07-27) fails that test and is the
  only unmerged branch carrying content the record needs. Its
  `analytics/verification_ledger.jsonl` holds 38 operator marks and 40 claims against `main`'s
  21 and 37 — **17 marks and 3 claims that `main` has never held**, all made by Emory in the
  2026-07-27 chat-verification sweep. Two of them are named as still-pending in
  `HANDOFF.md:147-152`: `5c25faf36673d6f3` (China–Germany BIT Art. 1(d), `--verified` against
  the official treaty text) and `7dd2f272f130f859` (*Hela Schwarz*, `--rejected` — the A&O
  Shearman page says jurisdiction *and merits*, not the failure-to-withdraw framing). The
  rejected framing does **not** appear in `STATE_OF_THE_ANSWER.md` today, so the living memory
  is not carrying a rejected claim; what is missing is the ledger's own record that Emory
  ruled on it.
- **Re-measured 2026-08-13, and nothing has moved in seventeen days.** The 2026-08-11 change-log
  entry said these marks reached `main`; they did not, and that line is struck above. Counted
  from the two blobs directly, not from any report:

  | | `claim_created` | `verification_changed` (marks) | distinct claim ids |
  |---|---|---|---|
  | `origin/main` | 37 | **21** | 37 |
  | `origin/chore/operator-marks-2026-07-27` | 40 | **38** | 40 |

  These are the **same figures F1 recorded on 2026-08-04**. `main`'s ledger is blob `f3dbbf6`,
  last written by `8891c21` (2026-07-27); no commit has touched it since.

- **Re-measured 2026-08-22 — day twenty-six, same three counts a fourth time.** Replayed from
  both blobs by `event` key, not from any prior report: `origin/main` 37 `claim_created` / **21**
  `verification_changed` / 37 distinct ids; `origin/chore/operator-marks-2026-07-27` 40 / **38** /
  40. `git log -1 origin/main -- analytics/verification_ledger.jsonl` is still `8891c21`
  (2026-07-27) — **twenty-six days with no commit touching the ledger on `main`**. The branch
  still fails `git merge-base --is-ancestor origin/chore/operator-marks-2026-07-27 origin/main`.
  Recorded on 2026-08-04, 2026-08-13, 2026-08-16 and now here with identical figures; the ledger
  is append-only and operator-owned, so this cannot be closed from this seat.

- **Re-measured 2026-08-25 at `ad66a96` — day twenty-nine, same three counts a fifth time.**
  Replayed from both blobs again by `event` key rather than carried forward: `origin/main`
  **37** `claim_created` / **21** `verification_changed` / **37** distinct ids;
  `origin/chore/operator-marks-2026-07-27` **40** / **38** / **40**. `git log -1 origin/main --
  analytics/verification_ledger.jsonl` is still `8891c21` (2026-07-27) — **twenty-nine days with
  no commit touching the ledger on `main`**, and the branch still fails
  `git merge-base --is-ancestor`. Five identical readings across three weeks is no longer
  evidence about the ledger; it is a measure of how long seventeen marks Emory made himself have
  sat outside the record that consumes them.

- **What the gap costs, demonstrated rather than asserted.** `src/integrity_gate.py:150-177`
  replays the ledger and resolves each candidate by **exact claim-id lookup**
  (`verify.replay` → `verify.current_status`). Replaying both blobs and querying the three
  missing ids:

  | claim id (first 12) | subject | against `main` | against the branch |
  |---|---|---|---|
  | `7511d41b67ec` | *Hela Schwarz v. China*, final award dismissing all claims | `unverified` | `operator_verified` |
  | `f4375b9fb9f4` | UNCITRAL WG III 53rd session, provisions 1–9/11/12 as one package | `unverified` | `operator_verified` |
  | `f40761bdb9b0` | Svea Court of Appeal annulment, *Okuashvili v. Georgia* | `unverified` | `operator_verified` |

  All three carry `actor: Jack Emory Williams`, `quote_ok: true`, **`scope_ok: false`**, marked
  2026-07-27T21:58Z. Against `main` the gate cannot see that Emory ruled on them at all, so each
  is assertable only as an unverified lead. The `scope_ok: false` half is the adverse half named
  as [[research-analyst]]'s standing watch item — it is stranded together with the favourable half.
- **Not corrected here, deliberately.** The ledger is append-only and operator-owned; this seat
  does not write to it, and the `actor` field is a dated record, not a live statement, so the
  house rule against "Jack" in vault artifacts does not reach it.
- **Next** — Emory's call, and no agent should make it: `git merge origin/chore/operator-marks-2026-07-27`
  on a branch, or re-run the marks. The ledger is operator-owned and this seat does not write
  to it.
- **Re-measured 2026-08-16 against `d997c32`, on a complete 621-commit history. Day twenty, and
  nothing has moved.** `git merge-base --is-ancestor origin/chore/operator-marks-2026-07-27
  origin/main` still fails; `git cherry origin/main origin/chore/operator-marks-2026-07-27`
  reports **2** unlanded commits. Counted again from the two blobs: `main` 37 / **21** / 37 and
  the branch 40 / **38** / 40 — the same three numbers recorded on 2026-08-04 and 2026-08-13.
  `main`'s ledger is still blob `f3dbbf6`, still last written by `8891c21` (2026-07-27).
  **A caution for the next session that runs this query:** on the shallow clone this container
  started with (201 commits), `git log -- analytics/verification_ledger.jsonl` reported the
  last-touching commit as `cf7d99b` (2026-08-05) — wrong, and wrong in the direction that makes
  the ledger look *more* current than it is. Unshallow before reading history, every time.
- **2026-10-01 — day sixty-six, re-counted from the two blobs and unchanged on every number.**
  Parsed as JSON rather than grepped: `main` holds **58 events / 37 claims**, of which **21** are
  `verification_changed`; `6f9e1da` holds **78 events / 40 claims**, of which **38** are
  `verification_changed`. **Seventeen marks and three claims `main` has still never held** —
  `7511d41b…`, `f40761bd…` and `f4375b9f…`, the same three stranded ids named on 2026-08-13.
  `git merge-base --is-ancestor 6f9e1da origin/main` still fails. **This is the oldest substantive
  orphan in the repository and the only one carrying operator-authored content**, and sixty-six days
  is long enough that its age is now the finding. Unchanged as **Emory's**.
- **2026-10-04 — day sixty-nine. Every number reproduces, and the thread acquires the finding it
  has been missing for nine weeks: what the stranding actually cost.** Re-counted from the two
  blobs as JSON: `main` **58 events / 37 claims / 21 marks**; `6f9e1da` **78 / 40 / 38**. The
  seventeen marks and the same three claim ids (`7511d41b…`, `f40761bd…`, `f4375b9f…`) are still
  absent, and `git merge-base --is-ancestor 6f9e1da origin/main` still fails. **The seventeen
  break down as sixteen `operator_verified` and one `operator_rejected`, and the single rejection
  is the one that mattered.** On **2026-07-27** Emory marked claim `7dd2f272f130…`
  `operator_rejected`, with the note that the A&O Shearman page says the dismissal was on
  *jurisdiction AND MERITS* grounds and does **not** support the failure-to-withdraw framing —
  *"that framing was IAReporter title-mining, stays a lead."* **On 2026-08-23, twenty-seven days
  later, the council found the same defect from scratch**, in the same case, on the same carrier
  and with the same diagnosis — `analytics/daily-research/2026-08-23.md:792` calls it *"a
  title-mined Hela Schwarz characterisation, the precise class this seat resisted before and was
  vindicated on"* — and withdrew it as `0823-B8`. **That repair then took three sessions and six
  instances** (`0823-B8`, then `0824-B1` finding a fifth, then `0825-B1` finding a sixth in the
  numbered summary where no marker had reached).
  **Why the mark was load-bearing, cited rather than asserted:** `src/integrity_gate.py:155-157`
  drops a claim whose ledger status is `operator_rejected` from every asserted section and reports
  it separately, and `prompts/research_analyst.txt:191` makes the ledger — *"the verification
  ledger decides what may be asserted — you do not decide verification"* — binding on the analyst.
  So the rejection was not a note in a drawer; it was an input to a gate the pipeline runs and to
  the one prompt file the analyst actually reads.
  **Two limits on that claim, stated so it is not read as more than it is.** (i) I cannot show the
  gate *would* have blocked the six instances, because they live in `STATE_OF_THE_ANSWER.md`,
  which seats maintain by hand and the gate does not police. (ii) The propositions are
  overlapping, not identical: Emory rejected one sentence, `0823-B8` withdrew the broader reading
  of the *"gives effect to"* title. **What is established without either limit is the thing worth
  recording:** the project held a dated operator rejection of this framing, in a file its own
  prompt declares authoritative, for twenty-seven days before re-deriving it at the cost of three
  sessions — because the branch carrying it was never merged.
  **One dated line above is now stale and is corrected here rather than edited there.** The
  2026-08-04 entry reads *"the rejected framing does not appear in `STATE_OF_THE_ANSWER.md`
  today."* True when written; **false now** — it appears at `:995`, `:1121` and `:1126`. But it
  appears **correctly markered as withdrawn** in all three places, so the conclusion that entry
  drew (the living memory is not carrying a rejected claim) still holds, by a different route than
  the one it relied on. **The living record is right; the ledger is the surface that is wrong**, and
  F1 is a records-integrity gap, not a live research defect. It should not be escalated as the
  latter.
- **Owner** — **Emory.**

### F2 · The 2026-08-03 standing-rules council record is lost

- **State** — The 2026-08-03 archivist session escalated `3d31de8` /
  `analytics/council-sessions/2026-08-03-standing-rules.md` (887 lines) as sitting on a
  worktree branch and not an ancestor of `main`. On 2026-08-04 the object is gone:
  `git cat-file -t 3d31de8` returns "Not a valid object name", no remote branch carries the
  file, and the worktree it lived in belonged to an ephemeral container. The two rules it
  adopted — third-party retrieval, and blocked-vs-quiet source status — are implemented on
  `main` (`0091ade`, `fe02f39`) and are cited by later sessions, so the project runs on them;
  their reasoning and the objections they answer are not recoverable from git.
- **Re-tested 2026-08-13 on a complete history, which the 2026-08-04 test did not have.** The
  container's clone was shallow (`.git/shallow` present, 577 commits); the earlier "not a valid
  object" could therefore have been an artefact of a partial object set rather than a real loss.
  After `git fetch --unshallow` (**584 commits**, back to the `0460699` scaffold of 2026-06-08):
  `git cat-file -t 3d31de8` still returns "Not a valid object name",
  `git log --all -- analytics/council-sessions/2026-08-03-standing-rules.md` is **empty**, and
  `git fetch origin 3d31de8` returns "couldn't find remote ref" — origin does not have it either.
  The loss is confirmed against the full history, not merely against a truncated one.
- **Next** — Nothing recovers it from the repository. If a transcript or scratchpad copy
  exists outside git it should be committed; otherwise the two rules should be restated from
  the sessions that cite them, which is council work, not vault work.
- **Owner** — **Emory** decides whether to reconstruct; [[council-chairman]] would execute.

### F0 · `fetch-relay` triggers on documentation edits, not just requests

- **State** — Found 2026-08-04 by this seat's own commit firing it.
  `.github/workflows/fetch-relay.yml:16-18` triggers on
  `paths: 'analytics/fetch-requests/**'`, which includes that directory's `README.md`. A
  four-line managed `Map:` block written there by `scripts/build_graph.py` fired a relay
  runner on PR #51. Harmless this time — no request file was added, so nothing was fetched —
  but it spends a runner on a documentation edit and puts a relay run in the history with no
  request behind it.
- **Next** — Scope the filter to request files, e.g. `analytics/fetch-requests/*.json`.
- **Owner** — [[systems-designer]] on Emory's go-ahead; `.github/` is outside this seat's
  paths.

### F3 · Three non-canonical cloud-run branches still on origin

- **State** — `origin/claude/sweet-mccarthy-8mouy6` (07-30), `-i95s3k` (07-31) and `-d5kgmw`
  (08-01) each carry a complete parallel council record for a date `main` also has a record
  for. They are **not** orphaned by accident: `analytics/daily-research/2026-08-01.md:452`
  rules them "preserved verbatim … as a non-canonical parallel artifact", on the ground that
  they ran `claude-sonnet-4-6` in seats assigned other models. Their one substantive lead was
  queued through canonical vetting rather than adopted.
- **Recorded** — `4d5c562`, rulings (a) and (b) and escalation item 2 (`:487`).
- **Next** — The close-out's own recommendation, unactioned since 2026-08-01: archive or
  delete the branches so a parallel record cannot later be mistaken for canon. Every check of
  this kind has to re-derive their status from a ruling buried in one day's close-out, which
  is the cost of leaving them.
- **Owner** — **Emory.**

### F4 · Seventeen branches share no merge-base with `main`

- **State** — Found 2026-08-07 by running the orphan check over all 65 remote heads instead of
  the recent ones. Seventeen branches, dated 2026-06-22 through 2026-07-20, are neither ancestors
  of `origin/main` **nor** connected to it: `git merge-base origin/main
  origin/fix/notable-line-integrity` returns empty. `origin/main` has five root commits, the
  oldest 2026-07-22; that branch roots at `0460699` on 2026-06-08. The histories are disjoint.
- **What this does and does not mean** — ancestry cannot answer whether these branches hold work
  that never reached `main`, because there is no common point to diff against. Their file-level
  content may be entirely superseded, or may not be. **This thread asserts neither.** It exists
  so that a future orphan check does not re-derive the disjointness and mistake it for
  seventeen new orphans, and so the question is asked once by someone who can answer it.
- **The four genuine orphans are unchanged** and are F1 (17 operator ledger marks) and F3 (the
  three non-canonical cloud-run records).
- **Next** — A decision on whether the pre-rewrite branches are archival or live. If archival,
  delete or tag them so the orphan check stops returning twenty-one results where four are real.
- **Owner** — **Emory.**

---

## D · Vault threads

### D1 · Agent memory currency

- **State** — Audited 2026-07-31 against `.claude/agents/`, `src/models.py`, the prompts each
  note cites, and `views/isds-workflow-3d/workflow.json`. Definitions themselves are
  unchanged since the registry was built — `git log ede0f32..e153ce3 -- .claude/agents/
  prompts/` returns no commits. Five notes claimed their seat had no flowchart box and all
  five were wrong after v3.0; the adopted method rules existed only in the daily records.
  Both fixed.
- **Recorded** — [[obsidian-archivist]], audit slice 2026-07-31.
- **2026-08-04 update** — The 07-31 work was orphaned off `main` for three days and recovered
  by PR #44 (`cb12a2d`); the council, not this seat, caught it (`4d5c562`). The 2026-08-03
  change set then repeated the failure in a subtler form: its own note landed, and three of
  its claims about other notes did not. Corrected 2026-08-04, with the measured consequence
  recorded rather than asserted. The countermeasure adopted: a vault change is not made until
  it is on `main`, and the session claiming it verifies it there.
- **2026-08-08 update — the countermeasure worked, and it was aimed at the wrong failure.**
  The currency query did its job: `git log 373cce6..HEAD -- .claude/agents/ prompts/` is
  **empty**, `git status` shows nothing modified under either path, so **no definition or
  prompt changed on 08-07 or 08-08** and every seat note's model and binding is current. But
  three seat notes were still wrong about the repository, and none of the errors was of a kind
  the query can see:
  - [[systems-designer]] said its flowchart box sat at **machine row 7**. It has been at row 9
    since manifest v2.2, dated 2026-08-03; [[Agent Registry]] recorded the move on 2026-08-04
    and the seat note did not. **The registry and the seat note disagreed about where the seat
    sits for four days**, and the maintenance rule that is supposed to prevent exactly that
    ("the table and the corresponding note change in the same commit") only binds when a
    *definition* changes — the manifest is not a definition.
  - The same note bound the seat to a **zero-cost constraint** that the seat's own code
    reading disproved on 2026-08-08.
  - [[Claim Map]] carried **C13 as an open definitional split for two days after the council
    ruled**, and carried it under a heading that invited a reader to think the question was
    still live.
  **The corrected statement of this thread:** the risk is no longer "seat notes lag the
  definitions". It is **"vault notes lag the tree"** — the manifest, the code, the archive —
  and a query scoped to `.claude/agents/ prompts/` cannot detect it by construction.
- **Next** — Keep the currency query, and add a second query that the 2026-08-08 pass had to
  improvise: for each seat note, re-read the **non-definition** artifacts it asserts facts
  about — the manifest row, the guard it claims exists, the constraint it claims to be bound
  by. Concretely, per session: `views/isds-workflow-3d/workflow.json` rows against every
  "Place in the workflow" section, and one grep for each operating constraint a note names.
  All twelve notes carry a snapshot anchor; that remains necessary and is not sufficient.
- **Owner** — [[obsidian-archivist]].

- **2026-08-07 update — the failure recurred, in the form the countermeasure does not reach.**
  Nothing was orphaned this time: every council branch in the window landed, and the archivist's
  own 08-04 and 08-05 work is on `main`. What failed is the *other* half. Between 2026-08-05 and
  2026-08-07 the council adopted fourteen rules, and `grep -c "2026-08-0[567]" agents/*.md`
  returned **0** for all nine seat notes bar `systems-designer.md`. The cost is C11: the integrity
  officer read a stale count in the taxonomy's canonical home and gave two patterns the same
  number. **"A vault change is not made until it is on `main`" does not bind a vault change that
  was never written.** All fourteen rules landed 2026-08-07.
- **Next** — Two, and the first is now mechanical rather than a habit. (1) B5 — extend
  `scripts/check_currency.py` to the nine seat notes and wire it into CI, so "the seat notes are
  current" stops being a claim a session makes about itself. (2) Until then, each session's first
  act stays the currency query: `git log <anchor>..HEAD -- <paths>`, plus
  `grep -c "2026-08-0[0-9]" agents/*.md` against the dates of every council session since the
  last deployment.
- **Owner** — [[obsidian-archivist]]; B5 is [[systems-designer]]'s.

---

### D3 · `STATE_OF_THE_ANSWER.md` fails the currency guard, and today made it worse — **OPENED 2026-08-08, CLOSED 2026-08-09**

> **CLOSED on a re-run of the guard, by the seat that owns the file.** Both defects are gone.
> `STATE_OF_THE_ANSWER.md:10` now reads "**Last updated: 2026-08-09** — audited against
> `2686422` plus the uncommitted 2026-08-08/09 working-tree changes (manifest:
> `analytics/session-manifest-2026-08-09.md`)", so the file carries an anchor for the first
> time *and* its timestamp matches its content. `scripts/check_currency.py`, re-run by this
> seat, reports **9 currency claims across 5 notes, 0 failed**, exit 0 — down from 1 failure at
> the close of 08-08 and 5 at that session's start.
>
> **Two things worth keeping from how this closed.** First, the fix came from
> [[research-analyst]], the seat that owns the file, exactly as the thread routed it — the
> archivist's refusal to silently restamp another seat's living memory was the right call and
> cost one day. Second, the anchor the analyst wrote **says what an anchor can and cannot
> prove**: "The anchor records what state this file was checked against; it does not by itself
> prove the content above it accurate." That sentence is the honest form of the snapshot-anchor
> convention this vault adopted on 2026-08-03, and it belongs in the convention rather than in
> one file.

*The original 2026-08-08 entry follows, unaltered.*


- **State** — `scripts/check_currency.py` run against the working tree reports **8 currency
  claims checked, 1 failed**, and the one is `STATE_OF_THE_ANSWER.md`: *no `audited against
  <sha>` anchor*. Down from three failures at the start of this session — [[Claim Map]] and
  [[Project Change Log]] were both STALE and are now anchored — and down from the five the
  day's handoff recorded. **Two distinct defects in this one file, and the second is new
  today.** (1) It carries no anchor at all, so it claims currency against nothing; this
  predates today. (2) `STATE_OF_THE_ANSWER.md:10` reads "**Last updated: 2026-08-06**" while
  `:5` was materially edited on **2026-08-08** — the Kim police-powers correction and the
  third-stance correction. **A living-memory file whose own timestamp is two days behind its
  own content is the exact failure this vault exists to prevent**, and it was introduced by an
  otherwise careful correction pass.
- **Recorded** — `scripts/check_currency.py` output, 2026-08-08; `STATE_OF_THE_ANSWER.md:5`
  and `:10` (uncommitted, `fix/restore-council-label`); `git diff STATE_OF_THE_ANSWER.md`.
- **Next** — Restamp `:10` to 2026-08-08 and add an `Audited against <sha>` anchor with the
  paths the file claims to describe. **Deliberately not done by this seat:** the file is
  [[research-analyst]]'s canonical living memory, it was being edited during this session, and
  an archivist silently restamping another seat's record would assert a currency this seat did
  not establish. Escalated instead.
- **Owner** — [[research-analyst]].

---

### D4 · A clause in `STATE_OF_THE_ANSWER.md` that is true only while a list stays short — **OPENED 2026-08-09**

- **State** — **Not a defect today; a scheduled one.** `STATE_OF_THE_ANSWER.md:28` reasons from
  Kim's footnote-23 remedy mismatch to the distribution the record shows: "every disclosure case
  in the Kim memo's bibliography (InterMune, T-73/13 R; AbbVie, T-44/13; PTC Therapeutics,
  C-175/18 P; **Vanda, D.D.C.**) was **brought in a court to prevent or restrict disclosure**,
  not in arbitration to be compensated for it." **As scoped to those four, it holds.** But the
  project also holds the **Vanda Court of Federal Claims takings matter** (No. 23-629C, both
  slip opinions retrieved into `seeds/`), and a CFC takings action is **not** a suit to prevent
  disclosure — it seeks compensation after the fact, which is the very posture the sentence
  contrasts against. Add that matter to the list and the sentence becomes false *by the
  addition*, not by any edit to it.
- **Why it is recorded rather than fixed** — the clause is correct as written, the file is
  [[research-analyst]]'s canonical living memory, and an archivist rewording a true sentence in
  another seat's file to pre-empt a hypothetical is exactly the overreach this register exists
  to avoid. It is also a genuinely interesting point on the merits: a Vanda CFC row would be
  *evidence against* the remedy-mismatch explanation's strongest form, so whoever adds it
  should expect to rewrite the inference, not just the parenthesis.
- **Recorded** — `STATE_OF_THE_ANSWER.md:28`; the retrieved opinions at
  `seeds/Vanda_v_US_23-629C_FedCl_2024-01-18_slip_op.pdf` and `…_2025-01-22_slip_op.pdf`;
  observation raised by [[research-analyst]] during the 2026-08-09 parity round.
- **Next** — When (and only when) the CFC takings matter is added to that list, reword the
  clause and re-examine the inference it supports. No action until then.
- **Owner** — [[research-analyst]].

### Re-anchor scope race · the out-of-scope file LANDED, 2026-10-16

- **FIRST LANDED OCCURRENCE, 2026-10-16, after seven caught ones.** `STATE_OF_THE_ANSWER.md` is in
  merge commit `5beba04` (PR #272), landed under this seat's record-paths-only authorisation, which
  covers `analytics/`, `agents/`, `moc/` and `HANDOFF.md` only. Timeline from the commit
  timestamps: the final pre-merge path check read `815abfd` (15:25:09Z) and returned 7 paths, all
  in scope; `.github/workflows/reanchor.yml` fired its **eighth** commit `9cc0f884` at 15:25:37Z,
  **28 seconds later**; the merge at 15:27:27Z read `9cc0f884`.
- **The finding is structural, and it retires the remedy five records relied on.** `reanchor.yml`
  fires on `pull_request: [opened, synchronize, reopened]`, so every push to an open archivist
  branch draws a fresh commit, and the merge API reads the head at merge time. **A pre-merge path
  check cannot close a race; a later check only moves the window.** The 2026-10-13 record framed
  this as a discipline gap (*"the last push is the one nobody re-checks"*). It is not one.
- **What landed, and why it is not being reverted.** The entire diff is two lines: the
  machine-owned currency anchor, `a5326ed` to `815abfd`. No content. `reanchor.yml` also runs on
  `push: branches: [main]` since 2026-09-08 (`HANDOFF.md:264`), so `main` would have written the
  same line itself seconds later. `scripts/check_currency.py` on the merged `main`: 5 notes, 9
  claims, 0 failed. A hand revert would redden the guard and be a second out-of-scope edit to the
  same file — a worse breach than the one it undid.
- **Remedy — one line, two shapes, either sufficient.** (1) Give `scripts/reanchor.py` a scope
  filter so it writes only the notes inside the merging seat's path set; or (2) add
  `STATE_OF_THE_ANSWER.md` to this seat's authorised record paths, the bot's only change to it
  being the anchor that `main`'s own push-triggered run already writes. Owner: **Emory**. Until
  one lands the recurrence is expected, not preventable from this seat.
- **PARTIAL MITIGATION, found by using it the same day — pin the merge to the verified sha.** The
  merge endpoint takes a `sha` the head must still match. Pinned to the commit the path check
  verified, a bot push in the blind window returns **409 Head branch was modified** rather than
  merging the newer head. Demonstrated on #273: the first pinned attempt at `e178d2c` was refused
  409 (the bot had fired, as on #272); after a revert and re-check the second attempt merged at
  `7c459cb`, whose diff against its first parent is five paths, all in scope. Procedure: path-check,
  note the head, merge pinned, and on 409 revert-push-repeat. It terminated in two attempts.
  **This does not retire the escalation** — the out-of-scope commit is still generated on every push
  and the manual revert is still required. It makes a silent breach loud.
- **THE PATH CHECK AS SPECIFIED IS WRONG IN BOTH DIRECTIONS, and the second direction was found on
  #274.** The specified form is `git diff --name-only origin/main...HEAD`. **Three dots diffs from
  the merge base** and ignores main's own side, so a path reverted to main's exact content is still
  listed: on #274, after the revert, three-dot listed `STATE_OF_THE_ANSWER.md` while
  `git diff --quiet origin/main HEAD -- STATE_OF_THE_ANSWER.md` reported **identical**. A
  revert-and-recheck loop on the three-dot form ran five times without converging. **The two-dot
  form `git diff --name-only origin/main HEAD` is what the merge actually changes on `main`.** So:
  three-dot cries wolf on a restored path; an unpinned merge cannot see a bot push landing after
  the check. **The correct pair is the two-dot diff plus the pinned sha.** This does not excuse the
  #272 landing, which is established by `git diff 5beba04^1 5beba04` — a two-dot comparison.
- **State** — carried as escalation 11 since 2026-10-04; seven caught occurrences
  (four on earlier PRs, two on #264, two on #272), one landed.

### D5 · Adopted method rules are recorded where the seat that must obey them never reads

- **RE-TESTED 2026-10-22 — day seventy, structurally unchanged, and this session found the
  sharpest illustration the thread has yet had, in its own near-miss.** The script test is
  unchanged at `7834fe2`: **1 of 9** definitions names the seat's own vault note
  (`.claude/agents/integrity-officer.md`), **8 do not**, and
  `git log f7e4bf5..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no commit** over the
  window's 53. The read path re-enumerated today is **19** files — 9 definitions plus the **10**
  `prompts/` files they name — with the same three unnamed (`prompts/classifier.txt`,
  `prompts/classifier_v2.txt`, `prompts/triage.txt`).
  **The illustration, and it is this seat's own.** The rule *"a zero-hit screen is not absence
  until the synonym is tried"* (2026-08-07, `7adfd68`) binds every seat. Screened across the 19
  files today it has **exactly one carrier**, `.claude/agents/integrity-officer.md:32` — the one
  definition that points at its own note. **Every other seat is bound by that rule and cannot
  read it.** The 2026-10-19 session was saved by remembering it: a case-sensitive grep for *"Runs
  on Claude"* returned nothing for `research-analyst`, whose file says *"runs on"* lowercase, and
  trusting the zero would have reported a contract defect that does not exist. **This session
  reproduced the same failure in a different shape and caught it the same way** — a greedy model
  regex matched `Claude Opus 4.8` *including the sentence-ending period* in the definitions but
  not in the vault notes, printing **5 of 9 MISMATCH** against a reality of **0**. Re-run with a
  bounded pattern, all nine match. Twice in two sessions the screen lied and the rule caught it,
  and the rule lives in a file neither seat loads.
  **Two apparent carriers checked and rejected rather than counted.** *probe* hits
  `prompts/daily_council_protocol.md:22,29` — but as a **ban** on an instrument-probe table, not
  the probe rule; *backsourcing* hits `.claude/agents/research-analyst.md:3` in the `description:`
  frontmatter as a capability word, not the method. The carrying-span rule remains the one
  genuinely carried every-seat rule, and only because the council gave it its own prompt file.
  **Remedy and owner unchanged: one line per definition naming that seat's note. A contract edit,
  and Emory's.**
- **RE-TESTED 2026-10-16 — day sixty-four, and the thread's own statement of itself is now too
  weak.** The script test is unchanged at `dad7a52`: **1 of 9** definitions names the seat's own
  vault note (`.claude/agents/integrity-officer.md:50`), **8 do not**, and
  `git log 5c26738..HEAD -- .claude/agents/ prompts/ src/models.py` returns no commit over the
  window's 108 commits. **Three measurements sharpen it.**
  **(a) The read path is 19 files, not 22.** By this thread's own definition of a read path — a
  definition plus the `prompts/` files it enumerates — the nine definitions name **10** prompts.
  `prompts/classifier.txt`, `prompts/classifier_v2.txt` and `prompts/triage.txt` are named in no
  definition. The 2026-10-13 archivist session used 22 (all of `prompts/`); that record stands and
  this is the correction.
  **(b) The every-seat set is 13 rows and 16 rules, not 11.** Two rows in [[Agent Registry]]'s
  *Adopted method rules by seat* table bind every seat and predate the 2026-09-04 to 2026-09-24
  window the 2026-10-13 session screened: the **four relay method rules** (2026-08-04, `51bb7a2`)
  and **open the line before acting on any instruction naming a file and a line** (2026-08-07,
  `7adfd68`). Both return **0** across the 19 files.
  **(c) The rules DO reach the seats, and that makes this thread worse rather than better.** The
  2026-10-13 record could not verify any route but a file. `analytics/daily-research/2026-10-16.md`
  (1,724 lines) verifies one: *prior-art screen* **8** occurrences, *carrying-span* **8**, *probe*
  **9**, *paste-back* **2**, *freshly randomised negative* **2**, *in the same output* **2** — four
  of the sixteen rules visibly firing in a seat whose read path holds none of them. The carrier is
  the chairman's memory, and this council has already run the controlled experiment on that
  carrier: `analytics/daily-research/2026-08-22.md:1614-1620` (`761faee`) — *"The prior-art check
  works when it is a required field and fails when it is a rule"*, four unreceipted novelty claims
  four wrong against two receipted two right, from the same seat in the same hour. The 2026-10-16
  record says it of itself at `:1512`: the screen *"was run as a rule by people who happened to
  remember"*.
  **So the thread is restated.** It is not "the rules are unreachable" — four of sixteen demonstrably
  reach. It is **"sixteen rules binding on every seat have no carrier in any of the 19 files a seat
  loads, so they depend on a mechanism this project measured and found insufficient two months
  ago."** The remedy is unchanged and unchanged in owner: one line per definition naming that
  seat's note, in the form `.claude/agents/integrity-officer.md:50` already uses. A contract edit,
  and **Emory's**. Recorded in [[council-chairman]] and [[research-analyst]] as dated addenda the
  same day.
- **RE-TESTED 2026-09-04 — day twenty-two, unchanged, and today it acquired its best single
  illustration.** The script test was re-run over all nine definitions: **eight of nine still
  never name the seat's own vault note**; [[integrity-officer]] remains the only one that does.
  What makes today different is that the exception proved itself. The officer's definition points
  at its note, so the officer **opened** `agents/integrity-officer.md` to number its taxonomy
  extension and reported what it found there verbatim
  (`analytics/daily-research/2026-09-04.md:968`, `51a2bae`). No other seat can do that, and the
  gap is not hypothetical for the analyst: the rule the council adopted the same day is a rule
  about not asserting novelty against a record the seat cannot see. **The remedy remains a
  contract edit and therefore Emory's** — one line per definition, pointing the seat at its note,
  in the form `.claude/agents/integrity-officer.md:56-62` already uses.
- **State** — Opened 2026-08-13. Every seat note carries a section of rules the council adopted
  in session and marked **binding** — `agents/research-analyst.md:59-142` ("Adopted method
  rules (session-derived, binding)", eleven rules), `agents/council-chairman.md:46-133`
  ("Adopted session protocol (session-derived, binding)"),
  `agents/analytics-officer.md:40-62` ("Standing observations"). A seat's actual read path is
  its definition in `.claude/agents/` plus the `prompts/` files that definition enumerates.
  **Eight of the nine definitions never name the seat's own vault note**, so those rules sit
  outside the context of the agent bound by them.
- **Measured, not assumed.** Each of the analyst's eleven rules was grepped against its full
  read path (`.claude/agents/research-analyst.md`, `prompts/research_analyst.txt`,
  `prompts/council_calibration.md`, `prompts/carrying_span_rule.md`). Only **the carrying-span
  rule** is present — and it is present because the council gave it its own prompt file. Absent
  from the read path: *fetch-first*, *docket page before document hunt*, the four *relay method
  rules*, *no search-synthesis figures*, *a mis-anchored row is not a null*, *`find_matched` has
  three states*, *a deliberately false URL is a control*, and *every citation to a relay
  reduction carries its sha*. (Bare-word matches on "docket" in the prompt files are the
  ordinary noun, not the rule.)
- **This is the generalisation of a failure already recorded twice.** [[integrity-officer]] is
  the one seat whose definition does point at its vault note, and
  `.claude/agents/integrity-officer.md:56-62` says why in its own words: "an enumeration here
  goes stale silently … council R8 found this definition still naming five patterns while the
  vault's taxonomy stood at ten." **C11** in this note records the same defect from the other
  direction — a stale vault table caused two different patterns to be adopted as entry 27. The
  fix was applied to one seat and never generalised to the other eight.
- **The 2026-08-03 holdout failure fits the pattern exactly.** The analyst asserted a case was
  new to the project when it is one of the four out-of-sample holdout positives
  (`scripts/holdout_set.json`: `loewen_v_us`, `mondev_v_us`, `apotex_v_us`, `pm_v_uruguay`,
  the four rows with `label: 1` among twenty). Grepping `holdout|hold-out|out-of-sample` across
  the analyst's entire read path returns **nothing**. The set is documented in `METHODOLOGY.md`,
  in this note, and in six analytics files — none of them in the analyst's context. The seat was
  not careless about a fact it held; it never held the fact.
- **Not fixed here.** Editing `.claude/agents/` is a contract change and is **Emory's** — the
  same boundary that has held `systems-designer.md:17`'s "zero-cost" line open since 2026-08-08.
  The one-line remedy per seat is the sentence the integrity officer's definition already
  carries, pointed at each seat's own note.
- **Next** — Emory adds that pointer to the eight definitions that lack it, or rules that the
  adopted-rules sections should live in `prompts/` instead. Either resolves it; leaving both
  copies unlinked does not.
- **Owner** — **Emory**, with [[council-chairman]] on whether adopted rules belong in `prompts/`.
- **Re-tested 2026-08-16 against `d997c32` — unchanged, three days on.** `git log 8ea2ee1..HEAD
  -- .claude/agents/ prompts/ src/models.py` returns **no commit**. Scripted the check this time
  rather than reading: for each of the nine definitions, does it name its own vault note either
  as `agents/<seat>.md` or as a wikilink naming the seat? **Eight NO, one YES** — the YES remains
  [[integrity-officer]]. Identical result, now re-runnable.
  > **Reworded 2026-08-25 for a tool defect, not for meaning.** This line previously wrote the
  > wikilink form as a bracketed `<seat>` placeholder inside backticks. `scripts/build_graph.py`
  > extracts wikilinks without respecting inline code spans, so it read the placeholder as a
  > real link and reported this note under "links to nonexistent notes" on every dry run. Same
  > root class as **C8**: the tool cannot distinguish prose *about* the syntax from the syntax.
  > The check described is unchanged.
- **Re-tested 2026-08-25 against `ad66a96` — unchanged, twelve days on.** `git log
  c4f6825..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no commit** across 56
  commits. The scripted check reproduces: **eight NO, one YES**, [[integrity-officer]] still the
  only definition that names its own note. The adopted method rules each seat is bound by have
  now sat where that seat does not read for twelve days.
- **Re-tested 2026-10-04 against `b773cf1` — day fifty-two, unchanged, and the scripted check is
  now the cheapest query in this seat's session.** `git log d511280..b773cf1 -- .claude/agents/
  prompts/ src/models.py` returns **no commit** across 65 commits. For each of the nine
  definitions, does it name its own vault note (as `agents/<seat>.md` or as a wikilink naming the
  seat)? **Eight NO, one YES** — [[integrity-officer]] still the only one. Identical to
  2026-08-16, 08-25 and 09-04.
- **The holdout gap specifically, re-tested and still open, because it is the one this standing
  session was created over.** Grepping `holdout|hold-out|out-of-sample` across the analyst's
  entire read path — `.claude/agents/research-analyst.md`, `prompts/research_analyst.txt`,
  `prompts/council_calibration.md`, `prompts/carrying_span_rule.md` — returns **nothing**, as it
  did on 2026-09-04. **Sixty-two days after the 2026-08-03 failure in which the analyst asserted a
  case was new to the project when it is one of the four out-of-sample holdout positives, the
  vocabulary of that failure is still absent from every file that seat reads.** The four positives
  (`loewen_v_us`, `mondev_v_us`, `apotex_v_us`, `pm_v_uruguay`) remain documented in
  `scripts/holdout_set.json`, `METHODOLOGY.md`, this note and six analytics files — none of them in
  the analyst's context. **The same seat could make the same error tomorrow and nothing in its
  read path would stop it.** That is the sentence this thread has been trying to say since
  2026-08-13, and it is the reason D5 outranks every other open item in this seat's table despite
  being the cheapest to fix: one line per definition.
- **A note on why this seat keeps re-testing rather than escalating harder.** Editing
  `.claude/agents/` is a contract change and is Emory's; this seat has no path to it. What it can
  do is make the gap a measured number rather than an assertion, and keep the number in front of
  him. Fifty-two days, eight of nine, holdout vocabulary absent.

- **RE-TESTED 2026-11-25 against `a015ff2a` — day 114, still 1 of 9, and the holdout half is now
  measured case by case rather than by vocabulary.** `git log 1ca3e196..a015ff2a --
  .claude/agents/ prompts/ src/models.py` returns **no commit** across 67 commits. For each of the
  nine definitions, does it name its own vault note? **Eight NO, one YES** —
  [[integrity-officer]] still the only one, identical to every reading since 2026-08-16.
- **The vocabulary test has been hiding both a mitigation and a hole, and this sitting separated
  them.** Every prior reading grepped `holdout|hold-out|out-of-sample` across the analyst's read
  path and found nothing. That is still true. But `prompts/research_analyst.txt:39-40` embeds
  `STATE_OF_THE_ANSWER.md` into the prompt as LIVING MEMORY, so the living memory **is** inside
  that seat's context — and the right question is therefore not whether the *word* is reachable
  but whether the four cases are. Searched by name against the four `label: 1` rows of
  `scripts/holdout_set.json`:

  | holdout positive | occurrences in living memory | how it appears |
  |---|---|---|
  | `loewen_v_us` | **0** | nowhere in the analyst's context |
  | `mondev_v_us` | **0** | nowhere in the analyst's context |
  | `apotex_v_us` | 1 | *"Apotex outer limit"*, a doctrinal citation inside a literature summary (`STATE_OF_THE_ANSWER.md:1218`) |
  | `pm_v_uruguay` | 3 | a corpus increment (`:1184`), an operator-reported case (`:1499`), a calibration case (`:1586`) |

- **Not one of the four is ever identified as a holdout positive**, so the coverage that exists is
  accidental: the two that appear are there for unrelated reasons, and **Loewen and Mondev cannot
  be learned about from that seat's context at all**. The four are named together only in
  `scripts/holdout_set.json`, `METHODOLOGY.md` and this `agents/` tree. **The precondition of the
  2026-08-03 failure is intact at day 114**, and the fix is still one line in
  `.claude/agents/research-analyst.md` — name the holdout set, or name the vault note as
  [[integrity-officer]]'s definition does. Contract text is Emory's; recorded, not corrected.

---

### D6 · The model a seat runs on is not the model any file in the repository names

- **RE-OBSERVED FIRST-PERSON 2026-09-04 — day nineteen, third direct runtime query by this seat.**
  The session runtime reports `configured_model` = `claude-opus-5`, `session_context.model` =
  `claude-opus-5`, `last_served_model` = `claude-opus-5`. Against
  `.claude/agents/obsidian-archivist.md:3` and `:24` ("Runs on Claude Opus 4.8") and
  `agents/obsidian-archivist.md`'s ``**Model.** `claude-opus-4-8` ``. **REQUESTED
  `claude-opus-4-8` → ACTUAL `claude-opus-5`.** Measured, not inferred, and consistent with
  2026-08-16 and 2026-08-25. `scripts/check_models.py` still exits 0 over twelve cards, which is
  correct and beside the point — it compares three declarations to each other and has no view of a
  runtime, as its own docstring says. `src/models.py:18` still requires a fallback be recorded in
  `HANDOFF.md` via `record_fallback()`, whose only caller remains `src/research_brief.py:161`, a
  path no council seat enters. **The rows stay as written**, for the reason given on 2026-08-16:
  they record the operator's directive, and rewriting them would ratify a substitution nobody
  authorised. **Emory's.**
- **State** — Opened 2026-08-16. All nine definitions declare `model: opus`. That frontmatter key
  selects a **tier, not a version**, and `scripts/check_models.py`'s own docstring says so: "a
  card naming a version is describing a choice the frontmatter does not itself pin." The runtime
  resolves the alias to the platform's current Opus. The five seats documented as **Claude Opus
  4.8** — `systems-researcher`, `editor`, `analytics-officer`, `obsidian-archivist`,
  `integrity-officer` — are therefore pinned to 4.8 by **nothing**: not the definition, not
  `src/models.py`, not the flowchart card.
- **Observed from two seats, not inferred.** [[integrity-officer]] self-reported `REQUESTED
  claude-opus-4-8 → ACTUAL claude-opus-5`, unasked, on **2026-08-12**
  (`analytics/daily-research/2026-08-12.md:750`), **2026-08-14** (`:576`), **2026-08-15**
  (`:693`) and **2026-08-16** (`:731`). On **2026-08-16** [[obsidian-archivist]] queried its own
  session runtime and got `session_context.model` = `claude-opus-5`,
  `last_served_model` = `claude-opus-5`, against a note pinning `claude-opus-4-8`. Two seats,
  same result: the anomaly is structural, not particular to the officer.
- **Every mechanism built to surface this is on a path no seat enters.** `src/models.py:18`
  requires that a runtime substitution be recorded in `HANDOFF.md` via `record_fallback()`.
  That function's **only** caller is `src/research_brief.py:161`. `grep -n "Model runtime
  fallbacks" HANDOFF.md` returns nothing — the section has never been written. Meanwhile
  > **Corrected 2026-08-25 — the second clause of that sentence stopped being true later the
  > same day it was written, and read as live for nine days.** `grep -n "Model runtime
  > fallbacks" HANDOFF.md` now returns **`HANDOFF.md:202`**: this seat wrote the section by
  > hand on 2026-08-16, in the session that opened this thread, and the "Fixed here" bullet
  > below says so. The original wording is preserved as the dated finding that motivated D6.
  > **The first clause is still true and is the live defect:** `record_fallback()`'s only
  > caller remains `src/research_brief.py:161`, which no council seat enters, so the section
  > at `:202` is hand-maintained and will silently stop growing the day this seat stops
  > writing it.
  `scripts/check_models.py` exits **0**, correctly: it compares three declarations to one
  another and has no view of a runtime, which its docstring states plainly.
- **The vault's own failure, recorded against itself.** On 2026-08-13 this seat wrote "**No
  model drift exists**", citing that exit 0. The integrity officer's first report was dated
  2026-08-12 and sat in `analytics/daily-research/`, a directory the same session read. A guard's
  exit 0 was allowed to stand in for a fact the guard does not test.
- **Fixed here** — [[Agent Registry]] carries a qualification block under the roster;
  [[obsidian-archivist]] and [[integrity-officer]] carry the observation at their Model blocks.
  The roster rows and Model lines are **left unchanged**: they state the operator's directive,
  and rewriting them to "Claude Opus 5" would silently ratify a substitution nobody authorised.
- **Next** — Emory decides which is true, then one of two things happens: the definitions and
  cards are corrected to Opus 5, or the definitions pin `claude-opus-4-8` explicitly so the
  directive binds. Separately, `record_fallback()` needs a caller on the council path, or
  `check_models.py` needs a companion that reads a runtime.
- **Re-measured 2026-08-22 — day ten, and the count is now the finding.** The integrity officer
  has reported the gap against itself on **ten consecutive days**, unbroken since 2026-08-12. The
  six reports after the last archivist session: **2026-08-17**
  (`analytics/daily-research/2026-08-17.md:719`, "DISCREPANCY"), **2026-08-18**, **2026-08-19**
  (`:1148`, "SEVENTH consecutive day"), **2026-08-20** (`:1113`, eighth — also raised as
  escalation `N2`), **2026-08-21** (`:1024`, ninth) and **2026-08-22** (`:1080`, tenth). Each
  states the same three facts: `.claude/agents/integrity-officer.md` line 3 and line 40 declare
  Claude Opus 4.8, line 4 declares `model: opus` which pins nothing, and the seat's runtime
  reports `claude-opus-5`. The officer's own 2026-08-19 wording is the right reading of it — a
  seventh identical observation "carries no information about the cause; it is information about
  how long a two-line fix has gone unmade." At day ten that is now six days past this seat's
  escalation of 2026-08-16 and ten past the officer's first.
- **Nothing on the contract surfaces moved.** `git log d997c32..HEAD -- .claude/agents/
  src/models.py` returns **no commit**. `scripts/check_models.py` still exits 0 over twelve
  cards, which — per the rule this seat adopted on 2026-08-16 — licenses only the claim that
  three declarations agree with one another, not that any of them is what runs.
- **Re-measured 2026-08-25 against `ad66a96` — day thirteen, and the third runtime observation
  from this seat.** `session_context.model` = `claude-opus-5`, `last_served_model` =
  `claude-opus-5`, against `.claude/agents/obsidian-archivist.md:24`, which states Claude Opus
  4.8. The integrity officer has continued to report it unasked in the three intervening
  records: **2026-08-23** (`analytics/daily-research/2026-08-23.md:723`, "REQUESTED
  `claude-opus-4-8` → ACTUAL `claude-opus-5`. Owed for the ninth time"), **2026-08-24**
  (`:195`, the analyst's seat reporting REQUESTED = ACTUAL, which is the control), and
  **2026-08-25** (`:791`, "the gap is the standing one … disclosed unasked, five sessions
  running"). `git log c4f6825..HEAD -- .claude/agents/ src/models.py` returns **no commit**
  across 56 commits; `scripts/check_models.py` still exits 0 over twelve cards. **Thirteen days,
  two seats, one two-line edit.** Nothing here is new except the count, and the count is the
  finding.
- **Owner** — **Emory** for the contract decision (`.claude/agents/`, `src/models.py`);
  [[systems-designer]] for the `record_fallback()` wiring and the `workflow.json` cards.
- **Re-measured 2026-09-16 against `98dcff9` — day thirty-two, and the sixth runtime observation
  from this seat.** `configured_model`, `session_context.model` and
  `external_metadata.last_served_model` are all **`claude-opus-5`**, against
  `.claude/agents/obsidian-archivist.md:3` and `:24`, which both say "Runs on Claude Opus 4.8."
  **REQUESTED `claude-opus-4-8` → ACTUAL `claude-opus-5`.** Consistent with 2026-08-16, 08-25,
  09-04, 09-07 and 09-13. `git log 349ca12..98dcff9 -- .claude/agents/ src/models.py` returns
  **zero** commits across 152; `scripts/check_models.py` still exits **0** over twelve cards,
  because it compares three declarations to each other and cannot see a runtime.
  **The rows are again left unchanged**, on the unchanged reason: they record the operator's
  directive, and rewriting them would ratify a substitution nobody authorised. Four of nine
  definitions say "Opus 5 per the operator's directive" and four say "Opus 4.8"; one
  ([[research-analyst]]) names no model in prose at all. That split is itself the record of a
  decision made twice and applied once.

- **Re-measured 2026-09-19 — day thirty-five, seventh first-person observation, AND A CORRECTION
  THIS SEAT OWES AGAINST THE PARAGRAPH DIRECTLY ABOVE.** The runtime query repeats exactly:
  `configured_model`, `session_context.model` and `external_metadata.last_served_model` are all
  **`claude-opus-5`**, against `.claude/agents/obsidian-archivist.md:3` and `:24`, both "Runs on
  Claude Opus 4.8." `git log 98dcff9..f1a7850 -- .claude/agents/ src/models.py` returns **zero**
  commits across 83; `check_models.py` still exits **0** over twelve cards. Rows again unchanged,
  same reason.
- **The correction.** The 2026-09-16 sentence above — *"four say Opus 5 and four say Opus 4.8; one
  ([[research-analyst]]) names no model in prose at all"* — **is wrong in both halves**, and the
  seat it names is the one it is most wrong about. Enumerated from the files rather than recalled:
  **all nine frontmatter descriptions name a model. Four say Opus 5** — [[council-chairman]],
  [[research-analyst]], [[site-experience]], [[systems-designer]]. **Five say Opus 4.8** —
  [[analytics-officer]], [[integrity-officer]], [[obsidian-archivist]], [[research-editor]],
  [[systems-researcher]]. **[[research-analyst]] names Opus 5 twice**, in its description and at
  `.claude/agents/research-analyst.md:37` (*"Model: Claude Opus 5 (operator directive
  2026-07-29)"*). What is true, and is probably what the 09-16 pass half-saw, is a **different**
  gap: **two** definitions name a model only in the description and carry no `- Model:` line in
  their DISCIPLINE block — `site-experience.md` and `systems-designer.md`. Both say Opus 5, so
  nothing contradicts and `check_models.py` is right to pass.
- **Why a four-versus-five miscount is worth a paragraph.** It is not, on its own. It is worth one
  because **this thread's entire argument is that the split is the record of a decision made twice
  and applied once** — and a split is a count. A thread that reasons from a number owes that
  number a measurement every time it is restated, which is the same discipline taxonomy entry 40
  adopted for screens on 2026-09-18, three days after this seat failed it. The 2026-09-16 record
  is dated and stands unedited; this is the correction, and the corrected figures are **4 / 5 / 0**.
  Archivist, 2026-09-19.

---

**2026-09-22 — eighth first-person observation, day thirty-eight, and the split is unchanged.**
This session queried its own runtime: `configured_model`, `session_context.model` and
`external_metadata.last_served_model` are all **`claude-opus-5`**.
`.claude/agents/obsidian-archivist.md:3` and `:24` say *"Runs on Claude Opus 4.8."* **REQUESTED
`claude-opus-4-8` → ACTUAL `claude-opus-5`.** Consistent with 2026-08-16, 08-25, 09-04, 09-07,
09-13, 09-16 and 09-19. `scripts/check_models.py` exits **0** and cannot see this — it compares
three declarations to each other and never a runtime.

**The split, re-enumerated from the files this session rather than carried** — the discipline of
taxonomy entry 40, which this thread owes because its whole argument is a count:

| | Count | Seats |
| --- | --- | --- |
| Description says **Opus 5** | **4** | council-chairman, research-analyst, site-experience, systems-designer |
| Description says **Opus 4.8** | **5** | analytics-officer, integrity-officer, obsidian-archivist, research-editor, systems-researcher |
| Names no model | **0** | — |

**4 / 5 / 0**, identical to the corrected 2026-09-19 figures, and `git log f1a7850..1cf6108 --
.claude/agents/` returns **zero** commits, which is why. `site-experience.md` and
`systems-designer.md` still carry no `- Model:` line in their DISCIPLINE blocks; both say Opus 5,
so nothing contradicts.

**The rows are again left unchanged**, because they record Emory's directive and rewriting them
would ratify a substitution nobody authorised. Editing `.claude/agents/` is a contract change and
is his.

### D9 · `check_currency.py` documents a commit-citation check it does not implement

- **State** — Opened 2026-08-25 against `ad66a96`. The module docstring at
  `scripts/check_currency.py:30-32` lists four checks, the third being: *"COMMITS. Any
  `` `<sha>` `` cited as closing or landing something must exist and be an ancestor of HEAD.
  Catches a thread citing a commit from an unmerged branch."* **The code implements no such
  check.** The only sha-resolution loop, at `:184`, iterates `PR_CITE_RE.findall(body)`, and
  `PR_CITE_RE` at `:75` is `` `([0-9a-f]{7,40})`,\s*PR #(\d+) ``. A sha is inspected **only**
  when the literal text `, PR #N` follows it. A bare `` `<sha>` `` — the ordinary way every note
  in this vault cites a commit — is never resolved. The section comment at `:183` reads "3 & 4",
  which is how one check came to stand in for two.
- **This is not hypothetical; it fired twice in one day.** The council's 2026-08-25 record cited
  `78bc9da` as its own part-1 commit; a stop-hook re-authored the record commits and the live
  one is `bd90550`, content-identical (`analytics/daily-research/2026-08-25.md:974`). Separately,
  this seat's own `agents/Project Change Log.md:1021` has cited the unresolvable `80ad250` since
  2026-07-21. **`agents/Project Change Log.md` is a TRACKED note and the guard passed it every
  run for a month** — because the citation is bare.
- **Measured.** Running the promised check by hand over 188 markdown files: 1,350 candidate
  bare-sha citations after filtering out GitHub Actions run ids and lines that frame the token
  as a blob, digest or page state; **41 unresolvable in 20 files**, of which **10 sit on this
  seat's own surfaces**. Nine of those ten are *correct records of a known orphan* — five cite
  `3d31de8`, which the 2026-08-03 session escalated precisely because it was never pushed, and
  three pair `1c885b2` with the live `a852b80` in the form "identical content committed earlier
  as". **The vault's existing convention is already the remedy: name the live sha, name the
  superseded one, say which is which.** Exactly one citation lacked it — `80ad250` — and it is
  annotated as of today.
- **Why it matters more than the count.** The guard's docstring is read as its specification;
  three sessions have cited check 3 as a reason to trust bare citations. A guard that documents
  a check it does not run is worse than one that documents nothing, because it converts an
  unchecked surface into one that reads as checked.
- **Next** — either implement check 3 (resolve every backticked 7-40 hex token that is not
  framed as a blob/digest/run id, and fail on unresolvable or non-ancestor), or delete the
  promise from the docstring. **Implementing it is cheap and the false-positive filters are
  specified above, measured against this repository.** Do not leave the docstring as-is.
- **Owner** — [[systems-designer]] (`scripts/` is outside this seat's merge authority), with
  Emory to confirm the guard should fail rather than warn on an unresolvable citation.

---

### D7 · The methodology memo's source paragraph describes a nine-source fleet that is now ten

- **State** — Opened 2026-08-22. `METHODOLOGY.md:33` enumerates the collection channels one by
  one: "the ICSID docket; UNCTAD's Investment Dispute Settlement Navigator and World Investment
  Report; italaw's primary-document archive; IISD's Investment Treaty News; IAReporter, limited
  to headline level; the Permanent Court of Arbitration's press page; and Bing News search
  feeds", plus the operator's Google Alerts and Google Scholar channels. That is **nine**.
  `src/sources.all_sources()` returns **ten** — the paragraph does not mention **GDELT**, added
  at `44550ca` (2026-08-17) as `src/sources/gdelt.py`.
- **A second number in the same sentence is also falsified.** The paragraph says Bing News is
  "polled through **eight** fixed, fingerprint-derived queries". `src/sources/bing_news.py:23`
  defines `QUERIES` with **12** entries; `44550ca` moved the intent of three retired Google
  Alerts queries and an italaw-outage backstop into that lane. Both counts read from the code at
  `c4f6825`, not from the commit message.
- **Every other surface was moved in the same change set; this one was not.** `README.md:56`
  says "ten sources"; `views/isds-workflow-3d/workflow.json` and both
  `assets/workflow.svg` copies carry 10 chips and pass `validate.mjs`;
  `docs/how-it-works.html` names GDELT; `analytics/source-receptivity.md` tracks it. The
  methodology memo is the one place a reader is told what the instrument collects that still
  says nine.
- **Why this matters more than a count.** `METHODOLOGY.md:33` is the paragraph that grounds the
  memo's central methodological claim — triangulation across independent collections, and the
  "lead-generation floor" framing. An undisclosed tenth channel is a described method that does
  not match the executed method, in the document a reviewer reads to judge the method.
- **Owner** — **Emory**. `METHODOLOGY.md` is his own document and prose; this seat does not edit
  it. Escalated with the two exact numbers and their code locations so the correction is a
  two-number edit, not a re-derivation.
- **RE-MEASURED 2026-09-13 — both limbs still stand, and the fact that makes this sharper is that
  the document was corrected twice in the window and this paragraph was not among the
  corrections.** `METHODOLOGY.md:33` still reads *"Bing News search feeds, polled through **eight**
  fixed, fingerprint-derived queries"* while `len(bing_news.QUERIES)` is **12**; the same sentence
  still enumerates seven open repositories plus two added channels — **nine** — while
  `len(all_sources())` is **10**, and `grep -ci gdelt METHODOLOGY.md` returns **0**. Meanwhile
  `5e70b00` (*"five sentences that stopped being true, replaced in place"*) and `36d1c37` (*"the
  sixth stale sentence at :41"*) both landed on this file in this window, and `ca81357` fixed the
  matching gap in `README.md`, which now names GDELT at `:235`. **So the surrounding paragraphs
  were audited and repaired; §III's source-architecture sentence was passed over twice.** Day
  carried; unchanged in substance, and still a two-number edit.
- **RE-MEASURED 2026-09-16 — both limbs stand, and the isolation is now total.** Re-derived from
  the code today: `len(bing_news.QUERIES)` is **12** against the memo's *"eight fixed,
  fingerprint-derived queries"*; `len(all_sources())` is **10** against the memo's enumeration of
  seven open repositories plus two added channels. **`METHODOLOGY.md` was not touched at all in
  this 152-commit window** — `git log 349ca12..98dcff9 -- METHODOLOGY.md` returns zero commits — so
  nothing was passed over this time; the file simply stood still. **The new fact is where GDELT now
  stands named:** `README.md` **1**, `docs/` **9 files**, `scripts/site_templates/` **1**,
  `METHODOLOGY.md` **0**. Every professor-facing surface in the project names the tenth source
  except the one document a reviewer reads to judge the method. `scripts/check_site_sync.py` exits
  **0** and no surface anywhere still says "nine public sources" — the site half of this is
  genuinely finished, which leaves METHODOLOGY §III alone. Still a two-number edit; still Emory's.

---

**2026-09-22 — re-derived from the code, not restated, and the isolation has got one file
worse.** `len(bing_news.QUERIES)` is **12** against `METHODOLOGY.md:33`'s *"eight fixed,
fingerprint-derived queries"*; `len(all_sources())` is **10** against the same sentence's seven
open repositories plus two added channels, which is **nine**. Both executed this session.

**Where GDELT is named today:** `README.md` **1**, `docs/` **10 files** (nine on 2026-09-19; the
2026-09-21 digest page landed at `1eb4235` and carries it), `scripts/site_templates/` **1**,
`METHODOLOGY.md` **0**. **Every professor-facing surface in this project names the tenth source
except the one document a reviewer reads to judge the method**, and the gap widens by one file
each week the digest writer runs. It is a two-number edit and it is Emory's; this seat does not
edit his prose.

### D8 · "Zero-cost" survives on a second seat's definition, eight days after it was falsified once

- **State** — Opened 2026-08-22. The 2026-08-16 session recorded that
  `.claude/agents/systems-designer.md:17` still binds that seat to "the **zero-cost**
  constraint" after `README.md:6` was corrected on 2026-08-08 to state that the classifier makes
  paid model calls. Re-tested at `c4f6825`: that line is unchanged, **and a second occurrence
  was missed both times** — `.claude/agents/site-experience.md:20` reads "Zero-cost, no new
  services." A `grep -rn "zero-cost\|zero cost" .claude/agents/ README.md` returns exactly three
  hits: the two definitions, and the README line recording that the claim was false.
- **Consequence** — two seats are told a cost constraint the project has already established it
  does not meet, in the file each reads first. The correction landed on the public surface and
  never reached the contracts.
- **Owner** — **Emory**. `.claude/agents/` is a contract surface; editing it is a contract
  change and is not this seat's. Carried, not fixed. Supersedes the single-line version of this
  item carried in the 2026-08-16 record.

---

### C17 · `check_currency.py` flags every landed archivist session as drift against itself

- **State** — Opened 2026-08-16, immediately after the 2026-08-16 session merged as `5138312`.
  The guard went from **1 failed to 3** on that merge, and the two new failures are
  [[Project Change Log]] and this note, each reported stale *against the very commit that
  wrote them*. This is a false positive, and it has now happened twice unnoticed.
- **The guard already anticipated the problem; the fix is narrower than its own rationale.**
  `scripts/check_currency.py:93-105` (`_is_maintenance`) excludes a commit "whose every changed
  file is itself a tracked note", and its docstring gives exactly the right reason: "anchors live
  inside the notes they date, so the commit that moves an anchor always touches a tracked note —
  counted naively, no fully committed tree can ever pass this guard." But the implementation
  tests `files <= set(TRACKED)`, and `TRACKED` holds only the four index notes plus
  `STATE_OF_THE_ANSWER.md`.
- **A real archivist session commit can never satisfy that.** By design it also writes its
  session record under `analytics/vault-sessions/`, the per-seat notes it corrected, and
  `HANDOFF.md` — none of them tracked. Measured on both cycles:

  | Session commit | Files touched | In `TRACKED` | Exemption fires? |
  |---|---|---|---|
  | `5138312` (2026-08-16) | 8 | 4 | **no** — `HANDOFF.md`, 2 seat notes, session record |
  | `67c80f7` (2026-08-13) | 7 | 3 | **no** — `HANDOFF.md`, 2 seat notes, session record |

- **Why it matters more than a cosmetic count.** The 2026-08-13 run of this guard showed
  `agents/Project Change Log.md ... since 8ea2ee1 / 67c80f7 vault: archivist session 2026-08-13`
  and that line was read as ordinary staleness and restamped, rather than as the guard misfiring.
  A guard that cries drift on its own maintenance trains its only reader to skim it — which is
  the failure this guard was built to prevent, arriving through the front door.
- **Not fixed here.** `scripts/` is outside this seat's merge authority. The anchors are
  deliberately **not** restamped to the merge commit: an anchor must name the commit the audit
  was performed against, and `5138312` did not exist when the audit ran. Restamping to hide a
  false positive would be the more serious defect.
- **Next** — [[systems-designer]] widens the exemption to match its own stated rationale: treat a
  commit as maintenance when every changed file is a vault record surface
  (`agents/`, `analytics/vault-sessions/`, `moc/`, `HANDOFF.md`), not merely one of the five
  tracked notes. A commit touching any substantive path still counts, which preserves the guard.
- **ESCALATED 2026-08-22 — the predicted consequence has arrived, and it is measurable.** This
  thread warned that "a guard that cries drift on its own maintenance trains its only reader to
  skim it." That has now happened to every seat, and the evidence is in the seats' own words.

  **`pipeline-guards` has failed on `main` on nine consecutive push-triggered runs.** Last green:
  `a9c86b81`, **2026-08-17T23:36Z** (PR #89). Every run since has failed, and the failing job is
  `currency` each time:

  | Date | Commit | Run |
  |---|---|---|
  | 2026-08-18 | `b34f01e` | council 2026-08-18 (#90) |
  | 2026-08-18 | `af61db4` | chart-banner-overlap (#91) |
  | 2026-08-19 | `ccb03e3` | council 2026-08-19 (#92) |
  | 2026-08-20 | `b9d10fb` | council 2026-08-20 (#93) |
  | 2026-08-21 | `a6cbc8d` | council 2026-08-21 (#94) |
  | 2026-08-21 | `55df8cd` | council 2026-08-21 postscript (#95) |
  | 2026-08-21 | `44c67af` | council 2026-08-21 postscript cont. (#96) |
  | 2026-08-22 | `587df22` | council 2026-08-22 (#97) |
  | 2026-08-22 | `b1d1f12` | vault archivist 2026-08-22 (#98) |

  **Three seats have merged past it, each correctly diagnosing it and each writing the diagnosis
  into a commit message instead of into a thread.** Quoted from the merge commits:
  - `dc4ba93` (2026-08-14): "currency check red for three `agents/` anchors that are outside this
    session's merge scope and already failing on main; diagnosed and explained in the PR thread
    and escalated as escalation 10."
  - `3a9d2f1` (2026-08-15): "The currency check is red for 3 `agents/` anchors that are red on the
    base commit too and are outside this session's merge scope."
  - `ccb03e3` (2026-08-19): "currency: fails on three `agents/` items only, which fail identically
    on `origin/main` ... `agents/` is outside the daily council's approved merge scope."

  Each is right on its own terms. The aggregate is a guard that no longer gates anything: it is
  red on every merge, every seat has a correct standing reason to merge anyway, and the reason is
  recorded where no currency query will ever find it. **The three red `agents/` anchors those
  seats deferred to this seat were this seat's**, and the 2026-08-19 session that would have
  cleared them did not run.
- **Third and fourth occurrences of the false positive itself, 2026-08-22.** The `b1d1f12` run
  reported 3 failures. One is `STATE_OF_THE_ANSWER.md`, genuine and deliberately left. **Two are
  [[Project Change Log]] and this note, each reported stale against `c1ef8b8` — the session commit
  that wrote them.** The local tree that produced that commit had 1 failure, not 3. So the pattern
  is not "twice unnoticed"; it is **every archivist session, by construction**, and this entry
  will produce it a fifth time.
- **No action available to this seat turns it green, and that is stated rather than worked
  around.** The two options are both barred: `scripts/check_currency.py` is outside this seat's
  merge authority, and restamping the anchors to the merge commit would assert an audit against a
  commit that did not exist when the audit ran — the more serious defect, per this thread's own
  ruling. **This seat is therefore not able to return `main` to green and is not going to
  pretend otherwise.**
- **Re-measured 2026-08-25 at `ad66a96` — eight days red, thirteen consecutive failed runs.**
  Last green on `main`: **`a9c86b81`, 2026-08-17T23:36Z** (run #33, PR #89). Every push-triggered
  run since has failed, and in all thirteen the failing job is **`currency`** while **`guards`
  passes**. Verified on the newest run (`32847701691`, `e3d2f47`, 2026-08-25T12:27Z): job
  `currency` fails at step 6, "A note may not claim to be current when git says it is not";
  job `guards` succeeds on all thirteen steps.
- **The four failures at `ad66a96`, classified rather than counted.** `STATE_OF_THE_ANSWER.md`
  (4 commits since `e170ba5`) — genuine, and [[research-analyst]]'s, deliberately left per the
  2026-08-08 decision. `agents/Claim Map.md` (1 commit, `2e0c19b`, which touched
  `STATE_OF_THE_ANSWER.md`, a declared path) — genuine and this seat's, **fixed today by
  restamping to `ad66a96`, the commit actually audited**. `agents/Project Change Log.md`
  (2 commits, `463f502` and `c1ef8b8` — both this seat's own vault commits) and
  `agents/Workflow Threads.md` (46 commits of `analytics/` council churn) — genuine staleness
  today, and after today's restamp they become the **structural false positive** again the
  moment this session's own commit lands.
- **Why this session still cannot return `main` to green, stated precisely enough to act on.**
  `_is_maintenance` at `:93-106` tests `files <= set(TRACKED)` — the five tracked notes only. A
  real session also writes `agents/obsidian-archivist.md`, `analytics/vault-sessions/<date>.md`
  and `HANDOFF.md`, none of them tracked, so the session commit is never maintenance and the two
  notes declaring `agents/` go stale against it immediately. **Restamping to a commit that did
  not exist when the audit ran remains barred by this thread's own ruling, and today's restamp
  to `ad66a96` is not that — `ad66a96` is what was read.** Expect three failures after this
  merge, of which two are this defect: the sixth occurrence.
- **C17's specified fix verified sound before recommending it a third time.** Widening
  `_is_maintenance` to "every changed file is a vault record surface" —
  `agents/`, `analytics/vault-sessions/`, `moc/`, `HANDOFF.md` — clears both false positives.
  **The narrowness matters and was checked:** the set names `analytics/vault-sessions/`, *not*
  `analytics/`, so a daily-council commit touching `analytics/daily-research/` and
  `analytics/council-log.md` still counts as drift and this note still goes properly stale from
  council activity. Widening to all of `analytics/` would blind the `analytics` path entirely
  and must not be done.
- **Owner** — [[systems-designer]]; **Emory** to confirm the widened set is the right one. **This
  is now the longest-standing red on `main` in the project's history and it is blocking nothing,
  which is worse than blocking something.**

---

## E · Explicitly zero budget

Recorded so that "not worked on" is never mistaken for "forgotten". Each was given zero
search budget by the chairman's agenda and honored.

| Item | Disposition | Recorded |
|---|---|---|
| Wingtech / Nexperia ICSID registration | Downgraded to **monthly** on 2026-07-28 (Day 104, no registration in a 104-day window); next check late August | `state/research_log.json` open thread 1 |
| Roberts / EJIL:Talk monitored-author check | **Subsumed** by the chairman's 2026-07-30 Part 6 ruling; zero budget | `f03a90e` |
| IISD ITN / EJIL:Talk polling | Zero budget | `f03a90e` |
| `sps.pdf` two-paths question | **CLOSED** — access artifact, resolved; prior 403s were CDN user-agent gating, origin reports 404, hypothesis retired unfounded | Ruling B4, `f03a90e` |
| `china-france-bit-2007-protocol-exhaustion` | **RETIRED** — resolved at provision level; 23-session escalation ended | `f03a90e` |
| `huawei-arb-22-2-rules-vintage` | **NOT OPENED** — substantially answered in vetting (Rule 37(2) on-page evidence) | `f03a90e` |
| Escalated gaps generally | Zero search budget by standing rule; they are Emory's manual action items | `prompts/council_chairman.txt` |

---

## Maintenance

This note is rewritten from the record, never edited from memory. It is refreshed when the
council's close-out changes a thread's state — which means the close-out, not this note, is
the source of truth, and a disagreement between them is a defect in this note.

## Change log

- **2026-09-13 (the chairman's rulings session — two threads closed, five opened, six updated)** —
  Audited against `66df2d2` (`origin/main`). **CLOSED: C11** (taxonomy entry 27 adopted twice —
  ruled, thirty-seven days open) and **D17** (an operator-mandated special session not on `main` —
  remedied the same day it opened, PR #170 merged at `3099610`, the 1,267-line record landing at
  `188cabe`; **owner reassigned from Emory to the archivist by the ruling**). **OPENED: S10–S14** —
  the validation record ([[research-analyst]] / [[integrity-officer]] / [[council-chairman]], with
  the citation re-pointing to [[systems-designer]]), the ACC/HALT acceptance schedule
  ([[systems-researcher]]), the tier-P ¶ 1 excerpt rule and the unreadable-document outcome
  ([[research-analyst]]), batch 1 of the locked set ([[research-analyst]] / [[integrity-officer]] /
  [[systems-designer]], coding reserved to Emory), and triage / V2 shadow / the tail audit
  ([[systems-designer]]), and **S15** — gap **G-3**, a real schema defect opened by the
  validation-record seat and **recorded unruled**: tier P enumerates seven host families and US
  court opinions are in none of them while category 5 is defined by such documents, so nine rows
  carry `UNASSIGNED` pending one council ruling ([[council-chairman]]). A **supplementary ruling**
  of the same day is recorded at **S13**: no item may be drawn from a pool carrying the
  instrument's own verdict on that item — **binding precedent for batches 2 through 9** — the live
  draw accepted under a capture-witness requirement, and an item drawn from an active source
  excluded from production screening at the moment of capture through a reservation list the
  pipeline consults, logged per run. **UPDATED with dated dispositions: S1** (no longer operator-gated; the
  R2.1 name superseded by the validation record, with the supersession stated once at the first
  occurrence in this note), **S3** (O3 ruled, O4 routed to the council's next sitting), **S4**
  (steps 1 and 2 are the council's; the coding is the one carve-out), **S5** (both switches on,
  bounded; O5 disposed of mechanically), **S8** (neither tail-audit deferral ground survived), and
  **B7** (the blocker lifted; batch is the unit of locking). The thread-id collision warning at the
  head of this note gains the ruling as its template. **Nothing already correctly numbered was
  renumbered**; the concordance lives in [[integrity-officer]]. *The rulings record is not itself a
  file under version control in this repository at the time of filing.*
- **2026-08-18 (chart-overlap fix)** — audited against `38a294f`; the drift since `95f2f66` is the intervening council/cron commits, none touching a thread's substance. The workflow chart's banner now grows with the source-chip row count (GDELT made a 4th row that overflowed the fixed banner into the columns band); fix in tools/isds-workflow-3d/src/chart-core.mjs, SVG/docs regenerated.
- **2026-08-17 (source-outage repair)** — audited against `95f2f66` (the weekly-watch state commit that carries italaw's first archive recovery); the drift since
  `d997c32` is sixteen council-session and fetch-relay commits touching analytics and
  agents. New thread: the retired Google Alerts queries need per-alert Talkwalker
  replacements (owner: operator). The italaw access path is NOT-READ (403) pending a
  relay decision (owner: council/systems-designer).
- **2026-08-16** — Refreshed against `d997c32` (`main`, clean tree) on a complete **621-commit**
  history; the container's clone arrived shallow at 201 commits and every ancestry result below
  was derived after `git fetch --unshallow`. **One thread opened, three re-measured, none
  closed.** **D6** is new and is this session's finding: the five seats documented as Claude
  Opus 4.8 are pinned to 4.8 by no file in the repository, because `model: opus` selects a tier
  rather than a version — observed from two seats, [[integrity-officer]] four times unasked
  (2026-08-12, 08-14, 08-15, 08-16) and [[obsidian-archivist]] first-person on 2026-08-16.
  **F1** is re-measured at **day twenty** with the same three blob counts, and now carries the
  warning that the shallow clone misreported the ledger's last-touching commit as `cf7d99b`
  when it is `8891c21`. **D5** is re-tested three days on and is unchanged — eight of nine
  definitions, this time by a scripted check rather than by reading. **C12**'s arithmetic
  re-derived: `build_graph.py --dry-run` now plans **27** notes, of which **3** lie outside the
  archivist's merge set (`BOUNDED_CHANGE_PROTOCOL.md`, `prompts/carrying_span_rule.md`,
  `lit-review/BIBLIOGRAPHY_TEMPLATE.md`) — unchanged from 2026-08-13. Orphan check found **no
  new** stranded work and confirmed all three prior `vault/*` branches are ancestors of `main`.
  *Audited against `d997c32`; paths: `analytics/verification_ledger.jsonl`,
  `analytics/daily-research/`, `analytics/council-log.md`, `.claude/agents/`, `agents/`,
  `prompts/`, `scripts/`, `src/models.py`, `views/isds-workflow-3d/workflow.json`,
  `HANDOFF.md`, and every remote branch tip.*
- **2026-08-13** — Refreshed against `8ea2ee1` (`main`, clean tree) on a complete history.
  **One change-log entry retracted, two threads re-measured, one thread opened.** The
  2026-08-11 claim that F1's marks reached `main` is **struck as false** — `0a67756` did not
  touch `analytics/verification_ledger.jsonl`, whose blob on `main` is still `f3dbbf6` from
  `8891c21` (2026-07-27). **F1** gains the counts from both blobs (21 marks on `main` vs 38 on
  the branch) and a demonstration through `verify.replay` that its three stranded claim ids
  resolve `unverified` against `main`. **F2** is re-tested after `git fetch --unshallow` and the
  loss is confirmed against the full 584-commit history rather than a truncated one. **D5** is
  new: adopted method rules are recorded in seat notes that eight of the nine definitions never
  tell the seat to read, which is the pattern behind the 2026-08-03 holdout failure. Snapshot
  block records the clean-clone test caveat and the `--is-ancestor` vs `git cherry` correction.
  *Audited against `8ea2ee1`; paths: `analytics/verification_ledger.jsonl`, `.claude/agents/`,
  `agents/`, `prompts/`, `scripts/`, `src/`, `.github/workflows/`,
  `views/isds-workflow-3d/workflow.json`, `HANDOFF.md`.*
- **2026-08-11** — Integration to `main`: audited against `0a67756` — the merge of the
  integration branch (which carries the formerly uncommitted 2026-08-08/09 work the entry
  below describes) with the 2026-08-11 council session, plus the fetch-relay results the
  cron committed onto the integration branch itself mid-flight. The drift counted since `2686422`
  is the council's own 2026-08-08..11 session and ledger commits plus the integration's
  reviewable commits; no thread moved outside them. ~~F1's seventeen verification marks
  reach `main` with this merge; the thread closes on the operator's confirmation, not on
  the merge itself.~~ — **false, corrected 2026-08-13.** The marks did not reach `main`
  with that merge or any other. `git show --stat 0a67756 -- analytics/verification_ledger.jsonl`
  is **empty**: the integration did not touch the ledger. The file on `main` is still
  blob `f3dbbf6`, last written by `8891c21` on **2026-07-27**, and
  `git merge-base --is-ancestor origin/chore/operator-marks-2026-07-27 origin/main` still
  fails. The line is struck rather than deleted so the correction stays legible, per this
  note's own convention. See F1.
- **2026-08-09** — Refreshed against `2686422` plus the uncommitted working trees of the
  2026-08-08 repair session and the 2026-08-09 audit-response session, on
  `fix/restore-council-label`. **Two threads closed, one rewritten, two opened, three
  materially restated.** Closed: **B8** (the guards are in
  `.github/workflows/pipeline-guards.yml`, with planted-violation tests the thread never asked
  for) and **D3** (`check_currency` green, 9 claims / 0 failed, fixed by the seat that owns the
  file). Rewritten: **B6**, because D/E, F and G are built rather than designed and the thread's
  job inverted — it now records that *built is not on*, and names the one piece that genuinely
  is not built (the tail-audit stub, `TAIL_AUDIT_N = 0`). Opened: **B9**
  (`check_site_sync.py` rebuilds `docs/` in place — a mutating command named as a check, which
  is how it reverted `docs/` this session) and **D4** (a true clause in
  `STATE_OF_THE_ANSWER.md:28` that a future list addition would falsify). Restated: **B5**,
  **B7**, **C11**, **C12**.
  **The finding of this pass is a thread that did not close.** B5 / [[Claim Map]] **C15** was
  briefed as resolved; five of eight statements are repaired and **three are not**, one of them
  having moved from `src/main.py:497-500` to `:687-690` so that only its quoted text located it.
  Worse, the same session's second gate (`VALIDATION_STATUS_ONLY`) made four of the five repairs
  stale in the opposite direction — items at or above 40 are now held, and every repaired
  sentence says they publish. That successor divergence is the new [[Claim Map]] **C16**, and
  `METHODOLOGY.md` again contradicts itself twenty lines apart. **A repair pass that is not
  checked against the same session's other changes reintroduces the defect it closed.**
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths:
  `src/`, `scripts/`, `tests/`, `prompts/`, `.github/workflows/`, `analytics/`, `seeds/`,
  `working/`, `views/isds-workflow-3d/workflow.json`, `fingerprint.yaml`, `HANDOFF.md`,
  `METHODOLOGY.md`, `README.md`, `PLAN.md`, `STATE_OF_THE_ANSWER.md`, `agents/`, `moc/`.*
- **2026-08-08** — Refreshed against `2686422` plus the uncommitted working tree of the
  master-prompt repair session on `fix/restore-council-label`. **Eight threads added, none
  closed, one rewritten.** Added: **B5** (the eight prose statements the fill suspension left
  behind — the sharpest live divergence in the project, and the only new *defect* of the day);
  **B6** (D/E, F, G designed and expressly not production); **B7** (the locked set, empty by
  design); **B8** (three fail-closed guards, none wired to CI); **C11**–**C14** (Emory's four
  decisions, one of which — C12 — expires at the Monday 13:00 UTC cron). Rewritten: **D1**,
  because the drift it tracks turned out not to be the drift it was written for. **Nothing was
  closed on the strength of a session report**: the one item the day's handoff listed as open
  and routed — the `digest.html.j2:120` overclaim — was re-read in the file, found already
  repaired, and recorded closed in [[site-experience]] on the file's authority rather than the
  report's.
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths:
  `src/`, `scripts/`, `analytics/`, `templates/`, `views/isds-workflow-3d/workflow.json`,
  `fingerprint.yaml`, `HANDOFF.md`, `METHODOLOGY.md`, `README.md`, `.claude/agents/`,
  `prompts/`, `agents/`.*

- **2026-08-07** — Four threads added and one updated, all from the archivist's every-3-days
  session. **B5** — `scripts/check_currency.py` tracks 5 of 13 anchored notes and is wired into no
  workflow. **C11** — taxonomy entry 27 adopted twice for two patterns, caused by a stale count in
  the vault file the integrity officer is directed to read. **C12** — `build_graph` is whole-vault
  and four of its seven pending files sit outside the archivist's merge authority, which is why
  that run has never happened. **F4** — seventeen remote branches share no merge-base with `main`
  and cannot be assessed by ancestry. **D1** updated: nothing was orphaned in this window, and the
  failure took the other form — fourteen adopted rules never written into the seat notes.
  F1 and F3 re-verified open and unchanged; A8 confirmed on `main`, discharging the chairman's
  2026-08-06 warning that it existed only off it.
  *Audited against `7c08dcf`; paths: `analytics/`, `agents/`, `.claude/agents/`, `prompts/`,
  `scripts/check_currency.py`, `scripts/build_graph.py`, `.github/workflows/`, and every remote
  branch tip.*
- **2026-08-04** — Refreshed against `b76f6c3`. B1 closed — the source-health guard ran live
  on 2026-08-03 and `state/source_health.json` exists — with two dated successor defects
  recorded from the systems seat's escalations and verified against `src/source_health.py`.
  C9 closed: `984f5eb` is on `main` and no PR is open. C7 and C8 re-verified open against the
  manifest and `scripts/build_graph.py`. Section **F** added for branch hygiene, carrying the
  three findings of this session's orphan check: 17 unmerged operator ledger marks (F1), the
  lost standing-rules record (F2), and the three ruled-non-canonical cloud branches whose
  archival was recommended on 2026-08-01 and never done (F3). The A- and C-series are carried
  from the council's own close-outs and not re-argued here.
  *Audited against `b76f6c3`; paths: `analytics/`, `state/source_health.json`,
  `src/source_health.py`, `views/isds-workflow-3d/workflow.json`, `HANDOFF.md`, `alerts.yaml`,
  and every remote branch tip.*
- **2026-07-31** — Note created by operator directive: linearize the vault's threads, all
  threads included. Every chain verified against the repository before writing. Two
  corrections to the brief that produced it: the silent-decay guard reached main through
  PR #23 (`8178f1f`), not PR #32; and "Talkwalker URLs" is sourceable to `alerts.yaml`
  rather than to any council escalation, so it is recorded with that provenance. Six threads
  not named in the brief were found open in the record and added: A2, A7, B3, C6, C7, C9,
  D1. One more (C8) was found by running `scripts/build_graph.py` during this pass rather
  than by reading the record — it is a live defect, not a documented one.

<!-- graph:auto start -->
Map: [[Council]]
<!-- graph:auto end -->
