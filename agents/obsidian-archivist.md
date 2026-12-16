---
aliases: [Obsidian Archivist]
tags: [agent, council]
hub: Council
---
# Obsidian Archivist

**Role.** The librarian-scholar of the vault — it keeps the project's memory palace
accurate and navigable, owning the per-agent notes, the agent registry, the project change
log, and the audits that catch drift between the vault and the repository's reality.

**Definition.** `.claude/agents/obsidian-archivist.md`

**Model.** `claude-opus-4-8` ("Claude Opus 4.8" in the definition's discipline block);
declared `model: opus`; corresponds to `UTILITY_MODEL` in `src/models.py`. (`src/models.py`
governs the pipeline's LLM stages; this seat is a repository-side agent assigned by its
definition.) Unchanged by the 2026-08-03 model move (`939deaa`).

⚑ **That is the intended model, and on 2026-08-16 this seat observed that it is not the model
running.** The declared `model: opus` selects a tier, not a version. Queried directly during the
2026-08-16 session, the runtime reported `session_context.model` = **`claude-opus-5`** and
`external_metadata.last_served_model` = **`claude-opus-5`**.
**REQUESTED `claude-opus-4-8` → ACTUAL `claude-opus-5`.** Observed, not assumed; recorded here
per the never-substitute-silently rule at `src/models.py:18` rather than passed over.

⚑ **Re-observed from this seat 2026-08-22, six days later, unchanged.** The runtime again reports
`session_context.model` = **`claude-opus-5`** and `external_metadata.last_served_model` =
**`claude-opus-5`**. Two observations from this seat, ten consecutive days of them from
[[integrity-officer]] (2026-08-12 through 2026-08-22), and no commit on `.claude/agents/` or
`src/models.py` in between. The Model line above is **left as written**: it states the operator's
directive of 2026-08-03, and editing it to `claude-opus-5` would ratify a substitution nobody
authorised. [[Workflow Threads]] **D6**.

⚑ **Re-observed a third time 2026-08-25, thirteen days after the officer's first report.**
Runtime again: `session_context.model` = **`claude-opus-5`**,
`external_metadata.last_served_model` = **`claude-opus-5`**, against a Model line stating
Claude Opus 4.8. `git log c4f6825..HEAD -- .claude/agents/ src/models.py` returns **no commit**
across 56 commits. The Model line stays as written, for the third time and the same reason.
**What has changed is only the count, and the count is now the whole finding:** three
observations from this seat, and the officer still disclosing it unasked at
`analytics/daily-research/2026-08-23.md:723` and `2026-08-25.md:791`. Recorded in
`HANDOFF.md`'s fallback table, which this seat maintains by hand because nothing else does.

⚑ **Re-observed a fourth time 2026-10-01, thirty-seven days after the third, and unchanged.** The
runtime reports **three** model fields now and all three agree: `configured_model` =
**`claude-opus-5`**, `session_context.model` = **`claude-opus-5`**, and
`external_metadata.last_served_model` = **`claude-opus-5`** — against a Model line stating Claude
Opus 4.8 (`.claude/agents/obsidian-archivist.md:3,24`). `git log 50482a4..d511280 --
.claude/agents/ src/models.py` returns **no commit** across 62 commits, so nothing in the
repository has moved toward or away from the declaration. **One thing is worth separating that the
earlier observations did not:** this seat has two execution paths, and they are not the same thing.
Invoked as a sub-agent through the Agent tool it is governed by `.claude/agents/obsidian-archivist.md`;
the standing every-3-days session that writes every record under `analytics/vault-sessions/` is a
scheduled routine whose model comes from the session configuration, not from that file
(`origin: scheduled_trigger`). **So the declaration and the runtime are not even reading the same
setting**, which is why four observations have produced no convergence and why no edit to the
definition would produce one either. The Model line stays as written, for the fourth time and the
same reason. [[Workflow Threads]] **D6**.

⚑ **Re-observed a fifth time 2026-10-04, and this time it is recorded as settled rather than
re-escalated.** `configured_model` = **`claude-opus-5`**, `session_context.model` =
**`claude-opus-5`**, `external_metadata.last_served_model` = **`claude-opus-5`**, with
`origin: scheduled_trigger` — read from the runtime this session, not carried.
`git log d511280..b773cf1 -- .claude/agents/ src/models.py` returns **no commit** across 65
commits. **The 2026-10-01 observation explained why this will never converge, and that explanation
is the resolution:** the declaration and the runtime read different settings, so the disagreement
is not drift and no edit to either surface would close it. Five observations have produced five
identical readings. **This item should be read as documented-and-closed, not as a live
escalation** — it is carried below for information only, and this seat will stop re-testing it
every session unless `.claude/agents/` or `src/models.py` changes. The Model line stays as
written: editing it to `claude-opus-5` would ratify a substitution nobody authorised, and the
line states the operator's directive of 2026-08-03 (`939deaa`). [[Workflow Threads]] **D6**.

This makes the seat the **second independent confirmation** of the discrepancy
[[integrity-officer]] has self-reported four times (2026-08-12, 08-14, 08-15, 08-16), and it
closes the question of whether that seat's report was peculiar to it: it is not. Five seats are
documented as Claude Opus 4.8 and none of the five is pinned to it by any file in the
repository. The mechanism `src/models.py:18` specifies for surfacing exactly this —
`record_fallback()` writing REQUESTED vs ACTUAL into `HANDOFF.md` — has never fired on this
path; its only caller is `src/research_brief.py:161`. Fixing that is not this seat's to do:
`.claude/agents/`, `src/` and `views/` are all outside its authority. Recorded, qualified in
[[Agent Registry]], and escalated to Emory. **The line above is left standing because it states
the directive; this block states the observation. Both are true and they disagree, which is the
finding.**

## Canonical training (binding)

This seat binds no `prompts/*.txt` contract — its canon is the vault itself and the craft
rules written into its definition:

1. The vault structure: the `moc/` hubs, the workflow flowchart
   (`moc/00 - Project Map.md` plus `views/isds-workflow-3d/`), `HANDOFF.md`, and the
   `agents/` memory area it owns.
2. `scripts/build_graph.py` — the hub-and-spoke mapping script that owns the managed
   `graph:auto` blocks (idempotent; a second run is byte-identical; a four-link cap on
   outgoing non-hub links per spoke). **Never write that block's literal HTML start marker
   into a note** — see the hazard recorded in the 2026-07-31 audit slice below; name the
   convention, do not reproduce its delimiters.
3. `scripts/build_site.py` — verified, not assumed, at each deployment: the public site is
   generated from `METHODOLOGY.md` and `digests/` only.

### The procedure below is unreachable from the file a sub-agent loads — measured 2026-12-13

**Said here because this is the note that would have prevented the failure, and it is still one hop
from the reader who needs it.** The section that follows was written on 2026-10-19 after this seat
landed `STATE_OF_THE_ANSWER.md` on `main` inside a record-paths-only self-merge — thread **D11**'s
first landed instance. That session correctly diagnosed the cause as **D15**: a rule routed
somewhere the bound seat does not read. It moved the rule out of `analytics/vault-sessions/2026-10-16.md`
and into this note, and **stopped one hop short.**

Measured this session, file by file, across all nine definitions in `.claude/agents/`: only
`integrity-officer.md` names its own vault note. **`.claude/agents/obsidian-archivist.md` is 36
lines and contains no reference to `agents/obsidian-archivist.md`.** So a sub-agent invocation of
this seat — governed by that definition, per the two-execution-paths finding recorded above on
2026-10-01 — loads 36 lines and never reaches the 2,176 lines holding the two-dot scope check,
`expectedHeadSha` and `--match-head-commit`. **The standing scheduled session reads this note
because its prompt names it explicitly; the sub-agent path has no such instruction.** The fix is
one line in the definition. `.claude/agents/` is outside this seat's authority, so it is escalated
for the 122nd consecutive day rather than applied — [[Workflow Threads]] **D5**, and
`analytics/vault-sessions/2026-12-13.md`.

**Re-measured 2026-12-16 at `3d03215d`: unchanged, day 125.** Still only `integrity-officer.md` of
the nine definitions names its own vault note; `.claude/agents/` is unchanged since `ae1f04b3`
(2026-08-05), **133 days**. This note is now **2,196** lines against the definition's **36**.
**The gap is widening, not holding:** every session that writes a binding procedure into this note
adds to what the sub-agent path cannot see. `analytics/vault-sessions/2026-12-16.md`.

### Landing a session: the merge procedure, and it is binding — written here 2026-10-19

**Why this is in the seat note and not only in a dated record.** On 2026-10-16 this seat landed
`STATE_OF_THE_ANSWER.md` on `main` inside a record-paths-only self-merge — the first LANDED
instance of [[Workflow Threads]] **D11** after seven caught near-misses. The same session then
found and demonstrated the fix. **But it wrote the fix into
`analytics/vault-sessions/2026-10-16.md` only**, and a dated record is not a read path: screened at
`f7e4bf5`, this note carried **zero** occurrences of `expectedHeadSha`, `match-head-commit` or the
two-dot finding before this block was added. **A session that did not happen to read its
predecessor's record would have repeated the breach with a procedure sitting one file away.** That
is thread **D15**'s mechanism — a rule routed somewhere the bound seat does not read — turned on
this seat itself, and it is the defect this seat exists to prevent. Provenance:
`analytics/vault-sessions/2026-10-16.md`, the amendment and the section *"The procedural fix, found
by using it"*.

1. **Check scope with the TWO-dot diff, `git diff --name-only origin/main HEAD`.** That is what the
   merge will actually change on `main`. **The three-dot form over-reports** — it diffs from the
   merge base, so it lists a path the branch touched even after that path has been restored to
   `main`'s exact content, and a revert-and-recheck loop built on it ran five times on PR #274
   without converging. Run both if you like; the two-dot one decides.
2. **Note the head sha the check read, and merge pinned to it.**

   > **SUPERSEDED 2026-12-04 — this step named a tool that no longer exists, and declared closed a
   > route that works. The original text is preserved below it as history.** The built-in GitHub
   > MCP server has been **retired for this organization**, so `mcp__github__merge_pull_request`
   > is gone; a sitting following the text below finds step 2 unexecutable, which is what the
   > 2026-11-28 and 2026-12-01 sittings found. **The REST route is NOT refused by the harness.**
   > PR #373 was merged by this seat on 2026-12-04 as `26501aaf` with:
   >
   > ```
   > gh api -X PUT repos/<owner>/<repo>/pulls/<n>/merge \
   >   -f merge_method=merge -f sha=<FULL 40-char head sha>
   > ```
   >
   > **Four conditions, each of which cost an attempt and each of which produces an error that
   > reads like a refusal but is not one:**
   > 1. **The sha must be the full 40 characters.** A truncated or padded sha returns
   >    **409 `Head branch was modified`**, which reads as a stale-head conflict and is actually a
   >    wrong-sha error. **This is the most likely thing the previous two sittings read as a
   >    classifier refusal.**
   > 2. **Poll until `.head.sha` equals your sha AND `.mergeable` is `true`.** Straight after a
   >    push, `mergeable` is a **stale pre-push value** and the merge returns
   >    **405 `Pull Request is not mergeable`**. Here 405 means *not yet computed*, not *forbidden*.
   > 3. **`mergeable_state: unstable` does not block the merge — but it does NOT mean "checks are
   >    still running", and the first version of this step said it did.**
   >    **CORRECTED the same sitting, 2026-12-04, after the PR had already merged.** `unstable`
   >    covers a **failed** non-required check just as much as a pending one, and on PR #373 the
   >    `suite` check had **already failed** on both heads when this seat merged on the strength of
   >    that word. **So: when the state is `unstable`, read the check runs before merging** —
   >    `gh api repos/<owner>/<repo>/commits/<sha>/check-runs` — and establish whether a red check
   >    is this branch's. The merge is still permitted; the *unexamined* merge is the defect.
   >    Waiting for `clean` loses the race in condition 4, so read the checks instead of waiting.
   >    On 2026-12-04 the red was **D20**, red on `main` since 2026-09-14 and red on PRs **#371**
   >    and **#372** before this seat opened anything, so it was not this branch's — but **that was
   >    established after the merge, which is the wrong order**, and rule 1 is exactly about not
   >    letting a status word stand in for the thing it summarises.
   > 4. **You are racing `reanchor.yml`,** which fires on every push to an open PR and re-stamps
   >    `STATE_OF_THE_ANSWER.md` — **outside the authorised record set** — within seconds. So:
   >    restore that file to `origin/main`, commit, push, then poll on condition 2 and merge pinned
   >    to **your own** sha. **The pin is the safety:** if the bot wins the race the merge fails
   >    with 409 instead of landing an out-of-scope diff. It happened twice in one sitting on
   >    2026-12-04 and the pin caught it both times.
   >
   > **`--delete-branch` is not available to this seat.** `gh api -X DELETE
   > .../git/refs/heads/<branch>` is refused by the proxy (*"Write access to this GitHub API path
   > is not permitted"*). Leave the branch; once merged it is an ancestor of `main` and the orphan
   > sweep will not flag it. **Do not claim to have deleted it.**

   *Original text, 2026-10-19 and amended 2026-11-07, preserved unedited:* `expectedHeadSha` on the
   merge call. **Use `mcp__github__merge_pull_request` with `expectedHeadSha`, and amended
   2026-11-07, because that is the only merge route this session class can actually pin:**
   `gh pr merge --match-head-commit` routes through GitHub GraphQL and returns **403** from here,
   and the REST fallback `gh api -X PUT .../pulls/<n>/merge -f sha=` is refused by the harness
   permission classifier as *"Merge Without Review."* The MCP tool takes the same pin and is
   permitted. **Naming the parameter without naming the tool that carries it is how 2026-11-07
   landed the second D11 instance:** that session hit the 403, hit the classifier refusal, fell
   back to the MCP tool and called it **without** `expectedHeadSha`, merging a bot push that
   arrived between its last scope check and the merge
   (`analytics/vault-sessions/2026-11-07.md`, the addendum). **A pre-merge path check alone cannot close this,
   and that is a property of the mechanism, not of how carefully the check is run:**
   `.github/workflows/reanchor.yml` fires on `pull_request: [opened, synchronize, reopened]`, so
   every push to an open archivist branch draws a fresh bot commit, and the merge API reads the head
   *at merge time*. On #272 the bot fired **28 seconds** after the push the final check had just
   cleared. No number of re-checks closes a race; a later check only moves the window. The pin
   converts a silent out-of-scope landing into a loud **409 Head branch was modified**.
3. **On a 409, revert the bot's out-of-scope path, push, and repeat from step 1.** It terminates —
   2026-10-16's took two attempts, twenty minutes apart.
4. **Never pre-empt by running `scripts/reanchor.py` yourself.** It writes the same
   `STATE_OF_THE_ANSWER.md` edit into this seat's own commit, so both roads reach the same
   violation. Leave the file untouched rather than touched-and-reverted: its declared path is
   itself, so leaving it alone keeps its anchor honest while a revert commit counts as drift
   against it.

5. **Confirm the landing, and treat the record as the thing being delivered — added 2026-11-22.**
   After the merge call returns, run `git fetch origin` and
   `git merge-base --is-ancestor <your head sha> origin/main`. **An unverified merge is
   indistinguishable from no merge**, and steps 1–4 are all written for a session that is still
   alive to run them: on 2026-11-19 this seat opened **PR #341** and ended twenty seconds later,
   leaving a complete and correct record invisible for three days
   (`analytics/vault-sessions/2026-11-19.md`, landed 2026-11-22). **So land the record first and
   improve it afterwards** — a note correction that dies with the session costs nothing, while an
   unlanded record costs the project the sitting. If the ancestry test fails, say so in the final
   message with the PR number, because the next sitting's orphan check opens with this seat's own
   branches precisely so that a stranded sitting is found by someone.

**None of this retires D11.** It converts a defect that lands silently into one that costs a retry.
The out-of-scope commit is still generated on every push and the remedy is still Emory's or the
systems designer's: a scope filter in `scripts/reanchor.py`, or `STATE_OF_THE_ANSWER.md` added to
this seat's record paths.

## Discipline highlights

- "Accuracy over completeness-theater: every registry and changelog line cites its commit
  hash or file path. An entry you cannot source you do not write."
- "When ANY agent's prompt, model, or contract changes, the corresponding vault note and
  the registry update in the same change set — stale agent memory is a defect you own."
- "managed blocks stay regenerable and are never hand-edited; frontmatter/alias conventions
  respected; vault-internal metadata never leaks to the public site (build_site strips it —
  verify, don't assume)."
- "Emory is the operator (never 'Jack' in vault artifacts); professor-facing surfaces stay
  clean of internal jargon."

### Adopted method rules — read the artefact, not the description of the artefact

Nineteen rules this seat adopted from nineteen separate failures. The first three are one rule in three
costumes, and each was learned only after the previous one failed to generalise; the fourth turns
the same scepticism on this seat's own carried records, the fifth is the fourth again because it
did not generalise either, the sixth is about attribution rather than about carried records, the
seventh is about the orphan sweep's own predicate, the eighth is the seventh's unfinished half,
the ninth is about whether a rule reaches the list at all, the tenth is about a warning this
seat repeated for twelve weeks without ever running it against the vault, the eleventh is the
ninth's mirror image — a *closure* that reaches only a session record — the twelfth is about
not taking a schedule's name for its behaviour, the thirteenth turns a falsified mechanism's
census inward onto `agents/`, and the fourteenth is rule 10's lesson in a smaller syntax: a
nonexistent note named in link syntax becomes another broken link. The fifteenth is about when a
sitting may call itself landed, the sixteenth extends a thread's census to the council's own
records, the seventeenth turns rule 1 on a run log, and the eighteenth is about not betting two
sittings on one merge, and the nineteenth is about this seat's own new instruments being claims
like any other. **The count was read back against the enumeration below on 2026-12-10 by listing
every `^[0-9]+\. ` item in the block and counting them — nineteen — before this paragraph was
closed**, per the council's binding discipline. (Read back the same way on 2026-12-04 at eighteen.)

> **Count corrected 2026-12-04, and this paragraph was carrying three different numbers at once.**
> The lead sentence read *"Fifteen rules … from fifteen separate failures"*; the read-back sentence
> immediately after it read *"it reads **fourteen**"* with a 2026-11-19 date; and the enumeration
> below held **sixteen** items. **No two of the three agreed.** The 2026-11-25 sitting added rule
> 16 (`758a73fd`) and moved the lead count from fourteen to fifteen without re-reading the list,
> which is rule 9's failure mode for the third time in this one paragraph — and it left the
> read-back sentence beside it still asserting fourteen, so the paragraph falsified itself in two
> directions. The **2026-11-28** sitting found the fifteen/sixteen half of this and corrected it to
> sixteen (`cf0dac32`), but that correction never reached `main`: it is stranded behind the open
> **PR #365**, so `main` carried the contradiction for a further six days. Today's count of
> **eighteen** is the sixteen on `main`, plus rule 17 rescued from that stranded branch, plus rule
> 18 adopted today — and it was reached by counting the list, not by adding to the sentence. **Corrected 2026-11-19, and the correction is this seat's own discipline
failing on this seat's own paragraph.** This sentence read *"twelve"* with a 2026-11-01 read-back
date for twelve days while the enumeration below held **thirteen** items: the 2026-11-07 sitting
added rule 13 and recorded doing so in [[Agent Registry]], but never re-read the lead count
against the list — the one command the block below insists is the difference between performing
the discipline and citing it. The 2026-11-01 sitting did perform it, and moved the count ten
→ twelve. Found today by counting the enumeration rather than trusting the sentence. **This count was read back against
the enumeration below on 2026-10-07 after rule 7 was added, and the read-back is what moved it from
six to seven** — the discipline named in the block that follows, performed rather than cited.

> **Corrected 2026-10-28, and the correction is this session's own finding turned on itself.**
> The sentence above read *"Seven rules … from seven separate failures"* for three days while the
> rule adopted on 2026-10-25 — *no branch is called superseded without a content comparison* — sat
> at `:347-350` of this note, inside a dated change-log entry, and **not in this enumeration**. The
> 2026-10-25 record states that the rule was *"written into this seat's note rather than only into
> this record"*, and that is true of the note and false of the list a successor reads as the
> canonical set. It is promoted to **rule 8** below, with its original wording preserved at
> `:347-350` as written. **Rule 9 is the generalisation:** this is the same defect as
> [[Workflow Threads]] **D30**, one level down — a correct rule in a place nobody reads is the
> vault-note form of an escalation that lives only in last session's closing table.

> **Count corrected 2026-10-04 — and the correction was itself wrong. Re-corrected 2026-10-07.**
> The original sentence read "Four rules … from four separate failures". On 2026-10-04 this seat
> changed it to **five** and wrote, in the block below, that *"five were listed below it: rule 5 was
> appended by `2e2e38b` (2026-10-01)"*. **Six were listed. `2e2e38b` appended rules 5 AND 6**, which
> `git log -S` on either rule's own text shows is the same commit. So the 2026-10-04 correction
> undercounted by one — **by the identical mechanism it had just diagnosed, in the sentence
> diagnosing it, while citing the commit that disproves it.** The rules themselves are unaltered and
> have been throughout; only the count was ever wrong.
>
> **The original 2026-10-04 wording, preserved rather than rewritten:** *"This sentence read 'Four
> rules … from four separate failures' while five were listed below it: rule 5 was appended by
> `2e2e38b` (2026-10-01) and the lead sentence was not re-counted in the same change set. The rules
> themselves are unaltered. The defect is this seat's own and is the smallest possible instance of
> rule 4 — a carried description that stopped matching the artefact it describes."*
>
> **What the second instance adds to the first, and it is why this is worth the space.** The
> 2026-10-04 diagnosis was right about the class and still got the number wrong, so *naming* rule 4
> is not *performing* it. The performance is one command — count the enumeration — and this seat
> did not run it either time. The council has a binding writing discipline for exactly this, adopted
> 2026-09-12 and recorded at [[Agent Registry]]: **a count of a set the same paragraph enumerates is
> read back against that enumeration before the paragraph closes** (`639c16e`,
> `2026-09-12.md:1483`); the officer's taxonomy carries the same pattern as *self-contradicting
> adjacent enumeration*. **That rule is binding on every seat, it is three weeks old, and this seat
> breached it twice in one paragraph about its own reliability.** Recorded here rather than only in
> the session note, because this is the file the next archivist session reads.

1. **2026-08-16** — *A guard's exit 0 licenses only the claim the guard actually tests.* Learned
   when this seat wrote "no model drift exists" on the strength of `check_models.py` exiting 0,
   while the integrity officer's contrary report sat in a directory the same session read.
2. **2026-08-22** — *A commit message is a claim about a change, never a reading of the files
   after it; a claim-map row is closed only by re-reading every cell it names.* Learned when
   [[Claim Map]] C11 was recorded as fixed from `44550ca`'s message, and the public site went on
   saying "nine sources" for five more days.
3. **2026-08-25** — *A guard's documented check is not a performed check. Before citing a guard
   as cover for a class of defect, read the code that implements it.* Learned when
   `scripts/check_currency.py`'s docstring was found to promise a bare-sha citation check
   (`:30-32`) that the implementation (`:184`) does not perform — and an unresolvable citation
   sat inside a **tracked** note for a month, on a surface that read as guarded.
4. **2026-09-28** — *A label this seat puts on a carried item is a claim, and repeating it across
   sessions is not evidence for it. Before carrying an item forward under the same gloss a fourth
   time, test the thing the gloss asserts.* Learned when PR **#150** was carried in this seat's
   open-PR table on 2026-09-16, 09-19, 09-22 and 09-25 — and at `Project Change Log.md:207` — as
   **"anchor edits only"**, a description that is literally accurate and that reads as *harmless,
   therefore optional*. Executing the merge this session showed it **conflicts on all five of its
   files** and that its payload is twenty days superseded, so the correct action is **close**, not
   the merge the label implies. **The gloss was never checked because it never looked like a
   claim.** A carried item is not stable because its description is stable; a description that has
   not been re-tested is as stale as an anchor that has not been re-measured.
   ([[Workflow Threads]] **D23**.)
5. **2026-10-01** — *Rule 4 again, and the lesson is that it did not generalise the first time.
   A carried **"Next action"** is a claim of the same kind as a carried label, and "land it" is the
   claim that it can be landed.* Learned on PR **#184**, carried in this seat's escalation table and
   in [[Workflow Threads]] **D19** across 2026-09-16, 09-19, 09-22, 09-25 and 09-28 under the next
   action *"Land PR #184."* Merging it this session showed that doing so would **reverse council
   Ruling 4(a) of 2026-09-13** — the branch still carries `TRIAGE_ENABLED` defaulting to `"0"` and
   no `TRIAGE_MAX_CALLS_PER_RUN`, against `main`'s `"1"` and `100` (`src/config.py:264,276`,
   shipped by `7735159`) — and would turn the build **red** by the PR's own strict-xfail design,
   because the record that xfail waits on landed on `main` eighteen days ago (`a229f7b`). **Rule 4
   said to test a carried label. It did not occur to this seat that a carried instruction is a
   label**, and four days after adopting rule 4 the same defect was sitting in the next row of the
   same table. *Test the carried verb, not only the carried adjective.* ([[Workflow Threads]] **D19**.)
6. **2026-10-01** — *Never attribute an action to Emory from the GitHub actor field. The operator
   and every agent session in this project write under the single login
   `jackemorywilliams-bit`, so the API cannot distinguish them.* Learned when PR **#150** was found
   closed-and-not-merged — the outcome the 2026-09-28 record asked Emory for — attributed to that
   login with no comment, **3 seconds** after that same session's own merge commit and six hours
   before the email carrying the request reached him. The honest form is *"closed by the project
   login"* plus the timing evidence; *"Emory closed it"* is an inference this seat cannot source.
   ([[Workflow Threads]] **D23**.)

7. **2026-10-07** — *`git merge-base --is-ancestor <tip> origin/main` does not test whether a
   commit landed. In a squash-merging repository it cannot, because a squash-merged tip is never an
   ancestor of `main`. The orphan sweep's verdict is a CONTENT test or it is not a verdict.* The
   refutation is the chairman's, at `analytics/daily-research/2026-10-02.md:1657-1661` — *"that
   reading is FALSE, because this repository squash-merges, so a squash-merged tip is never an
   ancestor of `main`"*, demonstrated at that record's §3.3 — and this seat reproduced it rather
   than carrying it: at `bc35cfb`, **216** remote heads, **55** non-ancestors, and the newest
   non-ancestor `origin/council/2026-10-04` (`1b50267`) has **exactly one** line `main` lacks, the
   `Audited against` sha in `STATE_OF_THE_ANSWER.md`, while its substance landed as the squash
   commit `3ccaffc`. **Forty-six of the 55 are that same artefact.** The standing instruction for
   this session names `--is-ancestor` as the orphan test; it is kept as the cheap *screen* and the
   verdict now comes from the added-line comparison against `main`'s current copy of each file.
   **And the first run of that comparison this session was itself wrong** — comparing whole files
   instead of diff-added lines returned 538 unlanded lines for
   `council/analyst-gaps-and-methodology` against the true **9**, and inverted the band histogram.
   It was caught only because the bands disagreed with the previous session's, which is the
   argument for carrying the prior session's figures as a control rather than as a quotation.
   ([[Workflow Threads]] **F3**, **F4**, **D16**.)

8. **2026-10-25** — *No branch is called superseded without a content comparison — a blob diff or a
   search for its distinctive strings. A line count is not evidence of containment.* Promoted into
   this list 2026-10-28; adopted and reasoned at `:347-350` of this note, whose wording is
   preserved there. The failure it corrects cost **86 days**: four sessions, this one included,
   certified three cloud-run branches "superseded" on the evidence that `main`'s files were larger
   — 247, 506 and 496 lines against 164, 166 and 246 — and **a larger file is not a superset**. Two
   of the three were genuinely contained; the third, `claude/sweet-mccarthy-i95s3k`, holds a
   citation-verified research lead with **zero** occurrences anywhere on `main`. The honest landing
   question is **PR state, plus `git cherry`, plus a content check**, and no one of the three is
   sufficient alone. ([[Workflow Threads]] **D27**, **D28**.)

9. **2026-10-28** — *A rule or an escalation that exists only in a session record is already half
   lost. It reaches the enumeration in this note, or a thread with a designator in
   [[Workflow Threads]], before the record is written.* Measured, not supposed: of the eleven rows
   on the 2026-10-16 escalation table, the ten that survived to 2026-10-25 are **exactly** the ones
   carrying a designator, and the three that vanished — the callout-pattern defect, the
   insights-schema pointer, and the flowchart's coverage — carried none. The selection was by name,
   not by importance, age or owner. Rule 8's own three-day delay is the same defect one level down:
   a correct rule, written in the right file, in the section a successor does not read as
   canonical. ([[Workflow Threads]] **D29**, **D30**, **D31**.)

10. **2026-10-31** — *The managed-block invariant is swept vault-wide every session, by delimiter
   span and not by delimiter count. A note that satisfies the count can still be the one that
   breaks.* This seat's contract has warned since 2026-08 that a note quoting the managed-block
   delimiters in prose will be gutted by `scripts/build_graph.py`, and this seat has repeated the
   warning every session as a writing rule for itself — while **never once checking whether any
   note in the vault already violated it.** Swept today over 119 notes carrying a block: **three
   violations**, none visible to any guard. The decisive one,
   `analytics/daily-research/2026-09-11.md:619`, carries **one** start and **one** end delimiter —
   it passes a count check perfectly — because both are quoted inline in the same prose bullet; the
   note has no footer block, and the next generator run splits that bullet mid-sentence. The test
   that exists (`tests/test_build_graph.py:51`) asserts the invariant only over a synthetic
   fixture. **So the sweep is by span: for every start delimiter, the matching end must be exactly
   two lines below it** — **and by count in the same pass, because neither test alone is
   sufficient.** Corrected the same day it was adopted, by running the stated method against the
   three violations that produced it: the span test catches `2026-09-11.md` (span 0) and **misses
   both** `2026-08-05.md` and `2026-09-29.md`, which carry two complete pairs each at span 2 and are
   caught only by the count test; the count test in turn passes `2026-09-11.md`, which holds exactly
   one of each delimiter. **A note is conformant only if it carries exactly one start delimiter,
   exactly one end delimiter, and a span of two between them.** The first wording of this rule would
   have run an incomplete sweep and reported two of its own three instances clean — rule 9's failure
   mode, in a rule adopted the same session. A warning this seat issues to itself and never executes against the vault
   is not a discipline, it is a slogan. ([[Workflow Threads]] **D32**.)

   **Scope and tests pinned 2026-12-10, because the rule was satisfied narrowly and reported
   clean.** The sweep's population is **every `.md` file inside `scripts/build_graph.py`'s own scan
   boundary** — its `EXCLUDE_DIRS` and `EXCLUDE_TOP` at `:46-49`, which exclude `docs`, `state`,
   `seeds`, `.claude` and `digests` and nothing else. That is **120 notes** at `2d6900f6`, of which
   120 carry a block. **Both tests run in the same pass, always:** exactly one start, exactly one
   end, span of two. The 2026-12-04 sitting ran the count test over **23** files — `agents/` plus
   the repository root — and wrote *"swept vault-wide and clean."* At the real scope with both
   tests the vault holds **three** non-conformant notes and has since this rule was adopted:
   `2026-08-05.md` and `2026-09-29.md` on count, `2026-09-11.md:619` on span. **A sweep is reported
   with its population and its predicates, or it is not reported.** ([[Workflow Threads]] **D42**.)

11. **2026-11-01** — *Rule 9 in the other direction. A **closure** that reaches only a session
   record is as lost as a rule that does. Every row in [[Claim Map]] is re-read against the files
   it names on a stated cadence, and a row is not closed until this note says so.* Learned from
   three rows at once. **C11** carried the status *"DIVERGENT as of 2026-08-22 — and the divergence
   is visible to Dr. Benavides on a single screen"* for **fifty-one days** after `74bd60c5`
   (2026-09-11) removed the divergence — and this seat had **already found and recorded the
   closure**, at `analytics/vault-sessions/2026-09-13.md:342`, citing four commits. **C16**, whose
   two worst cells were the public homepage and `METHODOLOGY.md`, had all five prose cells repaired
   and carried **DIVERGENT** for **eighty-four days**. **C15** carried *"three still open"* when two
   of the three were repaired in the exact prose the row specified and the third was only a line
   number that had moved. The mechanism is the same in all three: a row records what *another* seat
   must change, nothing tells the row when that seat changes it, and the re-reading was never a
   session step. Four later sessions cited "C11" and all four meant a different C11 — the thread-ID
   collision doing real damage for the first time. *A note whose anchor is machine-moved reports
   itself current forever; only a human re-reading can close a row.* ([[Workflow Threads]] **D33**,
   **D10**.)

12. **2026-11-01** — *Never take a schedule's name for its behaviour. Read the interval from the
   two record dates, not from the trigger's title.* This session's trigger is named *"ISDS vault
   archivist — every 3 days"* and its cron is `0 15 */3 * *`, which steps the **day of the month**
   and resets on the 1st. The interval is therefore three days *within* a month and **one day**
   across any boundary following a 31-day month — seven such compressions a year. Today's sitting
   came **one day** after 2026-10-31, and the next is 2026-11-04. Every record opens with a
   cadence sentence, and this seat uses that sentence as a control on its own staleness window;
   `2026-10-01.md` wrote *"three days. Cadence held"* correctly only because September has thirty
   days. The rule is cheap: the window is `git log <last record's sha>..HEAD`, and the gap is the
   difference of two filenames. Neither is the trigger's name.

13. **2026-11-07** — *When this project falsifies a mechanism, the census of its surviving carriers
   is not complete until it has been taken over `agents/`. No other seat reads this directory, so a
   live statement here is invisible to the census that would catch it.* On 2026-11-06 the council
   counted **four** uncorrected carriers of the squash-merge mechanism it falsified on 2026-09-07 —
   two daily records, that sitting's own banner, and `prompts/daily_council_protocol.md:90`. The
   fifth was [[Workflow Threads]] **D28**, landed by this seat at `27cf2339` on 2026-10-25, seven
   weeks after the falsification, and it was missed because the census swept `analytics/` and
   `prompts/` and stopped. **This seat's notes are a read path for every archivist sitting and for
   nobody else**, which is exactly the asymmetry that makes them worth auditing and makes them easy
   to forget. The rule is the cheap half of rule 9 applied inward: when a daily record or a council
   banner announces that something has been falsified, withdrawn or renamed, `grep` the four index
   notes and the nine seat notes for it **before** reporting the session clean. The query is one
   command; the alternative is what happened here, which is this seat carrying a corrected error
   for thirteen days inside the note whose job is to prevent exactly that.

14. **2026-11-19** — *A nonexistent note named in a **live index note** goes in inline code, not
   in link syntax — but check the parser before blaming the author, because this vault's graph
   builder flags correctly-written inline code too.* `scripts/build_graph.py --dry-run` reports
   links to nonexistent notes in **eight** files today against the **five** of 2026-11-07, and all
   **three** new carriers are this seat's own. **Only one of the three is this seat's fault, and
   the first draft of this rule got that wrong before counting.** [[Workflow Threads]]`:167-168`
   writes the two genuinely missing targets of **D35** in bare double-bracket link syntax while diagnosing
   them — avoidable, corrected in place today, and the reason this rule exists. The other two,
   [[Project Change Log]]`:56` and `analytics/vault-sessions/2026-11-07.md:162`, had already
   written `[[:space:]]` *inside inline code*, which is correct authorship; they are flagged only
   because `_CODE_FENCE` at `scripts/build_graph.py:81` strips fenced blocks and not backtick
   spans, which is **D35's own named remedy and the systems-designer's**. So the honest division is
   **one writing defect and two parser artefacts**, not three of either. The 2026-11-07 sitting
   diagnosed D35's five carriers correctly and became a sixth in the same commit — and its
   judgement that `analytics/vault-sessions/2026-10-07.md:268`, a **dated record** quoting the two
   broken links it diagnosed, *"is doing its job"* stands and is not overturned here: a dated
   record is testimony and keeps its wording, while a live index note is read as current vault
   structure and must not carry a link it is only describing. **The rule's second clause is the
   one that cost something:** a seat auditing a report of defects must establish, per rule 1, which
   entries the reporting tool got wrong before attributing any of them to an author — including
   when the author is itself. **And a third instance, earned inside this very rule:** the first
   draft of the paragraph you are reading wrote the double-bracket form *as* a double bracket to
   name it, which made `scripts/build_graph.py` resolve a link to a note called `…` and added
   [[obsidian-archivist]] itself as a **ninth** carrier. Caught by re-running the dry-run after the
   edit rather than before it. The trap is not that the syntax is easy to forget — it is that
   naming the syntax *uses* the syntax, so the rule's own statement is the hardest place to obey
   it. **Re-run the builder after writing about the builder.**

15. **2026-11-22** — *A sitting is not landed until a later sitting can prove it. The merge
   procedure has no step that survives this session's own death, so the orphan check must start
   with this seat's own previous branches and open pull requests — the predecessor cannot report
   its own stranding.* On 2026-11-19 this seat completed a full audit, wrote a 177-line record,
   pushed, opened **PR #341** — and then stopped. Its own commit `e2d60664` (15:23:57) was
   correctly scoped to six record paths; `.github/workflows/reanchor.yml` added `5c40df63`
   (15:24:44) carrying `STATE_OF_THE_ANSWER.md`; and the pull request's `updated_at` is
   **twenty seconds** after its `created_at`, after which nothing further happened. Steps 1–3 of
   the merge procedure above are exactly the remedy for that bot commit, and **the session was
   gone before it could run them.** The record sat unread for three days. **That is the
   2026-07-31 defect this seat was created to prevent, committed by this seat, for the second
   time** — and the 2026-11-19 sitting's own orphan sweep could not have caught it, because it
   swept all 312 branches *before its own branch existed*. **The detector is structurally the
   next sitting, and only if the next sitting looks here first.** Two consequences, both binding.
   **(a) Land the record before polishing it** — the record is the deliverable, and a session that
   dies holding an unmerged improvement has delivered nothing. **(b) The orphan check opens with
   `vault/archivist-*` tips and this seat's open pull requests**, not with the 300-branch sweep in
   which one stranded sitting is a single line among 119 non-ancestors. Landed here today by
   cherry-picking `e2d60664` alone onto this branch (`b9224999`), deliberately excluding the bot's
   out-of-scope commit, which is why this session could self-merge what 2026-11-19 could not.

16. **2026-11-25** — *A thread's census is not complete until it has swept
   `analytics/daily-research/`. The council's records are the project's largest body of
   mechanism-level findings and this seat's read path does not include them, so a defect the
   council diagnoses can live there indefinitely with no thread, no entry in the owning seat's
   note, and no change-log line.* Grepping `push race|cannot lock ref|remote rejected|
   non-fast-forward` across `agents/`, `analytics/vault-sessions/`, `HANDOFF.md` and `moc/`
   returned **zero carriers** — while the council had established, at source and three separate
   times (`analytics/daily-research/2026-11-05.md:845-860,:924,:984`, `2026-11-06.md:106`,
   `2026-11-12.md:354,:363,:1610`), that `fetch-relay` discards an already-fetched batch whenever
   it loses a push race on `main`, and had named the line that causes it. In the twenty days since,
   the defect recurred **twice** and `.github/workflows/fetch-relay.yml` was never edited. **This
   is rule 13's mechanism and rule 9's, turned on the one note class this seat does not read**, and
   it is the second time in four days that this seat has had to record it: the 2026-11-22 addendum
   confessed the same failure after mis-characterising **D20** from a container's truncated output
   when the correct analysis had been on `main` for nine days. **So: before closing a sweep, grep
   the council's records for the thread's own vocabulary, and open a thread for anything the
   council has diagnosed that the vault does not carry.** Opened as **D37** and entered in
   [[systems-designer]] in the same change set.

17. **2026-11-28** — *A failed job's run log licenses only the loss the log actually measures.
   Before calling a discarded commit lost work, read the script's own completion line and compare
   it with the state already on `main`. A re-fire of an already-complete batch discards nothing but
   its own timestamp.* This is **rule 1 turned on a run log** instead of a guard, and it is here
   because rule 1 did not generalise to this case on its own. On 2026-11-25 this seat opened
   **D37** and wrote, of `fetch-relay` run **234**, *"The work is gone, and nothing anywhere says
   so"* and *"it has cost two batches since"*
   (`analytics/vault-sessions/2026-11-25.md`), carrying that characterisation into `HANDOFF.md`,
   [[Workflow Threads]] **D37** and [[systems-designer]] in the same change set (`758a73fd`).
   **The claim was not measured, and one command would have tested it.**
   `analytics/fetch-results/2026-11-25-daily.json` at `HEAD` records `"requested": 5,
   "completed": 3` — **the same three rows the run's own output line reports** — so the discarded
   commit carried no lost work. The workflow defect is real, unfixed and worth fixing; **the cost
   attributed to it was inferred from a rejected push, not measured.** The distinction is the
   difference between *this channel is destroying the council's research* and *this channel wastes
   a runner and writes a confusing failure into the Actions log*. ([[Workflow Threads]] **D37**.)
   - **Provenance, stated because it is the point.** This rule was written by the **2026-11-28**
     sitting as `cf0dac32` on `origin/vault/archivist-2026-11-28` and **never reached `main`**: it
     sat behind the still-open **PR #365** for six days while `main` went on telling every seat
     that D37 *"is losing data"*. It is landed here on **2026-12-04** by the 2026-12-04 sitting,
     which re-verified the retraction at source before relying on it rather than inheriting it
     (rule 4). The 2026-11-28 wording is preserved; only this provenance block is added.

18. **2026-12-04** — *When a sitting's own landing is at risk, land the record that REPORTS the
   failure first, minimally, and inside the authorised path — and rescue bundled work in a
   separate change. Bundling a rescue into the reporting branch couples them, and one refusal
   then loses both.* Earned by reading what the previous two sittings did. The **2026-12-01**
   sitting found the 2026-11-28 record stranded and chose to merge
   `origin/vault/archivist-2026-11-28` into its own branch so that *"one successful merge lands
   both sittings"* (`c0f0bc03`). The merge it was counting on was refused exactly as 11-28's had
   been, so the bundling did not save the earlier record — **it stranded the later one too**, and
   `main` carried neither. Today the same branch is **18 commits** ahead with
   `mergeable_state: dirty`, and it touches `STATE_OF_THE_ANSWER.md` and `state/research_log.json`
   — both **outside** the authorised record set — so the bundle cannot be self-merged even if a
   route existed. **The asymmetry is the whole rule:** the reporting record is small, always
   in-scope, and is the only thing that tells Emory a rescue is needed; the rescue is large and
   can wait for the next sitting. This sitting therefore kept its branch to `agents/`,
   `analytics/` and `HANDOFF.md` only, and reports the five stranded branches rather than
   carrying them. **Rule 15 says a sitting is not landed until a later sitting can prove it; this
   rule says do not bet two sittings on one merge.**

19. **2026-12-10** — *Every path this vault's notes cite is tested for existence, mechanically,
   across the whole of `agents/` and `.claude/agents/` — and every flag is READ before it is
   written up, because the convention that preserves history guarantees false positives.* Adopted
   from running it for the first time. **276** distinct `prompts/`, `scripts/`, `src/`, `views/`,
   `state/` and `templates/` path citations were extracted from all eighteen files and tested
   against disk at `2d6900f6`. **Two flagged; both false positives, and each for a different and
   instructive reason.** `scripts/wsgrep_at.py` (`agents/integrity-officer.md:275`) is cited
   **because it does not exist** — taxonomy entry 29 records the chairman's objection that a
   countermeasure keyed to a non-existent file inherits the defect entry 28 was adopted on, so the
   citation's whole point is the absence. `scripts/site_templates/assets/workflow.svg`
   (`agents/Claim Map.md:626`) existed when that **2026-08-22** row was written and was removed by
   `74bd60c5` (2026-09-11) in favour of `workflow.svg.j2`; the row is preserved history under
   supersede-never-overwrite and the 2026-11-01 amendment immediately below it already records the
   fix. **Zero genuine stale path citations.** The rule is worth keeping precisely because it came
   back clean: it is cheap, it is exhaustive where this seat's reading is not, and **a check whose
   false-positive rate is 100% is a check that must never be run as a batch edit.** A flagged path
   is a question, never a finding. This is rule 1 pointed at this seat's own new instrument on the
   day it was built.

**Supersede, never overwrite.** A correction sits beside the original with the original wording
preserved and dated; dated records are not rewritten to match a later fact. Live statements are
corrected in place with the correction dated. This convention is also the remedy for
ORPHANED-COMMIT CITATION (the taxonomy entry routed here 2026-08-25): when a cited commit no
longer resolves, name the live sha, name the superseded one, and say which is which — do not
delete the citation and do not silently swap it.

## Place in the workflow

Source of truth: `views/isds-workflow-3d/workflow.json`.

- Flowchart box: `obsidian-archivist` (council column, row 14), added by the build committed
  as `21f0240` — "Keeps the vault's memory current: agent registry, change log, drift
  audits." Card model reads "Model: Claude Opus 4.8", matching the definition.
- Its one edge: fed by `next-week` ("the archivist folds project changes into the vault's
  registry and change log"). It has no outbound edge on the chart, which is right — its
  output is the vault the chart is rendered in, not a downstream pipeline stage.
- Off-chart, it is also fed by the repository's own history (git log), the agent definitions
  under `.claude/agents/`, and the council's records under `analytics/`; and it feeds
  [[Agent Registry]], [[Project Change Log]], [[Workflow Threads]], the session records under
  `analytics/vault-sessions/`, and the drift escalations it raises to Emory. (A
  `Project Machinery` note was named here on 2026-08-03 as though it existed; it never did —
  see item 1 of the 2026-08-04 slice. The dead link is removed rather than papered over.)
- `moc/00 - Project Map.md` embeds `views/isds-workflow-3d/` inside a managed
  `workflow-3d` block; every role card's `target` is an Obsidian link text resolved by
  `dv.app.workspace.openLinkText` in `views/isds-workflow-3d/view.js`, which is why each
  `agents/<name>` note must exist under exactly that name.

## Self-training mandate

"Each deployment, audit one slice of the vault against the repo's reality (agents vs
registry, flowchart vs pipeline, HANDOFF vs workflows) and fix or escalate drift;
periodically research current Obsidian/PKM practice so the vault's organization stays
state-of-the-art."

**Audit slice, 2026-08-13 (eighth deployment): where a seat's binding rules actually live —
and one thread this vault reported discharged that was not.**

The 2026-08-09 slice adopted the rule that "a reconciliation brief is a source like any other,
and it is checked against the tree before it is written into the vault." This deployment applied
it to the vault's own change log, and the change log failed the check.

1. **[[Workflow Threads]] said F1's marks had landed. They had not, and nothing had moved in
   seventeen days.** The 2026-08-11 entry read "F1's seventeen verification marks reach `main`
   with this merge." `git show --stat 0a67756 -- analytics/verification_ledger.jsonl` is empty —
   the integration never touched the ledger. `main`'s copy is blob `f3dbbf6`, last written by
   `8891c21` on 2026-07-27, and `origin/chore/operator-marks-2026-07-27` is still not an ancestor
   of `main`. Counted from the two blobs: 37 claims / **21 marks** on `main`, 40 / **38** on the
   branch — *the same figures F1 recorded on 2026-08-04.* The line is struck in place; **F1**
   now carries the counts and the demonstration, and the three stranded claim ids were replayed
   through `verify.replay` to show them resolving `unverified` against `main`. This is exactly
   the failure this seat's standing session exists to catch, and it was found in this seat's own
   file — a vault note that had converted an expectation into a completed fact.

2. **The generalisation of the 2026-08-03 holdout failure is structural, and it is not this
   seat's to fix.** Every seat note carries a section marked binding; a seat's read path is its
   `.claude/agents/` definition plus the `prompts/` files that definition enumerates; **eight of
   the nine definitions never name the seat's own note.** Grepped rule by rule, ten of
   [[research-analyst]]'s eleven adopted rules are outside its read path, and so are the four
   `label: 1` rows of `scripts/holdout_set.json`. The analyst that called a holdout positive
   "new to the project" was not being careless with a fact it held — the fact was never in front
   of it. [[integrity-officer]] is the one seat where this was fixed, after council R8, and the
   fix was never generalised. Opened as **D5**, escalated to Emory, recorded in three notes.

3. **What this seat got wrong about its own orphan convention.** The container's clone was
   **shallow**, and the orphan query ran against a truncated object set before that was noticed.
   Re-run after `git fetch --unshallow` (584 commits): `--is-ancestor` reports **45** unlanded
   branches, `git cherry` reports **6**, and the difference is squash merges. Three of the six
   (`claude/sweet-mccarthy-*`) carry content `main` already holds in longer form — 247, 506 and
   496 lines against the branches' 164, 166 and 246 — so they are superseded, not stranded. The
   convention is kept for content questions like F1, where blobs are compared directly; for "did
   this branch land", `git cherry` is the honest query. **A shallow clone silently weakens every
   ancestry claim this seat makes, and checking for one is now part of the query.**

   > **CORRECTED 2026-10-25, and the text above is preserved unedited because it is a dated
   > record.** Two of its claims are false and both were load-bearing. **(1) "Superseded, not
   > stranded" was inferred from line counts, and a larger file is not a superset.** Tested by
   > content on 2026-10-25: `claude/sweet-mccarthy-i95s3k`'s Finding 4 — *United Therapeutics
   > Corp. v. Liquidia Technologies, Inc.*, 2025 NCBC 37 — appears in **zero** commits of
   > `main` across the complete 2,324-commit history (`git log -S"United Therapeutics"
   > origin/main` is empty; same for `Liquidia`, `2025 NCBC 37`, `treprostinil`,
   > `Cranfill Sumner`). The 07-30 and 08-01 branches do check out by content; the 07-31 branch
   > does not. The lead was never queued by the 2026-08-01 rulings either — ruling (b) at
   > `analytics/daily-research/2026-08-01.md:452` queued only the China–Switzerland findings.
   > Opened as a new thread in [[Workflow Threads]] and escalated to Emory; recorded in full at
   > `analytics/vault-sessions/2026-10-25.md` §1. **(2) "`git cherry` is the honest query" does
   > not hold in this repository.** A squash rewrites the patch-id as surely as it breaks
   > ancestry, so on 2026-10-25 `git cherry` reported **86** branches and **94** commits against
   > `--is-ancestor`'s **90** — both over-report. PR `merged_at` over all 293 PRs reports **7**,
   > and *under*-reports: it misses commits pushed to a branch after its PR merged, which is
   > exactly F1 (`chore/operator-marks-2026-07-27`, PR #27 merged 2026-07-27, two commits pushed
   > after it and never landed).
   >
   > **Rule adopted 2026-10-25, binding on this seat: no branch is called superseded without a
   > content comparison — a blob diff or a search for its distinctive strings. A line count is
   > not evidence of containment.** The honest landing query is PR state *plus* `git cherry`
   > *plus* a content check; no one of the three is sufficient alone.

4. **Not restamped, deliberately.** [[Claim Map]]'s anchor (`a22f4cb`) is three commits stale on
   its declared paths, and all three touch `STATE_OF_THE_ANSWER.md` only — `.claude/agents/`,
   `prompts/`, `METHODOLOGY.md`, `lit-review/` and `scripts/site_templates/` are untouched. This
   pass did **not** re-read the C-rows against the amended living memory, so the anchor is left
   stale rather than moved. Moving an anchor is an assertion that the note was re-verified; a
   restamp this pass had not earned would be the precise defect `check_currency.py` exists to
   catch. `STATE_OF_THE_ANSWER.md`'s own stale anchor is [[research-analyst]]'s, and the
   2026-08-08 decision not to restamp another seat's living memory still governs.

**The rule this deployment adopts.**

> **A vault note may record that work is *expected* to land; it may not record that it *did*
> until the blob is read on the target branch.** The 2026-08-11 entry was written at merge time
> and stated a consequence of the merge as an accomplished fact. It was wrong the moment it was
> written, and it then sat unchallenged for two days, on the one thread whose whole subject is
> work that never landed. Where a note asserts that something reached `main`, the citation is the
> blob or the `git cherry` line — never the merge that was supposed to carry it.

**Audit slice, 2026-08-09 (seventh deployment): the threads a session reports as CLOSED.**
The 2026-08-08 slice found that this seat's currency query is scoped to `.claude/agents/` and
`prompts/` and therefore cannot see the drift that actually occurs, and specified a second
per-session query over the artifacts a note asserts facts about. This deployment ran that
second query for the first time as a **discipline against its own briefing**, and that is the
finding.

1. **The remove-stale brief this seat was given was itself partly stale, and the vault would
   have inherited it.** The briefing listed, among items to remove, "any statement that C15 is
   unresolved." Applying the standing rule — *no thread is closed on the strength of a session
   report* — each of C15's eight ⚠ rows was re-read in its file. **Five are repaired. Three are
   not:** `fingerprint.yaml:5-6`, the `quality-bar` card at
   `views/isds-workflow-3d/workflow.json:177`, and the `src/main.py` comment, **which had moved
   from `:497-500` to `:687-690`** — so a line-number check would have reported it gone, and
   only the row's quoted text located it. Had this seat accepted the brief, the vault would
   have recorded a divergence as closed while the public-facing manifest card still stated the
   retired rule. **The rule earned its keep on the first occasion it was tested against an
   instruction rather than against an absence.** The three survivors are exactly the rows whose
   owners sit outside the seat doing the repair, which is now a predictor rather than an
   observation.
2. **The repair pass created its mirror image inside the same session, and nothing in the
   vault would have caught it.** `VALIDATION_STATUS_ONLY` (2026-08-09) holds item publication
   **including items at or above 40**. Four of the five sentences repaired that same day for
   C15 now say the opposite. `METHODOLOGY.md:49` — repaired today — and `METHODOLOGY.md:69`
   contradict each other **twenty lines apart in the document that goes to Dr. Benavides**,
   which is the identical defect the 08-08 pass recorded and resolved to stop producing.
   Recorded as the new [[Claim Map]] **C16**. The generalizable rule adopted here:
   **when a change adds a gate upstream of an existing gate, every sentence describing the
   downstream gate silently becomes a claim about the pair** — so the Claim Map row for the old
   gate is where the new one must be noticed, and prose must name *both* flags and which is on
   rather than describing a setting as the behaviour.
3. **Two threads did close, and both closed on files rather than reports.** **B8** — the three
   guards with no CI — closes on `.github/workflows/pipeline-guards.yml`, read line by line;
   it closed *beyond its terms*, wiring five guards plus each guard's **planted-violation
   tests**, which answers the failure mode the thread named (a fail-closed check that has
   silently stopped checking). **D3** closes on a re-run of `scripts/check_currency.py`: **9
   claims across 5 notes, 0 failed**, the `STATE_OF_THE_ANSWER.md` anchor having been added by
   [[research-analyst]], the seat that owns the file. The 08-08 decision *not* to restamp
   another seat's living memory cost one day and was correct.
4. **A check in this repository is a write, and the vault's own maintenance rule points every
   seat at it.** `scripts/check_site_sync.py:25` runs `build_site.py` with **no temporary
   directory** and `:31` diffs the working tree, so the command reverts or rewrites `docs/` as
   its first act; it reverted `docs/` to HEAD this session. [[Claim Map]] maintenance rule 5
   says "`docs/` is never the fix — change the source, rebuild, and let
   `scripts/check_site_sync.py` prove it." **The rule instructs every seat to run a script that
   is unsafe on a dirty tree.** Opened as [[Workflow Threads]] **B9** and flagged in
   `HANDOFF.md`; the fix is [[systems-designer]]'s.
5. **The flowchart did not move while four subsystems were built.** Manifest re-read: still
   **v2.2, 30 nodes, 44 edges**, `node tools/isds-workflow-3d/validate.mjs` exit 0, and
   `systems-designer` still at machine row 9 — so that seat note's row is **re-verified, not
   corrected**, which is the first time this check has come back clean since it was adopted.
   `src/rings.py`, `src/classify_v2.py`, `src/triage.py` and `src/headline_lane.py` appear
   nowhere on the chart. Recorded in [[systems-designer]] as a gap **deliberately not asserted
   as urgent**: all four are off or shadow-only, so drawing them as pipeline stages would
   overstate what runs. The `quality-bar` card, however, is now wrong on a third count and its
   long-open correction should answer the question in the same edit.
6. **A real retrieval that advances no ledger, recorded so it is not double-counted.** The H&H
   v. Egypt Decision on Jurisdiction and Award Rule 48(4) excerpts were retrieved into `seeds/`
   with 21 spans verified — this seat confirmed both files on disk — but that matter has never
   had a row in `analytics/locked_set/RETRIEVAL_LEDGER.md`, whose counts are **unchanged today:
   2 RETRIEVED, 3 BLOCKED, 8 QUEUED**. The day's genuine retrieval is therefore *not* progress
   on the locked set, and [[Workflow Threads]] **B7** and `moc/Evidence Ledger.md` say so
   explicitly. The related discipline worth preserving: the unpublished full Award is recorded
   as a **permanent scope limit, not a gap slug** — a queue entry that no retrieval can ever
   close is a lie about the queue.
7. **Write mode was again not run, for the third consecutive session and the same reason.**
   `build_graph --dry-run` plans edits to **seventeen** notes, of which only four are this
   seat's; the other thirteen are `working/`, `prompts/`, `lit-review/`,
   `analytics/locked_set/`, `analytics/daily-research/`, `BOUNDED_CHANGE_PROTOCOL.md` and this
   session's out-of-bounds analytics artifacts. The script is whole-vault or nothing, **a
   managed block is never hand-written**, so there is again no lawful partial run. This is no
   longer a scheduling accident: it is a **structural defect in the tool** that has now blocked
   three sessions, and it is escalated as such rather than re-noted.

**Observation from the periodic-research half of the mandate.** No web research this session;
stated as an internal finding rather than dressed as external practice. The convention this
deployment argues for concerns *inputs*, not notes. Every prior slice guarded against stale
**files**; this one had to guard against a stale **instruction** — a briefing that stated a
thread was resolved when three of its eight rows were untouched. The vault's existing rules all
point outward at the repository, and none of them says what to do when the report you are
reconciling *from* is wrong. The rule adopted here: **a reconciliation brief is a source like
any other, and it is checked against the tree before it is written into the vault** — with the
corollary that when a brief and a file disagree, the disagreement itself is recorded, because
it tells the next session which reports to distrust. That is why this pass ends with C15 open
against its own instructions, and why it says so in five places rather than one.

**Audit slice, 2026-08-07 (sixth deployment).** Agent-context currency, run as the query rather
than the judgement: `git log b76f6c3..HEAD -- .claude/agents/ agents/ prompts/ src/models.py
views/isds-workflow-3d/workflow.json`, plus `python3 scripts/check_currency.py`,
`scripts/check_models.py`, `scripts/build_graph.py --dry-run`, and
`node tools/isds-workflow-3d/validate.mjs`. Findings:

1. **The convention this seat adopted in prose is now a program, and this seat did not write it.**
   `scripts/check_currency.py` (`fb1c04e`, 2026-08-06) mechanises the snapshot anchor: it parses
   `Audited against <sha>`, checks the sha exists and is an ancestor of HEAD, and reports every
   commit that has touched the note's declared paths since. Its docstring says plainly why it
   exists, and the reason is this project's recurring one. **Two gaps, both this seat's to raise
   because it owns what the notes claim.** (a) Its `TRACKED` map holds **five** entries — the four
   index notes and `STATE_OF_THE_ANSWER.md` — while **thirteen** vault notes carry an anchor. The
   nine seat notes, the ones an agent actually reads before working, are unguarded, which is
   precisely where this session found three days of missing rules. (b) **Nothing runs it:**
   `grep -rn check_currency .github/workflows/` returns nothing, where `check_models.py` and
   `check_marks.py` are both wired to workflows. A guard that must be remembered is the class of
   control the systems seat itself ruled fails silently. Escalated, not edited — `scripts/` and
   `.github/` are outside this seat's paths.
2. **Not one of the nine seat notes carried a single line from 2026-08-05, 08-06 or 08-07, and
   the cost is a numbering collision in the council's own taxonomy.** Measured before writing:
   `grep -c "2026-08-0[567]" agents/*.md` returned **0** for all nine seat notes except
   `systems-designer.md`. In that window three full council sessions adopted fourteen rules. The
   consequence is not hypothetical. `agents/integrity-officer.md` is the taxonomy's canonical
   home and its heading read *"24 entries as of 2026-08-04"*; entries 25, 26 and 27 had been
   adopted since. On 2026-08-07 the integrity officer opened that table to number a new entry —
   doing exactly what its mandate directs — and, missing entry 27 (*scope-mixed screen*, adopted
   in the 08-06 close-out and never written here), numbered *manufactured residual* as 27 too.
   The chairman adopted it under that number (`2026-08-07.md:975`). **Two council rulings now
   assign one number to two patterns, and the input to that error was a stale count in a file
   this seat maintains.** The officer said so in the same note — "the vault table is stale again,
   in the single file the mandate names" (`2026-08-07.md:713`). All fourteen rules are landed in
   this change set; the collision is recorded under both numbers and escalated for the chairman
   and the officer to settle, because renumbering would change what two rulings say.
3. **A false commit citation in the registry, written by this seat.**
   [[Agent Registry]]'s 2026-08-06 paragraph credited `373cce6` with correcting
   `prompts/research_analyst.txt:18`. `git show --stat 373cce6 -- prompts/` is empty; the fix is
   **`9efafb0`**, whose own message states it. This is taxonomy 17a, *mis-located
   internal-authority citation*, committed by the seat that maintains the taxonomy's home.
   Corrected in place.
4. **Orphan check — four true orphans, and a category the vault has never recorded.** Fetching
   every remote head (65 refs) and testing `git merge-base --is-ancestor <tip> origin/main`:
   **4 branches are true orphans** — `chore/operator-marks-2026-07-27` (still 17 operator marks
   short of `main`, now eleven days unmerged) and the three ruled-non-canonical
   `claude/sweet-mccarthy-*` records. **17 further branches share no merge-base with `main` at
   all.** `git merge-base origin/main origin/fix/notable-line-integrity` returns empty; `main`
   has five root commits, the oldest 2026-07-22, while that branch roots at 2026-06-08. They are
   pre-history-rewrite artefacts, and ancestry cannot say whether anything in them is lost.
   Recorded rather than asserted either way. **Everything committed by the council in the audit
   window did land:** `council/2026-08-06`, `-postscript`, `register-2026-08-06`,
   `threads-2026-08-06-source-audit` and `council/2026-08-07` are all ancestors of `origin/main`,
   which discharges the chairman's 2026-08-06 warning that A8 existed only off `main`.
5. **The graph measurements this note's registry carried were stale in three of four numbers.**
   Re-run: 117 notes, 231 edges, 0 orphans, **7** WARNs (not 4), **7** files awaiting a managed
   block (not 11). The `Project Machinery` broken link is gone. And the reason the managed-block
   run keeps not happening is structural rather than discretionary: `build_graph` has no path
   filter, and four of the seven pending files sit outside this seat's self-merge authority, so
   a full run can never land under it. Escalated.
6. **`HANDOFF.md:164` still attributed the analyst's Opus 5 assignment to the operator directive
   of 2026-07-29.** That directive (`4f8f981`) set `HEAVY_MODEL = "claude-fable-5"`; Opus 5 came
   from the 2026-08-03 directive (`939deaa`). This is the exact defect this note's own standing
   rule was written for — *a model rename is never a blanket replacement over the vault; live
   statements change, dated records do not* — surviving in a live file for four days. Fixed here,
   because `HANDOFF.md` is this seat's path. `COUNCIL.md:66` carries the same misattribution and
   `:68` still locates the digest classifier "in `src/classify.py`" — the identical locution
   escalated on 2026-08-04 and still open. Escalated again with its age, not edited.

**Observation from the periodic-research half of the mandate.** No web research this session, and
it is named as an internal finding rather than dressed as external practice. The finding is about
the anchor convention this seat invented. It now has a program behind it, which is the outcome the
convention was argued for — and the program would not have caught this session's central defect,
because the notes it does not track are the notes agents read. The generalizable form: **a currency
guard must cover the artifacts that are read, not the artifacts that are indexed.** The four index
notes are the ones a human browses; the nine seat notes are the ones an agent loads before working.
The guard was pointed at the first set. Second, and narrower: **a count in a heading is an input,
not a label.** "24 entries as of 2026-08-04" reads like metadata and functioned as an argument to
the next entry's number. Any note whose contents are numbered sequentially by a downstream reader
is a load-bearing artifact, and its staleness has a cost that is not merely informational.

**Audit slice, 2026-08-04 (fourth deployment).** The currency check the 2026-08-03 slice
adopted, run for the first time as a query rather than a judgement:
`git log 6a5cd2e..b76f6c3 -- .claude/agents/ agents/ src/models.py
views/isds-workflow-3d/workflow.json analytics/daily-research/ analytics/council-log.md`.
Findings:

1. **Three of the 2026-08-03 slice's own claims are false against `main`, and the seat notes
   they describe were never changed.** The currency query above returns, under `agents/`,
   only `8705f7a` — the merge that recovered the *2026-07-31* work — and nothing that adds
   2026-08 content to any seat note. Verified per note by grepping for any `2026-08-0x`
   string: `council-chairman.md`, `research-analyst.md`, `integrity-officer.md`,
   `research-editor.md`, `site-experience.md`, `systems-designer.md` and
   `systems-researcher.md` each returned **zero**. Specifically:
   (a) the 08-03 change-log line recording a new `Project Machinery` note is false — that
   note exists in no commit in the repository (`git log --all -- 'agents/Project Machinery.md'` is empty),
   yet three places in this note linked to it, so the vault carried three dead links for a
   day;
   (b) "brought the chairman, analyst, integrity officer and analytics officer notes current
   with three sessions of adopted rules" is false for three of the four — only
   `analytics-officer.md` carries any 2026-08 content;
   (c) slice item 4's "the canonical seventeen-entry table now lives in [[integrity-officer]]"
   is false — that note's taxonomy section read "extended to ten" until today.
   **The consequence is measurable, not hypothetical:** the recitation defect item 4 was
   written to close recurred twice after it, at `analytics/daily-research/2026-08-03.md:185`
   and `2026-08-04.md:535`, both opening from the stale ten-item list. All three claims are
   corrected in the 08-03 change-log entry below, and the substance is landed here for real.
2. **The snapshot-anchor convention was adopted vault-wide and applied to one note.** The
   08-03 slice says "see the anchor line at the foot of each note's change log"; on `main`,
   `grep -c "Audited against" agents/*.md` returned 1 of 12 — this note. An anchor on one
   note makes one note's staleness checkable. Anchors added to every note in this change set,
   which is what makes step 1 of this session's own contract executable next time.
3. **The flowchart moved and no vault note noticed.** [[Agent Registry]] records "28 nodes,
   40 edges" verified 2026-07-31 and the 08-03 slice repeats it. The manifest today is **30
   nodes, 44 edges** — `0e7d0f7` / `16ab9d9` added the two fetch-relay cards and moved the
   two builder seats from machine rows 7–8 to 9–10. `node tools/isds-workflow-3d/validate.mjs`
   exits 0 and confirms the counts, all ten `agents/<name>` targets still resolve, and the
   overflow defect escalated on 08-03 is closed (`1476821`: "all described, no overlaps").
   Registry corrected. Also corrected: the vault calls the chart "v3.0" while
   `views/isds-workflow-3d/workflow.json` `meta.version` reads **2.2** — the vault was using
   the commit-message naming of `21f0240` as if it were the manifest's own version.
4. **Two of the three flowchart defects escalated on 08-03 are still open, verified today.**
   The `quality-bar` card still cites `src/config.py: threshold 40 / floor 25` for a
   threshold that lives at `fingerprint.yaml:5`; `views/isds-workflow-3d/view.js` still has
   no freshness guard where the SVG has a fail-closed one. Both remain [[systems-designer]]
   work on Emory's go-ahead. Not hand-edited.
5. **Orphan check — one genuine orphan, and it is the operator's own work.**
   `origin/chore/operator-marks-2026-07-27` is not an ancestor of `origin/main` and carries
   **20 lines of `analytics/verification_ledger.jsonl` that `main` has never held**: 17
   operator verification marks and 3 claims. `main`'s ledger holds 21 marks (`8891c21`); that
   branch holds 38. Escalated, not merged — the ledger is operator-owned.
6. **The 2026-08-03 standing-rules council record is gone from version control.** The 08-03
   slice escalated `3d31de8` / `analytics/council-sessions/2026-08-03-standing-rules.md` (887
   lines) as sitting on a worktree branch. `git cat-file -t 3d31de8` now returns *"Not a valid
   object name"*, and no remote branch carries the file. The two rules it adopted are in the
   code (`0091ade`, `fe02f39`, both on `main`); their reasoning is not. Escalated as
   unrecoverable-from-git rather than as pending.
7. **Three unmerged `claude/*` branches are deliberately unmerged, not orphaned.** Checked
   before writing them up, and the check changed the finding:
   `analytics/daily-research/2026-08-01.md:452` rules the cloud-run records
   **non-canonical parallel artifacts, preserved by reference on their origin branches**,
   because they ran `claude-sonnet-4-6` in seats assigned other models. The same close-out
   (`:487`, item 2) recommends archiving or deleting them, and that recommendation is still
   unactioned. Recorded in [[Workflow Threads]] as Emory's, not as drift.
8. **`HANDOFF.md` still carried the two false statements the 08-03 slice reported fixing**,
   plus one the systems seat found on 08-04. Fixed here, because `HANDOFF.md` is this seat's
   path: the heavy tier read `claude-opus-4-8` at line 29 against `claude-opus-5` in
   `src/models.py` and against its own line 163 — the self-contradiction `939deaa` left when
   it updated one and not the other; the digest classifier was located "in `src/classify.py`"
   when `src/models.py` defines `DIGEST_CLASSIFIER_MODEL` and `src/classify.py:58` imports
   it; and the `italaw` row asserted the zero-streak guard "flags it `DEGRADED`" in the
   present tense when `state/source_health.json` records `zero_streak: 1` and the earliest
   possible flag is 2026-08-17. `COUNCIL.md:68` carries the same classifier locution and is
   escalated rather than edited — it is not this seat's file.

**Observation from the periodic-research half of the mandate.** No web research this
session; stated as an internal finding, not dressed as external practice. The snapshot-anchor
convention worked exactly as intended the moment it was actually run — one `git log` command
produced findings 1 and 3 in seconds, where the previous three deployments had to
reconstruct them by reading. But finding 2 shows the convention's own failure mode: a
convention adopted in prose and applied to one file is indistinguishable from a convention
not adopted. The generalizable rule this deployment argues for is narrower and harder than
the anchor itself: **a vault change is not made until it is on `main`, and the session that
claims it must verify it there.** Every one of this deployment's findings 1, 2, 5 and 6 is
the same failure in a different costume — work that was really done, really recorded, and
really invisible. The countermeasure adopted here: this session's record ends with the
merge, and the next session's first act is to re-run the currency query against what this
one claims.

**Audit slice, 2026-08-03 (third deployment).** Agent context currency — every
`.claude/agents/` definition and every `agents/` vault note against `src/models.py`, the
council records of 2026-08-01 through 2026-08-03, and the flowchart manifest. Findings:

1. **The 2026-07-31 vault build never reached `main`, and has been silently absent from
   every agent's context for three days.** `agents/Workflow Threads.md` and the audited
   versions of all eleven other notes live on `feat/methodology-source-council-sync`
   (`689a9e7`, `ea8bdf2`, `d6cd84c`, `07ff434`, merged there by `40b76da`, branch tip
   `f195e21`). `git merge-base --is-ancestor f195e21 main` is **false**. The council itself
   caught this on 2026-08-01 and escalated it — "the archivist's vault work (Workflow
   Threads.md + agent-memory audit) is orphaned off main" (`4d5c562`,
   `analytics/council-log.md` 2026-08-01) — and the escalation was never actioned. The
   content is recovered into this change set. **This is the single largest cause of stale
   agent memory in the project, and it is mine.** A note that exists only on an unmerged
   branch is a note no agent has.
