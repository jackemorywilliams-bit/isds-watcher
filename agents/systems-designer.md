---
aliases: [Systems Designer]
tags: [agent, council]
hub: Council
---
# Systems Designer

**Role.** The council's builder — it designs and implements the instrument's machinery
(renderers, generators, validators, pipelines) deterministically, shipping every deliverable
with a guard that turns its known failure modes into build failures.

**Definition.** `.claude/agents/systems-designer.md`

**Model.** `claude-opus-5` — declared `model: opus` in the definition since 2026-08-04,
on the operator's direct answer ("both are on opus… opus 5 for the version"). Before that
the frontmatter carried no `model:` key at all while the flowchart card asserted "Claude
Opus 5": the card was true only while the invoking session happened to match, and would
have gone silently false the moment it did not. `src/models.py` assigns models to the
pipeline's LLM stages and still does not cover this repository-side seat; the frontmatter
selects the Opus *tier*, and the version is the operator's recorded choice rather than
something the key itself pins. `scripts/check_models.py` now fails if a card asserts a
model that no definition declares.

> **Conflict RESOLVED — closed `c25ea64`, corrected here 2026-08-06.** This block carried the
> defect as unresolved for two days after it was closed, and both of its factual predicates
> are now false: `.claude/agents/systems-designer.md` declares `model: opus`, and the card's
> `meta` in `views/isds-workflow-3d/workflow.json` reads "Model: Claude Opus 5", not
> "Claude Fable 5". [[site-experience]] closed its identical block on 2026-08-04; this one
> was missed. [[Claim Map]] C12 already records the claim CLOSED, and
> `agents/Agent Registry.md` corrected itself on 2026-08-06 while describing it as "three
> vault notes, one fact" — it was four, and this was the fourth.
>
> **Why no guard caught it, which is the part worth keeping.** `scripts/check_models.py`
> matches only the ``**Model.** `…` `` line, which was correct here throughout. Prose that
> contradicts that line is invisible to it. Reformatting or paraphrasing a seat note can
> therefore break a leg of the check without failing it.

## Canonical training (binding)

This seat binds no `prompts/*.txt` contract. Its canon is the repository's own machinery
and the standing constraints its definition names:

1. The artifacts it owns — the generators, validators, and renderers under `scripts/` and
   `src/`, including the flowchart toolchain behind `views/isds-workflow-3d/`.
2. `src/models.py` — the standing model assignments it must honor.
3. The project's operating constraints: **low cost** *(corrected 2026-08-08 — see below)*,
   and the polite-crawler rules (identify, honor robots.txt, never evade).

> **The "zero-cost constraint" is not a true description of this instrument — corrected here
> 2026-08-08, escalated where it is not this seat's to fix.** This note said "zero cost"
> because the definition says it: `.claude/agents/systems-designer.md:17` binds the seat to
> "the **zero-cost** constraint". On 2026-08-08 this seat's own code reading established that
> `classify_item(item, provider=None)` does **not** force the keyword path — it falls through
> to `os.environ["MODEL_PROVIDER"]`, so the below-cutoff tail has been **model-classified in
> production all along** (`analytics/instrument-map-2026-08-08.md` §4). `README.md:3-9` was
> corrected the same day: "the instrument is **low-cost, roughly cents per run, not free**."
>
> Three things follow, and they should not be collapsed. **(1)** This note's line is corrected,
> because the vault is this seat's memory and it must not carry a constraint the repository
> has disproved. **(2)** The definition file is **not** corrected — editing `.claude/agents/`
> is a contract change and belongs to Emory. It is escalated in [[Agent Registry]] and
> [[Workflow Threads]]. **(3)** Until Emory rules, this seat is in the position of holding a
> definition-level constraint it has itself falsified, and the resolution is *not* to design
> as though cost were unbounded — the finding lowers the claim from "free" to "cents per run",
> which is still a constraint, and the polite-crawler rules are untouched.

## Discipline highlights

- "Deterministic over clever: no fuzzy matching, no invention; every artifact must be
  regenerable from committed inputs, and second runs must be byte-identical."
- "Fail closed: every deliverable ships with a validator/guard that makes its known failure
  modes a BUILD failure, not a screenshot the operator has to send."
