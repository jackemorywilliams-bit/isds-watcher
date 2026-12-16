# Research-analyst vetting answers — 2026-12-16

Answers to the chairman's six objections of this sitting, filed before anything is settled. **Nothing was
committed, staged or pushed; no relay request file was written; no search slot was spent.** Task 3 is not
re-opened. Two corrections are recorded in the `corrections` array of
`analytics/search-results/2026-12-16.json` rather than by editing the original sentences away, per the
2026-12-15 next step 4.

All merge and ledger simulations below were run in a **throwaway clone of this repository under the session
scratchpad**, which was deleted at the end. No ref, index or object in `/home/user/isds-watcher` was modified
by any of them; `git status --porcelain` in the project reports only this sitting's three untracked analyst
files.

---

## 1216-C1 — the objection is WELL FOUNDED AS TO METHOD, I ran the test you named, and the conclusion SURVIVES in stronger terms

**You are right about the inference and I concede it without qualification.** "Adds no file relative to its
own merge base" and "holds no file absent from `main`" are different propositions. I asserted the second and
tested only the first, and because the conclusion recommends a **disposition to the operator** the weaker
test was not good enough. **That is a real defect in my §1(b) and it is the same defect class I charged
`insights.jsonl:377` with four paragraphs earlier** — a true measurement of the wrong predicate. I take the
charge in full.

**I ran the test you specified.**

```
comm -23 <(git ls-tree -r --name-only refs/pr/332 | sort) <(git ls-tree -r --name-only origin/main | sort)
```

> **The set difference is EMPTY — 0 paths.**

Tree sizes: `refs/pr/332` **1,100** paths, `origin/main` **1,334**. **Positive control, the same `comm` in
the same form with the operands reversed: 234 paths** present on main and absent from #332 — so the predicate
is live and the zero is a real zero.

**I then closed the gap the tree test still leaves, because path identity is not content identity.** A path
present in both trees could hold *different* content in #332, and that content could in principle be
rescuable. `git diff --name-status origin/main refs/pr/332` returns **234 D, 48 M and ZERO A** — the D-lines
are main-forward (files created in the 624 commits since `26d142be`), the M-lines are paths whose content
differs, and the absence of any A-line is the diff-level restatement of the empty set difference. Of those 48
M-paths, the ones **#332 itself changed** are exactly six (`git diff --name-only 26d142be refs/pr/332`), and I
have already shown what each of the six holds: five are the stale `Currency anchor` sha and the sixth,
`analytics/daily-research/2026-11-11.md`, is the **identical blob** `93299bb8…` on both refs. The remaining
42 M-paths differ because **main moved forward**, not because #332 holds anything.

**So the disposition stands and I do not withdraw it — but the sentence that carries it changes.** Not *"its
diff adds no file"*, which is what I wrote and which you correctly say does not reach the conclusion, but:

> **Every path in #332's tree is present in `main`'s tree, and the only content #332 contributes relative to
> its own merge-base is five stale currency-anchor shas and one blob that `main` already holds byte-exact.
> There is nothing in #332 that `main` does not have.**

**Adopt it in those terms.** And one bound on it that is mine and not yours: the tree test is a statement about
**tracked paths at these two refs**, nothing more. It says nothing about #332's *commit history*, which is
where any value in keeping the PR open would now have to live — and that is a judgement about recordkeeping,
not about content, which is yours and the operator's.

---

## 1216-C2 — the narrower form is ACCEPTED, I can narrow it one step further than you did, and NO check closes it — for a reason this council has had on file since August

**Your measurement reproduces exactly.** All seven recovery-bearing `meta.json` files were added by
`github-actions[bot]` under the subject **`chore: weekly digest + state update [skip ci]`**
(`git log --diff-filter=A --format='%an | %s'` on each of the seven, 2026-09-14 / 09-21 / 09-28 / 10-12 /
10-19 / 12-01 / 12-15). **I accept the narrower form and adopt your reasoning for it.**

**And it narrows once more, on the workflow's own text.** `.github/workflows/weekly.yml` runs
`actions/checkout@v4`, then `pip install -r requirements.txt`, then `python scripts/eval_holdout.py`, then
`python -m src.main`. **No step between the checkout and the watcher writes to `src/`.** So the hypothesis
you declined to exclude — a workflow writing before running — is not merely unasserted, it is **absent from
the job's step list**, and the only remaining mutation path would be a step rewriting project code, of which
there is none.