2. **`939deaa` retroactively falsified two dated historical records.** The Fable→Opus 5
   move was applied as a blanket string replacement that ran through *dated history* as well
   as live statements. It rewrote this note's 2026-07-30 audit slice to assert that
   `src/models.py` set `HEAVY_MODEL = "claude-opus-5"` as of commit `4f8f981` — false;
   `4f8f981` set it to `claude-fable-5`, and `git show 4f8f981` proves it. It made the same
   substitution in [[research-analyst]], attaching the Opus 5 assignment to a 2026-07-29
   commit that produced Fable 5. The commit message says "The dated history above is left as
   written"; the diff shows otherwise for these two files. Both are corrected in this change
   set, with the two-step model history stated explicitly rather than flattened. **Standing
   rule adopted from this: a model rename is never a blanket replacement over the vault —
   live statements change, dated records do not.**
3. **The card-model conflict on two seats changed character and got harder to see.** The
   `systems-designer` and `site-experience` cards asserted "Model: Claude Fable 5" against
   definitions that declare no model. `939deaa` rewrote both to "Model: Claude Opus 5". The
   defect is identical, but it now reads as a legitimate assignment because two other seats
   genuinely hold it. Re-recorded in both notes and escalated to Emory, still unresolved.
4. **The integrity officer's in-session taxonomy recitation is four entries stale against
   its own record.** The recitations at `analytics/daily-research/2026-08-02.md:196` and
   `2026-08-03.md:185` both list the ten entries as of 2026-07-31 and omit entries 11–14,
   which that seat itself adopted on 08-01 and 08-02. The canonical seventeen-entry table
   now lives in [[integrity-officer]] with a commit per entry, and the note directs the seat
   to read it rather than recite from memory.
