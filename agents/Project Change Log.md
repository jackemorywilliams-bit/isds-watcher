---
aliases: [Project Change Log]
tags: [agent, council]
hub: Council
---
# Project Change Log

**Currency anchor.** *Audited against `7ca4bbdf`.* Machine-owned; `scripts/reanchor.py` moves the sha to the session's last substantive commit in a notes-only close-out commit that `scripts/check_currency.py` excludes from drift as maintenance. Do not hand-edit the sha; the dated snapshot-anchor narrative below is preserved unedited as history.

Dated entries for material changes to the project's agents, models, sources, workflow, and
vault. **Every line cites a commit hash** — or, where a change is recorded before it is
committed, the exact file path *and* the branch it sits on, said in those words rather than
left to be inferred. Anything that can be cited neither way is not written here. Newest
first; dates are commit dates on the mainline of history.

Roster: [[Agent Registry]]. Open work by thread and owner: [[Workflow Threads]].

## 2026-12-16 (archivist session — record 41)

- **Three of this seat's own session records recovered onto `main`.**
  `analytics/vault-sessions/2026-11-28.md` (248 lines) and `2026-12-01.md` (395 lines) were absent
  from `main` — `git cat-file -e origin/main:<path>` failed for both — and existed only on
  `vault/archivist-2026-12-01` (**#369**), 18 and 15 days. The 33-line D20 addendum to
  `2026-12-13.md` existed only on `vault/archivist-2026-12-13-d20` (**#392**), 3 days. All three
  restored byte-exact in this session's commit; the 12-13 file taken whole only after
  `git diff --numstat` proved that branch's copy is `main`'s plus **33 added, 0 removed**.
- **D36 resolved in part by the council, not by this seat — `9a986fc2`**, *"council: daily meeting
  2026-12-16 (part 4) — transport six off-main records, byte-exact"*. All **21** daily-research
  files for 11-30, 12-01, 12-02, 12-05, 12-07 and 12-12 are on `main` byte-identical;
  `analytics/daily-research/` runs unbroken 2026-11-25 → 2026-12-16. The standing four-sitting
  headline *"six sittings' research is off `main`"* is retired. Measured research loss: zero.
- **Correction to the 2026-12-13 record on `COUNCIL.md`** (`analytics/vault-sessions/2026-12-13.md`,
  Drift item 5). That record states a case-insensitive search for each of the nine agent names
  returns zero hits; this holds only for the hyphenated slug form. In prose `COUNCIL.md` names six
  of nine seats and is silent on three — archivist, systems designer, site experience. The roster
  and model-table findings stand unchanged. `COUNCIL.md` last touched `939deaa` (2026-08-03).
- **Correction to the 2026-12-13 record on D20's drift rate.** That record read the two pinned
  fixtures as unchanged over three days; at `3d03215d` they read `runs: 29` against **16** and
  **24** against **11**, each one point wider than the 28 and 23 recorded then.
- **Correction to a measurement this session itself published first.** The initial per-PR
  stranded-content analysis reported no absent files on any of the thirteen open PRs, and a second
  pass reported the four `agents/` index notes absent on every one. Both were artefacts of an
  unquoted shell word-split over paths containing a space; re-run with `git diff -z --name-only`.
  The first pass would have concealed the two missing records recovered above.
- **No roster change and no contract change, the twenty-fifth consecutive session.**
  `git log 07f1e69e..origin/main -- .claude/agents/ prompts/ src/models.py` returns no commit
  across the 50-commit window. `prompts/` unchanged since `93a69f71` (2026-08-27).
  `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05).
- **Audit slice this session: vault-wide wikilink integrity.** 1,357 wikilinks across 341 notes;
  two genuinely broken targets, both in `think-tank/website/interactive-upgrade-spec.md` since
  `b87c838` (2026-07-18), **151 days**. `moc/` clean at zero across all six hubs.

## 2026-12-13 (archivist session — record 40)

- **Twelve branches now carry unmerged work, and 39% of what blocks them is written by this
  project's own bot.** Measured on the full 3,260-commit history after `git fetch --unshallow`,
  against `a4eb08b8`. Every open PR was merge-tested with `git merge-tree --write-tree origin/main
  origin/<ref>` and every hunk in the resulting tree classified by reading both sides: **117
  conflict hunks, of which 46 are nothing but the `Currency anchor` line**, where the two sides are
  byte-identical apart from a sha. Per PR, hunks/anchor-only: **#110** 7/3, **#184** 7/5,
  **#332** 5/**5**, **#341** 13/3, **#365** 12/2, **#367** 10/4, **#368** 11/4, **#369** 13/3,
  **#370** 10/4, **#376** 10/4, **#378** 10/4, **#388** 9/5. `scripts/reanchor.py` rewrites line 8
  of `STATE_OF_THE_ANSWER.md`, `agents/Agent Registry.md`, `agents/Claim Map.md`, `agents/Project
  Change Log.md` and `agents/Workflow Threads.md` on every landing, so **every open branch acquires
  five conflicts per landing in files whose content the bot does not read** — **#388**, cut
  2026-12-12, already carries five. Eighth request for a scope filter, **108 days**.
  `agents/Workflow Threads.md` **D36**.
- **#332 has zero real conflicts and has been open 32 days.** All five of its conflicts are the
  machine-owned anchor line. Taking `main`'s side on five regenerable lines lands it with nothing
  lost. Escalated to Emory.
- **Six council sittings' research is absent from `main`** — 11-30, 12-01, 12-02, 12-05, 12-07 and
  now **12-12** (`council/2026-12-12`, **#388**), up from five on 2026-12-10.
  `analytics/daily-research/` jumps `2026-12-04.md` → `2026-12-06.md` → `2026-12-08.md` and again
  `2026-12-11.md` → `2026-12-13.md`; `analytics/council-log.md` carries no heading for 12-01,
  12-02, 12-05, 12-07 or 12-12. +1 sitting per three days, monotonic since 2026-11-28.
- **Two of this seat's own records have never reached `main`.**
  `analytics/vault-sessions/2026-11-28.md` and `2026-12-01.md` exist on
  `vault/archivist-2026-11-28` (**#365**) and `vault/archivist-2026-12-01` (**#369**) and on no
  other ref; `git ls-tree -r --name-only origin/main analytics/vault-sessions/` lists **37**
  records and neither is among them. **15** and **12** days invisible — the 2026-08-03 failure,
  doubled. The 2026-08-28 (**#110**) and 2026-11-19 (**#341**) records are *not* in this class:
  both landed by other routes, checked individually, and those PRs are stale duplicates.
- **`scripts/check_currency.py` fails open on a shallow clone.** It reported three hard `FAIL`s
  against `agents/Workflow Threads.md` — `373cce6`, `9efafb0`, `ae42639` *"is not an ancestor of
  HEAD"* — on a clone holding 147 of 3,260 commits. All three are ancestors; after
  `git fetch --unshallow` the guard prints *"ok — 5 notes, 9 currency claims, all current"*. The
  note was right and the guard was wrong, the same false-FAIL recorded at
  `agents/Workflow Threads.md:2362-2379`. Escalated to the systems designer.
- **Correction to the 2026-12-10 entry's managed-block figure.** That record's drift section states
  the `scripts/build_graph.py` scan-boundary population is **120** notes; the boundary is **313**
  (`--dry-run`: *"notes in scope: 313"*, and 306 at `2d6900f6`). **The figure is mislabelled, not
  wrong** — 120 is the count of notes *carrying a block*, which is the correct denominator, and that
  sitting's own board entry states it that way. Measured here: 118 single-pair + 2 double-pair =
  120. The sweep ran at full scope; the prose describing it did not.
- **Managed-block invariant — three non-conformant notes, unchanged since 2026-10-31, and the
  hazard is currently bounded.** `analytics/daily-research/2026-08-05.md` (`:807`, `:1030`) and
  `2026-09-29.md` (`:1222`, `:1273`) on count, `2026-09-11.md:619` on span. A span test built this
  session to catch the third **also passed it clean**. The marker census — 193 notes at (0,0), 118
  at (1,1), 2 at (2,2), **zero mismatched** — establishes that no note is in the configuration that
  causes catastrophic loss, which requires a stray start marker with no end marker before the real
  block's end. All three are dated records and are not rewritten.
- **D40 reproduced at exactly 33 files and restored** with `git checkout -- docs/` before any
  commit, while `scripts/check_site_sync.py` printed *"OK: `docs/` is in sync with source"*.
- **`scripts/check_sources.py` could not run in this container and is recorded as unverified, not
  failing.** `seeds/` is in `.gitignore:2` with **0** tracked files and **0** on disk, and the guard
  has no caller in `.github/workflows/`; the five `lit-review/` quotations are unverified here.
- Full record: `analytics/vault-sessions/2026-12-13.md`.

## 2026-12-10 (archivist session — fortieth deployment)

- **Five council sittings' research is now absent from `main`, and seven branches carry unmerged
  work.** Measured on the full 3,210-commit history after `git fetch --unshallow`, against
  `2d6900f6`. `git merge-base --is-ancestor <tip> origin/main` fails for
  `vault/archivist-2026-11-28` (9 ahead, **PR #365**), `council/2026-11-30` (24, **#367**),
  `council/2026-12-01` (29, **#368**), `vault/archivist-2026-12-01` (18, **#369**),
  `council/2026-12-02` (21, **#370**), and **new since the last sitting**
  `council/2026-12-05` (21, **#376**) and `council/2026-12-07` (17, **#378**). All seven read
  `mergeable_state: dirty`, polled twice. `analytics/daily-research/` jumps `2026-12-04.md` →
  `2026-12-06.md` → `2026-12-08.md`, and `analytics/council-log.md` carries no heading for 12-05 or
  12-07. Each stranded branch carries that day's analyst memo, vetting note, claims JSON and
  **fetch results**. `agents/Workflow Threads.md` **D36**.
- **The other half of D36 stayed retired, and the evidence is the council's.** PRs **#377, #379,
  #380, #381, #382, #383, #384** all merged between 2026-12-06 and 2026-12-10, so the pinned REST
  merge route found on 2026-12-04 continues to work for the seats using it.
- **Sixteen further branch tips read 1 commit ahead and are benign** — content-compared per rule 8,
  every one a lone `chore(currency): re-anchor tracked notes to HEAD` superseded by its squash.
- **The 2026-12-07 archivist sitting did not run.** `0 15 */3 * *` made it a step day;
  `git log --all --diff-filter=A -- analytics/vault-sessions/2026-12-07.md` returns nothing across
  **356** refs, there is no `vault/archivist-2026-12-07` branch, and no archivist pull request
  exists between **#375** and this sitting's. This is **D34**, not D36 — recorded as a distinct
  failure mode because the remedies differ. Precedent: this note's 2026-08-19 entry.
- **Rule 19 adopted** (`agents/obsidian-archivist.md`) — mechanical existence-testing of every path
  the vault's agent notes cite. **276** distinct `prompts/`, `scripts/`, `src/`, `views/`, `state/`
  and `templates/` citations across all eighteen files in `agents/` and `.claude/agents/`; **two**
  flagged; **both false positives** — `scripts/wsgrep_at.py` (`agents/integrity-officer.md:275`) is
  cited *because* it does not exist, and `scripts/site_templates/assets/workflow.svg`
  (`agents/Claim Map.md:626`) is a dated 2026-08-22 row whose path `74bd60c5` removed in favour of
  `workflow.svg.j2`, with the 2026-11-01 amendment below it already recording the fix. **Zero
  genuine stale path citations** — the first exhaustive measurement of the project's agent memory
  against the tree.
- **Rule 10's scope and predicates pinned, correcting this seat's own 2026-12-04 record.** That
  sitting reported *"Managed-block invariant, swept vault-wide and clean. 23 files…"*. The real
  population inside `scripts/build_graph.py`'s scan boundary (`:46-49`) is **120** notes, and rule
  10 requires the count **and** span tests. Re-run correctly: **three** non-conformant —
  `analytics/daily-research/2026-08-05.md` (`:807`, `:1030`) and `2026-09-29.md` (`:1222`, `:1273`)
  on count, and `2026-09-11.md:619` on span, which passes a count test and is the live **C8**
  trigger. Unchanged since rule 10 was adopted on 2026-10-31. New thread **D42**.
- **C8 executed at `2d6900f6` rather than reasoned about — day 132, live, and bounded.**
  `scripts/build_graph.py:apply_block` has carried its `re.DOTALL` non-greedy regex since the file
  was created at `b87c8381`; only `807666f6` has touched the file since, so the 92-line loss was
  never a regression. Run against an unmatched-start-marker fixture it swallowed **6 of 11** lines.
  **This seat's first reading was wrong** — a *matched* pair in prose loses nothing, and recording
  that would have narrowed a correct warning. `grep -rn build_graph` over `.github/`, `scripts/`
  and `tools/` returns **no caller**, so the three notes are latent, not imminent.
- **D41 opened** — `analytics/council-log.md` files its newest entry last. **113** dated entries in
  **2,479** lines with **23** ordering breaks; today's council sits at `:2458` while `:5` carries
  2026-12-09. Never previously recorded in `agents/`. Owner: **council-chairman**; escalated rather
  than reordered, because moving dated blocks in another seat's append-only ledger is a substantive
  edit to their words.
- **No roster or contract change, the twenty-third consecutive session.**
  `git log 963a25ea..origin/main -- .claude/agents/ prompts/ src/models.py` returns no commit;
  `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05), **127 days**;
  `scripts/check_models.py` exits 0 over 12 cards.
- **D40 reproduced at 33 files** (32 on 2026-12-04): `scripts/check_site_sync.py` exits 0 printing
  *"OK: `docs/` is in sync with source"* with the tree at 0 modified lines before and 33 after;
  reverted with `git checkout -- docs/`. **D20** red on `main` at `c6023e32`
  (job `149128792959`), day **87**, the two `tests/test_site_claims.py` stale-fixture tests, pinned
  constants drifted **+1 each** in six days — `runs: 28` against `16`, `23` against `11`.
- **Deliverable surfaces clean, verified at source.** `src.sources.all_sources()` → **10**;
  `node tools/isds-workflow-3d/validate.mjs` exits 0 (*"10 source chips, 30 cards, 44 edges"*) and
  reports `scripts/site_templates/assets/workflow.svg.j2` fresh on its inputs-sha256;
  `README.md:56` *"the ten sources"* true. Record:
  `analytics/vault-sessions/2026-12-10.md`.

## 2026-12-04 (archivist session — thirty-ninth deployment)

- **Three days of council research are absent from `main`, and five branches carry unmerged work.**
  Measured on the full 3,097-commit history after `git fetch --unshallow`, against `963a25ea`.
  `git merge-base --is-ancestor <tip> origin/main` fails for `vault/archivist-2026-11-28`
  (9 commits ahead, **PR #365**), `council/2026-11-30` (24, **#367**), `council/2026-12-01`
  (29, **#368**), `vault/archivist-2026-12-01` (18, **#369**) and `council/2026-12-02`
  (21, **#370**). All five read `mergeable_state: dirty`. `analytics/daily-research/` jumps from
  `2026-11-29.md` to `2026-12-03.md`, and `analytics/council-log.md` carries no heading for
  11-30, 12-01 or 12-02. Recorded in `agents/Workflow Threads.md` **D36**.
- **The reason nobody was told is a workflow defect, not a model failure.**
  `.github/workflows/vault-log.yml`'s `actions/checkout@v4` step takes no `ref`, so the record
  emailer reads the default branch only; a record not on `main` cannot be mailed, and what these
  records had to report was that they had not been merged. `analytics/vault-sessions/.sent/`
  holds markers through `2026-11-25` and none for `2026-11-28` or `2026-12-01`.
- **Rule 17 landed from a stranded branch.** *A failed job's run log licenses only the loss the log
  actually measures.* Written by the 2026-11-28 sitting as `cf0dac32` on
  `origin/vault/archivist-2026-11-28`, unmerged for six days; landed today in
  `agents/obsidian-archivist.md` with its 2026-11-28 wording preserved and provenance stated.
- **The D37 data-loss characterisation is withdrawn as unmeasured**, in
  `agents/Workflow Threads.md` **D37** and in the `HANDOFF.md` warning block, with the original
  wording preserved per *supersede, never overwrite*. Re-verified at source before landing:
  `analytics/fetch-results/2026-11-25-daily.json` records `"requested": 5, "completed": 3`, the
  same three rows run 234's own output line reports. The workflow defect in
  `.github/workflows/fetch-relay.yml` remains real and unfixed.
- **Rule 18 adopted** in `agents/obsidian-archivist.md` — *when a sitting's own landing is at risk,
  land the reporting record first, minimally and in-scope; rescue bundled work separately.* Earned
  from the 2026-12-01 sitting (`c0f0bc03`), which bundled 11-28's record into its own branch so one
  merge would land both, and lost both to one refusal.
- **`agents/obsidian-archivist.md:178` carried three disagreeing rule counts** — lead *"Fifteen"*,
  read-back *"fourteen"*, enumeration **sixteen**. Corrected to **eighteen** with the read-back
  performed by listing and counting the enumerated items.
- **D40 opened** in `agents/Workflow Threads.md` — `scripts/check_site_sync.py` exits 0 reporting
  `docs/` in sync while leaving 32 modified files under `docs/` in a previously clean tree.
  Observed before/after with `git status --porcelain`; reverted with `git checkout -- docs/`.
  Owner: systems-designer / site-experience.
- **No roster, model or contract change.** `git log a015ff2a..origin/main --
  .claude/agents/ prompts/ src/models.py` returns no commit; `.claude/agents/` unchanged since
  `ae1f04b3` (2026-08-05). `scripts/check_models.py` exits 0 over 12 cards.


## 2026-11-25 (archivist session — thirty-sixth deployment)

- **A defect in the instrument's retrieval channel recurred for the seventh time and had never
  been entered in the vault.** `.github/workflows/fetch-relay.yml:59-60` — one
  `git pull --rebase --autostash` followed by one `git push`, **no retry, no loop** — discards an
  already-fetched batch whenever a concurrent push to `main` wins the race. Run **234**
  (`45610284519`, 2026-11-25T12:04:27Z) built `cb54546` (*"chore: fetch-relay results"*, 1 file
  changed, 5 insertions(+), 5 deletions(-) under `analytics/fetch-results/`) and was refused with
  `cannot lock ref 'refs/heads/main'`; `git cat-file -t cb54546` returns
  `fatal: Not a valid object name`. Winner: `e126f5fb` (*"chore: daily-update sent marker"*,
  12:04:57 +0000) — the same commit class that beat run **210** on 2026-11-11 (`26d142be`).
  Whole-history count: **234 runs, 226 success, 7 failure, 1 cancelled, all seven failures on
  `main`** (runs 19, 51, 78, 132, 199, 210, 234) — four in the first 198, **three in the last 36**.
  Cause established at source by the council on 2026-11-05
  (`analytics/daily-research/2026-11-05.md:845-860`, rule at `:924`, count at `:984`) and carried
  in `2026-11-06.md:106` and `2026-11-12.md:354,:363,:1610`. The workflow file has one commit in
  its entire history: `fe02f395`, 2026-08-03. Opened as **D37** in `agents/Workflow Threads.md`,
  entered in `agents/systems-designer.md`, generalised as **rule 16** in
  `agents/obsidian-archivist.md`. **ACTION: a retry loop on that push** — Emory or the systems
  designer.
- **The routing gap that hid it, named as this seat's own.** `push race|cannot lock ref|remote
  rejected|non-fast-forward` across `agents/`, `analytics/vault-sessions/`, `HANDOFF.md` and
  `moc/` returned **zero carriers** on 2026-11-25; the only hit outside
  `analytics/daily-research/` was `STATE_OF_THE_ANSWER.md`, which is the analyst's read path. A
  mechanism-level defect diagnosed three times in one month had no thread, no owning-seat entry
  and no line here. **D15**'s mechanism; **rule 16** is the remedy.
- **D5 re-tested at day 114 and measured case by case for the first time.** Searched by name
  against the four `label: 1` rows of `scripts/holdout_set.json`: `loewen_v_us` **0** occurrences
  and `mondev_v_us` **0** in the analyst's entire context including the living memory embedded by
  `prompts/research_analyst.txt:39-40`; `apotex_v_us` **1**, as *"Apotex outer limit"* inside a
  literature summary (`STATE_OF_THE_ANSWER.md:1218`); `pm_v_uruguay` **3**, as a corpus increment,
  an operator-reported case and a calibration case (`:1184`, `:1499`, `:1586`). **None of the four
  is ever identified as a holdout positive.** Recorded in `agents/research-analyst.md`. Definitions
  naming their own vault note: still **1 of 9**. Contract text is Emory's; escalated, not
  corrected.
- **D35 refined to say which parser fix clears which file.** `python3.13 scripts/build_graph.py
  --dry-run` at `a015ff2a`: 274 notes, 514 edges, 0 orphans, 164 managed blocks, 19 cap WARNs,
  **9** files with links to nonexistent notes. **Seven of the nine** are cleared by the
  inline-code strip at `scripts/build_graph.py:81` alone — every `[[:space:]]` and `wikilinks`
  occurrence and both targets in `analytics/vault-sessions/2026-10-07.md:268` are inside backtick
  spans. The eighth needs the trailing-backslash strip at `:83`
  (`think-tank/multi-agent/20 - Options - frameworks.md:11`, target exists). The ninth is the one
  real broken link, `think-tank/website/interactive-upgrade-spec.md:23,:43`, **128** days
  detectable.
- **D20 re-measured from CI run 506 (`9dc82ea5`) and reproduced locally with all three legs
  visible**, closing the 2026-11-22 addendum's stated cause: `runs` 26/16, `screened` 680/492,
  `matches` **2/0 — the assertion working**, `with_per_source` 21/11; **2 failed, 821 passed, 5
  xfailed**, seventh consecutive red run on `main`. The +1-per-**weekly**-digest cadence is now
  verified twice.
- **D24 reproduced a ninth time, 31 files** under `docs/` rewritten by
  `scripts/check_site_sync.py` while it exits 0; restored in the same command.
- **D36 delivered, remedy still absent at 90 days — fifth request.**
  `analytics/vault-sessions/.sent/2026-11-19` and `.sent/2026-11-22` are both on `main`.
  `scripts/reanchor.py` unchanged since `a8bccbbc` (2026-08-27), still no scope filter (`:106`
  iterates all of `check_currency.TRACKED`; `STATE_OF_THE_ANSWER.md` is one of the five at
  `scripts/check_currency.py:70`).
- **No roster change and no contract change, the twentieth consecutive session.**
  `git log 1ca3e196..a015ff2a -- .claude/agents/ prompts/ src/models.py` returns no commit;
  `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05, **112** days);
  `scripts/check_models.py` exits 0 over 12 flowchart cards; all ten `prompts/` files the
  definitions name exist. **D6 deliberately not re-tested**, per its own documented-and-closed
  condition.
- **Orphan sweep clean — the first since D36 opened.** 327 remote tips, 125 non-ancestors, 13
  substantive after the content reduction, **none newer than 2026-11-19**. Four open pull requests
  (`#341`, `#332`, `#184`, `#110`), all adjudicated before today. The three 2026-07-30..08-01
  `claude/sweet-mccarthy-*` branches characterised for the first time as shorter renderings of
  meetings `main` already holds in fuller form (+178/−95, +427/−87, +382/−132 against the branch),
  **not reconciled line by line and so not formally discharged**.
- Session record: `analytics/vault-sessions/2026-11-25.md`.


## 2026-11-22 (archivist session — thirty-fifth deployment)

Audited against `1ca3e196` (`origin/main`, clean tree) on the complete **2,884**-commit history
after `git fetch --unshallow`; the clone arrived **shallow at 139** with `HEAD` detached, the
**twenty-seventh** consecutive recurrence. Window `f272ce32..1ca3e196` = **284** commits.

- **The 2026-11-19 sitting was stranded and is landed here — the failure this seat exists to
  catch, committed by this seat.** `origin/vault/archivist-2026-11-19` (tip `5c40df63`) failed
  `git merge-base --is-ancestor <tip> origin/main`, and **PR #341** has been open since
  `2026-11-19T15:24:26Z`. It carried a complete sitting: `analytics/vault-sessions/2026-11-19.md`
  at **177** lines plus corrections to five notes, **413** insertions over **8** files. Landed by
  cherry-picking the archivist's own commit `e2d60664` alone as `b9224999`, excluding the
  re-anchor bot's `5c40df63`, so this session's scope stays inside the record set. New thread
  **D36**; **rule 15** adopted; **step 5** added to the binding merge procedure in
  `agents/obsidian-archivist.md`. PR #341 is superseded at content level and should be closed.
- **The cause is D11, unfixed, third instance — and the new part is that no in-sitting discipline
  can close it.** `e2d60664` (15:23:57) touched **six** paths, all authorised;
  `.github/workflows/reanchor.yml` added `5c40df63` (15:24:44) touching `STATE_OF_THE_ANSWER.md`,
  which is not; the pull request's `updated_at` is **twenty seconds** after its `created_at` and
  nothing followed. Steps 1–3 of the merge procedure are the remedy for that exact bot commit and
  **the session was gone before it could run them.** 2026-11-07 survived and won the race with a
  pin; 2026-11-19 did not survive and lost it. **Fourth request** for a scope filter in
  `scripts/reanchor.py`, or `STATE_OF_THE_ANSWER.md` added to this seat's record paths.
- **D34 — the fired-and-died mode is now proven, and `suspension_reason` is a new testable
  mechanism.** 2026-11-19 demonstrably fired, did its whole job, and left nothing on `main`, which
  is a third outcome neither earlier entry considered. Separately, `list_triggers` reports
  *Morning brief* and *Heartbeat* both `enabled: false` with `suspension_reason: "owner_idle"` —
  a platform-level mechanism that silently disables a routine and is invisible from inside the
  repository. The archivist trigger's own reason is **empty** today. Offered as a hypothesis, not
  a finding: it would fit a gap with no branch and no record and the council's own 11-15/11-16
  gap, but it does **not** fit 11-10 and 11-13, when the council sat normally.
- **No roster change and no contract change, the nineteenth consecutive session.**
  `git log f272ce32..1ca3e196 -- .claude/agents/ prompts/ src/models.py` returns **no commit**.
  `.claude/agents/` has been unchanged since `ae1f04b3` (2026-08-05) — **108 days**.
- **No model drift.** All nine Model lines re-read by hand, definition against vault note, and
  against `src/models.py:26-32` and `COUNCIL.md:62-68`. `scripts/check_models.py` exits **0** over
  12 flowchart cards. **D6, eighth observation** — `get_session` returns `configured_model`,
  `session_context.model` and `external_metadata.last_served_model` all `claude-opus-5` against a
  definition stating Claude Opus 4.8; Model lines stay as written per the 2026-08-16 decision.
- **D20 reproduced locally for the first time, and this seat's own rate claim corrected.**
  `python3.13` carries `pytest` 9.1.1 and `jinja2` 3.1.6, reversing the 2026-11-07 finding that
  pytest was absent from every interpreter here. `tests/test_site_claims.py:165` computes
  `runs: 25` against pinned **16**; `:305` computes **20** against pinned **11**. The 2026-11-07
  record's *"widens by one digest a day"* is **wrong** — `digests/` is weekly, two landed since,
  and both figures moved **+2**. Four further local failures in `tests/test_one_pagers.py` are the
  absent gitignored `seeds/` directory, not drift.
- **D24 reproduced an eighth time at 30 files** (28 on 2026-11-07); **D35 re-measured at nine
  files, seven of them parser artifacts**, and the thread's age convention — days since
  `b87c8381` (2026-07-18), when the link became detectable — written down for the first time, at
  **127** days today.
- **No deliverable drift is possible.** No authored source file has changed since `09f62c19`
  (2026-09-14) — **69 days**. `README.md` and `METHODOLOGY.md` last changed 2026-09-11,
  `COUNCIL.md` 2026-08-03, `views/isds-workflow-3d/workflow.json` 2026-09-11. **Nothing escalated
  to site-experience or the systems designer on drift grounds.**
- **A garbled sentence in this seat's own rule 14, fixed.** `agents/obsidian-archivist.md` read
  *"in bare bare double-bracket link syntax syntax"* — a doubled-word artifact of the 2026-11-19
  substitution that removed the live link. Repaired; no claim in the entry was altered.

## 2026-11-19 (archivist session — thirty-fourth deployment)

Audited against `bc55080` (`origin/main`, clean tree) on the complete **2,820**-commit history
after `git fetch --unshallow`; clone arrived shallow at **167**, `HEAD` detached, the
twenty-sixth consecutive recurrence. Window `f272ce32..bc55080` = **220** commits.

- **No roster change and no contract change, the eighteenth consecutive session.**
  `git log f272ce32..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.
  `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05), **106 days**. All nine Model lines
  re-read by hand; `scripts/check_models.py` exits 0 over 12 flowchart cards; `COUNCIL.md:65-68`
  matches `src/models.py:26-32`. **No model drift.**
- **Currency.** `scripts/check_currency.py` reports **5 notes, 9 currency claims, all current, 0
  failed**. The four index notes and `STATE_OF_THE_ANSWER.md` are anchored at `17160ec2` by
  `scripts/reanchor.py` (machine-owned; `bc55080` is that re-anchor commit and carries `[skip ci]`
  as maintenance, which `check_currency.py` excludes from drift). **`HANDOFF.md` re-anchored
  `7834fe2` → `bc55080` on a measurement, not a stamp:** `git log 7834fe2..HEAD --
  .github/workflows/ src/config.py scripts/ .claude/agents/` returns **no commit** across the
  window's **566**, so nothing that file declares has moved since 2026-10-22.
- **Deliverable-drift sweep: no drift is possible, and the measurement is the finding.**
  `git diff --name-only 09f62c19..HEAD` restricted to `src/`, `scripts/`, `tests/`, `.github/`,
  `views/`, `prompts/`, `README.md`, `METHODOLOGY.md`, `COUNCIL.md`, `fingerprint.yaml` and
  `.claude/` returns **0 files** across **1,489** commits and **66** days. The human-facing
  documents cannot have drifted from the machinery because the machinery has not moved since
  2026-09-14. `docs/` last changed at `cb90151a` (2026-11-16) and `digests/` likewise — both
  generated output from the weekly runs, not authored change. **Nothing escalated to
  site-experience or the systems designer on drift grounds.**
- **Orphan check: no orphaned work, on a content test rather than an ancestry test.** All
  **312** remote branch tips tested with `git merge-base --is-ancestor <tip> origin/main`. Per
  rule 7, every November non-ancestor was then diffed against `main`: each one's entire unlanded
  delta is a stale `Audited against` anchor line left by the re-anchor workflow. The single branch
  carrying apparent content, `origin/council/2026-11-11-addendum` (`6125c377`, 87 lines of
  `analytics/daily-research/2026-11-11.md`), is **byte-identical** to `main`'s copy —
  `git diff origin/main:<path> origin/council/2026-11-11-addendum:<path>` is empty — so it landed
  by squash. **Nothing committed is unlanded.**
- **This seat's own 2026-11-07 entry carried a counting defect, now fixed.** It recorded rule 13's
  adoption correctly and the rule did reach the enumeration in
  `.claude/agents/`-adjacent `agents/obsidian-archivist.md`, but the enumeration's lead sentence
  was never re-read against the list and said *"Twelve rules"* for twelve days over a
  thirteen-item list. Corrected to **fourteen** today with the read-back performed.
- **Rule 14 adopted**, and earned three times in one sitting — see the registry entry. Net effect
  on **D35**: real-defect carriers **3 → 2**; total listed files **8 → 9**, the increase being
  correctly-written inline code that `scripts/build_graph.py:81` does not strip.
- **D34 escalates from one missed sitting to four**, and is the session's headline. See
  [[Workflow Threads]] **D34** and the session record at
  `analytics/vault-sessions/2026-11-19.md`.

*Audited against `bc55080`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
`views/isds-workflow-3d/workflow.json`, `COUNCIL.md`, `README.md`, `METHODOLOGY.md`, `HANDOFF.md`,
`docs/`, `scripts/`, `scripts/site_templates/`, `.github/workflows/`, `tests/`,
`analytics/vault-sessions/`, and every remote branch tip.*

## 2026-11-07 (archivist session — thirty-third deployment)

- **No roster change and no contract change, the seventeenth consecutive session.** Audited
  against `f272ce32` (`origin/main`, clean tree) on the complete **2,600**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **139**, the twenty-fifth consecutive
  recurrence. `git log d358c426..origin/main -- .claude/agents/ prompts/ src/models.py` returns
  **no commit** across the 101-commit window. `.claude/agents/` has now been unchanged since
  `ae1f04b3` (2026-08-05), **94 days**.
- **Models re-read seat by seat, definition against vault note, all nine, by hand per rule 1.**
  Every note agrees with its definition: `claude-opus-5` for [[council-chairman]],
  [[research-analyst]], [[site-experience]] and [[systems-designer]]; `claude-opus-4-8` for
  [[analytics-officer]], [[integrity-officer]], [[obsidian-archivist]], [[research-editor]] and
  [[systems-researcher]]. `scripts/check_models.py` exits **0** over 12 flowchart cards
  independently. **No model drift.**
- **D28 corrected in this seat's own note — the session's substance.** [[Workflow Threads]] D28
  has carried *"squash merge breaks ancestry"* since `27cf2339` (2026-10-25), **seven weeks after
  `analytics/daily-research/2026-09-07.md:244` formally falsified the squash-merge hypothesis on
  the parent-count test.** Re-measured here: **201 of 206** PR-landing commits on `origin/main`
  have two parents, **5** have one, and only **#119** (`c12901e7`) and **#121** (`8c3034fa`) are
  squash landings — matching the chairman's 2026-11-06 figure in `STATE_OF_THE_ANSWER.md`,
  reached independently. The 2026-11-06 council census named **four** carriers and missed this
  one; **adopted as rule 13** in [[obsidian-archivist]] — a carrier census is incomplete until it
  has swept `agents/`, which no other seat reads.
- **The orphan sweep now has its own explanation.** Across **293** remote branches, **107** tips
  fail `git merge-base --is-ancestor <tip> origin/main`; **98** carry nothing but `reanchor.py`
  close-out or `.sent/`-marker commits and **9** carry a commit that is neither. All nine are
  already adjudicated: the standing five (F1, #110, #184, #165, `feat/research-council`), the
  three `claude/sweet-mccarthy-*` discharged at content level (`agents/Project Change Log.md:49`)
  and `working/gap-bridge-2026-08-29` discharged byte-identical on 2026-10-25. **No substantive
  work is newly stranded.**
- **D34 opened — this seat missed its 2026-11-04 sitting.** No `analytics/vault-sessions/
  2026-11-04.md`, no `vault/archivist-2026-11-04` branch, no commit, on a scheduled step day of
  `0 15 */3 * *`. The council sat that day and landed a 168,525-byte record, so the infrastructure
  was alive. Whether the run fired and died or never fired is not visible from here.
- **D35 opened — `scripts/build_graph.py` reports five files with links to nonexistent notes and
  three are parser artifacts.** `_WIKILINK` (`scripts/build_graph.py:83`) captures a trailing
  backslash from the idiomatic escaped pipe in a table alias, so
  `think-tank/multi-agent/20 - Options - frameworks.md:11` is reported against a target that
  exists; `_CODE_FENCE` (`:81`) does not strip inline code spans, so `[[:space:]]` in a `sed`
  command at `analytics/daily-research/2026-09-26.md:307` is read as a link; and
  `think-tank/README.md:4` illustrates the syntax in prose. The one real defect —
  `think-tank/website/interactive-upgrade-spec.md:23,:43` — is now **112 days** old, up from the
  81 recorded 2026-10-07. Parser fixes are the systems designer's; the spec is site-experience's.
- **D24 reproduced a seventh time**, now **28** files under `docs/` rather than 27; the addition is
  `docs/digests/2026-11-02.html`. `scripts/check_site_sync.py` prints *"OK: docs/ is in sync"* and
  exits **0** having rewritten them. Restored with `git checkout -- docs/` before staging.
- **D20 still red on `main`** at run **449** (`0680ab14`): job `guards` green, job `suite` red at
  *"The whole suite, not a named subset"*, **2 failed, 821 passed, 5 xfailed**;
  `tests/test_site_claims.py:165` computes `runs: 23` against pinned **16** and `:305` computes
  **18** against pinned **11** (22 and 17 on 2026-11-01). Taken from CI, **not** reproduced
  locally: `pytest` is absent from every interpreter in this container.
- **Unchanged and re-run, not restated** — F1 (`7514a655`, `6f9e1da0` still the only non-residue
  unlanded commits), D5 (**1 of 9**; only `.claude/agents/integrity-officer.md` names its own vault
  note), D6 (seventh observation: all three `get_session` model fields read `claude-opus-5`),
  D11 (#110 open, head `de73f9fa`), D19 (#184 open, head `529c744358`), D27 (no commit on `main`
  touches its five terms across 2,600).
- **HANDOFF.md verified current, not restamped.** `git log 7834fe2..origin/main --
  .github/workflows/ src/config.py scripts/ .claude/agents/` returns **no commit**.
- **Guards at `f272ce32`** — `check_models`, `check_lock`, `check_headline_lane`, `check_claims`,
  `check_seen_integrity`, `check_telemetry_privacy` and `check_marks` all exit **0**;
  `node tools/isds-workflow-3d/validate.mjs` exits **0** (10 chips / 30 cards / 44 edges, and
  `workflow.svg.j2` fresh on its inputs-sha256); `build_graph --dry-run` reports 254 notes, 493
  edges, **0** orphans. `check_sources` exits **1** on five missing `seeds/*.pdf` — `seeds/` is
  gitignored (`.gitignore:2`) and no workflow runs that guard, so this is a container artifact,
  not drift.

## 2026-11-01 (archivist session — thirty-second deployment)

Audited against `d358c426` (`origin/main`, clean tree) on the complete **2,499**-commit history
after `git fetch --unshallow`; clone arrived shallow at **120**, `HEAD` detached, the
twenty-fourth consecutive recurrence. Window `37375be0..d358c426` = **37** commits, all of them
inside `agents/`, `analytics/`, `STATE_OF_THE_ANSWER.md` and `state/research_log.json`.

- **[[Claim Map]] rows C11, C15 and C16 repaired** — each had been asserting a false status about
  the professor-facing surfaces, C11 for **51** days and C15/C16 for **84**. Every 2026-08
  reading preserved unedited; each row now carries a 2026-11-01 cell-by-cell table. C11 was closed
  by `74bd60c5` (2026-09-11); C16's five prose cells by `b6edc44`, `74bd60c`, `e78ebda`,
  `a7a6d14` and the `METHODOLOGY.md:49` amendment; C15's two by the `fingerprint.yaml` comment and
  the `quality-bar` card in `views/isds-workflow-3d/workflow.json`. C15's third cell was a line
  citation that had moved and is repointed `src/main.py:687-690` → `:262-303`, `:1048-1053`.
  (`agents/Claim Map.md`, rows at `## C11`, `## C15`, `## C16`.)
- **[[Workflow Threads]] D33 opened** — the generalisation: a closure recorded in a session record
  and not in the canonical note is lost, and [[Claim Map]]'s machine-moved currency anchor reports
  the note current regardless. C11's closure was recorded by this seat at
  `analytics/vault-sessions/2026-09-13.md:342` and never written into the note; four later
  sessions cited "C11" meaning the colliding taxonomy thread instead. Carries one **TO VERIFY**
  for Emory (`METHODOLOGY.md`, the last wrong cell, **D7**) and one **ACTION** for the systems
  designer (a hand-written audit field so a note can report a stale *reading* separately from a
  stale sha — **D10**'s remedy). (`agents/Workflow Threads.md`, `### D33`.)
- **Rules 11 and 12 adopted** in [[obsidian-archivist]]'s canonical enumeration; lead count read
  back against the enumeration and corrected ten → **twelve** in the same change set.
  (`agents/obsidian-archivist.md`, `### Adopted method rules`.)
- **Cadence correction, recorded rather than escalated.** The trigger named *"every 3 days"* runs
  `0 15 */3 * *`, a day-of-month step that resets on the 1st, so this sitting is **one day** after
  2026-10-31 and the next is 2026-11-04. Seven such compressions a year. No action for Emory; the
  defect was in the sentence every record opens with, and rule 12 ends it.
- **Two orphan branches cleared that the previous session could not.**
  `origin/claude/sweet-mccarthy-8mouy6` is contained — 38 ledger entries, **0** absent from `main`
  by `(date, thread_id)`. `origin/claude/sweet-mccarthy-d5kgmw` holds three 2026-08-01 ledger
  entries absent from `main`'s ledger and is nonetheless correctly unlanded:
  `analytics/daily-research/2026-08-01.md:452` rules the record non-canonical and bars its output
  from `analytics/insights.jsonl` except through canonical vetting, and `:454`'s queued 2026-08-02
  vetting ran.
- **No roster change and no contract change**, the sixteenth consecutive session.
  (`git log 37375be0..origin/main -- .claude/agents/ prompts/ src/models.py` → no commit.)

## 2026-10-31 (archivist session — thirty-first deployment)

Audited against `37375be0` (`origin/main`, clean tree), complete **2,462**-commit history after
`git fetch --unshallow`; clone arrived shallow at **127**, `HEAD` detached, the twenty-third
consecutive recurrence. Window `bb3cfc91..37375be0` = **65** commits. No roster or contract change
— the fifteenth consecutive session (`git log bb3cfc91..origin/main -- .claude/agents/ prompts/
src/models.py`, no commit).

**The instrument has not changed in 47 days, and that is this session's governing measurement.**
All 65 commits in the window touch only `agents/`, `analytics/`, `STATE_OF_THE_ANSWER.md` and
`state/research_log.json`. Widened to the whole period since the last code commit (`09f62c19`,
2026-09-14), `git diff --name-only 09f62c19..HEAD` filtered to everything outside the record paths
returns **0 files across 1,131 commits**. Last commit per path: `src/` and `scripts/` `4814b4b7`
(2026-09-13); `tests/` and `.github/workflows/` `09f62c19` (2026-09-14); `views/` and `README.md`
`a7a6d143` (2026-09-11); `prompts/` `93a69f71` (2026-08-27); `.claude/agents/` `ae1f04b3`
(2026-08-05); `COUNCIL.md` `939deaaa` (2026-08-03).

**D32 opened — three notes violate the managed-block invariant and no guard can see any of them.**
Swept over the 119 notes carrying a managed block, by delimiter *span* rather than count.
`analytics/daily-research/2026-09-11.md:619` quotes both delimiters inline in one prose bullet, so
it passes a count check while carrying no footer block; simulating `apply_block`
(`scripts/build_graph.py:192-199`) splits bullet `0911-N1` mid-sentence, +3 lines, and leaves the
note unlinked from the graph — which is what that bullet was itself reporting.
`analytics/daily-research/2026-08-05.md:806-810` quotes a complete block inside a code fence and is
benign only because the end delimiter was quoted too; the start alone would have destroyed ~223
lines. `analytics/daily-research/2026-09-29.md:1222` carries a stranded block, count 0 → 1 at
`a5a3d32e` and 1 → 2 at `14b0e212` when a post-merge addendum was appended past the footer.
`tests/test_build_graph.py:51` asserts the invariant only over a synthetic fixture; no
`scripts/check_*.py` guard mentions the delimiters. `build_graph` runs in **no** workflow, so the
defect is latent rather than firing. Escalated to [[systems-designer]] for the script and the
guard; the three notes are the council's dated records and were not edited.

**D27 upgraded — two adopted fabrication-taxonomy entries never landed, which makes the thread
method rather than research.** `claude/sweet-mccarthy-i95s3k` (`dee99ab5`, 2026-07-31, day **92**)
carries a council session whose integrity officer adopted "#6 SYNDICATION-AS-CORROBORATION" and
"#7 POSTURE ERASURE", called "the productive correction output" in that record's own accountability
section. Both return **0** files across `origin/main`; the canonical taxonomy
(`agents/integrity-officer.md:138`, 41 entries) gives 6 and 7 to different patterns, so a merge
would now collide. `15c8131` landed entries 7-10 the same day from a **different lineage**
(`git merge-base --is-ancestor` non-zero) and mentions neither pattern. `Liquidia` now returns 5
files on `main` — all five this seat's own escalation records; **0** across every research surface.
Routed to [[integrity-officer]] for re-adoption at free numbers, Emory for the lead.

**D31 refined — the missing set is 11 lanes, not the 7 the thread enumerated.** The headline figure
"4 of 15" was recorded correctly on 2026-10-16; what was short was the enumeration of which lanes
are absent, which 2026-10-28 gave as seven. Four more were never named: `aggregate.yml`, `send-digest.yml` (2026-06-16),
`heartbeat.yml` (2026-06-23), `human-review.yml` (2026-06-29) — three predating every lane already
listed. The professor-facing SVG in `docs/how-it-works.html` names the same four as the 3D manifest
and no others, so this is one gap in shared source data, not two renderer defects.

**Rule 10 adopted in [[obsidian-archivist]]**: the managed-block invariant is swept vault-wide every
session, by delimiter span and not by count. Count read back against the enumeration — ten rules,
numbered 1-10, no gaps. Carried and re-run unchanged: F1 (day 96, exactly 20 ledger lines on branch
absent from `main`, 0 the other way), D5 (day 79, 1 of 9), D6 (sixth observation), D10 (day 60),
D11 (day 64, PR #110 open), D19 (day 48, PR #184 open), D20 (day 47, 2 failed / 821 passed on CI's
pinned 3.12), D24 (day 30, seventh reproduction, 27 files), D29 (day 21, re-measured 159 dropped /
50 counted), D30. Session record: `analytics/vault-sessions/2026-10-31.md`.

## 2026-10-28 (archivist session — thirtieth deployment)

Audited against `bb3cfc91` (`origin/main`, clean tree), complete **2,397**-commit history after
`git fetch --unshallow`; clone arrived shallow at **135**, `HEAD` detached, the twenty-second
consecutive recurrence. Window `72e21a0..bb3cfc91` = **73** commits. No roster or contract change
— the fourteenth consecutive session (`git log 72e21a0..origin/main -- .claude/agents/ prompts/
src/models.py`, no commit).

**Three open escalations were restored after three sessions dropped them, and the selection
mechanism is now named.** Of the eleven rows on the 2026-10-16 escalation table
(`analytics/vault-sessions/2026-10-16.md:299`ff), the ten that reached 2026-10-25 are exactly the
ones carrying a designator. The three that did not — the callout-pattern defect at
`src/email_shell.py:83-89`, the insights-schema pointer at `COUNCIL.md:126-128`, and the
flowchart's lane coverage at `views/isds-workflow-3d/workflow.json` — vanished from
`2026-10-19.md`, `2026-10-22.md` and `2026-10-25.md` entirely, with `grep -c` returning 0 on each.
All three re-verified live at this head and opened as [[Workflow Threads]] **D29**, **D30**
and **D31**.

**The callout defect is larger than it was recorded.** `src/email_shell.py:83-89` matches its
marker only at line start after whitespace, and the body renderer reaches that test only after the
blockquote and heading branches have returned. Measured across all 29 committed session records:
**156** marker lines dropped (36 bold, 71 blockquoted-bold, 49 heading) against **42** counted,
and **19** records were emailed with a subject line saying nothing needed Emory. Proved by
rendering — `email_shell.render()` on `analytics/vault-sessions/2026-10-07.md` emits **0** callout
divs. The 2026-10-10 figure of 36 was correct for the one form it measured. The regex is also
`re.I`, so it over-counts prose beginning with the word *action*, as at
`analytics/vault-sessions/2026-10-01.md`. Owner: site-experience; `src/` was not edited.

**Own drift fixed.** The content-comparison rule adopted 2026-10-25 had never reached the
adopted-rules enumeration in `agents/obsidian-archivist.md`, whose count sentence still read
"Seven rules"; promoted to rule **8** with its original wording preserved at `:347-350`, and rule
**9** adopted from this session's own carrying failure. Count corrected to nine.

**Carried threads, each re-run:** F1 day 93 (unchanged, `7514a655` and `6f9e1da0`); D5 day 76,
still 1 of 9; D6 fifth observation, runtime `claude-opus-5` against a definition stating Opus 4.8;
D11 day 61 (PR #110, 2 substantive unlanded commits); D19 day 45 (PR #184, head `529c744358`); D20
day 44, drift widened to `{runs: 22, screened: 624, matches: 2}` against pinned
`{16, 492, 0}` and 17 `per_source` digests against pinned 11, with `pipeline-guards` run
`40685250936` red in job `suite` and green in job `guards`; D24 reproduced a sixth time at **27**
files; D27 day 89, still zero occurrences on `main` across 2,397 commits.

**Orphan sweep on the corrected method (PR state + `git cherry` + content check): five branches,
unchanged.** Two apparent new orphans were discharged by the content check rather than by
inference — `council/2026-08-13` and `council/2026-08-26` each carry an unlanded
`daily-update sent marker` commit whose file is present on `main`, landed under a different sha.
A further measured fact with no re-send risk: `analytics/daily-research/.sent/` holds 120 markers
on `main` and is missing `2026-07-30` and `2026-08-01`, the two days whose sends happened on the
unmerged cloud branches; `scripts/send_daily_update.py` keys its marker on the run's own date, so
historical gaps cannot cause a re-send.

Session record: `analytics/vault-sessions/2026-10-28.md`.

## 2026-10-25 (archivist session — twenty-ninth deployment)

Audited against `72e21a0` (`origin/main`, clean tree), complete **2,324**-commit history after
`git fetch --unshallow`; clone arrived shallow at **128**, `HEAD` detached. Window
`40df1bf..72e21a0` = **2** commits. No roster or contract change
(`git log 40df1bf..origin/main -- .claude/agents/ prompts/ src/models.py` → no commit).

**D27 opened — a verified research lead stranded 86 days, and this seat's own method hid it.**
*United Therapeutics Corp. v. Liquidia Technologies*, 2025 NCBC 37, on
`origin/claude/sweet-mccarthy-i95s3k` (`dee99ab`, 2026-07-31), has **zero** occurrences on
`main` across 2,324 commits (`git log -S` empty for `United Therapeutics`, `Liquidia`,
`2025 NCBC 37`, `treprostinil`, `Cranfill Sumner`). Never queued by the 2026-08-01 rulings —
`analytics/daily-research/2026-08-01.md:452` ruling (b) queued only the China–Switzerland
findings. Certified "superseded" by four sessions on the evidence of line counts
(`agents/obsidian-archivist.md:323`; `analytics/vault-sessions/2026-10-22.md:215`). Escalated to
Emory for one ruling; **not** entered into canon, which is not this seat's to do.

**D28 opened and closed in the same pass — the landing query is corrected.** Across 262 remote
branches and 293 PRs: `--is-ancestor` **90**, `git cherry` **86**, PR `merged_at` **7**. All three
wrong alone; F1 (`chore/operator-marks-2026-07-27`, PR #27 merged 2026-07-27, `7514a65` and
`6f9e1da` pushed after and never landed) proves the PR test under-reports. Convention is now PR
state **plus** `git cherry` **plus** a content check. Backlog corrected **6 → 5**:
`working/gap-bridge-2026-08-29` is byte-identical to `main` at 215 lines and comes off the list.

**D20 measured for the first time in three sessions.** `pytest` and the suite's imports install
into `python3.13` (bare `pip` targets 3.13, bare `python3` is 3.11.17 — the trap that stalled the
three previous attempts). Full run **6 failed / 830 passed / 5 xfailed**; under CI's own command
(`pytest tests -q --ignore=tests/test_one_pagers.py`, `pipeline-guards.yml:241`) **2 failed / 821
passed / 5 xfailed**. The two are the stale pinned constants at `tests/test_site_claims.py:165`
(computed `{runs: 21, screened: 611, matches: 1}` vs pinned `{runs: 16, screened: 492,
matches: 0}`) and `:305` (16 vs 11). `pipeline-guards` red on `main` at run `40192370097`, job
`suite`, on `5ced0f0` today and `ba8ba77` yesterday. The four `tests/test_one_pagers.py` failures
are **not** the project's: `seeds/` is gitignored by standing rule and CI excludes the file by
design (`pipeline-guards.yml:217-221`), already recorded at `agents/Workflow Threads.md:1990`.

**Unchanged, re-measured:** `check_currency.py` 5 notes / 9 claims / **0** failed (three hard
`FAIL`s discharged as shallow-clone artifacts, as on prior sessions); D24 reproduced a **fifth**
time at **26** files, tree restored with `git checkout -- docs/` before staging; D5 at 1 of 9
(day 73); D6 on a fourth runtime query; `README.md:56`'s "ten sources" verified against
`all_sources()` = 10; `scripts/build_graph.py:195-197` still replaces from the first start marker
with no `count=1`, so the no-quoting discipline remains load-bearing.

Session record: `analytics/vault-sessions/2026-10-25.md`.

## 2026-10-22 (archivist session — twenty-eighth deployment)

*Audited against `7834fe2` (`origin/main`, clean tree), on a complete **2,254**-commit history —
the container's clone arrived shallow at **110** commits with `HEAD` detached, the **twentieth
consecutive** session, so every sha, ancestry test and orphan figure below was re-derived after
`git fetch --unshallow`. Window `f7e4bf5..7834fe2` = **53** commits, three days; cadence held.*

**No roster change and no contract change, for the twelfth consecutive session.**
`git log f7e4bf5..HEAD -- .claude/agents/ prompts/ src/models.py` returns no commit. The nine
definitions and the nine vault notes were compared as a table for the first time and **all nine
models match**; the first pass reported five mismatches and was a defect in this seat's own regex,
not in the vault (`agents/Agent Registry.md`, 2026-10-22 entry).

**Three gaps in this seat's own change log are closed, and they were the ones named rather than
carried.** The 2026-10-19 session measured that `agents/obsidian-archivist.md` had no entry for
**2026-08-13**, **2026-09-07** or **2026-09-13**, wrote the three recent gaps it could, and
directed these three to the next session instead of quietly dropping them. All three are now
written from the committed records on `main` — `67c80f7`/`322a846` PR #78, `4eb3fc9`/`1f41604`
PR #144, `262e531`/`7a3d14a` PR #174 — and re-measured: **26** session-record dates, **26**
with a change-log entry, **0** missing.

**F1 re-measured at day eighty-seven and checked by content, not only by ancestry.**
`origin/chore/operator-marks-2026-07-27` still carries **20** ledger lines — **17 operator marks
and 3 claims** — that `main` has never held, confirmed by a line-level `comm` of the two blobs,
not by the `--is-ancestor` test alone. `main`'s `analytics/verification_ledger.jsonl` has not been
written since `8891c21` (2026-07-27). No open pull request exists for the branch.

**D20 gained a constant, and it is a change in kind.** `matches` moved **0 → 1** between CI runs
`39252488795` (2026-10-19) and `39776796237` (2026-10-22): the **2026-10-19 weekly digest**
recorded the first above-threshold match in the committed archive
(`digests/2026-10-19_ISDS-Thematic-Watch/meta.json`, `bc2eff4`). The published site states this
correctly; the pinned test constants do not. Site verified right, tests verified wrong.

**D5 at day seventy, D24 reproduced a fourth time at 26 files, D26's floor raised 25 → 28.**
All re-measured, all unchanged in owner. Full record and escalations:
`analytics/vault-sessions/2026-10-22.md`.

## 2026-10-19 (archivist session — twenty-seventh deployment)

*Audited against `f7e4bf5` (`origin/main`, clean tree), on a complete **2,201**-commit history —
the container's clone arrived shallow at **6** graft points (5 after a first `--deepen=300`; the
arrival commit count was not recorded before deepening, so it is not stated) with `origin/main`
stale at `240ef1a`
(2026-10-12) and `HEAD` detached, so every sha, ancestry test and orphan figure below was
re-derived after `git fetch --unshallow`. Paths: `.claude/agents/`, `prompts/`, `src/models.py`,
`agents/`, `.github/workflows/`, `tests/test_site_claims.py`, `HANDOFF.md`, `docs/`,
`analytics/`, `state/`.*

**Contract state: no roster change and no contract change, the eleventh consecutive session.**
`git log dad7a52..HEAD -- .claude/agents/ prompts/ src/models.py` returns no commit across a
**68**-commit window. The window touched **two** paths outside `agents/` and `analytics/` —
`STATE_OF_THE_ANSWER.md` and `state/research_log.json` — making it narrower than the 2026-10-16
window, which the previous entry called the narrowest ever measured. All nine definitions re-read at
`f7e4bf5` declare `model: opus`; the 4 Opus 5 / 5 Opus 4.8 description split is unchanged.
`scripts/check_models.py`, `check_claims.py`, `check_site_sync.py`, `check_lock.py`,
`check_seen_integrity.py`, `check_telemetry_privacy.py` and `check_headline_lane.py` all exit 0;
`check_currency.py` reports **1 failed**, the known self-clearing `STALE` on [[Workflow Threads]]
from the day's scholar-intake commit `f7e4bf5`.

**D26 opened — the daily council's Rule 0 composition.** `prompts/daily_council_protocol.md:12`
directs that exactly `research-analyst` and `council-chairman` be convened, and `:14-15` that the
integrity challenge not be separately convened. The council has instead convened
`research-analyst` and `integrity-officer` with the chairman in his own seat, on the ground that
the operator's rule against a performed seat forbids the alternative — the chairman's reasoning at
`analytics/daily-research/2026-10-19.md:25-26`. Declared in 12 of 121 daily records, the September
chain enumerated to fourteen consecutive sittings at
`analytics/daily-research/2026-09-14.md:1010-1011` and audited intact by the officer at `:554`.
Recorded procedurally at `STATE_OF_THE_ANSWER.md:33` (objection `1017-C10`) but carried **nowhere**
under `agents/`: `Rule 0` returned 0 occurrences in [[Workflow Threads]] across 11,944 lines of 13
notes. **This seat records the chairman's resolution as correct and the gap as its own defect.** This
session also found that `agents/obsidian-archivist.md`'s change log was missing **six** of the **25**
distinct dates carried by the 26 dated records under `analytics/vault-sessions/` — 2026-08-13,
2026-09-07, 2026-09-13, 2026-10-10, 2026-10-13, 2026-10-16 — the same class the 2026-10-13 entry
caught in [[Agent Registry]]'s log, which had likewise stopped at 2026-10-07. The three recent are
written in from the records on `main`; the three older are named and left open.
The contract text is a `prompts/` edit and therefore Emory's; opened as **D26** in
[[Workflow Threads]].

**Two carried threads re-measured, and both had drifted in their figures while holding in their
shape.** **D20** — `pipeline-guards` is still red on `main`, now **35 days** since 2026-09-14, read
from CI run **#357** (`39252488795`, on `4afa127`): **2 failed, 821 passed, 5 xfailed**. The two
`tests/test_site_claims.py` failures are the same two, but the archive has moved from the 17 / 499
/ 12 this thread recorded to **20 runs / 579 screened / 15 digests**, so the re-measurement its next
action asks for grows with every weekly digest. **D24** — `scripts/check_site_sync.py` left
**25** modified tracked files under `docs/` this session, not the 24 recorded since 2026-10-01; the
addition is `docs/digests/2026-10-12.html`, published by `240ef1a` and the only `docs/` html file
added since 2026-10-04. Stamp-only confirmed by arithmetic — 25 insertions, 25 deletions, 25 files
— then restored. Both remain the systems designer's; `tests/` and `scripts/` are outside this
seat's paths.

**HANDOFF.md corrected, and the omission was this seat's to find.** `.github/workflows/` holds 15
workflows, **6** of them scheduled. The *"What runs, when"* section documented **3**.
`daily-update` and `heartbeat` were named elsewhere in the file without their schedules, and
**`vault-log` appeared nowhere in the file at all** — the daily 16:00 UTC job
(`.github/workflows/vault-log.yml`) that emails the archivist's own session record, which is to say
the one channel by which these sessions reach Emory. All three are now documented with their crons
quoted from the `cron:` lines, and the section carries an explicit statement of its own edges
naming the 9 event-driven workflows it does not cover. The file's own currency anchor advanced
`7f10729` → `f7e4bf5` on a measurement: its four declared paths returned **no commit** in the
window, so its content was true as written.

**Orphan check clean, by the established classification rather than by the raw ancestry test.**
Over **250** remote branches, `git merge-base --is-ancestor` returns **78** that are not ancestors
of `origin/main`; **67** carry nothing but the bot's `chore(currency): re-anchor tracked notes`
close-out and are cosmetic, and **11** carry genuinely unlanded non-bot commits. The eleven are the
same eleven the 2026-10-16 entry named, and the newest unlanded non-bot work is still **2026-09-13**
— so nothing committed in the five weeks since has failed to reach `main`, and the 2026-07-31
failure this standing session exists to catch has not recurred. Counts moved only in the cosmetic
column, 59 → 67.

## 2026-10-16 (archivist session — twenty-sixth deployment)

*Audited against `dad7a52` (`origin/main`, clean tree), on a complete **2,133**-commit history —
the container's clone arrived shallow at **160** commits, the **eighteenth consecutive** session,
so every sha, ancestry test and orphan figure was re-derived after `git fetch --unshallow`.*

- **No roster change and no contract change, the tenth consecutive session.** Window
  `5c26738..dad7a52`, **108** commits; `git log 5c26738..HEAD -- .claude/agents/ prompts/
  src/models.py` returns no commit. **The window is the narrowest yet measured: the only files
  touched outside `analytics/`, `agents/` and `moc/` are `STATE_OF_THE_ANSWER.md` (17 commits),
  `state/research_log.json` (3) and `state/deferred.json` (1).** No code, test, prompt, workflow or
  documentation surface moved, so escalations 1, 5, 8, 9 and 11 are unchanged by mechanism, not by
  re-measurement.
- **Roster drift corrected in [[Agent Registry]] — this seat's own note.** All nine
  `.claude/agents/` definitions declare `model: opus`, a tier, and none declares a concrete id
  (read at `dad7a52`; seven since `16836d1`/`939deaa`, two since `c25ea64`). Seven of nine roster
  rows had cited a `src/models.py` constant with no caveat. Those constants bind the programmatic
  path only — `src/research_brief.py:136-145`, called at `:313`, `:343`, `:373`, `:398`, and
  `scripts/build_graph.py:139` — which is live (`src/config.py:342`). The nine seats are dispatched
  from frontmatter instead. `scripts/check_models.py:36-41` already stated the distinction; the
  roster did not. All nine rows now carry it. No `.claude/agents/` file was edited.
- **Three corrections to the 2026-10-13 archivist entry's figures**, which stands as written
  because it is a dated record. The read path is **19** files, not 22 — the nine definitions name
  **10** prompts, and `prompts/classifier.txt`, `prompts/classifier_v2.txt` and
  `prompts/triage.txt` are named in none of them. The every-seat rule set is **13 rows / 16
  rules**, not 11 — two rows predate that entry's 2026-09-04 window: the four relay method rules
  (2026-08-04, `51bb7a2`) and *open the line* (2026-08-07, `7adfd68`), both returning **0** in the
  19 read-path files. And the 0-of-N result establishes less than that entry claimed: four of the
  sixteen rules visibly fired in `analytics/daily-research/2026-10-16.md` (prior-art screen 8,
  carrying-span 8, probe 9, paste-back 2), so the rules arrive — by the chairman's memory, the
  route `analytics/daily-research/2026-08-22.md:1614-1620` (`761faee`) already measured as
  insufficient. **D5 sharpened, day 64.**
- **Orphan check clean.** Over **241** remote branches, **70** are not ancestors of `origin/main`;
  **59** carry nothing but the bot's re-anchor close-out and **11** carry genuinely unlanded
  non-bot commits, newest **2026-09-13**. All eleven were already recorded in the vault, each
  verified by name before this line was written. Nothing committed since 2026-09-13 has failed to
  land; the prior session's four commits (`ef91c3a`, `6c88fd3`, `e415b28`, `86afa6a`) are all
  ancestors of `origin/main`.
- **Escalation 10 resolved in practice, by the chairman's own seat.** `STATE_OF_THE_ANSWER.md`
  carries `COUNCIL UPDATE` blocks for 2026-10-14, 10-15 and 10-16 — three consecutive days since
  the convention was flagged as intermittent on 2026-10-13. The older gaps (10-11, 10-12, 10-07,
  10-01 to 10-04) are left as they are.
- Session record: `analytics/vault-sessions/2026-10-16.md`.

## 2026-10-13 (archivist session — twenty-fifth deployment)

*Audited against `5c26738` (`origin/main`, clean tree), on a complete **2,025**-commit history —
the container's clone arrived shallow at **139** commits, the **seventeenth consecutive** session,
so every sha, ancestry test and orphan figure below was resolved only after `git fetch
--unshallow`. Window `7f10729..5c26738` = **97** commits, three days; cadence held. Paths:
`.claude/agents/`, `prompts/`, `src/models.py`, `agents/`, `analytics/`,
`views/isds-workflow-3d/workflow.json`, `README.md`, `METHODOLOGY.md`, `COUNCIL.md`, `HANDOFF.md`,
`docs/`, `tests/`.*

**Contract state: no roster change and no contract change, the ninth consecutive session.**
`git log 7f10729..HEAD -- .claude/agents/ prompts/ src/models.py` returns no commit.
`scripts/check_models.py`, `scripts/check_claims.py`, `scripts/check_site_sync.py` and
`scripts/check_lock.py` all exit 0; `scripts/check_currency.py` reports **1 failed**, a lone
`STALE` on [[Workflow Threads]] from the day's scholar-intake commit `5c26738`, which the bot
moves.

**The every-seat rule gap, measured and half-fixed.** Eleven rows in [[Agent Registry]]'s
*Adopted method rules by seat* table were adopted as binding on **every seat** between 2026-09-04
and 2026-09-24. All eleven appear in **0** of the **22** files that make up every seat's read
path; [[council-chairman]]'s note carried **0 of 11** and [[research-analyst]]'s **0 of 11**,
against [[integrity-officer]]'s **5 of 11**. Both notes now carry all eleven with provenance and
with the read-path limit stated rather than glossed. The remaining half is a contract edit and is
Emory's — [[Workflow Threads]] **D5**, day sixty-one.

**This log's companion had skipped a deployment.** [[Agent Registry]]'s change log ended at
2026-10-07 and `2026-10-10` returned 0 occurrences in it; the twenty-fourth deployment was
recorded here and nowhere there. Both the missed entry and this one are now in the registry,
the former marked entered-late.

**The project's own test suite has been red for twenty-nine days and the figure drift widened on
schedule.** `tests/test_site_claims.py` pins `runs: 16`, `screened: 492` and 11 per-source
digests; the committed archive now holds **20**, **579** and **15**. The 2026-10-10 record
predicted the next break at 2026-10-12 and the weekly digest `240ef1a` landed that day and
produced it. **The built site is correct** — `docs/index.html` states 20 runs and 579 screenings
and `check_site_sync.py` passes — so nothing Dr. Benavides reads is wrong; the stale literals live
only in the test. `tests/` is the systems designer's and is escalated, not edited.

**The 3D flowchart does not carry the project's guard layer or three of its email deliverables.**
`views/isds-workflow-3d/workflow.json` holds 30 nodes whose `evidence` arrays cite scripts and
workflow files by path. Measured at `5c26738`: of the **15** files in `.github/workflows/`, **4**
are cited anywhere in it (`weekly.yml`, `daily-update.yml`, `fetch-relay.yml`, `site-sync.yml`);
`check_currency`, `check_models`, `check_marks`, `check_claims`, `reanchor`, `send_aggregate`,
`send_archived`, `send_vault_log` and `scholar_intake` return **0** occurrences each, and no node
represents the guard layer. The manifest is the systems designer's; escalated, not edited.

**Full record:** `analytics/vault-sessions/2026-10-13.md`.

## 2026-10-10 (archivist session — twenty-fourth deployment)

*Audited against `7f10729` (`origin/main`, clean tree), on a complete **1,928**-commit history —
the container's clone arrived shallow at **162**, the **sixteenth consecutive** session, so every
sha, ancestry test and orphan figure below was resolved only after `git fetch --unshallow`. Window
`bc35cfb..7f10729` = **90** commits, three days. Paths: `.claude/agents/`, `prompts/`,
`src/models.py`, `agents/`, `analytics/`, `README.md`, `docs/`, `scripts/`, `tests/`,
`METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `views/isds-workflow-3d/workflow.json`, and every
remote branch tip.*

**No project change to record under this seat's remit, for the eighth consecutive session.** Zero
commits in the 90-commit window touched `.claude/agents/`, `prompts/`, `src/models.py`, `src/`,
`scripts/`, `tests/`, `.github/`, `docs/`, `views/`, `METHODOLOGY.md`, `README.md`, `HANDOFF.md`
or `COUNCIL.md`. All 90 are council records and their bot close-outs. The roster, the nine seat
definitions and every model binding are unchanged since `bc35cfb`.

**Vault changes made this session, all within the record paths this seat may self-merge.**

- **The 2026-09-07 shallow-clone method rule written into the two bound seats' notes that
  lacked it.** `agents/integrity-officer.md` and `agents/research-analyst.md` each gained the
  rule in their *Adopted method rules* sections. Screened before writing: `shallow` returned
  **0** occurrences in both notes and **0** in both seat definitions. The rule binds three
  seats — [[council-chairman]], [[research-analyst]], [[integrity-officer]] — per the
  [[Agent Registry]] method-rules table, binding 2026-09-07, `34b3970`.
- **A distinct defect from D5, recorded against the one seat D5 exempts.**
  `.claude/agents/integrity-officer.md:50` already points at `agents/integrity-officer.md`
  ("The taxonomy's home is …") — it is the single seat whose definition points at its own vault
  note. The pointer was live and the rule was **absent at the destination**: carrier present,
  cargo missing. That is the archivist's to fix and it is now fixed.
- **A currency anchor added to `HANDOFF.md`**, which had none, with its own limit stated in the
  note: `scripts/check_currency.py`'s `TRACKED` map covers five notes and `HANDOFF.md` is not
  among them (`HANDOFF` returns 0 occurrences in that script at this head), so the anchor is
  recorded but not machine-checked. Adding it to `TRACKED` is a `scripts/` edit and escalated,
  not taken.

## 2026-10-07 (archivist session — twenty-third deployment)

*Audited against `bc35cfb` (`main`, clean tree), on a complete **1,838**-commit history — the
container's clone arrived shallow at **151**, the **fifteenth consecutive** session, so every sha,
ancestry test and orphan figure below was resolved only after `git fetch --unshallow`. Window
`b773cf1..bc35cfb` = **66** commits, three days. Paths: `.claude/agents/`, `prompts/`,
`src/models.py`, `agents/`, `analytics/`, `README.md`, `docs/`, `scripts/`, `tests/`,
`METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `views/isds-workflow-3d/workflow.json`, and every
remote branch tip.*

**No project change to record under this seat's remit, for the seventh consecutive session.** Zero
commits to `.claude/agents/`, `prompts/`, `src/models.py`, `src/`, `scripts/`, `tests/`,
`.github/`, `docs/`, `views/`, `METHODOLOGY.md`, `README.md`, `HANDOFF.md`, `COUNCIL.md` or
`fingerprint.yaml`. All 66 commits in the window are `analytics/` (54 touched), `agents/` (44),
`STATE_OF_THE_ANSWER.md` (13) and `state/` (4) — council sittings of 2026-10-05, 10-06 and 10-07,
scholar intake, sent markers, and the re-anchor bot.

**Changes to the vault, made by this session and cited to the paths they touch.**

- **`agents/Workflow Threads.md` — thread D25 opened, with a concordance.** The council adopted a
  durable escalation-slug namespace on 2026-10-02 (`analytics/daily-research/2026-10-02.md:1639-1700`,
  each entry stamped `[was (b)]` … `[was (m)]`, on the chairman's 2026-10-01 request at
  `2026-10-01.md:1472-1475`). **Eleven `esc-*` slugs, 66 carriers across the tracked tree, and this
  project's open-work index carried none of them**: `grep -oE 'esc-[a-z0-9-]+'` over
  `agents/Workflow Threads.md` returned nothing at `bc35cfb`. D25 writes the concordance — **six of
  the eleven resolve to an existing thread, five name live escalations with no entry in that note at
  all.** Five days between the adoption and the index recording it.
- **`agents/obsidian-archivist.md` — the method-rule count corrected a second time, and the
  2026-10-04 correction withdrawn as wrong.** That correction moved the lead sentence from "Four
  rules" to "Five" and stated that five were listed; **six were listed, because `2e2e38b`
  (2026-10-01) appended rules 5 AND 6** — shown by `git log -S` on either rule's own text returning
  that single commit. The original 2026-10-04 wording is preserved verbatim beside the new
  correction per this seat's supersede-never-overwrite convention.
- **`agents/obsidian-archivist.md` — method rule 7 adopted:** `git merge-base --is-ancestor` is not
  a test of whether a commit landed, because this repository squash-merges. The refutation is the
  chairman's (`analytics/daily-research/2026-10-02.md:1657-1661`, demonstrated at that record's
  §3.3) and was reproduced here rather than carried: `origin/council/2026-10-04` (`1b50267`) is a
  non-ancestor whose entire unlanded content is one `Audited against` sha line, its substance having
  landed as the squash commit `3ccaffc`. **Adding rule 7 made the just-corrected lead count wrong
  again; the read-back caught it in the same change set and the lead now reads "Seven".**
- **`agents/Agent Registry.md` — the read-path gap widened from the council's census**, re-executed
  here: four content paths (`lit-review/ferguson-memo.md`, `lit-review/kim-memo.md`,
  `agents/Workflow Threads.md`, `analytics/search-results/`) are named in **0** of the nine
  definitions, and `state/research_log.json` in **1** — the chairman's, never the analyst's.

**No change to any deliverable, and none was due.** `README.md`, `METHODOLOGY.md`, `COUNCIL.md`,
`HANDOFF.md`, `docs/`, `scripts/site_templates/`, `prompts/` and
`views/isds-workflow-3d/workflow.json` are untouched by this session and unchanged in the window.

## 2026-10-04 (archivist session — twenty-second deployment)

*Audited against `b773cf1` (`main`), on a complete **1,772**-commit history — the container's clone
arrived shallow at **135**, the **fourteenth consecutive** session, so every sha below was resolved
only after `git fetch --unshallow`. Window `d511280..b773cf1` = **65** commits, three days. Paths:
`.claude/agents/`, `prompts/`, `src/models.py`, `agents/`, `analytics/`, `README.md`, `docs/`,
`scripts/`, `tests/`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`,
`views/isds-workflow-3d/workflow.json`.*

**No project change to record under this seat's remit, for the sixth consecutive session.** Zero
commits to `.claude/agents/`, `prompts/`, `src/models.py`, `src/`, `scripts/`, `tests/`,
`.github/`, `docs/`, `views/`, `METHODOLOGY.md`, `README.md`, `HANDOFF.md` or `COUNCIL.md`. All 65
commits in the window are `agents/` (9) and `analytics/` (50) — council sittings, scholar intake,
and this seat's own records. Guards at `b773cf1`: `check_models.py` **0**, `check_site_sync.py`
**0**, `check_claims.py` **0**, `check_lock.py` **0**, `check_seen_integrity.py` **0**,
`check_telemetry_privacy.py` **0**, `check_headline_lane.py` **0**; `check_currency.py` **9 claims
/ 1 failed**, the one failure a `[skip ci]` intake commit touching [[Workflow Threads]]' declared
paths, which `reanchor.yml` clears on merge.

**Records changed, each sourced.**

- **This seat's adopted-method-rules lead sentence corrected** — it read "Four rules … from four
  separate failures" against five rules listed, rule 5 having been appended by `2e2e38b`
  (2026-10-01) without the lead being re-counted. `agents/obsidian-archivist.md`.
- **The change-log gap for 2026-08-28 and 2026-09-01 is closed**, thirty-seven days after it
  opened, by re-derivation from the two landed session records
  (`analytics/vault-sessions/2026-08-28.md`, 350 lines; `2026-09-01.md`, 214 lines) rather than by
  cherry-picking `origin/vault/archivist-2026-08-28` (`de73f9f`), whose note edits are now ~1,600
  commits stale. The 2026-09-01 session was right that re-deriving beats importing; what no
  session until now did was the re-deriving. The original 2026-09-04 gap note is preserved
  unedited beneath the closure note.
- **[[Workflow Threads]] F1 reframed rather than re-reported**, and this is the session's
  substantive finding. The orphaned operator-marks branch (`6f9e1da`, day sixty-nine) carries
  sixteen `operator_verified` marks and **one `operator_rejected`** — claim `7dd2f272f130…`,
  marked 2026-07-27, rejecting the *Hela Schwarz* failure-to-withdraw framing as IAReporter
  title-mining. **The council re-derived the identical defect from scratch on 2026-08-23**
  (`0823-B8`), twenty-seven days later, and the repair then ran three sessions and six instances
  (`0823-B8`, `0824-B1`, `0825-B1`). `src/integrity_gate.py:155-157` drops an `operator_rejected`
  claim from every asserted section; `prompts/research_analyst.txt:191` makes the ledger binding on
  the analyst. The thread also carried a dated 2026-08-04 line — *"the rejected framing does not
  appear in `STATE_OF_THE_ANSWER.md` today"* — that is now false on its facts (it appears at
  `:995`, `:1121`, `:1126`) but sound in its conclusion, because all three instances are correctly
  markered as withdrawn. **F1 is a records-integrity gap, not a live research defect**, and is
  recorded as such.
- **D20 re-measured and the fix resized.** `pipeline-guards` red for **50 consecutive runs** on
  `main`, last green run **199** (`529e32d`, 2026-09-14). **Six** pinned constants are stale in
  `tests/test_site_claims.py`, not the three the short-circuiting assert reveals; the true values
  were computed off the archive this session. `tests/` is outside this seat's paths — escalated.
- **D24 reproduced** by running `check_site_sync.py` at `b773cf1`: exit **0**, 24 `docs/` files
  left dirty, diff verified stamp-only, tree restored with `git checkout -- docs/` before staging.
- **D19 re-verified from the blobs**, not carried: branch `src/config.py:223` still defaults
  `TRIAGE_ENABLED` to `"0"` with no `TRIAGE_MAX_CALLS_PER_RUN`, against `main`'s `"1"` and `100`
  (`:264`, `:276`, `7735159`, Ruling 4(a) of 2026-09-13). PR #184 now conflicts on seven files and
  has had no review or check run in twenty-one days. **34** dangling R2.1 citations remain live on
  `main`; `tests/test_r21_citations.py` is absent from `main` altogether.
- **D5 re-tested, day fifty-two: eight of nine definitions still never name their own vault note**,
  and the holdout vocabulary is still absent from the research analyst's entire read path —
  sixty-two days after the 2026-08-03 failure that absence produced.
- **D6 recorded as documented-and-closed** on a fifth identical reading
  (`configured_model`, `session_context.model` and `external_metadata.last_served_model` all
  `claude-opus-5`, `origin: scheduled_trigger`). The Model line stays as written; editing it would
  ratify a substitution nobody authorised.

**PR #110 is now empty of content but is still open, and closing it needs Emory.** Thirty-seven
days open. Its session record landed in full on `main` on 2026-08-28
(`analytics/vault-sessions/2026-08-28.md`, 350 lines, byte-identical to the branch copy) and its
remaining note edits are superseded by the re-derived entries above, so **there is nothing left in
it to land**. This seat posted that reasoning to the PR as a closing rationale
(`#110 issuecomment-5981527462`) and then **attempted the close and was refused**: the session's
permission mode blocks external state changes, so the `PATCH … state=closed` call was denied.
**The comment landed; the close did not.** Recorded precisely because the 2026-10-01 session found
the inverse failure on PR #150 — a record saying "needs you, one click" for an action the session
had itself already taken — and the two are only distinguishable if each session states which of
the two it did. This one asked, tried, and could not.

## 2026-10-01 (archivist session — twenty-first deployment)

*Audited against `d511280` (`main`), on a complete **1,707**-commit history — the container's clone
arrived shallow at **119**, the **thirteenth consecutive** session, so every sha below was resolved
only after `git fetch --unshallow`. Window `50482a4..d511280` = **62** commits, three days. Paths:
`.claude/agents/`, `prompts/`, `src/models.py`, `agents/`, `analytics/`, `README.md`, `docs/`,
`scripts/site_templates/`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`,
`views/isds-workflow-3d/workflow.json`, `scripts/`, `tests/`, `.github/`, `src/`.*

- **Contract paths unmoved for the fifth consecutive session.** `git log 50482a4..d511280 --
  .claude/agents/ prompts/ src/models.py` returns **zero** commits; **zero** on `scripts/`,
  `tests/`, `.github/`, `src/`; **zero** on `README.md`, `scripts/site_templates/`,
  `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `views/isds-workflow-3d/workflow.json`. The one
  deliverable-surface commit is `461204c`, the weekly digest build, which rewrites `docs/` as
  generated output. `scripts/check_models.py` exits **0** over 12 cards; `src/models.py` unchanged
  at `claude-opus-5` / `claude-opus-4-8` / `claude-haiku-4-5-20251001` (`:26-35`).
- **PR #184 is not landable as written, and five sessions of this log described it as though it
  were.** Merged into `origin/main` in a scratch worktree: **seven conflicts**, five of them the
  machine-owned anchor line (**D16**, harmless), two of them `src/config.py` and `src/triage.py`.
  The branch tip `529c744` (2026-09-13T22:49:39Z) predates `7735159` (**23:22:11Z**, *"the semantic
  triage pass ships ON, capped at 100 calls a run"*, council **Ruling 4(a)**) by 32m32s and has not
  moved since, so it still carries `TRIAGE_ENABLED` default `"0"` and no
  `TRIAGE_MAX_CALLS_PER_RUN`. Landing it carelessly reverses a dated council ruling and deletes the
  per-run cost cap. It also goes **red on merge** by its own design: the strict xfail in
  `tests/test_r21_citations.py` waits on `analytics/locked_set/VALIDATION_RECORD.md`, which landed
  on `main` at `a229f7b` eighteen days ago. [[Workflow Threads]] **D19**; method rule 5.
- **[[Agent Registry]]'s change log skipped 2026-09-28.** `git show --stat 5c05d73` shows that
  session changed `agents/Agent Registry.md` by **one line** — its `reanchor.py` anchor — and
  `59dff31`, the session's substantive commit, does not touch the file. Because that note instructs
  the next session to distrust the anchor and query from *"the last dated snapshot block"*, the
  effective anchor was **`b577683`** (2026-09-25), 47 commits stale. Both the missing 2026-09-28
  entry and the 2026-10-01 entry are now written, the former marked ENTERED LATE.
- **D23 closed — PR #150 is `closed`, `merged: false`** (`closed_at` 2026-09-28T15:20:24Z, head
  `f73ac06`): the outcome the 2026-09-28 escalation asked for, with nothing taken from it. **Open
  PRs are now two**, #184 (day 18) and #110 (day 34). **Who closed it is TO VERIFY** — the actor is
  login `jackemorywilliams-bit`, shared by the operator and every agent session, and the close lands
  3 seconds after that session's own merge commit, six hours before the email reached Emory. Method
  rule 6 adopted: this seat may not attribute an action to Emory from the GitHub actor field.
- **D20 — the nineteenth digest landed and all five pinned constants moved at once.** `461204c`
  (2026-09-28T20:04:16Z) added `digests/2026-09-28_ISDS-Thematic-Watch/`. Against
  `tests/test_site_claims.py`: runs 16→**19**, screened 492→**544**, `per_source` digests 11→**14**,
  items 191→**243**, their screened 230→**282**. Confirmed from CI run **267** (`b1ab1e2`), job
  `suite`: **2 failed, 821 passed, 5 xfailed**. `main` red for the seventeenth day. **The published
  site is correct** — `docs/index.html` says 19 runs / 544 screened, matching the archive.
- **F1 at day sixty-six, re-counted from the two blobs and unchanged:** `main` 58 events / 37
  claims / **21** marks; `6f9e1da` 78 / 40 / **38**. **17 marks and 3 claims** (`7511d41b…`,
  `f40761bd…`, `f4375b9f…`) `main` has never held. The oldest substantive orphan in the repository
  and the only one carrying operator-authored content.
- **Orphan check, with a corrected method.** 206 remote branches, **51** not ancestors of
  `origin/main`; tested per added line against `main`'s current copy, **41** have their content
  entirely on `main` and **10** carry content `main` lacks. **Nothing committed since 2026-09-13 has
  failed to reach `main`** — the newest substantive orphan is PR #184's branch. The method itself was
  corrected mid-session: `git diff origin/main...<tip>` answers *what did this branch change*, not
  *what does `main` lack*, and it produced a false escalation about six unlanded `METHODOLOGY.md`
  rewrites that reading `main` directly falsified (`METHODOLOGY.md:73` already carries the corrected
  wording). [[Workflow Threads]] **F**, method correction 2026-10-01.
- **"Jack" discipline:** `README.md`, `docs/`, `scripts/site_templates/`, `METHODOLOGY.md`,
  `COUNCIL.md`, `HANDOFF.md`, `moc/`, `views/isds-workflow-3d/workflow.json` all **0 occurrences**.
  The two known live defects are unchanged and both outside this seat's paths:
  `HUMAN_REVIEW.md:115` and `prompts/council_roundtable.txt:73`. (`HUMAN_REVIEW.md:173` is Emory's
  own reviewer signature and is correct.)
- **Guards at `d511280`**, exit codes captured directly: `check_models` **0**; `check_currency`
  **1** — 9 claims, **1 STALE**, `agents/Workflow Threads.md` against `b1ab1e2`, touched by the
  scholar intake `d511280` and cleared by this session's close-out re-anchor; `check_lock`,
  `check_headline_lane`, `check_claims`, `check_seen_integrity`, `check_telemetry_privacy`,
  `check_site_sync` all **0**; `node tools/isds-workflow-3d/validate.mjs` **0** (30 cards, 10 chips,
  44 edges, SVG fresh, zero "Jack"); `build_graph.py --dry-run` **0**.
- **NEW — D24: `scripts/check_site_sync.py` is a check that writes.** It establishes its verdict by
  rebuilding the site into the working tree (`scripts/check_site_sync.py:24-25`) and never restores
  it, leaving **24 modified tracked files** under `docs/` that differ only in the `footer-build`
  stamp. Its verdict is correct and worth having — exit **0**, so `docs/` *is* in sync with its
  source — but after running the guard set, `git add -A` staged those 24 generated files alongside
  this session's five record files, which would have voided a record-paths-only self-merge. Caught by
  the pre-merge path-scope check, not by the guard. Owner **systems-designer**; `scripts/` is outside
  this seat's merge scope. [[Workflow Threads]] **D24**.
- **D5 unchanged at day forty-nine:** eight of nine definitions in `.claude/agents/` still do not
  name the seat's own vault note, so rules recorded there sit outside that seat's read path.
  [[integrity-officer]] remains the sole exception. Editing `.claude/agents/` is a contract change
  and therefore Emory's.

## 2026-09-28 (archivist session — twentieth deployment)

*Audited against `50482a4` (`main`), on a complete **1,645**-commit history — the container's clone
arrived shallow at **113**, the **twelfth consecutive** session, so every sha below was resolved
only after `git fetch --unshallow`. Window `b577683..50482a4` = **47** commits, three days. Paths:
`.claude/agents/`, `prompts/`, `src/models.py`, `agents/`, `analytics/`, `README.md`, `docs/`,
`scripts/site_templates/`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`,
`views/isds-workflow-3d/workflow.json`, `scripts/`, `tests/`, `.github/`, `src/`.*

- **Contract paths unmoved for the fourth consecutive session.** `git log b577683..50482a4 --
  .claude/agents/ prompts/ src/models.py` returns **zero** commits; **zero** on `scripts/`,
  `tests/`, `.github/`, `src/`; **zero** on `README.md`, `docs/`, `scripts/site_templates/`,
  `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `views/isds-workflow-3d/workflow.json`. The
  entire 47-commit window is records: **19** files under `analytics/`, **6** under `agents/`,
  `STATE_OF_THE_ANSWER.md` and `state/research_log.json`.
- **Models verified, not assumed.** All nine definitions in `.claude/agents/` declare
  `model: opus`; `scripts/check_models.py` exits **0** over 12 cards. `src/models.py` unchanged:
  `CHAIRMAN_MODEL` and `HEAVY_MODEL` `claude-opus-5`, `UTILITY_MODEL` and `FALLBACK_MODEL`
  `claude-opus-4-8`, `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001`.
- **NEW — D23: PR #150 is unmergeable and its payload is superseded; it must be closed, not
  merged.** A real merge of `f73ac06` into `origin/main`, performed in a scratch worktree,
  **conflicts on all five of its files**, every conflict the one currency-anchor line
  (`8974a55` against `main`'s `91153e4`, which is twenty days newer —
  `git merge-base --is-ancestor 8974a55 91153e4` → true). Resolved correctly the merge is empty;
  resolved by the reflex "accept incoming" it re-breaks `check_currency.py` across all five
  tracked notes. **This seat had logged it as "anchor edits only" on 2026-09-16, 09-19, 09-22 and
  09-25 and at `Project Change Log.md:207`** — a neutral gloss that is the reason it has sat
  twenty days. Correction filed in [[Workflow Threads]] **D23**.
- **D20 re-measured; the growth law survives a second window, and its fix now has a timing
  constraint.** `pipeline-guards` runs **255** (`913d37a`) and **256** (`91153e4`) both conclude
  **failure**, job `suite`, `2 failed, 821 passed, 5 xfailed`. Live archive `runs` **18** /
  `screened` **520** / `per_source` digests **13** against 16 / 492 / 11 pinned at
  `tests/test_site_claims.py:155-156` and `:305-308` — identical to 2026-09-25 and 2026-09-22,
  and the window again held no Monday. **New this session:** `.github/workflows/weekly.yml` has
  cron `0 13 * * 1` but has committed at **18:23–23:32 UTC** on its last four runs (`4cfc45a`,
  `238f0f4`, `1d559a7`, `1eb4235`), so a re-measure of the constants made on a Monday before
  ~18:30 UTC is stale within hours. Day fourteen; owner unchanged (systems-designer /
  site-experience).
- **Orphan check: 47 of 194 remote branches are not ancestors of `origin/main`, and all but
  three are the D16 anchor-line artefact.** Tested at content level rather than by sha: for each
  unlanded branch, the lines it added were checked against `main`'s copy of the same file. **41
  differ only on the machine-owned currency-anchor line**, superseded by a later `reanchor.yml`
  run. The substantive remainder is the three open pull requests — **#110** (`de73f9f`, day 31),
  **#150** (`f73ac06`, day 20, now D23), **#184** (`529c744`, day 15, D19) — plus three
  2026-07-30/31/08-01 `claude/sweet-mccarthy-*` branches carrying unlanded `daily-research`
  records, already on this seat's list as thread F1's neighbours. **No new work is stranded.**
- **Guards at `50482a4`:** `check_models` **0**; **`check_currency` exits 1** — 9 claims,
  **1 STALE**: `agents/Workflow Threads.md` against `91153e4`, touched by today's scholar intake
  `50482a4`. Cleared by this session's close-out re-anchor, not by any edit. `check_lock`,
  `check_headline_lane`, `check_claims`, `check_seen_integrity`, `check_telemetry_privacy` all
  **0**; `node tools/isds-workflow-3d/validate.mjs` **0** (30 cards / 10 chips / 44 edges, SVG
  fresh against `inputs-sha256`, zero "Jack" tokens); `build_graph.py --dry-run` **0**.
- **"Jack" discipline:** professor-facing surfaces (`README.md`, `docs/`, `scripts/site_templates/`,
  `METHODOLOGY.md`, `COUNCIL.md`, `HANDOFF.md`) **clean, 0 occurrences**. The two known live
  defects are unchanged and both outside this seat's paths: `HUMAN_REVIEW.md:115` and
  `prompts/council_roundtable.txt:73`. (`HUMAN_REVIEW.md:173` is the operator's own signature as
  reviewer and is correct.)

## 2026-09-25 (archivist session — nineteenth deployment)

*Audited against `b577683` (`main`), on a complete **1,598**-commit history — the container's clone
arrived shallow at **127**, the **eleventh consecutive** session, so every sha below was resolved
only after `git fetch --unshallow`. Window `1cf6108..b577683` = **67** commits, three days. Paths:
`.claude/agents/`, `prompts/`, `src/models.py`, `agents/`, `analytics/`, `README.md`, `docs/`,
`scripts/site_templates/`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`,
`views/isds-workflow-3d/workflow.json`, `scripts/`, `tests/`, `.github/`, `src/`.*

- **Nothing outside the records moved — the second such window, not the first.** `git log
  1cf6108..b577683` returns **zero** commits on
  `.claude/agents/`, `prompts/`, `src/models.py`; **zero** on `scripts/`, `tests/`, `.github/`,
  `src/`; and **zero** on `README.md`, `docs/`, `scripts/site_templates/`, `METHODOLOGY.md`,
  `HANDOFF.md`, `COUNCIL.md` and `views/isds-workflow-3d/workflow.json`. The whole window is
  `analytics/` (20 paths), `agents/` (6), `state/` (1) and `STATE_OF_THE_ANSWER.md`. **No seat's
  contract was edited by anyone for the third consecutive session.**
- **Seven adopted method rules filed into [[Agent Registry]]** — two from 2026-09-23 (`e05811d`,
  `dbaa2c8`), three from 2026-09-24 (all `5fa964d`), two from 2026-09-25 (both `1ff7078`). **D15 at
  occurrences fourteen through twenty.** Three sittings' worth; none had reached the vault.
- **The 2026-09-22 filing was observed arriving and being used** — the integrity officer opened the
  taxonomy table on 2026-09-23 and reported it at *"41 numbered rows, extensions 17a/32a/34a/40a,
  five unnumbered pending patterns, next free number 42 — I read the table, I did not recite it"*
  (`analytics/daily-research/2026-09-23.md:799`). **First time in this vault's record that a filing
  of this seat's is demonstrably in a seat's hands on the next sitting.**
- **NEW — D22, and it is the session's finding.** The rule at `agents/Agent Registry.md:505`,
  binding on the chairman since 2026-09-07 (`34b3970`), requires `git rev-parse
  --is-shallow-repository` before citing a `check_currency.py` *"is not a commit"* as a note defect.
  The chairman ran it correctly on **2026-09-23** — *"All three are false, and the cause is this
  session class"*, 117 commits against 1,541 (`analytics/daily-research/2026-09-23.md:1689-1694`,
  `64dead2`) — and on **2026-09-25** escalated `ae42639` to Emory as *"not a commit in this
  repository at all"* and *"unfixable by any re-anchor"* (`:1036`, `68f1987`; `:1152`, `6ef0688`),
  with `shallow` at **0 occurrences** in a 1,232-line record. Measured here: `ae42639` is a commit,
  **2026-08-06**, an ancestor of `HEAD`. **At the head the escalation names (`73283fd`) the guard
  reports 3 failures, all `STALE`, zero hard `FAIL`s — not 5 — and `ae42639` contributes none.**
  And `reanchor` run **146** at `0098a80` shows the remedy the escalation asks for already ran and
  passed on that very merge: job `reanchor` success (committing `b577683`), job `currency`
  **success**. Filed in [[Workflow Threads]] as **D22** and in [[council-chairman]] twice — once as
  a binding line in Discipline highlights, once as a dated change-log entry.
- **One caveat against the length report adopted 2026-09-25** (`1ff7078`, `:722`): its first entry
  reports `analytics/daily-research/2026-09-25.md` at **118,390** bytes; the file on `main` is
  **123,802**, the session having appended its post-merge addendum after writing the line. **A
  4.4% understatement on the rule's first application.** Owner: council-chairman; not escalated.
- **Guards at `b577683`:** `check_models.py` exit **0** over 12 cards; `check_currency.py` exit
  **0** over 9 claims; `validate.mjs` exit **0** — 30 cards, 10 chips, 44 edges, SVG fresh against
  its inputs-sha256, zero "Jack"; `build_graph.py --dry-run` **198 notes, 409 edges, 0 orphans**,
  88 managed blocks would update, 17 WARNs (all the standing four-link cap, none drift).
- **Carried, re-measured by execution rather than restated:** **D20** — `main` red at day **11**,
  `pipeline-guards` run **246** head `0098a80`, job `suite` failed / job `guards` passed all 14
  steps; the five drifted constants are **identical to 2026-09-22** (16→18, 492→520, 11→13,
  191→219, 230→258), which is what a window containing no Monday digest should produce and
  **confirms last session's stated growth law rather than merely repeating it**; ungated merges
  since the red base now **29** (#192–#219), up from 20. **D18** — 1 of 3 days red, and the red
  resolves again to [[Workflow Threads]]'s `analytics` declaration meeting a `[skip ci]` bot writer
  (`6f8614a chore: scholar intake 2026-09-24`), **fifth consecutive session**. **D7** — unchanged:
  `METHODOLOGY.md:33` says **eight** fixed Bing queries against `len(bing_news.QUERIES)` = **12**,
  and nine channels against `len(all_sources())` = **10**; GDELT named in `README.md` 1,
  `docs/` **10 files**, `scripts/site_templates/` 1, `METHODOLOGY.md` **0**. **D16** — **six** new
  stranded branches, all six pure anchor edits (5 files, 5 insertions, 5 deletions each), no
  substantive work stranded; 44 of 190 remote refs are not ancestors of `origin/main`, up from 38.
  **D6** — ninth first-person observation, day **41**: this session's `configured_model`,
  `session_context.model` and `external_metadata.last_served_model` are all **`claude-opus-5`**
  while `.claude/agents/obsidian-archivist.md:3` and `:24` say Opus 4.8. Rows left unchanged.

## 2026-09-22 (archivist session — eighteenth deployment)

*Audited against `1cf6108` (`main`), on a complete **1,531**-commit history — the container's clone
arrived shallow at **123**, the **tenth consecutive** session, so every sha below was resolved only
after `git fetch --unshallow`. Window `f1a7850..1cf6108` = **70** commits, three days. Paths:
`agents/`, `.claude/agents/`, `prompts/`, `src/models.py`, `analytics/`, `METHODOLOGY.md`,
`README.md`, `docs/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, and every
remote branch.*

**No seat's contract moved, for the second consecutive session.** `git log f1a7850..1cf6108 --
.claude/agents/ prompts/ src/models.py` returns **zero** commits; so does the same query over
`scripts/ tests/ .github/ src/`. The deliverable surface moved once, at `1eb4235` (*chore: weekly
digest + state update `[skip ci]`*), which is a generated write and carries no prose change.

**What this change set does, and all of it is the taxonomy.**

- **Taxonomy entry 41, *invented limb*, filed** in [[integrity-officer]]. Adopted by the chairman
  2026-09-20 with the analyst's amendment in full — the countermeasure is keyed to *"the LIMB,
  PREMISE, GROUND, PRONG OR BRANCH it contests"*, because the generating instance used the word
  *premise* and an entry keyed to *limb* would have been evaded by its own instance. Proposed
  `analytics/daily-research/2026-09-20.md:991`; adopted `:1315`; binding form `:1508`; all
  `1d6e3e7`.
- **Extension 40a, *unit-swapped screen record*, filed** beside its parent. Adopted as an
  extension rather than a new number — the **third** time the entry-27 collision history has
  governed that choice, after 32a and 34a. Proposed `:995`; analyst's harm-clause amendment
  `:1240`; adopted `:1323`; all `1d6e3e7`.
- **The taxonomy heading moved 40 → 41**; the live next free number is **42**. Nothing was
  renumbered.
- **The pending block grew from three unnumbered patterns to five** — *one-pass artefact read*
  (2026-09-20, `:1334`, `1d6e3e7`) and *screen-record self-falsification* (2026-09-22, `:946`,
  `a814d18`), the latter adopted unnumbered together with the analyst's narrower mechanical
  variant (`:1218`, `a9bc44f`; both adopted at §6.4, `67ef197`).
- **Six rows added to the adopted-method-rules table** in [[Agent Registry]] — the two numbered
  adoptions, the two unnumbered patterns, the three procedures adopted 2026-09-21
  (`2026-09-21.md:1353-1359`, `da5cb53`), and *Amendment 2 carries no qualifier* (`:1360-1363`).

**D15 stands at occurrences twelve and thirteen, and this window is the first in which the bound
seats counted the latency themselves rather than waiting for this note to count it.** The officer
wrote the twelfth on 2026-09-21 (`2026-09-21.md:753`, `224cbfb`) and measured the thirteenth on
2026-09-22 (`2026-09-22.md:942`, `a814d18`); the chairman escalated it to Emory as item 8 of his
own close-out (`67ef197`). A seat cited extension 40a twice in a memo out of a file that did not
carry it. Recorded in [[Workflow Threads]] **D15** and in [[integrity-officer]]'s change log.

**Carried and re-measured, not restated.** **D20** — `main` red at day eight; `pipeline-guards`
run **232** on `3eb1499` fails; the live archive returns 18 / 520 / 13 / 219 / 258 against pinned
16 / 492 / 11 / 191 / 230, every delta exactly the 2026-09-14 and 2026-09-21 digests; **20**
squash-merged pull requests (#192–#211) have now gone in ungated, up from twelve.
**D18** — 1 of 3 days red, the red being 2026-09-21 whose tip was the weekly digest `[skip ci]`
writer. **D16** — five new non-ancestor branches, all of them anchor-edit residue, nothing
substantive stranded; 38 of 182 remote refs are non-ancestors. **D7** — `METHODOLOGY.md:33` still
says eight Bing queries against **12** and nine sources against **10**, and is still the only
professor-facing surface that does not name GDELT, now against **10** files in `docs/`. **D6** —
eighth first-person runtime observation: requested `claude-opus-4-8`, served `claude-opus-5`; the
description split is **4 / 5 / 0**, re-enumerated from the files.

**Guards at `1cf6108`:** `check_currency.py` exit **0** over 9 claims; `check_models.py` exit **0**
over 12 cards; `node tools/isds-workflow-3d/validate.mjs` exit **0** — 30 cards, 10 chips, 44
edges, SVG fresh against its inputs-sha256, zero *"Jack"* tokens. `build_graph.py --dry-run`
before this record: **194** notes, **402** edges, **0** orphans, 84 managed blocks would update,
17 WARNs, all of them index or session notes over the four-link cap. Professor-facing surfaces
carry **zero** occurrences of *"Jack"*; the two known live defects are unchanged and both outside
this seat's paths (`HUMAN_REVIEW.md:115`, `prompts/council_roundtable.txt:73`).

**Post-merge addendum, same session.** **D11 did not fire** — PR #212 merged cleanly at
`ee0565e` with every path inside `agents/` or `analytics/` and `STATE_OF_THE_ANSWER.md` untouched.
**But the merge armed a latent defect in `scripts/check_currency.py` and `main` came back with a
hard FAIL.** `_pr_for` (`:139-148`) matches only GitHub's default merge subject
(`Merge pull request #(\d+)`), while this repository's recent merges carry customised subjects of
the form `<PR title> (#N)` — so the PR-citation check has been **silently inert** across this
window, and the first default-subject merge to land becomes the answer for every sha behind it.
Measured at `ee0565e`: `_pr_for` returns **212** for `7703720`, `018c1f1` and `1d6e3e7`, while
`aa48406` → 59 and `51bb7a2` → 48 still resolve correctly. The one citation in a tracked note that
the parser could reach was **reworded, not deleted** — both facts kept, only the parsed token
dropped — which clears `main` and **is not the fix**. Filed as [[Workflow Threads]] **D21**, owner
systems-designer. **The half that was this seat's:** the merge was made through the GitHub API with
no commit title, so it took the default subject where #204 and #205 had taken customised ones; the
standing instruction to the next session is to pass `vault: archivist session <date> (#N)`
explicitly.

## 2026-09-19 (archivist session — seventeenth deployment)

*Audited against `f1a7850` (`main`), on a complete **1,461**-commit history — the container's clone
arrived shallow at **136**, the **ninth consecutive** session, so every sha below was resolved only
after `git fetch --unshallow`. Window `98dcff9..f1a7850` = **83** commits. Paths: `agents/`,
`.claude/agents/`, `prompts/`, `src/models.py`, `analytics/`, `METHODOLOGY.md`, `README.md`,
`docs/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, and every remote branch
tip.*

- **Taxonomy 39 and 40 filed and extension 34a filed with its parent; the canonical table's heading
  moved 38 → 40** — [[integrity-officer]], with six rows added to [[Agent Registry]]'s
  adopted-method-rules table. **39, dedup-screen referent inversion**, adopted 2026-09-17
  (`710842c`, `analytics/daily-research/2026-09-17.md:1275`; proposed `226d697`, `:887`).
  **40, stale-population screen record**, adopted 2026-09-18 (`018c1f1`, `2026-09-18.md:1195`;
  proposed by name `af479da`, `:906`). **34a, licence-in-the-pre-registration**, adopted as an
  extension the same day (`018c1f1`, `:1203`; proposed by name `af479da`, `:904`). **Nothing was
  renumbered** — 39 and 40 to the tail, 34a beside 34, both under the rule of 2026-09-13. The
  live next free number is **41**.
- **Three patterns proposed by name on 2026-09-19 filed unnumbered in a pending block**
  (`b267efd`, `analytics/daily-research/2026-09-19.md:877-882`): *zero-screen counted as a
  carrier*, *selective self-quotation deflation*, *own screen unread as evidence for a second
  proposition*. The first was **adopted as binding practice without a number** in the chairman's
  close-out (`:1323-1326`) and has a registry row of its own. They are filed outside the table
  because this seat does not issue numbers the council did not issue.
- **A correction entered against the integrity officer's self-report, in the officer's own note.**
  `2026-09-19.md:875` (`b267efd`) records *"my own definition still enumerates five patterns
  against a vault of forty."* Measured against the file: `.claude/agents/integrity-officer.md:11-21`
  enumerates the **four contract categories** from `prompts/council_security.txt`, which are not
  taxonomy entries; `:48-56` expressly forbids working from an enumeration in that file and names
  the council-R8 incident in which the definition once did name five against a vault of ten.
  **That historical sentence is what a grep returns.** The read path is correct as written. Recorded
  in [[integrity-officer]] because the next seat to act on that report would have edited a correct
  contract.
- **No contract change and no roster change** — `git log 98dcff9..f1a7850 -- .claude/agents/
  prompts/ src/models.py` returns **zero** commits; `scripts/check_models.py` exits **0** over 12
  cards; `node tools/isds-workflow-3d/validate.mjs` exits **0** (30 cards / 10 chips / 44 edges,
  SVG fresh against its inputs-sha256, zero "Jack" tokens).
- **No deliverable-surface change** — `git log 98dcff9..f1a7850 -- README.md docs/
  scripts/site_templates/ METHODOLOGY.md HANDOFF.md COUNCIL.md
  views/isds-workflow-3d/workflow.json` returns **zero** commits. **D7 is therefore carried
  unchanged and re-measured rather than restated**: `METHODOLOGY.md:33` says **eight** Bing queries
  against `len(bing_news.QUERIES)` = **12**, and enumerates **nine** channels against
  `len(all_sources())` = **10**. GDELT is named in `README.md` ×1, `docs/` ×9 files,
  `scripts/site_templates/` ×1, `METHODOLOGY.md` ×**0**.
- **Orphan sweep: 175 remote refs, 33 not ancestors of `origin/main`, and for the first time in
  this log's recent record, zero of them are new this window.** Every council sitting on 09-17,
  09-18 and 09-19 landed and had its branch deleted. The carried set is unchanged: PR **#184**
  (`529c744`, 6 days), PR **#150** (`f73ac06`, 11 days), PR **#110** (`de73f9f`, 22 days),
  `chore/operator-marks-2026-07-27` (`6f9e1da`, **F1**, 54 days), and
  `council/analyst-gaps-and-methodology` (`74958fd`, 8 days, 9 files / 26 insertions).
- **`main`'s test suite is still red, five days on, and the failure is byte-for-byte the one filed
  on 2026-09-16** — `pipeline-guards` runs **215, 216 and 217** all conclude failure; the `guards`
  job passes and the `suite` job fails on `tests/test_site_claims.py` with `runs` 16→17,
  `screened` 492→499 and `per_source` 11→12. **D20**, unmoved.

## 2026-09-16 (archivist session)

*Audited against `98dcff9` (`main`), on a complete **1,378**-commit history — the container's clone
arrived shallow at **144**, the **eighth consecutive** session, so every sha below was resolved only
after `git fetch --unshallow`. Window `349ca12..98dcff9` = **152** commits. Paths: `agents/`,
`.claude/agents/`, `prompts/`, `src/models.py`, `analytics/`, `METHODOLOGY.md`, `README.md`,
`docs/`, `scripts/site_templates/`, `views/isds-workflow-3d/`.*

- **Taxonomy 37 and 38 filed; the canonical table's heading moved 36 → 38** —
  [[integrity-officer]], and three rows added to [[Agent Registry]]'s adopted-method-rules table.
  **37, cross-boundary window attribution**, adopted 2026-09-14 (`0390fe3`,
  `analytics/daily-research/2026-09-14.md:769`; proposed `48d43ca`, `:623`). **38, exact-match
  screen generalised to a pattern claim**, number issued 2026-09-16 (`c231022`, `2026-09-16.md:1021`;
  proposed by name `007909d`, `:669`). Also filed: the chairman's **Ruling 1 of 2026-09-15**
  (`b509f1d`, `2026-09-15.md:1202-1211`) — *a candidate literal is screened against the assembled
  on-state run of every committed window for that page, never against the list of spent finds and
  never against a single window.* **Nothing was renumbered**; both new numbers are at the tail under
  the numbering rule adopted 2026-09-13.
- **No contract change and no roster change.** `git log 349ca12..98dcff9 -- .claude/agents/
  prompts/ src/models.py` returns **zero** commits. `scripts/check_models.py` exits **0** over 12
  cards; `node tools/isds-workflow-3d/validate.mjs` exits **0** — 30 cards, 10 chips, 44 edges, SVG
  fresh against its inputs-sha256, zero "Jack" tokens.
- **A broken wiki-link this seat wrote on 2026-09-13 is repaired.** `d90fcc3` left the wiki-link to
  the threads note wrapped across a line break at this note's `:119` — opening brackets at the end
  of one line, target on the next — which `scripts/build_graph.py` counts as a link to a nonexistent
  note. (The broken form is not reproduced here: writing it out would recreate it.) Same class as
  the one recorded on 2026-09-04, and the 2026-09-13 record asserted it *"has not recurred"* on the
  same day this seat recreated it. Repaired here; the vault is back to **four** broken targets, all
  under `think-tank/`, all long-standing and all outside this seat's paths.
- **D17 and C11 (taxonomy) confirmed closed on `main`, not merely recorded as closed.** The
  2026-09-10 special session is on `main` at `188cabe` (PR #170, merged `3099610`); its vault
  close-out at `c894a4b`; the numbering ruled and executed at `d90fcc3`; the five unowned R2.1
  citations re-pointed at `f8164b4`, and `analytics/locked_set/VALIDATION_RECORD.md` now exists as a
  committed file. `council/archivist-close-out` no longer appears among the branches that are not
  ancestors of `main`.
- **D18's narrow half is fixed** — `aa459dc`, *"exempt the vault-session sent markers, like the
  daily ones"*, adds `analytics/vault-sessions/.sent/` to `_MARKER_PREFIXES`
  (`scripts/check_currency.py:107`). Landed by the systems designer the same day it was escalated.

## 2026-09-13 (the chairman's rulings session, and the archivist executing item (a))

*Recorded on branch `vault/taxonomy-concordance`, cut from `origin/main` at `66df2d2`. **The
rulings record of 2026-09-13 is not itself a file under version control in this repository at the
time of this entry**, said in those words rather than left to be inferred; its operative holding on
the numbering is transcribed verbatim in [[integrity-officer]] under the taxonomy table, and this
vault is its citable carrier until the chair lands the sitting record. The enabling merges are on
`main` and are cited by hash below.*

- **The session, and the authority it sat under.** Four rulings and two dispositions, made under
  the operator's **express delegation of 2026-09-13** — the written authority that **S1**, the
  special session's Escalation 1, had asked for since 2026-09-10. The chair's own test for what may
  be escalated is adopted with it: **before an item is escalated, state what the operator knows
  that the council does not; if the answer is "nothing", it is a ruling and the chair makes it.**
  Applied, that test reserved exactly **one** item — the locked set's labels.
- **Ruling 1 — the lost record is re-derived, not reconstructed, and not under its old name.** The
  new record is **`analytics/locked_set/VALIDATION_RECORD.md`**, cited as *the validation record
  (2026-09-13)*, being committed by another seat on branch `council/validation-record` and **not on
  `main` at the time of this entry**. What the repository still carries is carried rather than
  re-derived — the nine categories and 6-each / 20-positives structure (`SCHEMA.md:75-83`), the
  P/S/C tier rules (`:45-54`), the `labels.json` field set and blind commit order (`:14-20`,
  `:56-71`), the disjointness constraints (`:87-89`), the 20×10 stability design **and all four
  blocking thresholds verbatim** (`:106-107`), S4 in substance (`:108-109`), and
  `TRIAGE_COST_PER_CALL_USD = 0.0014` in `src/config.py`. **The 54 named matters and the V1–V6 /
  S1–S3 criteria are declared LOST**; the acceptance bar is rebuilt under new prefixes
  **`ACC-n` / `HALT-n`** that cannot be confused with the originals, because reconstructing six
  criteria from a remembered number set would fabricate the bar itself. **Disposition (b): the name
  is superseded, not reused** — 56 citations to a document that never existed must not be silently
  satisfied by a different document wearing its name. Seats: [[research-analyst]] drafts,
  [[integrity-officer]] certifies, [[council-chairman]] adopts; [[systems-researcher]] drafts the
  schedule; [[systems-designer]] re-points the citations in `src/`, `tests/` and `scripts/` in one
  PR, re-measured at the executing commit (**85 occurrences across 20 files** at `origin/main`
  today, against the remembered 56-across-17 from `61152d5`). [[Workflow Threads]] **S10**, **S11**.
- **Ruling 2 — the tier-P excerpt rule is anchored at ¶ 1 and is tool-free.** 600 characters from
  the first character of paragraph 1 of the document's **own printed numbering**, selected by
  position and never by content; **the `_extract_body` reference and the "after the caption block"
  step are struck** — that function has no caption step and never had one, and on a PDF it returns
  the file header silently (measured: 4,817,785 characters for *Philip Morris v Australia*,
  1,224,008 for *Eli Lilly*, the two failing differently). **A document with no printed paragraph
  numbering is recorded at tier S** and no substitute anchor is chosen. Seats:
  [[research-analyst]] drafts the surgical diff, [[integrity-officer]] verifies,
  [[council-chairman]] adopts. [[Workflow Threads]] **S12**.
- **Ruling 3 — locked-set steps 1 and 2 are built now; the coding is the one carve-out.**
  `items.json`'s schema contains no label fields, so the council had been sitting behind a gate that
  does not apply to it. **Batch 1 = the six category-8 tier-S items**, and **the batch becomes the
  unit of locking** (`check_lock.py` already takes `--dir`; the CI wiring iterates directories and a
  test makes an unlocked batch directory fail closed). What reaches Emory is one file,
  `CODING_PACKET_B1.md`, six rows, two empty fields each, alongside a **verbatim, unreordered,
  unabridged** `BAND_CLAUSES.md` under [[integrity-officer]]'s binding certification. **Binding on
  every seat: six items measure grammar fidelity and surfacing, not precision and not recall; no
  seat may report batch 1 as validation, and the B+ 88 and C+ 77 grades do not move on six items.**
  [[Workflow Threads]] **S13**.
- **Ruling 4 — both cost switches on, bounded, and the tail audit built.** `TRIAGE_ENABLED` **on**
  at a hard cap of **100 calls per run** with `triage_calls` and `triage_cost_usd` in `meta.json`
  (~$0.14 worst case per run; the 16 archived runs are pre-triage and every comparison across that
  boundary says so). `V2_SHADOW_CALLS` **on at `sample:3`** — ruled not on the calibration ground,
  which still holds and was expressly not overruled, but because all **328** V2 telemetry records
  are `lexical_only` and the ring contract's model call has **never fired once**; **no V2 shadow
  figure may be published, cited or compared anywhere until the locked set produces a calibration.**
  The **stratified tail audit is built** on top of row C (SD-2), `TAIL_AUDIT_N = 6`, paired
  within-item enriched-vs-unenriched re-classification needing **no human label**, with
  `scripts/check_telemetry_privacy.py` extended over `analytics/tail_audit.jsonl` in the same PR and
  **`scripts/telemetry_query.py` as the only reporting surface.** Seat: [[systems-designer]].
  [[Workflow Threads]] **S14**.
- **Item (a) — the numbering, ruled and executed here.** **`main`'s table is canonical; first
  adoption keeps the number; every later colliding adoption moves to the tail, never into a gap.**
  **27 = *scope-mixed screen*** (2026-08-06, `aa48406`) — unchanged. ***Manufactured residual***
  (2026-08-07, `7adfd68`) → **35**. ***Untested counterfactual*** (2026-09-10,
  `analytics/daily-research/2026-09-10-special-session.md:552`) → **36**. **PR #170's filing at 30
  and its reservations at 31 and 32 are VOID** — 30, 31, 32, 32a, 33 and 34 are occupied on `main`
  and do not move. Executed by [[obsidian-archivist]] in **one change set touching every citation**,
  carrying a **dated concordance** (number-as-adopted → number-as-filed) in [[integrity-officer]] so
  that every pre-ruling "27", every "27 ⚠", the branch-era "30" and the "reserved at 31 and 32"
  language all resolve. **Nothing already correctly numbered was renumbered. Cite-by-name is
  permanently binding for these three.** Next free number: **37**.
- **D17 closed, remedied, with its owner reassigned.** **PR #170 merged at `3099610`
  (2026-09-13 17:52:52 -0400)**; `analytics/daily-research/2026-09-10-special-session.md`, the full
  **1,267-line** operator-mandated sitting, is on `main` at **`188cabe`**, and the branch's vault
  close-out at **`c894a4b`**. The ruling reassigned D17 from Emory to this seat — *"a sitting `main`
  cannot see is a hole in the project's memory, and closing it is not the operator's errand."* The
  structural cause it named is **not** closed with it: **D15** and **D18** carry it.
- **C11 closed, thirty-seven days after it opened on 2026-08-07.** The thread asked which pattern
  keeps 27 and which becomes 28. The first half is answered — the first adoption keeps it — and the
  second half had expired before the answer arrived: 28 through 34 were issued to seven other
  patterns while the thread stayed open, which is exactly why the rule is *move to the tail, never
  into a gap*. **Closed, not narrowed.** One thing outlives it as a standing convention rather than
  a thread: cite those three patterns by name, never by number, permanently.
- **Supplementary ruling of the same day — the item pool, and what capture does to an item.** The
  batch-1 seat refused to draw batch 1's six items from the **archived digests**; the chair
  **sustained the refusal and generalised it into precedent**: **no item may be drawn from a pool
  that carries the instrument's own verdict on that item.** Every archive entry has already been
  screened, scored and surfaced-or-not by the instrument the set exists to measure, so drawing from
  it does not risk contamination — it guarantees the measurement is taken on items already ruled
  on. **Binding on batches 2 through 9**, not a one-off for batch 1. **The live draw is accepted,
  under a capture-witness requirement**, each capture being its own record of what was in hand at
  the moment the item entered the set. **And an item drawn from an active source is excluded from
  production screening at the moment of capture** — via a **reservation list the pipeline
  consults**, with the **exclusion logged per run**, so it is visible in the run's own record
  rather than inferred from an absence. Without it, the production path would screen the very item
  the set measures it against and the archive defect would return one cycle later by another route.
  Seats: [[systems-designer]] for the reservation list and the per-run logging,
  [[research-analyst]] for the witnessed draw, [[integrity-officer]] certifying.
  [[Workflow Threads]] **S13**; a binding row added to [[Agent Registry]]'s adopted-method-rules
  table.
- **Gap G-3 opened by the validation-record seat, and recorded here UNRULED.** Drafting under
  Ruling 1 surfaced a real defect in the set's own schema: `analytics/locked_set/SCHEMA.md`
  enumerates **seven host families** for tier P — ICSID, PCA, italaw, Curia, BAILII, UN RIAA,
  WTO — and **US federal and state court opinions are in none of them**, while **category 5 is
  defined by exactly such documents**. The two cannot both be satisfied, so **nine rows of the
  re-derived candidate list carry `UNASSIGNED`** rather than a guessed tier. **This seat does not
  rule on it**: the disposition is a choice between real alternatives with different costs, and a
  tier guessed to clear the field would be taxonomy entry 34's shape — a premise frozen into a
  committed artefact ahead of vetting. It neither blocks nor is blocked by Ruling 2 (which governs
  *what the excerpt is*, not *whether these are tier P*) and does not touch batch 1, which is
  category 8, tier S. **Owner: [[council-chairman]]**, on one ruling. [[Workflow Threads]] **S15**.
- **No agent contract changed and no roster change.** Nothing under `.claude/agents/`, `prompts/`
  or `src/models.py` is touched by this change set, which is confined to `agents/` and `moc/`.

## 2026-09-13 (archivist session — fifteenth deployment)

*Audited against `349ca12` (`main`, complete history after `git fetch --unshallow` — **1,226**
commits; the container's clone arrived shallow at **133**, the **seventh** consecutive
recurrence). True window `4bbe5cb..349ca12` = **178 commits**, the largest window this log has
carried. Paths: `agents/`, `.claude/agents/`, `prompts/`, `src/models.py`, `src/sources/`,
`README.md`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `docs/`, `scripts/site_templates/`,
`views/isds-workflow-3d/workflow.json`, `scripts/`, `.github/workflows/`, `analytics/`. The
scheduled sitting of 2026-09-10 did not run, so this window covers six days rather than three.*

- **Six adopted fabrication-taxonomy entries filed, the first time any reached a note.**
  **30 · re-implementation drift** and **31 · assumed-remedy claim** (proposed `3f25b7f`,
  `analytics/daily-research/2026-09-11.md:702`, `:704`; adopted `28c0db8`, `:962`);
  **32 · single-window referent clause** and **33 · self-contradicting adjacent enumeration**
  (proposed `3828137`, `2026-09-12.md:1102`, `:1112`; adopted `639c16e`, `:1376`, `:1377`);
  **34 · premise-in-the-pre-registration** and **32a · boolean-as-count screen record** (proposed
  `e256de2`, `2026-09-13.md:811`, `:812`; adopted `203dbf6`, `:1005`). Filed in
  [[integrity-officer]] with the heading moved in the same change set; eight rows added to
  [[Agent Registry]]'s adopted-method-rules table, including the two general disciplines the
  council bound on every seat (`28c0db8` / `2026-09-11.md:1006-1016`; `639c16e` /
  `2026-09-12.md:1483`). [[Workflow Threads]] **D15** updated: five consecutive adoptions overdue.
- **D17 opened — PR #170 has been open since 2026-09-11 and `main` cannot see the 2026-09-10
  special session.** Tip `7f1d01c` on `council/archivist-close-out`: 1,736 insertions over 12
  files, including `analytics/daily-research/2026-09-10-special-session.md` at **1,267 lines**.
  Verified absent from `main`, and no file on `main` contains the string
  `2026-09-10-special-session`. It is the only unmerged PR of the #162–#173 batch. **Consequence,
  already realised: numbers 30, 31 and 32 each now name two different patterns**, because that
  branch files *untested counterfactual* as 30 and reserves 31/32 while the daily council,
  reading `main`'s accurate "29" heading, adopted six others. Recorded in [[integrity-officer]]
  as a side-by-side table; **not renumbered** — that is the chairman's ruling. **[The ruling came
  the same day. PR #170 merged at `3099610`; 27 stays *scope-mixed screen*, *manufactured residual*
  is filed at 35, *untested counterfactual* at 36, and the branch's filing at 30 with its
  reservations at 31 and 32 are void. See the rulings-session entry below and the concordance in
  [[integrity-officer]]. Archivist, 2026-09-13.]**
- **D16 largely remedied, and it is the one escalation that moved.** `8a9158a` (PR #152,
  2026-09-08) added `push: branches: [main]` to `.github/workflows/reanchor.yml`; `6fb76e6` and
  `731eb96` (PR #160, 2026-09-11) put the `currency` guard behind `needs: reanchor`. All **18**
  `reanchor` runs on `main` conclude success; bot re-anchor commits on `main` are now **27 of 47**
  against the **2 of 16** that opened the thread.
- **D18 opened — the residual, measured.** A `[skip ci]` bot commit landing on `main` after the
  day's last re-anchor skips both the mover and the guard. **8 of the last 10 UTC days ended with
  `main` failing its own currency guard**, each from a bot commit of that kind (`4277c6f`,
  `238f0f4`, `ec4ca67`, `72adf10`, `3150677`, `349ca12`). Includes one narrow, plainly-correct bug:
  `check_currency._is_maintenance` exempts `analytics/daily-research/.sent/` but not the
  structurally identical `analytics/vault-sessions/.sent/`. Owner: systems-designer.
- **Two long-standing escalations closed on re-measurement.** The site's nine-versus-ten
  self-contradiction is **fixed** — zero occurrences of "nine public sources" in `docs/` and
  `scripts/site_templates/`, `check_site_sync.py` exits 0 (`b6edc44`, `74bd60c`, `e78ebda`,
  `a7a6d14`); 22 days. **D7 is not** — `METHODOLOGY.md:33` still says "eight" queries against 12
  and still omits GDELT against 10 sources, though `5e70b00` and `36d1c37` corrected six other
  sentences in the same file in this window and `ca81357` fixed the matching README gap.
- **No agent contract changed.** All nine `.claude/agents/` definitions declare `model: opus`;
  `scripts/check_models.py` exits 0 over 12 cards; `node tools/isds-workflow-3d/validate.mjs`
  exits 0 at 30 cards / 10 chips / 44 edges, zero "Jack" tokens. **D5** unchanged at day 31 —
  eight of nine definitions never name their own vault note. **D6** unchanged at day 29 —
  this seat's runtime reports `claude-opus-5` for `configured_model`, `session_context.model` and
  `external_metadata.last_served_model`, against `.claude/agents/obsidian-archivist.md:3`/`:24`
  reading "Claude Opus 4.8"; rows left unchanged, as they record the operator's directive.

## 2026-09-07 (archivist session — fourteenth deployment)

*Audited against `4bbe5cb` (`main`, complete history after `git fetch --unshallow` — **1,048**
commits; the container's clone arrived shallow at **170**, the **sixth** consecutive recurrence).
True window `c2558d9..4bbe5cb` = **65 commits**. Paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `src/sources/`, `README.md`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`,
`docs/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `scripts/`,
`.github/workflows/`, `analytics/optimization-log.md`, `analytics/council-log.md`, and every
remote branch tip.*

- **TAXONOMY ENTRY 29 WAS ROUTED TO THIS SEAT ON 2026-09-05 AND HAD REACHED NO NOTE IN TWO DAYS —
  THE SECOND CONSECUTIVE OCCURRENCE OF THE FAILURE D13 CLOSED.** Entry **29, off-read-path
  carrier**, adopted 2026-09-05 with the officer's own amendment
  (`analytics/daily-research/2026-09-05.md:1321`, `:1421`, `d969ca4`), recorded and routed at
  `analytics/optimization-log.md:71` (`7fa1ef4`). A case-insensitive grep for `off-read-path`
  across `agents/` returned **zero** hits before this change set. Filed now to
  [[integrity-officer]] (canonical table, entry 29, with the four verified instances and the
  tool-free countermeasure) and [[Agent Registry]] (adopted-method-rules row).
- **The delay was already paid for, and the receipt was written by another seat.** On 2026-09-06
  the officer numbered its next proposal **30** off this table's stale "28 entries as of
  2026-09-04" heading, and the chairman declined to adopt by number for exactly that reason.
  Recorded unasked at `analytics/daily-research/2026-09-07.md:750` (`34b3970`): the council's
  citations of entry 29 are correct against its own ruling and *"uncheckably against the file the
  mandate names."* Heading moved to **29 as of 2026-09-07**, in the same change set as the row it
  numbers. New thread **D15**.
- **`reanchor.yml` HAS LANDED 2 OF 16 COMMITS AND LOSES A RACE WITH THE SQUASH-MERGE BY SECONDS.**
  Of every `chore(currency): re-anchor tracked notes to HEAD [skip ci]` commit
  `github-actions[bot]` has authored, **14 never reached `main`**; the two that did are both
  2026-08-29 (`08380af`, `e8b0f71`). Measured four consecutive cases by timestamp: the bot pushed
  **+11 s** after the merge on `council/2026-09-07` (`6a8a126` vs `767cccd`), **+8 s** on
  `council/2026-09-07-addendum` (`4bbe5cb` vs `bb694b5`), **+8 s** on `council/2026-09-06-addendum`
  (`101a479` vs `cd59bce`), **+16 s** on `vault/archivist-2026-09-04-ci` (`4983ffd` vs `4f8c376`).
  The workflow's own header predicted it (`.github/workflows/reanchor.yml:9-17`) and named the fix
  — make `currency` a required check on `main` — recording that it was *"Recommended in the PR that
  adds this."* It was never applied. New thread **D16**; owner Emory (one setting).
- **Consequence, and it closes a question three sessions have circled.** The council's close-out
  `reanchor.py` call commits only `STATE_OF_THE_ANSWER.md` (`2c3c44c`, `70a97da`, `7a298a1`),
  `agents/` being outside its merge scope. With the bot losing the race, the four `agents/`
  anchors have **no automatic mover at all** — every commit that has ever moved them on `main` is
  an archivist commit (`516f89c`, `ed68d4e`, `cdeff0f`, `aa7c572`), and this seat runs every three
  days. That is the full explanation of the chronically red `currency` guard, and it supersedes
  the "voluntary restraint" reading recorded under **D10** on 2026-09-04.
- **The council's N14 finding is independently confirmed from a complete clone.** On 2026-09-07
  the council reported `check_currency.py` returning *"FAIL … cites `373cce6`, which is not a
  commit"* for three commits, and diagnosed the shallow clone (`34b3970`, Part VII). On this
  session's unshallowed 1,048-commit history all three resolve: `373cce6` (2026-08-06, *fix: close
  every open thread from the 2026-08-05/06 council*), `9efafb0` (2026-08-06), `ae42639`
  (2026-08-06, *feat(guard): check_sources.py*). The guard here reports **0** such failures. The
  council's binding rule — a `FAIL … is not a commit` in a shallow clone is a statement about the
  clone — is recorded in [[Agent Registry]]'s adopted-method-rules table.
- **Agent contracts: no drift.** Across 65 commits, `git log c2558d9..HEAD -- .claude/agents/
  prompts/ src/models.py agents/` returns **8** commits, **all** of them the 2026-09-04 archivist
  session's own. `scripts/check_models.py` exits 0 over 12 flowchart cards; all nine definitions
  declare `model: opus`; `node tools/isds-workflow-3d/validate.mjs` exits 0 (30 cards, 10 chips,
  44 edges, SVG fresh, zero "Jack" tokens).
- **Deliverable surfaces did not move.** `git log c2558d9..HEAD` over `README.md`, `docs/`,
  `scripts/site_templates/`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `prompts/` and
  `views/isds-workflow-3d/workflow.json` returns **0 commits**. The two open drift items are
  unchanged and remain outside this seat: the nine/ten source contradiction inside
  `docs/how-it-works.html` (site-experience) and `METHODOLOGY.md`'s eight-vs-12 Bing queries with
  GDELT unmentioned (Emory).

## 2026-09-04 (archivist session — thirteenth deployment)

*Audited against `c2558d9` (`main`, complete history after `git fetch --unshallow` — **983**
commits; the container's clone arrived shallow at **173**, the fifth consecutive recurrence).
True window `7bc5fc0..c2558d9` = **61 commits**. Paths: `agents/`, `.claude/agents/`,
`prompts/`, `src/models.py`, `src/sources/`, `README.md`, `METHODOLOGY.md`, `HANDOFF.md`,
`COUNCIL.md`, `docs/`, `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`,
`scripts/`, `analytics/optimization-log.md`, `state/council_log.json`, and every remote branch
tip.*

- **A RULE THE COUNCIL ADOPTED AND ROUTED TO THIS SEAT BY NAME HAD REACHED NO NOTE, AND IT IS
  THE 2026-08-03 FAILURE IN A NEW COAT.** On 2026-09-04 the council adopted **fabrication
  taxonomy entry 28 — unscreened first-ness claim** (proposed by the integrity officer at
  `analytics/daily-research/2026-09-04.md:968`, `51a2bae`; adopted by the chairman at `:1148`,
  `687cfde`; landed at `e3d0255`), and its optimization log closed the entry with *"routed to the
  archivist for the vault table because `agents/` is outside this session's merge scope"*
  (`analytics/optimization-log.md:65`, `1fcc1ab`). A grep for `first-ness` across `agents/`
  returned **zero** hits before this change set. Written now to [[integrity-officer]] (canonical
  table, entry 28), [[Agent Registry]] (two adopted-rule rows) and [[research-analyst]] (a dated
  block on the existing holdout finding). [[Workflow Threads]] **D13**, closed.
- **Why it is the same failure.** The rule was adopted because **seven** live instances fired in
  one day's record — four the chairman's, **the fourth committed inside the correction of the
  third** and self-filed (`0904-C1`), three self-reported by the analyst, the worst against
  `STATE_OF_THE_ANSWER.md:17` on an author the previous analyst had recorded learning this exact
  rule on, the previous day. The chairman's accountability line reads *"four unscreened
  first-ness claims in one document, the fourth committed while correcting the third"*
  (`state/council_log.json:475`). **None is a fabrication** — the log is explicit that *"each is
  true about the world and false about the record."* A seat asserting something is new to the
  project when the project's record already holds it **is** the 2026-08-03 holdout assertion,
  thirty-two days later at a different altitude.
- **The integrity officer's table heading was moved in the same change set as the row it
  numbers, and that is the point of the fix rather than housekeeping.** The heading read "27
  entries as of 2026-08-07"; the note under the table states the mechanism itself — *"A stale
  count in this heading is not a cosmetic defect: it is the input to the next entry's number"* —
  and that is exactly how the entry-27 collision was made. On 2026-09-04 the officer opened the
  table as its mandate directs, recorded *"Vault table currently stands at 27 entries with a live
  collision at 27 … I read the table rather than reciting it"*, and took 28, which happened to be
  free. **The staleness cost nothing this time and would have cost the next extension.** Heading
  now reads 28 as of 2026-09-04.
- **This note's sibling [[Workflow Threads]] was found to have colliding thread IDs, and the
  archivist wrote both sides.** Two threads numbered **C11** and two numbered **C12**, coexisting
  since 2026-08-07/08-08. It has already produced a wrong citation in a record this seat wrote:
  the 2026-09-01 session's escalation table uses C11 for the `docs/how-it-works.html` count
  discrepancy (`analytics/vault-sessions/2026-09-01.md:210`), which no C11 thread covers.
  Recorded with a warning block at the head of that note; **not renumbered**, because thread IDs
  are cited from outside it, for the same reason the taxonomy's colliding 27 is not renumbered.
- **D12 opened — the 2026-09-01 session's own anchor fix never landed.**
  `origin/vault/archivist-2026-09-01-anchors`, tip `358ece9`, pushed 2026-09-01 and **never
  opened as a PR**; its whole content is two anchor lines, `agents/Claim Map.md` and
  `STATE_OF_THE_ANSWER.md`. That is why `scripts/check_currency.py` on `main` still reports
  `agents/Claim Map.md` stale against `621aa6e`. The Claim Map half is repaired in this change
  set by `scripts/reanchor.py`. **Method adopted from it: the orphan sweep runs after the
  session's own pushes, not before** — the 2026-09-01 sweep ran before that branch existed and
  could not have caught it.
- **D6 re-observed first-person, third time.** This session's runtime reports `configured_model`,
  `session_context.model` and `last_served_model` all `claude-opus-5`, against
  `.claude/agents/obsidian-archivist.md:3`, `:24` and this vault's ``**Model.**
  `claude-opus-4-8` ``. **REQUESTED `claude-opus-4-8` → ACTUAL `claude-opus-5`.** Rows left
  unchanged, for the reason given 2026-08-16. **D5 unchanged at day twenty-two.** **D11 read at
  the code** and the trap is now specified precisely enough to fix in one line — see
  [[Workflow Threads]]. **PR #110 is at day seven.**
- **No repository drift found.** Across 61 commits the contract paths, the professor-facing
  surfaces and the flowchart manifest moved **zero** times; `check_models.py` exits 0 over twelve
  cards, `validate.mjs` exits 0 at 30 cards / 10 chips / 44 edges, `build_graph.py --dry-run`
  reports **161** notes, **341** edges, **0** orphans. **C11 (`docs/how-it-works.html`: "nine
  public sources" at `:7` and `:58` against "10 SOURCES" at `:96` and `:109`) and D7
  (`METHODOLOGY.md:33`: eight queries against `len(bing_news.QUERIES)` = **12**; GDELT unmentioned
  in both `METHODOLOGY.md` and `README.md`) are unchanged and remain escalated to
  [[site-experience]] and Emory respectively.** Session record:
  `analytics/vault-sessions/2026-09-04.md`.

## 2026-09-01 (archivist session — twelfth landed deployment)

*Audited against `7bc5fc0` (`main`, complete history after `git fetch --unshallow` — **922**
commits; the container's clone arrived shallow at **156**, the fourth recurrence). The true
audit window is `ad66a96..7bc5fc0` — **118 commits** — not the machine anchor's window; see
D10. Paths: `agents/`, `.claude/agents/`, `prompts/`, `src/models.py`, `src/sources/`,
`README.md`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `docs/`,
`scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, `scripts/`, and every
remote branch tip.*

- **THE 2026-08-28 ARCHIVIST SESSION NEVER LANDED, AND THIS IS THE FAILURE THIS SEAT EXISTS TO
  CATCH.** Branch `origin/vault/archivist-2026-08-28`, tip `de73f9f`, PR **#110** open since
  2026-08-28 and the **only** open PR in the repository. `git merge-base --is-ancestor de73f9f
  origin/main` is false. It carries **676 insertions** across seven files, including a 350-line
  record `analytics/vault-sessions/2026-08-28.md` that **did not exist on `main`**. This is
  2026-07-31 repeating: a real, correct, invisible note.
- **The stranding is a structural deadlock, not a seat's mistake, and the 08-28 seat called it
  in advance.** `.github/workflows/reanchor.yml` runs on every PR to `main` and pushes a commit
  whose changed file is `STATE_OF_THE_ANSWER.md` — outside the archivist's self-merge path set
  (`analytics/`, `agents/`, `moc/`, `HANDOFF.md`). On PR #110 that commit was `d8667fe`. The
  08-28 seat refused to self-merge on the path test, said so on the record in `4135fd8`, and
  wrote: *"every archivist PR from now on will hit this."* It was right, including for this
  session. Nothing was done for four days. New thread **D11**.
- **No 2026-08-31 session ran at all** — no branch, no record, no commit. With 08-28 stranded,
  the vault's *landed* memory ran seven days stale (`cb762ed`, 2026-08-25) against a three-day
  cadence.
- **`analytics/vault-sessions/2026-08-28.md` recovered onto `main` in this change set**,
  verbatim from `de73f9f`, because the path is in scope and `.github/workflows/vault-log.yml`
  emails any record with no marker in `.sent/` — so recovering the file also delivers the email
  Emory never received. Its **live** edits to the four core notes were deliberately **not**
  cherry-picked: those are four-day-old statements about a moving repository, and this pass
  re-derived today's state instead. PR #110 remains open and remains Emory's.
- **The currency anchor stopped meaning "audited" on `2e87700` (2026-08-27), and the staleness
  query is now structurally suppressed.** Measured, not asserted: the anchor moved nine times
  between 08-27 and 08-31 with no archivist session in that window; `git log 621aa6e..HEAD --
  .claude/agents/ prompts/ src/models.py` returns **0 commits**, the same query from the true
  last-audit commit `ad66a96` spans **118**. Warning block added at the head of
  [[Agent Registry]]. New thread **D10**.
  *(Reflowed 2026-09-04, not rewritten: this link was wrapped across a line break, and
  `scripts/build_graph.py` does not match a link containing a newline — so it counted as a link
  to a nonexistent note named "Agent\n  Registry" and the edge to the registry was silently
  missing from the graph. Sibling of the known backtick hazard recorded in [[Agent Registry]];
  the wording is untouched.)*
- **`scripts/check_currency.py` is red on `main`:** 9 claims checked, **3 failed** —
  `STATE_OF_THE_ANSWER.md` (anchor `7a2d696`, 1 commit), [[Claim Map]] (1 commit),
  [[Workflow Threads]] (**14** commits). The machine anchors do not keep it green, because
  council merges touch declared paths after the re-anchor lands — the limit `reanchor.yml`
  documents at its own lines 9-18.
- **No model drift, measured three ways.** `scripts/check_models.py` exits 0 over **12**
  flowchart cards; all nine `.claude/agents/` definitions declare `model: opus`; each
  definition's "Runs on" prose matches its vault note seat by seat. `src/models.py` unchanged:
  `CHAIRMAN_MODEL`/`HEAVY_MODEL` `claude-opus-5`, `UTILITY_MODEL`/`FALLBACK_MODEL`
  `claude-opus-4-8`, `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001`.
- **C11 sharpened: the professor-facing page now contradicts itself inside one document.**
  `docs/how-it-works.html:7` and `:58` read "nine public sources"; the SVG embedded in that
  same page reads "10 SOURCES" at `:96` and "10 sources" at `:109`. Source of the prose:
  `scripts/site_templates/how_it_works.html.j2:3,:27`. `README.md:56` already says "ten" and
  `src/sources.all_sources()` returns **10**. [[site-experience]].
- **D7 re-measured against code, both halves wrong.** `METHODOLOGY.md` §III describes Bing News
  as polled through *"eight fixed, fingerprint-derived queries"*; `len(bing_news.QUERIES)` is
  **12**. It names nine channels and mentions **GDELT zero times**, though GDELT is the tenth
  registered source (`44550ca`). `README.md` also mentions GDELT zero times. METHODOLOGY is
  Emory's document — escalated, not edited.
- **C8 refined downward, honestly.** `scripts/build_graph.py:198` is still `pat.sub(block,
  text)` with no count argument, so the hazard is real in the code. But a **full build run in a
  scratch copy of `7bc5fc0` changed 47 files with 170 insertions and 6 deletions and no note
  lost net content.** The defect is latent today, not firing.
  `analytics/daily-research/2026-08-05.md` carries two well-formed managed blocks (lines
  807-809 and 1030-1032) — a cosmetic duplicate, not the 92-line loss of the original incident.
- **Graph state:** 156 notes, 330 edges, **0 orphans**, 47 blocks would update. One broken
  wikilink, to `analytics/locked_set/RETRIEVAL_LEDGER.md`.
- **Orphan check: 15 of 115 remote branches unmerged.** Beyond `vault/archivist-2026-08-28`:
  `chore/operator-marks-2026-07-27` (`6f9e1da`, **F1**, day thirty-six); six
  `council-2026-08-31-*` re-anchor branches whose content is superseded by the merged `c12901e`
  and `8c3034f`; `council/2026-08-26` — which carries **only** `.sent/2026-08-26`, and
  `analytics/daily-research/2026-08-26.md` *is* on `main`, so nothing substantive is stranded
  there; three 2026-07-30/08-01 `claude/sweet-mccarthy-*` cloud branches (**F3**); and
  `feat/research-council` (`af00584`, 2026-06-22).
- **`agents/Project Machinery.md` does not exist.** Named conditionally in this seat's standing
  prompt; recorded here so the next session does not hunt for it.
- **Carried unchanged, with dates:** **D5** — eight of nine definitions still never name their
  own vault note; only `.claude/agents/integrity-officer.md:56-62` does. **D6**, **D8**,
  **C17**, **F1**, **F3** carried; none re-argued here.

## 2026-08-25 (archivist session — eleventh deployment)

*Audited against `ad66a96` (`main`, clean tree, complete history after `git fetch --unshallow`
— 804 commits; the container's clone arrived shallow at 188 again); paths: `agents/`,
`prompts/`, `.claude/agents/`, `src/models.py`, `src/sources/`, `HANDOFF.md`, `METHODOLOGY.md`,
`README.md`, `scripts/`, `docs/`, `views/isds-workflow-3d/workflow.json`.*

- **No contract surface moved.** `git log c4f6825..HEAD -- .claude/agents/ prompts/
  src/models.py` returns **no commit** across 56 commits. Every model, prompt binding and seat
  contract is as it was on 2026-08-22.
- **An ORPHANED-COMMIT CITATION on this seat's own surface.** `agents/Project Change Log.md:1021`
  cited `80ad250` as the commit that froze the vault graph on 2026-07-21. `git cat-file -e
  80ad250^{commit}` fails and no commit on any branch carries that message; the only commits
  dated 2026-07-21 in the whole history are a daily council meeting and a sent marker. The entry
  is annotated in place, not rewritten — see below. Found by applying the taxonomy entry the
  council routed to this seat the same morning (`analytics/daily-research/2026-08-25.md:1375`).
- **`scripts/check_currency.py`'s docstring promises a check its code does not implement.**
  Lines 30-32 describe check **3, COMMITS**: "Any `` `<sha>` `` cited as closing or landing
  something must exist and be an ancestor of HEAD." The implementation at `:184` iterates only
  `PR_CITE_RE`, which is `` `<sha>`, PR #N `` — a **bare** sha citation is never checked. That is
  the guard-level reason the 2026-08-25 orphaned citation and this seat's `80ad250` both went
  uncaught. [[Workflow Threads]] **D9**.
- **`scripts/build_graph.py`'s block-replacement defect is wider than C8 recorded.** C8 says the
  pattern anchors to the *first* start marker. `:198` is `pat.sub(block, text)` with **no count
  argument**, so it replaces **every** start→end span in the file, and `:195-196` compiles the
  span non-greedy under `re.DOTALL`. A note that quotes the delimiters in prose loses everything
  from the quoted marker to the next end marker — each time. C8 refined, citation added.
- **A stale live sentence in D6, corrected.** The thread asserted that `grep -n "Model runtime
  fallbacks" HANDOFF.md` "returns nothing — the section has never been written." It now returns
  `HANDOFF.md:202`, written by hand by this seat on 2026-08-16 — in the same session that opened
  D6. The original finding is preserved as the dated observation it was; the live claim is
  corrected. The half that is still true — `record_fallback()`'s only caller is
  `src/research_brief.py:161` — is stated separately.
- **Anchors restamped to `ad66a96`** on [[Agent Registry]], [[Claim Map]], [[Project Change Log]]
  and [[Workflow Threads]].
- **Carried, unchanged, with dates:** **D6** model gap at day thirteen; **D5** at day twelve
  (eight of nine definitions still never name their own vault note); **D7** METHODOLOGY counts;
  **D8** second "Zero-cost" binding; **C11** the site's nine-vs-ten, now nine days live;
  **F1** the operator-marks branch at day twenty-nine; **C17** the currency false positive,
  with `pipeline-guards` red on `main` for eight days across thirteen consecutive runs.

## 2026-08-22 (archivist session — tenth deployment)

*Audited against `c4f6825` (`main`, clean tree, complete history after `git fetch --unshallow`
— 748 commits); paths: `agents/`, `prompts/`, `.claude/agents/`, `src/models.py`,
`src/sources/`, `HANDOFF.md`, `METHODOLOGY.md`, `README.md`, `scripts/site_templates/`,
`docs/`, `views/isds-workflow-3d/workflow.json`.*

- **The public site tells the professor there are nine sources, directly above a chart that
  says ten.** `docs/how-it-works.html:58` reads "the first band is the nine public sources
  checked"; the SVG inlined at `:96` of the same page renders "WHERE WE LOOK — THE 10 SOURCES,
  CHECKED EVERY RUN" with ten chips. `:7`'s meta description also says nine. The source strings
  are `scripts/site_templates/how_it_works.html.j2:3` and `:27`. Live since `44550ca`
  (2026-08-17). `check_site_sync.py` cannot see it — template and built page agree, and both are
  wrong. Owner **[[site-experience]]**; escalated, not edited. [[Claim Map]] **C11**.
- **`METHODOLOGY.md:33` describes a nine-source fleet and an eight-query Bing lane.**
  `src/sources.all_sources()` returns **10** (GDELT absent from the memo's enumeration);
  `src/sources/bing_news.py:23` defines `QUERIES` with **12** entries. Both read from the code,
  not from `44550ca`'s message. Emory's own document — escalated as [[Workflow Threads]] **D7**.
- **[[Claim Map]] C11 corrected, and the correction is against this seat.** The 2026-08-17
  snapshot-anchor block wrote that the source-count row was "satisfied by that same commit (ten
  stated once, everywhere)". Two errors: the source-count row is **C11**, not C12 (C12 is Model
  assignments); and the row was **not** satisfied. That sentence was taken from `44550ca`'s
  commit message instead of from a reading of the files. Struck in place with the original
  wording quoted, and C11 re-read cell by cell at `c4f6825`. **The rule this deployment adopts:
  a commit message is a claim about a change, never a reading of the files after it — a claim-map
  row is closed only by re-reading every cell it names.** This is the 2026-08-16 rule
  ("a guard's exit 0 licenses only the claim the guard actually tests") in a second form.
- **`HANDOFF.md` sources table did not carry GDELT** five days after the module landed, under a
  heading reading "current reality". Added the `gdelt` row (`src/sources/gdelt.py`, `44550ca`),
  corrected the `bing_news` row to record **12** queries, and added a measured count line naming
  all ten instances returned by `all_sources()` and stating which two the table's inherited
  build-time-scout scope omits. Mine, fixed here.
- **D6 re-measured at day ten.** [[integrity-officer]] has self-reported `REQUESTED
  claude-opus-4-8 → ACTUAL claude-opus-5` on ten consecutive days — six of them since the last
  archivist pass (`analytics/daily-research/2026-08-17.md:719`, `2026-08-18.md`,
  `2026-08-19.md:1148`, `2026-08-20.md:1113`, `2026-08-21.md:1024`, `2026-08-22.md:1080`).
  `git log d997c32..HEAD -- .claude/agents/ src/models.py` returns **no commit**. Emory's.
- **F1 re-measured at day twenty-six**, identical counts a fourth time: `origin/main` 37
  `claim_created` / 21 `verification_changed` / 37 ids; `origin/chore/operator-marks-2026-07-27`
  40 / 38 / 40. `main`'s ledger last written by `8891c21` (2026-07-27). Emory's.
- **D8 opened** — `.claude/agents/site-experience.md:20` carries a second "Zero-cost" binding
  beside the known `systems-designer.md:17`, both falsified by `README.md:6` on 2026-08-08.
  Contract surface; escalated.
- **A broken wikilink in this seat's own note, fixed.** `agents/obsidian-archivist.md:706` wrapped
  `[[Workflow Threads]]` across a line break, so Obsidian resolved nothing and
  `build_graph.py --dry-run` listed it under "links to nonexistent notes". Rewrapped; the dry run
  no longer lists this note.
- **A guard hazard recorded for the next session.** This container's clone arrived **shallow**
  (196 commits). Against it `check_currency.py` reported **7** failures including three hard
  `FAIL`s — `373cce6`, `9efafb0`, `ae42639` "is not a commit". All three exist. After
  `git fetch --unshallow` the same guard reports the true count with zero `FAIL`s. CI is
  unaffected (`.github/workflows/pipeline-guards.yml:172` sets `fetch-depth: 0`). Written into
  [[Workflow Threads]]' snapshot block.

  **[2026-09-11: the `currency` job moved out of `.github/workflows/pipeline-guards.yml` into `.github/workflows/reanchor.yml` as a second job behind `needs: reanchor`, PR #160. The `pipeline-guards.yml` locator above is accurate for its date and is left unedited.]**
- **Currency: 4 failed → 2.** [[Agent Registry]], [[Claim Map]], [[Workflow Threads]] and this
  note restamped to `c4f6825`. `STATE_OF_THE_ANSWER.md` left stale by decision — it is
  [[research-analyst]]'s living memory and the 2026-08-08 rule against restamping another seat's
  file governs.
- **The 2026-08-19 session of this standing every-3-days series did not run.** Last record before
  this one is `analytics/vault-sessions/2026-08-16.md` (`5138312`); `git log --all` finds no
  2026-08-19 vault session on any branch. Six days, not three.

## 2026-08-17 (second entry — source outage repair)

*Audited against `d669688`.*

- **The weekly run emailed a status cycle, then crashed its own commit-back, and its
  degradation diagnosis was wrong three ways.** The archive validator refused the first
  gate-held match in the project's history (meta matches=1, disk 0 — the arithmetic sent
  watch_list_leads to -1), so the run died after sending and the digest folder, telemetry
  and seen-state never reached main; the held item is recovered by the re-run. The three
  DEGRADED labels: iisd_itn was a live quarterly feed in a quiet quarter, google_alerts
  was three platform-dead Google feeds polled as husks, italaw is a hard 403 bot-challenge.
  Fixes: gate-aware meta and validator (held_for_review reconciles), zero-streak refinement
  probes (QUIET / PLATFORM-EMPTY / NOT-READ vs generic DEGRADED), [SOURCE ALERT] subject
  prefix whenever health warnings exist, dead Google feeds retired in alerts.yaml.
  OPERATOR: per-alert Talkwalker feeds are still needed to replace the retired queries.

## 2026-08-16

*Audited against `d997c32` (`main`, clean tree, complete history after `git fetch --unshallow`
— 621 commits); paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
`scripts/check_models.py`, `scripts/check_currency.py`, `scripts/build_graph.py`,
`analytics/daily-research/`, `analytics/council-log.md`, `analytics/verification_ledger.jsonl`,
`views/isds-workflow-3d/workflow.json`, `HANDOFF.md`, and every remote branch tip.*

- **No commit touched a contract surface in this window.** `git log 8ea2ee1..HEAD --
  .claude/agents/ prompts/ src/models.py METHODOLOGY.md README.md scripts/site_templates/
  views/isds-workflow-3d/workflow.json` returns **no commit**. The 44 commits since `8ea2ee1`
  are the 2026-08-14, 08-15 and 08-16 council sessions (`dc4ba93`, `3a9d2f1`, `ba6b7ec` and
  their parts) plus fetch-relay and sent-marker chores. No agent definition, prompt, model
  constant or flowchart card changed.
- **The five seats documented as Claude Opus 4.8 are pinned to it by nothing.** All nine
  definitions declare `model: opus`; that key selects a tier, not a version, as
  `scripts/check_models.py`'s own docstring states. Recorded as [[Workflow Threads]] **D6**,
  qualified under the roster in [[Agent Registry]], and at the Model blocks of
  `agents/obsidian-archivist.md` and `agents/integrity-officer.md`.
- **The discrepancy is observed, not inferred, from two seats.** [[integrity-officer]]
  self-reported `REQUESTED claude-opus-4-8 → ACTUAL claude-opus-5` unasked in
  `analytics/daily-research/2026-08-12.md:750`, `2026-08-14.md:576`, `2026-08-15.md:693` and
  `2026-08-16.md:731`; `analytics/council-log.md:23` carries it as "second consecutive day".
  On 2026-08-16 [[obsidian-archivist]] queried its own session runtime and read
  `claude-opus-5` against a note pinning `claude-opus-4-8`.
- **`record_fallback()` has never fired on a council path.** `src/models.py:18` requires a
  runtime substitution be written to `HANDOFF.md` through it; its only caller is
  `src/research_brief.py:161`, and `HANDOFF.md` has no "Model runtime fallbacks" section.
  Escalated — `src/` is not this seat's to edit.
- **A 2026-08-13 vault claim is corrected.** That session wrote "No model drift exists", citing
  `check_models.py` exit 0. The guard cannot observe a runtime and says so in its docstring, and
  the integrity officer's first report predated the session by a day in a directory the session
  read. Corrected in `agents/obsidian-archivist.md`; the original sentence stands in
  `analytics/vault-sessions/2026-08-13.md` as the dated record it is.
- **`prompts/council_roundtable.txt:73` instructs an agent to write "Jack".** The line reads
  "anything needing Jack's decision or sign-off". The house rule is that Emory is the operator
  in project artifacts; this is a live instruction, not a dated record. `prompts/` is a contract
  surface — escalated to Emory, not edited.
- **`.claude/agents/systems-designer.md:17` still says "zero-cost"**, eight days after
  `README.md:6` was corrected to record that the classifier makes paid model calls. Carried
  unchanged from 2026-08-13; contract surface, Emory's.
- **`scripts/check_currency.py` flags every landed archivist session as drift against itself.**
  Found on landing: the guard went from 1 failed to 3 the moment `5138312` merged, reporting
  [[Project Change Log]] and [[Workflow Threads]] stale against the commit that wrote them. Its
  `_is_maintenance` exemption (`scripts/check_currency.py:93-105`) tests `files <= set(TRACKED)`,
  and a real session commit always also touches `HANDOFF.md`, seat notes and its own session
  record — none tracked — so the exemption never fires. The same misfire occurred at `67c80f7`
  on 2026-08-13 and was restamped as though it were real drift. Opened as **C17**; escalated to
  [[systems-designer]]. Anchors deliberately **not** restamped to the merge commit.
- **Orphan check: no new stranded work.** `git cherry` against `origin/main` reports six
  branches with unlanded commits, the same six as 2026-08-13 and with the same dispositions.
  All three `vault/*` branches — `vault/archivist-2026-08-13`,
  `vault/archivist-2026-08-07-followup`, `vault/recover-orphaned-work` — are confirmed ancestors
  of `origin/main`. **F1 is unchanged at day twenty.**

## 2026-08-13

*Audited against `8ea2ee1` (`main`, clean tree, complete history after `git fetch --unshallow`
— 584 commits); paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
`src/integrity_gate.py`, `scripts/`, `analytics/verification_ledger.jsonl`,
`.github/workflows/`, `views/isds-workflow-3d/workflow.json`, `HANDOFF.md`.*

- **A change-log claim is retracted, and it is this note's sister file.** [[Workflow Threads]]'s
  2026-08-11 entry stated "F1's seventeen verification marks reach `main` with this merge."
  They did not. `git show --stat 0a67756 -- analytics/verification_ledger.jsonl` is empty;
  the ledger on `main` is blob `f3dbbf6`, last written by `8891c21` on **2026-07-27**, and
  `origin/chore/operator-marks-2026-07-27` is still not an ancestor of `main`. The line is
  struck in place, not deleted. Counted from both blobs: `main` holds 37 claims / **21 marks**,
  the branch holds 40 / **38** — the same figures F1 recorded on 2026-08-04, seventeen days ago.
- **The three stranded claims are demonstrably invisible to the integrity gate.**
  `src/integrity_gate.py:150-177` resolves candidates by exact claim-id lookup through
  `verify.replay` / `verify.current_status`. Replaying both blobs: `7511d41b67ec`
  (*Hela Schwarz v. China*), `f4375b9fb9f4` (UNCITRAL WG III 53rd session) and `f40761bdb9b0`
  (Svea Court of Appeal, *Okuashvili v. Georgia*) each return `unverified` against `main` and
  `operator_verified` against the branch. All three carry `quote_ok: true` and `scope_ok: false`.
  Recorded in [[Workflow Threads]] **F1**; the ledger is operator-owned and was not touched.
- **Adopted method rules are recorded outside the read path of the seats they bind.** Eight of
  nine `.claude/agents/` definitions never name the seat's own vault note, while those notes
  carry sections marked binding (`agents/research-analyst.md:59-142`,
  `agents/council-chairman.md:46-133`, `agents/analytics-officer.md:40-62`). Ten of the
  analyst's eleven rules, and all four `label: 1` rows of `scripts/holdout_set.json`, are absent
  from that seat's read path — the mechanism behind the 2026-08-03 holdout assertion. Opened as
  [[Workflow Threads]] **D5** and recorded in [[research-analyst]] and [[Agent Registry]];
  **not fixed**, because `.claude/agents/` is a contract surface and Emory's.
- **No agent, model or prompt change.** `git log 667772c..HEAD -- .claude/agents/ prompts/
  src/models.py` returns no commit; `scripts/check_models.py` exits 0 over twelve cards.
- **`scripts/build_graph.py` write mode not run — thirteenth consecutive session, and the
  arithmetic has shifted.** `--dry-run` at `8ea2ee1` plans managed-block edits to **23** notes.
  **20 are inside this seat's self-merge set** (`analytics/` ×19, `agents/Claim Map.md`); three
  are not — `BOUNDED_CHANGE_PROTOCOL.md`, `prompts/carrying_span_rule.md`,
  `lit-review/BIBLIOGRAPHY_TEMPLATE.md`. The script has no path filter, so a full run still
  cannot land under archivist authority ([[Workflow Threads]] **C12**), but the out-of-bounds
  share has fallen from 14-of-17 to 3-of-23.
- **Two measurement conventions corrected.** `pytest` and `scripts/check_sources.py` cannot pass
  in a clean clone — both require files under gitignored `seeds/` (`.gitignore:2`), and CI never
  runs the full suite (`.github/workflows/pipeline-guards.yml` invokes named test files only), so
  every "N passed" figure in this vault is a reading from Emory's machine. And the orphan test
  `git merge-base --is-ancestor` reports 45 unlanded branches where `git cherry` reports 6; the
  difference is squash merges, and `git cherry` is the honest query for "did this branch land".

## 2026-08-11

*Audited against `bffe79a`.*

- **Integration to `main`.** The 2026-08-08/09 repair and audit work, until now uncommitted
  on `fix/restore-council-label`, was merged with the 2026-08-10 council record and pushed
  as reviewable commits: runtime/tests (`667772c`), documentation/vault (`bffe79a`), the
  site rebuild (`60f2a5b`), the check_currency maintenance-exclusion fix (`9a6f3e8`), and a
  currency-anchor pass across the five tracked notes. Desktop packets, seeds, detector
  receipts and the private reply record were excluded by design.

## 2026-08-09

*Audited against `2686422`* plus the uncommitted working tree on branch
`fix/restore-council-label`; paths: `src/`, `tests/`, `scripts/`, `prompts/`,
`.github/workflows/`, `analytics/`, `seeds/`, `working/`, `agents/`, `moc/`,
`views/isds-workflow-3d/workflow.json`, `METHODOLOGY.md`, `README.md`, `HANDOFF.md`,
`PLAN.md`, `STATE_OF_THE_ANSWER.md`, `fingerprint.yaml`.

**Everything in this section is UNCOMMITTED, on branch `fix/restore-council-label`**, cited
by file path and branch under this note's rule for changes recorded before they are committed.
**Test suite: 564 passed, 5 xfailed** — re-run by this seat at the head of this pass, not
copied from a report.

- **The independent audit was answered, and one of its answers was a relabelling.** The
  previous session's "live e2e" verification was re-described as what it actually was, a
  **fixture-backed simulation**, and `STATE_OF_THE_ANSWER.md` gained the currency anchor it
  had never carried — `STATE_OF_THE_ANSWER.md:10` now reads "audited against 2686422". The
  effect is mechanical and this seat re-measured it: `scripts/check_currency.py` now reports
  **9 currency claims across 5 notes, 0 failed**, exit 0, where on 2026-08-08 it reported one
  failure and that failure was this file. [[Workflow Threads]] **D3** closes on that run.
  *(`STATE_OF_THE_ANSWER.md`, `analytics/session-manifest-2026-08-09.md`.)*
- **A second and stronger publication gate, and it is the one that closes the hole the fill
  suspension left open.** `VALIDATION_STATUS_ONLY` (`src/config.py:42-74`, **default ON**)
  holds **all** item-level publication — *including items at or above 40* — and the research
  brief, until production-path validation authorizes it. The reasoning is in the config
  comment and is worth repeating because it is the whole point: `prompts/classifier.txt`
  Example 4 teaches the model to score an off-theme judicial case at **55**, and
  `select_surfaced` publishes on score alone, "so that item publishes today with the fill
  suspended… a gate that only holds back the scores it already distrusts is not a validation
  gate." It is deliberately a separate flag rather than a stronger setting of
  `FILL_FLOOR_SUSPENDED` (`src/config.py:59-62`), so restoring the fill cannot reopen item
  publication as a side effect, and the fill flag cannot bypass it. A gated cycle reports the
  **held count** rather than an absence (`src/main.py:615-618`, `:700-706`, `:809-811`).
  **This creates a new claim divergence and it has a row: [[Claim Map]] C16.**
  *(`src/config.py`, `src/main.py`, `src/render.py`.)*
- **STATE_MODEL_V2 stopped being prose and became code.** `src/rings.py` derives, in shadow on
  every cycle, per-ring strengths, a deterministic treaty-nexus finding, evidence location and
  validity, and a lane. The semantic V2 path is built end to end — `src/classify_v2.py` with
  `prompts/classifier_v2.txt` wired for shadow — but `V2_SHADOW_CALLS` defaults **off**
  (`src/config.py:154-195`), so **every default-run verdict is labelled `lexical_only`**, and
  `V2_SHADOW_CALLS=replace` is refused outright (`V2_SHADOW_CALLS_FORBIDDEN`,
  `src/config.py:156`). Verdicts carry `claims_source` provenance, and `guard_demoted` fires on
  **every V1 ring claim**, because V1 supplies no spans — a demotion that is the correct
  reading of V1 rather than a defect in V2. `STATE_MODEL_V2="on"` is refused until
  `STATE_MODEL_V2_PUBLICATION_READY` (`src/config.py:98`, `:109-111`), which is `False`.
  *(`src/rings.py`, `src/classify_v2.py`, `prompts/classifier_v2.txt`, `src/config.py`.)*
- **The 7-vs-4 outcome question was resolved losslessly, and the enumeration grew by the size
  of the thing that had been missed.** Seven logical states map onto four operational outcome
  values plus recorded metadata; the exhaustive state space in `tests/test_rings.py` moves from
  12,288 to **21,504** (64 ring configurations × 4 nexus × 4 evidence locations × 3 validities
  × 7). `src/rings.py:112` states the arithmetic. **Tail provider failures are now counted** —
  they were under-counted by exactly the size of the tail. Rationale:
  `analytics/state-space-resolution-2026-08-09.md`. *(`src/rings.py`, `tests/test_rings.py`.)*
- **Workstream F shipped, off by default.** `src/triage.py` + `prompts/triage.txt`, a
  pre-enrichment semantic lane that lets a paraphrase the keyword fingerprint cannot see reach
  enrichment on model rank. `TRIAGE_ENABLED` defaults **0** (`src/config.py:220`); the sort is
  deterministic; a provider absence is **recorded, not misreported**. Adversarial tests
  accompany it. **Design (c), the stratified tail audit, is a config stub only** —
  `TAIL_AUDIT_N = 0` (`src/config.py:243`), expressly unimplemented, and recorded that way
  rather than as shipped. *(`src/triage.py`, `prompts/triage.txt`, `src/config.py`,
  `tests/test_triage.py`.)*
- **Workstream G shipped, and its grammar has three limitation clauses rather than one.** The
  headline lane (`src/headline_lane.py`) generates from a closed grammar with no slot for a
  legal or thematic conclusion. The clause is **keyed on evidence location**
  (`src/headline_lane.py:81-85`), and the reason is a real error the single-clause design would
  have produced: a comparator whose body *was* retrieved may not claim its body is paywalled.
  Hence `LIMITATION_PAYWALLED` / `LIMITATION_UNRETRIEVED` / `LIMITATION_RETRIEVED`, a closed
  set the guard enforces membership against. `scripts/check_headline_lane.py` holds the output
  byte-identical. The public-label mapping was corrected so
  `HEADLINE_ONLY_LIBRARY_LEAD` is not the name given to an accessible-body item.
  *(`src/headline_lane.py`, `scripts/check_headline_lane.py`, `src/rings.py`.)*
- **The guards became guards.** `.github/workflows/pipeline-guards.yml` wires
  telemetry-privacy, seen-integrity, headline-lane, lock and currency — the currency job with
  **`fetch-depth: 0`**, without which the check cannot see the history it asserts against
  (`:143`) — plus each guard's own **planted-violation tests** (`:101-111`), so the guards are
  themselves tested rather than merely run. `scripts/check_lock.py` was written; run today it
  reports the empty set as **the designed current state, not an error**, and exits 0.
  [[Workflow Threads]] **B8** closes on the file. *(`.github/workflows/pipeline-guards.yml`,
  `scripts/check_lock.py`.)*

  **[2026-09-11: the `currency` job moved out of `.github/workflows/pipeline-guards.yml` into `.github/workflows/reanchor.yml` as a second job behind `needs: reanchor`, PR #160. The `pipeline-guards.yml` locator above is accurate for its date and is left unedited.]**
- **The comment package's five audit contradictions were closed, and one of them was closed by
  going and reading the document.** **H&H v. Egypt (ICSID ARB/09/15) is CLOSED BY RETRIEVAL:**
  the Decision on Jurisdiction of 5 June 2012 (`ita1012.pdf`) and the Award's Rule 48(4)
  excerpts of 6 May 2014 (`italaw7979.pdf`) are in `seeds/` — this seat confirmed both files on
  disk — with **21 spans verified**. The retrieval **corrected two claims rather than
  confirming them**: the "want of causal link" disposition was true of the corruption claim
  only (¶ 399), denial of justice having failed on "manifestly unjust" (¶ 403); and the
  economic-sector attribution was **deleted** rather than re-attributed a third time. The dead
  `italaw.com/cases/542` URL — a 404 — was replaced with the real document URLs. Also:
  "structural" became **"a deliberate scope boundary"** (Ferguson draws it himself, at 340,
  in the sentence whose note 37 cites Kim); Item 6's balancing claim was narrowed; the
  disclosure categorical was qualified; Part 5 items 5, 13 and 15 updated. **The full Award
  remains unpublished** — every quotation and the zero-occurrence IP screen are scoped to the
  published excerpts and the Decision on Jurisdiction. That is recorded as a **permanent scope
  limit, not a gap slug**, which is the correct disposition and the distinction is the point.
  *(`working/benavides-comment-replies-2026-08-08.md:340`, `:433`, `:446`, `:459`;
  `seeds/HH_v_Egypt_ARB-09-15_*`; `lit-review/ferguson-memo.md`.)*
- **Walter Writes round 2: three passages, zero adopted.** One exempt by construction (masked,
  it is a near-pure sentinel chain with nothing to work on); two run and **rejected at the
  gate** — the first dropped the passage's final two sentences and converted "the opinions"
  (the court's) into "the author's opinions"; the second destroyed a sentinel and garbled the
  triple-identity sentence. Canonical text stands for all three. The fail-closed humanizer rule
  has now been exercised twice and has adopted an output only where the mechanical gate passed.
  *(`working/benavides-comment-replies-2026-08-08.md:6`.)*
- **METHODOLOGY §IX updated** to 21,504, the three off-by-default capabilities, and the CI
  wiring (`METHODOLOGY.md:69`). Not this seat's file; recorded, not edited.
- **A designer deviation of record, and it is a live hazard.** `scripts/check_site_sync.py`
  **rebuilds `docs/` in place** — `scripts/check_site_sync.py:25` runs `build_site.py` with no
  temporary directory and then diffs the working tree (`:31`). It is therefore **a mutating
  command wearing the name of a check**, and it reverted `docs/` to HEAD on the belief that it
  was stamp-only. `docs/` will be rebuilt from source in the integrator's final battery.
  Logged as an open defect: [[Workflow Threads]] **B9**. *(`scripts/check_site_sync.py`.)*
- **Recorded, deliberately not fixed.** `STATE_OF_THE_ANSWER.md:28`'s clause "every disclosure
  case … was **brought in a court** to prevent or restrict disclosure" holds **as scoped** to
  the four cases it names (InterMune, AbbVie, PTC Therapeutics, Vanda D.D.C.), but the sentence
  would need rewording if the **Vanda CFC takings matter** were ever added to that list — a
  Court of Federal Claims takings action is not a suit to prevent disclosure. Recorded as
  [[Workflow Threads]] **D4**; the file is [[research-analyst]]'s and is not edited here.
- **Still Emory's, still not edited.** `.claude/agents/systems-designer.md:17` binds that seat
  to "the zero-cost constraint" that 2026-08-08's code reading falsified. Editing
  `.claude/agents/` is a contract change. Recorded for the second consecutive session.

## 2026-08-08

*Audited against `2686422`* plus the uncommitted working tree on branch
`fix/restore-council-label`; paths: `src/`, `scripts/`, `tests/`, `templates/`, `analytics/`,
`digests/`, `lit-review/`, `working/`, `.claude/agents/`, `prompts/`, `agents/`, `moc/`,
`views/isds-workflow-3d/`, `METHODOLOGY.md`, `README.md`, `HANDOFF.md`,
`STATE_OF_THE_ANSWER.md`, `fingerprint.yaml`.

**Everything in this section is UNCOMMITTED, on branch `fix/restore-council-label`**, and is
cited by file path and branch under this note's own rule for changes recorded before they are
committed. Test suite green **as that session left it**: **414 passed, 5 xfailed, 32 tests
new**. *(Dated reading, not a current one — see the 2026-08-09 section above, where the suite
stands at **564 passed, 5 xfailed**. The 414 is kept as the record of what 08-08 measured.)*

- **The Telefónica double-publication had a mechanism, and it was found.** `research_brief.generate_brief`
  had **no exception handler and ran BEFORE `save_state`** in `src/main.py`, so a failure in
  the brief step discarded the run's entire seen-state *after* the digest had already been
  written. The same italaw case page therefore came back as unseen on the following day and was
  published twice, with **contradictory verdicts — 32 with a ring on 06-09, 28 with none on
  06-10, from the same URL and the same source text**. Fixed, with the regression test
  `test_a_failing_research_brief_cannot_unwrite_the_seen_state`. **This is the entry to reread
  before the next "harmless ordering" change:** nothing about a brief-generation step looks
  like it can reach the archive, and it silently governed it. Both archive entries now carry
  dated cross-references to each other. *(`src/main.py`, `tests/test_pipeline.py`, branch
  `fix/restore-council-label`.)*
- **Publication is constrained by default, and eight files did not get the message.**
  `FILL_FLOOR_SUSPENDED` now defaults ON (`src/config.py:31-39`): items scoring 25–39 are no
  longer surfaced, and a cycle in which nothing reaches 40 sends a status note whose single
  authoritative wording lives at `src/render.py:59` and is asserted verbatim by
  `tests/test_pipeline.py:951`. **The floor was not raised and the numbers did not move**,
  which is what makes the resulting drift invisible to every numeric guard: `RELEVANCE_FLOOR`
  is still 25 and `MIN_DIGEST_ITEMS` still 6, so `scripts/check_claims.py` passes while eight
  statements of the old behaviour stand, one of them the public homepage
  (`scripts/site_templates/index.html.j2:186`) and one of them `METHODOLOGY.md:49`, **eighteen
  lines above the addition at `:67` that suspends the rule it describes.** Recorded as a new
  row, [[Claim Map]] **C15**, and as [[Workflow Threads]] **B5**. *(`src/config.py`,
  `src/main.py`, `src/render.py`, `templates/digest.html.j2`.)*
- **The instrument has never been zero-cost, and the README now says so.**
  `classify_item(item, provider=None)` does **not** force the keyword path; it falls through to
  `os.environ["MODEL_PROVIDER"]`, so the below-cutoff tail has been model-classified in
  production throughout (`analytics/instrument-map-2026-08-08.md` §4). `README.md:3-9`
  corrected: "low-cost, roughly cents per run, not free." **The vault cascade this triggered is
  the reason it is logged here rather than only in the code notes:**
  `.claude/agents/systems-designer.md:17` binds that seat to "the zero-cost constraint" and is
  now falsified. The **vault note** [[systems-designer]] is corrected; the **definition** is
  not, because editing `.claude/agents/` is a contract change and belongs to Emory. Escalated.
- **Per-candidate telemetry, and an admission about what cannot be recovered.**
  `src/telemetry.py` writes one record per candidate per run — hashes and bounded structured
  values, **never article text**, enforced by `scripts/check_telemetry_privacy.py`, which fails
  the build on any planted text field. The path a candidate took, including *which classifier
  actually scored it*, is reconstructible for the first time. For every archived run before
  this date it is not: per-item classifier identity was computed and discarded, and for **five
  of the fourteen** published entries it is **unrecoverable**
  (`analytics/retrospective-audit-2026-08-08.md` §4). Nine of the fourteen are recoverable by
  arithmetic rather than by record — they score **25**, which the deterministic scorer cannot
  emit, its reachable set in [20,40] being {28,29,30,31,32,33,40} plus 35 via the
  negative-signal cap.
- **Seen-state is now outcome-gated, and abandonment is loud.** Every entry records *why* it is
  there — classified, keyword-scored by design, bootstrap-indexed, or abandoned after three
  attempts — and a candidate whose classification fails is no longer marked seen at all. It
  goes to a retry queue (`state/deferred.json`) with an attempt count, and a third failure
  writes a durable line to `analytics/abandoned_candidates.jsonl` that
  `scripts/check_seen_integrity.py` cross-checks, failing the build on a missing record.
  Legacy state is migrated at read time. *(`src/state.py`, `src/classify.py`, `src/main.py`.)*
- **Three new guards exist; none of them runs in CI.** `check_telemetry_privacy.py`,
  `check_seen_integrity.py` and `telemetry_query.py` are **untracked files with no workflow
  entry**. A fail-closed guard that is not wired is a script. [[Workflow Threads]] **B8**,
  blocked on Emory (**C11**).
- **The archive was audited against itself and two council records lost.** `analytics/retrospective-audit-2026-08-08.md`
  re-derives every figure from `digests/*/articles/*.md` and `digests/*/meta.json` rather than
  from any council record, "**because two of those records disagree with the files**". Findings:
  14 article files are **13 distinct URLs and 12 distinct underlying matters**; **four** entries
  display a ring at score 25, not five — the chairman's 2026-08-08 ruling had included
  Okuashvili, which sits at 28; **five** annotations state a negative thematic conclusion about
  their own item and **one** states it cannot assess, so **6 of 14 published entries disclaim
  themselves**, and all were mailed as watch-list leads. Two of the four ring-at-25 entries are
  substantively **unsupported** and additionally contradict the classifier contract. **Nine
  dated corrections were appended to the archive and nothing was rewritten.**
- **A gap closed on primary sources; two claim classes withdrawn for lack of them.** The two
  *Vanda Pharmaceuticals Inc. v. United States* opinions, No. 23-629C (Fed. Cl.), slip ops of
  18 Jan. 2024 and 22 Jan. 2025, were retrieved 2026-08-06 and are held at `seeds/` — which is
  **gitignored, so they will never appear in a commit**; the retrieval ledger carries the paths
  for that reason. The gap at `lit-review/kim-memo.md:206` is **CLOSED on slip-op-only
  citations**, with reporter page pins and appellate status **expressly excluded** and the
  Federal Circuit docket still QUEUED. Withdrawn and kept withdrawn: the claim that the
  *Saluka* and *Bovine Hides* passages "have now been extracted and verified", which had **no
  source anywhere in the repository**. Two readings of Kim corrected against her own text — she
  raises the institutional question **in her abstract**, and her footnote 23 had **already**
  qualified provisional relief at `STATE_OF_THE_ANSWER.md` line 28, verified 6 August. *(The
  project's own record refuted its own later premise.)*
- **A rewriting pass was run fail-closed and rejected five times out of seven.** All seven
  substantive replies went through a humanizer with **every quotation, citation and pinpoint
  sentinel-masked**; two passed and were surgically repaired, **five were rejected outright**
  for fabricated quotation, flipped negation, hallucinated rule, and two sentinel
  destructions; two were exempt. Entered as a binding rule for [[integrity-officer]] and
  [[research-editor]] in [[Agent Registry]].
- **Methodology disclosure.** `METHODOLOGY.md:54` adds the exact Clopper–Pearson 95% intervals
  — **[0.19, 0.99]** on three-of-four — and records that the harness evaluates at forty, a
  boundary **no candidate has crossed in 347 screenings**. `:67` adds Part IX describing the
  implemented Phase 0/1/H behaviour and says in terms that D/E, F and G are "**development work
  behind a disabled flag and are not production behaviour as of this date**". The Apotex
  caption repair of 2026-08-06 is disclosed by **amendment** — `:52` was not rewritten, which
  is what preserved the nine declared mirrors that point into it.
- **Vault.** [[Claim Map]] re-pointed against the current tree and gains **C15**; nine rows
  recorded as closed with their tables retained; the snapshot anchor moves to `2686422` + branch.
  [[Workflow Threads]] gains B5–B8 and C11–C14 and rewrites D1. [[Agent Registry]] re-audited,
  no roster change, with the expected-WARN set restated at seven and the managed-block backlog
  at twelve notes — one of them [[Claim Map]] itself, which has never carried its block.
  Session record: `analytics/vault-sessions/2026-08-08.md`.

## 2026-08-07

**Recorded 2026-08-08. This section was missing entirely** — four commits landed on 2026-08-07
and this note's newest entry was 2026-08-06, so a day of committed work had no dated line. It
is written now from `git log`, with each line carrying its hash.

- **The site's human-review disclosure became a number that can move.** `33861fd` ("feat: make
  the 'no human has checked this' disclosure a number that can move") replaced the universal
  safeguard claim on `how_it_works` — "no claim is published as fact without a human check
  against its original source", which neither the review log nor the ledger supported — with a
  **counted** disclosure rendered from the ledger. This closes the second leg of [[Claim Map]]
  **C6**, whose first leg (the intra-file contradiction in `HUMAN_REVIEW.md`) is also gone.
  `9352b0f` rebuilt `docs/` for it.
- **The council framing was restored on the flowchart.** `2686422` ("fix(chart): restore 'THE
  AI RESEARCH COUNCIL' — the seats are real agents"). Recorded here because it moves in the
  *opposite* direction from the `METHODOLOGY.md` rewrite that retired the phrase "standing
  council", and the two are compatible only on a distinction worth stating: **the seats are
  genuine agent invocations, and they are not standing background processes.** [[Claim Map]]
  C7 now records both.
- **The third Vanda matter was recorded as a gap rather than summarised.** `25dfdd0`
  ("docs(kim): record the third Vanda matter as a gap, not a summary") marked it
  `[PENDING — citation recorded, source not retrieved, no holding asserted here.]`. **That
  restraint is what made the 2026-08-08 closure clean**: when the slip opinions were read, there
  was no prior summary to reconcile against, only a gap to close.

## 2026-08-07

*Audited against `7c08dcf`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
`views/isds-workflow-3d/workflow.json`, `HANDOFF.md`, `COUNCIL.md`, `README.md`,
`METHODOLOGY.md`, `scripts/site_templates/`, `docs/`, `scripts/check_currency.py`,
`scripts/check_models.py`, `scripts/build_graph.py`, `.github/workflows/`,
`analytics/daily-research/`, `analytics/vault-sessions/`, and every remote branch tip.*

- **Fourteen adopted rules reached the seat notes three days late, and the lateness cost the
  council a taxonomy number.** Between 2026-08-05 and 2026-08-07 the council adopted taxonomy
  entries 25, 26 and 27, six chairman rules, six analyst relay rules and one standing relay
  qualification. `grep -c "2026-08-0[567]" agents/*.md` returned **0** for all nine seat notes
  bar `systems-designer.md`. The measurable consequence: `agents/integrity-officer.md` — the
  taxonomy's canonical home, which the officer's own mandate directs it to read rather than
  recite — carried the heading *"24 entries as of 2026-08-04"* while entry **27**
  (*scope-mixed screen*) had been adopted on 2026-08-06 at `analytics/daily-research/2026-08-06.md:940`
  and never written down. On 2026-08-07 the officer numbered *manufactured residual* as 27, and
  the chairman adopted it under that number (`analytics/daily-research/2026-08-07.md:975`,
  `7adfd68`). **Two council rulings assign one number to two patterns.** All fourteen rules are
  now in their seat notes; both entry-27 rows stand as adopted, and the renumbering is escalated
  in [[Workflow Threads]] C11 because it changes what a ruling says. Commits carrying the
  adoptions: `3ff5498` (08-05), `aa48406` (08-06), `7adfd68` (08-07).
- **A false commit citation in [[Agent Registry]], written by the archivist on 2026-08-06.** The
  note credited `373cce6` with correcting `prompts/research_analyst.txt:18`; `git show --stat
  373cce6 -- prompts/` is empty and the fix is **`9efafb0`**, whose commit message states it.
  Taxonomy 17a, *mis-located internal-authority citation*, committed by the seat that maintains
  the taxonomy's home. Corrected in place at the registry's 2026-08-06 paragraph.
- **`HANDOFF.md:164` attributed the analyst's Opus 5 assignment to the operator directive of
  2026-07-29.** That directive set `HEAVY_MODEL = "claude-fable-5"` (`4f8f981`, verified by
  `git show 4f8f981:src/models.py`); Opus 5 came from the 2026-08-03 directive (`939deaa`). It is
  the blanket-replacement defect this log recorded as a standing rule on 2026-08-03, alive in a
  live file for four days. Fixed. **`COUNCIL.md:66` carries the identical misattribution**, and
  `:68` still places the digest classifier "in `src/classify.py`" when `src/models.py:32` defines
  `DIGEST_CLASSIFIER_MODEL` and `src/classify.py:58` imports it — the same locution escalated on
  2026-08-04. Not this seat's file; escalated again, now four days open.
- **The snapshot-anchor convention became a program, and it does not cover the notes agents
  read.** `scripts/check_currency.py` (`fb1c04e`, 2026-08-06) parses `Audited against <sha>`,
  verifies the sha is an ancestor of HEAD, and lists every commit touching the note's declared
  paths since. Its `TRACKED` map holds **five** notes; **thirteen** vault notes carry an anchor.
  The nine seat notes are unguarded — exactly where this session found three days of missing
  rules. And `grep -rn check_currency .github/workflows/` returns **nothing**, where
  `check_models.py` and `check_marks.py` are both wired. Running it today: 8 claims checked,
  6 failed. [[Workflow Threads]] B5.
- **Graph measurements re-run rather than restated.** `build_graph --dry-run` at `7c08dcf`:
  117 notes, 231 edges, 0 orphans, **7 WARNs** and **7 files awaiting a managed block**, against
  the 4 and 11 [[Agent Registry]] had carried since 2026-08-04. The `Project Machinery` broken
  link is confirmed closed. Three new WARNs are seat notes crossing the four-link cap as their
  adopted-rules sections grew, which retires the 2026-07-31 rule that any WARN naming a per-agent
  note is drift.
- **Why the managed-block run keeps not happening, stated structurally.** `build_graph` is
  whole-vault with no path filter, and four of the seven pending files —
  `BOUNDED_CHANGE_PROTOCOL.md`, `prompts/carrying_span_rule.md`,
  `lit-review/BIBLIOGRAPHY_TEMPLATE.md` and any future `think-tank/` file — sit outside the
  archivist's self-merge authority (`analytics/`, `agents/`, `moc/`, `HANDOFF.md`). The run can
  never land under that authority. Carried across four sessions as a preference; recorded now as
  a structural fact. [[Workflow Threads]] C12.
- **Orphan check: four true orphans, and seventeen branches with no merge-base at all.** Across
  65 remote heads, `git merge-base --is-ancestor <tip> origin/main` fails for four:
  `chore/operator-marks-2026-07-27` (17 operator ledger marks, eleven days unmerged — F1
  unchanged) and the three `claude/sweet-mccarthy-*` records ruled non-canonical on 2026-08-01
  (F3 unchanged). **Seventeen further branches share no common ancestor with `main`** —
  `git merge-base origin/main origin/fix/notable-line-integrity` is empty, `main` has five root
  commits with the oldest at 2026-07-22, and those branches root at 2026-06-08. They predate a
  history rewrite; ancestry cannot say whether they hold anything unrecovered, and this log does
  not assert either way. New: [[Workflow Threads]] F4.
- **Everything the council committed in the audit window landed.** `council/2026-08-06`,
  `council/2026-08-06-postscript`, `council/register-2026-08-06`,
  `council/threads-2026-08-06-source-audit` and `council/2026-08-07` are all ancestors of
  `origin/main`, which discharges the chairman's 2026-08-06 warning that A8 existed only off
  `main`. No new orphan was created between 2026-08-04 and today.
- **Post-merge addendum, found by re-running the guard against `main` at `3d474e0`.**
  `check_currency.py` reports an audit session's own landing commit as staleness. A session anchors
  its notes to the commit it audited — necessarily the one before its own — and landing the change
  set then touches those notes' declared paths, so `agents/Project Change Log.md` and
  `agents/Workflow Threads.md` each read *"1 commit(s) … since `7c08dcf`"*, that commit being
  `8a40a4a`, the audit itself. The anchors were **not** chased: bumping them reproduces the result
  on the next commit, and the loop is the finding. Recorded so a future reader does not mistake a
  self-referential STALE line for drift, and folded into [[Workflow Threads]] B5 as its third gap.
- **The merged branch `vault/archivist-2026-08-07` could not be deleted from origin.**
  `git push origin :refs/heads/vault/archivist-2026-08-07` returns *"fatal: the remote end hung up
  unexpectedly"* on three attempts through this environment's proxy. It is **not** an orphan —
  `git merge-base --is-ancestor 8a40a4a origin/main` succeeds — but it will show in a branch listing
  until deleted by hand. Stated rather than left for the next orphan check to re-derive.
- **Clean, and said plainly.** `scripts/check_models.py` exits 0 over all twelve model-bearing
  cards; `node tools/isds-workflow-3d/validate.mjs` exits 0 at 30 cards / 9 chips / 44 edges with
  zero `Jack` tokens; no live statement anywhere in the repository still names Fable 5 — every
  remaining occurrence is dated history, which is what the standing rule requires; and the site
  isolation check holds, with zero occurrences of any vault note name under `docs/` and the two
  `obsidian-archivist` hits being the chart's `.claude/agents/` evidence tooltips, by design.

## 2026-08-06

- **The memos credited Kim with an analysis she expressly declines, in eleven places.** `c02773a`,
  `9efafb0`, `373cce6` on `fix/ring3-dimension`. Kim *names* the proportionality question at her
  Part III.B.2 and states the article "does not intend to analyse how the concept of
  proportionality should be implied in balancing the rights of investors and public interests."
  Her load-bearing argument is evidentiary — the counterfactual an investor cannot establish.
  Corrected at `lit-review/kim-memo.md:41` (correction note), `:42`, `:49`, `:52`, `:56`, `:62`,
  `:92`, `:186`; `lit-review/ferguson-memo.md:267`; `METHODOLOGY.md:21`;
  `STATE_OF_THE_ANSWER.md:8`. **The remedy is promote-and-demote, never assert-absence** — she
  does discuss proportionality, and writing that she does not would be the same error mirrored.
  The correction imports nothing: `kim-memo.md:36` already called the evidentiary argument "the
  single strongest piece of analysis in her article" twenty lines before `:56` crowned
  proportionality. Two superlatives, same article. A sweep of `agents/`, `moc/`, `prompts/`,
  `.claude/agents/`, `views/`, `think-tank/`, `working/` returns **one** proportionality hit and
  it is correct (`working/10-authorities.original.txt:21`, Kingsbury & Schill), so **no agent
  prompt, definition, registry entry or flowchart card inherited the ranking** and no vault
  cascade was needed.
- **Kim's footnote 23 written in — a fifth reason the project never carried.** A remedy mismatch:
  the investor wants the disclosure stopped; an investment tribunal's ordinary remedy is
  compensation. A selection effect, not a merits prediction — it explains why the case is never
  filed. It predicts the distribution already in the repo: every disclosure case in the Kim memo's
  bibliography (InterMune T-73/13 R, AbbVie T-44/13, PTC Therapeutics C-175/18 P, Vanda D.D.C.)
  was brought in a **court** to stop disclosure, not in arbitration to be paid for it. Four for
  four. Recorded **operator-supplied**: Kim's article is unreachable from this project's tooling
  (UIC serves the landing page, returns 403/202 on every full-text endpoint), so the council
  verified nothing about her text and must not be cited as having done so.
- **The retired Ring 3 formulation survived `ae1f04b` in four places; all four closed at `373cce6`.**
  `prompts/research_analyst.txt:18` is the one that mattered — the fix had replaced the tail and
  left the head, so the sentence asserted **both** definitions and did not parse, in the prompt of
  the seat the project calls its deepest thinker. Also `METHODOLOGY.md:26` (the defining sentence,
  while its own heading said Dimension), `working/02c-framework-rings.original.txt:7` (retired
  definition as a heading, plus a claim false of two of three seeds), and
  `working/one-pagers/philip-morris-v-australia.md:18`, `:22`.
- **The ruling survived a falsification attempt on the project's own seed case.** In *Philip Morris
  Asia v. Australia* four threshold questions were separately adjudicated and exactly one disposed:
  control under Art. 1(e) (¶509), admission (¶523), temporal scope (¶534), abuse of rights (¶588).
  **Corrections to how this was first stated, both material:** ¶509 went against the **Claimant**,
  on the Claimant's own argument that continuous control since 2001 "eliminates every objection
  raised by the Respondent" (¶186) — not against the State; and Australia lost exactly **one**
  objection outright (¶523), because ratione temporis and abuse of rights are two limbs of a single
  objection (¶¶9, 184) and ¶534 finds jurisdiction "without prejudice to its later finding on abuse
  of rights". **The finding that matters most is the fifth question.** Australia's Third Objection —
  "that neither the shares in PML nor PML's assets constitute investments for the purposes of the
  Treaty" (¶184) — was raised and **never decided**. That is this project's own central question,
  put to a tribunal in terms and left unanswered; the phrase occurs exactly once in the award. A
  disposition-keyed Ring 3 is **blind by construction** to raised-and-never-reached questions,
  because a question never answered can never dispose of anything. That is stronger vindication of
  the dimension ruling than any count.
- **Published counts were wrong on the live site for one day.** `9bd112e` published "seven of the
  fourteen items" (`base.html.j2`, 16 pages) and "347 candidates" (`index.html.j2`, 19 pages).
  Measured from the committed archive: 14 article files, **13 distinct URLs**;
  `https://www.italaw.com/cases/12153` appears in both the 06-09 and 06-10 runs. **Not a dedup
  bug** — `8e1cc48` ("chore: reset seen-state for final full-digest send") emptied
  `state/seen.json`, so `is_seen()` had nothing to match; `src/state.py` is correct and untouched.
  The defect is that the classifier returned **contradictory verdicts on identical input**: 32 with
  ring `judicial_or_regulatory_measure` on 06-09, 28 with no rings on 06-10, same URL and same
  source text. The duplicate therefore lands on **both sides** of the ring split and cannot be
  assigned to either without arbitrarily preferring one verdict. Accurate statement: **thirteen
  distinct items; twelve carry a single verdict, six with a ring and six with none; the thirteenth
  was screened twice and classified contradictorily.** "347" is the sum of per-run `screened`
  across a window containing two manual state resets — 347 **screenings**. Corrected at `9efafb0`.
  `tests/test_site_claims.py` needed no change: runs/screened/matches/surfaced are counts of runs,
  screenings and entries, and all four remain correct; the defect was the prose labelling them.
- **The wrong Kim pincite was published for thirteen days, and this log never recorded it.**
  "15 J. Marshall Rev. Intell. Prop. L. **999** (2016)" stood in `METHODOLOGY.md` — the memo
  addressed to Dr. Benavides — and in the generated `docs/methodology.html` on the public site from
  `a819266` (2026-06-16) to `a208f53` (2026-06-29); also in `STATE_OF_THE_ANSWER.md` and
  `analytics/insights.jsonl` at `2bb5bad`. **228 is and always was correct** and reads correctly
  today; nothing is to be "fixed" to 999. One clean negative: the email channel never carried it,
  `RECIPIENTS` in `src/config.py` having been narrowed before the error was introduced. Recorded
  because this log's rule is that every material change is dated and commit-cited, and a
  thirteen-day publication of a wrong citation in the professor's own memo is material.
- **Three further defects closed at `373cce6`.** `kim-memo.md:102` was a "Backsourcing
  verification" block attesting that Kim's citations are accurate against the Eli Lilly Final Award
  of 16 March 2017 — which Kim, writing in 2016, could not have read; it verified pin cites to a
  document the cited author never saw, under the word "verification".
  `working/one-pagers/eli-lilly-v-canada.md:18` pinned the phrase *investments at issue in this
  arbitration* to ¶167; that phrase occurs nowhere in the award and ¶167 is the ratione temporis
  paragraph. `scripts/check_claims.py:31,143` said "fourteen facts" against a registry of thirteen
  (`len(REGISTRY) == 13`, verified).
- **Apotex caption corrected; metrics unmoved.** The holdout text describes ANDAs and the
  not-an-investor holding, which is *Apotex Inc. v. United States of America*, UNCT/10/2, 14 June
  2013 — not *Apotex Holdings* (ARB(AF)/12/1, 2014), the FDA import-alert case.
  `scripts/holdout_set.json`, `scripts/backtest_corpus.json`. Confusion matrix before and after:
  **TP=3 FP=0 FN=1 TN=16**.
- **Vault self-audit.** [[Agent Registry]] recorded the systems-designer / site-experience model
  defect as open for a full day after `c25ea64` closed it, while [[Claim Map]] C12 and
  [[Workflow Threads]] C7 both recorded it CLOSED — three notes, one fact, and the roster was the
  wrong one. It also asserted no definition had changed since `939deaa`, when `ae1f04b` rewrote the
  research question at `.claude/agents/council-chairman.md:31-32` — a contract change this vault's
  own maintenance rule required to move the registry in the same change set. `moc/Council.md` named
  six seats while linking "the nine agents". All corrected in place so the corrections stay legible.
- **Open and escalated, not closed.** `analytics/verification_ledger.jsonl` holds 58 entries and
  **none** touch Kim, Ferguson, Marshall or proportionality, while `moc/Evidence Ledger.md:3-4`
  tells a reader that what the project knows lives in that ledger. For the literature layer that
  describes an empty set.

## 2026-08-05

*Audited against `eac8ed9` (`main`, clean tree); paths: `prompts/`, `.claude/agents/`,
`agents/`, `moc/`, `fingerprint.yaml`, `src/`, `scripts/`, `tests/`, `templates/`,
`scripts/site_templates/`, `docs/`, `think-tank/`, `working/`, `lit-review/`, `analytics/`,
`state/`, `views/isds-workflow-3d/workflow.json`, `.github/workflows/`.*

- **The claim map gains the two rows the council was about to decide without.** [[Claim Map]]
  **C13** ("What Ring 3 *is*: a doctrinal dimension, or a disposition") and **C14** ("The
  holdout's composition, and the Apotex item's identity"), written as a continuity gate
  *before* the 2026-08-05 council ruled on either. C13 lists 15 files stating Ring 3 as a
  disposition and 12 stating it as a dimension, with the mixed paragraph at
  `METHODOLOGY.md:26` that currently states both. C14 lists 21 locations restating the
  holdout's composition, the Apotex item's two captions, and the guards that hold them.
  **In the working tree at `eac8ed9`, not committed**, per this log's rule about recording a
  change before it lands. Reasoning and both blast radii:
  `analytics/vault-sessions/2026-08-05.md`.
- **The largest Ring 3 surface in the project was found in a JavaScript string, and it is
  false under both candidate definitions.** `scripts/site_templates/base.html.j2:162` reads
  "the threshold on which **the seed cases were decided**" — plural, when only *Philip Morris*
  was so decided (`think-tank/methodology/ring3-reconciliation.md:16-22`). `base.html.j2` is
  inherited by all six page templates, so it renders on **sixteen** published pages
  (`docs/index.html:385`, `docs/methodology.html:260`, `docs/how-it-works.html:350`,
  `docs/backtest.html:603`, `docs/digests/index.html:450`, and eleven
  `docs/digests/<date>.html`). It is the exact sentence the 2026-06-29 correction (`8909390`)
  removed from `METHODOLOGY.md`; it survived because no prose sweep reaches a string inside a
  JS object literal in a base template. **`docs/` is generated — the fix is the template and a
  rebuild, and it belongs to [[site-experience]], not this seat.**
- **Three claim-map rows were stale, and one of them had been stale for a single day.**
  Corrected in place at `eac8ed9`, so the corrections stay legible:
  **C1 DIVERGENT → CLOSED** — the 20-vs-12 / 0.95-vs-0.92 split was closed at `7959777` on
  2026-08-04, the same day the row was written calling it open; `backtest_corpus.json` now
  carries 4 positives and **16** negatives and `docs/backtest.html` renders 20 cases, TN 16,
  accuracy 0.95. **C7 counts corrected** — the row said ten flowchart cards, ten definitions
  and twelve vault notes; measured, it is **twelve** model-bearing cards, **nine**
  `.claude/agents/*.md` and **nine** seat notes among thirteen `agents/*.md` files, and no
  file ever carried the number ten. **C12 open → CLOSED** — the row asked whether
  `scripts/check_models.py` (`c25ea64`) covers the two seats that declared no `model:` key;
  it does, and the guard was run to prove it.
- **Workflow thread C7 closes with it.** [[Workflow Threads]] C7 still described the two cards
  as reading "Model: Claude Fable 5" with no declaring definition. Closed and replaced with
  the constraint that survives it: `model:` selects a tier, so the version check rests on the
  vault note's ``**Model.** `…` `` line, which `scripts/check_models.py:63` matches by regex —
  reformatting those notes would silently remove a leg of a CI guard.
- **A third sense of "Ring 3" is in daily use and matches neither candidate definition.** The
  research layer carries a five-mechanism "Ring 3 taxonomy" — abuse-of-right/critical-date,
  administrative-review prerequisite, fork-in-the-road, MFN-forum-access, first-generation-BIT
  scope limitation — across 17 lines of `analytics/insights.jsonl`,
  `STATE_OF_THE_ANSWER.md:114-124`, `state/research_log.json:111`/`:171`/`:201`/`:211`, and
  `analytics/optimization-log.md:34`. **None of the four newer mechanisms appears in
  `fingerprint.yaml:81-102`.** Escalated to Emory rather than reconciled by this seat:
  `analytics/vault-sessions/2026-08-05.md`, Part F.
- **Recorded for the systems designer, outside this seat's paths.**
  `scripts/check_claims.py:31` and `:143` say the tool "checks fourteen facts"; the registry
  holds **13** and the tool prints 13 — a fourteenth was retired in place at `:246-263` and
  the prose was not updated. And `.github/workflows/claims-consistency.yml` lists
  `scripts/check_claims.py` and `tests/test_check_claims.py` in its **pull_request** paths
  (`:30-31`) but not its **push** paths (`:36-47`), so a direct push to `main` editing only
  the guard does not re-run the guard.

## 2026-08-04

*Audited against `b76f6c3`; paths: `agents/`, `.claude/agents/`, `prompts/`,
`src/models.py`, `src/source_health.py`, `views/isds-workflow-3d/workflow.json`,
`HANDOFF.md`, `analytics/`, and every remote branch tip.*

- **A claim map enters the vault, and it exists because eight contradictions were one fact
  stated twice.** [[Claim Map]] — twelve rows, one per factual claim the project makes about
  itself, each listing every file that states it, what each currently says at `file:line`,
  and the twin list a fix must change in the same change set. Written during the council
  session on external reviewer feedback of 2026-08-04; the session's reasoning and the
  item-by-item remit analysis are at `analytics/vault-sessions/2026-08-04-council.md`.
  **Both files are in the working tree at `c9050e6` and not yet committed**, per this log's
  rule about recording a change before it lands. The map's own anchor is `c9050e6`. Rows
  C1, C2, C5, C6, C7 and C8 are recorded DIVERGENT against files on `main` today; C3 and
  C12 restate drift this log already carries under **Open drift**.
- **A fourth false claim found in the 2026-08-03 entry below, and it is not corrected here.**
  `agents/obsidian-archivist.md:237-238` cites this note for "Escalated 2026-08-03 by the
  deliverable-drift sweep". **No such section exists in this file**, and no commit anywhere
  carries the sweep's findings — `grep -rn "deliverable-drift" agents/ analytics/` returns
  only the two lines inside `agents/obsidian-archivist.md` itself. The 2026-08-04 currency
  audit tested three of that entry's claims and stopped short of this one. Escalated rather
  than tidied: `analytics/vault-sessions/2026-08-04-council.md`, §1.3.

- **The Carrying-Span Rule is implemented — a rule that failed in prose now has an artifact
  that fails.** The chain, in the order the record establishes it: three bibliography entries
  cited sources for propositions those sources do not contain (*Vanda*, H&H's trade-secret
  use, Bonnitcha's subject-matter use; corrected entries at `5b51cd9`, merged `42374f8`) →
  **R1 found the rule that already existed COVERED them and was not applied**, overturning
  the chairman's own scope-defect framing, so this is a discipline failure and writing the
  rule again would not fix it → **R5 found rules bind here only when attached to an artifact
  that fails**, with the officer's correction that the remedy is enforcement *and* a carrier
  → the rule now has both. `prompts/carrying_span_rule.md` (R3 as amended, not the Part 3 §1
  draft); `lit-review/BIBLIOGRAPHY_TEMPLATE.md`; `scripts/check_marks.py` with
  `tests/test_check_marks.py`; `.github/workflows/lit-review.yml`. Three definitions in
  `.claude/agents/` gained one canonical-training clause each, and the officer's
  self-training mandate stopped enumerating a stale five patterns and now points at this
  vault's taxonomy table. **On branch `feat/carrying-span-rule`, PR #52 — not on `main` at
  the time of writing**, per this log's own rule about recording a change before it lands.
- **What that enforcement establishes, and what it does not.** `scripts/check_marks.py`
  implements R5 tiers 2, 3 and 5, but **coverage is conditional and its module docstring is
  the single authority on what it checks**; the CLI reports what it actually *exercised* on
  a run, which is not what it implements. All 33 entries are in the legacy form, so the
  strict tiers currently run on nothing and the tool says so. It establishes entry **shape**
  only — never that a span exists in its source, and never that a span carries its
  proposition. Per R8 the rule is **adopted and unvalidated**; it becomes validated when
  `N changed / M screened` is reported, read the officer's way, where M > 0 with N = 0 is a
  positive detection of performance rather than evidence of clean work.
- **Taxonomy entry 24 — *amendment-stripping*.** A rule lifted from a session record in its
  pre-vetting draft form, carrying the adoption date and the word *binding* with every
  objection that conditioned adoption silently absent. Caught in vetting on the change set
  above, which was itself the instance. Standing guard at `prompts/carrying_span_rule.md:3-7`.
  Full entry in [[integrity-officer]].
- **The fetch relay — the architecture change the vault had not recorded.** A council session
  running in the scheduled cloud environment has no network egress of its own. The relay
  closes that: the session commits a small JSON request under `analytics/fetch-requests/`, the
  push fires a GitHub Actions runner that *does* have egress
  (`.github/workflows/fetch-relay.yml`), the runner fetches each URL through the project's own
  `polite_get` — same user agent, same robots evaluation, same per-domain interval — and
  commits back a reduction to `analytics/fetch-results/`: status, final URL, content-type,
  byte length, sha256, timestamp, and a capped excerpt. The document body never travels,
  because the repository is public and a commit is publication. `fe02f39`
  ("feat(relay): fetch relay for the network-less council session"), excerpt targeting in
  `7fbbabf`, on the flowchart as `relay-request` / `relay-answer` in `0e7d0f7`. It answered a
  standing research gap the day it landed.
- **Four method rules and six taxonomy entries adopted.** Relay method rules binding on every
  seat, and the chairman's quote-the-whole-line amendment (`51bb7a2`); fabrication taxonomy
  entries 18–23 plus entry 17 extended from mis-dated to mis-located (`51bb7a2`). All now in
  the seat notes; see [[Agent Registry]]'s adopted-rules table.
- **Vault: the 2026-08-03 archivist change set was found to have landed only in part.** Its
  own note's audit slice reached `main` through the conflict resolution of `8705f7a`; the
  `Project Machinery` note it recorded creating exists in no commit; and no 2026-08 content
  ever reached the chairman, analyst or integrity-officer notes. Consequence, measured rather
  than asserted: the taxonomy-recitation defect that change set reported closing recurred at
  `analytics/daily-research/2026-08-03.md:185` and `2026-08-04.md:535`. Corrected and landed
  2026-08-04; full statement in [[obsidian-archivist]], audit slice 2026-08-04.
- **`HANDOFF.md` — three false statements corrected.** The heavy tier read `claude-opus-4-8`
  at line 29 against `HEAVY_MODEL = "claude-opus-5"` in `src/models.py` and against its own
  line 163, the half of `939deaa` that was never applied; the digest classifier was placed
  "in `src/classify.py`" when `src/models.py` defines `DIGEST_CLASSIFIER_MODEL` and
  `src/classify.py:58` imports it; and the `italaw` row asserted in the present tense that the
  zero-streak guard flags it `DEGRADED`, when `state/source_health.json` records
  `zero_streak: 1` and `src/source_health.py:121-130` puts the earliest possible flag at
  2026-08-17.

## 2026-08-03

- **The fetch relay's two standing rules implemented, and their council record lost.** The
  session that adopted them wrote `analytics/council-sessions/2026-08-03-standing-rules.md`
  (887 lines) on a worktree branch as `3d31de8`. That commit was never pushed: it is not an
  ancestor of `origin/main`, no remote branch carries it, and `git cat-file -t 3d31de8` now
  returns "Not a valid object name". The rules themselves are in the code — `0091ade` ("a
  refused source can no longer report as healthy") and `fe02f39` — so the machinery is on
  `main` and its reasoning is not recoverable from git. Escalated 2026-08-03 as orphaned;
  recorded 2026-08-04 as lost.
- **Two special council sessions recorded and merged.** The deterministic pre-ledger
  verification system (`1109993`, `analytics/council-sessions/2026-08-03-verification-system.md`)
  and the carrying-span rule for the proposition problem (`56cbb75`,
  `analytics/council-sessions/2026-08-03-proposition-rule.md`). The second records its own
  rule as **adopted and unvalidated** against the session's base rate, and that qualification
  is carried into [[research-analyst]] rather than dropped.
- **Chairman and research analyst moved from Claude Fable 5 to Claude Opus 5.** Operator
  directive: the Fable 5 credit balance is exhausted, so both top seats move to Opus 5.
  Applied in `src/models.py` (`CHAIRMAN_MODEL` and `HEAVY_MODEL` now `claude-opus-5`), the
  two agent definitions' `model:` keys (`.claude/agents/council-chairman.md`,
  `.claude/agents/research-analyst.md`), the six flowchart cards in
  `views/isds-workflow-3d/workflow.json`, `COUNCIL.md`, `HANDOFF.md`, `METHODOLOGY.md`
  Part VIII, and this vault's registry and per-agent notes. The other seats are unchanged
  on Opus 4.8. The dated history below is left as written — the July 29 promotion to
  Fable 5 happened and stays recorded. **Two qualifications added 2026-08-04:** `939deaa`
  did *not* reach `HANDOFF.md:29`, which kept the old heavy-tier id for a day (fixed above);
  and it rewrote the two disputed flowchart cards from "Fable 5" to "Opus 5", which leaves
  the card-model defect intact while making it read as a legitimate assignment.
- **First live run of the silent-decay source-health guard.** `state/source_health.json` now
  exists with per-source streaks; `digests/2026-08-03_ISDS-Thematic-Watch/meta.json` is the
  first archived run to carry them. `health_warnings` is `[]`, which is a cold-start artefact
  and not a statement of source health — no source can reach the three-run threshold before
  2026-08-17. Closes the "not yet exercised" state carried in [[Workflow Threads]] B1 since
  2026-07-30.

## 2026-08-02

- **Fabrication taxonomy entries 12–14 adopted** — capability-as-corroboration, absolutized
  heuristic, silent class truncation — each anchored to a filed objection. `82692a2`,
  `analytics/daily-research/2026-08-02.md:198-200`.

## 2026-08-01

- **The vault's orphaned 07-31 work was caught by the council, not by the archivist.** The
  close-out's escalation 1 states it plainly: the archivist session's vault work existed only
  on `feat/methodology-source-council-sync` and "until then the vault's workflow memory is
  invisible to main" (`4d5c562`, `analytics/daily-research/2026-08-01.md:487`). Recovered
  2026-08-03 by PR #44 (`cb12a2d`).
- **Three cloud-run council records ruled non-canonical.** The scheduled runs of 2026-07-30,
  07-31 and 08-01 sit on `origin/claude/sweet-mccarthy-8mouy6`, `-i95s3k` and `-d5kgmw`. They
  ran `claude-sonnet-4-6` in seats assigned other models, so the close-out ruled them
  "preserved verbatim … as a non-canonical parallel artifact" and recommended archiving or
  deleting the branches so they cannot later be mistaken for canon
  (`analytics/daily-research/2026-08-01.md:452` and `:487`, `4d5c562`). Still unactioned.
- **Fabrication taxonomy entry 11 adopted** — status-as-record-artifact. `4d5c562`,
  `analytics/daily-research/2026-08-01.md:410`.

## 2026-07-31

- **PR #32 merged to main.** `e153ce3` ("Merge pull request #32 from
  jackemorywilliams-bit/feat/agent-operations — council record 2026-07-30 (Part 5 + pending
  close-out) + workflow chart on site/README"). It carries every 2026-07-30 and 2026-07-31
  entry below that is not separately attributed to PR #23 or PR #31.
- **The 2026-07-31 council session — first fully-seated delegated meeting.** Recorded
  incrementally in four commits rather than one, which is the point: `de7b0fc` (Part 1
  agenda + first-application tracker adopted), `e05f834` (Parts 2, 4, 5 verbatim + the
  systems researcher's two optimization-log corrections), `15c8131` (Part 3 vetting note —
  the spend checkpoint, taken *as* a commit), `f03a90e` (Part 6 rulings and close-out written
  in-session, with the full ripple into `STATE_OF_THE_ANSWER.md`, `analytics/insights.jsonl`,
  `state/research_log.json` seq 36, `analytics/council-log.md`, and
  `analytics/optimization-log.md`). Record: `analytics/daily-research/2026-07-31.md`.
- **China–France BIT (2007) escalation CLOSED at provision level.** Open 23 sessions, closed
  on Emory's own verified action — ledger claim `da33a30be92ab234`, `operator_verified`
  2026-07-27: the UNCTAD IIA Mapping records ISDS forum options of domestic courts / ICSID /
  UNCITRAL, a fork-in-the-road relationship, and no mapped administrative-review or
  domestic-litigation prerequisite. The gap marker
  `china-france-bit-2007-protocol-exhaustion` is RETIRED. Two ordinary residuals opened in
  its place (Protocol text; China–Switzerland forum relationship). `f03a90e`.
- **Huawei v. Sweden (ICSID ARB/22/2) — pendency converted from inference to docket fact.**
  ICSID's case-detail page lists Procedural Orders 1–8 only, no PO 9 and no award; latest
  development July 10, 2025 (costs replies); registered January 21, 2022, so the 2006 Rules
  govern by default. Both costs rounds slipped from PO 8's schedule. The proposed
  `huawei-arb-22-2-rules-vintage` marker was NOT opened — substantially answered in vetting
  by ICSID's own citation of "ICSID Arbitration Rule 37(2)" for 2024 events. `f03a90e`.
- **Integrity officer's vetting FLAGGED — four binding objections, eight hedges, all
  accepted.** `15c8131` (the note) and `f03a90e` (the rulings). The officer also disclosed
  that its own first-pass 403 would have produced a false binding objection against a correct
  finding, caught only by a positive control.
- **Instrument finding: `uncitral.un.org` gates on user agent.** A 403 from that host carries
  **no** information about resource existence — under a default curl UA every path returns a
  919-byte CloudFront 403 regardless of existence, while a browser UA returns 200 or a genuine
  404. The project's standing "403-blocked" characterizations for that host are access
  artifacts. Consequence: the `sps.pdf` two-paths item is CLOSED as an access artifact, and a
  bounded UA-controlled re-audit of the record's 403 items is queued to the analyst.
  `15c8131`, ruled `f03a90e`.
- **Fabrication taxonomy extended from six entries to ten** — tool-status-as-source-state,
  summarizer-render-as-full-access, selective-flag reporting, superseded-formulation
  restatement. The last of these became the chairman's delegation rule the same day.
  `15c8131`.
- **Systems researcher first seated.** Three-item queue fully discharged: the
  `scripts/source_analytics.py` same-window patch diagnosed, patched and tested but **not
  applied** (edits to `scripts/` are gated on Emory's sign-off); two optimization-log
  corrections applied (`e05f834`); one new dedup-checked proposal, a `Health` column in the
  receptivity report, status *proposed* (`f03a90e`).
- **First-application tracker ADOPTED.** Monthly cadence, analyst executes, next cycle late
  August 2026, against the officer-verified baseline of ICSID's manifest-lack-of-merit
  decisions table. Recorded in `analytics/optimization-log.md`; `de7b0fc`.
- **Workflow chart column id `jack` → `emory`, end to end.** 25 `wf-*-col-jack` class
  occurrences in the generated SVG, `"col": "jack"` on five manifest nodes, the
  `meta.columns` vocabulary, and the node id `jack-checks` — all renamed, with a fail-closed
  token guard so the internal name cannot come back. Raised by the site-experience owner
  review. `c06d8c8`.
- **How-it-works page brought to house standard — site-experience owner review.** Review of
  the workflow-chart integration shipped in `665b3e7`: architecture accepted, page surface
  fixed, and the operator-name check performed explicitly ("every on-chart label and tooltip
  says Emory"). `3f6a6f8`, merged `784bd01`.
- **The vault's managed blocks regenerated across `agents/` for the first time.** With the
  `807666f` scan-boundary fix in place, `scripts/build_graph.py` was run over the vault: 99
  notes in scope, 201 edges, 0 orphans, 33 files receiving their managed `Map:` block —
  including all twelve notes under `agents/`, which had carried none since the area was
  created. `.claude` is confirmed outside the scan boundary, so no agent definition was
  touched. Verified afterwards: two consecutive runs leave all 123 markdown files
  byte-identical, `scripts/check_site_sync.py` passes, and no managed markup appears anywhere
  under `docs/`.
- **HAZARD found by that run, and escalated: quoting the managed block's start marker in a
  note destroys the note.** `scripts/build_graph.py:195` matches from the **first** start
  marker in a file to the first following end marker, under `re.DOTALL`. A note that quotes
  the marker in prose therefore survives run 1 (which appends a real block at the end) and is
  gutted by run 2, which treats the prose marker as the opening delimiter. `agents/
  obsidian-archivist.md` — the one note that documents the convention — lost 92 lines this
  way and was restored from `689a9e7`. The prose no longer reproduces the delimiters, so the
  vault is safe today, but the guarantee the vault relies on ("a second run is
  byte-identical") is **conditional on no note ever quoting the start marker**, which is a
  fragile guarantee for a convention every archivist is expected to document. Machinery fix
  escalated, not done here.
- **METHODOLOGY Parts III and VIII revised — on the open PR #33, not yet merged.**
  `984f5eb` ("docs(methodology): close source + council gaps surgically"), branch
  `feat/methodology-source-council-sync`. Part III's live-source list gains the PCA press
  page and Bing News (eight fixed fingerprint-derived queries, deduplicated across queries)
  and adds both to the full-read tier. Part VIII now describes the real agent council rather
  than "predetermined stages": separately running agents on named models — chairman and
  research analyst on Claude Fable 5, remaining seats on Claude Opus 4.8 — convened daily by
  a chairman who directs but never writes any member's contribution, with a security officer
  whose objections bind what the editor may publish. Recorded here as pending, and it is the
  first professor-facing surface to state the council as it actually runs.

## 2026-07-30

- **Both drifts this log escalated were fixed the same day.** `807666f` ("fix: archivist's
  two escalated drifts — COUNCIL.md model row + build_graph scan boundary"): `COUNCIL.md`'s
  model table corrected to `claude-fable-5` for the research analyst (one-pager drafting
  stays Opus 4.8), and `.claude` added to `EXCLUDE_DIRS` in `scripts/build_graph.py` so the
  agent definitions can never receive an injected managed block. Suite 122 passed + 4
  xfailed. Verified 2026-07-31: `COUNCIL.md`'s "Model assignments" row now reads
  "Heavy-reasoning sub-agents (research analyst) | `claude-fable-5` (operator directive
  2026-07-29…)", and a `build_graph --dry-run` lists `.claude` among the excluded dirs with
  no agent definition in the planned edits.
- **Flowchart v3.0 — all nine subagents on the chart.** Every agent seat gained a card, and
  each role card's `target` is the vault training note for that seat, opened through
  `dv.app.workspace.openLinkText`. `21f0240`. Regenerated with the artifact machinery and
  manifest-derived guard counts in `0942d3f`.
- **One chart core, two surfaces.** The entire chart construction — geometry, port
  allocation, text wrapping, edge paths, SMIL dot timing, legend — extracted into a pure
  module (`tools/isds-workflow-3d/src/chart-core.mjs`) that feeds both the Obsidian renderer
  and a standalone SVG for the professor-facing site and the README, behind a fail-closed
  freshness guard. `6ab7c05`.
- **Silent-decay source-health guard merged — PR #23.** `8178f1f` (merge) carrying `e31e0c6`
  ("fix(sources): repair the collection layer and end silent source decay"), which added
  `src/source_health.py` plus `tests/test_source_health.py` and `tests/test_source_fixtures.py`.
  Per-source consecutive-zero-run tracking persisted in `state/source_health.json`; a source
  documented as ACTIVE that hits three consecutive zero runs is reported `DEGRADED (N zero
  runs)` in `meta.json`, the digest README and the digest header; an all-but-one-zero run
  raises `COLLECTION ANOMALY`. Nothing in it ever raises. *Correction to the operator's
  briefing: this reached main through PR #23, not PR #32.* The guard has not yet run live —
  `state/source_health.json` does not exist, and the newest archived run is
  `digests/2026-07-27_ISDS-Thematic-Watch`, whose `meta.json` carries a `source_health` table
  with no streak data. First live run: the next weekly cron, 2026-08-03
  (`.github/workflows/weekly.yml`, `cron: "0 13 * * 1"`).
- **Council roster completed — seven expert agent definitions.** Chairman, research
  analyst, integrity officer, analytics officer, systems researcher, research editor, and
  obsidian archivist became durable, invocable agents, each bound to its canonical prompt
  lineage, its operator-assigned model, and a standing self-training mandate. `16836d1`
  ("feat(agents): complete trained council roster — 7 expert agent definitions bound to
  their canonical prompts").
- **Workflow flowchart accepted and merged — PR #30.** Merge of
  `feat/isds-workflow-3d` into the main line, carrying the animated workflow flowchart, the
  Bing News source, the Google News retirement, and the analyst's move to Fable 5.
  `0788e12` ("Merge pull request #30 from jackemorywilliams-bit/feat/isds-workflow-3d").

## 2026-07-29

- **First durable project agent definitions — systems designer and site experience.**
  `.claude/agents/` was unignored for exactly this purpose, making agent definitions
  tracked project artifacts rather than local settings. `a852b80` (identical content
  committed as `1c885b2` on the flowchart branch).
- **Research analyst promoted to Claude Fable 5.** Operator directive: the researcher
  requires the most advanced capabilities available. `HEAVY_MODEL` moved from
  `claude-opus-4-8` to `claude-fable-5` in `src/models.py`, mirrored in `HANDOFF.md` and on
  the flowchart's analyst card. Chairman stays Fable 5; editor and utility roles stay Opus
  4.8; the digest classifier is unchanged on Haiku. `4f8f981`.
- **Bing News in, Google News retired, press sources removed.** `bing_news` added as an
  approved lane with live-verified robots permission and eight fingerprint-derived queries;
  `google_news_rss` retired everywhere (source, registry, spec, HANDOFF, PLAN, README,
  METHODOLOGY, site); the Independent/Standard `press_business` sources removed after the
  operator's scope ruling that only presentation-approved lanes integrate. `b7d0925`.
- **Flowchart revisions v2.1 through v2.6.** v2.1, operator's seven revisions including
  "Emory, not Jack" enforced by the validator (`b7d0925`); v2.2, box-specific one-liners and
  named models on every agent card (`e4a0476`); v2.3, "Emory's ___" one-liners and the daily
  meeting on Fable 5 (`f3c3489`); v2.4, six gap-closing edges to meet the operator's
  "interconnected" standard (`21f3d16`); v2.5, port-routed arrows and the insight-cap
  correction (`03e5466`); v2.6, direction-true colors — council output purple, machine input
  blue (`d7f8f5c`).

## 2026-07-28

- **Workflow flowchart v2.** Plain language throughout, all sources plus the council and
  the deliverables represented, purpose-colored arrows. `cc1d556`.

## 2026-07-27

- **3D engine stripped; rebuilt as an animated swimlane flowchart.** A breaking change made
  on the council's audit verdict. `8a36d31`.
- **Deterministic 3D workflow view first shipped** (`dv.view` plus 3d-force-graph, fixed
  layout), then rescaled and reframed on council review. `bab8e23`, `c8a2587`, `7c5f3a3`.

## 2026-07-21

- **Vault graph frozen.** Dual-view topology applied, aliases and numbered hubs settled.
  `80ad250` ("feat(graph): final pass — apply dual-view topology, aliases, numbered hubs,
  freeze").
  > **ORPHANED-COMMIT CITATION, annotated 2026-08-25 — the entry stands, the citation does
  > not.** `git cat-file -e 80ad250^{commit}` fails; `git log --all` finds no commit carrying
  > that message; the only commits dated 2026-07-21 in the complete 804-commit history are
  > `7723f98` (daily council meeting) and `433f0a5` (sent marker). `80ad250` was never pushed.
  > **The work itself did land** — `moc/` and `scripts/build_graph.py` are present and the
  > 2026-07-18 entry's `b87c838` resolves — so what is unrecoverable is which commit performed
  > the freeze, not whether it happened. The original wording is left exactly as written,
  > per the vault's supersede-never-overwrite convention. Taxonomy entry routed from
  > `analytics/daily-research/2026-08-25.md:1375`.

## 2026-07-18

- **The vault's mapping machinery created.** `scripts/build_graph.py` plus the curated
  `moc/` hubs — hub-and-spoke, managed blocks, idempotent. `b87c838`.

## Open drift

Nothing here is a to-do list for an agent: these are discrepancies between two repository
artifacts that only Emory can settle. Threads with a named agent owner live in
[[Workflow Threads]].

- ✔ **CLOSED at `c25ea64` (2026-08-05); struck here 2026-08-08, three days late.** *Two
  flowchart cards assert a model no configuration file carries.* All nine `.claude/agents/*.md`
  declare `model: opus`, both cards read "Model: Claude Opus 5", and `scripts/check_models.py`
  — re-run 2026-08-08, exit 0 over twelve cards — fails the build on card/definition/vault-note
  drift. **This is the fourth place that carried this closed defect as open**, after
  [[Agent Registry]] (corrected 08-06), [[systems-designer]] (corrected 08-06) and
  [[site-experience]] (corrected 08-04). The entry is struck rather than deleted because *how
  long one fact took to die in four places* is the record's most useful datum about itself.
- **NEW 2026-08-08 — a seat definition binds a constraint the repository has disproved.**
  `.claude/agents/systems-designer.md:17` binds that seat to "the **zero-cost** constraint".
  A code reading on 2026-08-08 established that the below-cutoff tail is model-classified in
  production, and `README.md:3-9` was corrected the same day to "low-cost, roughly cents per
  run, not free". Resolution is Emory's because it is a contract edit: either strike the word
  from the definition, or replace it with the cost bound the project actually intends. The
  vault note [[systems-designer]] is corrected and carries the escalation; the definition is
  untouched.
- **`build_graph`'s block replacement spans a prose-quoted start marker.**
  `scripts/build_graph.py:195` anchors to the first start marker in the file rather than the
  managed one, so any note quoting that marker is gutted on the second run. Demonstrated and
  contained on 2026-07-31 (see the entry above); the vault is safe only because no note now
  quotes it. Narrow fixes, any one of which closes it: anchor to the **last** start marker,
  skip markers inside code spans and fences (`_CODE_FENCE` is already compiled in the
  module), or fail loudly on a duplicate start marker instead of silently spanning it. Wants
  a regression test with a note that quotes the marker. Machinery work — [[systems-designer]]
  on Emory's go-ahead. **Re-verified 2026-08-04: still open.**
- **Seventeen of Emory's own verification marks have never reached `main`.** Raised
  2026-08-04. `origin/chore/operator-marks-2026-07-27` ("chore(ledger): operator
  chat-verification sweep — 37/40 verified, Hela Schwarz characterization rejected and
  corrected", `6f9e1da`, dated 2026-07-27) is not an ancestor of `origin/main`. Its
  `analytics/verification_ledger.jsonl` holds **38** operator marks and 40 claims; `main`'s
  holds **21** marks (`8891c21`) and 37 claims. The 17 missing marks include the `--rejected`
  mark on `7dd2f272f130f859` (the *Hela Schwarz* framing) and the `--verified` mark on
  `5c25faf36673d6f3` (China–Germany BIT Art. 1(d) against the official treaty text) — both of
  which `HANDOFF.md:147-152` still lists as "awaiting your CLI mark", true against `main`'s
  ledger and false against the work Emory actually did. Not merged by this seat: the ledger is
  operator-owned, and its integrity is the project's foundation. Emory's call.
- **The chart's `quality-bar` card is now wrong twice — about a file, and about the
  behaviour.** (1) Its evidence reads `src/config.py: threshold 40 / floor 25`; the threshold
  lives at `fingerprint.yaml:10` (`threshold: 40`). Raised 2026-08-03, re-verified 2026-08-04
  and **2026-08-08**. (2) **New 2026-08-08:** its `desc` reads "Near-misses (25+) **may fill a
  quiet week**, always labeled as leads" and its `meta` "Emory's fixed rule — 40 pass, 25
  floor". The fill is suspended by default as of this date. **Both defects must be fixed in the
  same manifest edit**, or the second fix will look like the whole fix. The card is one of the
  eight statements listed at [[Claim Map]] **C15**. [[systems-designer]] regenerates from the
  manifest; not hand-edited.
- **`views/isds-workflow-3d/view.js` has no freshness guard** where the generated SVG has a
  fail-closed one. Raised 2026-08-03, re-verified 2026-08-04. [[systems-designer]].

### Closed

- **`COUNCIL.md` model table stale** — raised 2026-07-30, **fixed the same day by `807666f`**.
- **`build_graph.py` would write managed blocks into the agent definitions** — raised
  2026-07-30 after `a852b80` unignored `.claude/agents/`, **fixed the same day by `807666f`**
  (`.claude` added to `EXCLUDE_DIRS`). With the hazard gone, `scripts/build_graph.py` was run
  on 2026-07-31 and the `agents/` notes now carry their managed `Map:` blocks like every
  other spoke.

<!-- graph:auto start -->
Map: [[Council]]
<!-- graph:auto end -->