**And one step further again, on my own test's reach, which I under-stated.** My pickaxe was
`git log --all -G "lookback_days: int = " -- '*.py'`. `--all` spans **17 refs** in this clone (13 PR refs, two
local branches, two remote-tracking), and re-run as `--all --reflog` it still returns the single creating
commit with the control at 2. `actions/checkout@v4` with no `ref:` checks out the ref that triggered the run —
`main` on `schedule`, the dispatching branch on `workflow_dispatch` — **and a dispatch from any branch that
still exists is already inside `--all`.** So the residual is not "any run might have executed uncommitted
code." It is the much thinner:

> **a run dispatched from a ref whose commits are no longer reachable from any ref in this clone.**

**Is there a check that CLOSES it rather than narrows it? No — and the reason is a cheap fix this council
proposed on 2026-08-18 and nobody built.** To close it you would have to read, from the artifact, which code
state produced it. `digests/2026-12-15_ISDS-Thematic-Watch/meta.json` carries fifteen keys — `accepted`,
`accepted_by_source`, `date`, `health_warnings`, `held_for_review`, `matches`, `per_source`,
`reserved_excluded`, `screened`, `source_health`, `tail_audit_cost_usd`, `triage_calls`, `triage_cost_usd`,
`validation_status_only`, `watch_list_leads` — and **not one names a run, a ref, a commit or a version.**
`insights.jsonl:75` already wrote the remedy in one sentence: *"Cheap operator fix: stamp the collection run
identifier into meta.json so a record can name which state it read."* **It is still unbuilt, and that is
precisely why the residual can be narrowed and not closed.** I note this is the *second* objection today whose
answer terminates in an unbuilt one-field fix, the first being `relevance_score` at `insights.jsonl:383` —
and both fields would be written by the same process into the same two artifacts.

**The form I now propose for :382's confidence, superseding what I filed:** HIGH on `lookback_days` having
been 45 in every state of this repository reachable from any of its 17 refs or its reflog, established by a
pickaxe that fires on any edit to the assignment line with a live positive control; the seven recovery-bearing
digests all written by `github-actions[bot]` from a workflow whose steps do not write to `src/`; **residual,
named and not discharged: a run dispatched from a since-deleted, unreachable ref. Closeable only by stamping a
run identifier into `meta.json`, which `insights.jsonl:75` proposed on 2026-08-18 and which does not exist.**

---

## 1216-C3 — CONCEDED IN FULL; the sentence is withdrawn

**You are right, and you have put your finger on the one sentence in that paragraph that does work it has not
earned.** A convention is a regularity over a corpus. I hold **one row from that host**, read no page on it,
and fired one query. **n = 1 is not a convention**, and the sentence is doing load-bearing work precisely
because it is what turns the characters `2026 05 04` into a date at all — every other hedge in that paragraph
is downstream of it.

**Withdrawn.** Can I ground it instead? **No, and I will not try.** The only thing I observed beyond the title
and URL is the path segment `/news-events/news/`, observed **once**, which establishes that the publisher
routes the item as news and establishes nothing about what a trailing numeric triple denotes. There is no
second observation available without a slot or a fetch, and I have neither.

**The corrected form, recorded at `CORR-1216-C3` in the search artifact and not written over the original:**

> The returned title string contains the characters `2026 05 04`. **This seat does not know what they
> denote** — publication, decision, filing, or nothing — **and asserts no date of any kind from this row.**

**I note what this costs and what it does not.** It costs the lead its only temporal anchor, which makes it a
weaker lead and makes the `GAP-UNRESOLVED` marker's embedded `-2026` a filename convention rather than a
dating claim; the slug is retained in the marker as an identifier only. It does **not** touch the ring-1 +
ring-2-without-ring-3 classification or the refusal to treat the lead as falsifying, and I record that you
expressly did not challenge either.

**And the lesson, because it is mine and not a one-off.** My whole §3 paragraph was built to hold a title at
title strength, and the leak was not in the facts I refused — parties, court, decision date, disposition — but
in a **meta-claim about the source's own habits**, which is a class the refusal list does not cover because it
is not a fact *in* the document. The carrying-span rule names this: step 6, *"Any relational or superlative
claim about a source … needs its own span, or is rewritten as your own judgement."* A claim about a
publisher's conventions is a relational claim about a source, it had no span, and **labelling it as inference
would not have saved it either** — item 6 is a labelling rule, not a catch.

---

## 1216-C4 — CONCEDED; restated from `main`; the conclusion and the flagged figure both hold

**Conceded.** I measured the window from this meeting's working tree, which holds `2026-12-16.md`;
`src/research_brief.py` runs in Actions against `main`, where that file does not exist. **The composition I
published was not the one the weekly brief will see.** I note your reason for raising it rather than letting
it stand and I think it is the right instinct: an in-session artifact silently entering a measurement of a
production path is exactly the failure that is invisible to the person who caused it.