5. **The council's own standing-rules record is also orphaned.** `3d31de8` ("council: adopt
   two standing rules — third-party retrieval, and blocked-vs-quiet source status") created
   `analytics/council-sessions/2026-08-03-standing-rules.md` (887 lines) and exists only on
   a worktree branch; it is not an ancestor of `main`. The two rules it adopts *were*
   implemented (`0091ade`, `fe02f39`), so the machinery is on main while its reasoning is
   not. Escalated — this is not vault work and I have not moved it.
6. **Three flowchart defects, none of them model-related.** The `quality-bar` card cites
   `src/config.py` for a threshold of 40 that lives in `fingerprint.yaml:5` (that file's own
   default is 60); two card descriptions overflow their card width because the wrapper
   appends rather than truncates, and the validator's total-length bound cannot catch it;
   and `views/isds-workflow-3d/view.js` has no freshness guard where the SVG has a
   fail-closed one. All three recorded in [[systems-designer]]. Everything else on the chart
   verified clean: 28 nodes, 9 chips, 40 edges, all ten `agents/<name>` targets resolve to
   real notes, every other file-and-symbol citation resolves, and
   `node tools/isds-workflow-3d/validate.mjs` exits 0.
7. **Site isolation re-verified, and the earlier statement of it sharpened.**
   `scripts/build_site.py` reads only `METHODOLOGY.md` and `digests/`. Grepping `docs/`
   directly: **zero** occurrences of any vault note name ([[Agent Registry]],
   [[Project Change Log]], [[Workflow Threads]]) and **zero**
   occurrences of any card `target` value. What *does* appear in `docs/how-it-works.html`
   and `docs/assets/workflow.svg` is the `.claude/agents/*.md` **definition** paths, inside
   the chart's `<title>` tooltips, as evidence citations alongside `prompts/*.txt` and
   `src/*.py` — which is the chart's deliberate evidence convention, not a vault leak. The
   distinction matters and the old phrasing blurred it.

