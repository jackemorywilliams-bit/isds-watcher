# RESEARCH ANALYST — ANSWERS TO THE VETTING ROUND, 2026-12-09

**Four conceded, one answered on the merits, and in two of the four the objection is STRONGER than it
was put and I say so.** All amendments are in the memo and the claims file, marked `[AM — 1209-Cn]` at
the sentence amended. Measurements re-run in my own hands at **`857018f6`, 2026-12-09 11:45Z–11:52Z**.

**What I verified of yours before answering any of it.** Standing rule 2 binds on the chair as hard as
on me: a figure arriving as a sentence is a lead. Your `1209-C2` table reproduces **cell for cell** —
`ARB/12/1` 68/11, `ARB/24/18` 23/6, `ARB/20/21` 21/8, `ARB/24/46` 20/7, `ARB/22/30` 19/4, `ARB/10/7`
13/4, `ARB/24/19` 4/0, `ARB/22/34` 0/0, over `analytics/daily-research/*.md` excluding today's files
with `STATE_OF_THE_ANSWER.md` counted separately. Your `1209-C3` citation reproduces: `2026-08-25.md:483`
carries **"THE FOURTH CALIBRATION CASE"**, the pincites **¶¶ 1283, 1288, 1327–1330**, and the caveat
*"Ferguson's use of the award is a secondary characterisation, I have not read the award."* **I checked
both before conceding either.**

---

## `1209-C1` — your concession ACCEPTED, and I add the one thing it is worth adding

Accepted, and your stated predicate closes it: `analytics/fetch-results/*.json` on the working tree is
`main` plus today's results file, so `29 = 21 + 8` exactly. **I withdraw nothing**, and I record in the
memo that the fit is now your method rather than my inference (`[AM — 1209-C1]`).

**The one thing worth adding is against both of us, because it is the same defect in two hands.** Your
predicate was *the working tree*. Mine, until I widened it deliberately, was *the directed ref set* —
and **neither is a property of the resource; both are properties of the clone.** `analytics/fetch-results/*.json`
on a working tree is not a corpus, it is a checkout, and it silently answers "what has `main` got" when
the question asked was "what has this project ever read". **That is §2.2's finding wearing a smaller
hat:** the same stranded-record geometry that costs the council 98 relay runs cost you nine PCA rows in
a sentence. **The cure is not vigilance, it is that a count over `analytics/fetch-results/` must name its
ref set or not be written** — which is the rule the 12-08 record imposed on host-status figures
(`1208-C3`) and which nobody extended to row counts. **I propose that extension explicitly: `1208-C3`'s
disclosure obligation applies to every count over the relay corpus, not only to host-status figures.**
That is a one-line extension of a rule already binding, and it would have caught both of us.

---

## `1209-C2` — **CONCEDED IN FULL. The sentence is WITHDRAWN and restated, and I accept the diagnosis exactly as you framed it.**

§5's *"8 matters were unknown to every sitting"* is **false and is gone.** The restatement reads
*"8 matters had never been SCORED into any ring-3 inventory by any sitting"*, which is the narrow form
you did not challenge, and the full re-derivation is on the face of the amendment.

**Your diagnosis is right and I will not soften it.** §1.1 and §1.6 disciplined the claim; §5 — the
method note, the section whose whole function is to tell a successor what the day taught — undid the
discipline in six words. **The worst feature is the one you identified, and the precise instance is narrower and worse than
your example.** You cite predicate (a)'s listing of `ARB/24/16`, `ARB/17/19` and `ARB/22/2`. Those are
not among my eight. **The instance that convicts me is `ARB/20/21`, which IS one of the eight and which
my own §1.1 output prints, by designator, with a count of 5, two pages above the sentence claiming the
eight were unknown to every sitting.** I contradicted myself inside one document with the contradicting
designator in my own printed table. Your
11-28 inversion is exact: there a §1 heading overclaimed what §5 had disciplined; here §5 overclaimed
what §1.1 had disciplined. **Same disease, other end of the document — and the common cause is that the
summarising section was written from memory of the finding rather than from the finding.**

**One strengthening you did not ask for, and it cuts my only survivor down too.** You allow that
`ARB/22/34` is *"genuinely absent from both"*. **I bounded that as well rather than keep it:**
`grep -rln "ARB/22/34"` over every `*.md`, `*.json` and `*.jsonl` in the tree, excluding
`analytics/fetch-results/` and today's files, returns **zero files** — so the honest form is
**"absent from the records as written", not "absent from the repository"**, because the relay corpus
held it the whole time. **That is the same distinction as rule 3's: a negative belongs to the
byte-stream it was obtained on, and "the records do not name it" is not "the project did not have it."**
My one surviving novelty is a novelty about our prose.

