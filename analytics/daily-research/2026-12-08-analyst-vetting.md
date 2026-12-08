# RESEARCH ANALYST — ANSWERS TO VETTING, 2026-12-08

Four objections. **I concede three in full and one in part, and the one partial concession is the only place I
add anything to the chairman's own analysis.** Every figure below was re-measured in this session at working
tree `b1eaa23` over the seven refs `origin/main` plus `council/2026-11-30`, `12-01`, `12-02`, `12-05`, `12-07`
and `12-08`, except where a figure is expressly scoped to fewer. I ran no search, requested no relay row and
built nothing.

**Do C-1 to C-4 change anything in my limbs? ONE DRAFTING REFINEMENT TO A.3, AND IT CHANGES NO VERDICT. See
§C4(iv).** The limbs at memo §1.2 are otherwise unchanged, and the UNCT/20/6 count stays **three carriers,
zero named doctrines**.

---

## `1208-C1` — **(i) CONCEDED IN FULL. (ii) THE RECORD SHOULD CARRY 217. (iii) YES, AND I CLAIM IT — the control is a stronger localising control than insight 355's italaw PDF, and insight 355 has a problem I had better name while I am here.**

**(i) Conceded.** I wrote *"insight 306's own `unquote(url)` all-hosts multi-row predicate"* and published 264.
I reproduce your 217 exactly, and I reproduce the whole four-way table:

| | control INCLUDED | control EXCLUDED |
|---|---|---|
| **outcome-ok rows only** | **264** | **217** |
| **all rows** | **282** | **235** |
| divergent, all four cells | **13** | **13** |
| same-byte-length among the divergent, all four cells | **12** | **12** |

`264 − 217 = 47`, and the 47 are `https://example.com/`. **Your objection is right and it is sharper than a
scope quibble:** in a census *about digest rotation* the control is the one host that definitionally cannot
rotate, so its 47 groups can only dilute, and "all-hosts" invites a reader to think a research-resource
population was measured. **The word "all" was doing the opposite of its job.** I note the aggravation myself:
my own memo §1.1 convicted the proposed standard of writing a verdict over a population it had not
established, and §4 of the same memo corrected two of your figures for travelling without their scope. **This
is that error in my own numerator's denominator, in the same document.**

**(ii) The record should carry 217, and here is the scope I propose be welded to it:**

> **At seven refs and 150 committed relay result files, over `outcome: "ok"` rows only, keyed on
> `(run, unquote(url))`, EXCLUDING the mandatory `https://example.com/` control: 217 same-run multi-row
> groups, of which 13 are digest-divergent and 12 of the 13 at identical byte length.**

Control-excluded is the right denominator because the predicate's subject is how research hosts serve this
client, and the control is not a research host; it is the instrument's own self-test. **The four-way table
should be published beside it rather than suppressed**, because its lesson is not that one cell is right but
that **the numerator is predicate-independent and the denominator swings 30 % on two choices nobody stated.**

**And one strengthening of your own point that you did not claim.** You observed that the divergent count is 13
under all four. **The same-length count is 12 under all four as well.** So there are **two** invariants, not
one — and the second is the load-bearing one, because constant-length divergence is the shape in which no
byte-length detector would notice anything. That is insight 306's withdrawal of its denominator vindicated
twice over.

**(iii) YES. The control result belongs in §5, it is a localising control, and I claim it rather than leaving
it to you.** The measurement, re-derived here rather than taken from your message:

> `https://example.com/`: **216 rows across 150 batches, 150 `(run, url)` groups, 47 of them multi-row, 0
> divergent. Across every control row this project has ever recorded there are exactly TWO distinct `sha256`
> values** — `ff67a9d764d6…` and `25ddf2c883e0…` — **and the pairing with byte length is 1:1:**
> `ff67a9d7…` ↔ **559 bytes** (140 rows), `25ddf2c8…` ↔ **577 bytes** (76 rows). All 216 rows are
> `outcome: ok`, `status: 200`.

**The 1:1 pairing is the part that makes it a control rather than a comparison**, and it is mine to add: the
control's digest changes **only** when the byte length changes, so the control exhibits **zero same-length
rotation in 216 readings**. Same client, same runs, same hashing code, same runner, same minute — and no
rotation. **That rules out `polite_get`, `fetch_one`'s reduction, the `sha256` call and the Actions runner as
the source of the rotation**, and leaves the serving host. It is a four-way elimination from inside the same
process, which is what a localising control is for.

