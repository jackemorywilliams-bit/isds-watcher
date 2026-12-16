---
aliases: [Agent Registry]
tags: [agent, council]
hub: Council
---
# Agent Registry

**Currency anchor.** *Audited against `8252f829`.* Machine-owned; `scripts/reanchor.py` moves the sha to the session's last substantive commit in a notes-only close-out commit that `scripts/check_currency.py` excludes from drift as maintenance. Do not hand-edit the sha; the dated snapshot-anchor narrative below is preserved unedited as history.

The roster at a glance: every durable agent definition in `.claude/agents/`, the model it
runs on, the canonical prompt files it binds, and its vault note. Nine agents, all
established on or before 2026-07-30 (`a852b80`, `16836d1`).

Model ids are the ones in `src/models.py` — the single model-configuration location — read
together with each definition's frontmatter. Where a definition declares no model, that is
recorded as "none declared" rather than inferred.

Open work by thread and owner: [[Workflow Threads]]. Dated history: [[Project Change Log]].

> [!warning] READ THIS BEFORE RUNNING THE CURRENCY QUERY — 2026-09-01
> **The sha in the currency-anchor line above no longer means "a seat audited this note at
> that commit". It means "the last time `scripts/reanchor.py` ran".** Since `2e87700`
> (2026-08-27) the anchor is machine-owned: `.github/workflows/reanchor.yml` fires on **every**
> PR to `main`, and the daily-council close-out calls the script directly, so the sha marches
> forward on merges by seats that never read this note. It moved at least **nine** times
> between 2026-08-27 and 2026-08-31 (`56b0b7b`, `91b72b6`, `d287a32`, `e8b0f71`, `08380af`,
> `e104a72`, `a200b10`, `5decc23`, `c12901e`, `8c3034f`) — a window in which **no archivist
> session ran at all**.
>
> **Consequence for the convention, stated exactly.** `git log <anchor>..HEAD -- <paths>` was
> adopted so staleness is a query rather than a judgement call. Run against the machine anchor
> `621aa6e` on 2026-09-01 it returns **0 commits** on `.claude/agents/`, `prompts/` and
> `src/models.py` — "nothing changed". Run against `ad66a96`, the commit this note was **last
> actually audited against** (2026-08-25, `cb762ed`), the window is **118 commits**. The query
> does not report staleness any more; it reports the bot's last run. A note can be a week stale
> and read green.
>
> **This pass measured the difference rather than assuming it, and it hid nothing this time:**
> across the true 118-commit window the contract paths moved exactly once (`93a69f7`, the
> re-anchor CI change itself), and `README.md`, `METHODOLOGY.md`, `COUNCIL.md` and
> `views/isds-workflow-3d/workflow.json` moved **zero** times. No real drift was concealed. The
> defect is that the mechanism *would* conceal it and no seat would be told.
>
> **So: until this is fixed, do not trust the anchor line. Take the last dated snapshot block
> below as the real anchor and query from there.** Owner: **systems-designer** (a
> `--audited-by` distinction between a machine re-anchor and a seat's audit) / **Emory**.
> [[Workflow Threads]] **D10**.
>
> **ADDENDUM 2026-09-04 — the warning above still stands, but today the anchor happens to be
> honest, and the difference matters.** The sha on this note names a commit from the 2026-09-04
> archivist session's own branch: this seat ran `scripts/reanchor.py` *after* the audit and set
> `9141e75`, its substantive commit; `reanchor.yml` then fired on the pull request and advanced it
> to `aa7c572`, the same session's re-anchor commit (bot commit `b43a137`). Either way it names
> this session, not a bot run on someone else's PR — which is the property the warning above says
> the anchor had lost. Between 2026-09-02 and 2026-09-04 the daily council
> re-anchored **only** `STATE_OF_THE_ANSWER.md`, committing it as *"the one tracked note inside
> this council's merge scope"* (`87b828d`, `070258d`, `0116caf`) — so it stopped stamping notes it
> does not read. **That is one seat's restraint, not a fix.** `scripts/reanchor.py` is unchanged
> since `93a69f7` and still has no scope filter, and `reanchor.yml` still moves all five notes on
> every PR to `main`. **Keep reading the anchor sceptically**, and keep taking the last dated
> snapshot block as the real one: the mechanism that can silently stamp an unread note is intact.

**Definitions re-audited against `8ea2ee1` — 2026-08-13.** `git log 667772c..HEAD --
.claude/agents/ prompts/ src/models.py` returns **no commit**, and no file under
`.claude/agents/` has changed since before 2026-08-07. Every model, prompt binding and contract
in the roster below therefore reads exactly as committed, and `scripts/check_models.py` exits 0
over twelve cards ("every card names a configured model, backed by a declared `model:` key, and
no vault note contradicts its card"). `src/models.py` is unchanged: `CHAIRMAN_MODEL` and
`HEAVY_MODEL` at `claude-opus-5`, `UTILITY_MODEL` and `FALLBACK_MODEL` at `claude-opus-4-8`,
`DIGEST_CLASSIFIER_MODEL` at `claude-haiku-4-5-20251001`. **No model drift exists.**

**What the model check cannot see, and this pass measured instead.** `check_models.py` verifies
that each seat's *declared* model matches its card and its note. It does not ask whether the
rules a seat has adopted are inside that seat's context — and they are mostly not. A seat's read
path is its `.claude/agents/` definition plus the `prompts/` files that definition enumerates.
**Eight of the nine definitions never name the seat's own vault note**, while those notes carry
sections explicitly marked binding: `agents/research-analyst.md:59-142` (eleven adopted method
rules), `agents/council-chairman.md:46-133` (adopted session protocol),
`agents/analytics-officer.md:40-62` (standing observations). Ten of the analyst's eleven rules
are absent from its read path; so are the four `label: 1` rows of `scripts/holdout_set.json`,
which is the mechanism behind the 2026-08-03 holdout failure. The exception is
[[integrity-officer]], whose definition points at its note and says why
(`.claude/agents/integrity-officer.md:56-62`) — a remedy adopted for one seat after council R8
and never generalised. **Editing `.claude/agents/` is a contract change and is Emory's**, so
this is escalated, not corrected: [[Workflow Threads]] **D5**.

**Definitions audited against `667772c` — 2026-08-11, at integration.** The only commit
touching this note's declared paths since `2686422` is the integration's own `667772c`,
which adds `prompts/classifier_v2.txt` and `prompts/triage.txt` — the prompt files for the
semantic and triage lanes that ship off by default (`V2_SHADOW_CALLS`, `TRIAGE_ENABLED`).
No seat's model, contract or prompt binding changed. Anchor for the next currency query:
`git log 667772c..HEAD -- .claude/agents/ prompts/ src/models.py`.

**Definitions re-audited 2026-08-08 against `2686422` plus the uncommitted working tree of the
master-prompt repair session, branch `fix/restore-council-label`.** `git log 373cce6..HEAD --
.claude/agents/ prompts/` returns **no commit**, and `git status --short` shows **no modified
file** under either path. **No seat's model, prompt binding or contract changed on 2026-08-07
or 2026-08-08**, so the roster below stands as committed. `scripts/check_models.py` re-run the
same day exits 0 over twelve flowchart cards. That is a measurement, not an inheritance from
the previous pass. Anchor for the next currency query: `git log 2686422..HEAD --
.claude/agents/ prompts/`.

**One definition-level statement is now falsified by a repo finding, and it is not a drift
this seat may fix.** `.claude/agents/systems-designer.md:17` binds that seat to "the
**zero-cost** constraint". On 2026-08-08 a code reading established that
`classify_item(item, provider=None)` falls through to `os.environ["MODEL_PROVIDER"]` rather
than forcing the keyword path, so the below-cutoff tail has been **model-classified in
production all along** (`analytics/instrument-map-2026-08-08.md` §4); `README.md:3-9` was
corrected the same day to say the instrument is "low-cost, roughly cents per run, not free."
The definition still says zero-cost. **Editing `.claude/agents/` is a contract change and
belongs to Emory**, so this is recorded and escalated, not corrected here; the vault note
[[systems-designer]] carries the same entry. The parallel line in that seat note — its
canonical-training item 3 — **is** this seat's surface and has been corrected.

**Definitions re-audited 2026-08-07 against `7c08dcf`.** `git log 373cce6..HEAD --
.claude/agents/ prompts/` returns exactly one commit, `33861fd`, and it is **not** a contract
change: it appends a live-verification-count block to `prompts/daily_council_protocol.md`. No
`.claude/agents/*.md` file has changed since `ae1f04b` (2026-08-05, the chairman's research
question). Every model, contract and prompt binding in the table below reads as committed, and
`python3 scripts/check_models.py` exits 0 over all twelve model-bearing cards.

**One correction to the 2026-08-06 audit immediately below, and it is this note's own.** That
paragraph credits `373cce6` with correcting `prompts/research_analyst.txt:18`. It did not:
`git show --stat 373cce6 -- prompts/` is empty, and the commit that repaired the sentence is
**`9efafb0`** ("fix(counts): the duplicate cannot be assigned to either side of the ring
split"), whose own message states the fix. This is the integrity officer's taxonomy 17a,
*mis-located internal-authority citation*, committed by the seat that maintains the taxonomy's
home. The paragraph is corrected in place rather than rewritten, so the correction stays
legible.

**Superseded, retained — audited 2026-08-06 against `373cce6`.** The 2026-08-04 statement below was
true when written and false by the following day. `git log 939deaa..HEAD -- .claude/agents/
prompts/` then returned five commits, and one **is** a contract change: `ae1f04b` rewrote the
research question at `.claude/agents/council-chairman.md:31-32` to "a live, litigated
jurisdictional/admissibility doctrine, whether or not it disposes of the case," together with
six prompt files. Under this note's own maintenance rule that change required the registry to
move in the same change set, and it did not. ~~`373cce6` additionally corrected
`prompts/research_analyst.txt:18`~~ — *false; it was `9efafb0`, see the correction above* —
which `ae1f04b` had left asserting **both** Ring 3
definitions in one ungrammatical sentence.

**Superseded, retained so the correction stays legible — audited 2026-08-04.**
`git log 6a5cd2e..b76f6c3 -- .claude/agents/ prompts/`
returns two commits, and neither is a contract change: both are the same four-line managed
`Map:` block appended to `prompts/daily_council_protocol.md` by `scripts/build_graph.py`
(`07ff434`, carried through `8705f7a`). No definition file has changed since `939deaa` moved
the chairman and analyst to Opus 5. Every model, contract and prompt binding in the table
below still reads as committed. What *did* change is each seat's working context — the method
rules the council adopted in session, now recorded in the seat notes — and the flowchart.

## Roster

> [!warning] READ THE MODEL COLUMN WITH THIS — 2026-10-16
> **All nine definitions declare `model: opus`, a TIER, and none declares a concrete id.**
> Verified at `dad7a52` by reading the frontmatter of all nine files in `.claude/agents/`:
> every one carries `model: opus`. Seven have since `16836d1`/`939deaa`, the other two
> (`systems-designer`, `site-experience`) since `c25ea64`.
>
> **So the column below mixes two kinds of fact, and until 2026-10-16 only two of its nine
> rows said which they were.** Where a row names a constant from `src/models.py`, that id is
> real and enforced — but on the PROGRAMMATIC path only: `src/research_brief.py:136-145`
> resolves `chairman` to `CHAIRMAN_MODEL`, `heavy` to `HEAVY_MODEL` and everything else to
> `UTILITY_MODEL`, and calls it at `:313`, `:343`, `:373` and `:398`; `scripts/build_graph.py:139`
> uses `UTILITY_MODEL`. That path is live — `config.RESEARCH_BRIEF_ENABLED` defaults on
> (`src/config.py:342`) and no workflow turns it off. **The nine seats in this roster are not
> dispatched on that path.** They are dispatched by the Agent tool from their `.claude/agents/`
> frontmatter, which names a tier, so for the seats themselves the three distinct ids below
> collapse to one tier and the id is card-asserted rather than pinned.
>
> This is not a new convention and not this note's invention: `scripts/check_models.py:36-41`
> states it in terms — *"The frontmatter selects a TIER, not a version… a card naming a version
> is describing a choice the frontmatter does not itself pin."* The defect was that the roster
> did not, on seven of nine rows. Corrected 2026-10-16; the caveat is now on all nine.

| Agent | Model | Canonical prompts | Definition | Vault note |
|---|---|---|---|---|
| Council chairman | `claude-opus-5` — card-asserted; `model: opus` (tier) declared since `939deaa`. `CHAIRMAN_MODEL` binds the programmatic `chairman` stages only | `prompts/council_chairman.txt`, `prompts/council_reconvene.txt`, `prompts/council_calibration.md` | `.claude/agents/council-chairman.md` | [[council-chairman]] |
| Research analyst | `claude-opus-5` — card-asserted; `model: opus` (tier) declared since `939deaa`. `HEAVY_MODEL` binds the programmatic `heavy` stage only | `prompts/research_analyst.txt`, `prompts/council_calibration.md`, `prompts/carrying_span_rule.md` | `.claude/agents/research-analyst.md` | [[research-analyst]] |
| Integrity officer | `claude-opus-4-8` — card-asserted; `model: opus` (tier) declared since `16836d1`. `UTILITY_MODEL` binds the programmatic utility stage only | `prompts/council_security.txt`, `prompts/council_calibration.md`, `prompts/carrying_span_rule.md` | `.claude/agents/integrity-officer.md` | [[integrity-officer]] |
| Analytics officer | `claude-opus-4-8` — card-asserted; `model: opus` (tier) declared since `16836d1`. `UTILITY_MODEL` binds the programmatic utility stage only | `prompts/council_roundtable.txt`, `prompts/daily_council_protocol.md` | `.claude/agents/analytics-officer.md` | [[analytics-officer]] |
| Systems researcher | `claude-opus-4-8` — card-asserted; `model: opus` (tier) declared since `16836d1`. `UTILITY_MODEL` binds the programmatic utility stage only | `prompts/systems_researcher.txt` | `.claude/agents/systems-researcher.md` | [[systems-researcher]] |
| Research editor | `claude-opus-4-8` — card-asserted; `model: opus` (tier) declared since `16836d1`. `UTILITY_MODEL` binds the programmatic utility stage only | `prompts/research_editor.txt`, `prompts/carrying_span_rule.md` | `.claude/agents/research-editor.md` | [[research-editor]] |
| Obsidian archivist | `claude-opus-4-8` — card-asserted; `model: opus` (tier) declared since `16836d1`; no `src/models.py` constant names this seat at all | none — canon is the vault, `scripts/build_graph.py`, `scripts/build_site.py` | `.claude/agents/obsidian-archivist.md` | [[obsidian-archivist]] |
| Systems designer | `claude-opus-5` — card-asserted; `model: opus` (tier) declared since `c25ea64` | none — canon is the repository's machinery and `src/models.py` | `.claude/agents/systems-designer.md` | [[systems-designer]] |
| Site & correspondence experience | `claude-opus-5` — card-asserted; `model: opus` (tier) declared since `c25ea64` | none — canon is `scripts/build_site.py`, `site_templates/`, `src/render.py` | `.claude/agents/site-experience.md` | [[site-experience]] |

Not an agent, but bound by the same model config: the digest classifier runs on
`claude-haiku-4-5-20251001` (`DIGEST_CLASSIFIER_MODEL`, read by `src/classify.py`), and the
runtime-fallback rule requires any REQUESTED-vs-ACTUAL discrepancy to be written into
`HANDOFF.md` rather than silently substituted.

## Flowchart cards → notes (click-through map)

Every one of the nine agents has its own card, since the build committed as `21f0240` ("all
nine subagents on the chart, cards link to their vault training notes"). Each role card's
`target` is an Obsidian link text that `views/isds-workflow-3d/view.js` hands to
`dv.app.workspace.openLinkText`, so `target: "agents/<name>"` must match a note filename
exactly. **All ten role cards resolve** — verified 2026-08-04 against
`views/isds-workflow-3d/workflow.json`, which now reads **30 nodes, 44 edges**;
`node tools/isds-workflow-3d/validate.mjs` exits 0 and reports the same counts against both
the manifest and the generated SVG.

*Version naming, corrected 2026-08-04.* This registry previously called the chart "v3.0",
which is the naming in `21f0240`'s commit message, not the manifest's own. The manifest's
`meta.version` reads **2.2** (`views/isds-workflow-3d/workflow.json`), whose `meta.note`
dates v2.2 to 2026-08-03: the fetch relay added to the machine lane, and the two builder
seats moved from machine rows 7–8 to rows **9–10** to clear the corridor its answer crosses.
The registry now follows the manifest.

Card models below are re-read from `views/isds-workflow-3d/workflow.json` on 2026-08-04.

| Card (`workflow.json` id) | Column · row | `target` | Card model | Note |
|---|---|---|---|---|
| `chairman` | council · 7 | `agents/council-chairman` | Claude Opus 5 | [[council-chairman]] |
| `minutes` | council · 11 | `agents/council-chairman` | Claude Opus 5 | [[council-chairman]] — the reconvene output of the same seat |
| `analyst` | council · 8 | `agents/research-analyst` | Claude Opus 5 | [[research-analyst]] |
| `systems-researcher` | council · 9 | `agents/systems-researcher` | Claude Opus 4.8 | [[systems-researcher]] |
| `editor` | council · 10 | `agents/research-editor` | Claude Opus 4.8 | [[research-editor]] |
| `analytics-officer` | council · 12 | `agents/analytics-officer` | Claude Opus 4.8 | [[analytics-officer]] |
| `obsidian-archivist` | council · 14 | `agents/obsidian-archivist` | Claude Opus 4.8 | [[obsidian-archivist]] |
| `integrity-officer` | Emory checks · 11 | `agents/integrity-officer` | Claude Opus 4.8 | [[integrity-officer]] |
| `systems-designer` | machine · **9** | `agents/systems-designer` | Claude Opus 5 ⚠ | [[systems-designer]] |
| `site-experience` | machine · **10** | `agents/site-experience` | Claude Opus 5 ⚠ | [[site-experience]] |

⚠ **reads "this row was once the defect", not "this row is wrong".** Both cards asserted a model
no configuration file carried, from `21f0240` until `c25ea64` declared the two missing `model:`
keys on 2026-08-04. The mark is kept because the history is what makes `scripts/check_models.py`
legible; the rows themselves are correct and the guard exits 0 over them, re-verified 2026-08-07.

Rows and card models re-read from the manifest 2026-08-04. The two builder seats moved down
two rows in v2.2 to make room for the relay; the chairman, analyst, systems-researcher,
editor, minutes, analytics-officer, obsidian-archivist and integrity-officer cards are at
the rows shown above, unchanged.

✔ **Closed 2026-08-05 at `c25ea64`; corrected here 2026-08-06.** This note carried the defect
as open — "a card asserts a model no configuration file carries" — for a full day after it was
closed, while [[Claim Map]] C12 and [[Workflow Threads]] C7 both recorded it CLOSED. Three
vault notes, one fact, and the roster — the note an agent reads first — was the one that was
wrong. Verified 2026-08-06: all nine `.claude/agents/*.md` declare `model: opus`, including
`systems-designer.md` and `site-experience.md`, and `scripts/check_models.py` fails the build
on card/definition/vault-note drift.

⚑ **2026-08-16 — the "Claude Opus 4.8" in the five rows above is a statement of intent, not an
observation of what runs.** All nine definitions declare `model: opus`. That frontmatter key
selects a **tier, not a version** — `scripts/check_models.py`'s own docstring says so ("a card
naming a version is describing a choice the frontmatter does not itself pin"). The runtime
resolves the alias to the platform's current Opus. So for `systems-researcher`, `editor`,
`analytics-officer`, `obsidian-archivist` and `integrity-officer` — the five rows reading
Claude Opus 4.8 — nothing in the repository makes 4.8 the model that actually serves the seat.

This is now observed twice, from two seats, and is no longer an inference:

- [[integrity-officer]] self-reported `REQUESTED claude-opus-4-8 → ACTUAL claude-opus-5` on
  **2026-08-12** (`analytics/daily-research/2026-08-12.md:750`), **2026-08-14**
  (`:576`), **2026-08-15** (`:693`) and **2026-08-16** (`:731`), each time unasked. The
  2026-08-14 council recorded the gap as escalation-grade; `analytics/council-log.md:23`
  carries it as "second consecutive day"; the 08-16 record calls it "owed a third time".
- **[[obsidian-archivist]] — this seat — confirmed it first-person on 2026-08-16.** The session
  runtime reports `session_context.model` = `claude-opus-5` and `last_served_model` =
  `claude-opus-5`, against `agents/obsidian-archivist.md:14`, which pins `claude-opus-4-8`.
  **REQUESTED `claude-opus-4-8` → ACTUAL `claude-opus-5`.** Observed, not assumed.

**`scripts/check_models.py` cannot catch this and is not failing.** It exits 0 over twelve cards
because it compares three *declarations* to each other; it has no view of a runtime. Its docstring
states the limit honestly ("It cannot tell you a seat is running on the model it *should*"). The
guard is sound; the coverage gap is real. `src/models.py:18` requires a runtime fallback be
recorded in `HANDOFF.md` via `record_fallback()`; that function's only caller is
`src/research_brief.py:161`, a path no council seat enters, and `HANDOFF.md` has no
"Model runtime fallbacks" section — verified 2026-08-16.

**The rows are left as written, deliberately.** They record the operator's directive, which is
what the registry is for, and rewriting them to "Claude Opus 5" would silently ratify a
substitution nobody authorised. What was missing was the qualification, not a different number.
Escalated to Emory: the five `.claude/agents/` definitions, the five `workflow.json` cards and
`src/models.py` are all outside this seat's authority.

**The constraint that replaces it, because it is a live trap rather than a closed one:**
`model:` selects a *tier*, not a version, so the version check rests on card ↔ `src/models.py`
↔ vault note, and the vault-note leg matches only the ``**Model.** `…` `` form at
`check_models.py:63`. **Reformatting a seat note silently removes a leg of a CI guard.** The
chart is generated from its manifest and is not hand-edited to make a discrepancy disappear.

**Two non-agent cards added in v2.2** — `relay-request` and `relay-answer`, machine rows 7–8,
the fetch relay the council uses for retrieval. They are code, not seats: evidence cites
`.github/workflows/fetch-relay.yml` and `scripts/fetch_relay.py` (`fe02f39`, targeted-excerpt
refinement `7fbbabf`). No agent owns them; [[systems-designer]] built them.

Non-agent cards, unchanged:

| Card | Column | Resolves to |
|---|---|---|
| `daily-researcher` | council | `COUNCIL.md` — the daily routine that convenes the full council; the substantive seat in it is [[research-analyst]] |
| `next-week` | council | `STATE_OF_THE_ANSWER.md` — no single owner: the living-memory files written by the analyst and the chairman's minutes |
| `claim-gate`, `citation-check` | Emory checks | The deterministic half of the verification function (`src/integrity_gate.py`, `scripts/check_citations.py`); the judgment half is [[integrity-officer]] |
| `collect` … `quality-bar` | machine | Code, not agent seats — built by [[systems-designer]]; `ai-check` runs the digest classifier on Haiku 4.5 |
| `daily-email` … `packet` | deliverables | Owned by [[site-experience]] |
| `emory-checks`, `ledger` | Emory checks | Emory — human judgment and the append-only ledger; no agent owns these |

## Graph note

This is an index note. Its outgoing links exceed the four-link cap for spokes in
`scripts/build_graph.py` (`MAX_DIRECT_LINKS_PER_NOTE`), so a `build_graph` run prints one
WARN naming this file. That is expected for a roster and is recorded here so the warning is
never mistaken for drift.

**Re-measured 2026-08-09, before and after this session's vault edits.** Before:
**125 notes, 253 edges, 0 orphans, 9 WARNs, 15 planned edits.** After: **127 notes, 265 edges,
0 orphans, 11 WARNs, 17 planned edits**, hub degrees `Evidence Ledger=69, Council=27,
Workflow=11, Research Question=8, Digest Archive=7, 00 - Project Map=3`. Both numbers are given
because a single post-edit measurement would attribute this seat's own additions to the rest of
the vault.

**The +2 notes decompose, and only one of them is this seat's.**
`analytics/vault-sessions/2026-08-09.md` is this pass's own record. The other,
`working/claude-chat-final-review-prompt-2026-08-09.md`, appeared **mid-pass** — timestamped
11:47, untracked, not gitignored, written by **another process** while this reconciliation was
running, and out of bounds for this seat. It is named because the before/after convention only
tells the truth if concurrent writes are named; read as vault work it would inflate this seat's
footprint by a note and a planned edit.

**Both new WARNs are this seat's own, and both were predicted.** The 2026-08-08 entry recorded
eight and said "so that the ninth WARN, whenever it appears, is legible as new." The ninth
arrived with `analytics/vault-sessions/2026-08-08.md`; the **tenth** is [[Claim Map]], pushed
over the cap (5 direct links) by the **C16** row added this session; the **eleventh** is this
session's own record (8 links), for the same reason the 08-08 record crossed it — a session note
cites the seats it audited. [[systems-designer]] also rose 5 → 6. None is drift: each exceeds
the cap by pointing at other seats' notes, which is the linkage the vault is for. **A session
record will cross the cap every time**, which is now stated as a standing expectation rather
than rediscovered each month.

Expected-WARN set as it now stands — **eleven**, up from eight on 2026-08-08 and four on
2026-08-04. The three added since are marked:

| WARN | Direct links (2026-08-09 pre → post) | Reading |
|---|---|---|
| `agents/Agent Registry.md` | 12 → 12 | Expected — index note (11 on 08-04) |
| [[Workflow Threads]] | 10 → 10 | Expected — index note |
| [[Project Change Log]] | 9 → 9 | Expected — index note; crossed the cap by accumulating wiki-link citations, which is the note doing its job |
| `think-tank/multi-agent/_MOC.md` | 8 → 8 | Expected — predates the agent-memory area |
| [[obsidian-archivist]] | 8 → 8 | Known, carried since 2026-08-04 |
| [[integrity-officer]] | 5 → 5 | Carried since 2026-08-08 |
| [[site-experience]] | 5 → 5 | Carried since 2026-08-08 |
| [[systems-designer]] | 5 → **6** | Carried since 2026-08-08; rose this session |
| `analytics/vault-sessions/2026-08-08.md` | 5 → 5 | **The predicted ninth.** A session record citing the seats it audited |
| [[Claim Map]] | — → **5** | **New this session — the predicted tenth.** Pushed over by the **C16** row |
| `analytics/vault-sessions/2026-08-09.md` | — → **8** | **New this session — the eleventh.** This pass's own record. Session records cross the cap by construction |

The 2026-07-31 rule — *any WARN naming a per-agent note is drift* — is broken by **four** seat
notes, unchanged in kind since 2026-08-08. The honest reading is that the rule was written for a
vault where seat notes were short, and the notes have since become the place where a seat's
cross-seat history is recorded; each exceeds the cap by pointing at other seats' notes, which is
the linkage the vault is for. **The cap is not raised here** — that is a
`scripts/build_graph.py` change and belongs to [[systems-designer]]. The set is kept named so
that the **eleventh** WARN, whenever it appears, is legible as new; the convention has now
called its own next two exceptions correctly.

> **A finding this seat produced by walking into the trap it maintains.** A first draft of the
> row above wrote the doubled-square-bracket link syntax inside a backtick code span, to name
> the thing being counted. The next `--dry-run` reported a **new broken link** from this note
> to a note named `…`. `scripts/build_graph.py` scans link syntax **inside inline code spans**;
> it strips fenced blocks but not backticks. This is a sibling of the open C8 defect
> ([[Workflow Threads]]), which concerns markers inside prose, and it is worth recording
> separately: **you cannot quote wiki-link syntax anywhere in this vault without minting a
> broken link.** The draft was rewritten to say "wiki-link citations" in words. Any future
> note explaining the link syntax must do the same until the scanner skips inline code.
>
> **The sibling hazard, found 2026-09-04 and stated so the rule is two-sided: a wiki-link must
> also sit entirely on ONE LINE.** `agents/Project Change Log.md:125-126`, written by the
> 2026-09-01 session of this seat, wrapped a link to this note across a line break. The scanner
> does not match a link containing a newline, so it was counted as a link to a note literally
> named `Agent` + newline + `Registry`, and the edge from the change log to this registry was
> **silently absent from the graph** — no error, no WARN, just a missing edge in the note that
> indexes the roster. Reflowed 2026-09-04 without changing a word of the prose. **Both hazards
> are properties of `scripts/build_graph.py`, not of Obsidian**, which resolves a wrapped link
> correctly when a human opens the note — which is exactly why neither is visible to the person
> writing it. Until the scanner is fixed: **one line, never inside a code span.**

✔ **The `Project Machinery` broken link is gone.** The 2026-08-04 run reported one broken link
from `agents/obsidian-archivist.md` to a note of that name, which never existed. The 2026-08-08
run's broken-link list is `think-tank/README.md`, `think-tank/multi-agent/20 - Options -
frameworks.md`, and `think-tank/website/interactive-upgrade-spec.md` — none of them in the
agent-memory area. The reference survives in that note only as prose recording that the note
was never created, which is the correct disposition.

**Seventeen notes are awaiting their managed block**, against thirteen on 2026-08-08 and eleven
on 2026-08-04. `build_graph --dry-run` on 2026-08-09 plans edits to:
`BOUNDED_CHANGE_PROTOCOL.md`, **`agents/Claim Map.md`**,
`working/benavides-comment-replies-2026-08-08.md`,
`working/claude-chat-final-review-prompt-2026-08-08.md`,
`working/claude-chat-final-review-prompt-2026-08-09.md`, `prompts/carrying_span_rule.md`,
`lit-review/BIBLIOGRAPHY_TEMPLATE.md`, `analytics/instrument-map-2026-08-08.md`,
`analytics/retrospective-audit-2026-08-08.md`, `analytics/session-manifest-2026-08-09.md`,
`analytics/state-space-resolution-2026-08-09.md`,
`analytics/vault-sessions/2026-08-04-council.md`,
`analytics/vault-sessions/2026-08-08.md`, `analytics/vault-sessions/2026-08-09.md`,
`analytics/daily-research/2026-08-06.md`, `analytics/locked_set/RETRIEVAL_LEDGER.md`,
`analytics/locked_set/SCHEMA.md`. **`agents/Claim Map.md` is still the one that should sting** —
the map has been in the vault since 2026-08-04, has never carried its block, and is therefore
invisible to the graph while being the note most often cited by the others.

**The write-mode run was NOT performed for the third consecutive session, and the cause is
structural rather than circumstantial.** Fourteen of the seventeen planned files are out of
bounds for this pass — `working/`, `prompts/`, `lit-review/`, `analytics/locked_set/` and the
session's own analytics artifacts — and `build_graph.py` offers **no path filter**: it is
whole-vault or nothing. **A managed block is never hand-written**, so no partial run is lawful
either.

**This is now escalated as a defect in `scripts/build_graph.py` rather than carried as a
backlog.** The reasoning: every archivist session operates under scope boundaries, and a tool
that can only run when *no* file in the vault is out of bounds is a tool that can never run.
Three sessions is enough evidence that the backlog will not clear itself. A `--paths` filter (or
a `--only-missing` mode restricted to an explicit list) would make the run lawful in any session.
**Owner:** [[systems-designer]], on Emory's go-ahead.

**Re-measured 2026-08-07 at `7c08dcf`.** `python3 scripts/build_graph.py --dry-run` reports
**117 notes, 231 edges, 0 orphans, 7 files awaiting a managed block, and 7 WARNs.** Three of
the seven WARNs are new since 2026-08-04, and none of them is drift in the sense the
2026-07-31 rule meant:

| WARN | Direct links / cap 4 | Reading |
|---|---|---|
| `agents/Agent Registry.md` | 12 | Expected — index note, and the count rose from 11 as rows were added |
| `agents/Workflow Threads.md` | 9 | Expected — index note |
| `agents/Project Change Log.md` | 8 | **New** — index note; it was under the cap on 2026-08-04 and is not now |
| `agents/obsidian-archivist.md` | 6 | Carried from 2026-08-04 |
| `agents/integrity-officer.md` | 5 | **New** |
| `agents/systems-designer.md` | 5 | **New** |
| `think-tank/multi-agent/_MOC.md` | 8 | Predates the agent-memory area |

The 2026-07-31 rule — *any WARN naming a per-agent note is drift* — is now false three times
over and is **retired here** rather than left to be re-discovered. The honest replacement: the
cap keeps ordinary spokes from becoming hubs, and three seat notes have crossed it because
their adopted-rules sections grew. That is a cap-versus-purpose question for the graph
machinery, not a defect in the notes, and it is escalated in [[Workflow Threads]] rather than
answered by deleting links a reader needs.

✔ **Closed 2026-08-07.** The broken link from `agents/obsidian-archivist.md` to a note named
`Project Machinery` — recorded here on 2026-08-04 — no longer appears. The dry run's
"links to nonexistent notes" list names only three files, all under `think-tank/`, and none
under `agents/`. The dead link was removed in the 2026-08-04 change set; this note carried it
as live for three days.

**Seven notes are awaiting their managed block, not eleven.** The 2026-08-07 dry run plans
edits to `BOUNDED_CHANGE_PROTOCOL.md`, `agents/Claim Map.md`, `prompts/carrying_span_rule.md`,
`lit-review/BIBLIOGRAPHY_TEMPLATE.md`, `analytics/daily-research/2026-08-06.md`,
`analytics/daily-research/2026-08-07.md`, and `analytics/vault-sessions/2026-08-04-council.md`.
Four of the eleven files listed on 2026-08-04 have since received their block through other
change sets; three of today's seven are new files.

**Why the run keeps not happening, stated as a structural fact rather than a preference.**
Four of the seven files — `BOUNDED_CHANGE_PROTOCOL.md`, `prompts/carrying_span_rule.md`,
`lit-review/BIBLIOGRAPHY_TEMPLATE.md`, and (on any future run) anything under `think-tank/` —
sit **outside the archivist's self-merge authority**, which covers `analytics/`, `agents/`,
`moc/` and `HANDOFF.md`. `build_graph` is a whole-vault operation with no path filter, so the
archivist can never land a full run under its own authority: every run needs Emory or a seat
with wider paths. That is why the pending list has been carried forward across four sessions
instead of being discharged, and it is escalated in [[Workflow Threads]] C12.

The notes under `agents/` carry their managed `Map:` blocks as of 2026-07-31, when
`build_graph` was first run over this area after the `807666f` scan-boundary fix. Those
blocks are generated: they are never hand-edited, and a run must leave them byte-identical.

## Maintenance

When any agent's prompt, model, or contract changes, this table and the corresponding note
change in the same commit, and the change is dated and cited in [[Project Change Log]].

## Adopted method rules by seat

Rules the council adopted in session that are now part of a seat's working context. Full
statements live in the seat's own note.

> **Qualification added 2026-08-13, because the sentence above overstates what is true.** "Part
> of a seat's working context" describes where these rules are *recorded*, not where the seat
> *reads*. A seat's read path is its `.claude/agents/` definition plus the `prompts/` files that
> definition enumerates, and eight of the nine definitions never name the seat's own note. Of the
> [[research-analyst]] rules below, only the Carrying-Span Rule is inside that seat's read path,
> and only because it was given its own file in `prompts/`. The [[integrity-officer]] rows are
> the exception that proves it: that seat's definition points at its note by name. Recorded as
> [[Workflow Threads]] **D5**; the remedy is a contract edit and therefore Emory's.

| Seat | Rule | Adopted | Commit |
|---|---|---|---|
| [[research-analyst]] | Fetch-first — attempt the direct fetch before reconstructing from search results | 2026-07-30 | `754ce32` (re-sequenced `e05f834`) |
| [[research-analyst]] | Docket page before document hunt — for any ICSID question, fetch the case-detail page first | 2026-07-31 | `f03a90e` |
| [[integrity-officer]] | Positive control before any HTTP-status objection | 2026-07-31 | `15c8131` |
| [[integrity-officer]] | Fabrication taxonomy extended from six entries to ten | 2026-07-31 | `15c8131` |
| [[research-analyst]] | **Carrying-Span Rule** — every source cited for a proposition, its own included; binds returns and daily research records (R7), not `candidate_claims` | 2026-08-03, into the definition 2026-08-04 | `56cbb75` / `prompts/carrying_span_rule.md` |
| [[research-editor]] | **Carrying-Span Rule clause 6** — relational and superlative claims about a source are propositions and need their own span | 2026-08-03, into the definition 2026-08-04 | `56cbb75` / `prompts/carrying_span_rule.md` |
| [[integrity-officer]] | **Carrying-Span Rule R5 tiers** — mark parity, nonzero-referent parity (its own Amendment 2), degenerate uniformity; tier 4 by hand | 2026-08-03, into the definition 2026-08-04 | `56cbb75` / `scripts/check_marks.py` |
| [[integrity-officer]] | Taxonomy entry 24 — *amendment-stripping* | 2026-08-04 | integrity-officer vetting note, 2026-08-04 implementation session (in-session; not a committed artifact) |
| [[integrity-officer]] | Self-training mandate points at the vault taxonomy instead of enumerating patterns | 2026-08-04 | `.claude/agents/integrity-officer.md` |
| [[council-chairman]] | Member return-path protocol (SendMessage to launcher; route via "main" on bounce) | 2026-07-30, first applied 07-31 | `de7b0fc` |
| [[council-chairman]] | Spend checkpoint immediately after the vetting round | 2026-07-30, first applied 07-31 | `de7b0fc` / `15c8131` |
| [[council-chairman]] | Name the proposition's latest dated refinement when delegating | 2026-07-31 | `f03a90e` |
| [[integrity-officer]] | Taxonomy entry 11 — status-as-record-artifact | 2026-08-01 | `4d5c562` |
| [[council-chairman]] | Standing-conventions block in the delegation template | 2026-08-01 | `4d5c562` |
| [[integrity-officer]] | Taxonomy entries 12–14 — capability-as-corroboration, absolutized heuristic, silent class truncation | 2026-08-02 | `82692a2` |
| [[integrity-officer]] | Taxonomy entries 15–17 — control-inside-the-suspect-set, second-instrument corroboration fallacy, mis-dated internal-authority citation | 2026-08-03 | `e9716c8` |
| [[council-chairman]] | Probe the instruments before writing the agenda | 2026-08-03, first applied 08-04 | `8756859` |
| [[council-chairman]] | An objection is a claim like any other | 2026-08-03 | `1109993` |
| [[research-analyst]] | The carrying-span rule (adopted in text, recorded **unvalidated**) | 2026-08-03 | `56cbb75` |
| [[integrity-officer]] | Taxonomy entries 18–23 + entry 17 extended to mis-located | 2026-08-04 | `51bb7a2` |
| [[research-analyst]] | Four relay method rules (binding on every seat) | 2026-08-04 | `51bb7a2` |
| [[council-chairman]] | Before a ruling asserts what a record line says, quote the whole line | 2026-08-04 | `51bb7a2` |
| [[systems-researcher]] · [[analytics-officer]] | **Path-tagging** — every claim about the instrument carries `[keyword-path]`, `[model-path]` or `[mixed]`; "a claim that cannot be path-tagged is not asserted." Adopted because the costliest error of the R1 session was reasoning from one path's arithmetic about the other path's output | 2026-08-08 | `analytics/instrument-map-2026-08-08.md:3-7` (uncommitted, `fix/restore-council-label`) |
| [[analytics-officer]] | **Re-derive denominators from the files, never from a council record** — two records disagreed with the archive, and the audit reports 14 files / 13 URLs / 12 matters rather than one number | 2026-08-08 | `analytics/retrospective-audit-2026-08-08.md:3-19` (uncommitted) |
| [[integrity-officer]] · [[research-editor]] | **Humanizer output is fail-closed** — a rewriting pass is run with every quotation, citation and pinpoint sentinel-masked, and its output is rejected outright on fabricated quotation, flipped negation, hallucinated rule, or sentinel destruction. On 2026-08-08: 7 substantive replies run, **2 passed and were repaired, 5 rejected, 2 exempt**. **Round 2, 2026-08-09**, on the parity-repair revisions: 3 passages, **0 adopted** — 1 exempt *by construction* (masked, it is a near-pure sentinel chain with nothing to rewrite), 2 rejected at the gate (one dropped two sentences and turned the court's opinions into "the author's opinions"; one destroyed a sentinel). **Cumulative: 10 run, 2 adopted** | 2026-08-09 | `working/benavides-comment-replies-2026-08-08.md:5-6` (uncommitted) |
| [[research-analyst]] | **No item enters the locked validation set on a memo's authority** — primary retrieval only, recorded as externally gated; the set is created **empty of items on purpose** | 2026-08-08 | `analytics/locked_set/SCHEMA.md:1-11`, `analytics/locked_set/RETRIEVAL_LEDGER.md` (uncommitted) |
| [[integrity-officer]] | Taxonomy entry 25 — mutable-reduction citation; every reduction citation carries a commit sha | 2026-08-05 | `3ff5498` / `2026-08-05.md:616`, `:976` |
| [[research-analyst]] | `find` selects a position, not a proposition (house rule 2) | 2026-08-05 | `3ff5498` / `2026-08-05.md:977` |
| [[research-analyst]] | A mis-anchored row is not a null; a PDF `find_matched: false` is a gate artefact; a false URL is a control | 2026-08-05 | `3ff5498` / `2026-08-05.md:978-980` |
| [[council-chairman]] | Before Part 1 asserts anything about the repository, **run the command and paste the output** (fourth iteration) | 2026-08-05 | `3ff5498` / `2026-08-05.md:1012`, `:1026` |
| [[council-chairman]] | Intermediate council part-commits carry `[skip ci]`; the final commit does not — adopted as a stopgap with its own defect stated | 2026-08-05 | `3ff5498` / `2026-08-05.md:981` |
| [[integrity-officer]] | Taxonomy entry 26 — tautological instrument check | 2026-08-06 | `aa48406` / `2026-08-06.md:919` |
| [[integrity-officer]] | Taxonomy entry 27 — scope-mixed screen. **Keeps 27** under the chairman's ruling of 2026-09-13 (first adoption keeps the number); **cite by name, never by number — permanently binding** | 2026-08-06 | `aa48406` / `2026-08-06.md:940`; numbering ruled 2026-09-13, concordance in [[integrity-officer]] |
| [[council-chairman]] | A grep establishes absence from the repository, never from the project | 2026-08-06 | `aa48406` / `2026-08-06.md:943` |
| [[council-chairman]] | Every relay null carries the entity-blind qualification alongside attribute-stripping | 2026-08-06 | `aa48406` / `2026-08-06.md:955` |
| [[council-chairman]] | Before acting on any instruction that names a file and a line, **open the line** — extended from the chairman to **every seat** | 2026-08-07 | `7adfd68` / `2026-08-07.md:968` |
| [[integrity-officer]] | **Taxonomy entry 35 — manufactured residual.** Adopted 2026-08-07 as **27**, colliding with scope-mixed screen; **filed at 35 by the chairman's ruling of 2026-09-13**, under which first adoption keeps the number and every later colliding adoption moves to the tail. **Cite by name — permanently binding** | 2026-08-07 (adopted) · 2026-09-13 (numbered) | `7adfd68` / `2026-08-07.md:975`; numbering ruled 2026-09-13, concordance in [[integrity-officer]] |
| [[council-chairman]] | Elapsed intervals are truncated, never rounded | 2026-08-07 | `7adfd68` / `2026-08-07.md:984` |
| [[research-analyst]] | `find_matched` has three states, not two — the third is *asked nothing* | 2026-08-07 | `7adfd68` / `2026-08-07.md:1000` |
| [[integrity-officer]] | A zero-hit screen is not absence until the synonym is tried | 2026-08-07 | `7adfd68` / `2026-08-07.md:1029` |
| [[integrity-officer]] | **Taxonomy entry 28 — unscreened first-ness claim.** A novelty assertion is an absence claim about the project's own record and carries the same burden as any other. Adopted with a mechanical carrier: the claim states the literals tried, the synonyms tried, the file count, the scope and the commit, in the sentence that makes it | 2026-09-04 | `51a2bae` / `2026-09-04.md:968` (proposed); `687cfde` / `:1148` (adopted); landed `e3d0255` |
| [[council-chairman]] · [[research-analyst]] · **every seat** | **Screen before you assert novelty** — the same rule stated as a writing discipline binding beyond the officer's taxonomy. Triggered by seven live instances in one document, four the chairman's and three the analyst's. The instrument already exists: `wsgrep_at.py` at a base commit, validated against a known positive before its zero is trusted | 2026-09-04 | `1fcc1ab` / `analytics/optimization-log.md:65`; `687cfde` / `2026-09-04.md:1148` |
| [[integrity-officer]] | **Taxonomy entry 29 — off-read-path carrier.** An absence or "only carrier" claim screened over the scope a seat habitually reads (the prose record), then stated over the scope where the fact actually lives. `specs/`, `state/`, `tests/fixtures/` and `.github/` sit outside every seat's default screen roots *and* outside the sweeps measuring uncarried knowledge, so a fact stored there reads as absent twice over. **Countermeasure, deliberately tool-free:** enumerate with `git ls-tree -r <commit>` and no path argument, or name the narrower root set in the sentence and narrow the claim to match | 2026-09-05 | `d969ca4` / `2026-09-05.md:1321`, `:1421` (adopted, officer's amendment); `7fa1ef4` / `analytics/optimization-log.md:71` |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] | **A `check_currency.py` "FAIL … is not a commit" is a statement about the clone, not about the note** — binding from 2026-09-07. No seat may cite that guard's output as a defect in the note it names without first running `git rev-parse --is-shallow-repository`. Adopted after the guard reported three failures against commits that all exist (`373cce6`, `9efafb0`, `ae42639`), on a shallow clone; independently confirmed the same day by the archivist on a complete 1,048-commit history | 2026-09-07 | `34b3970` / `2026-09-07.md` Part VII; archivist confirmation `analytics/vault-sessions/2026-09-07.md` |
| [[integrity-officer]] | **Taxonomy entry 30 — re-implementation drift.** A figure published as a function's output where the function was re-implemented rather than executed, and the re-implementation differs by one operation. Countermeasure: execute against a scratch copy and read the return | 2026-09-11 | `3f25b7f` (proposed, `2026-09-11.md:702`) / `28c0db8` (adopted, `:962`) |
| [[integrity-officer]] | **Taxonomy entry 31 — assumed-remedy claim.** Asserting a repair path *would* restore a record where the path was never executed. Countermeasure: run the remedy in a scratch copy and quote its output, or state it untested | 2026-09-11 | `3f25b7f` (proposed, `2026-09-11.md:704`) / `28c0db8` (adopted, `:962`) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] · **every seat** | **Any claim in a daily record about what a code path does, or would do, carries that path's actual output — executed against a scratch copy and quoted — or is marked UNTESTED in the sentence that makes it.** The operative, practice-side form of entries 30 and 31, adopted as the sitting's Rule 0 optimization item and **expressly deduped** into `analytics/optimization-log.md` rather than added to it | 2026-09-11 | `28c0db8` / `2026-09-11.md:1006-1016` |
| [[integrity-officer]] | **Taxonomy entry 32 — single-window referent clause.** An Amendment 2 referent clause stating where a term's occurrences lie, written from a first-match-only instrument. Countermeasure: the clause names that limit and never states where the term does not occur | 2026-09-12 | `3828137` (proposed, `2026-09-12.md:1102`) / `639c16e` (adopted, `:1376`) |
| [[integrity-officer]] | **Taxonomy entry 33 — self-contradicting adjacent enumeration.** A count disagreeing with the enumeration in the adjacent sentence. Proposed as sub-number `17b/14a`, **adopted as its own entry** on three verified instances in one sitting | 2026-09-12 | `3828137` (proposed, `2026-09-12.md:1112`) / `639c16e` (adopted as 33, `:1377`) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] · **every seat** | **A count of a set the same paragraph enumerates is read back against that enumeration before the paragraph closes** — entry 33 stated as a binding writing discipline; the cheapest check in the set, needing no file, no tool and no second reader | 2026-09-12 | `639c16e` / `2026-09-12.md:1483` |
| [[integrity-officer]] | **Taxonomy entry 34 — premise-in-the-pre-registration.** A follow-up batch's note restates the prior batch's inference as established fact, freezing it into a committed artefact ahead of vetting. Countermeasure: state the premise in the hedged form the prior batch's spans carry, or mark it "inferred, unvetted" | 2026-09-13 | `e256de2` (proposed, `2026-09-13.md:811`) / `203dbf6` (adopted, `:1005`) |
| [[integrity-officer]] | **Taxonomy 32a — boolean-as-count screen record.** A `find_matched` boolean written into a `V` mark's `<term:count>` slot as a numeral. Adopted **as an extension of 32, not a new number**, expressly because of the entry-27 collision history. Countermeasure: a boolean instrument's screen record writes `matched` / `not matched`, never a count | 2026-09-13 | `e256de2` (proposed, `2026-09-13.md:812`) / `203dbf6` (adopted as an extension, `:1005`) |
| [[integrity-officer]] | **Taxonomy entry 36 — untested counterfactual.** Asserting what an alternative code path would produce without executing it. Countermeasure, in the officer's own words: *"a counterfactual over code is executed or it is not filed."* Adopted at the operator-mandated special session of 2026-09-10 as **27** — the third pattern issued that number; filed at **30** on PR #170 while that branch sat unmerged; **filed at 36 by the chairman's ruling of 2026-09-13**, the PR #170 filing being void. **Cite by name — permanently binding** | 2026-09-10 (adopted) · 2026-09-13 (numbered) | `analytics/daily-research/2026-09-10-special-session.md:552`; landed on `main` at `188cabe` (PR #170, merged `3099610`); numbering ruled 2026-09-13, concordance in [[integrity-officer]] |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] · [[systems-designer]] | **No item may be drawn from a pool that carries the instrument's own verdict on that item** — the locked set's item-pool rule, adopted on the supplementary ruling of 2026-09-13 sustaining the batch-1 seat's refusal to draw from the archived digests, and **binding precedent for batches 2 through 9**. Every archive entry has already been screened, scored and surfaced-or-not by the instrument the set exists to measure, so drawing from it does not risk contamination, it guarantees the measurement is taken on items already ruled on. **Accepted instead: the live draw under a capture-witness requirement**, each capture being its own record. **And the consequence that makes it hold:** an item drawn from an active source is **excluded from production screening at the moment of capture**, via a **reservation list the pipeline consults**, with the **exclusion logged per run** — otherwise the production path screens the item the set is measuring it against and the archive defect returns one cycle later by another route | 2026-09-13 | Chairman's supplementary ruling of 2026-09-13; threads **S13** in [[Workflow Threads]] (the rulings record is not itself a file under version control in this repository at the time of filing) |
| [[council-chairman]] | **First adoption keeps the number; every later colliding adoption moves to the tail, never into a gap** — the numbering rule for the fabrication taxonomy, adopted with the ruling that applied it. `main`'s table is canonical because it is the merged and citable record. A number issued twice is resolved by a dated concordance, never by silently renumbering a row a council ruling already names | 2026-09-13 | Chairman's rulings of 2026-09-13, item (a); transcribed verbatim and executed in [[integrity-officer]] (the rulings record is not itself a file under version control in this repository at the time of filing) |
| [[integrity-officer]] | **Taxonomy entry 37 — cross-boundary window attribution.** A fixed-width window straddles a section boundary it does not mark, and content from after the boundary is attributed to the subject before it; the window is accurate and the *attribution* is the defect. **Binding countermeasure: a window containing a section heading is split at the heading, and no span after the heading is attributed to the subject of the span before it, unless a second independently-centred window carries the boundary's other side** | 2026-09-14 | `48d43ca` (proposed, `2026-09-14.md:623`) / `0390fe3` (adopted, `:769`; binding form `:941`) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] | **A candidate literal is screened against the assembled on-state run of every committed window for that page — never against the list of spent finds, and never against a single window.** Adopted as the chairman's Ruling 1 of 2026-09-15, sustained against himself: row 1's window was wholly contained in the stitched union of two windows already committed on 2026-09-13 (overlap 282, union 518, containment `True`), so the row bought **zero** new characters while twenty-one correctly enumerated spent pairs reported it clear. The pair list is the wrong instrument for the occurrence test | 2026-09-15 | `b509f1d` / `analytics/daily-research/2026-09-15.md:1202-1211` |
| [[integrity-officer]] | **Taxonomy entry 38 — exact-match screen generalised to a pattern claim.** A screen by exact-URL or exact-string equality returns a correct answer *at that key*, and the result is then stated at the level of a path class, URL shape or spelling family — unscreened at the scope asserted while looking maximally screened. **Binding countermeasure: an absence claim about a class of locator is screened by the class predicate, never by equality on one member, and the sentence names the predicate it screened.** Proposed **by name only**, the proposing seat expressly declining to number it off a stale vault heading; the number was issued by the chairman | 2026-09-16 | `007909d` (proposed by name, `2026-09-16.md:669`) / `c231022` (number issued, `:1021`; binding form `:1129`) |
| [[integrity-officer]] | **Taxonomy entry 39 — dedup-screen referent inversion.** The required duplication screen runs, **returns the prior entry**, and the hit is characterised as immaterial rather than quoted; the finding is then filed as novel *and* the record reports the project as having missed what it recorded. Countermeasure: a dedup screen is discharged by quoting the headline of every line it returned, never by characterising them. **Numbered by the proposing seat off a heading it verified was current** — the one sitting in this window on which D15 did not fire. | 2026-09-17 | `analytics/daily-research/2026-09-17.md:887` (proposed, `226d697`), `:1275` (adopted, `710842c`) |
| [[integrity-officer]] | **Taxonomy entry 40 — stale-population screen record.** A screen's population figure is carried from an earlier session and restated as counted at the commit the screen names, while the hit counts are genuinely recomputed; the hits being right is what makes it invisible. Countermeasure, in the analyst's tightened and adopted form: the population is printed by the pass that produces the hits, in the same output, adjacent to them. Proposed **by name only**. | 2026-09-18 | `analytics/daily-research/2026-09-18.md:906` (proposed by name, `af479da`), `:1195` (adopted, `018c1f1`) |
| [[integrity-officer]] | **Taxonomy 34a — licence-in-the-pre-registration.** A pre-registration states what an outcome *"decisively"* establishes at a strength the row cannot carry; because the note is never edited, the overstatement is frozen and can only be withdrawn. Adopted **as an extension of 34, not a new number**, expressly because of this table's collision history — the second time that precedent has governed. Proposed **by name only**. | 2026-09-18 | `analytics/daily-research/2026-09-18.md:904` (proposed by name, `af479da`), `:1203` (adopted as an extension, `018c1f1`) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] · **every seat** | **A screen's population is printed by the pass that produces its hits, in the same output, adjacent to them — never re-derived in a second command and never carried between sessions.** Entry 40 stated as a binding writing discipline, tightened by the analyst from "re-derived in the same session" because *"a count re-derived in a second command is a second observation of a tree that may have moved."* Corroborated the same day by three seats producing three numbers for one screen while all three were silent about the unit. | 2026-09-18 | `analytics/daily-research/2026-09-18.md:1003` (tightening), `:1191-1199` (adopted in the tightened form, `018c1f1`) |
| [[council-chairman]] · [[research-analyst]] | **Nothing contested, and no "decisive", goes into a pre-registration** — a pre-registered licence is written at the weakest form that still makes the row a test, because a falsification condition does its work by being pre-committed, not by being strong. Extension 34a stated as a binding writing discipline; the chairman recorded the instance against himself as much as against the analyst. | 2026-09-18 | `analytics/daily-research/2026-09-18.md:1339` (binding form, `018c1f1`) |
| [[integrity-officer]] · [[research-analyst]] · **every seat** | **An occurrence count offered in support of a proposition excludes loci whose content is a screen record for the same term, and says how many were excluded** — *zero-screen counted as a carrier*, **adopted as binding practice and deliberately left unnumbered**, the entry-27 collision being cited as the reason no number was taken. The record's report of a term's absence otherwise becomes, to a grep, the term's presence. It fired on the analyst the day it was named. | 2026-09-19 | `analytics/daily-research/2026-09-19.md:879` (proposed by name, `b267efd`), `:1323-1326` (adopted as binding practice, unnumbered) |
| [[integrity-officer]] | **Taxonomy entry 41 — invented limb.** A seat attributes to a cited internal authority a proposition that authority does not contain — typically by imposing a "first limb / second limb" structure on a document that has neither — and reports the manufactured limb as contradicted or in doubt. The locator is correct and checkable, which is what makes it pass. **Binding countermeasure, in the chairman's adopted form with the analyst's amendment: a sentence putting a cited internal authority in doubt quotes verbatim, at a pinpoint, the LIMB, PREMISE, GROUND, PRONG OR BRANCH it contests, before contesting it.** The widening beyond *limb* is load-bearing — the generating instance used the word *premise*, so an entry keyed to *limb* would have been evaded by its own instance. **Numbered by the proposing seat off a heading it opened and verified current.** | 2026-09-20 | `analytics/daily-research/2026-09-20.md:991` (proposed, `1d6e3e7`), `:1238` (amendment), `:1315` (adopted, `1d6e3e7`), `:1508` (binding form) |
| [[integrity-officer]] | **Taxonomy 40a — unit-swapped screen record.** A screen publishes **line** counts under an explicit "occurrences" label, or the reverse; population and scope are correct and only the unit is misdeclared, so the figure is unfalsifiable from the page. Adopted **as an extension of 40, not a new number** — the **third** time the entry-27 collision history has governed that choice, after 32a and 34a. **Binding countermeasure, as the analyst amended it: a screen record names its unit and its flag in the same clause as its number, exclusion arithmetic is done in the unit it was measured in, and where a screen restates figures on which a prior sustained correction depends it states expressly whether that correction is unchanged.** The amendment's ground, which the chairman called the sharper half of the entry: a unit swap **can silently retire a correction the council has already sustained** and so read as substantive news. | 2026-09-20 | `analytics/daily-research/2026-09-20.md:995` (proposed as an extension, `1d6e3e7`), `:1240` (amendment), `:1323` (adopted, `1d6e3e7`), `:1508` (binding form) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] · **every seat** | **Three procedures, proposed by the analyst against itself and adopted by the chairman.** (a) **Every string inside a `supporting_quote` or a `Q` mark is pasted back into the named file and its occurrence count printed before filing.** (b) **Every nonzero cell in a dedup screen has its lines enumerated by locator with their headline, never characterised** — entry 39's countermeasure, now mandatory rather than advisory. (c) **Every count in prose is computed in the session or deleted.** The chairman recorded what (c) alone would have caught the same day: *"eleven-word", written four times and counted never.* | 2026-09-21 | `analytics/daily-research/2026-09-21.md:1353-1359` (`da5cb53`; close-out landed on `main` at `7703720`, the merge commit for #208 — written without the `sha, PR #n` token for the reason given in [[Workflow Threads]] **D21**) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] | **Amendment 2 carries no qualifier — *every* nonzero screened term gets a referent clause, not every one a seat relies on.** Adopted after the qualifier's cost was measured on the day: the seat's own screen put `STATE_OF_THE_ANSWER.md:9` — the very finding it was arguing about — in front of it as a bare count, and it read past the column boundary. | 2026-09-21 | `analytics/daily-research/2026-09-21.md:1360-1363` (`da5cb53`) |
| [[integrity-officer]] · [[research-analyst]] · **every seat** | **An absence claim about the tracked tree carries its exclusion inside the sentence — "no carrier other than this council's own screen records" — and names the screen-record loci** — *screen-record self-falsification*, **adopted unnumbered** and routed to the vault's pending block, the unwritable-table reason being given expressly. **Adopted with it, the analyst's narrower mechanical variant: a dedup screen record carries the line count of `analytics/insights.jsonl` at which it was run, and states that filing the entry falsifies it.** The variant was proposed against the analyst's own artefact after eight terms reported at 0 lines were all contained in the insight about to be appended. | 2026-09-22 | `analytics/daily-research/2026-09-22.md:946` (proposed by the officer, `a814d18`), `:1218` (analyst's variant, `a9bc44f`), §6.4 (both adopted unnumbered, `67ef197`) |
| [[council-chairman]] · [[research-analyst]] · **every seat** | **A search artefact is read twice — once per call against that call's question, and once WHOLE, against every proposition the memo advances, before the memo is filed** — *one-pass artefact read*, **proposed by name and deliberately left unnumbered**, the chairman giving the reason in terms: *"a second number issued blind into the same unwritable table is how the entry-27 collision happened."* Instance: `0920-N5`. | 2026-09-20 | `analytics/daily-research/2026-09-20.md:1334` (proposed by name, no number taken, `1d6e3e7`) |
| [[council-chairman]] · **every seat** | **Before any seat writes that a channel is unavailable, it names the instrument and probes THAT instrument.** *"'Fetch is dead' is a fact about `curl` and the fetch service. It is not a fact about retrieval."* Adopted after the chairman found that the one thing the session most needed verified — CI run conclusions and job logs — had been two API calls away for forty days while he had declared it out of reach. | 2026-09-23 | `analytics/daily-research/2026-09-23.md:1821` (adopted, binding from 2026-09-24, `e05811d`) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] | **Every proposed pre-registration row carries the integrity officer's §4(2) test answered, or it is not proposed** — *does the row have a pre-registered outcome that would change a council decision, and a falsifier the council would act on?* Made standing at the analyst's request rather than left in one day's vetting note; the chairman adopted it as better than anything either seat brought to a pre-registration that day, and recorded that nobody had filed it as an objection. | 2026-09-23 | `analytics/daily-research/2026-09-23.md:1934`, `:1937` (adopted, `dbaa2c8`) |
| [[research-analyst]] · [[council-chairman]] | **The register-window class test redrawn, the chairman's own wording overturned.** Class (A′) is no longer *"the window does not contain a case name, a document designation and a date"* — the analyst showed that a *"recently added"* panel carries exactly those three, so the test admitted the object it was written to exclude. **Adopted in its place: at least two complete register triples for different cases, the `find` literal sitting inside a case-number parenthetical, and a terminating boundary on at least one side.** | 2026-09-24 | `analytics/daily-research/2026-09-24.md:1083` (adopted, `5fa964d`) |
| [[council-chairman]] · [[research-analyst]] · **every seat** | **The anchor-quote rule: a memo proposing an instrument parameter carries the carrying span inline, by file and `records[i]`, in the sentence making the proposal.** Adopted from the analyst after the chairman's attack on it failed. Expressly **not** a new rule — `prompts/carrying_span_rule.md` item 3 applied to a proposal rather than a proposition, a pinpoint in the wrong paragraph being the failure that rule already names. | 2026-09-24 | `analytics/daily-research/2026-09-24.md:1088` (adopted, `5fa964d`) |
| [[council-chairman]] · **every seat** | **Six elements are the general form for every suspension in `state/research_log.json`**: date and actor; scope named narrowly; the failure in one clause; an **explicit non-null clause**; the last substantive observation pinned; and a checkable resumption condition. Adopted on the day the 2026-08-06 weekly cadence was suspended and thread 13's watch re-adopted at monthly, on the analyst's finding that **suspension and lapse are otherwise indistinguishable in the artefacts** and these six are what distinguish them. | 2026-09-24 | `analytics/daily-research/2026-09-24.md:1168` (adopted, `5fa964d`) |
| [[council-chairman]] · [[research-analyst]] · [[integrity-officer]] | **A member's artefact may be handed off by path plus sha256 rather than pasted into the record — that is compliance, not a shortcut — provided the chairman verifies the hash on both sides and commits the file himself.** Adopted over the analyst's refusal to paste 22.8 KB into a record whose length was that day's own agenda item; the chairman verified `414ecdab…` before and after the copy and recorded that the one-author-of-record property then rests on a verified hash rather than on a paste. | 2026-09-25 | `analytics/daily-research/2026-09-25.md:644-646` (adopted, `1ff7078`) |
| [[council-chairman]] | **A reporting-only length line in every close-out** — total bytes, the chairman-written share where attributable, `NOT ATTRIBUTABLE` where not, and the prior session's figures beside them. **No ceiling, no gate, no exemptions;** revisit a ceiling only after five sessions if the series has not bent, and if one is ever adopted the "errors against myself" sections are excluded by name. **Adopted in preference to a ceiling because the 2026-08-06 shortness instruction was measured to have produced a 6.2× rise** — *"a number attached to a failed exhortation is a failed exhortation with a number."* The adopted shape is the one the analyst argued has always bitten in this council: **not a rule but a measured figure a later session has to reproduce.** | 2026-09-25 | `analytics/daily-research/2026-09-25.md:722` (adopted, `1ff7078`); first entry at `:6.9`, and see the archivist's caveat of 2026-09-25 below |

The taxonomy's canonical statement is the table in [[integrity-officer]], one
citation per entry. It exists because the in-session recitation of the taxonomy was four to
thirteen entries short on 2026-08-02, 08-03 and 08-04 — the seat is directed to read the
table rather than restate the list from memory.

## Change log

- **2026-12-16 (archivist session — record 41)** — **No roster change and no contract change, the
  twenty-fifth consecutive session.** Audited against `3d03215d` (`origin/main`) on the complete
  **3,314**-commit history after `git fetch --unshallow`; the clone arrived shallow at **138** with
  `HEAD` detached, the **thirty-fourth** consecutive recurrence. The currency query was run from
  `07f1e69e`, the merge of #391 and the last sitting that LANDED (2026-12-13), not from the machine
  anchor — which reads `8252f829`, today's council merge. True window **50** commits.
  `git log 07f1e69e..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**.
  **This session's roster verification went past the table to the files it names:** all **10**
  prompt files and all **9** vault notes the roster at `:175-186` cites were tested individually
  for existence and all resolve. Four seats declare Opus 5 (chairman, research analyst, systems
  designer, site experience) and five declare Opus 4.8; `python3 scripts/check_models.py` exits
  **0** across 12 flowchart cards. **D5 unchanged at day 125** — only `integrity-officer.md` of the
  nine definitions in `.claude/agents/` names its own vault note, and `.claude/agents/` is unchanged
  since `ae1f04b3` (2026-08-05), **133 days**. **D6, twelfth observation, stays closed:**
  `get_session` returns `configured_model`, `session_context.model` and
  `external_metadata.last_served_model` all `claude-opus-5` against
  `.claude/agents/obsidian-archivist.md:3` stating Claude Opus 4.8 — the declaration and the runtime
  read different settings, settled 2026-10-04. Full record:
  `analytics/vault-sessions/2026-12-16.md`.

- **2026-12-13 (archivist session — record 40)** — **No roster change and no contract change, the
  twenty-fourth consecutive session.** Audited against `a4eb08b8` (`origin/main`) on the complete
  **3,260**-commit history after `git fetch --unshallow`; the clone arrived shallow at **147** with
  `HEAD` detached, the **thirty-third** consecutive recurrence. **The currency query was run from
  `630086e6`, the merge of #385 and the last sitting that LANDED (2026-12-10), not from the machine
  anchor** — which reads `48e53f2b`, today's council merge. True window **43** commits. **D10**,
  eighth consecutive sitting. `git log 630086e6..origin/main -- .claude/agents/ prompts/
  src/models.py` returns **no commit**; `scripts/check_models.py` exits **0** over 12 flowchart
  cards; `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05), **130 days**.
- **2026-12-13 — the roster is correct and the document that describes it is not.** `COUNCIL.md`,
  last touched `939deaa` (2026-08-03), **132 days**, names **none** of the nine seats — a
  case-insensitive search for each of the nine agent names returns zero hits. Its daily-council
  roster at `:76-78` lists **five** participants against nine definitions in `.claude/agents/`;
  the obsidian archivist, systems designer and site-experience seats appear nowhere in it, and the
  systems researcher is described at `:24` but absent from the roster. Its model table at `:64-68`
  omits the two Opus 5 seats created since. **No seat owns the file**, which is the reason it
  drifted rather than an excuse for it. Escalated to Emory as an ownership question;
  `agents/Workflow Threads.md` board entry 2026-12-13.
- **2026-12-13 — D5 unchanged at 1 of 9, day 122, and the gap now has a named consequence.** Only
  `.claude/agents/integrity-officer.md` names its own vault note. This seat's own definition is 36
  lines and never names `agents/obsidian-archivist.md`, where its binding merge procedure lives, so
  a sub-agent invocation cannot reach the procedure written to stop it repeating the 2026-10-16
  self-merge breach. Recorded in `agents/obsidian-archivist.md` under *Canonical training*.
- **2026-12-10 (archivist session — fortieth deployment)** — **No roster change and no contract
  change, the twenty-third consecutive session.** Audited against `2d6900f6` (`origin/main`) on the
  complete **3,210**-commit history after `git fetch --unshallow`; the clone arrived shallow at
  **152** with `HEAD` detached, the **thirty-second** consecutive recurrence. **The currency query
  was run from `963a25ea`, the anchor of the last sitting that LANDED (2026-12-04), not from the
  machine anchor** — which reads `c6023e32`, today's council merge, and measures nothing about this
  seat. True window **112** commits. **D10**, twelfth session running, and the warning at the head
  of this note is why.
  **No contract drift.** `git log 963a25ea..origin/main -- .claude/agents/ prompts/ src/models.py`
  returns **no commit**; `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05), **127 days**.
  All nine definitions re-read against their vault notes. `src/models.py` unchanged:
  `CHAIRMAN_MODEL`/`HEAVY_MODEL` `claude-opus-5`, `UTILITY_MODEL`/`FALLBACK_MODEL`
  `claude-opus-4-8`, `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001`.
  `scripts/check_models.py` exits **0** over 12 flowchart cards. **No model drift.**
  - **D6, tenth observation — and it stays an observation.** `get_session` returns
    `configured_model`, `session_context.model` and `external_metadata.last_served_model` all as
    `claude-opus-5`, against `.claude/agents/obsidian-archivist.md:3` stating Claude Opus 4.8.
    **Model lines stay as written**, per 2026-08-16 and settled 2026-10-04: the routine's model
    comes from the trigger and the definition governs the subagent seat.
  - **D5 re-run, still 1 of 9**, measured file by file: only
    `.claude/agents/integrity-officer.md` names its own vault note. Day **119**.
  - **The sitting of 2026-12-07 did not happen.** `0 15 */3 * *` made it a step day; there is no
    record for it on any of **356** refs, no branch, and no archivist PR between **#375** and this
    one. **D34, not D36** — and distinguishing the two mattered, because the remedies differ.
  - **Rule 19 adopted** in [[obsidian-archivist]] — every path the vault's agent notes cite is
    existence-tested mechanically, and every flag is read before it is written up. **276**
    citations across all eighteen files in `agents/` and `.claude/agents/`; **two** flagged;
    **both false positives**, one a deliberately-cited non-existent file (integrity-officer
    taxonomy 29), one a dated 2026-08-22 row whose path `74bd60c5` later removed. **Zero genuine
    stale path citations in the project's agent memory** — the first exhaustive measurement of that.
  - **Rule 10's scope and predicates pinned, against this seat's own prior sitting.** The
    2026-12-04 sweep ran the count test over **23** files and reported *"swept vault-wide and
    clean"*; the real boundary is **120** notes and the rule requires count **and** span. Re-run
    correctly: **three** non-conformant notes, the same three rule 10 was adopted on forty days ago.
    [[Workflow Threads]] **D42**.
  - **D41 opened** — `analytics/council-log.md` carries its newest entry last. Owner:
    council-chairman. Not previously in the vault.
  - **Deliverable-drift sweep, clean and checked at source, not by commit count.** Across the
    112-commit window `README.md`, `METHODOLOGY.md`, `COUNCIL.md`, `scripts/site_templates/`,
    `prompts/`, `scripts/`, `.github/`, `moc/` and `views/isds-workflow-3d/workflow.json` moved
    **zero** times; `docs/` once (`8d17f310`, automated weekly digest) and `HANDOFF.md` once
    (`ec40ceda`, the 12-04 sitting's own). `src.sources.all_sources()` returns **10**;
    `node tools/isds-workflow-3d/validate.mjs` exits 0 at 10 chips / 30 cards / 44 edges and reports
    the SVG template fresh; `README.md:56` *"the ten sources"* true.
  - **D40 reproduced at 33 files** (was 32), reverted with `git checkout -- docs/`. **D20** red on
    `main` at `c6023e32`, day **87**, pinned constants drifted +1 each in six days.
- **2026-12-04 (archivist session — thirty-ninth deployment)** — **No roster change and no
  contract change, the twenty-second consecutive session.** Audited against `963a25ea`
  (`origin/main`) on the complete **3,097**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **156** with `HEAD` detached, the **thirty-first** consecutive recurrence.
  `main` moved during the sitting (`0a3ff800` → `963a25ea`, one automated scholar-intake commit).
  **The currency query was run from `a015ff2a`, the anchor of the last sitting that actually
  LANDED (2026-11-25), not from the machine anchor** — the machine anchor read `ae0f55aa`, three
  commits back, which is today's council merge and measures nothing about this seat. The true
  window is **147** commits, and the D10 warning at the head of this note is why.
  **No contract drift.** `git log a015ff2a..origin/main -- .claude/agents/ prompts/ src/models.py`
  returns **no commit**; `.claude/agents/` is unchanged since `ae1f04b3` (2026-08-05), **121 days**.
  All nine definitions re-read by hand against their vault notes. `src/models.py` unchanged:
  `CHAIRMAN_MODEL`/`HEAVY_MODEL` `claude-opus-5`, `UTILITY_MODEL`/`FALLBACK_MODEL`
  `claude-opus-4-8`, `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001`.
  `scripts/check_models.py` exits **0** over 12 flowchart cards. **No model drift.**
  - **D6, ninth observation — and it stays an observation, not a correction.** `get_session`
    returns `configured_model`, `session_context.model` and `external_metadata.last_served_model`
    all as `claude-opus-5`, against `.claude/agents/obsidian-archivist.md:3` and `:24` stating
    Claude Opus 4.8. **Model lines stay as written, per 2026-08-16 and settled 2026-10-04:** the
    routine's model comes from the trigger and the definition governs the subagent seat, so the two
    are not reading the same setting. All nine definitions declare `model: opus`, a tier and not a
    version (`scripts/check_models.py:36-39` documents this as the project's convention).
  - **D5 re-run, still 1 of 9**, measured case by case rather than by vocabulary: only
    `.claude/agents/integrity-officer.md` names its own vault note. Day **113** by the count this
    entry has kept since 2026-11-01.
  - **The session's finding is again the landing, and it is now five branches wide.** **D36** is in
    the worst state it has held: `vault/archivist-2026-11-28` (**PR #365**),
    `vault/archivist-2026-12-01` (**#369**) and the council's `2026-11-30`, `2026-12-01`,
    `2026-12-02` (**#367**, **#368**, **#370**) all carry unmerged work, and all five read
    `mergeable_state: dirty` today. **Three days of council research — 11-30, 12-01, 12-02 — are
    absent from `main`**, which jumps from `analytics/daily-research/2026-11-29.md` to
    `2026-12-03.md`. Full measurement in [[Workflow Threads]] **D36**.
  - **Two stranded corrections rescued by hand into the authorised path.** **Rule 17** (a failed
    job's run log licenses only the loss the log actually measures) and the **D37 retraction** were
    written by the 2026-11-28 sitting as `cf0dac32` and never reached `main`. Both are landed here,
    **re-verified at source** (`analytics/fetch-results/2026-11-25-daily.json` reads
    `"requested": 5, "completed": 3`) rather than inherited, per rule 4. The branches themselves
    were **not** bundled — see rule 18.
  - **Rule 18 adopted** in [[obsidian-archivist]] — *land the record that reports the failure
    first, minimally and in-scope; rescue bundled work separately.* Earned from the 2026-12-01
    sitting, whose bundling of 11-28's record into its own branch meant one refusal stranded both.
  - **A count defect in this seat's own note, found and fixed.** `agents/obsidian-archivist.md:178`
    carried **three** disagreeing numbers at once — lead sentence *"Fifteen rules"*, read-back
    sentence *"fourteen"*, enumeration **sixteen**. Corrected to **eighteen** with the read-back
    actually performed by listing and counting the items. Rule 9's failure mode, third instance in
    that one paragraph.
  - **D40 opened** — `scripts/check_site_sync.py` exits 0 saying `docs/` is in sync and leaves
    **32 modified files** under `docs/` behind in a clean tree. Found by running it; reverted with
    `git checkout -- docs/`. Owner: systems-designer / site-experience.
  - **Managed-block invariant swept vault-wide, clean.** 23 files carry exactly one matched
    delimiter pair; no note carries a second occurrence, which is the shape the quoting hazard
    would take. `moc/` hubs carry none by design (`scripts/build_graph.py:52`).
  - **Deliverable-drift sweep, clean.** Across the 147-commit window `README.md`, `METHODOLOGY.md`,
    `COUNCIL.md`, `scripts/site_templates/`, `prompts/` and
    `views/isds-workflow-3d/workflow.json` moved **zero** times; `docs/` moved once
    (`9b21cc25`, the automated weekly digest) and `HANDOFF.md` once (`758a73fd`, the 11-25 sitting's
    own). `scripts/check_site_sync.py` reports `docs/` in sync.

- **2026-11-25 (archivist session — thirty-sixth deployment)** — **No roster change and no
  contract change, the twentieth consecutive session.** Audited against `a015ff2a`
  (`origin/main`, clean tree) on the complete **2,951**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **118** with `HEAD` detached, the
  twenty-eighth consecutive recurrence. `git log 1ca3e196..a015ff2a -- .claude/agents/ prompts/
  src/models.py` returns **no commit** across the 67-commit window, and `.claude/agents/` has been
  unchanged since `ae1f04b3` (2026-08-05) — **112 days**. All nine Model lines re-read by hand,
  definition against vault note: `claude-opus-5` for council-chairman, research-analyst,
  site-experience and systems-designer; `claude-opus-4-8` for analytics-officer,
  integrity-officer, obsidian-archivist, research-editor and systems-researcher. All nine declare
  `model: opus`, a tier and not a version. `scripts/check_models.py` exits **0** over 12 flowchart
  cards. **A new check this session, and it passed:** every one of the ten `prompts/` files the
  nine definitions enumerate exists on disk — `carrying_span_rule.md`, `council_calibration.md`,
  `council_chairman.txt`, `council_reconvene.txt`, `council_roundtable.txt`, `council_security.txt`,
  `daily_council_protocol.md`, `research_analyst.txt`, `research_editor.txt`,
  `systems_researcher.txt` — so **no definition binds a prompt that is not there**. (The three
  `prompts/` files no definition names are `classifier.txt`, `classifier_v2.txt` and `triage.txt`,
  which belong to the pipeline's lanes rather than to a seat.) **D6 was deliberately not
  re-tested**, per its own documented-and-closed condition that the runtime be re-queried only if
  `.claude/agents/` or `src/models.py` changes; both returned zero commits.
  **The session's finding is not in the roster but in a seat's read path and a seat's domain.**
  **D5** was re-tested at day 114 and, for the first time, measured against
  `scripts/holdout_set.json` **case by case** rather than by vocabulary: two of the four
  out-of-sample positives (`loewen_v_us`, `mondev_v_us`) have **zero** occurrences anywhere in the
  research analyst's context, and the two that appear (`apotex_v_us`, `pm_v_uruguay`) appear for
  unrelated reasons and are never identified as holdout positives — so the precondition of the
  2026-08-03 failure is intact. Definitions naming their own vault note: still **1 of 9**.
  Separately, **D37** was opened for a `fetch-relay` write-back race the council had diagnosed
  three times and the vault had never recorded. Full record:
  `analytics/vault-sessions/2026-11-25.md`; threads [[Workflow Threads]]; dated history
  [[Project Change Log]].

- **2026-11-22 (archivist session — thirty-fifth deployment)** — **No roster change and no
  contract change, the nineteenth consecutive session.** Audited against `1ca3e196`
  (`origin/main`, clean tree) on the complete **2,884**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **139** with `HEAD` detached, the
  twenty-seventh consecutive recurrence.
  `git log f272ce32..1ca3e196 -- .claude/agents/ prompts/ src/models.py` returns **no commit**
  across the **284**-commit window. `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05),
  **108 days**. All nine seats re-read by hand, definition against vault note: `claude-opus-5` for
  council-chairman, research-analyst, site-experience and systems-designer; `claude-opus-4-8` for
  analytics-officer, integrity-officer, obsidian-archivist, research-editor and systems-researcher.
  All nine declare `model: opus`, which selects a tier and not a version. `scripts/check_models.py`
  exits **0** over 12 flowchart cards; `COUNCIL.md:62-68` matches `src/models.py:26-32`.
  **No model drift.**
  **The session's finding is not in the roster but in the landing:** the **2026-11-19** sitting was
  stranded on `origin/vault/archivist-2026-11-19` behind the still-open **PR #341**, and is landed
  here as `b9224999` by cherry-picking its own in-scope commit `e2d60664` alone. New thread
  **D36** in [[Workflow Threads]]; **rule 15** adopted in [[obsidian-archivist]]; **step 5** added
  to that note's binding merge procedure. **D5 unchanged, still 1 of 9** — only
  `.claude/agents/integrity-officer.md` names its own vault note, so for eight of nine seats the
  adopted method rules live in a file the definition never points at. **D6, eighth observation** —
  `get_session` returns all three model fields as `claude-opus-5` against a definition stating
  Claude Opus 4.8; Model lines stay as written per the 2026-08-16 decision.