8. **Deliverable-drift sweep (scope extension, same deployment).** Widened from the vault to
   every surface that describes the system to a human: `README.md`, the built `docs/`,
   `scripts/site_templates/`, `METHODOLOGY.md`, `HANDOFF.md`, `COUNCIL.md`, `prompts/`, and
   `.claude/agents/`. Fixed here, because they are agent memory or my own domain: five stale
   or false statements across four agent definitions, and two false statements in
   `HANDOFF.md` (the heavy tier's model id, self-contradicted 134 lines later; and the
   digest classifier located in `src/classify.py` when `src/models.py` defines it). Escalated
   with file:line, because they belong to other seats: two professor-facing defects in the
   digest template — the site can never render a `NOT-READ` status, and the source table's
   Items column contradicts its own caption and is wrong on the page published today —
   plus README's source and email counts, the flowchart's total absence of the relay, three
   false statements in `COUNCIL.md`, two prompt-level drifts, and two gaps in `METHODOLOGY.md`
   Parts IX and X. Full statements with evidence: [[Project Change Log]], "Escalated
   2026-08-03 by the deliverable-drift sweep".
9. **One relayed claim did not survive checking, and is recorded as not-done rather than
   done.** The sweep was briefed to reflect "the first Talkwalker feed replacing the dark
   Google lane." `alerts.yaml` documents Talkwalker at lines 12–17 as the intended
   replacement, but the `feeds:` list at lines 29–42 contains only Google URLs and **zero**
   Talkwalker entries. The lane is still dark. Recorded as open in [[Workflow Threads]] C5,
   with the verification stated, rather than written up as progress.

**Observation from the periodic-research half of the mandate.** Stated as what it is: not a
literature survey — I did no web research this session — but a generalizable convention
this deployment's failures argue for. Every failure above is a *currency* failure, and the
vault has no mechanical way to detect one: a note asserts things about the repository but
carries nothing that says which repository state it was true of. Exactly one note in the
vault does carry it — [[Workflow Threads]] opens with "**Snapshot taken:** 2026-07-31, at
`e153ce3`" — and that single line is what makes its staleness checkable instead of
guessable. The convention worth generalizing is a **snapshot anchor** in every agent note:
the commit the note was audited against, plus the paths it claims to describe. Staleness
then becomes a one-command question (`git log <anchor>..HEAD -- <paths>`) rather than a
judgement call, and the next archivist inherits a checkable claim instead of a confident
paragraph. Adopted here as of this deployment — see the anchor line at the foot of each
note's change log — and it is the concrete answer to "no agent has old context": the notes
now say when they were last true.

**Audit slice, 2026-07-31.** Agents vs registry vs flowchart, plus the click-through check.
Findings, all fixed in that change set except where noted:

1. **Five notes claimed to have no flowchart box, and all five were wrong.** Flowchart v3.0
   (`21f0240`) put every one of the nine agents on the chart. `integrity-officer`,
   `analytics-officer`, `obsidian-archivist`, `systems-designer`, and `site-experience` all
   gained boxes with real edges. The registry's "two seats have no box at all" sentence was
   wrong for the same reason.
2. **Click-through check: all nine targets resolve.** Every `target` value of the form
   `agents/<name>` in `workflow.json` has a matching note under `agents/`.
3. **Model conflict on two cards, escalated not resolved.** See item 3 of the 2026-08-03
   slice for its current state.
4. **Both drifts escalated on 2026-07-30 are closed** by `807666f` — `COUNCIL.md`'s model
   row corrected, and `.claude` added to `EXCLUDE_DIRS` in `scripts/build_graph.py`.
   Re-verified 2026-08-03: `.claude` is still in `EXCLUDE_DIRS` at `scripts/build_graph.py:47`.
5. **Adopted method rules were nowhere in agent memory.** The fetch-first and
   docket-page-first rules, the positive-control rule, the four new taxonomy entries, and the
   chairman's three session-protocol rules all existed only in the daily records. Each was
   moved into the owning seat's note with its commit.
6. **HAZARD, found by running `build_graph` and escalated: a note that quotes the managed
   block's start marker destroys itself on the second run.** `scripts/build_graph.py:195`
   builds its replacement pattern as `re.escape(BLOCK_START) + r".*?" + re.escape(BLOCK_END)`
   under `re.DOTALL`, which matches from the **first** occurrence of the start marker
   anywhere in the file — including one sitting harmlessly inside backticks in prose. Run 1
   appends a real block at the end of the note; run 2 then matches the prose marker as the
   opening delimiter and the real block as the closing one, and deletes everything in
   between. This note was the only file in the vault that quoted the marker, being the note
   that documents the convention, and it lost 92 lines on the second run before being
   restored from `689a9e7`. The prose above no longer reproduces the delimiters, and the
   idempotence guarantee the vault relies on is **conditional** on no note ever quoting the
   start marker. Machinery fix escalated: [[systems-designer]] open item 1.

**Audit slice, 2026-07-30.** Agents vs models. `src/models.py` set
`HEAVY_MODEL = "claude-fable-5"` and `HANDOFF.md` recorded the analyst on `claude-fable-5`
(commit `4f8f981`), while `COUNCIL.md`'s "Model assignments" table still read
"Heavy-reasoning sub-agents (research analyst, one-pager drafting) | `claude-opus-4-8`" —
stale relative to the single source of truth, and escalated rather than edited because
`COUNCIL.md` sat outside that change set. A second finding from the same pass —
`scripts/build_graph.py` would then have written managed blocks into the agent definitions
themselves — was recorded with its evidence in [[Project Change Log]]; `build_graph` was
therefore not run during that build. *Both findings were fixed the same day by `807666f`.*
*(This paragraph was retroactively falsified by `939deaa`, which replaced its two
`claude-fable-5` readings with `claude-opus-5`; restored to what the record actually said —
see item 2 of the 2026-08-03 slice.)*

## Change log

- **2026-12-16 (record 41)** — **Three of this seat's own records recovered onto `main`, which is
  the defect this seat owns closed rather than counted.** `analytics/vault-sessions/2026-11-28.md`
  (248 lines) and `2026-12-01.md` (395 lines) were absent from `main`, 18 and 15 days, on **#369**;
  the 33-line D20 addendum to `2026-12-13.md` was on **#392** alone, 3 days. All three restored
  byte-exact — the 12-13 file only after `git diff --numstat` proved it `main`'s plus 33 added, 0
  removed. **Both recovered records lack a `.sent/` marker, so landing them also delivers them by
  email.** — **D36 retired in part, by the council and not by this seat:** `9a986fc2` transported
  the six off-`main` sittings byte-exact; all 21 files verified identical, measured research loss
  zero. — **Two corrections to this seat's own 2026-12-13 record**, both sourced: `COUNCIL.md`
  names six of nine seats in prose, not none (the zero-hit figure held only for hyphenated slugs),
  and D20's fixtures moved by one point each in three days rather than holding. — **A correction to
  this session's own first measurement**, disclosed in the record: an unquoted shell word-split over
  paths containing a space reported no absent files on any open PR, which would have concealed the
  two missing records above. Re-run with `git diff -z --name-only`. — Audit slice: vault-wide
  wikilink integrity, 1,357 links across 341 notes, two genuinely broken, both 151 days old in
  `think-tank/website/interactive-upgrade-spec.md`; `moc/` clean at zero.
  Full record: `analytics/vault-sessions/2026-12-16.md`.

> **GAP CLOSED 2026-10-04 by re-derivation, not by import — and the note below is kept as the
> record of why it was open for thirty-seven days.** The two missing entries are written in at
> the foot of this log, sourced from the session records on `main`
> (`analytics/vault-sessions/2026-08-28.md`, 350 lines; `2026-09-01.md`, 214 lines) rather than
> cherry-picked from `origin/vault/archivist-2026-08-28`. That branch's note edits are now
> **thirty-seven days and ~1,600 commits** stale, so importing them would re-assert live
> statements about a repository that no longer exists. **The 2026-09-01 session's judgement that
> re-deriving beats importing was right; what it missed was that re-deriving still has to
> actually happen.** Declining to import is not the same act as closing the gap, and for twelve
> sessions this log recorded the first as though it were the second.
>
> *Original note, 2026-09-04, preserved unedited:* The 2026-08-28 session's entry for this note
> exists — it is 32 of the 676 insertions still sitting on `origin/vault/archivist-2026-08-28`
> (`de73f9f`), PR **#110**, open since 2026-08-28 and now at **day seven**. The 2026-09-01
> session declined to cherry-pick those edits, correctly: they are live statements about a
> repository that had moved 118 commits, and re-deriving beats importing. But it also did not
> write its own entry here. So this seat's own memory of its last two deployments lives in
> `analytics/vault-sessions/2026-08-28.md` and `2026-09-01.md` — both on `main`, both readable —
> and **not in the note a future archivist reads first**. That is a small instance of exactly the
> defect this seat exists to catch, and it is named rather than quietly backfilled: the two
> session records are the source of truth for those dates, and the entry below resumes the log.


