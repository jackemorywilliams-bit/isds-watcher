# Research-analyst memo — 2026-12-16

**Seat:** `research-analyst`, convened by the chairman for the scheduled cloud sitting of 2026-12-16.
**Model conformance is unattestable and is stated rather than assumed:** the seat definition carries a model
alias, not a pinned identifier, so no version is asserted of this seat.

**Scope note.** Everything below was written to `analytics/` only. Nothing was committed, nothing was
staged, no request file was written under `analytics/fetch-requests/`, and no transport was performed.

---

## 0. Procedural caveats, stated before any finding

**0.1 Instrument status, as the chairman probed it, adopted and not re-derived.** Direct egress dead at the
proxy gateway on neutral controls; the fetch service dead at name resolution on the same control; WebSearch
alive. Under the standing tool-status-as-source-state rule **neither refusal is information about any ISDS
resource** and nothing in this memo treats either as such.

**0.2 The clone is FULL this session, and that is the enabling condition for Part 1 — not a discovery.**
`git rev-parse --is-shallow-repository` returns `false`, `.git/shallow` is absent, and **3,302 commits** are
reachable from HEAD. The chairman's own screen of his own premise is **correct and I confirm it**:
`analytics/insights.jsonl:148` (2026-09-07) already holds both the hazard and the cure in terms that leave
nothing for today to find — *"run git rev-parse --is-shallow-repository before any history-derived count and
unshallow if true, or state the count as 'over the N commits this clone holds from <TIP>' and never as
'committed' or 'ever'."* Today's contribution is that the cure was **executed**, not that it was found. I
hold the chairman to the narrower claim he himself proposed and I add nothing to it.

**0.3 One leg of Part 1 is NOT reproducible in this session, and I say so rather than assert it.**
`insights.jsonl:377` records that on the shallow clone `git merge-tree --write-tree --name-only origin/main
refs/pull/332/head` returned **no** conflicted files. I cannot reproduce that: the clone is full and the
command now exits 1. That leg rests on the 2026-12-09 record's own attestation and I neither confirm nor
contradict it. It is also, as set out at 1(a) below, the **one part of :377 claim (3) that survives**.

---

## 1. Adjudicating the chairman's four measurements

### 1(a) `insights.jsonl:377` claim (3): the refutation HOLDS, and it is wider than the chairman claimed

**Every figure the chairman put to me reproduces.**

- `git rev-list --max-parents=0 origin/main` returns **exactly one** commit:
  `0460699ea33c1d7550dd421083ce91ed31b41d93`, *"chore: project scaffold, deps, gitignore (seeds excluded)"*,
  authored 2026-06-08 18:36:18 -0400. That is **the very commit :377 names as #332's foreign root.**
- `git merge-base --is-ancestor 0460699e origin/main` exits 0.
- `git rev-list --max-parents=0 refs/pr/332` returns **the same single commit**, `0460699e`.
- `git merge-base origin/main refs/pr/332` returns `26d142bedfeb0ac1447a2fe925c20626e2016d57`
  (2026-11-11 12:16:54 +0000, `github-actions[bot]`, *"chore: daily-update sent marker [skip ci]"*).
- `git rev-list --left-right --count origin/main...refs/pr/332` = **624 / 2**. #332 is two commits ahead of a
  shared base, not an orphan of a replaced history.

**And the thing the chairman offered only as "corroborating" is in fact decisive, which I establish by a test
he did not run.** He noted that the 12-09 entry's quartet (`24902e16 / a45ba73e / 5be24165 / c8ea27fb`) and
this session's opening shallow quartet (`8e51e72d / 2caca41f / c0e19cfb / d59b219e`) are *different* quartets.
I resolved all eight against the full object store and read each one's parent field. **All eight exist and all
eight have parents:**

| claimed "root" | quartet | date | parents |
|---|---|---|---|
| `24902e16` | 12-09 | 2026-11-29 | `4ec5314a` |
| `a45ba73e` | 12-09 | 2026-11-28 | `2c6a0676` |
| `5be24165` | 12-09 | 2026-11-27 | `041df9f0` |
| `c8ea27fb` | 12-09 | 2026-11-27 | `42fe794a` |
| `8e51e72d` | 12-16 open | 2026-12-10 | `0f342d2b` |
| `2caca41f` | 12-16 open | 2026-12-09 | `b7c4bb40` |
| `c0e19cfb` | 12-16 open | 2026-12-08 | `ed002ba6` |
| `d59b219e` | 12-16 open | 2026-12-08 | `8d17f310 2c96079b` |

A root commit is by definition a commit with no parent. **Not one of these eight is a root commit.** They are
shallow-boundary grafts, and the proof is mechanical rather than inferential: the quartets are not merely
different from each other, they are **not roots at all**, and their dates (2026-11-27 to 11-29, and 2026-12-08
to 12-10) sit exactly where a ~135-commit graft boundary would fall on each of the two sitting dates.

**What is refuted, stated precisely.** The chairman claims the *reason* and the *prescribed cure* of :377
claim (3) are refuted and does not claim #332 merges cleanly. **I rule that he has understated his own case in
one respect and correctly bounded it in another:**

1. **REFUTED — "#332 IS AN ORPHAN OF A REPLACED HISTORY."** False. One shared root, one merge-base.
2. **REFUTED — "`git merge-base origin/main refs/pull/332/head` returns NOTHING."** False on the full clone;
   it returns `26d142be`.
3. **REFUTED — "origin/main has FOUR root commits … and #332 has ONE that is not among them."** False twice
   over: main has one root, and the named foreign root *is* it.
4. **REFUTED — "THE CURE IS A CHERRY-PICK OR FILE-LEVEL EXTRACTION, NOT A MERGE."** The stated ground for
   this prescription has collapsed. A merge base exists, so a merge is available in principle. I do **not**
   say the merge is clean; see 1(b).