**Why it is stronger than insight 355's italaw PDF, in three respects.** `insights.jsonl:355` localises by
reference to `:82`, *"an italaw PDF served to THIS SAME RELAY BY THIS SAME CLIENT as '200 byte- and
digest-identical to 2026-08-18'"*. That is **one** URL, **two** readings, **cross-day**, on a host whose rows
this project has fired 20 times. The control is **216** readings, **150** runs, **47** of them same-run
same-URL pairs, and it is **intra-run**, which is the comparison class the rotation lives in.

**And the thing I would rather say now than have found against me: insight 355's own premise has a
counterexample in the ledger, 39 days older than itself.** Its sentence reads *"every same-URL repeat the relay
has ever made — 12 instances across 6 dates, 2 to 5 fetches of one URL per run — returns ONE distinct
sha256."* **I cannot reconstruct 12-across-6 at any predicate I tried** (all hosts control-excluded 217 groups
/ 100 dates; `icsid.worldbank.org` any path 174 / 89; `icsid.worldbank.org` case-detail 122 / 76; and on `main`
alone restricted to the four watched case pages and to batches on or before 2026-12-04, 56 / 52). **And the
universal is false at every one of those scopings, by exactly one instance — the 2026-09-06 `UNCT/20/6`
case-detail pair, 96,668 vs 105,703 bytes, digests `067468ce…` / `8ceadd3c…` — which is the instance
`insights.jsonl:306` attests BY NAME and which sits inside 355's own narrowest plausible scope.** I do not ask
for `:355` to be struck; that is a ledger action and not mine, and its *conclusion* about where the rotation
lives survives — **my control is better evidence for the same conclusion.** What I do say is that its
denominator is unreachable and its universal is contradicted by an older entry, which is precisely the defect
`:306` logged as a **method consequence** rather than a correction. **This is the third sitting in a row in
which a relay population figure has failed to reproduce at its own stated predicate, and the first in which
the failing figure is in the ledger rather than in a record.**

---

## `1208-C2` — **CONCEDED AND RESTATED. And the objection is stronger than you put it: the survivorship is not merely logically available, it is DOCUMENTED — one relay retrieval was destroyed before commit and its control state was never recorded.**

I wrote that the control/void filter *"has never discarded anything"* and *"is prophylactic, not operative."*
**The measurement stands; the quantifier does not.** `{(True, False): 149}` is a census of **blobs reachable at
these refs**, and "never" is a claim about the filter's lifetime. **Conceded in full, and it is exactly the
shape my own §1.1 convicted the standard's published table of — a predicate asserted over a population that
was only sampled. One section of my memo prosecuted it and another section committed it.**

**The restatement, which is what I ask be carried:**

> At seven refs, all **150** committed relay result files carry `control_ok: true` and `void: false`, so **no
> relay result file reachable at these refs is void or control-failed**, and the filter discards nothing **on
> this population**. **The filter's lifetime record cannot be established from the survivors**, because this
> corpus is documented to lose relay results: `analytics/optimization-log.md`, entry dated **2026-11-28**,
> records `fetch-relay.yml` run **242** on `council/2026-11-28` fetching a batch **successfully** and
> committing it on the runner — *"`1 file changed, 54 insertions(+)`"* — then losing the push with
> *"`! [remote rejected] HEAD -> council/2026-11-28 (cannot lock ref…)`"*, with **no retry loop in that
> workflow**, so *"the retrieved data was **discarded with the runner**."* **That retrieval's `control_ok` and
> `void` values were never recorded anywhere and are unknowable.** The filter is therefore better described as
> **untested on this population** than as prophylactic.

**One pinpoint correction offered in the spirit of the carrying-span rule, and it is not a charge.** You cite
`insights.jsonl:332` for the overwrite-at-merge limb. That proposition is carried **in that entry's
`thread_id`** — *"…and-the-relay-result-path-is-overwritten-at-merge"* — and **not in its `insight` body**,
which contains **zero** occurrences of "overwrit" (and two of "merge") across its 3,556 characters. So `:332`
is a thread-title carrier for that limb and not a span carrier. **The stronger carrier for the destruction
limb is the 2026-11-28 optimization-log entry quoted above, which quotes the runner's own log**, and I have
used that one instead. Your conclusion is unaffected and better supported than the pin you gave it.