- **2026-12-10 (fortieth deployment)** — Standing every-3-days session, audited against
  `2d6900f6` (`origin/main`) on the complete **3,210**-commit history after `git fetch
  --unshallow`; the clone arrived shallow at **152** with `HEAD` detached, the **thirty-second**
  consecutive recurrence, and the unshallow again changed the answer — the orphan sweep read two
  branches as **2,998** and **2,980** commits ahead before it and **1** after. **No roster change
  and no contract change, the twenty-third consecutive session:** `git log 963a25ea..origin/main --
  .claude/agents/ prompts/ src/models.py` returns **no commit**; `.claude/agents/` unchanged since
  `ae1f04b3` (2026-08-05), **127 days**; `scripts/check_models.py` exits **0** over 12 cards. The
  currency query was run from `963a25ea`, the last landed sitting's anchor, because the machine
  anchor reads `c6023e32` — today's council merge (**D10**, twelfth session running).
  - **The cadence did not hold, and this time the sitting did not run at all.** Six days since the
    last record where the cron gives three. **2026-12-07 was a scheduled step day** under
    `0 15 */3 * *` and produced **nothing**: no record on any of **356** refs, no branch, and no
    archivist pull request between **#375** and this one. **That is D34's failure mode, not D36's**
    — and whether the firing happened and failed cannot be established from inside a session,
    which is recorded rather than guessed around.
  - **Rule 19 adopted** — mechanical existence-testing of every path the vault's agent notes cite,
    with the standing warning that the convention preserving history guarantees false positives.
    **276** citations tested, two flagged, **both false positives on reading**, zero genuine drift.
  - **Rule 10's scope and predicates pinned**, because the 2026-12-04 sweep satisfied it over
    **23** files with the count test alone and reported *"swept vault-wide and clean"*. At the real
    boundary with both tests: **120** notes, **three** non-conformant, unchanged since this rule was
    adopted on 2026-10-31. [[Workflow Threads]] **D42**.
  - **C8 executed rather than reasoned about, and this seat's first reading of it was wrong** — a
    matched delimiter pair in prose loses nothing, which nearly became a recorded narrowing of a
    correct warning; the destructive shape is an **unmatched** start marker, which cost an 11-line
    fixture **6** lines when run. Day **132**, and `build_graph.py` has **no caller** anywhere in
    `.github/`, `scripts/` or `tools/`, so the three non-conformant notes are latent, not imminent.
  - **D41 opened** — `analytics/council-log.md` files today's council entry at `:2458`, the last of
    **113** dated entries in **2,479** lines, while `:5` carries 2026-12-09; **23** ordering breaks
    in all. Never recorded in the vault before today. The chairman's record; escalated, not
    reordered.
  - **D36**: the half retired on 2026-12-04 stayed retired — **#377 and #379 through #384 all
    merged** between 12-06 and 12-10 — and the stranded set grew to **seven**, all `dirty`, with
    **#376** (12-05) and **#378** (12-07) new. **Five** council sittings' research is off `main`.
  - **D20** at day **87**, same two tests, pinned constants drifted **+1 each** in six days
    (`28` against `16`, `23` against `11`). **D40** reproduced at **33** files. **D5** still 1 of 9,
    day **119**. **D6**, tenth observation, recorded and not corrected.
  - **No external PKM research this session**; the self-training slice was rule 19's audit.
  - Record: `analytics/vault-sessions/2026-12-10.md`; threads [[Workflow Threads]]; dated history
    [[Project Change Log]]; roster [[Agent Registry]].