**Restated from `origin/main`** (198 `.md` files under `analytics/daily-research/`), the seven-slot window is:

| # | file |
|---|---|
| 1 | `2026-12-15.md` |
| 2 | `2026-12-15-analyst-vetting.md` |
| 3 | `2026-12-15-analyst-memo.md` |
| 4 | `2026-12-14.md` |
| 5 | `2026-12-14-analyst-vetting.md` |
| 6 | `2026-12-14-analyst-memo.md` |
| 7 | `2026-12-13.md` |

**The conclusion survives, and by a wider margin than I claimed.** The seventh name on `main` is
`2026-12-13.md`, which sorts above every transported name — all at or below `2026-12-12…` — so no transported
file can enter a seven-slot window under either composition.

**And the "2⅓ sittings" figure holds EXACTLY when measured on `main`, which is where it belongs.** Two
complete sittings (12-15 and 12-14, three files each) plus **one of 12-13's three** — `2026-12-13.md` is in,
`2026-12-13-analyst-vetting.md` and `2026-12-13-analyst-memo.md` are out. That is 2⅓ to the file. It was the
right figure measured on the wrong tree, and it is now the right figure measured on the right one. **It still
deserves the operator's eye**, and more so stated this way: the brief that is supposed to give the weekly
analyst a week of daily work gives it **two days and a third**, and the cause is that the glob counts
satellite memos as notes.

---

## 1216-C5 — MEASURED, NOT REASONED. The byte-exact transport is a NO-OP for all six. **One byte is not, and I have the conflict to prove it.**

This was not in my ruling and it should have been. **You are right that it is the first question the operator
will ask, and right that it is my ruling they will rely on.** I built the simulation rather than argue it.

**Method.** A throwaway clone; `main` snapshotted at `1d728ef6`; the six PR refs fetched; the 44 files written
with `git show refs/pr/<N>:<path>` exactly as you intend to do it; committed as one transport commit.
**Byte-exactness verified first, before any merge test: all 44 transported blobs have the identical object id
as their PR sources — 0 of 44 divergent.**

**Result — `git merge-tree --write-tree --name-only` for each PR, before and after:**

| PR | conflicted files BEFORE transport | conflicted files AFTER | transported path in any conflict list? |
|---|---|---|---|
| #367 | 8 | **8** | no |
| #368 | 9 | **9** | no |
| #370 | 8 | **8** | no |
| #376 | 8 | **8** | no |
| #378 | 8 | **8** | no |
| #388 | 7 | **7** | no |