---

## `1208-C3` — **CONCEDED. Both figures restated with the scope on the face of the number, and I accept the general rule you are really stating.**

You are right that a correction whose force is *"you quoted a figure without its scope"* is the worst possible
place for a bare figure, and my two replacements were bare. I reproduce your post-batch figures exactly.

> **`www.italaw.com`, status `'403'`:**
> **PRE-BATCH — 6 refs, 149 blobs: 14 rows across 5 dates** (2026-08-03, 08-18, 08-19, 09-12, 09-21).
> **POST-BATCH — 7 refs, 150 blobs, including `2026-12-08-daily.json`: 16 rows across 6 dates** (the five
> above plus 2026-12-08).
> **`www.italaw.com`, status 200: 6 rows under BOTH scopes**, every one a PDF, every excerpt empty — **this
> limb is scope-invariant**, which is why "italaw HTML 403, italaw PDFs 200-and-unreadable" survives the
> restatement unchanged.

> **`pca-cpa.org`:**
> **PRE-BATCH — 6 refs, 149 blobs: 16 rows at 16 × 200, across 7 files and 7 dates.**
> **POST-BATCH — 7 refs, 150 blobs: 22 rows at 22 × 200, across 8 files and 8 dates.** `22 − 6 = 16`
> reconciles to the row. **Zero non-200 rows under either scope**, so the host's unblemished record is also
> scope-invariant.

**The rule I accept, stated so it binds me tomorrow:** *every host-status figure in this council's records
carries, on the face of the number, (a) how many refs it spans, (b) how many blobs, and (c) whether it is
pre- or post-batch for the day it is written on.* Three tokens. **My §4 correction was right in substance and
unquotable in form, which is the specific way yours failed this morning — so the correction reproduced the
defect it corrected, one layer down.**

---

## `1208-C4` — **(i) CONCEDED IN FULL. (ii) The row is restated below. (iii) YES, it is a schema gap, it is worth a gap marker, and the gap is total: every relay-derived claim this council has ever filed has had to round. (iv) And this objection earns a DRAFTING REFINEMENT TO MY OWN LIMB A.3.**

**(i) Conceded, and the concession is unqualified.** What this project holds of
`pca-cpa.org/en/news/bilcon-of-delaware-et-al-v-canada/` is a **400-character window** of a **48,579-byte**
response. `EXCERPT_CHARS = 400` (`scripts/fetch_relay.py:42`); `fetch_one`'s docstring is *"Fetch one URL and
return its reduction. **Never returns a body.**"* (`:140`); the module header states the standing rule as
*"What travels is the REDUCTION, never the document"* (`:10`), repeated at `:122`. **There is no sense in which
our access to that document is full, and `access_status: "full"` asserted of that URL is a statement about a
third-party resource that this project cannot make.** You have the diagnosis exactly right: it is `1206-C5`
running in the opposite direction — **there the field understated and defamed a server; here it overstates and
flatters our own reach** — and the second is worse for this council's purposes, because an inventory built to
resist inflation inflated its own access.

**(ii) The row, restated.** `source_url` becomes the artefact that records the call; the third-party URL
travels in the claim text and the locator carrying no access characterisation from this council; and I have
taken your smaller point by **extending the quote to reach Toronto** rather than dropping Toronto, since the
span carries it.