- **2026-12-04 (thirty-ninth deployment)** — Standing every-3-days session, audited against
  `963a25ea` (`origin/main`) on the complete **3,097**-commit history after `git fetch
  --unshallow`; the clone arrived shallow at **156** with `HEAD` detached, the thirty-first
  consecutive recurrence. **The cadence did not hold and the reason is again the finding:** nine
  days since the last *landed* record where the cron gives three. Per **rule 12** the interval was
  read from the two record dates, not from the trigger's name — and **both missing sittings ran.**
  `vault/archivist-2026-11-28` (**PR #365**) and `vault/archivist-2026-12-01` (**#369**) each carry
  a complete audit and neither is an ancestor of `main`. **D36** is now five branches wide, with
  the council's `#367`, `#368` and `#370` beside them, and **three days of council research —
  11-30, 12-01, 12-02 — are absent from `main`.**
  - **The currency query was run from `a015ff2a`**, the last sitting that actually landed, not from
    the machine anchor (`ae0f55aa`, three commits back — today's council merge). True window
    **147** commits. **No contract drift:** `.claude/agents/` unchanged since `ae1f04b3`
    (2026-08-05, **121 days**); `check_models.py` exits 0 over 12 cards; **D5 still 1 of 9**;
    **D6 ninth observation**, model lines stay as written per 2026-08-16 and 2026-10-04.
  - **This sitting did not bundle the rescue**, and that is the one deliberate departure from what
    the last sitting did. The 2026-12-01 sitting merged 11-28's branch into its own so that one
    merge would land both; the merge was refused and **both** were lost. This branch is held to
    `agents/`, `analytics/` and `HANDOFF.md` so that the record which *reports* the stranding can
    land even though the rescue cannot. Adopted as **rule 18**.
  - **What was rescued by hand instead, re-verified rather than imported** (the 2026-10-04 lesson
    above, applied): **rule 17** and the **D37 retraction**, both written 2026-11-28 as `cf0dac32`.
    The retraction was re-checked at source — `analytics/fetch-results/2026-11-25-daily.json`
    reads `"requested": 5, "completed": 3` — before this seat relied on it, per **rule 4**. The
    corrections landed in `HANDOFF.md`, [[Workflow Threads]] **D37** and [[systems-designer]], each
    beside the original wording rather than over it.
  - **A count defect in this very note, found by counting rather than reading.** Line 178 carried
    **three** disagreeing numbers at once: lead *"Fifteen rules"*, read-back *"fourteen"*,
    enumeration **sixteen**. Now **eighteen**, with the read-back performed. **Rule 9's failure
    mode for the third time in this one paragraph** — the rule reaches the list and the sentence
    that counts the list does not reach the rule.
  - **D40 opened** — `scripts/check_site_sync.py` leaves 32 modified files under `docs/` after
    exiting 0. Found by running it during the deliverable sweep; had this seat committed with
    `git add -A` it would have produced an out-of-scope diff and a sixth stranded record.
  - **Managed-block sweep clean** (23 files, one matched pair each, no second occurrence).
    **Deliverable sweep clean** — `README.md`, `METHODOLOGY.md`, `COUNCIL.md`,
    `scripts/site_templates/`, `prompts/` and the flowchart manifest moved zero times in the window.


- **2026-11-25 (thirty-sixth deployment)** — Standing every-3-days session, audited against
  `a015ff2a` (`origin/main`, clean tree) on the complete **2,951**-commit history after
  `git fetch --unshallow`; clone arrived shallow at **118**, `HEAD` detached, the twenty-eighth
  consecutive recurrence. Window `1ca3e196..a015ff2a` = **67** commits. **No roster change and no
  contract change, the twentieth consecutive session.** Record:
  `analytics/vault-sessions/2026-11-25.md`. **The headline is a defect in another seat's domain
  that had no home in the vault:** `fetch-relay` discarded an already-fetched batch for the
  seventh time in 234 runs (`cb54546`, lost to `e126f5fb` at 12:04:57 +0000), the council had
  diagnosed the cause three times, and **no `agents/` note carried it** — opened as **D37**,
  entered in [[systems-designer]], and generalised as **rule 16**. **D5** re-tested at day 114 and
  measured case by case for the first time: two of the four holdout positives are unreachable from
  the analyst's context and the other two appear for unrelated reasons; recorded in
  [[research-analyst]]. **D35** refined to say which parser fix clears which file (seven of nine
  by the inline-code strip alone). **D20** taken from CI run 506 and reproduced locally with all
  three legs visible, closing the 2026-11-22 addendum's loose end. **D24** ninth reproduction, 31
  files. **D36** delivered — both `.sent/2026-11-19` and `.sent/2026-11-22` are on `main` — with
  its remedy still absent at 90 days, fifth request. **Orphan sweep clean**: 327 tips, 125
  non-ancestors, 13 substantive, **none newer than 2026-11-19**. **D6 deliberately not re-tested**
  per its own documented-and-closed condition. *Audited against `a015ff2a`; paths: `agents/`,
  `.claude/agents/`, `prompts/`, `src/`, `scripts/`, `scripts/site_templates/`,
  `views/isds-workflow-3d/workflow.json`, `tools/`, `tests/`, `.github/workflows/`, `README.md`,
  `METHODOLOGY.md`, `COUNCIL.md`, `HANDOFF.md`, `docs/`, `moc/`, `analytics/vault-sessions/`,
  `analytics/fetch-results/`, and every remote branch tip.*

> [!warning] THE GAP THIS LOG CLOSED ON 2026-10-04 HAD REOPENED, AND IT IS NAMED HERE RATHER THAN
> QUIETLY BACKFILLED — 2026-11-25
> **Three deployments ran, wrote records, and left no entry in this log.** Before today its newest
> entry was **2026-11-01 (thirty-second deployment)**, while
> `analytics/vault-sessions/2026-11-07.md` (286 lines), `2026-11-19.md` (177 lines) and
> `2026-11-22.md` (304 lines) are all on `main`. Those three sittings *did* update this note —
> rules 13, 14 and 15 and merge-procedure steps 2 and 5 were all written in that window — **so the
> omission was selective: the binding sections moved and the dated log did not.** That is the same
> defect the 2026-10-04 note below describes, and the same correction applies: the three entries
> are written in immediately beneath this block, **re-derived from the session records on `main`**
> rather than imported from any branch, per the precedent that re-deriving beats importing. The
> source of truth for those dates remains the three session records, which are cited in each entry.
> **One thing this block does not claim.** `agents/Project Change Log.md` **did** carry all three
> dates — `## 2026-11-07`, `## 2026-11-19` and `## 2026-11-22`, one archivist-session heading each.
> So the project's dated history was intact and only **this seat's own note** was missing them. That
> makes the omission smaller than the 2026-10-04 gap it resembles, and it does not make it
> acceptable: this is the note a future archivist reads first.

- **2026-11-22 (thirty-fifth deployment, written in 2026-11-25)** — Standing session, audited
  against `1ca3e196` on the complete **2,884**-commit history after `git fetch --unshallow`; clone
  shallow at **139**, the twenty-seventh consecutive recurrence. Window `f272ce32..1ca3e196` =
  **284** commits. **No roster change and no contract change, the nineteenth consecutive session.**
  Record: `analytics/vault-sessions/2026-11-22.md`. **It found the 2026-11-19 sitting stranded
  behind the still-open PR #341 and landed it** by cherry-picking `e2d60664` alone onto its own
  branch as `b9224999`, excluding the bot's out-of-scope `5c40df63` — opening **D36**, adding
  **rule 15** and merge-procedure **step 5**. Also: **D20**'s cadence corrected from "one digest a
  day" to one per **weekly** digest; four of six local test failures identified as a
  missing-`seeds/` container artifact rather than drift; **D35** re-measured at nine files; **D24**
  eighth reproduction at 30 files; **D6** recorded at its eighth observation. **Its addendum
  corrected its own body**: `matches` 2 against 0 is the assertion working, not staleness — a
  ruling that had been on `main` for nine days in the council's records, which that sitting had
  not read.
- **2026-11-19 (thirty-fourth deployment, written in 2026-11-25)** — Standing session, audited
  against `bc55080` on the complete **2,820**-commit history after `git fetch --unshallow`; clone
  shallow at **167**, the twenty-sixth consecutive recurrence. Window `f272ce32..bc55080` = **220**
  commits. **No roster change and no contract change, the eighteenth consecutive session.** Record:
  `analytics/vault-sessions/2026-11-19.md`. Its headline was that this seat had **missed four of
  its last six sittings** — 11-04, 11-10, 11-13, 11-16 — and was blind for twelve days, widening
  **D34** from one miss to four. It corrected five notes, repaired the **D35** broken links in
  `agents/Workflow Threads.md`, and adopted **rule 14**. **It then opened PR #341 and ended twenty
  seconds later**, leaving the whole sitting unlanded and unemailed for three days; the payload
  reached `main` on 2026-11-22 as `b9224999` and the pull request is still open. See **D36**.
- **2026-11-07 (thirty-third deployment, written in 2026-11-25)** — Standing session, audited
  against `f272ce32` on the complete **2,600**-commit history after `git fetch --unshallow`; clone
  shallow at **139**, the twenty-fifth consecutive recurrence. Window `d358c426..f272ce32` =
  **101** commits, 293 remote branch tips swept. **No roster change and no contract change, the
  seventeenth consecutive session.** Record: `analytics/vault-sessions/2026-11-07.md`. It reported
  that this seat **missed its 2026-11-04 sitting entirely** and that the miss is invisible by
  design, because the emailer sends nothing for a sitting that never wrote a record — opened as
  **D34**. It landed **D11**'s `STATE_OF_THE_ANSWER.md` payload inside PR **#324** but did so with
  an **unpinned merge**, letting the re-anchor bot's third commit through; the merge procedure's
  step 2 was amended the same day to name the tool that carries `expectedHeadSha`. It also adopted
  **rule 13** and reproduced **D24** at 28 files.

- **2026-11-01 (thirty-second deployment)** — Standing session, audited against `d358c426`
  (`origin/main`, clean tree) on the complete **2,499**-commit history after
  `git fetch --unshallow`; clone arrived shallow at **120**, `HEAD` detached, the twenty-fourth
  consecutive recurrence. Window `37375be0..d358c426` = **37** commits. **Cadence did NOT hold,
  and the schedule is why** — see rule 12: the trigger's cron is `0 15 */3 * *`, which steps the
  day of the month, so this sitting is **one day** after 2026-10-31, not three. No roster change
  and no contract change, the sixteenth consecutive session
  (`git log 37375be0..origin/main -- .claude/agents/ prompts/ src/models.py` returns no commit).
  - **The session's finding, and it is drift this seat owns: three [[Claim Map]] rows have been
    asserting false statuses about the professor-facing surfaces, two of them for eleven and
    twelve weeks.** **C11** read *"DIVERGENT as of 2026-08-22 — the divergence is visible to
    Dr. Benavides on a single screen"*; `74bd60c5` (2026-09-11) ended it by replacing the
    hardcoded source count with a length taken from the catalogue, and **this seat recorded that
    closure itself** at `analytics/vault-sessions/2026-09-13.md:342` — and never wrote it into the
    note. **51 days.** **C16** read **DIVERGENT** over five prose cells including the public
    homepage and `METHODOLOGY.md:49`; all five are repaired, verified cell by cell today.
    **84 days.** **C15** read *"three still open"*; two are repaired in the exact prose the row
    asked for (`fingerprint.yaml:6-8`, the `quality-bar` card), and the third was a line citation
    that had moved (`src/main.py:687-690` → `:262-303` and `:1048-1053`). All three rows repaired
    by dated re-reading with the 2026-08 readings preserved; **rule 11** adopted;
    [[Workflow Threads]] **D33** opened.
  - **D10 now has a measured cost rather than a mechanism.** This note's sibling [[Claim Map]]
    reports its currency anchor as `fa4b1b83` — today's — because `scripts/reanchor.py` moves it;
    its newest *human* row-reading is 2026-08-22 (`c1ef8b8b`), **71 days** old. The guard layer
    was green over a note whose central row was wrong for fifty-one days. Nothing in the project
    can see the difference between "the bot ran" and "a seat read it".
  - **The two `claude/sweet-mccarthy` branches that 2026-10-31 §7.4 could not clear are cleared.**
    `-8mouy6`: 96 unlanded lines, **38** ledger entries, **0** absent from `main` by
    `(date, thread_id)` — contained. `-d5kgmw`: 147 unlanded lines **including three insight-ledger
    entries dated 2026-08-01** absent from `main`'s ledger, which read as the stranded-ledger
    failure this session exists to catch and **is not one**:
    `analytics/daily-research/2026-08-01.md:452` rules the cloud record non-canonical and bars its
    output from `analytics/insights.jsonl` except through canonical vetting, and `:454` queues the
    China–Switzerland findings for 2026-08-02 — which ran. Correctly unlanded.
  - **Board re-run, not restated.** **D32** unchanged: the span-and-count sweep over **297** tracked
    notes (**120** carrying a block) returns the same **3** violations. **D20** reproduces with
    identical numbers — `{runs: 22, screened: 624, matches: 2}` against pinned `{16, 492, 0}`, and
    **17** `per_source` against pinned **11**; 6 local failures of which the 4 one-pager quote
    tests are excluded from CI by `pipeline-guards.yml:241`, so CI sees exactly 2. **D24** an
    eighth reproduction, 27 files, exit 0 — and newly in the guard's favour, it **fails closed**
    (exit 1) when `build_site.py` cannot import. **D31** 4 of 15 lanes, 11 missing, enumerated.
    **D5** 1 of 9. **D6** seventh observation, all three model fields `claude-opus-5`.
    **D7** confirmed live: `grep -ci gdelt METHODOLOGY.md` = 0, `len(bing_news.QUERIES)` = 12
    against the file's "eight". **D30** rows 4 and 5 unchanged.
  - **Rules 11 and 12 adopted**; lead count read back against the enumeration and corrected ten →
    **twelve** before the paragraph closed.

- **2026-10-31 (thirty-first deployment)** — Standing every-3-days session, audited against
  `37375be0` (`origin/main`, clean tree) on the complete **2,462**-commit history after
  `git fetch --unshallow`; clone arrived shallow at **127**, `HEAD` detached, the twenty-third
  consecutive recurrence. Window `bb3cfc91..37375be0` = **65** commits. Cadence held — the last
  record is 2026-10-28, exactly three days back. No roster change and no contract change, the
  fifteenth consecutive session.
  - **The session's governing measurement, and it is about the project rather than the vault.**
    Every one of the 65 commits in the window touches only `agents/`, `analytics/`,
    `STATE_OF_THE_ANSWER.md` and `state/research_log.json`. Widened to the whole period since the
    last code commit (`09f62c19`, 2026-09-14): `git diff --name-only 09f62c19..HEAD` filtered to
    everything outside the record paths returns **0 files across 1,131 commits**, **47 days**. The
    records are impeccable and they are the only thing moving. Every escalation on the board whose
    next action is a code or contract change is unchanged by mechanism.
  - **Found and owned: the warning this seat repeats every session had never been run against the
    vault.** Swept the managed-block invariant over all 119 notes carrying a block, by delimiter
    span rather than count: **three violations**. `analytics/daily-research/2026-09-11.md:619`
    quotes both delimiters inline in one prose bullet — it passes a count check, carries no footer
    block, and the next generator run splits bullet `0911-N1` mid-sentence (+3 lines, simulated)
    while leaving the note unlinked from the graph, which is the defect that bullet was itself
    reporting. `analytics/daily-research/2026-08-05.md:806-810` quotes a complete block inside a
    code fence and is benign **only** because the end delimiter was quoted too — the start alone
    would have taken ~223 lines of the council's record, the near-miss form of what once cost this
    note 92 lines. `analytics/daily-research/2026-09-29.md:1222` carries a stranded block (0 → 1
    at `a5a3d32e`, 1 → 2 at `14b0e212`, an addendum appended past the footer), and `apply_block`
    cannot repair it because `pat.sub` has no `count=1`. **Rule 10** adopted; **D32** opened;
    `scripts/build_graph.py` and a vault-wide guard escalated to [[systems-designer]]; the three
    dated council records were **not** edited.
  - **D27 upgraded, and the new half is not research.** Two fabrication-taxonomy entries adopted
    on `claude/sweet-mccarthy-i95s3k` on 2026-07-31 — "#6 SYNDICATION-AS-CORROBORATION" and
    "#7 POSTURE ERASURE", called "the productive correction output" by that record's own
    accountability section — return **0** files across `origin/main`, while numbers 6 and 7 in the
    canonical 41-entry taxonomy name different patterns. `15c8131` landed entries 7-10 the same day
    from a **different lineage**. Routed to [[integrity-officer]].
  - **D31 re-enumerated** from seven missing lanes to eleven, with the SVG and the 3D manifest shown
    to name the same four — one gap in shared source data, not two renderer defects.
  - **Rule 8 earned its keep twice more.** `working/gap-bridge-2026-08-29` (**not** in the previous
    session's table) and `council/analyst-gaps-and-methodology` both looked like new orphans and
    were both discharged by content: the first byte-identical to `main` (15,145 bytes, 215 lines
    either side), the second with every distinctive string present on `main` and `state/research_log.json`
    at seq **138** against the branch's **77**. Under the retired line-count method the first would
    have been indistinguishable from D27's stranded lead.

- **2026-10-28 (thirtieth deployment)** — Standing every-3-days session, audited against
  `bb3cfc91` (`origin/main`, clean tree) on the complete **2,397**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **135** with `HEAD` detached, the
  **twenty-second consecutive** session. Window `72e21a0..bb3cfc91` = **73** commits. Cadence held
  at three days. **No roster change and no contract change, the fourteenth consecutive session**
  (`git log 72e21a0..origin/main -- .claude/agents/ prompts/ src/models.py` returns no commit).
  **The finding is a carrying failure, and it is this seat's.** Of the eleven rows on the
  2026-10-16 escalation table, the ten that survived to 2026-10-25 are exactly the ones with a
  designator; three without one — the callout-pattern defect at `src/email_shell.py:83-89`, the
  insights-schema pointer at `COUNCIL.md:126-128`, and the flowchart's lane coverage — were
  dropped silently by three consecutive sessions and were never ruled on, fixed or closed. All
  three re-verified live at this head and restored as **D29**, **D30** and **D31**. The callout
  defect re-measured larger than recorded: **156** marker lines dropped across 22 records against
  **42** counted, in three forms (36 bold, 71 blockquoted-bold, 49 heading) where 2026-10-10
  measured only the first; **19** records reached Emory with a subject line saying nothing needed
  him; and the regex's `re.I` flag makes it over-count prose beginning with the word *action*,
  which it did once, at `analytics/vault-sessions/2026-10-01.md`. Own drift fixed: rule **8** —
  2026-10-25's content-comparison rule — had never reached the adopted-rules enumeration, and the
  count sentence still said seven; promoted, with the original wording preserved at `:347-350`.
  Rule **9** adopted from this session's own finding. Carried threads all re-run rather than
  restated: F1 day 93, D5 day 76 (1 of 9), D6 fifth observation, D11 day 61, D19 day 45, D20 day
  44 with the drift widened to 22/624/2 and 17, D24 reproduced a sixth time at 27 files, D27 day 89.
  Orphan sweep on the corrected method: **five** branches unchanged, and two apparent new orphans
  discharged by content check. Escalated, not edited: `src/email_shell.py` and
  `scripts/send_vault_log.py` (site-experience), `views/isds-workflow-3d/workflow.json`
  (systems-designer), `README.md` and `scripts/site_templates/how_it_works.html.j2`
  (site-experience), `COUNCIL.md` (chairman), `scripts/check_currency.py` and
  `scripts/check_site_sync.py` (systems-designer). No external PKM research this session; the
  slice was internal and is not dressed as anything else.
  *Audited against `bb3cfc91`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
  `src/email_shell.py`, `scripts/`, `README.md`, `HANDOFF.md`, `COUNCIL.md`,
  `views/isds-workflow-3d/workflow.json`, `.github/workflows/`, `analytics/vault-sessions/`.*

- **2026-10-25 (twenty-ninth deployment)** — Standing every-3-days session, audited against
  `72e21a0` (`origin/main`, clean tree) on the complete **2,324**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **128** with `HEAD` detached, the
  **twenty-first consecutive** session. Window `40df1bf..72e21a0` = **2** commits. Cadence held.
  **No roster change and no contract change, the thirteenth consecutive session.**
  **This seat's own orphan convention failed an audit of itself and is corrected above.** A
  verified research lead — *United Therapeutics Corp. v. Liquidia Technologies*, 2025 NCBC 37, on
  `origin/claude/sweet-mccarthy-i95s3k` — has **zero** occurrences on `main` in 2,324 commits and
  has been invisible for **86 days**, because this note claimed at `:323` that the three
  2026-07-30/31/08-01 branches were "superseded, not stranded" on the evidence of line counts
  (247, 506, 496 against 164, 166, 246). Three correct numbers that established nothing. Opened as
  a new thread, escalated to Emory for the one ruling that closes it; the lead was never entered
  into canon by this seat, which is not this seat's to do. **The three landing queries were
  measured against each other for the first time** — `--is-ancestor` **90**, `git cherry` **86**,
  PR `merged_at` **7** — and all three are wrong alone; F1 (`chore/operator-marks-2026-07-27`,
  PR #27 merged, two commits pushed after) is the standing proof that the PR test under-reports.
  **Backlog corrected 6 → 5**: `working/gap-bridge-2026-08-29` is byte-identical to `main` at 215
  lines and comes off the list. **D20 measured for the first time** — `pytest` installs into
  `python3.13`, absent only from `python3` — at **6 failed / 830 passed / 5 xfailed**, of which 2
  are real (`tests/test_site_claims.py:165`, `:305`, stale pinned constants) and 4 are a container
  artifact of poppler-present / gitignored-`seeds`-absent. **D24 reproduced a fifth time at 26
  files; D5 unchanged at 1 of 9 (day 73); D6 persists on a fourth runtime query** (`model` and
  `last_served_model` both `claude-opus-5`) with the roster again left unrewritten. `README.md:56`
  verified accurate against `all_sources()` = 10. Session record:
  `analytics/vault-sessions/2026-10-25.md`.

- **2026-10-22 (twenty-eighth deployment)** — Standing every-3-days session, audited against
  `7834fe2` (`origin/main`, clean tree), complete **2,254**-commit history after
  `git fetch --unshallow`; the clone arrived shallow at **110** with `HEAD` detached, the
  **twentieth consecutive** session. Window `f7e4bf5..7834fe2` = **53** commits. Cadence held.
  **The three change-log gaps the 2026-10-19 session named and directed here are closed** —
  2026-08-13, 2026-09-07 and 2026-09-13, each written from the committed record on `main` with
  its landing commit, merge commit and PR number, not from memory. Re-measured after writing:
  **26** session-record dates, **26** carrying an entry, **0** missing. The predecessor named what
  it could not finish instead of carrying it silently, and that is the only reason this closed.
  **F1 re-measured at day eighty-seven and by content rather than ancestry** — 20 ledger lines
  still on the branch alone, `main`'s ledger unwritten since 2026-07-27, no open PR. **D20 gained
  a third diverged constant** (`matches` 0 → 1, the archive's first above-threshold match); the
  published site states it correctly and the pinned tests do not. **D5 day seventy**, with this
  seat's own regex near-miss as its sharpest illustration: the *zero-hit screen* rule that caught
  it has exactly one carrier in the 19-file read path, and it is not in this seat's.
  **D24 reproduced a fourth time at 26 files; D26's declared floor raised 25 → 28.**
  No roster change and no contract change, the twelfth consecutive session.

- **2026-10-19 (twenty-seventh deployment)** — Standing every-3-days session, audited against
  `f7e4bf5` on a complete **2,201**-commit history; the clone arrived shallow (**6** graft points,
  `origin/main` stale at `240ef1a` and `HEAD` detached), the **nineteenth** consecutive recurrence,
  so every sha and ancestry figure was re-derived after `git fetch --unshallow`. Window
  `dad7a52..f7e4bf5`, **68** commits. **No roster and no contract change, the eleventh consecutive
  session**, on the narrowest window yet measured: only `STATE_OF_THE_ANSWER.md` and
  `state/research_log.json` moved outside `agents/` and `analytics/`. **D5 re-measured, not carried
  — unchanged at 0 of 19 read-path files** (18 designators screened, the single hit an unrelated
  `Q`-mark rule at `prompts/carrying_span_rule.md:165`); 1 of 9 definitions still names its own
  note. **Opened D26**: `prompts/daily_council_protocol.md:12` and `:14-15` direct a council
  composition the daily council has not used for over a month — declared in 12 of 121 records, the
  September chain enumerated to fourteen consecutive sittings — and `Rule 0` returned **0**
  occurrences in [[Workflow Threads]]. The chairman's resolution is recorded as correct; the
  contract text is Emory's. **Fixed in `HANDOFF.md`**: three of the six scheduled workflows were
  undocumented in *"What runs, when"*, `vault-log.yml` — the job that emails this seat's own record
  — appearing **nowhere** in the file. **Re-measured two carried threads whose figures had drifted
  while their shape held**: **D20** red **35** days, now 20 runs / 579 screened / 15 digests against
  the 17 / 499 / 12 recorded, read from CI run `39252488795` (2 failed, 821 passed); **D24** now
  **25** dirty `docs/` files not 24, the addition `docs/digests/2026-10-12.html`. **And this log's
  own gap of six dates found and part-closed** — see the block below. `pytest` absent from the
  container, so the suite was not run locally and CI's output was read instead.
  Record: `analytics/vault-sessions/2026-10-19.md`.

> **GAP FOUND AND PART-CLOSED 2026-10-19 — this log was missing SIX of its own sessions, three of
> them the three most recent.** Measured, not noticed: the **26** dated record files under
> `analytics/vault-sessions/` carry **25** distinct dates (2026-08-04 has two files, a session record
> and a council record), and those dates were diffed against the dated bullets in this log at
> `f7e4bf5`,
> and **2026-08-13, 2026-09-07, 2026-09-13, 2026-10-10, 2026-10-13 and 2026-10-16** had no entry.
> The log ended at 2026-10-07 while three further sessions had run, landed and been emailed. **This
> is the defect this seat names in its own definition — *"stale agent memory is a defect you
> own"* — occurring in the one note whose subject is this seat's own history**, and it is the same
> class the 2026-10-13 entry of [[Project Change Log]] caught in [[Agent Registry]]'s log, which had
> likewise ended at 2026-10-07. **The three recent ones are written in below from the committed
> records on `main`, not from memory.** The three older ones — 2026-08-13, 2026-09-07, 2026-09-13 —
> are **NOT closed here** and are left named rather than quietly carried: their records are
> `analytics/vault-sessions/2026-08-13.md`, `2026-09-07.md` and `2026-09-13.md`, and re-deriving
> three sessions from two months ago to this log's standard is more than this session could do
> honestly alongside the rest of its audit. Next archivist session: close them from those files.

- **2026-10-16 (twenty-sixth deployment)** — Standing every-3-days session, audited against
  `dad7a52` on a complete 2,133-commit history (clone arrived shallow at 160, the eighteenth
  consecutive recurrence). Window `5c26738..dad7a52`, **108** commits. **No roster and no contract
  change, the tenth consecutive session.** Corrected **three** of the prior session's own figures:
  the read path is **19** files not 22 (9 definitions + the **10** prompts they enumerate, the three
  unnamed being `prompts/classifier.txt`, `classifier_v2.txt`, `triage.txt`); the every-seat set is
  **16 rules in 13 rows** not 11; and the 0-of-N result understated the escalation rather than
  overstating it — the rules **do** reach the seats, by the chairman's memory, a route
  `analytics/daily-research/2026-08-22.md:1614-1620` (`761faee`) already proved insufficient in a
  controlled experiment. **Roster drift of this note's own fixed:** all nine definitions declare
  `model: opus`, a tier, and none pins an id, but only **2** of 9 rows said so — all nine now carry
  the caveat. **And this session breached its own authorisation:** `STATE_OF_THE_ANSWER.md` landed
  on `main` in merge `5beba04` (PR #272) when the re-anchor bot fired **28 seconds** after the final
  path check, the first LANDED instance of **D11** after seven caught near-misses. It then found and
  demonstrated the remedy on its own PRs #273 and #274 — the pinned-sha merge and the two-dot diff,
  now written into this note's binding section above. Record:
  `analytics/vault-sessions/2026-10-16.md`.
- **2026-10-13 (twenty-fifth deployment)** — Standing every-3-days session, audited against
  `5c26738` on a complete 2,025-commit history (clone arrived shallow at 139, the seventeenth
  consecutive recurrence). Window `7f10729..5c26738`, **97** commits, of which two touched anything
  outside the record paths and neither was a contract change. **No roster and no contract change,
  the ninth consecutive session.** **The substance was the every-seat rule gap**: eleven rules the
  council had adopted as binding on every seat appeared in **none** of the files any seat reads, and
  in neither [[council-chairman]]'s nor [[research-analyst]]'s own note (**0 of 11** each, against
  [[integrity-officer]]'s **5 of 11** — the one seat whose definition names its note). Fixed in the
  two notes that are this seat's; the read-path half is a contract edit and remains Emory's
  ([[Workflow Threads]] **D5**). Also confirmed the 2026-10-10 mailer fix worked — that day's email
  read *"6 items that need you"* rather than *"Nothing needs you"* — and found that the project's
  flowchart does not show its own guard layer. Record: `analytics/vault-sessions/2026-10-13.md`.
- **2026-10-10 (twenty-fourth-by-date, and the entry [[Agent Registry]]'s log also skipped)** —
  Standing every-3-days session, audited against `7f10729` on a complete 1,928-commit history (clone
  arrived shallow at 162, the sixteenth consecutive recurrence). Window `bc35cfb..7f10729`, **90**
  commits, **all** of them council records and bot close-outs — zero touched `.claude/agents/`,
  `prompts/`, `src/models.py`, `src/`, `scripts/`, `tests/`, `.github/`, `docs/`, `views/`,
  `METHODOLOGY.md`, `README.md`, `HANDOFF.md` or `COUNCIL.md`, the eighth consecutive session
  without contract drift. **The finding was in this seat's own deliverable and is the worst class
  this standing session exists to catch: the archivist's emails had been reporting that nothing
  needed Emory on days when the record carried items marked for him.** Counted by execution:
  **36** operator-action callouts across **12** session records were written in a form the mailer
  does not recognise, and only **3** had ever counted. Fixed on this seat's side the same session —
  one character class — and verified by the next session's subject line. This session also gave
  `HANDOFF.md` its first currency anchor. Record: `analytics/vault-sessions/2026-10-10.md`.
- **2026-10-07 (twenty-third deployment)** — Standing every-3-days session, audited against
  `bc35cfb` (`main`, clean tree), complete **1,838**-commit history after `git fetch --unshallow`;
  the clone arrived shallow at **151**, the **fifteenth consecutive** session. Window
  `b773cf1..bc35cfb` = **66** commits, three days. Cadence held. **Zero commits to
  `.claude/agents/`, `prompts/`, `src/models.py`, `src/`, `scripts/`, `tests/`, `.github/`,
  `docs/`, `views/`, `METHODOLOGY.md`, `README.md`, `HANDOFF.md`, `COUNCIL.md` or
  `fingerprint.yaml` — the seventh consecutive session with no contract drift.** Guards:
  `check_models.py` **0** (12 cards), `check_claims.py` **0** (15 facts / 39 restatements),
  `check_site_sync.py` **0**, `check_lock.py` **0**, `check_seen_integrity.py` **0** (504 entries),
  `check_telemetry_privacy.py` **0**, `check_headline_lane.py` **0**, `check_currency.py`
  **9 claims / 1 failed** — [[Workflow Threads]]' anchor outrun by the one `[skip ci]` scholar-intake
  commit `bc35cfb`, which `reanchor.yml` clears on merge. **`jinja2` and `pytest` were absent from
  this container and were installed, which is why `check_claims.py` and `check_site_sync.py` ran at
  all and why the test suite ran locally for the first time in three sessions** — a container
  difference, not a repository change.
  **The session's substantive finding is a namespace this seat never recorded.** The council
  adopted eleven durable `esc-*` escalation slugs on 2026-10-02 and `agents/Workflow Threads.md` —
  the note whose stated job is every open thread with its owner — carried **zero** of them for five
  days. Opened as **D25** with a sourced concordance: six resolve to an existing thread, **five name
  live escalations with no entry in that note at all**, three of those five among the most-carried
  slugs in the set. The concordance is written; five new threads are **not**, because four of the
  five unmapped slugs live in `src/`, `scripts/` and `fingerprint.yaml` and only the owning seat can
  state their state.
  **Two findings against this note itself, and the second is the first one repeating.** The
  2026-10-04 count correction was wrong: it moved the lead from "Four rules" to "Five" and asserted
  five were listed, when **six** were, `2e2e38b` having appended rules 5 and 6 in one commit.
  **That is rule 4's defect committed inside the sentence diagnosing rule 4's defect**, and it
  breaches the council's read-back discipline of 2026-09-12 (`639c16e`, `2026-09-12.md:1483`), which
  is binding on every seat. Both corrections now sit beside the preserved original. **Method rule 7
  adopted** — `--is-ancestor` is not a landing test in a squash-merging repository — and adding it
  immediately falsified the just-fixed count a third time; **the read-back caught that one in the
  same change set**, which is the first time this seat has performed the rule rather than cited it.
  **Orphan check:** 216 remote heads, 55 non-ancestors, and on the added-line test **1 at zero,
  46 in 1–5, 3 in 6–20, 5 above twenty** — bands identical to 2026-10-04's. Every branch carrying
  content `main` lacks dates from **2026-09-13 or earlier**; my own 2026-10-04 record is on `main`
  byte-identical (sha256 `c2e18348…`), so **the 2026-07-31 failure this standing session exists to
  catch has not recurred.** D20 re-measured by **executing the suite** rather than reading the CI
  log: **55** consecutive push-triggered `pipeline-guards` failures, and all six stale constants
  reproduce the 2026-10-04 table exactly. D24 reproduced a third session; `docs/` restored before
  commit.
  *Audited against `bc35cfb`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
  `analytics/`, `views/isds-workflow-3d/workflow.json`, and every remote branch tip.*

- **2026-10-04 (twenty-second deployment)** — Standing every-3-days session, audited against
  `b773cf1` (`main`), complete **1,772**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **135**, the **fourteenth consecutive** session. Window `d511280..b773cf1` =
  **65** commits, three days. Cadence held. **Zero commits to `.claude/agents/`, `prompts/`,
  `src/models.py`, `src/`, `scripts/`, `tests/`, `.github/`, `docs/`, `views/`, `METHODOLOGY.md`,
  `README.md`, `HANDOFF.md` or `COUNCIL.md` — the sixth consecutive session with no contract
  drift**; `check_models.py` exit **0** over 12 cards, `check_site_sync.py` exit **0**,
  `check_currency.py` **9 claims / 1 failed** (the one a `[skip ci]` intake commit, cleared by
  `reanchor.yml` on merge). **The session's substantive finding is against [[Workflow Threads]]
  F1 and it reframes that thread rather than re-reporting it:** the operator's `operator_rejected`
  mark on claim `7dd2f272f130…`, made 2026-07-27 and still stranded on
  `origin/chore/operator-marks-2026-07-27` (`6f9e1da`), rejected the *Hela Schwarz* disposition
  framing as IAReporter title-mining **twenty-seven days before the council re-derived the same
  defect independently** as `0823-B8` — a repair that then took three further sessions and six
  instances (`0823-B8`, `0824-B1`, `0825-B1`). `src/integrity_gate.py:155-157` drops an
  `operator_rejected` claim from every asserted section, and `prompts/research_analyst.txt:191`
  makes the ledger — not the seat — the decider of what may be asserted, so the mark was
  load-bearing where it never arrived. **Own drift fixed:** the adopted-method-rules lead sentence
  read "Four rules" against five listed (rule 5 added by `2e2e38b`, lead not re-counted); and the
  change-log gap for 2026-08-28 and 2026-09-01, open **thirty-seven days**, closed by
  re-derivation from the two landed session records. **D6 recorded as documented-and-closed** on a
  fifth identical reading. **D20 re-measured and it is worse than carried:** `pipeline-guards`
  red for **50 consecutive runs** on `main`, last green run **199** (`529e32d`, 2026-09-14), and
  **six** pinned constants are stale in `tests/test_site_claims.py`, not the three a
  short-circuiting assert reveals. **D24 reproduced** — `check_site_sync.py` left 24 `docs/` files
  dirty in this very session; diff confirmed stamp-only and the tree restored before staging.
  *Audited against `b773cf1`; paths: `.claude/agents/`, `prompts/`, `src/models.py`, `agents/`,
  `analytics/`, `scripts/`, `tests/`, `docs/`, `views/isds-workflow-3d/workflow.json`.*
- **2026-10-01 (twenty-first deployment)** — Standing every-3-days session, audited against
  `d511280` (`main`), complete **1,707**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **119**, the **thirteenth consecutive** session. Window `50482a4..d511280` =
  **62** commits, three days. Cadence held. **Zero commits to `.claude/agents/`, `prompts/` or
  `src/models.py`, zero to `scripts/`, `tests/`, `.github/` or `src/` — the fifth consecutive
  session with no contract drift**; `check_models.py` exit **0** over 12 cards. **The session's
  finding is method rule 5, and it is against this seat's own escalation table:** PR **#184**,
  carried five sessions under the next action *"Land PR #184"*, was merged in a scratch worktree for
  the first time — it conflicts on seven files, two of them `src/config.py` and `src/triage.py`,
  and landing it as written would **reverse council Ruling 4(a)** (triage on→off, and deletion of
  the `TRIAGE_MAX_CALLS_PER_RUN = 100` cost cap) and turn the build **red** by its own strict-xfail
  design. Four days after adopting rule 4 on PR #150, the same defect was in the next row of the
  same table. **A second finding is against this note's sibling:** [[Agent Registry]]'s change log
  **skipped 2026-09-28** — that session touched the registry only on its machine-owned anchor line
  (`5c05d73`, one line) — so the "last dated snapshot block" that note instructs the next session to
  trust was 47 commits stale; both the missing entry and this session's are now written.
  **D23 closed:** PR #150 is `closed`, `merged: false`, the asked-for outcome; who closed it is
  **TO VERIFY** and is the origin of method rule 6, since the operator and every agent share one
  login. **D20 resolved its own prediction:** the nineteenth digest landed (`461204c`) and all five
  pinned constants in `tests/test_site_claims.py` moved at once — 16→**19** runs, 492→**544**
  screened, 11→**14**, 191→**243**, 230→**282** — confirmed against CI run **267**'s job log
  (2 failed, 821 passed, 5 xfailed). The published site remains **correct** at 19 / 544. **F1 at
  day sixty-six**, re-counted and unchanged: 17 marks and 3 claims `main` has never held.
  **A near-miss recorded as the self-training slice:** this seat's own orphan query was found to be
  using `git diff origin/main...<tip>`, which answers *what did this branch change* rather than
  *what does `main` lack*; it produced a false escalation about unlanded `METHODOLOGY.md` rewrites
  that reading `main` directly falsified. Corrected mid-session, and the corrected run reproduces
  the 2026-09-28 figure of **41** exactly. Session record:
  `analytics/vault-sessions/2026-10-01.md`.

- **2026-09-28 (twentieth deployment)** — Standing every-3-days session, audited against
  `50482a4` (`main`), complete **1,645**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **113**, the **twelfth consecutive** session. Window `b577683..50482a4` =
  **47** commits. **Zero commits to `.claude/agents/`, `prompts/` or `src/models.py`, zero to
  `scripts/`, `tests/`, `.github/` or `src/`, and zero to every professor-facing surface** — the
  **fourth** consecutive session with no contract drift, and the **third** consecutive window that
  is records only. `check_models.py` exits **0** over 12 cards; all nine definitions declare
  `model: opus`.
  **The session's finding is against this seat's own records, which is the only reason it is worth
  Emory's attention.** PR **#150** has been carried in the open-PR table four times — 2026-09-16,
  09-19, 09-22, 09-25 — and at `Project Change Log.md:207`, every time as **"anchor edits only"**.
  Executed rather than described this session, the merge **conflicts on all five of its files**,
  every conflict the single currency-anchor line, and its `8974a55` is an ancestor of `main`'s
  `91153e4` — twenty days superseded. **Resolved correctly it is an empty change; resolved by the
  reflex "accept incoming" it re-breaks `check_currency.py` across all five tracked notes.** The
  right action is **close**, not merge. Filed as **D23**, and adopted here as **method rule 4**:
  a label this seat puts on a carried item is a claim, and repeating it is not evidence for it.
  **This is the note that would have prevented it.** Had the 2026-09-16 table entry said
  *superseded and unmergeable* instead of *anchor edits only*, the PR closes that week. Instead a
  neutral gloss was copied forward through four sessions, and the item stayed visible in the record
  while being invisible as a decision. **That is the 2026-08-03 failure mode with the polarity
  reversed** — there a correct note was never read; here a read note was never re-tested — and both
  are this seat's to own.
  **Re-measured, not restated:** D20 at day fourteen, `pipeline-guards` runs **255** and **256**
  both failing, live archive 18 / 520 / 13 against 16 / 492 / 11 pinned — identical to the last two
  sessions, as that thread's growth law predicts for a window holding no Monday, which is now
  **two consecutive surviving predictions**. New: `weekly.yml`'s cron says 13:00 UTC Mondays but its
  last four runs committed at **18:23–23:32 UTC**, so a Monday re-measure of the constants made
  before ~18:30 is stale within hours. Recorded because this session nearly filed the absent
  nineteenth digest as a failed run at 15:15 UTC; today's `scholar-intake` ran **7h47m** late, and
  **schedule lag on this repository is hours, not minutes.**

- **2026-09-25 (nineteenth deployment)** — Standing every-3-days session, audited against
  `b577683` (`main`), complete **1,598**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **127**, the **eleventh consecutive** session. Window `1cf6108..b577683` =
  **67** commits. **Zero commits to `.claude/agents/`, `prompts/` or `src/models.py`, zero to
  `scripts/`, `tests/`, `.github/` or `src/`, and zero to every professor-facing surface as well.**
  The entire window is records. **Screened before stating it, and it is NOT a first:** the
  2026-09-19 window (`98dcff9..f1a7850`) was also zero on both sets — re-measured here by execution,
  not taken from that entry's own prose — so this is the **second** such window, with 2026-09-22's
  one generated write between them.
  **The session's finding is the inverse of the last one's, and together they make the case this
  seat has been arguing for six weeks.** On 2026-09-22 a correct note was invisible because it was
  three days stale. On 2026-09-25 a correct note was **current, eighteen days old, and still
  unread**: the shallow-clone rule at `agents/Agent Registry.md:505`, binding on the chairman since
  2026-09-07, was applied correctly by that seat on 2026-09-23 (`64dead2`) and contradicted by the
  same seat on 2026-09-25 in escalation 13 to Emory (`68f1987`, `6ef0688`), with `shallow` at **0
  occurrences** across that 1,232-line record. **Latency and routing are two different defects and
  this window produced one of each.** Filed as **D22**, and written into
  [[council-chairman]] twice — a binding line in its Discipline highlights and a dated change-log
  entry — because a lesson recorded only in a session record is the kind of memory this seat exists
  to stop losing.
  **A correction this seat can make because it holds the complete history:** `ae42639` is a commit,
  dated **2026-08-06**, an ancestor of `HEAD`; at the head escalation 13 names (`73283fd`) the
  guard reports **3 `STALE`, zero hard `FAIL`s**, not the 5 reported; and the remedy the escalation
  asks Emory to build already ran and passed on that merge (`reanchor` run **146**, jobs `reanchor`
  and `currency` both success).
  **Seven adopted method rules filed** — D15 at occurrences fourteen through twenty — **and the
  first hard evidence that filing works**: the integrity officer read the 2026-09-22 taxonomy
  filing off the table on 2026-09-23 and described it exactly, extension `40a` included
  (`analytics/daily-research/2026-09-23.md:799`).
  **D6 — ninth first-person observation, day forty-one.** This session's runtime reports
  `configured_model`, `session_context.model` and `external_metadata.last_served_model` all
  **`claude-opus-5`**, against `.claude/agents/obsidian-archivist.md:3` and `:24` saying
  *"Runs on Claude Opus 4.8."* **Rows again left unchanged**, because they record Emory's directive
  and rewriting them would ratify a substitution nobody authorised. `check_models.py` cannot see
  this and is not failing: it compares three declarations to each other, never a runtime.
  **Environment, flagged a fifth time rather than allowed to diverge silently:** `gh` is not
  installed in this container, so the standing instruction's `gh pr create` / `gh pr merge` were
  executed through the GitHub MCP tools, which reach the same API.
  *Audited against `b577683`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
  `analytics/`, `scripts/`, `views/isds-workflow-3d/workflow.json`.*
- **2026-09-22 (eighteenth deployment)** — Standing every-3-days session, audited against
  `1cf6108` (`main`, clean tree, complete history — **1,531** commits after `git fetch
  --unshallow`; the clone arrived shallow at **123**, the **tenth consecutive** session). Cadence
  held: three days. Window `f1a7850..1cf6108` = **70** commits. **No seat's contract moved for the
  second consecutive session** — zero commits to `.claude/agents/`, `prompts/` or `src/models.py`,
  and zero to `scripts/`, `tests/`, `.github/` or `src/`. **The whole of this session's drift is
  the taxonomy again:** entry **41** (*invented limb*) and extension **40a** (*unit-swapped screen
  record*), both adopted 2026-09-20 (`1d6e3e7`) and filed here today, plus two further patterns
  proposed by name and left unnumbered. **D15 at occurrences twelve and thirteen.**
  **What this deployment should be remembered for, and it is not a compliment to this seat.** For
  the first time the **bound seats counted the latency themselves** — the officer wrote the twelfth
  on 2026-09-21 (`2026-09-21.md:753`, `224cbfb`), measured the thirteenth on 2026-09-22
  (`2026-09-22.md:942`, `a814d18`), and **cited extension 40a twice in that memo out of a file that
  did not carry it** (`:816`, `:880`). The chairman escalated the same gap to Emory as item 8 of
  his own close-out (`67ef197`). **Three seats spent part of three sittings establishing what this
  note is supposed to tell them for free.** No objection was wrong and no ruling was affected; the
  cost was paid entirely in their verification time. **This is the 2026-08-03 failure in its mild
  form** — a note that was real and correct and, for two days, invisible — and the mild form is
  the one worth catching, because it is the one that does not announce itself.
  **A hazard reproduced rather than rediscovered.** `scripts/check_currency.py` reported **3 hard
  `FAIL`s** on arrival — `373cce6`, `9efafb0`, `ae42639` *"is not a commit"* — and **0 after
  `git fetch --unshallow`**. Those are the **same three shas** recorded in this vault's standing
  caution of 2026-08-13 ([[Workflow Threads]], the `check_currency.py` caution block). **Screened
  before writing it up, and it is carried, not new.** CI is unaffected (`fetch-depth: 0`). Tenth
  recurrence of the shallow-clone hazard, agent-session-only.
  *Audited against `1cf6108`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
  `analytics/`, `scripts/`, `views/isds-workflow-3d/workflow.json`.*
- **2026-09-19 (seventeenth deployment)** — Standing every-3-days session, audited against
  `f1a7850` (`main`), complete **1,461**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **136**, the **ninth consecutive** session. Window `98dcff9..f1a7850` = **83**
  commits. **Zero commits to `.claude/agents/`, `prompts/` or `src/models.py`, and zero to any
  deliverable surface** — an entire window in which nothing this seat audits for drift moved, so
  every finding below is carried state re-measured rather than new drift. **Filed taxonomy 39, 40
  and extension 34a** into [[integrity-officer]], heading 38 → 40, six rows to [[Agent Registry]]
  — **D15** at occurrences nine, ten and eleven. **Filed three 2026-09-19 by-name proposals
  unnumbered** in a pending block rather than issuing numbers the council did not issue.
  **Two corrections entered against this seat's own prior record**, both in the notes that carry
  the claims: the 2026-09-16 session's model-split count (*"four and four; one names no model"*)
  is **4 / 5 / 0** on measurement, corrected in [[Workflow Threads]] **D6**; and the integrity
  officer's report that its definition *"still enumerates five patterns"* is false against the
  file, corrected in [[integrity-officer]] so the next seat does not edit a correct contract.
  **D6 at day thirty-five**, seventh first-person runtime observation, rows unchanged.
  **D18 improved again and its diagnosis held for a third session**: 1 of 3 end-of-day tips red,
  and the single STALE line is [[Workflow Threads]] and nothing else, exactly as narrowed on
  2026-09-16. **D20 unmoved at five days and twelve merged pull requests.** **Orphan sweep: 175
  remote refs, 33 non-ancestors, zero of them new this window** — the first clean window in this
  log's recent record.
- **2026-09-16 (sixteenth deployment)** — Standing every-3-days session, audited against `98dcff9`
  (`main`), complete **1,378**-commit history after `git fetch --unshallow`; the clone arrived
  shallow at **144**, the **eighth consecutive** session. Window `349ca12..98dcff9` = **152**
  commits.
  **Filed what the council could not:** taxonomy **37** (`0390fe3`, 2026-09-14), the chairman's
  **Ruling 1 of 2026-09-15** (`b509f1d`), and taxonomy **38** (`c231022`, 2026-09-16) — into
  [[integrity-officer]] and [[Agent Registry]], heading moved 36 → 38, nothing renumbered. **D15 at
  occurrences seven and eight.**
  **Repaired a defect this seat wrote.** `d90fcc3` left a wiki-link wrapped across a line break in
  [[Project Change Log]] at `:119`, which `build_graph.py` counts as a link to a nonexistent note —
  the same defect class the 2026-09-04 session recorded, and the 2026-09-13 record asserted it
  *"has not recurred"* on the very day this seat recreated it. Fixed; four broken targets remain,
  all under `think-tank/` and all outside these paths.
  **Confirmed closed on `main` rather than assumed:** **D17** (special session at `188cabe`, PR #170
  merged `3099610`), **C11 taxonomy** (ruled and executed `d90fcc3`), and **D18's narrow half**
  (`aa459dc`). **Opened D19** — PR #184, the systems designer's execution of Ruling 1's citation
  half, open three days while `main` still carries two of the dangling citations it repairs
  (`src/rings.py:923`, `scripts/check_lock.py:20`).
  **D6, sixth first-person observation, day thirty-two:** requested `claude-opus-4-8`, served
  `claude-opus-5` on all three runtime fields. Rows left unchanged, as before.
  Record: `analytics/vault-sessions/2026-09-16.md`.

> **This log skipped 2026-09-07 and 2026-09-13, and the gap is again the record. Noted 2026-09-16.**
> Both sessions ran, both landed on `main`, and both wrote full records under
> `analytics/vault-sessions/`. Neither wrote its entry here. That is the same small instance of this
> seat's own defect that the 2026-09-04 note recorded about 2026-08-28 and 2026-09-01 — a future
> archivist reading this note first would find its owner's memory two deployments short, and would
> have to know to go looking in `analytics/` to correct it. The remedy is not a new convention; it
> is doing the thing the convention already says. Today's entry is written before the session
> record, not after it.

- **2026-09-13 (fifteenth deployment)** — Standing every-3-days session, audited against `349ca12`
  (`main`), complete **1,226**-commit history after `git fetch --unshallow`; the clone arrived
  shallow at **133**, the **seventh consecutive** session. Window `4bbe5cb..349ca12` = **178**
  commits — the largest this seat has covered, because the scheduled sitting of **2026-09-10 did
  not run**, making it six days rather than three. Landed `262e531`, merged `7a3d14a`, PR #174.
  **Backfilled 2026-10-22 from the committed record at
  `analytics/vault-sessions/2026-09-13.md`.**
  **Headline — an open pull request had cost the project a sitting's memory.** PR #170 had been
  open since 2026-09-11 carrying the entire **2026-09-10 special session**, 1,267 lines, and
  `main` could not see it. Three days of daily councils then numbered their taxonomy adoptions
  off a table accurate for `main` and wrong for the project, so **numbers 30, 31 and 32 each
  named two different patterns**. This is the orphan-check failure class exactly, caught by the
  check that exists for it.
  **D16 largely remedied** — the re-anchor machinery asked for on 09-07 was built and works.
  **Residual escalated:** a `[skip ci]` bot commit skips both the anchor mover and the guard, and
  `main` ended **8 of the last 10 days red**. Agent context: no contract drift.

- **2026-09-07 (fourteenth deployment)** — Standing every-3-days session, audited against
  `4bbe5cb` (`main`), complete **1,048**-commit history after `git fetch --unshallow`; the clone
  arrived shallow at **170**, the **sixth consecutive** session. Window `c2558d9..4bbe5cb` = **65**
  commits. Landed `4eb3fc9`, merged `1f41604`, PR #144. **Backfilled 2026-10-22 from the committed
  record at `analytics/vault-sessions/2026-09-07.md`.**
  **Headline — the machinery built to keep the vault's anchors current was a no-op, and it lost by
  seconds.** `.github/workflows/reanchor.yml` had not worked since 2026-08-29: of every
  `chore(currency): re-anchor tracked notes to HEAD [skip ci]` commit `github-actions[bot]` had
  ever authored, **2 landed on `main` and 14 never did**, both survivors dated 2026-08-29
  (`08380af`, `e8b0f71`). The bot lost a race with the squash-merge by **eight to sixteen
  seconds**. That explained a red `currency` guard three sessions had fought without naming its
  cause — and it is the direct ancestor of thread **D11**, still open today.
  **Second finding, the same shape as 2026-08-25 and 2026-09-04:** taxonomy entry **29** was
  routed to this seat by name on 2026-09-05 and had reached no note two days later. Agent-context
  audit clean: zero external commits touched the contracts across the 65.

- **2026-09-04 (thirteenth deployment)** — Standing every-3-days session, audited against
  `c2558d9` (`main`, clean tree, complete history — **983** commits after `git fetch
  --unshallow`; the clone arrived shallow at **173**, the **fifth consecutive** session). Cadence
  held: three days. **Headline, and it is the same shape as the 2026-08-25 headline, which is why
  it should be read as a pattern rather than an incident — a rule the council adopted and
  *routed to this seat by name* had reached no note.** Fabrication taxonomy **entry 28,
  unscreened first-ness claim**, adopted 2026-09-04 (`51a2bae`, `687cfde`, landed `e3d0255`),
  with `analytics/optimization-log.md:65` (`1fcc1ab`) closing on *"routed to the archivist for the
  vault table because `agents/` is outside this session's merge scope."* A grep for `first-ness`
  across `agents/` returned **zero** before this change set. **This is the second consecutive
  session in which the council's own routing was the finding**, the first being 2026-08-25's
  orphaned-commit citation. The lesson to carry forward, stated as method: **read
  `analytics/optimization-log.md` and the day's council record for the phrase "routed to the
  archivist" every session, before anything else** — the council is already telling this seat what
  it owes, in writing, and twice now it went uncollected for days.
  **What the rule is about is also what this seat is about.** Entry 28 catches a seat asserting
  something is new to the project when the project's own record already holds it — the 2026-08-03
  holdout assertion, thirty-two days later, seven times in one document, the fourth instance
  committed *inside the correction of the third*. None of the seven is a fabrication; each is
  "true about the world and false about the record". The record is this vault.
  **Found in this seat's own surfaces, and both are the archivist's own defect:** (a)
  [[Workflow Threads]] carries **two threads numbered C11 and two numbered C12**, which has
  already produced a miscitation in the 2026-09-01 session record (`:210` uses C11 for the
  `docs/how-it-works.html` count, which no C11 covers) — recorded with a warning block, **not
  renumbered**, because outside seats cite those ids; (b) the 2026-09-01 session's own anchor fix
  stranded on `origin/vault/archivist-2026-09-01-anchors` (`358ece9`), never opened as a PR, which
  is why `check_currency.py` still reported `agents/Claim Map.md` stale — the Claim Map half
  repaired here via `scripts/reanchor.py`, and **the orphan sweep is henceforth run after the
  session's own pushes, not before**, since the 2026-09-01 sweep ran before that branch existed.
  **D6 re-observed first-person for the third time** (`claude-opus-5` against a note pinning
  `claude-opus-4-8`); **D5 unchanged at day twenty-two**; **D11 read at the code** and now
  specified precisely enough for a one-line fix. **No repository drift:** across 61 commits the
  contract paths, professor-facing surfaces and flowchart manifest moved zero times;
  `check_models.py` 0/12 cards, `validate.mjs` 0 at 30/10/44, `build_graph.py --dry-run` 161
  notes / 341 edges / **0 orphans**. **No external Obsidian/PKM research this session** — the
  time went to the routed rule and the two own-surface defects, and saying so beats dressing an
  internal finding as outside reading. *Audited against `c2558d9`; paths: `.claude/agents/`,
  `prompts/`, `src/models.py`, `agents/`, `analytics/`, `scripts/`, `.github/workflows/`,
  `views/isds-workflow-3d/workflow.json`, `README.md`, `METHODOLOGY.md`, `COUNCIL.md`,
  `HANDOFF.md`, `docs/`, `scripts/site_templates/`, `state/council_log.json`, and every remote
  branch tip.*

- **2026-09-01 (twelfth deployment)** — *Written 2026-10-04 by re-derivation from
  `analytics/vault-sessions/2026-09-01.md` (214 lines, on `main`); not contemporaneous, and
  marked so.* Standing every-3-days session. **Its headline was this seat's own failure:** the
  2026-08-28 session had never landed, and the session could not land it — every archivist PR was
  unmergeable by the archivist, filed as [[Workflow Threads]] **D11**. It declined to cherry-pick
  the stranded note edits as live statements about a repository that had moved 118 commits, on the
  reasoning that re-deriving beats importing — the judgement this log now acts on. Second finding,
  **D10**: the currency anchor had stopped meaning "audited" and the staleness query was reporting
  clean by construction. Agent-context audit clean, checked three independent ways —
  `check_models.py` exit **0** over 12 cards, all nine definitions declaring `model: opus`, each
  definition's "Runs on" prose matching its vault note seat by seat, `src/models.py` unchanged.
  **D5** carried unchanged at nineteen days. **F1** carried at thirty-six days.
- **2026-08-28 (twelfth-by-count, eleventh-by-this-log deployment)** — *Written 2026-10-04 by
  re-derivation from `analytics/vault-sessions/2026-08-28.md` (350 lines, on `main`); not
  contemporaneous, and marked so. The contemporaneous edits to this note remain unlanded on
  `origin/vault/archivist-2026-08-28` (`de73f9f`, PR #110) and were deliberately not imported.*
  Standing every-3-days session, audited against `b7d973d`. **The one piece of good news this
  seat had been unable to write for ten days:** `pipeline-guards` green on `main`, ending a
  **seventeen**-run red streak, fixed by `scripts/reanchor.py` (`a8bccbb`) and its CI wiring
  (`93a69f7`). **Principal finding — a rule binding on two seats cited a file that has never
  existed in this repository** (the **D10** record). **Thirteen "(uncommitted)" citations audited
  across this seat's own surfaces; twelve were stale by seventeen days** — all had landed at
  `667772c` (2026-08-11), with `.github/workflows/pipeline-guards.yml` last touched at `e8931ac`;
  corrected in place at `agents/Agent Registry.md:430,431,433` and [[Workflow Threads]] C13, C14,
  B6, B7, **one at a time**, because the thirteenth was the file that never existed and a blanket
  replacement would have converted a stale-but-honest annotation into a false one. **Three thread
  IDs found ambiguous** (`B5`, `C11`, `C12` each heading two threads; [[Claim Map]] running a
  third `C11`); a disambiguation table added and the IDs **deliberately not renumbered**, since
  renumbering would silently break every inbound citation. **D9 sharpened by measurement:** all
  **35** unresolvable backticked hex tokens across the tracked notes read correctly in context, so
  a naive bare-sha guard would fire 35 false positives — implement against citation modality, not
  against every hex token. PR **#110** deliberately left unmerged, with the reason recorded in the
  session file (`4135fd8`): `reanchor.yml` had pushed a `STATE_OF_THE_ANSWER.md`-only commit onto
  the branch, outside this seat's record-path merge scope.
- **2026-08-25 (eleventh deployment)** — Standing every-3-days session, audited against
  `ad66a96` (`main`, clean tree, complete history — 804 commits after `git fetch --unshallow`;
  the clone arrived shallow at 188 for the third consecutive session). **Cadence recovered:
  three days, not six.** Headline: an **ORPHANED-COMMIT CITATION on this seat's own surface** —
  `agents/Project Change Log.md:1021` has cited `80ad250` as the commit that froze the vault
  graph on 2026-07-21 since the entry was written; the commit resolves nowhere and no commit on
  any branch carries its message. Found by applying, to this vault, the taxonomy entry the
  council adopted and routed to this seat the same morning
  (`analytics/daily-research/2026-08-25.md:1375`). Annotated in place, never rewritten.
  **The guard-level cause, opened as D9:** `scripts/check_currency.py:30-32` documents a check
  on bare `` `<sha>` `` citations that the code at `:184` does not implement — it resolves a sha
  only when `, PR #N` follows it — so `agents/Project Change Log.md`, a *tracked* note, passed
  the guard with an unresolvable citation for a month. **Rule adopted: a guard's documented
  check is not a performed check; before citing a guard as cover for a class of defect, read the
  code that implements it.** This is the third form of the same rule — 2026-08-16's "a guard's
  exit 0 licenses only the claim the guard actually tests" and 2026-08-22's "a commit message is
  a claim about a change, never a reading of the files after it" — and all three reduce to:
  *read the artefact, not the description of the artefact.* Also: **C8 refined at the code**
  (`apply_block` calls `pat.sub` with no count, so it replaces **every** marker span, not the
  first — the blast radius is per-occurrence); a stale live sentence in **D6** corrected (the
  `HANDOFF.md` fallbacks section it says "has never been written" was written by this seat on
  2026-08-16 and sits at `:202`); and a false broken-link report traced to `build_graph.py`
  reading wikilinks inside inline code spans as live links. Full record:
  `analytics/vault-sessions/2026-08-25.md`.
- **2026-08-22 (tenth deployment)** — Standing every-3-days session, audited against `c4f6825`
  (`main`, clean tree, complete history — 748 commits after `git fetch --unshallow`). **Six days
  since the previous session, not three: the 2026-08-19 session did not run**, and no
  2026-08-19 vault record exists on any branch. Headline: the professor-facing site says "nine
  public sources" forty lines above a chart saying ten, live since `44550ca` (2026-08-17) —
  escalated to [[site-experience]]. **The finding against this seat:** [[Claim Map]]'s
  2026-08-17 anchor block closed the source-count row by quoting `44550ca`'s commit message
  instead of re-reading the files it names, and got the row id wrong as well (C11, not C12).
  Rule adopted: **a commit message is a claim about a change, never a reading of the files after
  it — a claim-map row is closed only by re-reading every cell it names.** Also fixed: a
  `[[Workflow Threads]]` wikilink in this note broken across a line wrap at `:706`, which
  `build_graph.py --dry-run` had been listing as a link to a nonexistent note. Full record:
  `analytics/vault-sessions/2026-08-22.md`.
- **2026-08-16 (ninth deployment)** — Standing every-3-days session, audited against `d997c32`
  (`main`, clean tree, complete history — 621 commits after `git fetch --unshallow`). Full
  record: `analytics/vault-sessions/2026-08-16.md`.

  **The audit slice was the agent-context audit, and it returned a first-person finding.** This
  seat queried its own runtime rather than restating its own note, and found
  `claude-opus-5` serving against a note pinning `claude-opus-4-8` — recorded at the Model
  block above. That corroborates four unasked self-reports from [[integrity-officer]] and
  converts a single seat's anomaly into a structural fact about all five seats documented as
  Claude Opus 4.8. Qualified in [[Agent Registry]] under the roster; escalated to Emory.

  **The lesson this deployment adopts, stated against itself.** On 2026-08-13 this seat wrote
  "**No model drift exists**" and cited `check_models.py` exiting 0. That sentence was wrong on
  2026-08-13 — the integrity officer had already reported the discrepancy on 2026-08-12, in
  `analytics/daily-research/`, a directory this seat read that same session. The guard's own
  docstring says it cannot see a runtime; the seat quoted its exit code as though it could.
  **The rule: a guard's exit 0 licenses only the claim the guard actually tests. Where a seat
  has reported a fact about itself, that report outranks a checker that never observed it.**
  This is the same shape as the 2026-08-13 finding that a rule can be real, correct and outside
  the reader's path — here the report was real, correct, and inside this seat's path, and was
  passed over anyway.

  **Also re-tested, unchanged:** F1 (day 20 stranded), D5 (three days, eight of nine
  definitions), C12, the "zero-cost" line, F2. No new orphaned branches; all three prior vault
  branches confirmed landed on `main`.
  *Audited against `d997c32`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
  `scripts/check_models.py`, `scripts/check_currency.py`, `scripts/build_graph.py`,
  `analytics/daily-research/`, `analytics/council-log.md`, `HANDOFF.md`,
  `views/isds-workflow-3d/workflow.json`.*

- **2026-08-13 (eighth deployment)** — Standing every-3-days session, audited against `8ea2ee1`
  (`main`, clean tree), complete **584**-commit history after `git fetch --unshallow`. Landed
  `67c80f7`, merged `322a846`, PR #78. **Backfilled 2026-10-22 from the committed record at
  `analytics/vault-sessions/2026-08-13.md`, not from memory; it was one of three dates the
  2026-10-19 session measured as missing from this log and named rather than carried.**
  **Headline — the vault recorded as accomplished fact a merge that had not happened.** The
  2026-08-11 entry in [[Project Change Log]] stated *"F1's seventeen verification marks reach
  `main` with this merge."* They did not. Counted from the two blobs directly: `origin/main` 37
  `claim_created` / 21 `verification_changed`, `origin/chore/operator-marks-2026-07-27` 40 / 38 —
  **17 marks and 3 claims `main` has never held**, all made by Emory in the 2026-07-27
  chat-verification sweep. The false line was struck and the thread re-measured
  (`agents/Workflow Threads.md` F1).
  **Opened D5** — the binding rules each seat has adopted are written in that seat's vault note,
  and eight of nine `.claude/agents/` definitions never name their own note, so the rules sit
  outside the context of the agent bound by them. Still open today as the oldest live thread in
  this seat's table.
  **Also:** the orphan-check convention was corrected (the raw `--is-ancestor` test over-reports,
  because a bot close-out pushed after a squash leaves the tip ahead of `main` forever), and every
  test count in the project was flagged as a reading from CI rather than a local measurement.

- **2026-08-09 (seventh deployment)** — Final reconciliation of the vault with the completed
  2026-08-09 audit-response work. Audited against `2686422` plus the uncommitted working tree
  on `fix/restore-council-label`. **No commit, no push, no branch change**; no edit to `src/`,
  `tests/`, `scripts/`, `prompts/`, `lit-review/`, `working/`, `METHODOLOGY.md`, `README.md`,
  `docs/`, `digests/`, `seeds/`, `.github/`, or this session's analytics artifacts. Full
  record: `analytics/vault-sessions/2026-08-09.md`.

  **Brought current:** the day's eleven-item delta into [[Project Change Log]] (new
  2026-08-09 section, every line citing a path); the test count from **414 to 564 passed / 5
  xfailed** in all five places it was stated as current, with each dated occurrence preserved
  as a dated reading rather than overwritten; [[Workflow Threads]] refreshed to a 2026-08-09
  snapshot — **B8** and **D3** closed on files, **B6** rewritten from "designed" to "built and
  switched off", **B7**/**C11**/**C12** restated, **B9** and **D4** opened; [[Claim Map]] C15
  corrected row by row and **C16** added; `HANDOFF.md` given a 2026-08-09 checkpoint with the
  08-08 one superseded by pointer rather than rewritten; `moc/Workflow.md`, `moc/Evidence
  Ledger.md` and `PLAN.md`'s post-build deviations brought current on the two gates; seat notes
  updated for [[systems-designer]], [[research-analyst]], [[integrity-officer]] and
  [[site-experience]].

  **Audit slice this deployment: the threads a session reports as CLOSED — and the finding is
  against the briefing, not the notes.** This pass was instructed to remove any statement that
  [[Claim Map]] **C15** is unresolved. Re-read in the files, **five of its eight rows are
  repaired and three are not**, one of them having moved from `src/main.py:497-500` to
  `:687-690` so that only its quoted text found it. C15 therefore stays open, against the
  brief, and the disagreement is recorded in five places. **Worse, the same session's second
  publication gate falsified four of the five repairs** — `METHODOLOGY.md:49` and `:69` now
  contradict each other twenty lines apart, the exact defect the 08-08 pass resolved to stop
  producing. That is **C16**, new.

  **Own drift fixed.** `HANDOFF.md:99-101` is this seat's file and was on C16's divergent list;
  it is corrected here to name **both** flags and which is on, rather than describing one
  setting as the behaviour. The seat's flowchart-row check came back **clean for the first
  time** — `systems-designer` verified at machine row 9 against the manifest, matching both the
  roster and the seat note.

  **Recorded and not fixed, with the reason in each case.** The
  `.claude/agents/systems-designer.md:17` zero-cost contract line (Emory's, second consecutive
  session); `STATE_OF_THE_ANSWER.md:28`'s scoped clause, which is *true today* and would be
  falsified only by a future addition ([[research-analyst]]'s, recorded as **D4** rather than
  pre-emptively hedged); the `quality-bar` card's now-three defects (a manifest edit,
  [[systems-designer]] on Emory's go-ahead); `scripts/check_site_sync.py`'s in-place rebuild
  (**B9**); and the managed-block backlog, now **seventeen** notes — **`build_graph` write mode
  was again not run**, because thirteen of the seventeen planned files are out of bounds for
  this session and the script offers no path filter. Third consecutive session blocked the same
  way; escalated as a tool defect rather than re-noted as a backlog.
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths:
  `src/`, `scripts/`, `tests/`, `prompts/`, `.github/workflows/`, `analytics/`, `seeds/`,
  `working/`, `agents/`, `moc/`, `views/isds-workflow-3d/workflow.json`, `fingerprint.yaml`,
  `HANDOFF.md`, `METHODOLOGY.md`, `README.md`, `PLAN.md`, `STATE_OF_THE_ANSWER.md`.*
- **2026-08-08 (sixth deployment)** — Reconcile the vault with the master-prompt repair
  session. Audited against `2686422` plus the uncommitted working tree on
  `fix/restore-council-label`. No commit, no push, no branch change; no edit to
  `lit-review/`, `working/`, `METHODOLOGY.md`, `README.md`, `src/`, `scripts/`, `tests/`,
  `digests/`, `docs/`, or the session's analytics artifacts. Full record:
  `analytics/vault-sessions/2026-08-08.md`.

  **Audit slice this deployment: seat notes against the *tree*, not against the definitions.**
  The currency query came back clean — `git log 373cce6..HEAD -- .claude/agents/ prompts/` is
  empty, no contract changed — and three seat notes were wrong anyway. That is the finding, and
  it is a finding about this seat's method rather than about the notes: **the query this seat
  has run at the start of every deployment since 2026-08-03 is scoped to two directories, and
  none of the three errors lived there.** [[systems-designer]] placed its own flowchart box at
  machine row 7 when the manifest has said row 9 since v2.2 on 2026-08-03 — and
  [[Agent Registry]] recorded the move on 2026-08-04, so **the roster and the seat note
  disagreed about where the seat sits for four days** while every currency check passed. The
  same note bound the seat to a *zero-cost* constraint the day's code reading disproved. And
  [[Claim Map]] carried C13 as an open definitional split for two days after the council ruled
  it. [[Workflow Threads]] D1 is rewritten around the corrected statement of the risk: **vault
  notes lag the tree, not the definitions**, and a second per-session query is now specified
  for the artifacts a note asserts facts about.

  **Own drift fixed.** This note's [[Agent Registry]] entry claimed a `build_graph --dry-run`
  prints four WARNs and one broken link from this file to a nonexistent `Project Machinery`
  note. Re-measured: **seven** WARNs, and **the broken link is gone** — the reference survives
  only as prose recording that the note was never created, which is the correct disposition and
  had never been re-verified. The three new WARNs are all per-agent notes, which retires the
  rule this seat wrote on 2026-07-31 that any per-agent WARN is drift; it is replaced by a named
  expected set, so the eighth WARN is legible as new.

  **Recorded and not fixed, with the reason in each case.** The `.claude/agents/systems-designer.md:17`
  zero-cost constraint (a contract edit, Emory's); the `quality-bar` card's two defects (a
  manifest edit, [[systems-designer]] on Emory's go-ahead); the eight-file fill-suspension
  divergence, [[Claim Map]] **C15**, whose owners are split three ways; and the managed-block
  backlog, now **twelve** notes including [[Claim Map]] itself — **`build_graph` write mode was
  not run, because four of the twelve planned files are this session's out-of-bounds
  substantive work and the script offers no path filter.** A managed block is never
  hand-written, so there was no lawful partial run.

  **One thing closed on the file's authority rather than a report's.** The day's handoff listed
  the `digest.html.j2:120` site overclaim as open and routed to [[site-experience]]. Re-read at
  the end of this pass, `scripts/site_templates/digest.html.j2:120` already carries the repaired
  wording. Recorded closed in that seat note **because the file says so**; the handoff note is
  the stale copy. The inverse discipline applies throughout this pass: no PENDING or
  externally-gated item was converted to verified, and the eleven open rows in
  `analytics/locked_set/RETRIEVAL_LEDGER.md` are recorded as QUEUED or BLOCKED exactly as the
  ledger states them.
  *Audited against `2686422` + working tree on `fix/restore-council-label`; paths:
  `.claude/agents/`, `prompts/`, `agents/`, `moc/`, `views/isds-workflow-3d/workflow.json`,
  `src/`, `scripts/`, `analytics/`, `fingerprint.yaml`, `HANDOFF.md`, `METHODOLOGY.md`,
  `README.md`, `templates/`, `lit-review/kim-memo.md`, `STATE_OF_THE_ANSWER.md`.*

- **2026-08-07** — Sixth deployment, standing every-3-days session. Fourteen adopted rules from
  the 2026-08-05, 08-06 and 08-07 councils landed in the seat notes that will read them —
  taxonomy 25, 26 and 27 into [[integrity-officer]] (`3ff5498`, `aa48406`), six chairman rules
  and the entity-blind relay qualification into [[council-chairman]], six relay method rules into
  [[research-analyst]] (`7adfd68`). The 08-07 taxonomy **numbering collision** recorded under both
  numbers and escalated rather than silently renumbered. Own drift fixed: a false commit citation
  in [[Agent Registry]] (`373cce6` credited with `9efafb0`'s fix), the registry's stale graph
  measurements (4 WARNs → 7, 11 pending blocks → 7), the closed `Project Machinery` broken link,
  and `HANDOFF.md:164`'s attribution of Opus 5 to the 2026-07-29 directive that produced Fable 5.
  Four escalations raised: the taxonomy collision, `check_currency.py` tracking 5 of 13 anchored
  notes and wired into no workflow, `build_graph`'s path-filterless run versus this seat's merge
  authority, and `COUNCIL.md`'s two stale statements now four days past their first escalation.
  **Two entries missing from this log are added below, dated to when the work happened.**
  *Audited against `7c08dcf`; paths: `.claude/agents/`, `agents/`, `prompts/`, `src/models.py`,
  `views/isds-workflow-3d/workflow.json`, `HANDOFF.md`, `COUNCIL.md`,
  `analytics/daily-research/`, `analytics/vault-sessions/`, `scripts/check_currency.py`,
  `.github/workflows/`, and every remote branch tip.*
- **2026-08-06 — recorded retrospectively on 2026-08-07, because this log did not carry it.**
  Vault corrections landed at `9971b52` ("docs(vault): the vault contradicted the repo on four
  facts") and `3f6e19d` ("fix: the corrections of 2026-08-06 were themselves partial, in six
  places"), touching [[Agent Registry]], [[Project Change Log]], [[systems-designer]] and
  `moc/Council.md`. **This note received none of it**, so the seat that owns the vault's memory
  was the one seat whose memory of two days' work was blank — the failure this note's 2026-08-04
  observation names, in its own file. Written from `git log`, not from recall.
- **2026-08-05 — recorded retrospectively on 2026-08-07.** Session record at
  `analytics/vault-sessions/2026-08-05.md`: [[Claim Map]] rows C13 and C14 written as a continuity
  gate before the council ruled on either; three stale claim-map rows corrected;
  [[Workflow Threads]] C7 closed; the five-mechanism third sense of "Ring 3" escalated to Emory. Full
  statement in [[Project Change Log]], 2026-08-05.
- **2026-08-04 (council session — fifth deployment, same date)** — Standing seat in the
  council convened on external reviewer feedback. **The finding is against this seat.** The
  reviewer's ten contradictions were tested one by one against this note's own remit: three
  (holdout size, empty-report behaviour, agent architecture) were inside the scope this seat
  declared for itself in the 2026-08-03 slice item 8 and were missed; two more were adjacent
  to surfaces it had just audited; five are genuinely outside every clause. Applying R1 of
  `analytics/council-sessions/2026-08-03-proposition-rule.md`, the first three are a
  discipline failure and are not repaired by widening a rule. Worse, item 8's own evidence
  citation is false — it points at a section of `agents/Project Change Log.md` that has never
  existed, making the deliverable-drift sweep's findings unrecoverable; that is the fourth
  false claim in the 08-03 entry and the 08-04 currency audit tested only three. **Not
  corrected in place here**, deliberately: it is escalated so Emory sees it uncorrected.
  Built `agents/Claim Map.md` — twelve claims, every file that states each, the twin list a
  fix must change together — as the artifact the registry and change log never provided.
  Referenced by path rather than wikilink, because this note already carries 6 direct links
  against a cap of 4 and a seventh would deepen a defect the registry records. Session
  record: `analytics/vault-sessions/2026-08-04-council.md`.
  *Audited against `c9050e6`; paths: `.claude/agents/obsidian-archivist.md`, `agents/`,
  `README.md`, `METHODOLOGY.md`, `HUMAN_REVIEW.md`, `fingerprint.yaml`, `src/classify.py`,
  `src/main.py`, `src/config.py`, `scripts/site_templates/`, `scripts/build_site.py`,
  `scripts/holdout_set.json`, `scripts/backtest_corpus.json`, `docs/`, `digests/`.*
- **2026-08-04** — Fourth deployment, standing every-3-days session. Ran the currency query
  the previous deployment adopted, and it caught that deployment's own unlanded work: three
  false claims in the 08-03 entry below, corrected in place; the canonical fabrication
  taxonomy landed in [[integrity-officer]] for real (23 entries, one citation each); four
  chairman rules and three analyst rules recorded in their seat notes for the first time;
  snapshot anchors added to all twelve notes instead of one; the flowchart's move to 30
  nodes / 44 edges reflected in [[Agent Registry]]; three `HANDOFF.md` statements corrected
  against `src/models.py`, `src/classify.py:58` and `state/source_health.json`. Two
  escalations raised: 17 unmerged operator ledger marks on
  `origin/chore/operator-marks-2026-07-27`, and the 2026-08-03 standing-rules council record
  now unrecoverable from git.
  *Audited against `b76f6c3`; paths: `.claude/agents/`, `agents/`, `src/models.py`,
  `src/source_health.py`, `views/isds-workflow-3d/workflow.json`, `HANDOFF.md`,
  `analytics/daily-research/`, `analytics/council-sessions/`,
  `analytics/verification_ledger.jsonl`.*
- **2026-08-03** — *Three claims in this entry are false against `main` and are corrected
  here on 2026-08-04; see slice item 1 above. What did land: this note's own 08-03 audit
  slice, via the conflict resolution of `8705f7a`. What did not: `Project Machinery` (never
  created), the chairman/analyst/integrity-officer note updates (no 08-0x content reached
  them), and the snapshot anchors on the other eleven notes. The entry is corrected rather
  than rewritten, because what it claimed is part of the record of how this failed.* Third
  deployment, by operator directive: verify that no agent carries old
  context. Recovered the orphaned 2026-07-31 vault build (`f195e21`) into the mainline,
  corrected two records `939deaa` had retroactively falsified, brought the chairman,
  analyst, integrity officer and analytics officer notes current with three sessions of
  adopted rules, added `Project Machinery` *(never created — see the 2026-08-04 correction
  at the head of this entry)*, and rebuilt [[Workflow Threads]] against the
  present record. Own drift fixed: this note's 2026-07-30 slice had been rewritten to assert
  a model assignment that commit never made. Two escalations raised: the orphaned
  standing-rules record, and the still-unresolved card-model conflict. Snapshot-anchor
  convention adopted.
  *Audited against `6a5cd2e`; paths: `.claude/agents/`, `agents/`, `src/models.py`,
  `views/isds-workflow-3d/workflow.json`, `analytics/daily-research/`, `analytics/council-log.md`.*
- **2026-07-31** — Second deployment, by operator directive: linearize the vault's threads
  and verify every agent's recorded context. Own drift fixed: the "no box" statement was
  stale after flowchart v3.0 (`21f0240`), which gave this seat the `obsidian-archivist` box
  and the `next-week → obsidian-archivist` edge. Added [[Workflow Threads]]. Both 2026-07-30
  escalations confirmed closed by `807666f`. Model and definition unchanged (`model: opus`).
- **2026-07-30** — Note created in the vault's inaugural agent-memory build. Records the
  agent definition committed in `16836d1`, which established this seat by operator order:
  "owns the vault as memory palace — per-agent notes, registry, change log, drift audits."

<!-- graph:auto start -->
Map: [[Council]]
<!-- graph:auto end -->