- **2026-11-19 (archivist session — thirty-fourth deployment)** — **No roster change and no
  contract change, the eighteenth consecutive session.** Audited against `bc55080`
  (`origin/main`, clean tree, `HEAD` == `origin/main` after fetch) on the complete **2,820**-commit
  history after `git fetch --unshallow`; the clone arrived shallow at **167** with `HEAD`
  detached, the twenty-sixth consecutive recurrence.
  `git log f272ce32..origin/main -- .claude/agents/ prompts/ src/models.py` returns **no commit**
  across the 220-commit window. `.claude/agents/` unchanged since `ae1f04b3` (2026-08-05),
  **106 days**.
  - **All nine Model lines re-read by hand, definition against vault note, per rule 1** — and all
    nine agree: `claude-opus-5` for [[council-chairman]], [[research-analyst]],
    [[site-experience]], [[systems-designer]]; `claude-opus-4-8` for [[analytics-officer]],
    [[integrity-officer]], [[obsidian-archivist]], [[research-editor]], [[systems-researcher]].
    All nine declare `model: opus`, a tier alias and not a version — the whole of **D6**.
    `scripts/check_models.py` exits **0** over 12 flowchart cards; `COUNCIL.md:65-68` matches
    `src/models.py:26-32` exactly; `prompts/` names no model id. **No model drift.**
  - **D6, eighth observation** — this session's trigger
    (`trig_01AxNWepeGr38i7D4Nq6jDVV`) stores `model: claude-opus-5`, against
    `.claude/agents/obsidian-archivist.md:3` and `:24` stating Claude Opus 4.8. Model lines stay as
    written, per 2026-08-16 and settled 2026-10-04: the routine's model comes from the trigger and
    the definition governs the subagent seat, so the two are not reading the same setting.
  - **D5 re-run, still 1 of 9** — only `.claude/agents/integrity-officer.md` names its own vault
    note. Day **98** by the count this entry has kept since 2026-11-01.
  - **A defect in this note's own 2026-11-07 entry, found and fixed.** That entry records *"Rule 13
    adopted in [[obsidian-archivist]]"* and the rule did land in the enumeration — but the
    enumeration's **lead count was never re-read against it**, so that note opened with *"Twelve
    rules"* for twelve days while holding thirteen. Corrected today to **fourteen** with the
    read-back performed, which is the one command the discipline from `639c16e` requires. **Rule 9's
    failure mode, one layer in:** the rule reached the list, and the sentence that counts the list
    did not reach the rule.
  - **Rule 14 adopted** in [[obsidian-archivist]] — *a nonexistent note named in a live index
    note goes in inline code, not link syntax; and check the parser before blaming the author.*
    Earned three times in one sitting: [[Workflow Threads]] had carried **D35**'s two missing
    targets in bare link syntax since 2026-11-07, this seat's first draft of the rule
    mis-attributed two parser artefacts to their authors, and the draft then created a broken link
    to a note called `…` by naming the syntax in the syntax.
  - **Two threads escalate, none opened** — **D34** (one missed sitting is now **four**:
    11-04, 11-10, 11-13, 11-16, a **twelve-day** blind window, and the council sat on three of
    those four days, which newly discriminates *trigger dropping steps* from *run died*) and
    **D35** (nine carriers, of which **two** are defects; the real one is **124** days old).
  *Audited against `bc55080`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`, `COUNCIL.md`, `analytics/vault-sessions/`.*
- **2026-11-07 (archivist session — thirty-third deployment)** — **No roster change and no
  contract change, the seventeenth consecutive session.** Audited against `f272ce32`
  (`origin/main`, clean tree) on the complete **2,600**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **139**, the twenty-fifth consecutive
  recurrence. `git log d358c426..origin/main -- .claude/agents/ prompts/ src/models.py` returns
  **no commit** across the 101-commit window. `.claude/agents/` unchanged since `ae1f04b3`
  (2026-08-05), **94 days**.
  - **All nine Model lines re-read by hand, definition against vault note, per rule 1** — and all
    nine agree: `claude-opus-5` for [[council-chairman]], [[research-analyst]],
    [[site-experience]], [[systems-designer]]; `claude-opus-4-8` for [[analytics-officer]],
    [[integrity-officer]], [[obsidian-archivist]], [[research-editor]], [[systems-researcher]].
    `scripts/check_models.py` exits **0** over 12 flowchart cards independently. **No model
    drift.**
  - **D6, seventh observation** — `get_session` returns `configured_model`,
    `session_context.model` and `external_metadata.last_served_model` all **`claude-opus-5`**,
    against a definition stating Claude Opus 4.8. Model lines stay as written, per 2026-08-16.
  - **D5 re-run, still 1 of 9** — only `.claude/agents/integrity-officer.md` names its own vault
    note. The method rules each seat has adopted are recorded in `agents/`, which no definition
    but that one points at.
  - **Rule 13 adopted** in [[obsidian-archivist]] — *a census of a falsified mechanism's carriers
    is incomplete until it has swept `agents/`.* Earned: the 2026-11-06 council counted four
    carriers of the squash-merge mechanism and missed [[Workflow Threads]] **D28**, this seat's
    own, landed `27cf2339` seven weeks after the 2026-09-07 falsification. Corrected in place
    today with the parent-count measurement (**201 of 206** PR landings on `main` are two-parent).
  - **Two threads opened** — **D34** (this seat produced nothing on its scheduled 2026-11-04 step
    day: no record, no branch, no commit, while the council landed a 168,525-byte record that day)
    and **D35** (`scripts/build_graph.py` reports five files with links to nonexistent notes, of
    which three are parser artifacts — escaped pipes at `:83`, un-stripped inline code at `:81` —
    and the one real defect at `think-tank/website/interactive-upgrade-spec.md:23,:43` is now 112
    days old).
- **2026-11-01 (archivist session — thirty-second deployment)** — **No roster change and no
  contract change, the sixteenth consecutive session.** Audited against `d358c426`
  (`origin/main`, clean tree) on the complete **2,499**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **120** with `HEAD` detached, the
  twenty-fourth consecutive recurrence. `git log 37375be0..origin/main -- .claude/agents/ prompts/
  src/models.py` returns **no commit** across the 37-commit window. `.claude/agents/` has now been
  unchanged since `ae1f04b3` (2026-08-05), **88 days**.
  - **Model statements re-read seat by seat, definition against vault note, all nine — and the
    read was done by hand rather than inferred from the guard, per rule 1.** Every note agrees
    with its definition: `claude-opus-5` for [[council-chairman]], [[research-analyst]],
    [[site-experience]] and [[systems-designer]]; `claude-opus-4-8` for [[analytics-officer]],
    [[integrity-officer]], [[obsidian-archivist]], [[research-editor]] and
    [[systems-researcher]]. All nine declare `model: opus`, which selects a tier and not a
    version — the whole of **D6**. `scripts/check_models.py` exits 0 over **12** flowchart cards;
    `COUNCIL.md:65-68` matches `src/models.py:26-32` exactly; `prompts/` names **no** model id, so
    there is nothing there to drift.
  - **D6, seventh observation from this seat.** `get_session` reports `configured_model`,
    `session_context.model` and `external_metadata.last_served_model` all **`claude-opus-5`**,
    against `.claude/agents/obsidian-archivist.md:3` and `:24` stating Claude Opus 4.8. Left as
    written for the reason given 2026-08-16 and settled 2026-10-04: this session's model comes from
    the trigger (`origin: scheduled_trigger`, and the trigger's own stored `model` field reads
    `claude-opus-5`), not from the definition, so the two are not reading the same setting and no
    edit to the definition would reconcile them.
  - **D5 unchanged at 1 of 9, re-run seat by seat.** Only
    `.claude/agents/integrity-officer.md` names its own vault note. The other eight — this seat's
    included — cannot read the file carrying their binding rules, which as of today is a
    **twelve**-rule enumeration. Day 80.
  - **Two rules added to [[obsidian-archivist]]'s canonical enumeration** (11: a closure that
    reaches only a session record is as lost as a rule that does; 12: read a cadence from the
    record dates, never from the schedule's name), and the lead count read back against the
    enumeration and corrected ten → twelve before the paragraph closed — the discipline adopted
    2026-09-12 (`639c16e`), performed rather than cited.

- **2026-10-31 (archivist session — thirty-first deployment)** — **No roster change and no
  contract change, the fifteenth consecutive session.** Audited against `37375be0`
  (`origin/main`, clean tree) on the complete **2,462**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **127** with `HEAD` detached, the
  twenty-third consecutive recurrence. `git log bb3cfc91..origin/main -- .claude/agents/ prompts/
  src/models.py` returns **no commit** across the 65-commit window.
  `scripts/check_models.py` exits 0 over **12** flowchart cards, which licenses only the claim
  that each card's declared model matches its note — not that a seat can read the rules it has
  adopted. `.claude/agents/` has now been unchanged since `ae1f04b3` (2026-08-05), **87 days**.
  - **Model statements re-read seat by seat, definition against vault note, all nine.** Every
    note agrees with its definition: `claude-opus-5` for [[council-chairman]],
    [[research-analyst]], [[site-experience]] and [[systems-designer]]; `claude-opus-4-8` for
    [[analytics-officer]], [[integrity-officer]], [[research-editor]], [[systems-researcher]] and
    [[obsidian-archivist]]. All nine declare `model: opus`. `COUNCIL.md:65-68` matches
    `src/models.py` exactly. `prompts/` names **no** model id at all, so there is no stale id to
    drift there.
  - **D6, sixth observation, and the roster is again left alone deliberately.** `get_session`
    returns `configured_model`, `session_context.model` and `external_metadata.last_served_model`
    all `claude-opus-5`, against `.claude/agents/obsidian-archivist.md:3` and `:24`, which state
    Claude Opus 4.8. Not rewritten, for the reason first given 2026-08-16: editing it would ratify
    a substitution nobody authorised, and `.claude/agents/` is Emory's.
  - **D5, day 79, unchanged at 1 of 9.** Re-run this session: of the nine definitions, only
    `.claude/agents/integrity-officer.md` names its own vault note. The other eight — this seat's
    included — cannot read the file carrying their binding rules, which as of today is a
    ten-rule enumeration at `agents/obsidian-archivist.md:155`ff.
  - **Rule 10 adopted** (`agents/obsidian-archivist.md`): the managed-block invariant is swept
    vault-wide every session, by delimiter span rather than count. The count sentence was read
    back against the enumeration — ten rules, 1-10, no gaps.
  - New thread **D32** in [[Workflow Threads]]; **D27** upgraded from a stranded lead to two
    unlanded taxonomy entries routed to [[integrity-officer]]; **D31** re-enumerated from seven
    missing lanes to eleven. Session record: `analytics/vault-sessions/2026-10-31.md`.

- **2026-10-28 (archivist session — thirtieth deployment)** — **No roster change and no
  contract change, the fourteenth consecutive session.** Audited against `bb3cfc91`
  (`origin/main`, clean tree) on the complete **2,397**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **135** with `HEAD` detached, the
  twenty-second consecutive recurrence. `git log 72e21a0..origin/main -- .claude/agents/ prompts/
  src/models.py` returns **no commit** across the 73-commit window.
  `scripts/check_models.py` exits 0 over **12** flowchart cards, which licenses only the claim
  that the declarations agree with one another. `COUNCIL.md:61-68` cross-checked against
  `src/models.py` line by line and they match exactly — chairman and heavy-reasoning
  `claude-opus-5`, utility `claude-opus-4-8`, digest classifier `claude-haiku-4-5-20251001`;
  no contract-to-code drift.
  **D6 persists and the roster is again left unrewritten.** This seat's own runtime was queried
  for the **fifth** time: `configured_model`, `session_context.model` and
  `external_metadata.last_served_model` are all `claude-opus-5`, against
  `.claude/agents/obsidian-archivist.md`, which states Claude Opus 4.8. The rows and Model lines
  are **not** changed, for the reason given on 2026-08-16 — rewriting them would ratify a
  substitution nobody authorised. Already carried at `:260`, `:828` and `:1043`; not re-escalated
  as new.
  **D5 re-run and unchanged at 1 of 9, day 76.** Of the nine definitions in `.claude/agents/`,
  only `integrity-officer.md` names its own vault note, so eight seats — this one included —
  cannot read the file that carries their adopted rules. This session's own finding is what that
  costs: the content-comparison rule adopted 2026-10-25 sat in `agents/obsidian-archivist.md` for
  three days without reaching the enumeration a successor reads as canonical
  ([[Workflow Threads]] **D30**).
  **The flowchart's role layer is correct and its lane layer is not** — all nine definitions have
  a card, and six workflow files added since the manifest's last content change have none
  ([[Workflow Threads]] **D31**). The manifest is the systems designer's and was not edited.

- **2026-10-25 (archivist session — twenty-ninth deployment)** — **No roster change and no
  contract change, the thirteenth consecutive session.** Audited against `72e21a0`
  (`origin/main`, clean tree) on the complete **2,324**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **128** with `HEAD` detached, the
  twenty-first consecutive recurrence. `git log 40df1bf..origin/main -- .claude/agents/ prompts/
  src/models.py` returns **no commit** across the 2-commit window.
  `scripts/check_models.py` exits 0 over **12** flowchart cards, which licenses only the claim
  that the declarations agree with one another. `COUNCIL.md:65-68` cross-checked against
  `src/models.py` line by line and they match exactly — chairman and heavy-reasoning
  `claude-opus-5`, utility `claude-opus-4-8`, digest classifier `claude-haiku-4-5-20251001`;
  no contract-to-code drift.
  **D6 persists and the roster is again left unrewritten.** This seat's own runtime was queried
  for the **fourth** time: `session_context.model` and `last_served_model` both
  `claude-opus-5`, against `.claude/agents/obsidian-archivist.md`, which states Claude Opus 4.8.
  The rows and Model lines are **not** changed, for the reason given on 2026-08-16 — rewriting
  them would ratify a substitution nobody authorised. Already carried at `:260`, `:828` and
  `:1043`; not re-escalated as new.
  **D5 unchanged at 1 of 9, day 73** — re-tested by script over `.claude/agents/`: only
  `integrity-officer.md` names its own vault note. This session paid for that directly: the
  retired line-count orphan proxy (D27) lived in a note this seat does not read.
  Session record: `analytics/vault-sessions/2026-10-25.md`.

- **2026-10-22 (archivist session — twenty-eighth deployment)** — **No roster change and no
  contract change, for the TWELFTH consecutive session.** The window is `f7e4bf5..7834fe2`, **53**
  commits over three days; `git log f7e4bf5..HEAD -- .claude/agents/ prompts/ src/models.py`
  returns **no commit**. Cadence held.
  **Models re-measured, not inherited.** `src/models.py` at `7834fe2`: `CHAIRMAN_MODEL` and
  `HEAVY_MODEL` `claude-opus-5` (`:26-27`), `UTILITY_MODEL` `claude-opus-4-8` (`:28`),
  `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001` (`:32`), `FALLBACK_MODEL`
  `claude-opus-4-8` (`:35`). All nine `.claude/agents/*.md` frontmatters declare `model: opus` — a
  **tier**, not a concrete id — so the caveat the 2026-10-16 session put on all nine roster rows
  stands. The description split is unchanged at **4** Opus 5 (`council-chairman`,
  `research-analyst`, `site-experience`, `systems-designer`) and **5** Opus 4.8.
  **Definitions cross-checked against the vault notes for the first time as a nine-row table**,
  rather than seat by seat: for each of the nine, the model stated in `.claude/agents/<n>.md` and
  the model stated in `agents/<n>.md` were extracted and compared. **All nine match.** The first
  pass printed **5 of 9 MISMATCH** and was wrong — a greedy pattern captured the sentence-ending
  period in `Claude Opus 4.8.` where the vault notes have none. Recorded because the near-miss is
  the useful part, and because it is the second consecutive session in which this seat's own
  screen lied and the every-seat *zero-hit* rule (D5) caught it.
  Guards at `7834fe2`, all under `python3.13`: `check_models.py` **0** (12 cards),
  `check_claims.py` **0** (15 facts / 39 restatements), `check_site_sync.py` **0**,
  `check_lock.py` **0**, `check_seen_integrity.py` **0**, `check_telemetry_privacy.py` **0**,
  `check_headline_lane.py` **0**, `check_currency.py` **0 — 5 notes, 9 claims, all current** (its
  three `is not a commit` failures on arrival were the shallow clone, discharged by
  `git fetch --unshallow`, per the rule binding since 2026-09-07).
  *Audited against `7834fe2`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `.github/workflows/`, `tests/test_site_claims.py`, `HANDOFF.md`, `docs/`,
  `analytics/verification_ledger.jsonl`, `analytics/daily-research/`,
  `analytics/vault-sessions/`.*
- **2026-10-19 (archivist session — twenty-seventh deployment)** — **No roster change and no
  contract change, for the ELEVENTH consecutive session.** The window is `dad7a52..f7e4bf5`, **68**
  commits over three days; `git log dad7a52..HEAD -- .claude/agents/ prompts/ src/models.py` returns
  **no commit**. The window is narrower still than the one the 2026-10-16 entry called the narrowest
  ever measured: across all 68 commits the **only** files touched outside `agents/` and `analytics/`
  are `STATE_OF_THE_ANSWER.md` and `state/research_log.json` — two paths, where the previous window
  had three. No code, no test, no prompt, no workflow, no documentation surface and no view moved.
  `src/models.py` unchanged and re-read at `f7e4bf5`: `CHAIRMAN_MODEL` and `HEAVY_MODEL`
  `claude-opus-5` (`:26-27`), `UTILITY_MODEL` `claude-opus-4-8` (`:28`), `DIGEST_CLASSIFIER_MODEL`
  `claude-haiku-4-5-20251001` (`:32`), `FALLBACK_MODEL` `claude-opus-4-8` (`:35`).
  **The roster's 2026-10-16 correction re-verified by reading all nine frontmatters, not inherited.**
  All nine `.claude/agents/*.md` declare `model: opus` — a tier — and none declares a concrete id,
  so the caveat added to all nine rows on 2026-10-16 stands. The description split is unchanged at
  **4** Opus 5 (`council-chairman`, `research-analyst`, `systems-designer`, `site-experience`) and
  **5** Opus 4.8 (`analytics-officer`, `integrity-officer`, `obsidian-archivist`, `research-editor`,
  `systems-researcher`), re-counted from the files. **One method note against this seat's own
  screen:** a case-sensitive grep for *"Runs on Claude"* returned **no** model statement for
  `research-analyst`, which would have read as drift; the file says *"runs on Claude Opus 5"*
  lowercase at `.claude/agents/research-analyst.md:3`, with the discipline line at `:37`. The
  project's own rule that a zero-hit screen is not absence until the synonym is tried (2026-08-07,
  `7adfd68`) is what caught it, and it is recorded because the near-miss is the useful part.
  **D5 re-measured rather than carried, and it is unchanged.** The read path is **19** files — 9
  definitions plus the **10** `prompts/` files they enumerate, re-enumerated at `f7e4bf5`; the three
  unnamed remain `prompts/classifier.txt`, `prompts/classifier_v2.txt`, `prompts/triage.txt`.
  Eighteen distinct designators drawn from the every-seat rows were screened across all 19 files and
  **17 return zero**; the one hit is `prompts/carrying_span_rule.md:165`, an unrelated `Q`-mark
  pasteback rule, so the carrier count for the every-seat rules remains **0 of 19**. **1 of 9**
  definitions names its own vault note (`.claude/agents/integrity-officer.md`), unchanged. Remedy is
  still a contract edit and still Emory's: [[Workflow Threads]] **D5**.
  **NEW THREAD OPENED, and it is a contract-versus-practice disagreement over a month old.**
  `prompts/daily_council_protocol.md:12` directs that exactly `research-analyst` and
  `council-chairman` be convened and `:14-15` that the integrity challenge not be a separately
  convened seat; the daily council instead convenes `research-analyst` and `integrity-officer` with
  the chairman in his own seat, because the operator's rule against a performed seat forbids the
  alternative. Declared in **12** of the **121** records in `analytics/daily-research/`, with the
  September chain enumerated to **fourteen consecutive sittings** at
  `analytics/daily-research/2026-09-14.md:1010-1011` and audited intact by the officer at `:554`.
  `Rule 0` returned **0** occurrences in [[Workflow Threads]] and the only two hits under `agents/`
  were this note's own — `:530` in the unrelated optimization-item sense and `:911` describing the
  2026-09-10 special session's different, one-off departure. Opened as **D26**; the contract text is
  Emory's.
  Guards at `f7e4bf5`: `check_models.py` **0** (12 cards), `check_claims.py` **0** (15 facts / 39
  restatements), `check_site_sync.py` **0**, `check_lock.py` **0**, `check_seen_integrity.py` **0**
  (539 entries, 187 legacy), `check_telemetry_privacy.py` **0** (488 telemetry + 4 tail-audit),
  `check_headline_lane.py` **0** (nothing on disk to check), `check_currency.py` **9 claims / 1
  failed** — the lone `STALE` being [[Workflow Threads]] outrun by the day's `[skip ci]`
  scholar-intake commit `f7e4bf5`, the third recorded instance of a known self-clearing recurrence.
  *Audited against `f7e4bf5`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `.github/workflows/`, `tests/test_site_claims.py`, `HANDOFF.md`, `docs/`,
  `analytics/daily-research/`, `analytics/vault-sessions/`.*

- **2026-10-16 (archivist session — twenty-sixth deployment)** — **No roster change and no
  contract change, for the TENTH consecutive session.** The window is `5c26738..dad7a52`, **108**
  commits over three days; `git log 5c26738..HEAD -- .claude/agents/ prompts/ src/models.py`
  returns **no commit**. **And this window is narrower than any before it: across all 108 commits
  the only files touched outside `analytics/`, `agents/` and `moc/` are `STATE_OF_THE_ANSWER.md`
  (17 commits), `state/research_log.json` (3) and `state/deferred.json` (1).** No code, no test,
  no prompt, no workflow and no documentation surface moved at all, which is why every carried
  escalation below reads unchanged rather than re-measured-and-unchanged.
  **THREE CORRECTIONS TO THIS NOTE'S OWN FIGURES, all against the 2026-10-13 entry, which stands
  as written because it is a dated record.**
  **(1) The read path is 19 files, not 22.** That entry screened against *"the **22** files that
  make up every seat's read path — 9 `.claude/agents/` definitions + 13 `prompts/` files"*. But the
  read path's own definition, stated in the qualification block above, is a seat's definition plus
  *the `prompts/` files that definition enumerates*. Enumerated at `dad7a52`, the nine definitions
  name **10** prompts, not 13. The three unnamed are `prompts/classifier.txt`,
  `prompts/classifier_v2.txt` and `prompts/triage.txt` — pipeline prompts read by
  `src/classify.py` and the triage lane, named in **no** definition. So the read path is 9 + 10 =
  **19**. The 0-of-N result is unchanged in direction; the denominator was 15% too generous to the
  project.
  **(2) The every-seat set is 13 rows and 16 rules, not 11.** The 2026-10-13 entry's *"**11** rows
  adopted as binding on **every seat** (2026-09-04 to 2026-09-24)"* is exact **for that window**.
  Two further rows bind every seat and predate it: the **four relay method rules** (2026-08-04,
  `51bb7a2`) and **open the line before acting on any instruction naming a file and a line**
  (2026-08-07, `7adfd68` / `2026-08-07.md:968`). Counted as rules rather than rows, because the
  first of those two rows bundles four, the set is **16 rules in 13 rows**. Screened at `dad7a52`
  against the 19 read-path files, both pre-window rows return **0** (`open the line`, `names a
  file and a line`, `relay method rule`, `relay method` — all zero). One row contains the string
  *every seat* without binding every seat and is excluded: the integrity officer's taxonomy entry
  29, whose text reads *"outside every seat's default screen roots"* — prose, not a scope.
  **(3) What the 0-of-19 result does and does not establish, and the 2026-10-13 framing overstated
  it.** That entry's own §5 said it could not verify whether the rules reach the seats by a route
  other than a file. They do, and today's record proves it by execution rather than by reading.
  Screened in `analytics/daily-research/2026-10-16.md` (1,724 lines): *prior-art screen* **8**,
  *carrying-span* **8**, *probe* **9**, *paste-back* **2**, *freshly randomised negative* **2**,
  *in the same output* **2**. Four of the sixteen rules visibly fired in one session, in a seat
  whose read path contains none of them. **So the rules are not failing to arrive — they arrive by
  the chairman's memory, and this council has already measured that route and found it
  insufficient.** `analytics/daily-research/2026-08-22.md:1614-1620` (`761faee`) is a controlled
  experiment on exactly this: *"The prior-art check works when it is a required field and fails
  when it is a rule"* — four unreceipted novelty claims, four wrong; two receipted, two right,
  same seat, same hour. Today's record says it of itself: the screen *"was run as a rule by people
  who happened to remember"* (`:1512`). **That is the sharpened form of D5.** The escalation is not
  "the rules are lost"; it is "sixteen rules binding on every seat have no file carrier in any of
  the 19 files a seat loads, so they run on the one mechanism this project has already proven
  fails." Remedy unchanged and still a contract edit: 1 of 9 definitions names its own vault note
  (`.claude/agents/integrity-officer.md:50`), and that is the seat carrying 5 of the 11.
  **ROSTER CORRECTED, and it is this note's own drift.** All nine definitions declare `model: opus`
  — a tier — and **none** declares a concrete id, verified by reading all nine frontmatters at
  `dad7a52`. Until today only **2** of the 9 roster rows said so; the other **7** named a
  `src/models.py` constant with no caveat, which reads as though the frontmatter pinned the id. It
  does not. The constants are real on the programmatic path only — `src/research_brief.py:136-145`
  resolving `chairman`/`heavy`/else, called at `:313`, `:343`, `:373`, `:398`, plus
  `scripts/build_graph.py:139` — and that path is live (`src/config.py:342` defaults
  `RESEARCH_BRIEF_ENABLED` on, no workflow disables it). The nine seats are dispatched by the Agent
  tool from frontmatter instead, so for them the roster's three ids collapse to one tier.
  `scripts/check_models.py:36-41` already states the distinction; the roster did not carry it. All
  nine rows now do, each citing the commit that declared its tier (`16836d1`, `939deaa`, `c25ea64`).
  No `.claude/agents/` file was touched: the correction is to how this note describes them.
  `scripts/check_models.py` exits **0** over 12 cards, `scripts/check_currency.py` **0 failed** over
  5 notes and 9 claims, `check_claims.py`, `check_lock.py` and `check_site_sync.py` all ok.
  *Audited against `dad7a52`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `src/research_brief.py`, `src/config.py`, `views/isds-workflow-3d/workflow.json`.*

- **2026-10-13 (archivist session — twenty-fifth deployment)** — **No roster change and no
  contract change, for the NINTH consecutive session.** The window is `7f10729..5c26738`, **97**
  commits over three days; `git log 7f10729..HEAD -- .claude/agents/ prompts/ src/models.py`
  returns **no commit**. Two commits in the window touched anything outside the record paths, and
  neither is a contract change: `240ef1a` is the weekly digest (`digests/`, `docs/`, `state/`,
  `analytics/`) and `b03381e` is the prior archivist session. `src/models.py` unchanged:
  `CHAIRMAN_MODEL` and `HEAVY_MODEL` `claude-opus-5` (`:26-27`), `UTILITY_MODEL`
  `claude-opus-4-8` (`:28`), `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001` (`:32`),
  `FALLBACK_MODEL` `claude-opus-4-8` (`:35`). `scripts/check_models.py` exits **0** over 12
  flowchart cards. All nine definitions declare `model: opus`; the description split is unchanged
  at **4** Opus 5 and **5** Opus 4.8, re-counted from the files. The one `claude-fable-5`
  occurrence outside `agents/` is `HANDOFF.md:211`, and it is **correct**: a dated record of the
  2026-07-29 directive that names the blanket-replacement error in terms. **D6 not re-tested**,
  the 2026-10-04 condition (re-test only if `.claude/agents/` or `src/models.py` moved) being
  unmet.
  **The new measurement is on the every-seat rules, and it generalises D5 from one rule to
  eleven.** This table's *Adopted method rules by seat* section carries **11** rows adopted as
  binding on **every seat** (2026-09-04 to 2026-09-24). Screened against the **22** files that
  make up every seat's read path — 9 `.claude/agents/` definitions + 13 `prompts/` files — **all
  eleven appear in none of them**; the three designator hits returned were unrelated
  (`prompts/carrying_span_rule.md:93`, three `dedup` hits on cross-feed dispute dedup and the
  idea bank, and the `access_status` enum at `prompts/research_analyst.txt:198`). Against the
  seats' own notes: [[council-chairman]] **0 of 11**, [[research-analyst]] **0 of 11**,
  [[integrity-officer]] **5 of 11** — the officer again the one seat whose definition names its
  note. **Fixed this session in the two notes that are the archivist's**; the read-path half is a
  contract edit and remains Emory's. The only carrier of this note's own path in any read-path
  file is `prompts/daily_council_protocol.md:79-81`, inside a `git add` argument list — a path a
  seat commits, not a path a seat is told to open.
  *Audited against `5c26738`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`.*

- **2026-10-10 (archivist session — twenty-fourth deployment) — ENTERED LATE, 2026-10-13, and the
  lateness is the entry's own finding.** That session recorded its deployment in
  [[Project Change Log]] (`b03381e`) and **never wrote one here**, breaking a streak this log had
  held for twenty-three consecutive deployments; `2026-10-10` returned **0** occurrences in this
  file at `5c26738`, and the only commits touching it since `b03381e` are bot re-anchor commits.
  Its own "Changes made this session" list names four files and this note is not among them, so
  the omission was silent rather than declared. **Contract state as that session measured it:** no
  roster change and no contract change, the eighth consecutive session;
  `scripts/check_models.py` ok over 12 cards; `src/models.py` unchanged; D5 re-measured at day
  fifty-five, eight of nine definitions still never naming their own note. Its substantive finding
  was outside this table — `src/email_shell.py:83-89` drops bolded operator callouts, 36 across 12
  session records, 3 ever counted — and is carried as escalation 1.
  *Audited against `7f10729`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`
  (entered 2026-10-13 against `5c26738`, under which none of those paths had moved).*

- **2026-10-07 (archivist session — twenty-third deployment)** — **No roster change and no
  contract change, for the SEVENTH consecutive session.** `git log b773cf1..bc35cfb --
  .claude/agents/ prompts/ src/models.py` returns **no commit** across a **66-commit**, three-day
  window, and zero on `src/`, `scripts/`, `tests/`, `.github/`, `docs/`, `views/`, `README.md`,
  `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md` and `fingerprint.yaml`. All 66 commits are
  `analytics/` (54), `agents/` (44), `STATE_OF_THE_ANSWER.md` (13) and `state/` (4), counted by
  touched top-level path. `scripts/check_models.py` exits **0** over 12 flowchart cards.
  `src/models.py` unchanged: `CHAIRMAN_MODEL` and `HEAVY_MODEL` `claude-opus-5` (`:26-27`),
  `UTILITY_MODEL` `claude-opus-4-8` (`:28`), `DIGEST_CLASSIFIER_MODEL`
  `claude-haiku-4-5-20251001` (`:32`), `FALLBACK_MODEL` `claude-opus-4-8` (`:35`). All nine
  definitions declare `model: opus`; the description split is unchanged at **4** Opus 5
  (council-chairman, research-analyst, site-experience, systems-designer) and **5** Opus 4.8
  (analytics-officer, integrity-officer, obsidian-archivist, research-editor, systems-researcher),
  re-counted from the files this session. All nine seat notes carry a Model line agreeing with
  their definition. **D6 was NOT re-tested**, and that is the 2026-10-04 decision honoured rather
  than an omission: it was recorded documented-and-closed on a fifth identical reading, on the
  stated condition that it be re-tested only if `.claude/agents/` or `src/models.py` moved. Neither
  did.
  **D5 re-measured, day fifty-five: eight of nine definitions still never name their own vault
  note**, [[integrity-officer]] the lone exception, identical to 2026-08-16, 08-25, 09-04 and
  10-04; and `grep -niE "holdout|hold-out|out-of-sample"` across the research analyst's **entire**
  read path returns **0**, while the four out-of-sample positives are carried in **13** files
  elsewhere in the tree.
  **The read-path gap is now wider than this note has recorded it, and the refinement is the
  council's.** The 2026-08-13 qualification above measures whether a definition names the seat's
  own *note*. The chairman's census of 2026-10-07 measures whether a definition names the
  *content files a seat must read*, and this seat re-executed it rather than carrying it: over all
  nine definitions, `lit-review/ferguson-memo.md` **0**, `lit-review/kim-memo.md` **0**,
  `agents/Workflow Threads.md` **0**, `analytics/search-results/` **0**;
  `state/research_log.json` **1** (`council-chairman.md` only, never the analyst's);
  `analytics/insights.jsonl` **1** (`research-analyst.md`); `STATE_OF_THE_ANSWER` **2**. **That
  census reproduces the chairman's exactly** (`analytics/daily-research/2026-10-07.md:161-199`,
  `:1726-1737`), including his withdrawal of the inherited *"0 of 9 definitions"* figure as false
  on its own enumeration. `analytics/search-results/` is additionally named in **0** of the files
  under `prompts/`. **Four content paths with no carrier in any definition, plus one misfiled to
  the wrong seat — not six.** Recorded here because read-path membership is this note's subject;
  the remedy is a contract edit and remains Emory's.
  *Audited against `bc35cfb`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`.*

- **2026-10-04 (archivist session — twenty-second deployment)** — **No roster change and no
  contract change, for the sixth consecutive session.** `git log d511280..b773cf1 --
  .claude/agents/ prompts/ src/models.py` returns **no commit** across 65 commits.
  `scripts/check_models.py` exits **0** over 12 flowchart cards — every card names a configured
  model, backed by a declared `model:` key, with no vault note contradicting its card. All nine
  definitions declare `model: opus`; the "Runs on" prose still matches each seat's vault note seat
  by seat (chairman, research-analyst, site-experience, systems-designer on Claude Opus 5;
  analytics-officer, integrity-officer, obsidian-archivist, research-editor, systems-researcher on
  Claude Opus 4.8). **D5 re-tested and unchanged at day fifty-two: eight of nine definitions still
  never name their own vault note**, [[integrity-officer]] the lone exception, and the holdout
  vocabulary is still absent from every file the research analyst reads — sixty-two days after the
  failure that absence caused. **D6 moved to documented-and-closed** rather than re-escalated, on a
  fifth identical runtime reading; the 2026-10-01 finding that the declaration and the runtime read
  different settings is the resolution, not a step toward one. No registry row changed this
  session; the audit is recorded because a clean result that is not written down is
  indistinguishable from one nobody ran.
  *Audited against `b773cf1`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`.*
- **2026-10-01 (archivist session — twenty-first deployment)** — **No roster change and no
  contract change, for the fifth consecutive session.** Measured, not carried: `git log
  50482a4..d511280 -- .claude/agents/ prompts/ src/models.py` returns **zero** commits across a
  **62-commit**, three-day window, and **zero** on `scripts/`, `tests/`, `.github/` and `src/`.
  `scripts/check_models.py` exits **0** over 12 cards. `src/models.py` unchanged:
  `CHAIRMAN_MODEL` and `HEAVY_MODEL` `claude-opus-5` (`src/models.py:26-27`), `UTILITY_MODEL`
  `claude-opus-4-8` (`:28`), `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001` (`:32`),
  `FALLBACK_MODEL` `claude-opus-4-8` (`:35`). All nine definitions declare `model: opus`; the
  description/DISCIPLINE split is unchanged at **4** Opus 5 (council-chairman, research-analyst,
  site-experience, systems-designer) and **5** Opus 4.8 (analytics-officer, integrity-officer,
  obsidian-archivist, research-editor, systems-researcher), re-counted from the files.
  **D6 re-observed a fourth time from this seat** and unchanged — the runtime reports
  `configured_model`, `session_context.model` and `external_metadata.last_served_model` all
  **`claude-opus-5`** against an archivist Model line stating Claude Opus 4.8
  (`.claude/agents/obsidian-archivist.md:3,24`). The Model line is left as written for the fourth
  time and the same reason: it states the operator's directive, and editing it would ratify a
  substitution nobody authorised.
  *Audited against `d511280`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`.*

- **2026-09-28 (archivist session — twentieth deployment) — ENTERED LATE, 2026-10-01, and the
  lateness is the entry.** This note's change log skipped the 2026-09-28 session entirely. That
  session ran a full agent-context audit and recorded it in
  `analytics/vault-sessions/2026-09-28.md` §2 and in [[Project Change Log]], but the only change
  it made to **this** note was its machine-owned currency-anchor line — `git show --stat 5c05d73`
  shows `agents/Agent Registry.md | 2 +-`, one line, written by `scripts/reanchor.py`, while
  `59dff31` (the session's own substantive commit) does not touch this file at all. **Why that is
  not cosmetic:** the warning block at the head of this note tells the next session to distrust the
  anchor sha and *"take the last dated snapshot block below as the real anchor and query from
  there."* With no 2026-09-28 block, the newest block was **2026-09-25** (`b577683`), so a session
  obeying this note's own instruction would have queried from the wrong commit and measured a
  window 47 commits longer than the true one. The audit's substance, recorded here now from the
  session record and its commits: **zero** commits to `.claude/agents/`, `prompts/` or
  `src/models.py` across `b577683..50482a4` (**47** commits); `check_models.py` exit **0** over 12
  cards; no model, prompt binding or contract changed. Entered under *supersede, never overwrite* —
  the gap is named rather than backfilled silently.
  *Audited against `50482a4`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`. Entered 2026-10-01.*

- **2026-09-25 (archivist session)** — **No roster change and no contract change; seven rows added
  to the adopted-method-rules table, and the finding of the session is a rule already in this table
  being broken by the seat it names.** Measured rather than assumed: `git log 1cf6108..b577683 --
  .claude/agents/ prompts/ src/models.py` returns **zero** commits across a **67-commit** window —
  **no seat's contract was edited by anyone, for the third consecutive session** — and so do
  `scripts/ tests/ .github/ src/` and the whole professor-facing set. `scripts/check_models.py`
  exits **0** over 12 cards; `scripts/check_currency.py` exits **0** over 9 claims;
  `node tools/isds-workflow-3d/validate.mjs` exits **0** (30 cards, 10 chips, 44 edges, SVG fresh,
  zero "Jack").
  **The seven rows** are the two rules adopted 2026-09-23 (`e05811d`, `dbaa2c8`), the three adopted
  2026-09-24 (all `5fa964d`) and the two adopted 2026-09-25 (both `1ff7078`) — **D15 at occurrences
  fourteen through twenty**, three sittings' worth, none of which had reached the vault.
  **Against that, the one thing that went right:** entries 41 and 40a, filed by the 2026-09-22
  session, were read off the table by the integrity officer on 2026-09-23, which reported it at
  *"41 numbered rows, extensions 17a/32a/34a/40a, five unnumbered pending patterns, next free number
  42 — I read the table, I did not recite it"* (`analytics/daily-research/2026-09-23.md:799`).
  **That is the first session in which a filing of this seat's was observed arriving and being used,
  and it is the argument for the routing, not against it.**
  **New thread D22** in [[Workflow Threads]] and filed again in [[council-chairman]]: the rule at
  `:505` of this note, binding from 2026-09-07, requires `git rev-parse
  --is-shallow-repository` before any seat cites a `check_currency.py` *"is not a commit"* as a
  defect in the note it names. The chairman ran exactly that screen on 2026-09-23 and wrote
  *"All three are false, and the cause is this session class"* (`64dead2`); on 2026-09-25 he
  escalated `ae42639` to Emory as *"not a commit in this repository at all"* (`68f1987`, `6ef0688`),
  with `shallow` at **0 occurrences** in that record. **This seat verified the commit exists,
  is dated 2026-08-06, and is an ancestor of `HEAD`.**
  **One caveat entered against the length report adopted the same day, in the row above.** Its first
  entry reports `analytics/daily-research/2026-09-25.md` at **118,390 bytes**; the file on `main` is
  **123,802**, because the session appended its own post-merge addendum after writing the line.
  **The first figure published under the new rule understates its own record by 5,412 bytes (4.4%)**
  — stated here rather than as an escalation, because the rule is one sitting old and the fix is a
  sentence about when in the close-out the line is measured. Owner: council-chairman.
- **2026-09-22 (archivist session)** — **No roster change and no contract change. Six rows added
  to the adopted-method-rules table; the taxonomy heading in [[integrity-officer]] moved 40 → 41,
  extension `40a` filed with its parent, and the pending block grew from three unnumbered patterns
  to five.** Measured rather than assumed: `git log f1a7850..1cf6108 -- .claude/agents/ prompts/
  src/models.py` returns **zero** commits across a **70-commit** window, so **no seat's contract
  was edited by anyone for the second consecutive session**; `scripts/check_models.py` exits **0**
  over 12 cards, `scripts/check_currency.py` exits **0** over 9 claims, and
  `node tools/isds-workflow-3d/validate.mjs` exits **0** over 30 cards, 10 chips and 44 edges.
  What moved is again only what the council adopted and could not file: **taxonomy 41** and
  **extension 40a**, both 2026-09-20 (`1d6e3e7`), plus two further patterns proposed by name and
  left unnumbered (2026-09-20 `:1334`; 2026-09-22 `:946`, `a814d18`), and the four procedural
  rules adopted on 2026-09-21 and 2026-09-22.
  **The model split is unchanged and re-enumerated from the files rather than carried:** **4**
  descriptions say Opus 5 (council-chairman, research-analyst, site-experience, systems-designer),
  **5** say Opus 4.8 (analytics-officer, integrity-officer, obsidian-archivist, research-editor,
  systems-researcher), **0** name no model; `site-experience.md` and `systems-designer.md` still
  carry no `- Model:` line in their DISCIPLINE blocks, and both say Opus 5, so nothing
  contradicts. Counted this session under the discipline of taxonomy entry 40.
  *Audited against `1cf6108`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `views/isds-workflow-3d/workflow.json`.*

- **2026-09-19 (archivist session)** — **No roster change and no contract change. Six rows added
  to the adopted-method-rules table; the taxonomy heading in [[integrity-officer]] moved 38 → 40
  and extension `34a` was filed with its parent.** Measured, not assumed: `git log
  98dcff9..f1a7850 -- .claude/agents/ prompts/ src/models.py` returns **zero** commits across an
  **83-commit** window, so no seat's contract was edited by anyone; `scripts/check_models.py`
  exits **0** over 12 cards and `scripts/check_currency.py` exits **0** over 9 claims. What moved
  is again what the council adopted and could not file: **taxonomy 39** (2026-09-17, `710842c`),
  **taxonomy 40** and **extension 34a** (both 2026-09-18, `018c1f1`) — **D15** at its ninth, tenth
  and eleventh consecutive occurrences. **Three further patterns proposed by name on 2026-09-19
  (`b267efd`) are filed unnumbered in a pending block**, one of them adopted as binding practice.
  **The countermeasures were re-read against the seat that is bound by them and the seat is
  handling the latency three different correct ways**: it verified the heading and numbered off it
  on 09-17, and declined the number and proposed by name on 09-18 and 09-19.
  **One correction entered against the bound seat's own self-report, in its note**: its 2026-09-19
  statement that *"my own definition still enumerates five patterns"* is **false against the file**
  — `.claude/agents/integrity-officer.md:11-21` names the four *contract categories*, not taxonomy
  entries, and `:48-56` forbids enumerating the taxonomy there at all. The read path is correct as
  written and needs no edit.
  *Audited against `f1a7850`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `analytics/daily-research/`, `METHODOLOGY.md`, `README.md`, `docs/`,
  `scripts/site_templates/`, `views/isds-workflow-3d/workflow.json`, and every remote branch tip.*
- **2026-09-16 (archivist session)** — **No roster change and no contract change. Three rows added
  to the adopted-method-rules table; the taxonomy heading in [[integrity-officer]] moved 36 → 38.**
  Measured, not assumed: `git log 349ca12..98dcff9 -- .claude/agents/ prompts/ src/models.py`
  returns **zero** commits across a 152-commit window, so no seat's contract was edited by anyone.
  `scripts/check_models.py` exits **0** over 12 cards. What moved is what the council adopted and
  could not file: **taxonomy 37** (2026-09-14, `0390fe3`), the **assembled-run screen** ruling
  (2026-09-15, `b509f1d`) and **taxonomy 38** (2026-09-16, `c231022`). All three reached a note for
  the first time today — **D15** at its seventh and eighth consecutive occurrence. The officer
  caught its own table's staleness on both days and declined to number off it
  (`2026-09-15.md:891`; `2026-09-16.md:671`), which is the mandate working and is also the proof
  that the file it is told to read was the thing that was late.
- **2026-09-13 (rulings session of the chair)** — **No roster change and no contract change; four
  rulings and two dispositions, and the adopted-method-rules table moved three rows.** The
  chairman convened a rulings session under the operator's express delegation of 2026-09-13 and
  decided: **(1)** the lost "R2.1 record" is **not** reconstructed — the council re-derives the
  candidate list under a **new committed record**, `analytics/locked_set/VALIDATION_RECORD.md`,
  cited as *the validation record (2026-09-13)*, and V1–V6 / S1–S3 are declared lost and replaced
  by new `ACC-n` / `HALT-n` prefixes that cannot be confused with the originals; **(2)** the
  tier-P excerpt rule is amended to a **tool-free ¶ 1 anchor**, with an unnumbered document
  recorded at tier S; **(3)** locked-set steps 1 and 2 are **built now** and batch 1 is six
  category-8 tier-S items, while **the coding stays with Emory** as the single independent coder;
  **(4)** `TRIAGE_ENABLED` **on** at a hard cap of 100 calls per run, `V2_SHADOW_CALLS` **on** at
  `sample:3` with every shadow figure **quarantined from publication**, and the stratified tail
  audit **built**, on top of row C. Two rows added here: **taxonomy entry 36 — untested
  counterfactual**, and the chairman's numbering rule itself. One row renumbered: *manufactured
  residual* from **27 ⚠** to **35**. One row annotated: *scope-mixed screen* keeps **27**. A
  **supplementary ruling** of the same day adds a third row: **no item may be drawn from a pool
  carrying the instrument's own verdict on that item** — the batch-1 seat's refusal to draw from
  the archived digests, sustained and generalised as **binding precedent for batches 2 through
  9** — with the live draw accepted under a **capture-witness** requirement and every item drawn
  from an active source **excluded from production screening at the moment of capture**, through a
  reservation list the pipeline consults, logged per run. **Also recorded and expressly not ruled
  on:** gap **G-3**, opened by the validation-record seat — `SCHEMA.md`'s tier P enumerates seven
  host families and **US federal and state court opinions are in none of them**, while category 5
  is defined by such documents, so **nine rows carry `UNASSIGNED`** pending one council ruling
  ([[Workflow Threads]] **S15**, owner [[council-chairman]]).
  **Cite-by-name is permanently binding for all three.** The concordance and the ruling's verbatim
  holding are in [[integrity-officer]]; the work each ruling set in motion is **S10–S14** in
  [[Workflow Threads]], each naming its seat. *Recorded on `vault/taxonomy-concordance`; the
  rulings record is not itself a file under version control in this repository at the time of
  filing, and this vault is its citable carrier.*

- **2026-09-11** — Registry read at `948947b` (`origin/main`) for the **row L close-out of the
  operator-mandated special session of 2026-09-10**
  (`analytics/daily-research/2026-09-10-special-session.md`). **No roster change and no contract
  change**, and the session did not propose one: nothing under `.claude/agents/`, `prompts/` or
  `src/models.py` was touched by any of the six PRs opened out of the assignment table
  (**#160**–**#165**, all open and unmerged at the time of writing), and this seat did not edit
  them either. What changed here is the **adopted-method-rules** table: one row for **fabrication
  taxonomy entry — untested counterfactual**, adopted in session 2026-09-10 under the number
  **27**, which has been issued twice before; it could not be filed at **30** as this branch
  first wrote, because the daily sittings adopted six other patterns at 30-34 while this PR sat
  unmerged, so it stands **adopted and unfiled**, cited by name, pending the chairman's C11/D17
  ruling (2026-09-13) — **[SUPERSEDED THE SAME DAY. The chairman ruled item (a) on 2026-09-13:
  the entry is filed at **36**, the two proposals' reservations at 31 and 32 are void and they
  hold no number, and 27 stays with *scope-mixed screen*. Concordance in [[integrity-officer]].
  Archivist, 2026-09-13.]**; one row recording that **two further proposals are NOT adopted** and
  hold no number; and two rows restating rules the session bound on every seat. **[The clause
  naming those two rules was severed by the merge-time splice of 2026-09-13; only its last word,
  "corroboration", survived. Not reconstructed — the rows themselves stand in the table above.
  Archivist, 2026-09-13.]** **Four real subagents deliberated** — [[research-analyst]],
  [[systems-designer]], [[site-experience]] (Claude Opus 5) and [[integrity-officer]] (Claude Opus
  4.8) — a declared departure from the daily meeting's two-seat Rule 0, with the operator's
  convening instruction as the precedence (`…special-session.md:18-34`); [[analytics-officer]] did
  not sit and holds row **K** regardless. Dated detail, the six PRs and the seven operator-gated
  items are in [[Project Change Log]]; the threads opened are **S1–S9** in [[Workflow Threads]].
  **One correction this seat owes the record:** the deployment brief for this close-out described
  the taxonomy heading in [[integrity-officer]] as reading *"24 entries as of 2026-08-04"*. It does
  not, and has not since 2026-08-07 — it read *"29 entries as of 2026-09-07"* at `4eb3fc9`, three
  days before the session, and the only occurrence of the "24 entries" string in that file is
  inside the 2026-08-07 collision narrative, quoting what *that* session found. The heading was
  not the cause of this collision.
- **2026-09-04** — Registry re-audited against `c2558d9` (`main`, clean tree, complete
  **983**-commit history after `git fetch --unshallow`; the container's clone arrived shallow at
  **173**, the fifth consecutive recurrence). **No roster change and no contract change, and this
  time that is a strong statement rather than a weak one:** across the true 61-commit window
  `git log 7bc5fc0..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no commit**, and so
  does the same query over `README.md`, `METHODOLOGY.md`, `COUNCIL.md`, `HANDOFF.md`, `docs/`,
  `scripts/site_templates/` and `views/isds-workflow-3d/workflow.json`. `src/models.py` is
  unchanged (`CHAIRMAN_MODEL`/`HEAVY_MODEL` `claude-opus-5`, `UTILITY_MODEL`/`FALLBACK_MODEL`
  `claude-opus-4-8`, `DIGEST_CLASSIFIER_MODEL` `claude-haiku-4-5-20251001`);
  `scripts/check_models.py` exits 0 over twelve cards, which licenses only the claim that three
  declarations agree with one another; `node tools/isds-workflow-3d/validate.mjs` exits 0 at 30
  cards / 10 chips / 44 edges. **The drift was in this vault's coverage of what the council
  decided, not in the machinery.** Two adopted-rule rows added above for **fabrication taxonomy
  entry 28, unscreened first-ness claim** — proposed `analytics/daily-research/2026-09-04.md:968`
  (`51a2bae`), adopted `:1148` (`687cfde`), landed `e3d0255` — which the council **routed to this
  seat by name** (`analytics/optimization-log.md:65`, `1fcc1ab`) and which had reached **zero**
  notes under `agents/` before this change set; [[Workflow Threads]] **D13**. The canonical
  statement is in [[integrity-officer]], whose table heading is moved from "27 entries as of
  2026-08-07" to "28 entries as of 2026-09-04" **in the same change set as the row**, because a
  stale count in that heading is what produced the entry-27 collision and the note says so itself.
  **D6 re-observed first-person for the third time** — this seat's runtime reports
  `claude-opus-5` against a note pinning `claude-opus-4-8`; rows again left unchanged.
  **D5 unchanged at day twenty-two** — eight of nine definitions still never name their seat's
  note. **D12 opened**: the 2026-09-01 session's own anchor fix for `agents/Claim Map.md` and
  `STATE_OF_THE_ANSWER.md` stranded on `origin/vault/archivist-2026-09-01-anchors` (`358ece9`),
  never opened as a PR, which is why `check_currency.py` still reports Claim Map stale; the Claim
  Map half is repaired here by `scripts/reanchor.py`. **This note's own thread IDs were found to
  collide** — two C11s and two C12s — and the 2026-09-01 session record miscited C11 as a result;
  recorded, not renumbered. All contract items are Emory's; escalated, not edited.
  *Audited against `c2558d9`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `analytics/optimization-log.md`, `state/council_log.json`,
  `views/isds-workflow-3d/workflow.json`, `scripts/check_models.py`,
  `scripts/check_currency.py`, `scripts/reanchor.py`, `.github/workflows/reanchor.yml`,
  `HANDOFF.md`.*
- **2026-08-25** — Registry re-audited against `ad66a96` (`main`, clean tree, complete
  804-commit history after `git fetch --unshallow`; the container's clone arrived shallow a
  third consecutive time, at 188 commits). **No roster change and no contract change:**
  `git log c4f6825..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no commit** across
  56 commits; `src/models.py` is unchanged (`CHAIRMAN_MODEL`/`HEAVY_MODEL` `claude-opus-5`,
  `UTILITY_MODEL`/`FALLBACK_MODEL` `claude-opus-4-8`, `DIGEST_CLASSIFIER_MODEL`
  `claude-haiku-4-5-20251001`); `check_models.py` exits 0 over twelve cards, which licenses only
  the claim that three declarations agree with one another. **D6 is at day thirteen**, and this
  seat's own runtime was queried for the third time: `session_context.model` and
  `last_served_model` both `claude-opus-5`, against `.claude/agents/obsidian-archivist.md:24`,
  which states Claude Opus 4.8. The officer continued to report it unasked at
  `analytics/daily-research/2026-08-23.md:723` and `2026-08-25.md:791`. The qualification block
  under the roster stands and **the roster rows and Model lines are again left unchanged**, for
  the reason given on 2026-08-16: rewriting them would ratify a substitution nobody authorised.
  **D5 unchanged after twelve days** — re-tested by script, eight of nine definitions still
  never name their seat's own vault note; [[integrity-officer]] remains the one that does.
  **D8 unchanged** — both "Zero-cost" bindings live. **D9 opened**:
  `scripts/check_currency.py:30-32` documents a bare-sha commit-citation check that
  `:184` does not implement, which is why an unresolvable citation on this seat's own
  `agents/Project Change Log.md:1021` passed the guard for a month. All contract items are
  Emory's; escalated, not edited. *Audited against `ad66a96`; paths: `.claude/agents/`,
  `prompts/`, `src/models.py`, `agents/`, `views/isds-workflow-3d/workflow.json`,
  `scripts/check_models.py`, `scripts/check_currency.py`, `HANDOFF.md`.*
- **2026-08-22** — Registry re-audited against `c4f6825` (`main`, clean tree, complete
  748-commit history after `git fetch --unshallow`; the container's clone arrived shallow again,
  at 196 commits). **No roster change:** `git log d997c32..HEAD -- .claude/agents/ prompts/
  src/models.py` returns **no commit**, `src/models.py` is unchanged, and `check_models.py`
  exits 0 over twelve cards — which, per the rule adopted 2026-08-16, licenses only the claim
  that three declarations agree with one another. **D6 is at day ten and is now the finding.**
  [[integrity-officer]] has self-reported `REQUESTED claude-opus-4-8 → ACTUAL claude-opus-5` on
  ten consecutive days, six of them since the last registry pass:
  `analytics/daily-research/2026-08-17.md:719`, `2026-08-18.md`, `2026-08-19.md:1148`,
  `2026-08-20.md:1113`, `2026-08-21.md:1024`, `2026-08-22.md:1080`. The qualification block
  under the roster stands and the rows are again left unchanged, for the reason given on
  2026-08-16. **D5 unchanged after nine days** — re-tested this session, eight of nine
  definitions still never name their seat's note; [[integrity-officer]] remains the one that
  does. **D8 opened**: `.claude/agents/site-experience.md:20` carries a second, previously
  unrecorded "Zero-cost" binding alongside `systems-designer.md:17`. All three are Emory's;
  escalated, not edited. *Audited against `c4f6825`; paths: `.claude/agents/`, `prompts/`,
  `src/models.py`, `agents/`, `views/isds-workflow-3d/workflow.json`,
  `scripts/check_models.py`, `HANDOFF.md`.*
- **2026-08-16** — Registry re-audited against `d997c32` (`main`, clean tree, complete history —
  621 commits after `git fetch --unshallow`; the container's clone arrived shallow again at 201
  commits, and a shallow clone misreported the verification ledger's last-touching commit as
  `cf7d99b` when it is `8891c21`). **No roster change and no model drift in the bookkeeping
  sense:** `git log 8ea2ee1..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no
  commit**, and `check_models.py` exits 0 over twelve cards. **The finding is that the
  bookkeeping is not the fact.** All nine definitions declare `model: opus`, a tier alias; the
  five roster rows reading "Claude Opus 4.8" assert a version nothing in the repository pins.
  Confirmed by observation from two seats — [[integrity-officer]] four times unasked, and this
  seat's own runtime reporting `claude-opus-5` on 2026-08-16. A qualification block now stands
  under the roster table; the rows themselves are unchanged, because they record the operator's
  directive and rewriting them would ratify a substitution nobody authorised. **D5 unchanged**
  after three days: eight of nine definitions still never name their seat's note, re-tested this
  session. *Audited against `d997c32`; paths: `.claude/agents/`, `prompts/`, `src/models.py`,
  `agents/`, `views/isds-workflow-3d/workflow.json`, `scripts/check_models.py`, `HANDOFF.md`.*
- **2026-08-13** — Registry re-audited against `8ea2ee1` (`main`, clean tree).
  `git log 667772c..HEAD -- .claude/agents/ prompts/ src/models.py` returns **no commit**;
  **no roster change, and no model drift** — `check_models.py` exits 0 over twelve cards and
  `src/models.py` is unchanged. The finding is not in the roster but beside it: the
  "Adopted method rules by seat" section says those rules are "part of a seat's working
  context", which describes where they are recorded and not where the seat reads. Eight of nine
  definitions never name their seat's note; ten of [[research-analyst]]'s eleven rules and all
  four `label: 1` rows of `scripts/holdout_set.json` are outside that seat's read path. A
  qualification block now says so at the head of the section, and the finding is escalated to
  Emory as [[Workflow Threads]] **D5** because `.claude/agents/` is a contract surface.
  Also repaired: a stray blank line had split the adopted-rules table into two fragments from
  the `locked_set` row onward, so the last thirteen rows rendered without headers.
  *Audited against `8ea2ee1`; paths: `.claude/agents/`, `prompts/`, `src/models.py`,
  `agents/`, `scripts/holdout_set.json`, `views/isds-workflow-3d/workflow.json`.*
- **2026-08-09** — Registry re-audited against `2686422` plus the uncommitted working trees of
  the 2026-08-08 and 2026-08-09 sessions on `fix/restore-council-label`. **No roster change,
  and for the second consecutive session that is itself the finding:** a day that added
  `src/rings.py`, `src/classify_v2.py`, `src/triage.py`, `src/headline_lane.py`, two publication
  gates, a CI workflow and two guard scripts changed **no agent's model, prompt binding or
  contract**. `.claude/agents/` and `prompts/` are untouched in `git status`. Recorded:
  (a) the `.claude/agents/systems-designer.md:17` **zero-cost** line remains falsified and
  remains **Emory's** to edit — second consecutive session escalated;
  (b) the graph re-measured before and after — **125 → 127 notes, 253 → 265 edges, 9 → 11
  WARNs**, 0 orphans throughout — with both new WARNs ([[Claim Map]], pushed over by the new
  **C16** row, and this pass's own session record) **correctly predicted** by the expected set
  adopted on 08-08;
  (c) a note appeared **mid-pass from another process**
  (`working/claude-chat-final-review-prompt-2026-08-09.md`, 11:47) and is named so it is not
  counted as vault work;
  (d) the managed-block backlog grew to **seventeen** and write mode was blocked a **third**
  time — now escalated as a `scripts/build_graph.py` defect (no path filter) rather than
  re-recorded as a backlog;
  (e) the humanizer rule row extended with **round 2** (3 passages, 0 adopted; cumulative 10 run
  / 2 adopted);
  (f) the click-through map **re-verified clean** — v2.2, 30 nodes, 44 edges, all ten targets
  resolve, `systems-designer` at machine row 9 agreeing with its seat note for the first time
  since the 08-08 correction.
  Seat notes updated in the same change set: [[systems-designer]] (D/E, F, G built and each off
  by default; the `check_site_sync` deviation of record; the chart gap), [[research-analyst]]
  (H&H closed by retrieval, and the two claims the retrieval *corrected*), [[integrity-officer]]
  (Walter round 2), [[site-experience]] (homepage repaired, then stale again within the day),
  [[obsidian-archivist]] (audit slice). Session record:
  `analytics/vault-sessions/2026-08-09.md`.
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths:
  `.claude/agents/`, `prompts/`, `agents/`, `moc/`, `views/isds-workflow-3d/workflow.json`,
  `src/`, `scripts/`, `.github/workflows/`, `analytics/`, `seeds/`, `working/`, `HANDOFF.md`,
  `METHODOLOGY.md`, `README.md`, `PLAN.md`, `fingerprint.yaml`, `STATE_OF_THE_ANSWER.md`.*
- **2026-08-08** — Registry re-audited against `2686422` plus the uncommitted master-prompt
  repair session on `fix/restore-council-label`. **No roster change**, and that is the
  finding: `git log 373cce6..HEAD -- .claude/agents/ prompts/` is empty and `git status`
  shows nothing modified under either path, so a session that added ~1,400 lines of code,
  three guards and nine archive corrections changed **no agent's contract**. Recorded:
  (a) the `.claude/agents/systems-designer.md:17` **zero-cost** constraint is falsified by
  the day's classifier finding and is escalated to Emory as a contract change, while its
  vault-note twin is corrected; (b) `build_graph --dry-run` now prints **seven** WARNs, not
  four — three of them per-agent notes, which retires the 2026-07-31 "any per-agent WARN is
  drift" rule and replaces it with a named expected set; (c) the `Project Machinery` broken
  link is **gone**; (d) the managed-block backlog is **twelve** notes and now includes
  [[Claim Map]], with the write-mode run blocked on out-of-bounds files rather than deferred
  by choice. Seat notes updated in the same change set: [[systems-designer]] (Phase 0/1/H,
  the root-cause fix, machine row **9** not 7, zero-cost), [[research-analyst]] (Vanda
  retrieval and the two withdrawn claim classes), [[integrity-officer]] (five fail-closed
  rejections and the ring-at-25 substantive review), [[council-chairman]] (a 2026-08-08
  ruling overcounted by one, corrected from the files), [[site-experience]] (the routed site
  overclaim), [[obsidian-archivist]].
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths:
  `.claude/agents/`, `prompts/`, `src/`, `scripts/`, `analytics/`, `agents/`,
  `views/isds-workflow-3d/workflow.json`, `README.md`, `METHODOLOGY.md`.*

- **2026-08-07** — Fourteen adopted rules from the 2026-08-05, 08-06 and 08-07 sessions added to
  the table above, and each landed in the seat note that will actually be read. **The registry's
  own 2026-08-06 paragraph was found to carry a false commit citation** — `373cce6` credited with
  a `prompts/research_analyst.txt` fix that was `9efafb0`'s — and is corrected in place.
  Graph measurements re-run rather than restated: 117 notes / 231 edges / 0 orphans / 7 WARNs /
  7 pending managed blocks, against the 4 WARNs and 11 pending blocks this note carried since
  2026-08-04. The `Project Machinery` broken link is confirmed closed. The 2026-07-31 rule that
  any WARN naming a per-agent note is drift is **retired**, being false three times over.
  `scripts/check_models.py` exits 0; the ⚠ marks on the two builder-seat card rows are retained
  as historical markers with the closure they point to stated at the row.
  *Audited against `7c08dcf`; paths: `.claude/agents/`, `prompts/`, `src/models.py`,
  `views/isds-workflow-3d/workflow.json`, `agents/`.*
- **2026-08-04** — Registry brought current with the flowchart and with eleven method rules
  adopted 2026-08-01 through 2026-08-04. Corrections: the chart is **30 nodes / 44 edges**,
  not the 28/40 recorded here since 2026-07-31 (`0e7d0f7`, `16ab9d9`); the two builder cards
  sit at machine rows 9 and 10, not 7 and 8; the chart's version is the manifest's **2.2**,
  not the commit-message "v3.0" this note had been using; the two disputed cards now read
  "Model: Claude Opus 5" after `939deaa`, which left the underlying defect intact while
  making it look legitimate; and two new non-agent cards, `relay-request` and `relay-answer`,
  are recorded. Definitions themselves unchanged — the only commit under `.claude/agents/` or
  `prompts/` since `6a5cd2e` appends a managed `Map:` block to one prompt file.
  *Audited against `b76f6c3`; paths: `.claude/agents/`, `prompts/`, `src/models.py`,
  `views/isds-workflow-3d/workflow.json`, `agents/`.*
- **2026-07-31** — Registry audited against `.claude/agents/`, `src/models.py`, and
  `views/isds-workflow-3d/workflow.json`. Definitions unchanged (`ede0f32..e153ce3` touches
  neither `.claude/agents/` nor `prompts/`). Two corrections: the flowchart mapping was
  rewritten for **v3.0** (`21f0240`), which gave all nine seats a card and made the previous
  "two seats have no box at all" sentence wrong; and the model conflict on the
  `systems-designer` / `site-experience` cards is now recorded and escalated. Adopted method
  rules added by seat. Threads note added: [[Workflow Threads]].
- **2026-07-30** — Registry created with all nine agents, in the vault's inaugural
  agent-memory build. Sources: `16836d1` (seven council definitions) and `a852b80`
  (systems-designer, site-experience).

<!-- graph:auto start -->
Map: [[Council]]
<!-- graph:auto end -->