5. **REFUTED, AND THE CHAIRMAN DID NOT CLAIM THIS — the stranded-content premise.** :377 states *"WHAT IS
   STRANDED IS REAL CONTENT: head 688c67a9 is the 2026-11-11 ADDENDUM, and analytics/daily-research/
   2026-11-11.md on main contains ZERO occurrences of 'ADDENDUM'."* **The content was already on main, byte
   for byte, twenty-seven days before that sentence was written.** `git rev-parse` returns the identical blob
   `93299bb8e96d819a70a1cba7d2add342bf293592` for `origin/main:analytics/daily-research/2026-11-11.md` and for
   `refs/pr/332:analytics/daily-research/2026-11-11.md`; `git diff origin/main refs/pr/332 --
   analytics/daily-research/2026-11-11.md` is empty; and the blob reached main at `f8c8338b` (2026-11-12),
   whose own subject reads *"stranded-record sweep in two limbs; 5,652 bytes of the 11-11 record rescued
   byte-exact; PR #332 escalated not merged"*. I re-ran this **at main's tip as of 2026-12-09**
   (`d2165802`, the first commit after the entry's date): the blob there is already `93299bb8`.
6. **HOW THE ERROR WAS PRODUCED, which is the part worth carrying forward.** `grep -c "ADDENDUM"` on main's
   11-11 record returns **0**. `grep -c -i "addendum"` returns **6** — five `addendum`, one `Addendum`.
   **:377's zero is a true count of a case-sensitive string standing in for a case-insensitive proposition.**
   The screen was not vacuous and the number was not wrong; the *predicate* did not match the sentence it was
   asked to test. This is step 2 of the carrying-span rule firing in reverse: the rule says a zero is not a
   verdict and directs trying a synonym on a descriptive word, and a **case variant** is the cheapest synonym
   there is. The failure class — case sensitivity — is heavily prior art in this ledger (`case-sensitive` 7
   lines, `case-insensitive` 26, control `zero` 164), so I propose this as a **correction to :377**, not as a
   new insight class.

**What SURVIVES of :377.** Claims (1) and (2) are untouched by anything I measured — I did not test them.
Within claim (3), the sentence *"merge-tree returned NO conflicted files for #332 while GitHub reported
dirty, and that silence is the ABSENCE OF A MERGE BASE, not a clean state"* survives **as a warning** and is
the entry's most useful line: the diagnosis that silence from `merge-tree` is not a clean state was right, and
it is exactly why the 12-09 sitting did not merge. What does not survive is the **cause** it attributed the
silence to. On a shallow clone with a grafted boundary there is no reachable base; the correct statement is
*"the base is not in this clone"*, not *"there is no base"*. **Absence in a clone is not absence in a
repository** — the same distinction this project applies to sources, applied to its own object store.

**And one escalation correction.** Yesterday's §5.7(1)(ii) carried :377's reasoning forward to the operator —
*"#332 shares no root commit with `main`"*, *"`main` has three roots"*, *"no merge can land it"*. That
paragraph is wrong in each of those three limbs. It also says the finding *"contradict[s] `agents/Workflow
Threads.md`'s D36 entry, which says it 'merges today.'"* **The contradiction dissolves in D36's favour on the
root-commit point**; whether #332 *merges* is settled at 1(b), not here.

### 1(b) #332's real merge state: five conflicts, and all five are the same one line

`git merge-tree --write-tree --name-only origin/main refs/pr/332` exits **1** and names five files —
`STATE_OF_THE_ANSWER.md` and the four `agents/` notes — exactly as the chairman measured. The merged tree is
`9aa699c02c835a35c790e11328eacc3e8917ee30`.

**I then read the tree, which the chairman did not, and the result sharpens his point into something
actionable.** Each of the five files carries **exactly one** conflict hunk, and in all five the hunk is
nothing but the machine-owned currency anchor. In `STATE_OF_THE_ANSWER.md` the whole of it is:

```
<<<<<<< origin/main
**Currency anchor.** *Audited against `9f425f5e`.* This line is the note's machine-owned currency anchor: ...
=======
**Currency anchor.** *Audited against `688c67a9`.* This line is the note's machine-owned currency anchor: ...
>>>>>>> refs/pr/332
```

and the four `agents/` notes carry the identical pair of shas in the identical sentence. **#332's conflict
rate against the `Currency anchor` line is 5 of 5 — one hundred per cent** — against the archivist's measured
**46 of 117 (39%)** across the whole open-branch population. The archivist's cause is this council's own
`scripts/reanchor.py`, which *"manufactures five conflicts per open branch per landing, in five files whose
content it does not read"*; #332 is the pure case, where the manufactured conflicts are **the only**
conflicts.

**What the five conflicts license.** They license the statement that **a `git merge` of #332 into `main`
would stop**, and nothing more. They do **not** license "the content is stranded" (it is not — see 1(a)(5)),
they do **not** license a cherry-pick prescription, and they do **not** license any statement about what
GitHub would report. **They also do not license a transport decision in #332's case**, because #332 adds no
file: its diff against `26d142be` is five modifications and one more modification
(`analytics/daily-research/2026-11-11.md`) which is already byte-identical on main. **#332 therefore has
nothing left to transport and nothing left to rescue.** Its correct disposition, on everything I measured, is
**close it** — which is a judgement for the operator, not for me, and I name it as such.

**On `mergeable`.** I polled nothing and publish no figure. The chairman's `null`/`unknown` on all seven is
his measurement, correctly read as *not-yet-computed* per the method note at `insights.jsonl:377` (the
citation the 12-15 record corrected from `:378`, and the correction is right: line 378 is the ring-3 predicate
entry).

### 1(c) `lookback_days = 45`: the stated reason for the MEDIUM is DISCHARGED, and the unchecked leg holds

**First, two small precision points on the brief itself.** The entry at issue is `analytics/insights.jsonl`
**line 382**, not the last line; line 383 is the `relevance_score` entry. And two of the four timestamps are
mixed: `750e5808`'s **author** date is 2026-08-17 19:26:53 -0400 while 19:35:09 is its **committer** date, and
`2231f617` is authored 2026-09-10 20:34:33 -0400 = 2026-09-11 00:34:33 UTC. Neither error touches the
identity of any commit and neither is material; I record them because every other figure in the brief is
exact.

**The measurement reproduces.** `git log --follow -- src/source_recovery.py` returns four commits —
`b46b17af` (created), `750e5808`, `5453b6a9`, `2231f617` — and `lookback_days: int = 45` is present at all
four (at lines 74, 86, 89 and 95 respectively).

**The stated reason for the MEDIUM is discharged in terms.** :382's confidence field gives exactly one
ground: *"CANNOT be verified from this SHALLOW CLONE, in which src/source_recovery.py has one commit whose
diff shows the file created from nothing at the clone boundary."* That proposition is now false of this
clone. **The ground is gone.**

**And I ran a stronger test than presence-at-four-commits, because presence does not exclude a round trip.**
A value edited away and edited back leaves the string count unchanged, so `git log -S` cannot see it.
`git log --all -G "lookback_days: int = " -- '*.py'` — which fires on **any diff line containing the
assignment**, over **every ref**, not just main — returns **exactly one commit**: `b46b17af`, the creation.
Positive control through the identical predicate in the identical invocation: `git log --all -G
"lookback_days" -- '*.py'` returns **2**. So the zero-beyond-creation is a real zero, and the assignment line
has **never once been edited anywhere in this repository's recorded history.**

**The leg the chairman did not check — every digest carrying a recovery block post-dates 2026-08-17 — HOLDS,
and I checked the thing that would have broken it.** Seven digest `meta.json` files carry a recovery block:
**2026-09-14, 09-21, 09-28, 10-12, 10-19, 12-01 and 12-15**. The earliest, 2026-09-14, post-dates
`b46b17af` by **four weeks**. The nine digests dated between 2026-08-03 and 2026-09-07 carry no recovery
block, which is the expected reading — recovery did not fire, so no constant executed. **And the survivorship
check that this leg actually needs:** `git log --all --diff-filter=A -- 'digests/*/meta.json'` yields **29**
distinct paths ever added across every ref, and the working tree holds **29**. **No digest `meta.json` has
ever been deleted**, so the seven are the whole population and not a survivor sample.

**Ruling.** The ground stated for the MEDIUM is discharged and the rating should move up. **I do not propose
HIGH without naming what remains**, and one thing does: git sees committed code, not the bytes a runner
executed. A run from a working tree carrying an uncommitted edit is invisible to every test above. That
residual is small — the digests land through `github-actions[bot]` commits from a checkout — but it is not
zero, and a confidence field that says "verified across the whole history" without it would overclaim.
**The honest upgraded form is: HIGH on the constant having been 45 in every committed state of this
repository, with the run-time residual named.**

### 1(d) Both of the chairman's own self-rulings are CONFIRMED — and screening the first properly turned up a fact neither of us was looking for

**First ruling — the `meta.json` divergence is prior art at `insights.jsonl:75`. CONFIRMED.** The divergence
reproduces exactly: `iareporter_headlines` health.count 12 against per_source 11; `pca_press` 2 against 1;
`sum(per_source) == screened == 27`. And :75 resolves it in terms: *"source_health[].count is items the
source returned that run … per_source is items not already seen … 0816-B8 was about source_health[].count
against screened, a different pair that is not meant to reconcile."* The chairman's characterisation of
`0816-B8` is accurate against :75's own last sentence. **The mechanism also still holds in current code at
new pins** (:75's line numbers have drifted): `entry = {"name": src.name, "status": status, "count":
len(items)}` at `src/main.py:474`, and `fresh = [it for it in items if not state.is_seen(st, src.name,
it.source_id)]` at `:433` feeding `stats["per_source"][src.name] = len(fresh)` at `:438`.

**But :75's gloss is incomplete in one limb, and the artifact closes the gap itself.** Between those two
lines sits `fresh, held_back = partition_reserved(fresh, reservations)` at `src/main.py:436`, whose docstring
at `:149-156` states it implements *"Council SUPPLEMENTARY RULING 2026-09-13 ¶5"*, excluding locked
validation-set items *"at the moment of capture"*. **So `per_source` is reduced by two different things —
already-seen AND locked-set-reserved — and :75 names only the first.** On today's digest that ambiguity does
not bite, because `meta.json` carries `reserved_excluded: 0`, so the two divergences of one are **pure
already-seen dedup** and the artifact says so without a reader having to guess. On **2026-09-14** it would
have bitten: that digest reports `reserved_excluded: 5` against `screened: 7`. Prior-art screen, each term
alone: `reserved_excluded` **0** lines in the ledger, `partition_reserved` **0**, `is_seen` **0**,
`len(fresh)` **0**; positive control same invocation `per_source` **6**, `digest` **81**.

**And here is the fact the screen produced that the brief did not ask for.** :75 holds that
`sum(per_source) == screened` *"holds on ALL EIGHT digests carrying per_source — but it is a REGULARITY, NOT
AN IDENTITY … equality holds IFF returning == []"*, and that *"retried_deferred is never rendered, so the
artefact cannot display the failure condition."* **The predicted break is now on the record.** Across all
thirteen digests carrying `per_source`, exactly one breaks it:
`digests/2026-10-12_ISDS-Thematic-Watch/meta.json`, **`screened` 35 against `sum(per_source)` 34**, a delta of
one. Every other digest, including today's, satisfies the equality. Per :75's own mechanism — now at
`src/main.py:538-540`, `new_candidates = returning + new_candidates` then `stats["total_candidates"] =
len(new_candidates)` — a delta of one means the deferred queue contributed exactly one item on that run, and
`retried_deferred` is still absent from `meta.json`, so **the inequality is visible in the artifact and its
cause is not.** This is :75's prediction **confirmed on an instance** rather than reasoned from code. Prior-art
screen: `sum(per_source)` 2 lines (both :75's own family), an instance search (`"34 vs 35"`, `"per_source 34"`,
`"does not equal screened"`) **0**, control `equality` **27**.

**Second ruling — deepenability is prior art. CONFIRMED, at 0.2 above, and the chairman's own narrowing of
his claim is the correct one.** I add only that the prior art is sharper than "at least four entries": :148
states the remedy as a **binding** practice, so the gap is not awareness but non-execution, which is precisely
the class the 12-15 next-step 1 names.

---

## 2. The record transport: it does more good than harm, the citation hazard is REAL IN MECHANISM AND NIL IN INSTANCE, and here is the hazard that is actually silent

**The chairman's measurements reproduce in full.** Differencing each of the six branches against its true
merge-base on the full clone yields **44 added files under `analytics/`** — 5 (#367), 7 (#368), 11 (#370),
8 (#376), 6 (#378), 7 (#388) — split 21 under `daily-research/`, 11 under `fetch-requests/`, 11 under
`fetch-results/`, 1 under `search-results/`. **Zero of the 44 exists on `origin/main`** (`git cat-file -e
origin/main:<path>` fails for all 44; positive control on `analytics/daily-research/2026-12-15.md` succeeds).
Every conflict-bearing file in the six PRs is a **modification**, not an addition.

### 2.1 I measured the hazard the chairman named, and it does not fire

**52 `insights.jsonl:NNN` line-number citations** occur across **14** of the 44 files (#367: 9; #368: 4;
#370: 14; #378: 4; #388: 21; #376: none), at **16 distinct indices** spanning **75 to 338**.

I tested every one of the 52 by comparing the row at that index in **the citing branch's own
`insights.jsonl`** against the row at the same index in **main's current 383-line ledger**, byte for byte.

> **52 of 52 resolve to the intended row. Zero land on a different row.**

**The zero is a real zero and I proved it in the same program.** Re-running the identical comparison with a
deliberate off-by-one — branch index *N* against main index *N+1* — flags **52 of 52 as mismatched**. The
predicate discriminates.

**And the reason matters more than the result, because it is what a successor needs to know.** The ledger is
not a prefix-stable file by luck; I walked all **148** commits on main that touch it, oldest to newest, and
diffed each version against its predecessor index by index:

- the file has **never shrunk** — 0 commits of 148;
- exactly **one** commit has ever shifted an existing line's index: `0b7f19ad` (2026-07-03), which inserted
  one row at line 14 of a 17-line file, pushing lines 14–17 down by one;
- three commits rewrote **one line in place with zero net delta** — `639c16eb` at line 164,
  `61e5a93b` at line 270, `fc07800f` at line 371.

Every cited index (minimum 75) sits **above** the single shift point (14). The one cited index that was ever
rewritten in place is **270**, and that rewrite landed 2026-10-21, **before all six sittings**, so all six
cite the post-rewrite content, which is what main carries. The six branch ledgers are **not** prefixes of
main — they diverge at 349, 349, 349, 356 and 366 respectively (#388 at no point) — but the **narrowest
margin between a cited index and its branch's divergence point is 11 lines** (#367 and #368: cited 338,
diverge at 349). **The citations resolve by margin, not by guarantee**, and the margin is small enough to
name.

### 2.2 The hazard that IS silent, which the brief did not identify

**24 insight rows would not travel with the 44 files.** Each branch appended its own rows and those rows are
absent from main both byte-for-byte and by `(date, thread_id)`: **#367 three, #368 four, #370 four, #376
seven, #378 six, #388 zero** (#388 does not modify `insights.jsonl` at all). A future chair reading a
transported 2026-12-05 record, which reports seven insights logged, will grep the ledger for them and find
**nothing** — and the honest inference from a bare absence is that the record overclaimed. **That is the
silent failure, and it is the one the record must be inoculated against.**

**The sha hazard, by contrast, fails loudly — which is why it is the lesser problem.** The 44 files carry
**92** backticked hex tokens; **22 resolve as commits that are not ancestors of `origin/main`**. I traced
each: **every one of the 22 is reachable from exactly the PR ref of the record that cites it** and from no
other ref. So each record cites commits on its own branch, every one recoverable by `git fetch origin
refs/pull/<N>/head`, and a chair who runs `git show 0d9d2f22` on a clone of main alone gets *"unknown
revision"* — **a citation that fails loudly is categorically safer than one that resolves to the wrong
thing**, and this one fails loudly.

**The path citations are not a hazard but an argument FOR the transport.** Of **112** distinct repository
paths cited across the 44 files, **33** are absent from main — and **31 of the 33 are the transport files
themselves.** Transporting them **repairs 31 dangling internal citations**. The remaining two are typos in
the source records (`analytics/insights.json` and `analytics/candidate_telemetry.json`, both for `.jsonl`) and
are not the transport's business.

### 2.3 Two further things I checked for a defect and did not find one

**The weekly brief is not perturbed.** `src/research_brief.py:264-265` feeds the weekly analyst
`sorted(DAILY_NOTES_DIR.glob("*.md"), reverse=True)[:MAX_DAILY_NOTES]` with `MAX_DAILY_NOTES = 7` (`:77`).
The glob catches satellite memos as well as records, so the current window is already consumed by **2⅓
sittings** — `2026-12-16.md`, `2026-12-15.md`, `2026-12-15-analyst-vetting.md`, `2026-12-15-analyst-memo.md`,
`2026-12-14.md`, `2026-12-14-analyst-vetting.md`, `2026-12-14-analyst-memo.md`. Every transported name sorts
at or below `2026-12-12…`, so **none can enter the window**. The transport cannot displace a current note.
(That the window holds 2⅓ sittings rather than seven days is an instrument fact worth the operator's eye; it
is not an argument against the transport.)

**Currency machinery is not perturbed.** `scripts/check_currency.py:201` dates the **tracked notes** from git
(`_git("log", "-1", "--format=%ad", "--date=short", "--", note)`); it does not date daily-research records. A
commit touching only `analytics/` is a substantive commit the close-out re-anchor then covers.

### 2.4 Ruling

**The transport does more good than harm and I recommend it, with a mandatory carried caveat.** The reasons,
in order of weight:

1. **The harm the transport cures is total and ongoing.** Six sittings' findings and prohibitions are
   invisible to every chair that reads `main` — the exact failure the convening instruction names, and the
   thing a successor cannot work around because it cannot know what it is missing.
2. **The citation hazard the chairman feared is measured at zero** on 52 of 52, with a working positive
   control, and the mechanism that makes it zero is now documented rather than assumed.
3. **The two residual hazards are asymmetric in the right direction.** 22 sha citations fail *loudly* and are
   recoverable by one `git fetch`. The 24 missing insight rows fail *silently* — and a caveat written into
   the record converts a silent failure into a loud one, which is the whole of what a caveat can do and is
   exactly what is needed here.
4. **It repairs 31 dangling path citations** and perturbs neither the weekly brief nor the currency guard.
5. **Zero collisions.** No transported file overwrites anything; a file-only, addition-only transport within
   `analytics/` cannot destroy a byte of main.

**What must be written INTO the record so the hazard travels with the files.** Not a general caveat — a
specific one, with numbers, because a vague provenance note is the thing a future chair skips:

- **(i)** That the 44 files were transported **as files, not as history**, from PRs #367/#368/#370/#376/#378/
  #388, on 2026-12-16, and that their git author date is therefore the transport date and **not** the sitting
  date, which is carried only by the filename and the record's own heading.
- **(ii)** That **24 insight rows** written by those six sittings were **NOT** transported, broken out per
  PR (3/4/4/7/6/0), with the explicit instruction that **an insight a transported record reports as logged
  and which is absent from `analytics/insights.jsonl` is a transport artifact and NOT an overclaim by that
  sitting** — and that its text is recoverable from `refs/pull/<N>/head:analytics/insights.jsonl`.
- **(iii)** That **22 commit shas** cited in those records are on their own PR branches and resolve only
  after `git fetch origin refs/pull/<N>/head`, with the PR number per sha.
- **(iv)** That the **52 `insights.jsonl:NNN` citations were tested and all 52 resolve to the intended row**,
  because the ledger has shifted an index exactly once in 148 commits (`0b7f19ad`, 2026-07-03, line 14) and
  never shrunk — **and that this property is not guaranteed going forward**: the moment any sitting deletes a
  row or inserts one above line 338, all 52 break silently. **This is the one line in the caveat that is a
  rule and not a record**, and it should read: *append only; never delete a row; never insert above the tail.*
- **(v)** That `state/research_log.json` and `analytics/council-log.md` entries for those six sittings are
  likewise **not** transported.

**Three things I would not do.** (a) I would **not** transport `analytics/insights.jsonl` itself, even though
it is inside the authorised scope: six branch tails merged into one file is a content judgement about which
rows supersede which, and that is the operator's. (b) I would **not** transport #332's files, because it has
none to transport (1(b)). (c) I would **not** renumber or rewrite a single citation inside a transported file:
the records are filed verbatim or not at all, and a caveat beside them is the correct instrument.

**I did not perform the transport, stage anything, or commit anything.**

---

## 3. The search track: three partitions opened, three nulls, no verdict

Full record at `analytics/search-results/2026-12-16.json`. Budget: three authorised, **three fired, none
handed back** — the first sitting in some time where the pre-fire screen cleared everything it was given,
because the three candidates were chosen *by* the screen rather than tested against it.

**Method, and it is the session's method note.** The 2026-12-15 next step 8 adopted the rule that *"when the
topical vocabulary is saturated, the remaining degrees of freedom are PARTITION, NOT VOCABULARY."* I applied
it as a selection procedure: I built the set of **76 distinct recorded query strings** across the 30 files in
`analytics/search-results/`, then counted candidate terms **alone** against it. Zeros, with positive controls
in the same invocation (`trade secret` 16, `covered investment` 17, `jurisdiction` 16, `icsid` 9, `patent` 11,
`investment treaty` 31): `annulment` 0, `ad hoc committee` 0, `set aside` 0, `copyright` 0, `compulsory` 0,
`licence` 0, `license` 0, `TRIPS` 0, `government use` 0, `plant variety` 0, `industrial design` 0,
`Stockholm`/`SCC`/`LCIA`/`SIAC` 0. **Two screens killed candidates before they cost a slot**: the
monitored-author string (held — fired 12-11, 12-13, 12-14) and a further asset-side English arm (held as a
class: every formulation in the trade-secret / clinical-data family is a variant of a fired one).

**Q1 — document-stage partition, the ICSID annulment layer.** *Proposition, written first:* an ICSID ad hoc
annulment committee has decided, in a named decision, whether an IP right was a covered investment at a
jurisdictional gate, outside the three seed awards. **NULL at title level.** The annulment stage is a ring-3
surface in its own right — Art. 52(1)(b) manifest excess of powers has a jurisdiction branch — and the corpus
had never named it. Rigid designators: *ICSID*, *ad hoc committee*; the **asset limb carries none**, so the
verdict on that limb is weaker and I write that down.

**Q2 — ring-1 asset-class gap, copyright.** *Proposition:* a named tribunal has addressed copyright asserted
as a covered investment at a jurisdictional gate, outside the seed awards. **NULL at title level.** Copyright
is one of the four IP species the research question names and it had been fired **zero** times in 76 queries,
while `trademark`, `trade mark` and `geographical indication` had each been fired against `covered
investment`. One lead held at title level only: `TTLF WP 140 Lentner`,
`https://law.stanford.edu/wp-content/uploads/2025/10/TTLF-WP-140-Lentner.pdf`. **I could not open it** — both
direct instruments dead, relay at zero slots — so under step 3 of the carrying-span rule it is **UNREAD** and
I assert nothing from it, including nothing from the engine's characterisation of it. Academic secondary and
prospective on its face; it **cannot** falsify the central negative even once read.

**Q3 — ring-2 measure-type gap, the compulsory licence.** *Proposition:* a State's grant of a compulsory
licence or government-use order over a patent has been challenged in a named investor-State arbitration in
which the patent was the asserted covered investment and a jurisdictional objection was litigated. **NULL at
title level.** This was the largest untested cell in the three-ring grid: all 76 prior queries reach ring 2
from the judicial side (patent revocation, court judgment, denial of justice, judicial expropriation) or the
regulatory-labelling side, and **none** names the single highest-base-rate governmental act taken directly
against a foreign-held patent.

**One watch lead from Q3, stated at exactly the strength I hold it.** A row titled
`andean court upholds colombias compulsory license hiv treatment 2026 05 04 en` at
`https://intellectual-property-helpdesk.ec.europa.eu/news-events/news/andean-court-upholds-colombias-compulsory-license-hiv-treatment-2026-05-04_en`.
**On the title alone** this names an Andean court, Colombia's compulsory licence, an HIV treatment, and a
date fragment that on this publisher's URL convention is a publication date. **I have not read the body and
assert nothing about it** — not the parties, not the court's formal identity, not the decision date, not the
disposition. The word *upholds* is in the publisher's slug and I have not read the decision; **no disposition
is asserted.** Its bearing is honest and limited: a compulsory licence over a patent is **ring 1 crossed with
ring 2 with no ring 3**, and the research question is constituted by ring 3's presence. **It does not
falsify the central negative and is not offered as doing so.** Its interest is prospective — this is the fact
pattern from which a first new instance would most plausibly emerge — and it is escalated as a gap, not
recorded as a finding.

**Aggregate.** Three single firings on three disjoint partitions. Per `STATE_OF_THE_ANSWER.md:2142` these are
**three OBSERVATIONS and not a verdict**: no `n` was pre-registered before the first firing and the artifact
says so on its face; the word `PASS` appears nowhere in it as a result. Per `insights.jsonl:234` they raise
the central negative by **nothing** — the search track can only destroy it. Per
`STATE_OF_THE_ANSWER.md:2160-2161` the thirty bodies behind today's thirty rows are an unsampled corpus and
corroborate nothing; none was opened.

**On the research question itself: today is a null day, and I say so plainly rather than dress these nulls
up.** No new instance of intellectual property reaching a jurisdictional or admissibility gate as a covered
investment is established beyond Philip Morris v Australia, Eli Lilly v Canada and Bridgestone v Panama.
Section II stands unfalsified and unadvanced. What the day bought on the research question is one named
watch lead and a measured map of three partitions in which the negative had never been tested at all.

---

## 4. The question I was asked to rule on and not act on: the monitored-author mandate against the no-duplication rule

**Ruling: on the best reading of the two documents AS WRITTEN, the mandate governs and the duplication rule
does not displace it — but the mandate's own text supplies the escape the chair actually needed, and nobody
has used it.**

**Why the mandate governs.** `prompts/research_analyst.txt` is categorical in form, in sequence and in
rationale. It says *"EACH session, spend one web-search query per monitored author checking for a new post on
their author page … BEFORE topical keyword searches"*, and it states its own reason: *"keyword phrasing has
already missed a monitored author's new article once (2026-07-26, found only by name+title reformulation)."*
Three features make it the stronger instrument. (i) It is **expressly periodic** — "each session" — and a
periodic obligation whose whole point is recurrence is not discharged by observing that the last discharge
looked the same; that is what periodicity *means*. (ii) It carries an **ordering** relative to other
searches, which only a rule with priority can carry. (iii) It is **remedial of a known, dated failure**, and
a rule adopted because something was missed is not satisfied by reasoning that nothing will be found.

**Why the duplication rule does not reach it.** The no-duplication rule, as this council actually operates
it, is a rule against **spending a slot on a formulation whose information value is already in the corpus**.
A monitored-author check is not a formulation in that sense — it is a **poll of a changing resource**. Its
value is not in the string but in the **time at which the string is fired**, and a poll fired yesterday
carries no information about today. **Treating a poll as a duplicate of itself is a category error**: by that
reasoning a daily check can be run exactly once, ever, which cannot be what either document means.

**And the 12-15 next step 5 decides the procedural half, against the collapse that occurred.** *"A
duplication screen's output is 'THIS IS A DUPLICATE', NOT 'THEREFORE DO NOT FIRE'."* The screen was entitled
to say the string was fired on 12-11, 12-13 and 12-14. It was not entitled to conclude the check should not
run, and neither the screen nor the seat owned that conclusion. **The refusal on 12-14 was within the chair's
power** — budget is the chair's — **but the mandate did not thereby lapse; it was overridden, and the record
should say overridden rather than lapsed.** Those are different facts about who is accountable.

**The escape the mandate itself supplies, and which four sittings have not used.** The contract does not
mandate a *string*. It mandates a *check*, and it names **two forms**: *"site-scoped search on the author URL
or '<author name> EJIL:Talk <current month>'"* — and, in the 2026-07-26 lesson it carries, a third:
**author-name + title reformulation**, which is recorded as the formulation that worked when keyword phrasing
failed. **The byte-identical string fired on 12-11, 12-13 and 12-14 is only one of at least three compliant
forms**, so the collision is between the duplication rule and *one* discharge of the mandate, not the mandate
itself. The site-scoped form (`ejiltalk.org/author/aroberts/`) has a different predicate and a different
failure mode and is **not** a duplicate of the month-string form.

**Therefore, on the documents as written:** the mandate governs; the duplication rule bites on the *string*
and not on the *check*; the collision is resolvable inside the contract by rotating to a compliant form the
corpus does not hold; and the escalation to the operator remains worth making — not because the documents
conflict irreconcilably, but because **a per-session mandate that four consecutive sittings have discharged
or declined without anyone reading its "or" clause is a mandate that needs re-drafting.** I did not act on
this. I fired no monitored-author query, I assert nothing about `ejiltalk.org`, and **the author's page is
NOT reported as unchanged.**

---

## 5. Persistent-gap markers

`GAP-UNRESOLVED: andean-colombia-dolutegravir-compulsory-licence-2026 — regional-court ruling on Colombia's compulsory licence named only by a title string at the EU IP Helpdesk; body unread (both retrieval instruments dead, relay at zero slots); parties, court, decision date and disposition all unknown; the ring-1+ring-2-without-ring-3 fact pattern most likely to generate a first new instance.`

`GAP-UNRESOLVED: lentner-ttlf-wp-140-copyright-as-covered-investment — Stanford TTLF working paper 140 identified by title and URL only; body unread; the only copyright-and-covered-investment source the corpus has ever surfaced, and this council cannot open it.`

`GAP-UNRESOLVED: italaw-11543-13267-ring3-strong-pages — carried unchanged from 2026-12-15 §5.7(7); two italaw case-document pages with a strong ring-3 triage reading and absent ring-1 readings; every route this council holds is barred; one human with a browser.`

`GAP-UNRESOLVED: travizory-kenya-claimant-page-allowlist — re-measured this sitting: the literal "travizory" occurs ZERO times in scripts/fetch_relay.py, whose ALLOWED_HOSTS I read in full at :48-69; "web.archive.org" is likewise absent. Carried unchanged; still one line.`

---

## 6. Carrying-span marks

The rule binds every source cited for a proposition in this memo, my own included. The propositions in Parts
1 and 2 are cited to **this repository's own objects and files**, which I opened at the pins given; the
marks below cover the load-bearing ones.

**P** — `insights.jsonl:377`'s claim that #332 shares no root commit with `main` is false; main's single root
is the commit the entry names as foreign.
**Q** — `0460699ea33c1d7550dd421083ce91ed31b41d93` is the sole output of `git rev-list --max-parents=0
origin/main` and of `git rev-list --max-parents=0 refs/pr/332`; `git merge-base origin/main refs/pr/332` =
`26d142bedfeb0ac1447a2fe925c20626e2016d57`.
**D** — the repository's own object store, read 2026-12-16 at a full clone (3,302 commits, `is-shallow` =
false); the entry under test is `analytics/insights.jsonl` line 377, dated 2026-12-09, status `logged`;
outcome on the point cited: **refuted in limbs (3)(a)–(d) and in its stranded-content premise; the
merge-tree-silence warning survives.**
**V** — checked 2026-12-16 in `/home/user/isds-watcher`; screened `0460699` 1 (the :377 entry itself, read —
it is the occurrence under test), `26d142be` 0, `max-parents` 0, `root commit` 1 (:377), `graft` 3 (:57, :148,
:339 — all read; :148 is the shallow-clone hazard entry and is the governing prior art, :57 and :339 concern
contaminated counts and predicate discipline, neither reaching root-commit identity); controls `insight` 383,
`italaw` 54, `merge-tree` 2. **No exit taken.**