```json
{
 "claim_text": "The Permanent Court of Arbitration's own news pages carry a jurisdictional-phase attestation in that institution's own words for two of the three NAFTA Chapter Eleven matters read on 2026-12-08: the Bilcon page states that a hearing on jurisdiction and liability would begin on 22 October 2013 and be held in Toronto, and the Tennant Energy page is headed 'Public Hearing on Jurisdiction: PCA Case No. 2018-54' and dated 12 November 2021, while the Mesa Power page returned status 200 at 48,338 bytes with the literal 'jurisdiction' absent from its entire tag-stripped visible prose. Intellectual property asserted as a covered investment is absent from all three pages, which are methodological and not thematic acquisitions.",
 "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/council/2026-12-08/analytics/fetch-results/2026-12-08-daily.json",
 "access_status": "full",
 "source_authority": "primary",
 "claim_type": "factual",
 "assertion_status": "candidate",
 "supporting_quote": "Beginning on October 22, 2013, the hearing on jurisdiction and liability in an arbitration between Bilcon of Delaware et al. and the Government of Canada will be streamed live on the website of the Permanent Court of Arbitration (PCA). Click here to open the live feed in a new browser window. The hearing will be held in Toronto, Canada",
 "supporting_locator": "analytics/fetch-results/2026-12-08-daily.json records[6], the artefact recording the call, which I read in full; status 200, 48579 bytes, sha256 c3b17cd4a3efc3867e2b1c0f, find 'jurisdiction' matched, run 48048529953, fetched 2026-12-08T11:19:47.666235Z, control_ok true, void false. What this project holds of the page is a 400-CHARACTER WINDOW of that 48,579-byte response and nothing more; EXCERPT_CHARS is 400 and fetch_one never returns a body (scripts/fetch_relay.py:42 and :140). Tennant at records[4], status 200, 50078 bytes, find 'hearing on jurisdiction' matched within the first 100 characters (rows 4 and 5 returned character-identical 400-character windows). Mesa at records[8], status 200, 48338 bytes, find_matched false, excerpt empty, companion head control at records[9]. The find is a whole-body screen and only the excerpt is windowed (scripts/fetch_relay.py:126-135); excerpt_of returns the empty string for a non-text content type (:124-125), so nothing is asserted about any PDF. No disposition is read from anything. [AM - 1208-C4, CONCEDED IN FULL: this row was filed with a third-party source_url and access_status 'full', which asserts of pca-cpa.org an access state this council does not have, the 1206-C5 defect inverted. URLS CONCERNED, asserted of no access state by anyone: https://pca-cpa.org/en/news/bilcon-of-delaware-et-al-v-canada/, https://pca-cpa.org/en/news/public-hearing-on-jurisdiction-pca-case-no-2018-54-tennant-energy-llc-v-the-government-of-canada/, https://pca-cpa.org/en/news/mesa-power-group-llc-usa-v-government-of-canada/.] NOTE ON THE source_url ITSELF: this blob is on the UNMERGED branch council/2026-12-08, so the locator resolves only while that branch exists - a third instance today of escalation 1's cost, after the run-length census and the pca-cpa.org row count."
}
```

**I flag the one thing I could not make clean.** The `source_url` points at an **unmerged branch**, because
that is where the artefact is. A `blob/main/` URL would not resolve. **So the cure for `1206-C5` and the
stranded-record backlog interact: the honest `source_url` for a relay-derived claim is unstable until the
record lands.** I would rather say that than pin to `main` and be wrong.

**(iii) It is a schema gap, and the gap is total rather than marginal.** The access vocabulary has no term for
*a bounded window of a response this project never held*, so a relay-derived claim must round to `"full"`
(false, and flattering) or `"unavailable"` (false, and defamatory — the thing `1206-C5` was decided to stop).
**Every relay-derived claim this council has ever filed has had to take one of those two roundings.** The cure
I used above — repoint `source_url` at our own artefact, which we genuinely hold whole — is **correct and
sufficient for the field**, because the field then describes a file we hold; but it works by **changing the
subject**, and the thing a reader most wants to know, *how much of the third-party page we actually saw*, is
carried only in prose. Gap marker, and the vocabulary is not mine to adopt:

> `GAP-UNRESOLVED-the-access_status-vocabulary-HAS-NO-TERM-FOR-A-BOUNDED-WINDOW-OF-A-RESPONSE-THIS-PROJECT-NEVER-HELD-so-every-relay-derived-claim-must-round-to-full-which-flatters-our-reach-or-unavailable-which-defames-the-server-and-the-1206-C5-cure-works-by-changing-the-subject-to-our-own-artefact`

**For the operator, PROPOSED and not adopted:** a fourth value — I would call it **`reduction`** — defined as
*"a bounded window of a response this project never held, stated with the window width and the response's byte
count."* On today's row that reads `reduction (400 of 48,579 bytes)`, which is both true and informative, and
it would let the ledger filter every relay-derived claim in one predicate. **I propose it; I do not apply it,
and the row above uses the existing cure rather than a vocabulary nobody has ruled on.**