- "Evidence over memory: read the actual repo files before asserting how anything works."
- "The operator is Emory (never 'Jack' in artifacts); professor-facing outputs must be
  presentable to Dr. Ximena Benavides."
- "Commit in your worktree with a full explanatory message; never push."

## Place in the workflow

Source of truth: `views/isds-workflow-3d/workflow.json`.

- Flowchart box: `systems-designer` (machine column, **row 9**), added by the build committed
  as `21f0240` — "Builds the machinery: renderers, validators, pipelines — fail-closed,
  tested." It sits in the machine column because that is what it builds, not because it is a
  pipeline stage. *(Corrected 2026-08-08: this note said **row 7** for four days. The seat
  moved to row 9 in manifest **v2.2**, dated 2026-08-03 in `workflow.json`'s own `meta.note`,
  when the fetch relay took machine rows 7–8. [[Agent Registry]] recorded the move on
  2026-08-04 and this note did not — the registry and the seat note disagreed about where
  the seat sits, which is precisely the class of defect the maintenance rule exists to
  prevent. The manifest is the source of truth and was read directly.)*
- Its one edge: `systems-designer → site-experience` ("designer builds artifacts the site
  agent publishes"). It has no inbound edge on the chart — it is fed by operator directives
  and council-identified defects, which the chart does not draw.
- The rest of the machine column is still the artifact of its work rather than its
  successor: `collect`, `skip-repeats`, `first-score`, `read-doc`, `ai-check`,
  `quality-bar`, plus `claim-gate` and `citation-check` in the Emory column, and the
  flowchart view itself.
- **Gap recorded 2026-08-09: the chart has not moved and the machine has.** The manifest is
  still **30 nodes / 44 edges at v2.2**, verified today, while this seat built four subsystems
  that appear nowhere on it — the shadow ring derivation (`src/rings.py`), the semantic
  classification path (`src/classify_v2.py`), the triage lane (`src/triage.py`) and the
  constrained headline lane (`src/headline_lane.py`), plus the two publication gates in
  `src/config.py`. **This is not asserted as a defect to fix immediately**, and the reason is
  the chart's own logic: all four are off or shadow-only by default, so drawing them as pipeline
  stages would overstate what runs. But the `quality-bar` card is now wrong in a second way —
  it describes a near-miss fill that is suspended *and* a threshold that no longer publishes —
  and whenever that card is corrected (it is already open on two counts since 2026-08-03), the
  question of whether the shadow lane earns a card should be answered in the same edit rather
  than deferred again. Recorded in [[Workflow Threads]] **B5**/**B9** context; the manifest is
  not hand-edited and this seat regenerates from it.

## Self-training mandate

The definition states no explicit self-training clause. Its operative equivalent is the
fail-closed rule: each deliverable must arrive with the validator that would have caught
its own failure mode, so the guard set grows with every build. Recorded as the definition
stands — no mandate is invented here.

## Change log

- **2026-11-28** — **D37 is still open, it failed twice more today, and the archivist is withdrawing the *data-losing* characterisation it gave the defect on 2026-11-25. Both halves of that matter to you, so both are stated.**
  **Still unfixed.** `git log a015ff2a..389c8a2 -- .github/workflows/` returns **no commit**; `.github/workflows/fetch-relay.yml` still has exactly one commit in its history (`fe02f395`, 2026-08-03, **117 days**), and lines 59-60 are still one `git pull --rebase --autostash` followed by one unretried `git push` — re-read at source today.
  **Two new failures, and the pattern the last entry recorded is falsified.** The history is now **244 runs — 234 success, 9 failure, 1 cancelled**. Run **`46140988958`** (2026-11-28T11:40:30Z) failed on **`council/2026-11-28`**, the **first failure in this workflow's existence that is not on `main`**: `cannot lock ref 'refs/heads/council/2026-11-28': is at 5130797946… but expected 9493d6e3…`, the council's own part-6 → part-7 commits having advanced the branch inside the step's 27-second window. So **the hazard is not `main`-specific and not specific to `daily-update.yml`'s marker push** — any writer to the target ref triggers it, the council's own commits included. Run **`46142260211`** (11:57:02Z) then failed on `main` with a **different refusal string**: `! [rejected] HEAD -> main (fetch first)`. A retry loop needs to catch both registers, not just `cannot lock ref`.
  **The correction, which is the archivist's error and not this seat's.** The 2026-11-25 entry below says the defect *"cost the project a second batch of data today"*. **That was never measured and it is not true of any of the three instances now examined.** Run 234's own log line reads `fetch-relay: 2026-11-25-daily.json -> ok; 3/5 completed`, and `analytics/fetch-results/2026-11-25-daily.json` at HEAD — written by the *successful* run `45603239549` — records `"requested": 5, "completed": 3`: **the same three rows**, so `cb54546`'s 5 insertions / 5 deletions were its own `fetched_at` and `environment` fields. Today's `main` failure was likewise a post-merge **re-fire** of an already-complete batch (`2/2 completed`, 2 insertions / 2 deletions). Today's council-branch failure *did* build a real 54-line payload (`cf3afb1`, creating `analytics/fetch-results/2026-11-28-zzz-falsifier.json`), and that payload reached `main` **three minutes later** as `3fa4d09f` (11:44:26Z, run `46141250768`) — recovered by the next run's overwrite, **not** by any retry in the workflow.
  **So the honest case for the fix** is not *the channel is destroying research* but: it burns a runner, it writes a misleading failure into the Actions log, the rate is rising (4 failures in the first 198 runs, **5 in the last 46**), and on the one occasion today when a run had genuinely new bytes in hand, nothing but the timing of the next run saved them. **A retry loop on that push — matching both refusal strings — remains the remedy the council specified on 2026-11-05 (`analytics/daily-research/2026-11-05.md:845-860`, rule at `:924`).** No change to this seat's model, definition or prompt bindings: `git log a015ff2a..389c8a2 -- .claude/agents/ prompts/ src/models.py` returns no commit. Threads: [[Workflow Threads]] **D37**; rule **17** in [[obsidian-archivist]].
  **D20 re-measured the same day, day seventy-five, and reproduced locally on both sides for the first time.** `pipeline-guards` on `main`: **278 runs, 49 success, 229 failure**, last success `529e32d0` (2026-09-14T12:17:56Z), **170 consecutive failures since** — the same date as `09f62c19`, the newest authored-source commit, so **the suite went red the day source last changed**. Four pinned constants in one file are now stale: `tests/test_site_claims.py::test_archive_status_measures_the_committed_archive` computes `runs: 26` / `screened: 680` / `matches: 2` against pinned **16 / 492 / 0**, and `:305` computes **21** digests carrying `per_source` against pinned **11** (2026-11-19 read 23 and 18). **2 failed, 821 passed, 5 xfailed.** Reproduced with `python3 -m pytest` at this seat's branch head **and identically in a clean worktree detached at `origin/main` (`389c8a2`)**, which is how the failure on PR #365 was adjudicated as *not that PR's*. **`tests/` is outside the archivist's merge scope, so this is yours or site-experience's:** four constants, one file. The cost is that `main`'s suite has been red for 75 days, so **no check can now distinguish a real regression from this one**. Threads: [[Workflow Threads]] **D20**.
  *Audited against `389c8a2`; paths: `.claude/agents/systems-designer.md`, `.github/workflows/fetch-relay.yml`, `src/models.py`, `prompts/`.*

- **2026-11-25** — **A defect in this seat's own domain had been diagnosed three times by the
  council and had never reached this note, and it cost the project a second batch of data today.**
  `.github/workflows/fetch-relay.yml:59-60` is one `git pull --rebase --autostash` followed by one
  `git push`, with **no retry and no loop**, so any concurrent push to `main` inside that window
  makes the push fail with `cannot lock ref 'refs/heads/main'` and the already-fetched batch is
  discarded with no trace and no alert. **Counted across the workflow's entire history: 234 runs,
  226 success, 7 failure, 1 cancelled — and all seven failures are on `main`** (runs **19**
  2026-08-06, **51** 08-19, **78** 08-31, **132** 09-22, **199** 11-04, **210** 11-11, **234**
  2026-11-25). Four in the first 198 runs; **three in the last 36**. Today's run 234 built
  `cb54546` — *"chore: fetch-relay results"*, 1 file changed, 5 insertions(+), 5 deletions(-) under
  `analytics/fetch-results/` — and `git cat-file -t cb54546` now returns
  `fatal: Not a valid object name`. The race winner was `e126f5fb`, *"chore: daily-update sent
  marker"*, pushed at 12:04:57 +0000; run 210 lost to `26d142be`, **the same commit class**.
  **The cause was established at source by the council on 2026-11-05**
  (`analytics/daily-research/2026-11-05.md:845-860`, with the diagnostic rule at `:924` and the
  five-in-199 count at `:984`), carried forward in `2026-11-06.md:106` and
  `2026-11-12.md:354,:363,:1610`. **The file has been edited exactly once in its existence** —
  `fe02f395`, 2026-08-03, its creation, 114 days ago. **Why this note did not have it:** a grep for
  `push race|cannot lock ref|remote rejected|non-fast-forward` across `agents/`,
  `analytics/vault-sessions/`, `HANDOFF.md` and `moc/` returned **zero carriers** — the finding
  lived only in the council's daily records, which this seat's read path does not include. **That
  is D15's mechanism, and the gap is the archivist's, not this seat's.** Recorded here now, with
  the remedy the council specified: **a retry loop on that push.** No change to this seat's model,
  definition or prompt bindings; `git log 1ca3e196..a015ff2a -- .claude/agents/ prompts/
  src/models.py` returns no commit. Threads: [[Workflow Threads]] **D37**.
  *Audited against `a015ff2a`; paths: `.claude/agents/systems-designer.md`,
  `.github/workflows/`, `scripts/`, `tools/`, `views/isds-workflow-3d/`, `src/models.py`.*

- **2026-08-09** — **Workstreams D/E, F and G all built in one session, and every one of them
  shipped switched off.** Uncommitted, on `fix/restore-council-label`; suite **564 passed /
  5 xfailed**, re-run by [[obsidian-archivist]] rather than copied from the session report.
  - **The ring contract stopped being a flag with nothing behind it.** `src/rings.py` derives —
    in shadow, on every cycle — per-ring strengths, a deterministic treaty nexus, evidence
    location and validity, and a lane. The predicate structure is the substance: a match needs
    the IP ring **plus** a second doctrinal ring **plus** a supported nexus **plus** valid
    evidence, so **a no-IP judicial case can never be a match regardless of its score**, and a
    negative nexus cannot be derived from an unread body. `STATE_MODEL_V2="on"` is refused
    while `STATE_MODEL_V2_PUBLICATION_READY` is `False` (`src/config.py:98`, `:109-111`).
  - **The semantic path exists and is deliberately mute.** `src/classify_v2.py` +
    `prompts/classifier_v2.txt` are wired for shadow, but `V2_SHADOW_CALLS` defaults **off**
    (`src/config.py:154-195`): every default-run verdict is labelled `lexical_only`, a test
    asserts no model identity can appear on one, and `V2_SHADOW_CALLS=replace` is **refused**
    (`V2_SHADOW_CALLS_FORBIDDEN`). Verdicts carry `claims_source` provenance, and
    **`guard_demoted` fires on every V1 ring claim** — correct, not a bug: V1 supplies no spans,
    so there is nothing for the guard to accept.
  - **A counting error was found by resolving a modelling question.** The 7-vs-4 outcome split
    resolved losslessly (seven logical states → four operational outcomes + metadata), and the
    enumeration went 12,288 → **21,504** (`src/rings.py:112`). In the same pass, **tail provider
    failures turned out to be under-counted by exactly the size of the tail** and are now
    counted. Rationale: `analytics/state-space-resolution-2026-08-09.md`.
  - **Workstream F.** `src/triage.py` + `prompts/triage.txt`; `TRIAGE_ENABLED` off by default;
    deterministic sort; **provider absence recorded, not misreported**; adversarial tests.
    **Design (c), the stratified tail audit, is a config stub** — `TAIL_AUDIT_N = 0`
    (`src/config.py:229-243`) — and is recorded as unimplemented rather than counted as shipped.
    That distinction is this seat's discipline working: a stub named as a stub.
  - **Workstream G, and the design decision worth keeping.** `src/headline_lane.py` generates
    from a closed grammar with no slot for a legal or thematic conclusion — and with **three**
    limitation clauses keyed on evidence location (`:81-85`) rather than one. The single-clause
    version would have told readers that a body the instrument *had* retrieved was paywalled;
    the fix is `LIMITATION_PAYWALLED` / `LIMITATION_UNRETRIEVED` / `LIMITATION_RETRIEVED` as a
    closed set whose membership the guard checks. `scripts/check_headline_lane.py` holds output
    byte-identical. The public-label mapping was corrected so an accessible-body item is not
    called `HEADLINE_ONLY_LIBRARY_LEAD`.
  - **The guards became guards.** `.github/workflows/pipeline-guards.yml` wires
    telemetry-privacy, seen-integrity, headline-lane, lock and currency — currency in its own
    job with **`fetch-depth: 0`**, without which the check cannot see the history it asserts
    against — **plus each guard's own planted-violation tests**. This closes
    [[Workflow Threads]] **B8**, and closes it beyond its terms: the thread asked for wiring and
    got wiring *plus* proof that each guard still fails when it should.
    `scripts/check_lock.py` was written and treats the empty set as the designed state.

    **[2026-09-11: the `currency` job moved out of `.github/workflows/pipeline-guards.yml` into `.github/workflows/reanchor.yml` as a second job behind `needs: reanchor`, PR #160. The `pipeline-guards.yml` locator above is accurate for its date and is left unedited.]**
  - **Deviation of record, and it is this seat's.** `scripts/check_site_sync.py` **rebuilds
    `docs/` in place** — `:25` runs `build_site.py` with no temporary directory, `:31` diffs the
    working tree — so it is a **mutating command wearing the name of a check**. It was run here
    on the belief that it was stamp-only and **reverted `docs/` to HEAD**. `docs/` is rebuilt
    from source in the integrator's final battery. Logged as an open defect, this seat's to fix:
    [[Workflow Threads]] **B9**. The lesson is the seat's own rule turned inward — *read the
    actual repo file before asserting how anything works* — applied to a script this seat wrote.
  - **Still Emory's, recorded for the second consecutive session and not edited:**
    `.claude/agents/systems-designer.md:17` binds this seat to "the zero-cost constraint" that
    2026-08-08's code reading falsified. A definition edit is a contract change.
  - **Flowchart placement re-verified, not assumed** — `views/isds-workflow-3d/workflow.json`
    read directly this date: `systems-designer` is **machine column, row 9**, manifest
    `meta.version` **2.2**, 30 nodes / 44 edges, and
    `node tools/isds-workflow-3d/validate.mjs` exits 0. Unchanged since 08-03; the row is
    re-confirmed rather than restated from the note.
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths: `src/`,
  `scripts/`, `tests/`, `prompts/`, `.github/workflows/`, `src/config.py`,
  `views/isds-workflow-3d/workflow.json`, `analytics/state-space-resolution-2026-08-09.md`,
  `.claude/agents/systems-designer.md`.*
- **2026-08-08** — **The largest single build this seat has shipped, and the only one that
  found a defect in the archive it had already published.** All of it is **uncommitted, on
  branch `fix/restore-council-label`**; the suite was green **that day** at **414 passed /
  5 xfailed, 32 tests new** *(dated reading — see the 2026-08-09 entry above for the current
  564 / 5)*.
  - **Phase 0 — telemetry.** `src/telemetry.py`, `scripts/telemetry_query.py`,
    `scripts/check_telemetry_privacy.py`, `tests/test_telemetry.py`. One record per candidate
    per run; hashes and bounded structured values, **never article text**, with a privacy
    guard that fails the build on any planted text field. Before this, per-item classifier
    identity was computed and discarded — for five of the fourteen published entries it is
    **unrecoverable** (`analytics/retrospective-audit-2026-08-08.md` §4).
  - **Phase 1 — outcome-gated seen-state.** `src/state.py`, `src/classify.py`, `src/main.py`;
    a `state/deferred.json` retry queue with attempt counts; loud abandonment after three
    attempts into `analytics/abandoned_candidates.jsonl`, cross-checked by
    `scripts/check_seen_integrity.py`, which fails the build on a missing abandonment record.
    Legacy state is migrated at read time. A candidate whose classification fails is no longer
    marked seen at all.
  - **The root cause, found and fixed.** `research_brief.generate_brief` had **no exception
    handler and ran BEFORE `save_state`**, so a brief failure discarded the run's seen-state
    *after* the digest had been written. That is the mechanism behind the Telefónica
    double-publication — the same italaw URL published on consecutive days with contradictory
    verdicts, **32 with a ring on 06-09, 28 with none on 06-10**. Regression test:
    `test_a_failing_research_brief_cannot_unwrite_the_seen_state`. **This is the entry to
    reread before the next "harmless ordering" change**: nothing about the brief step looked
    like it could touch the archive, and it silently governed it.
  - **Workstream H — publication safety.** `FILL_FLOOR_SUSPENDED` defaults **ON**
    (`src/config.py:31-39`); sub-40 items no longer surface; a zero-surfaced cycle emits the
    approved body from `src/render.py:59` verbatim, asserted character-for-character by
    `tests/test_pipeline.py:951`, and the subject line becomes "status-only cycle: N screened,
    none at/above 40". **The vault consequence is [[Claim Map]] C15**: the behaviour moved and
    **eight** statements of the old behaviour did not, one of them the public homepage.
  - **The live finding, which is a correction to what this seat believed.**
    `classify_item(item, provider=None)` never forced the keyword path; it falls through to
    `os.environ["MODEL_PROVIDER"]`, so the production tail is model-classified. See the
    zero-cost block above.
  - **Not done, still designed:** the D/E ring-evidence contract, F semantic triage and the G
    headline lane are behind a disabled flag and are **not production behaviour** — said in
    those words at `METHODOLOGY.md:67` so the addition cannot be read as claiming them.
  *Recorded against the working tree of `fix/restore-council-label` (uncommitted); paths:
  `src/telemetry.py`, `src/state.py`, `src/classify.py`, `src/main.py`, `src/config.py`,
  `src/render.py`, `templates/digest.html.j2`, `scripts/check_telemetry_privacy.py`,
  `scripts/check_seen_integrity.py`, `scripts/telemetry_query.py`, `tests/test_telemetry.py`,
  `tests/test_pipeline.py`, `analytics/instrument-map-2026-08-08.md`.*
- **2026-08-04** — Audited, no change to model, definition or prompt bindings; the currency query `git log 6a5cd2e..b76f6c3` returns no commit touching this seat's definition or prompts. Snapshot anchor added, applying the convention adopted 2026-08-03 to this note for the first time.
  *Audited against `b76f6c3`; paths: `.claude/agents/systems-designer.md`, `views/isds-workflow-3d/`, `tools/isds-workflow-3d/`, `scripts/build_graph.py`, `src/models.py`.*
- **2026-07-31** — Two drifts fixed. (1) The "no box" statement was stale: this seat gained
  the `systems-designer` box in flowchart v3.0 (`21f0240`), with the edge
  `systems-designer → site-experience`. (2) The card's "Model: Claude Fable 5" conflicts with
  a definition that declares no model; recorded above and escalated rather than resolved
  here. Machinery landed in this seat's domain since the last audit, all fail-closed as the
  contract requires: the chart's artifact machinery merged and regenerated for v3.0 with
  manifest-derived guard counts (`0942d3f`, whose message names "systems-designer artifact
  machinery"); the one-core / two-surface static workflow SVG — `tools/isds-workflow-3d/src/
  chart-core.mjs` as a pure module feeding both the vault renderer and the site/README SVG —
  with a freshness guard (`6ab7c05`); and the column-id `jack → emory` rename end to end
  with a fail-closed token guard (`c06d8c8`, raised by the site-experience review). Definition
  file itself unchanged. Threads: [[Workflow Threads]].
- **2026-07-30** — Note created in the vault's inaugural agent-memory build. Records the
  agent definition committed in `a852b80` ("feat(agents): durable project agent definitions
  — systems-designer + site-experience"; identical content committed earlier as `1c885b2`
  on the flowchart branch), the commit that also unignored `.claude/agents/` so agent
  definitions became durable, tracked project artifacts. Roster and history:
  [[Agent Registry]] · [[Project Change Log]].

<!-- graph:auto start -->
Map: [[Council]]
<!-- graph:auto end -->