**P** — main's `analytics/daily-research/2026-11-11.md` was already byte-identical to #332's at the date of
`insights.jsonl:377`.
**Q** — `git rev-parse d2165802:analytics/daily-research/2026-11-11.md` =
`93299bb8e96d819a70a1cba7d2add342bf293592`, the identical blob `refs/pr/332` carries; `f8c8338b` (2026-11-12)
is subjected *"stranded-record sweep in two limbs; 5,652 bytes of the 11-11 record rescued byte-exact; PR
#332 escalated not merged."*
**D** — the repository's object store and `analytics/insights.jsonl:318` (2026-11-12), which records the
pre-rescue state: branch blob `93299bb8` at 186,348 bytes against *"origin/main … blob c9ca2dc7… (180,696
bytes)"*. Stage: the 11-12 sitting's own sweep. Outcome on the point cited: the rescue **landed**, and :318
is the document that dates it.
**V** — checked 2026-12-16; screened `93299bb8` 1 (= :318, read, and it is the carrying source), `688c67a9`
1 (= :377), `6125c377` 1, `f8c8338b` 0, `ADDENDUM` case-sensitive **0** on main's 11-11 record against
`addendum` case-insensitive **6** — **the zero that produced the error, reproduced**; control `per_source` 6.
**No exit taken.**