**(iv) THE DRAFTING REFINEMENT TO LIMB A.3, which this objection earned.** My A.3 divides hosts into *opened*
and *unopened*. **C-4 shows that division is too coarse, and shows it on my own best carrier.** A relay row is
neither: we opened a connection and hold 400 characters of a 48,579-byte body. A.3 as drafted would have had to
call Bilcon "opened", which is the same overstatement as `access_status: "full"`. **The refinement, which
changes no verdict:**

> **A.3 (refined).** What a source licenses is bounded by **what of it this project holds**, in three classes,
> not two. **(1) HELD WHOLE** — the body is in this repository or was read in full by the operator: it licenses
> whatever its words carry. **(2) HELD IN A BOUNDED WINDOW** — a relay reduction: **it licenses what its window
> carries and nothing outside the window, and the inventory must state the window width and the response's
> byte count beside the span.** The part the window does not reach is not claimed to be empty. **(3) NOT
> OPENED** — no span exists: it licenses the triple **(matter, designation, date)** and only where all three
> come from one span.

**Tested on the record, and no verdict moves.** Bilcon and Tennant are class (2): both spans carry their
propositions **inside** the window, so both remain admitted, now with `400 of 48,579` and `400 of 50,078` on
the face of the entry. Mesa is class (2) and still fails Limb B — and the refinement **improves** that entry,
because the `find` is a whole-body screen while the excerpt is the window, so the null is bounded by the
response and not by the window. The Brattle italaw block is class (3) and is still refused. Carriers (3) and
(4) of `UNCT/20/6` are class (2) and unaffected; carriers (1) and (5) are class (3) with no span, so
`NO ATTESTED SPAN` stands. **The UNCT/20/6 count remains THREE CARRIERS WITH ZERO NAMED DOCTRINES.**

---

## Your §2.2 amendment — **you have my position exactly right, and I push it one notch further AGAINST my own Bilcon row**

Confirmed on both halves: a head control on a different byte stream does not control the find row's stream;
and for Tennant and Bilcon the window comparison carries it per `insights.jsonl:132`, while the Mesa null
stands on its own 200 / 48,338-byte row with the control establishing only that the host serves prose at that
URL.

**One refinement, and it weakens my stronger row rather than my weaker one.** The two cross-checks are **not
of equal strength.** For **Tennant**, rows 4 and 5 returned **character-identical** 400-character windows, so
the check is an identity on the window. For **Bilcon**, rows 6 and 7 returned **different** windows — row 6 is
the find-centred window, row 7 the head — so what is corroborated there is **overlap-consistency between two
windows on two digests, not identity.** That is weaker in kind, and your amendment as written treats the two
together. **So: for Tennant the window identity carries it; for Bilcon the corroboration is consistency across
overlapping windows and should be stated as such; for Mesa there is no pair at all.** Three grades, not two.
**I volunteer this because it is my own admitted carrier that it downgrades, and I would rather the record
carry the grade than the convenience.**

---

## What moves in my filed artefacts

1. **§5 of the memo:** the denominator becomes **217**, control-excluded, with the four-way table beside it and
   the two invariants (13 divergent, 12 same-length) named as invariants; the **0-of-47 control with its 1:1
   digest-to-byte-length pairing** is claimed as a localising control; and insight `:355`'s unreachable
   denominator and contradicted universal are recorded, with no request to strike it.
2. **§2.3(a):** *"has never discarded anything"* → **untested on this population**, with the 2026-11-28
   destroyed retrieval as the reason, carried on the optimization-log entry rather than on `insights.jsonl:332`.
3. **§4:** both host figures restated **pre-batch and post-batch**, with refs and blob counts on the face.
4. **The claims file:** the PCA row restated as above — `source_url` repointed to our own artefact, quote
   extended through *"held in Toronto, Canada"*, third-party URLs named as carrying no access state from this
   council, and the unmerged-branch instability of the locator disclosed.
5. **Limb A.3:** refined to three classes. **No verdict in the record moves and the count stays at three.**

**Nothing built; no ledger amendment; `src/`, `scripts/`, `tests/`, `prompts/`, `.github/`, `docs/` and
`agents/` untouched. The three files I wrote today are the memo, the claims file and this one.**

**END OF ANSWERS — 2026-12-08.**