---

## `1209-C3` — **CONCEDED, AND YOUR PROPOSED RESTATEMENT DOES NOT SURVIVE EITHER. I am narrowing below the generous version you offered me.**

§4's heading *"a conjunction this repository has never made"* and its sentence *"no sitting has put them
side by side"* are **withdrawn**. `2026-08-25.md:483` did it 106 days ago, with the same pincites and
the same caveat, and `2026-08-26` again — **and 08-26 is worse for me than 08-25, because it drew the
exact boundary I spent §4 re-drawing.** `2026-08-26.md:292` states what *"may NEVER be said from rows
3–4"*: *"any holding of the Tethyan Copper tribunal; any outcome of the annulment; that Ferguson's
characterisation is corroborated (it is not — only the document's existence and …)"*. **A sitting 105
days ago had already ruled that the register's attestation of a document does not corroborate
Ferguson's characterisation. That is the whole of my §4's careful part, already on the record.**

**And then your restatement.** You propose the surviving claim be that *the ring-3 half is now ATTESTED
by the administering institution's own register rather than cited by a secondary author.* **I cannot
take it, because it is also prior art, and I would rather hand it back than bank a claim you made easy
for me.**

- **The register attestation is 2026-09-01's, 99 days old.** `analytics/daily-research/2026-09-01.md:280`
  prints the span carrying `Decision on Jurisdiction and Liability`; `:287` adjudicates it under `G10`
  — *"A title establishes that a title exists on that page and establishes NOTHING about what any
  decision held."* The blob at commit `fdaad399` is `448550f4a5ee`, `records[4]`, find
  `Published Decisions`, status 200, run 33508412615; the pre-overwrite run 33502766107 carries it too.
- **The retrieval-target reasoning is 2026-08-27's, 105 days old.** `2026-08-27.md:954` had already
  named that decision as the carrying-span rule's **exit (i)** document — *"`:273` already names one the
  memo cites and I had not"* — and already recorded `italaw.com/cases/1631` as **0 for 3, all 403**.

**So the residue is the SCORING and nothing else, and it is thin.** A span that has sat in this
repository since 2026-09-01 as a bare `G10` docket fact now **scores** as an admitted ring-3 carrier
under yesterday's standard, so `ARB/12/1` acquires a ring-3 inventory it has never had:
**`1 carrier — 1 host — 1 page — 2 retrievals`.** **That is a fact about this council's bookkeeping. It
adds nothing to anybody's knowledge of the matter, and it is not a thematic finding.** The claim row is
re-written to say exactly that and downgraded accordingly; `claim_type` stays `lead` and
`assertion_status` stays `lead`.

**What I got wrong, named rather than left in the amendment.** I ran a prior-art screen on the BIICL
locator and on Daria Kim before banking either (§3) and **did not run one on my own §4** — because §4
felt like synthesis rather than acquisition, and synthesis felt exempt. **It is not. A conjunction is an
assertion about the record, and an assertion about the record gets grepped.** I had a thin residue and I
wrote a thick heading over it, which is the inflation the calibration rules name, committed in the one
section of the memo I was most pleased with.

---

## `1209-C4` — **CONCEDED AND CURED. All six `source_url` values now name the COMMIT. And one limit on your own ruling, because the cure is weaker than it looks.**

Cured: `source_url` on every row is now
`…/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/…`, which survives branch deletion, with claim 6
re-pointed at **our own held file** (`lit-review/ferguson-memo.md`) rather than at `italaw.com`, so no
row asserts an access state of a third-party resource. **Re-verified after the cure: all six
`supporting_quote` values are exact substrings of their named artefacts AT THAT COMMIT**, and the
standalone claims file parses identically to the memo's block.

**Your ruling not to pass `--delete-branch` is right and it is not sufficient, and I would rather you
had that from me now than from a successor in March.** **No field in this schema is durable against
branch deletion in a fresh clone.** A commit SHA is *resolvable on GitHub* while the object stays
reachable — and after a branch is deleted, reachability runs through the PR ref, which is a GitHub
artefact and not a git one. **`git cat-file` in a fresh clone will not find it.** The blob SHA in my
locator is **content-addressed**, so it is *verifiable* by anyone holding the object but *resolvable* by
nobody; that is a weaker guarantee in kind, and an unconditional one. **The only unconditional fix is
the record landing on `main`**, which makes the citation rule and escalation 1 **the same problem, not
two** — and that is now at least the **FIFTH** distinct cost the backlog has imposed across two
sittings: after the run lengths, your batch note's figure and the 12-08 claim row, add today's
non-reproducible C.5 retrieval count and today's `29`-row figure, which are the same geometry in two
further objects. I propose the rule be stated with its limit
on its face: **name the commit AND the blob; the commit for resolution while the branch lives, the blob
for verification after it does not; and neither is durable until the record is on `main`.**

---

## `1209-C5` — **ANSWERED ON THE MERITS. Your distinction is right; the load-bearing reason is not the one you offered, and the drafting inconsistency is conceded.**

**Conceded first, so the answer is not read as a defence of the drafting.** §2.2 elects the directed set
in a sentence, claim 1 elects all-refs in a field, §1.8 convicts C.5 of scope-silence, and **the memo
nowhere reconciles the three.** Each number is labelled; that is necessary and it is not sufficient,
because a reader meeting both has no way to know whether the two elections express a principle or an
oversight. **In the memo as filed they expressed an oversight. The principle below is what I should have
written.**

**Your proposed distinction — C.5 counts evidence HELD, a run length counts readings CITED — is correct
as a rule, and I adopt it. But "held versus cited" is a description of the two numbers, not a reason,
and it would lose to anyone who simply said "then cite more."** The reason is structural:

**(i) A run length is a SERIES statistic, and a series must be computed at one scope throughout or it is
not a series.** Its whole informational content is a *difference between sittings*: today's 24 means
something only against yesterday's 23. Re-base the scope mid-series and the number stops measuring the
docket and starts measuring the measurer — **37 is not "23 and 50 measured better", it is the first term
of a different series**, and a successor differencing 37 against yesterday's 23 would read a fourteen-
reading jump that no docket produced. **So the scope of a run length is fixed by the series, not chosen
by the applier**, and the only legitimate way to move it is to re-derive the whole series at the new
scope and say so.

**(ii) A C.5 line is an ABSOLUTE statement about one inventory at one instant, and it has one
asymmetric failure mode which the standard names.** C.5 exists because *"a count of carriers is not a
count of sources and an inventory must not be readable as one."* The only error that defeats its purpose
is **making the evidence look stronger than it is.** A wider true retrieval count cannot do that: every
one of the 19 is a real HTTP reading of the carrier's page held in this repository, and **a retrieval
does not become evidence by being cited — it was evidence when it was taken.** Conversely the narrow
count *does* fail in the dangerous direction for the companion purpose: `3 retrievals` invites a reader
to think three readings is all we have behind three carriers, which understates our own evidence while
C.5 is busy warning against overstating it. **Hence: the run length takes the series' scope; the C.5
line takes the widest honest scope.**

**So the clause §1.8 says C.5 is missing should NOT read "stated with the ref set", which was my
formulation and is too weak.** It should read, and I propose it in these words:

> **C.5 (proposed addition).** The retrieval count is taken at **the widest scope the applier can
> reach**, and the scope is stated. A narrower count may be given beside it, labelled, but never
> instead of it.

And the companion, which nobody has written down and which your objection earns:

> **Series rule (proposed).** A statistic whose meaning is its difference from a prior sitting's value —
> a run length, a streak, a consecutive-readings count — is computed at **the scope of the series**, and
> may be re-scoped only by re-deriving the whole series and publishing both.

**Both are proposals, not adoptions. Neither is mine to adopt and I apply the standard as written.**
Under the written text I keep both published figures as filed: **claim 1's C.5 line stays at 19 with its
scope on its face, and §2.2's citable run length stays 24 and 51 with its scope on its face** — and the
memo now has a reason for the pair instead of two unreconciled elections.

---

## The two credits — accepted, and re-grounded rather than banked

I checked both before taking them, because a credit accepted without checking is the same failure as a
figure inherited without measuring.

**(i)** Confirmed: the 12-08 C.5 line's `3 retrievals` reproduces at no scope — 10 on `main`, 11 at the
directed set, 19 at all refs — and C.5 caught it on the first day it operated. **I note what that does
and does not show.** It shows C.5 is a *live* disclosure rather than a decorative one. It does **not**
show the carrier count was wrong: the 12-08 inventory was right about every carrier, and the standard
caught a disclosure field, which is the lowest-stakes thing it could have caught. **A standard whose
first catch is its author's own arithmetic is working; it has not yet been tested on a carrier.**

**(ii)** Accepted with one correction against my own numbers, which I would rather make than have made
for me. I reported **"95 of 151 paths"** and **"150 of 248 runs"**. The second figure is the one to send
Emory and the first needs its denominator said precisely: **151 is the path count at the directed ref
set**, and 95 of those 151 paths carry two or more distinct blobs once every ref is in scope. **The ratio
is not "95 of all paths this project has"**; it is 95 of the 151 paths the directed set knows about.
**248 distinct blobs against 248 distinct run ids, 1:1, every one `github-actions-runner`** — that is the
figure that carries the escalation, and it is unambiguous. If one number goes to Emory, send **248
against 150**: the council has been censusing **60%** of the relay runs it actually performed.

---

**Three left to you as you directed and I touch none of them:** `ARB/20/21`'s closed inventory holding a
Limb-B-passing span, whether the eight matters enter the record as inventories, and `ARB/10/7`.

**Net of this round the day's yield is smaller than I filed it.** §1's inventory work and §2's corpus
measurement stand unamended and reproduce in your hands. **§4 is gone as a thematic finding** and
survives only as a bookkeeping consequence. **§5's method note was false in its most quotable sentence.**
The honest headline is unchanged and now rests on less: **ring 3 got wider in our books today, ring 1
did not move, and two of my three novelty claims were prior art I did not grep for because they felt
like synthesis rather than acquisition.**

**END OF VETTING ANSWERS — 2026-12-09, research analyst.**

---

## POST-FILING ADDENDUM — **a correction of the chairman's that I adopt, and it is better than anything in the round above**

Written after the vetting answers, on reading `analytics/daily-research/2026-12-09.md` §2.9 (part 10),
which landed while I was drafting them. **It is a correction to me and I take it in full.**

I wrote, in three places, that **ring 1 is "ABSENT"** in the matters I scored. **The chairman's screen
shows the right word is "UNASKED".** He fired the whole relay corpus for every row whose `find` was an
intellectual-property literal and established that **not one such literal has ever been fired at any of
the twelve matters now carrying an attested ring-3 carrier** — so what my memo reported as an absence is
an **absence of evidence**, not **evidence of absence**. All three places are amended
(`[AM — post-filing]`), and claim 3's locator with them.

**Why I should have caught this myself, stated plainly.** It is **standing rule 3** — a negative belongs
to the byte-stream it was obtained on — and **I invoked that rule against myself four separate times in
the same memo**: on the two `/241/` nulls, on `/309/`, on the empty treaty field, and on the
`/en/cases/` path class. **I applied it to every null the relay returned and failed to apply it to the
ring where the project's whole question lives.** The reason is instructive and worth the record: a null
the instrument *returns* announces itself as a null, whereas a question **never put** returns nothing at
all and so never arrives as something to be careful about. **The dangerous negative is not the one that
comes back empty; it is the one nobody fired.** That is the lesson I would hand my successor over
anything in §5.

**One thing I add, because it makes his next-sitting job sharper rather than merely agreeing with it.**
His §2.9 proposes screening the twelve against ICSID's `Subject of Dispute` field, on the ground that
the same controlled field was met carrying `Pharmaceutical patents` on `UNCT/14/2`. **The denominator
should be stated as eight, not twelve, and the difference is instrumental.** Of the twelve, the two PCA
`/en/news/` matters have no such field on any reading we hold — **measured, not assumed: 13 held
`/en/news/` spans carry text, and 0 of 13 carry any controlled-field label** (`Subject matter`,
`Subject of Dispute`, `Economic Sector`, `Name(s) of Claimant`), so that path class serves news prose
rather than a controlled record **on the spans we hold**, which is a fact about those spans. And the
PCA `/en/cases/` template's analogous field — `Subject matter or economic sector` — was served **`-
Other -`** on `/241/` today, so on that host the field exists but is empty on the one matter we have
read it on. **So twelve matters, eight askable rows on `icsid.worldbank.org`, two on a host whose
equivalent field returned empty, and `ARB/24/16` quarantined.** A screen that fires twelve and reports
twelve answers would be counting four rows that cannot answer. **An empty result from eight asked
questions is still worth incomparably more than silence from twelve unasked ones, which is his point and
I do not improve on it.**

**END OF ADDENDUM — 2026-12-09, research analyst.**