**P** — `lookback_days: int = 45` has never been edited anywhere in this repository's recorded history.
**Q** — `git log --all -G "lookback_days: int = " -- '*.py'` returns exactly `b46b17afcf8c33a25bf32e9350002fba668ca99a`
*"feat(recovery): autonomous archive-recovery guard — blocked sources self-heal via the Internet Archive"*
(2026-08-17), the commit that created the file.
**D** — `src/source_recovery.py` at `b46b17af:74`, `750e5808:86`, `5453b6a9:89`, `2231f617:95`, read at each;
the entry under test is `analytics/insights.jsonl` line 382 (2026-12-15), whose confidence field rates this
MEDIUM. Outcome on the point cited: **the stated ground for the MEDIUM is discharged**; the run-time residual
is named and not discharged.
**V** — checked 2026-12-16; screened `lookback_days` 1 in the ledger (= :382, the entry under test),
`oldest_capture` 3 (:205, :294, :382 — all read; :205 is the ages-vs-timestamps basis divergence and :294 the
archive-snapshot scope ruling, neither reaching the constant's history); positive control through the
identical pickaxe predicate in the identical invocation: `git log --all -G "lookback_days" -- '*.py'` = 2.
**No exit taken.**

**P** — all 52 `insights.jsonl:NNN` citations in the 44 transport files resolve, on main's current ledger, to
the row their own branch's ledger holds at that index.
**Q** — the comparison returns 52/52 agreement; the off-by-one control returns 52/52 mismatch; across 148
commits touching the file the version is never shorter than its predecessor and exactly one commit,
`0b7f19adad001b87a591ec5ce7bd84dcb3ef3424` (2026-07-03), shifts an index, its hunk header reading
`@@ -13,0 +14 @@`.
**D** — `analytics/insights.jsonl` at `origin/main` (383 lines) and at `refs/pr/{367,368,370,376,378,388}`
(351, 352, 352, 362, 371, 380 lines); the 44 files read at their own PR refs. Stage: pre-transport
measurement. Outcome on the point cited: **hazard real in mechanism, nil in instance, margin 11 lines.**
**V** — checked 2026-12-16; screened `0b7f19ad` 0, `index-stable` 0, `line-number citation` 0, `append-only`
7 (read — all concern the logs' both-sides-survive resolution rule, not index stability), `in-place` 4 (read
— none about this file's history); control `equality` 27, `digest` 81. **No exit taken.**

**Rejects — screened and not used.** The engine syntheses of all three searches, refused in full under the
closed-corpus rule, including every case name, date and disposition in them. The Malaysian Historical Salvors
characterisation returned by Q1 — refused: it is an engine gloss on a document this session could not open,
and it is not proposed even as a lead. `insights.jsonl:57` and `:339` — read on the `graft` screen, neither
reaching root-commit identity. `insights.jsonl:205` and `:294` — read on the `oldest_capture` screen, neither
reaching the constant's history. `insights.jsonl:152` — read on the `retried_deferred` screen; it concerns a
re-proposal of a known remedy and does not record an instance of the inequality. `agents/Workflow Threads.md`
D36 — **not read this session**; I take its content only as the 12-15 record quotes it and assert nothing
further about it.

---

## 7. What I could not do

- **No fetch of anything.** Both direct instruments dead, relay at zero slots by instruction. Two leads
  identified by title today are therefore **unread**, and nothing is asserted from either body.
- **No reproduction of :377's merge-tree silence**, because the clone is full (0.3).
- **No mergeability figure**, and I polled nothing.
- **No backsourcing of the Andean/Colombia lead**, which the contract's backsource-from-the-title mandate
  would normally require: it needs either a further search slot or one fetch, and I had neither. This is a
  **departure from the letter of the contract** forced by the budget, recorded so the chairman can overrule
  it, and it is why that lead is a `GAP-UNRESOLVED` and not a finding.
- **No monitored-author check** (Part 4), recorded as a departure.
- **No transport, no staging, no commit, no push.**

---

```json
{"candidate_claims": [
  {"claim_text": "origin/main in the isds-watcher repository has exactly one root commit, 0460699ea33c1d7550dd421083ce91ed31b41d93, dated 2026-06-08, and refs/pull/332/head has the same single root, so the two share a merge base at 26d142bedfeb0ac1447a2fe925c20626e2016d57.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "0460699ea33c1d7550dd421083ce91ed31b41d93 2026-06-08 18:36:18 -0400 chore: project scaffold, deps, gitignore (seeds excluded)",
   "supporting_locator": "git rev-list --max-parents=0 origin/main; git rev-list --max-parents=0 refs/pr/332; git merge-base origin/main refs/pr/332 — full clone, 3,302 commits, 2026-12-16"},

  {"claim_text": "All eight commits named as root commits of origin/main across the 2026-12-09 and 2026-12-16 sittings (24902e16, a45ba73e, 5be24165, c8ea27fb and 8e51e72d, 2caca41f, c0e19cfb, d59b219e) exist in the full clone and each has at least one parent, so none is a root commit and both quartets were shallow-boundary grafts.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "d59b219e: EXISTS 2026-12-08 07:00:39 -0500 | parents=[8d17f310 2c96079b] | Merge pull request #379 from jackemorywilliams-bit/council/2026-12-08",
   "supporting_locator": "git log -1 --format='EXISTS %ad | parents=[%p] | %s' on each of the eight, 2026-12-16"},

  {"claim_text": "git merge-tree --write-tree --name-only origin/main refs/pull/332/head exits 1 and names five conflicted files, and each of the five carries exactly one conflict hunk whose entire content is the machine-owned Currency anchor line differing only in the audited sha (9f425f5e against 688c67a9).",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "**Currency anchor.** *Audited against `9f425f5e`.* This line is the note's machine-owned currency anchor",
   "supporting_locator": "merged tree 9aa699c02c835a35c790e11328eacc3e8917ee30, conflict hunk at STATE_OF_THE_ANSWER.md line 1463 and the single hunk in each of the four agents/ notes"},

  {"claim_text": "origin/main:analytics/daily-research/2026-11-11.md and refs/pull/332/head:analytics/daily-research/2026-11-11.md are the identical blob 93299bb8e96d819a70a1cba7d2add342bf293592, and that blob was already on main at main's tip of 2026-12-09, having landed at commit f8c8338b on 2026-11-12.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "f8c8338bbd6f375213499a5229c7f5b5b4996cbf 2026-11-12 11:29:05 +0000 council: daily meeting 2026-11-12 (part 3) — stranded-record sweep in two limbs; 5,652 bytes of the 11-11 record rescued byte-exact; PR #332 escalated not merged",
   "supporting_locator": "git rev-parse on both refs; git log origin/main -- analytics/daily-research/2026-11-11.md; git rev-list -1 --before=2026-12-10 origin/main = d2165802"},

  {"claim_text": "The literal string ADDENDUM occurs zero times in origin/main:analytics/daily-research/2026-11-11.md while the case-insensitive string addendum occurs six times, so insights.jsonl:377's zero is a true count of a case-sensitive predicate standing in for a case-insensitive proposition.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "WHAT IS STRANDED IS REAL CONTENT: head 688c67a9 is the 2026-11-11 ADDENDUM, and analytics/daily-research/2026-11-11.md on main contains ZERO occurrences of 'ADDENDUM'.",
   "supporting_locator": "analytics/insights.jsonl line 377, insight field; grep -c 'ADDENDUM' = 0 and grep -c -i 'addendum' = 6 on origin/main's copy"},

  {"claim_text": "git log --all -G 'lookback_days: int = ' -- '*.py' returns exactly one commit in the isds-watcher repository, b46b17af of 2026-08-17 which created src/source_recovery.py, with a positive control of git log --all -G 'lookback_days' -- '*.py' returning two, so the assignment lookback_days: int = 45 has never been edited on any ref.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "b46b17afcf8c33a25bf32e9350002fba668ca99a 2026-08-17 feat(recovery): autonomous archive-recovery guard — blocked sources self-heal via the Internet Archive",
   "supporting_locator": "git log --all -G on src/source_recovery.py, full clone 2026-12-16; lookback_days: int = 45 read at b46b17af:74, 750e5808:86, 5453b6a9:89, 2231f617:95"},

  {"claim_text": "Seven digest meta.json files in the isds-watcher repository carry an archive-recovery block, the earliest dated 2026-09-14, and all seven post-date the creation of src/source_recovery.py on 2026-08-17; 29 digest meta.json paths were ever added across all refs and 29 are present in the working tree, so none has been deleted.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "digests/{2026-09-14,09-21,09-28,10-12,10-19,12-01,12-15}_ISDS-Thematic-Watch/meta.json; git log --all --diff-filter=A -- 'digests/*/meta.json'"},

  {"claim_text": "digests/2026-12-15_ISDS-Thematic-Watch/meta.json reports reserved_excluded 0, so the divergences between source_health[].count and per_source on iareporter_headlines (12 against 11) and pca_press (2 against 1) are attributable to already-seen deduplication alone and not to the locked validation-set reservation implemented at src/main.py:436.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "fresh = [it for it in items if not state.is_seen(st, src.name, it.source_id)]",
   "supporting_locator": "src/main.py:433, :436, :438, :474; digests/2026-12-15_ISDS-Thematic-Watch/meta.json keys reserved_excluded, per_source, source_health"},

  {"claim_text": "Across the thirteen digest meta.json files carrying per_source, exactly one breaks the equality sum(per_source) == screened: digests/2026-10-12_ISDS-Thematic-Watch/meta.json reports screened 35 against sum(per_source) 34, which is the failure condition insights.jsonl:75 predicted would occur if and only if the deferred queue contributed to a run.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "sum(per_source) == screened holds on ALL EIGHT digests carrying per_source - but it is a REGULARITY, NOT AN IDENTITY (0818-B9)",
   "supporting_locator": "analytics/insights.jsonl line 75, insight field; digests/*/meta.json, all thirteen; src/main.py:538-540"},

  {"claim_text": "The six stranded council pull requests #367, #368, #370, #376, #378 and #388 add 44 files under analytics/ relative to their own merge-bases, and every one of the 44 is absent from origin/main, so a file-only transport of those 44 produces zero collisions.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "git diff --name-status <merge-base> refs/pr/<N> for each of the six; git cat-file -e origin/main:<path> fails for all 44, positive control on analytics/daily-research/2026-12-15.md succeeds"},

  {"claim_text": "The 44 transport files carry 52 insights.jsonl line-number citations at 16 distinct indices between 75 and 338, and all 52 resolve on origin/main's 383-line ledger to the same row their own branch's ledger holds at that index, with a deliberate off-by-one control flagging 52 of 52 as mismatched.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "byte comparison of refs/pr/<N>:analytics/insights.jsonl line N against origin/main:analytics/insights.jsonl line N for each citation, 2026-12-16"},

  {"claim_text": "Across all 148 commits on origin/main that touch analytics/insights.jsonl the file has never shrunk, exactly one commit has ever shifted an existing line's index — 0b7f19ad of 2026-07-03, hunk header @@ -13,0 +14 @@, inserting one row at line 14 of a 17-line file — and three commits rewrote a single line in place with zero net delta, at indices 164, 270 and 371.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "@@ -13,0 +14 @@",
   "supporting_locator": "git show 0b7f19ad --unified=0 -- analytics/insights.jsonl; index-by-index diff of every consecutive pair of the 148 versions"},

  {"claim_text": "A file-only transport of the 44 files would leave behind 24 insight rows written by those six sittings, absent from origin/main both byte-for-byte and by date and thread_id, distributed three to #367, four to #368, four to #370, seven to #376, six to #378 and none to #388.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "set difference of refs/pr/<N>:analytics/insights.jsonl against origin/main:analytics/insights.jsonl, by line and by (date, thread_id), for each of the six"},

  {"claim_text": "Of 92 backticked hex tokens in the 44 transport files, 22 resolve as commits that are not ancestors of origin/main, and every one of the 22 is reachable from exactly the pull-request ref of the record that cites it and from no other ref.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "git merge-base --is-ancestor <sha> origin/main and git for-each-ref --contains <sha> for each of the 22"},

  {"claim_text": "Of 112 distinct repository paths cited across the 44 transport files, 33 are absent from origin/main and 31 of those 33 are the transport files themselves, so transporting them repairs 31 dangling internal citations.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "regex extraction of repository paths from the 44 files at their PR refs, tested with git cat-file -e origin/main:<path>"},

  {"claim_text": "src/research_brief.py feeds the weekly analyst the seven lexically highest .md filenames under analytics/daily-research/, so the window is currently consumed by the 2026-12-14 to 2026-12-16 sittings and no transported file dated 2026-12-12 or earlier can enter it.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "files = sorted(\n        (p for p in DAILY_NOTES_DIR.glob(\"*.md\")), reverse=True)[:MAX_DAILY_NOTES]",
   "supporting_locator": "src/research_brief.py:264-265 and MAX_DAILY_NOTES = 7 at :77"},

  {"claim_text": "The literal travizory occurs zero times in scripts/fetch_relay.py and web.archive.org is absent from its ALLOWED_HOSTS set, which lists nineteen hosts at lines 48 to 69.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "ALLOWED_HOSTS = {\n    \"icsid.worldbank.org\",",
   "supporting_locator": "scripts/fetch_relay.py:48-69"},

  {"claim_text": "A web-search row returned on 2026-12-16 is titled 'andean court upholds colombias compulsory license hiv treatment 2026 05 04 en' and names an Andean court, Colombia's compulsory licence and an HIV treatment; the body was not retrieved and no party, court identity, decision date or disposition is asserted from it.",
   "source_url": "https://intellectual-property-helpdesk.ec.europa.eu/news-events/news/andean-court-upholds-colombias-compulsory-license-hiv-treatment-2026-05-04_en",
   "access_status": "unavailable",
   "source_authority": "official_secondary",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": null,
   "supporting_locator": "returned row title and URL, WebSearch call Q3, analytics/search-results/2026-12-16.json"},

  {"claim_text": "A web-search row returned on 2026-12-16 is titled 'TTLF WP 140 Lentner' at a Stanford Law School URL; the body was not retrieved and nothing about its argument or its treatment of the jurisdictional threshold is asserted.",
   "source_url": "https://law.stanford.edu/wp-content/uploads/2025/10/TTLF-WP-140-Lentner.pdf",
   "access_status": "unavailable",
   "source_authority": "academic_secondary",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": null,
   "supporting_locator": "returned row title and URL, WebSearch call Q2, analytics/search-results/2026-12-16.json"},

  {"claim_text": "Three web-search calls fired on 2026-12-16 on three partitions never sampled in the project's 76 recorded query strings — the ICSID annulment stage, copyright as a covered investment, and the compulsory licence as the challenged measure — each returned no row title naming a new instance of intellectual property reaching a jurisdictional or admissibility gate as a covered investment beyond the three seed awards.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/search-results/2026-12-16.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "analytics/search-results/2026-12-16.json, calls Q1, Q2 and Q3, with corpus_screened_before_firing recording the zero counts and the positive controls"}
]}
```

**END OF ANALYST MEMO — 2026-12-16.**