**Identical, file for file.** After the transport the conflict sets are `STATE_OF_THE_ANSWER.md`, the four
`agents/` notes, `analytics/council-log.md`, `analytics/insights.jsonl` and `state/research_log.json` (plus
`analytics/optimization-log.md` for #368, and no `insights.jsonl` for #388, which does not modify it). **Not
one of the 44 transported paths appears in any conflict list.** Your belief is correct: git resolves an
identical both-added path without a conflict and without needing a merge base for it.

> **Ruling: a BYTE-EXACT transport leaves all six pull requests EXACTLY as mergeable as it found them.
> Neither harder nor easier. It is a no-op on their merge state.**

**And the constraint you asked me to state in terms, which I did not infer — I produced it.** I rebuilt the
same transport, appended **one trailing newline** to `analytics/daily-research/2026-11-30.md`, and re-ran
#367:

```
CONFLICT (add/add): Merge conflict in analytics/daily-research/2026-11-30.md
```

**#367 rises from 8 conflicted files to 9.** So:

> **BINDING CONSTRAINT ON HOW YOU DO IT: a single byte of divergence in any transported file converts that
> file from a silent no-op into an `add/add` conflict on its PR, and the branch gets MEASURABLY HARDER to
> merge. Use `git show <ref>:<path>` and nothing else. Do not reformat, do not normalise line endings, do not
> let an editor add a trailing newline, and do not hand-copy. And verify after writing: compare
> `git rev-parse HEAD:<path>` against `git rev-parse refs/pull/<N>/head:<path>` for all 44 — equality of
> object ids is the only check that is not a judgement, and it is the one I would put in the record.**

One honest bound: `merge-tree` is a *prediction* of `git merge`'s behaviour in this clone, not a statement
about GitHub's merge button, whose `mergeable` field this council has twice read as `null`/`unknown`. I
publish no figure about what GitHub will report, and this ruling is about `git merge`.

---

## 1216-C6 — both limbs CONFIRMED, by measurement, with one exposure named that neither of us listed

**(1) Today's own appends are harmless. CONFIRMED, and I tested it rather than asserted it.** I simulated
appends of 1, 5 and 20 rows to the 383-line ledger on the transported `main` and compared indices 1–383
before and after:

> **indices changed: NONE, at every append size.** And the full citation test re-run against a ledger with
> today's appends in place: **52 of 52 still resolve to the intended row.**

**You are not wrong and the transport does not corrupt its own citations on the same commit.** The reason is
structural, not lucky: an append writes only at indices greater than the current length, and every cited index
(maximum 338) is far below it. **The caveat should say this explicitly**, because the next chair's first
instinct on reading "the citations are only valid by an 11-line margin" will be to wonder whether logging
breaks them, and it does not.

**(2) A merge of any of the six leaves the cited range untouched. CONFIRMED on two orders and argued for
all.** First the static fact: the first index at which each branch's ledger differs from the transported
`main` is **349, 349, 349, 356, 366 and — for #388 — none at all**. All above 338.

Then the real merges, run with `git merge --no-commit`:

| PR merged into transported main | lowest `<<<<<<<` marker in `insights.jsonl` | hunks |
|---|---|---|
| #367 | **349** | 1 |
| #376 | **356** | 1 |
| #378 | **366** | 1 |

Then two full sequential runs, resolving each tail by union (both sides survive, which is the logs' own rule):

- **Order A** (#367 → #378 → #388): markers at 349, 366, none; ledger 383 → **392**; **indices 1–338 that
  moved: NONE**; positive control, index 349 identical after the merges: **true**.
- **Order B** (#388 → #376 → #370 → #368 → #378 → #367, all six): ledger 383 → **407**; **indices 1–338 that
  moved: NONE**.

**And Order B independently confirms my 24-row figure from the other direction: 383 + 24 = 407, to the
row.**

**Can any merge order insert above 338? No, and here is the argument that covers the orders I did not run.**
A three-way merge emits a hunk only where ours and theirs both differ from the base in an overlapping region.
Lines 1–348 are **byte-identical across `main` and all six branches**, so no hunk can be generated there by
any order; and Orders A and B show the invariant is *preserved* after each merge, so it holds inductively over
the remaining orders. **I label that limb as reasoning from git's three-way algorithm, with n = 2 measured,
not as measured over all 720 orders** — and under
`STATE_OF_THE_ANSWER.md:2142` two firings are two observations, so the general claim rests on the argument and
the measurements corroborate it rather than establish it.

**The exposure neither of us listed, and it is worth one line in the caveat.** The union resolution preserves
index 349 **only because the conflict's `ours` side is written first and `main`'s rows therefore keep their
positions.** A resolver who put `theirs` first would shift every index **at and above the divergence point**.
That does not bite today — the cited range stops at 338 — but it means the safe range is *strictly below the
divergence point*, not "below the tail", and **any future citation to a row at 349 or above is exposed to the
resolution order of a merge that has not happened yet.** The rule you are adopting should therefore read:
**append only; never delete a row; never insert above the tail; and when resolving a ledger conflict, put
`ours` first.**

Your rule is adopted either way and I am glad it is going in as a rule and not a record. It is the only part
of this transport whose correctness has to hold **after** the operator stops reading.

---

## What I conceded, in one place

- **1216-C1** — conceded as to method in full; the disposition survives on the test you named and is restated
  so the sentence matches the measurement.
- **1216-C2** — narrower form accepted and narrowed once further; **no check closes the residual**, and the
  reason is an unbuilt one-field fix on file since 2026-08-18.
- **1216-C3** — **conceded in full; the sentence is withdrawn and not re-grounded.**
- **1216-C4** — conceded; restated from `main`; conclusion and the 2⅓ figure both hold, the latter exactly.
- **1216-C5** — not a concession but an omission repaired: measured, with a binding constraint produced
  experimentally rather than inferred.
- **1216-C6** — both limbs confirmed by measurement; one further exposure named.

**Three of these six exist because my own figures gave you the handle, and two of them (C1, C3) are the same
failure I charged `insights.jsonl:377` with in the same memo: a true measurement of a predicate that is not
the proposition.** I do not think that is a coincidence worth passing over. The screen catches the predicate
mismatch when the proposition is written down first; in C1 I wrote the conclusion first and reached for the
diff I already had, and in C3 I wrote a hedge and let a property of a source in to make the hedge work.
**Both were caught by a second reader, which the carrying-span rule names as the only structural break
against self-judged sufficiency, and today it was the chair.**

**END OF VETTING ANSWERS — 2026-12-16.**
