# Research-analyst memo — 2026-12-14

**Seat:** research-analyst (Opus 5). **Branch:** `council/2026-12-14`.
**Measured at:** `3a71a31e97c53e3a51bfa18ad90006a202ecdb18` (HEAD of this branch when I read it; the
chairman committed parts 1 and 2 of today's record mid-session, so HEAD moved under me from
`1f75b40eda3d9e9f5e54cef7aa4f541560948970` while I worked). **`git diff --stat 1f75b40 HEAD --
analytics/fetch-results/` is EMPTY**, so every figure below holds at the chairman's census commit and at
mine, and the move is bookkeeping rather than scope.
**Commits made: none. Pushes made: none. Relay requests written: none.**

**Instrument status: taken from the chairman's session-open probe, NOT re-derived.** Fetch dead on both
instruments; relay alive and untouched by me; search alive. I attempted no `curl` and no WebFetch against
any host. Neither refusal is information about any ISDS resource.

---

## 0. The one-line version

**(a) reproduces exactly at three scopes and is not new; (b) the chairman's kill is CORRECT and his account
of why is correct in both limbs, with one enlargement; (c) is OUTSIDE the quarantine and is NOT the live
thing — it was observed, diagnosed and dismissed 89 days ago at `analytics/daily-research/2026-09-16.md:663`
by a seat that went looking for the same bombshell, and the analytical move it invites was already made on
this host at `insights.jsonl:341`.** I propose ONE insight and it is about neither the
census nor the matcher: it is that the 09-16 record left an express instruction to carry that diagnosis into
"any future carrier of the IP screen", the carrier exists, the carrier was subsequently edited, and the
sentence was still never written — which is why the chairman re-derived the observation today and offered it
as possibly the sitting's only live item. **Task 2 is a reasoned refusal: no batch is worth firing today, and
the refusal is measured.** Task 3: three of six calls fired, three nulls, three handed back, one duplication
reported against myself.

---

## 1. Task 1(a) — the coverage census

### 1.1 Reproduced, at my own scope, and then at a third scope the chairman could not reach

| scope | population | predicate | files/blobs | records | distinct `find` | distinct `CaseNo` | IP-literal rows | matters with an IP literal ever fired |
|---|---|---|---|---|---|---|---|---|
| **chairman's** | working tree at `1f75b40` | `analytics/fetch-results/*.json`, `control_ok: true` and `void: false` | 144 | 976 | 224 | 32 | 6 (CaseNo rows) | **2 — `ARB/24/16`, `UNCT/20/6`** |
| **mine, same scope** | working tree at `3a71a31` (byte-identical on this path) | identical | 144 | 976 | 224 | 32 | 6 | **2 — identical** |
| **mine, wider** | **every `analytics/fetch-results/` blob reachable from any ref in this clone**, superseded writes included | identical admission test | **147** | **1002** | — | **32** | **17** | **2 — identical** |

**The 32-matter list reproduces member for member** against the chairman's enumeration — no additions, no
omissions. The 2-of-32 numerator reproduces, and the split reproduces: `ARB/24/16` five literals
(`patent`, `trademark`, `trade secret`, `copyright` on blob `753a45a4`, plus `intellectual` on blob
`e749584b`), `UNCT/20/6` one (`patent`).

**The blob total as the checksum on scope, as 12-13 next step 6 requires — and it returns a null result that
should be said out loud.** The admission test `control_ok: true and void: false` **removed zero batches at
every scope**: 144 of 144 files and 147 of 147 reachable blobs are admitted. So 976 is simultaneously the
filtered and the unfiltered record total, and the filter is doing no work in this census. It is still right
to state it, because a successor must know it was applied; it is wrong to let it read as a narrowing.

### 1.2 Is `2 of 32` a coverage denominator stated correctly? The arithmetic yes, the POPULATION LABEL no

It is unambiguously a COVERAGE denominator and not a SENSITIVITY one — it counts matters at which a question
was ever *put*, which is the distinction 12-13 next step 6 earned, and it does not purport to measure what
the instrument would have detected had an asset been there. On that axis the chairman's framing is right and
is the correction his own 12-13 sitting asked for.

**But "the 32 ICSID matters the relay corpus has ever touched" overstates what the predicate selects, and it
overstates it in the direction that flatters the coverage.** The predicate is *a `CaseNo` recoverable from
the requested URL after percent-decoding.* The corpus demonstrably addresses matters whose designator is
carried only inside a returned **span**, with no `CaseNo` anywhere in the URL: the literal `ARB/24/16` itself
matched as a `find` on `https://icsid.worldbank.org/cases/content/tables-of-decisions/manifest-lack-of-legal-merit`
(`2026-09-12-zz-icsid-table-header.json`, `status 200`, page `sha256 64eb3f52bfc4`), and
`analytics/insights.jsonl:378` records that same register carrying the full caption-plus-number-plus-
instrument-plus-date span "for ELEVEN matters at 12 retrievals." Under a span-aware predicate the denominator
is larger and the fraction smaller. **The honest form is "2 of the 32 matters this corpus has ever addressed
BY URL", and `2/32` is an UPPER BOUND on IP-literal coverage, not a measurement of it.**

A second, sharper mismatch, and it is `insights.jsonl:332`'s own clause turned on today's census. `:332`
holds that *"the corpus every sitting joins over is a census of whichever run last wrote each path, so no
interval, cadence or streak figure may be computed over it without naming which run wrote each endpoint"*
and *"WHEN A PATH IS WRITTEN TWICE, THE EARLIER WRITE IS DATA, AND HEAD IS NOT THE CORPUS."* The quantifier
in "an IP literal has **EVER** been fired" ranges over firing history; the working tree does not carry firing
history. I therefore re-ran the census over every reachable blob, superseded writes included — row 3 of the
table — and **the answer does not move: 17 IP-literal rows instead of 16, and the same two matters.** The
seventeenth is the superseded 2026-12-10 write (blob `22c1cd46`, page `sha256 4ab4f69fda39`, run
48534341451), i.e. the very reading the 12-10 record, the 12-10 memo and `STATE_OF_THE_ANSWER.md:23` cite and
which is no longer at HEAD. **So the chairman's figure survives the `:332` correction. It survives it; it did
not satisfy it, and a successor running this census on HEAD alone will not know that.**

### 1.3 Is it new? NO — and the chairman's own suspicion is right, with the pincite one day off

`insights.jsonl:378` (2026-12-09), the ring-3 entry, already holds the whole-corpus IP-literal screen: *"NOT
ONE IP LITERAL HAS EVER BEEN FIRED AT ANY OF THE TWELVE"*, and before it the enumeration *"returns FIFTEEN
rows in this project's entire history: FIVE on the quarantined `ARB/24/16`, all `find_matched` false, and TEN
on treaty files, UNCITRAL pages, a Navigator record and two commentary pages."* **Re-run at my scope with
`:378`'s own eight-literal set, reading the set as "the `find` value contains one of these literals": 16 rows;
drop the single row dated after 2026-12-09 and it is FIFTEEN, with FIVE on `ARB/24/16`, all `find_matched`
false, and TEN elsewhere. `:378` reproduces to the row.**

And the matter-level numerator is on the record a second time, in this seat's own predecessor:
`analytics/daily-research/2026-12-10-analyst-memo.md` §4.1(iii) states that at 741 refs and 250 blobs
*"eighteen IP-literal `find` rows exist in this project's history, and six of them are on an ICSID
`case-detail` page"*, and names the second matter expressly — *"today's row is the second matter and the sixth
row."* **Two matters is four days old, in this seat's chair, and the 12-10 record ruled the firing not worth
logging.**

**Ruling: the only element of `2 of 32` that is new is the DENOMINATOR, and the denominator is mislabelled. It
should not be logged as an insight.** What it is good for is as a scope label on prior art, and I would record
it in the day's record in exactly that register.

### 1.4 One correction to `:378`, offered against a ledger entry and not against the chairman

`:378` says of the ten non-`ARB/24/16` rows: *"every one a refusal carrying no `find_matched` key at all."*
**At my scope that fails on one of the ten.** `analytics/fetch-results/2026-09-08-daily.json` `records[2]` —
`find: "intellectual property"` on `https://uncitral.un.org/en/tenth-intersessional-meeting` — is
`outcome: ok`, `status: 200`, 63,029 bytes, page `sha256 a9468944775f`, **carries the `find_matched` key with
value `false`**, and carries a same-`sha256` companion (`find: "UNCITRAL"`, 400-character excerpt) in the same
file. It is an interpretable negative, not a non-contact. Nine of the ten are refusals; one is not. The
correction cuts *in the council's favour* — it is one more interpretable IP-literal negative than the ledger
records — which is why I state it rather than leave it.

**Consequence for (b), and it enlarges the chairman's own answer: the interpretable IP-literal negatives in
this corpus are EIGHT, not six.** Six on `CaseNo` URLs, plus the UNCITRAL row above, plus
`2026-09-12-zz-icsid-table-header.json` `records[10]` (`find: "Intellectual"`, `status 200`, page
`sha256 64eb3f52bfc4`, twenty same-`sha256` companions of which seven hit). **All eight carry a positive
control on the identical `sha256`. Eight of eight.** The remaining eight IP-literal rows in the sixteen are
403 refusals with no `sha256` and no companion: they are not nulls at all and must never be counted as
negatives.

---

## 2. Task 1(b) — the chairman's kill of his own candidate

### 2.1 The kill is CORRECT. Confirmed row by row, on byte-identity, at my own scope

| page `sha256` | null literals | positive controls on the IDENTICAL `sha256` | companions / hits |
|---|---|---|---|
| `4b260927df26` (98,122 b) | `patent`, `trademark`, `trade secret`, `copyright` | `Construction`, `secret`, `The ad hoc Committee` | 11 / 3 |
| `da8b441f33bd` (98,122 b) | `intellectual` | `Spentech`, `Outcome`, `Award`, `Rule 41`, `January 29, 2025`, `Date of Constitution of ad hoc Committee`, `Instrument(s) Invoked`, `Award of the Tribunal` | 8 / **8 — every companion hit** |
| `e4d34b8e8423` (106,083 b) | `patent` | `Status of Proceeding`, `December 16, 2025 Each party` | 2 / 2 |

The companion test I ran is `len(excerpt) > 0` and **not** `find_matched`, because
`insights.jsonl:298` records that `find_matched` is `bool(find) and …` and *"a successor must NOT read
`find_matched`"* on an empty-find row. The chairman's "eight positives" on `da8b441f33bd` is exact, and
stronger than he put it: all eight companions hit, none nulled.

### 2.2 His account of WHY the detector failed is right in both limbs, and I can date the second

**Limb one — percent-encoding.** Correct and checkable: the September rows carry
`...case-detail?CaseNo=ARB%2F24%2F16` while the December row carries `...CaseNo=UNCT/20/6` unencoded. A regex
matching only the decoded form sees the second and not the first, and the whole of the September population
disappears silently. **This is a member of the class `insights.jsonl:123` and `:125` govern** — a screen run
at a normalisation the data does not share is under-scoped by construction — and the chairman's own 12-13
sitting ruled that class binding on the next sitting. It has now cost two sittings running. **And the specific defect has a carrier: `insights.jsonl:339`
(2026-11-26) records a prior analyst seat screening with *"a RAW SUBSTRING test, `"'CaseNo=UNCT/20/6' in url"`,
where the operative predicate — published that same morning in the chai[rman's record]"* — the same family,
on the same URL parameter, eighteen days earlier.

**Limb two — the find-less control test.** Correct, and the better statement of it is that a control test
keyed on the *absence of a `find`* cannot see a control carried by an *ordinary matching `find`*, which is
how every control in the three rows above is in fact carried. `:298` is where this was foreseeable: it
proposes the empty-find row as the cheapest companion control, and a detector built to that proposal will
look for exactly the row shape the corpus mostly does not contain.

**And the self-description "both times silently and both times by the shape of the data rather than its
content" is accurate and is the fourth and fifth instance in three days** — against 12-13's three (a
case-sensitive ledger screen, a single-line matcher on a wrapped record, a file-level grep for a run id).
I ran into the same wall once myself today: my `.md` prior-art screen on literal `'secret' matched` returned
nothing on a line-oriented pass and returned the governing record only after whitespace reflow. **12-13 next
step 1 is not a style rule. It is the only reason I found §3 below.**

### 2.3 Is `insights.jsonl:298` additional governing prior art? NO — a DIFFERENT PROPOSITION, and binding elsewhere

`:178` is the governing prior art and the chairman has it right; it is also stronger than he states, because
it names this byte-stream by hash and this firing as its worked example: *"seven IP literals returned null on
`sha256 4b260927df26a437` (98,122 bytes) and licensed nothing until `'Construction'` matched on the IDENTICAL
`sha256` two minutes later."* The gap between its seven and his four is only the literal set — `know-how`,
`licen` and `technology` nulled on the same stream and are in `:178`'s count, not in his.

**`:298` is a different proposition.** Its subject is *which row to fire as a companion* — that an empty-find
row cannot null on a text/html response and is therefore the cheapest control available on this host. The
chairman's dead candidate asserted that *a null with no companion at all is uninterpretable*. `:298` assumes
that rule and prescribes an implementation of it; it does not establish it. The rule it assumes is the
README's, at `analytics/fetch-requests/README.md:37-41`, which `:298` quotes.

**Where `:298` does bind is Task 2, and bindingly:** any batch this council fires must prefer the empty-find
companion, and must not read `find_matched`. I apply it below.

**Third carrier, which neither seat named, and it matters because it is the canonical baseline:**
`STATE_OF_THE_ANSWER.md:1220` already carries the kill — nine literals *"all returned `find_matched: false` on
the rendering received three times on 2026-09-14 … **on an instrument validated against a known positive ON
THE SAME BYTE-STREAM** (`Construction` → matched, blob `75f46fd8…` `records[1]`)."* **The proposition the
chairman killed was refuted in the project's own living memory before it was framed.**

---

## 3. Task 1(c) — the `secret` / `trade secret` pair. My ruling binds his record, so here it is in terms

### 3.1 QUARANTINE: OUTSIDE. And the ground is stronger than "the matcher, not the matter"

The chairman's reasoning is sound and there is precedent for it in this council's own hand — the 12-10 memo's
*"`ARB/24/16` is named here only as the ADDRESS of a retrieval and never as the SUBJECT of a proposition."*
**But the pair does not need that argument, because the referent of the match is not that matter's record at
all: it is the ICSID site's navigation chrome, and that is attested at host level, independently of the
quarantined page.** `analytics/insights.jsonl:340` (2026-11-27) quotes a `Role of Member States` window served
by `icsid.worldbank.org` verbatim: *"Home About Member States Overview Role of Member States Administrative
Council Database of Member States Joining ICSID Secretariat … Designation Procedure Young ICSID Contac"* —
the token `Secretariat` in the chrome, in the ledger, with no case page involved. `secret` is a substring of
`Secretariat`, so the chrome alone is sufficient to produce the match.

**Ruling, in the form that binds: the bare conjunction — `secret` matched and `trade secret` did not, on one
byte-stream — is OUTSIDE the `ARB/24/16` quarantine, because its subject is the matcher and its referent is
host chrome. Any step from the conjunction to what that page is discussing where `secret` landed would be
INSIDE, and I have not taken it; no successor may take it on the strength of this ruling.** The carrying-span
rule's Amendment 2 would ordinarily demand a referent clause for a nonzero screened term, and the two rules
appear to collide here. They do not: the referent clause is supplied from `:340`'s chrome window, not from the
quarantined body, which is exit (iii) of step 3 — find another source — taken and named.

### 3.2 Is the phenomenon new? **NO. It is 89 days old, it was DIAGNOSED, and it was dismissed in terms**

`analytics/daily-research/2026-09-16.md:663`, verbatim and in full:

> **`secret` matched TRUE on this page** (`2026-09-14-zz-positive-control.json` `records[2]`, sha `4b260927`)
> — I pulled it expecting a bombshell against the ten-IP-literal claim. It resolves to `Secretariat` /
> `Secretary General` in the site navigation chrome. It is a correctly designed substring positive control and
> not an IP hit. Not an objection; worth one sentence in any future carrier of the IP screen, so that a later
> seat reading `trade secret → false` knows what the page's `secret` occurrences are.

That entry does every single thing today's hand-off asks for: it **observes** the pair, **diagnoses** the
referent, **rules** the control correctly designed, **declines** to treat it as an objection, and **leaves an
instruction** for precisely the situation that arose this morning. The observer even records the same motive —
*"I pulled it expecting a bombshell"* — as the chairman's "I think it may be the only live thing here."

**Screen, so the negative is scoped rather than asserted.** `grep -c "'secret'" analytics/insights.jsonl` → 0.
`grep -ci 'secretariat'` → 4, and I read all four: an ICSID Secretariat slide deck (`:40`), a struck phrase
about who writes a docket field (`:190`), a guard-silence finding (`:290`), and the chrome window at `:340` —
**not one is this diagnosis.** `grep -ci 'secretary general'` → 0. Over `analytics/**/*.md` and the repository
root, whitespace-reflowed, on three patterns, the ONLY carriers are `2026-09-16.md` and the chairman's own
`2026-12-14.md`. **The diagnosis exists in exactly one daily record and nowhere else.**

### 3.3 What that leaves, and it is the one thing I propose logging

The instruction at `:663` named its destination — "any future carrier of the IP screen". **The carrier exists:
`STATE_OF_THE_ANSWER.md:1220`.** It names the nine literals that nulled. It names `Construction` as the
validating positive control, with the control's blob. **It does not contain the backticked token `` `secret` ``
anywhere in the file (count 0), does not contain `Secretary General` (count 0), and none of its four
`Secretariat` occurrences is this.** And the carrier was **edited after the instruction was written** — the
same file carries the line *"THE TEN-IP-LITERAL SENTENCE IS RESTATED ACCORDINGLY"* — so the sentence was
revisited and the instructed clause still was not added.

**The proposition I propose, and the general form is labelled as my judgement under carrying-span item 6:**

> A POSITIVE CONTROL AND ITS CONFOUND ARE ONE OBJECT, AND A CARRIER THAT RECORDS THE CONTROL WITHOUT THE
> CONFOUND IS NOT A SHORTER RECORD OF THE SAME FACT — IT IS A RECORD THAT LICENSES THE RE-DISCOVERY.

`:329` is the nearest prior art and I name it against myself: *"a REFUSAL enters the record and can[not] be
found… this is a LOOKUP failure, not a discipline failure."* **Mine differs on the limb that does the work.**
`:329`'s refusal had nobody instructed to propagate it and no named destination. This one had both, and the
destination was subsequently touched. So it is not purely a lookup failure: it is an **instruction with an
address, whose address was edited after the instruction, and which was still not executed** — and nothing in
this project checks that class. `:348`'s dormancy shape and `:243`'s "provenance feels like evidence of
novelty" are the other two neighbours and neither reaches it. If the chairman reads it as a restatement of
`:329` I will not fight him; `:329` is close, and "close" is where this council's false novelty lives.

### 3.4 What it implies for any multi-word IP literal — including the part that defeats the rule

`scripts/fetch_relay.py:131` is `idx = body.lower().find(find.lower())`: a case-insensitive **substring**
search with no word boundary, over a tag-stripped, whitespace-collapsed, **entity-undecoded** body. Three
consequences, two of them prior art and named as such:

1. **Entailment — AND IT IS PRIOR ART, WHICH I FOUND ONLY ON THE SECOND SCREEN AND REPORT AGAINST MY OWN
   DRAFT.** `secret` ⊂ `trade secret`, so a null on the stem entails a null on the compound while a hit leaves
   the compound independently informative; the ordering prescription that follows is *fire the rare single word
   first*. **`insights.jsonl:277` (2026-10-14) already states the entailment and derives it from the same line
   of source: *"The entailment over superstrings is sound because `scripts/fetch_relay.py:131` is a plain
   case-insensitive substring test."*** The prescription is a corollary of it and **I claim no novelty for
   either.** My first screen returned no carrier because I ran `substring` inside an alternation with five other
   terms and read the alternation's hit list, not `substring`'s; run alone it returns **13** carriers. That is one more
   screen failing by the shape of the query rather than the content of the file — the class 12-13 counted three
   of, and §2.2 adds two more to — **and this one is mine.** I give it no ordinal, because no seat has published
   the series' scope.
   **And `:341` (2026-11-27) is nearer still — the proper-substring relation between two FIRED literals, on this
   host, used as a load-bearing inference:** *"'Iraq' is a PROPER SUBSTRING of 'Iraq (ICSID Case No. ARB/2'; the
   longer literal MATCHED the default view and the shorter FAILED on the published view IN THE SAME RUN; a
   reordering preserves the caption multiset; therefore the two documents do not render the same entries."*
   **This is the sentence that settles (c), and it settles it against the hand-off.** `:341`'s pair runs in the
   *informative* direction — longer hit, shorter null — which is impossible within one byte-stream and therefore
   proves two documents. Today's pair runs in the *uninformative* direction — shorter hit, longer null — which
   is the ordinary case for any substring matcher and proves nothing beyond "the body contains `secret` at some
   position not preceded by `trade `". The substring *property* itself is prior art three times over (`:50`
   2026-08-04 from source; `:277`; and applied in prose at `analytics/daily-research/2026-12-10.md:188`, *"and
   therefore `patents`, since the match is a substring"*).
2. **A nested stem partitions the cause of the compound's null, which no unrelated control does.** `secret`
   matching proves those six characters are reachable in that reduced body, so the `trade secret` null cannot
   be explained by an entity or zero-width character *inside* the word — `:78`'s documented silent-null mode
   — and the failure locus narrows to the inter-word gap or to the absence of "trade". `:78` (2026-08-19) is
   the governing entry and it is unamended: the relay decodes no entities and strips no `U+200B`, and a
   zero-width space inside a designator *"returns a clean `find_matched:false` INDISTINGUISHABLE FROM A REAL
   ABSENCE."*
3. **AND THE DEFEAT, ON THE ONLY TEMPLATE THIS COUNCIL FIRES AT.** Because `Secretariat` sits in
   `icsid.worldbank.org`'s navigation chrome, the stem `secret` on an ICSID case-detail page is a *guaranteed
   chrome hit* and therefore **worthless as an IP literal and incapable of partitioning anything** — the
   entailment branch never fires. So the ordering rule is general and does not help here. What `secret` *is*
   on this host is a candidate stream-control; I will not call it more than a candidate, because `:111`/G21(b)
   bind — a match establishes occurrence and never location — and it has been fired on exactly one docket.

---

## 4. Task 2 — PROPOSE the next relay batch: **I refuse, and here is the measurement**

**My honest judgement is that no batch is worth firing today.** The chairman invited a reasoned refusal and
this is one, not a shortfall.

**What the whole-page IP-literal ask can reach on an ICSID `case-detail` page.** Its visible prose is caption
and party names, controlled fields, chronology, a document list, and site chrome. Against that:

- **The chrome is foreclosed as a carrier** (12-13 next step 9: `Include fi` and every masthead fragment,
  on any URL; `:301` measures the head window a constant across docket and time).
- **The document list is foreclosed as a ring-1 carrier** — G16 and ruling `0821-R4`, restated at
  `analytics/daily-research/2026-12-10.md:192`: *"A document designation is not a ring-1 carrier and not a
  disposition."*
- **The `Subject of Dispute` value is the one field proven able to carry IP vocabulary** (`:105`,
  `Pharmaceutical patents` on `UNCT/14/2`) **and it is CLOSED as a ring-1 route** by 12-13 next step 2.
- **The negative direction is foreclosed outright** by `:234` — no number of case-detail nulls raises section
  II — and by 12-10 §4.1(ii): *"A null in a place with no slot has almost no prior probability of being
  otherwise, so it carries almost no information."*

**So I measured what is actually left.** Over the 32 matters, counting rows whose `find` is exactly
`Subject of Dispute`: **26 matters have at least one such row and every one of the 26 MATCHED; six have never
had the field fired** — `ARB/22/28`, `ARB/23/2`, `ARB/24/14`, `ARB/24/16` (quarantined), `ARB/25/54`,
`ARB/25/9`. *(Scope label, and I am deliberately not reconciling it: my 26 is "matters at
`analytics/fetch-results/` at `3a71a31` with ≥1 matched `Subject of Dispute` row". 12-13 flagged 26 as a
figure that was about to be reused across denominators, and the 12-10 memo states a 30-matter population on
a different predicate and date. I difference mine against nothing, per 12-13 next step 5.)*

**That is the whole case for a batch and it collapses on inspection: the only surface a whole-page IP literal
would newly reach on five unquarantined matters IS the closed field.** Firing `patent` at
`?CaseNo=ARB/25/9` reaches the `Subject of Dispute` route by a different string. The ask is strictly broader
than the closed route in *form*; on this template, in the matching direction, it is not broader in
*substance*.

**Stated in advance, as a negative, as the chairman asked.** A row on an unquarantined case-detail page with a
single IP `find` can buy: (i) one more interpretable negative, if accompanied by a companion, which raises
section II by nothing; (ii) in the matching direction, at most a value already reachable by the closed route,
or a document designation G16 bars. It **cannot** buy: anything about what was pleaded (G19), anything about
documents behind the page, or any step toward section II. **Twelve slots spent this way buy eleven
near-zero-information nulls and one control.**

**What would change my answer, and it is `:234`'s own named precondition:** a surface exposing **what each
claimant actually pleaded as its investment** — a notice of arbitration, a request for arbitration, a
memorial — rather than a classified register label. Three bear on that and none is fireable today: the
UNCITRAL Transparency Registry search is **routed to a human read** and may not take a slot (12-13 next step 3,
and the route is NOT closed); `icsid.worldbank.org/sites/default/files/parties_publications/…` is on the
allowlist and serves party-filed exhibits, but it has been held and adjudicated since
`analytics/daily-research/2026-09-09.md:349` and no committed work has turned it into a per-matter index — **I
flag it as the most promising unexhausted allowlisted surface in the corpus and propose zero slots on it
today, because a row needs a document path and this council holds exactly one (`C8394`), already quoted**; and
`pitad.org` is off the allowlist.

**If the chairman overrides me and fires anyway, the batch is constrained as follows, and I will own the
design.** `MAX_URLS` 12 including `https://example.com/`; one `(url, find)` pair per slot; **every
expected-null URL takes an empty-find companion on the same URL in the same run** (`:298` — cheapest control,
zero exposure to a prohibited field, and it cannot null on a text/html response on this host); **no
`find_matched` is read** (`:298`); **no stem control on this host** (§3.4 limb 3); **single rare words, not
compounds** (§3.4 limb 1); and nothing on
`https://uncitral.un.org/en/transparencyregistry-search`. At one companion per URL that is **five matters
maximum in twelve slots**, and I do not think five near-zero nulls are worth a relay run.

---

## 5. Task 3 — the search track: three calls, three nulls, three handed back

Archived in full at `analytics/search-results/2026-12-14.json`. Falsifying direction only; the 2026-12-07
closed-corpus rule applied throughout, so **no quotation anywhere in this memo rests on a search result and
every engine synthesis is refused in full**. `STATE_OF_THE_ANSWER.md` section II is **not falsified** and,
per `:234`, these nulls raise it by nothing.

- **Q1, standing monitored-author check** (fired first, as `prompts/research_analyst.txt` requires): *Anthea
  Roberts EJIL:Talk December 2026* — **null**. No returned title carries a new post. That is not a fact about
  her author page or about whether she has published. Third consecutive sitting to fire this string; it is a
  standing check and recurrence is its design.
- **Q2, asset-side falsifier**: `"data exclusivity" OR "undisclosed test data"` + covered investment + notice
  of arbitration + pharmaceutical — **null**. **DUPLICATIVE, and I report it against myself.** It is
  substantially 2026-12-11 Q3 with the same literal and the same asset side, three days apart; five of its ten
  returned locators are already held, three from `2026-12-11.json` alone. I had the archive open and did not
  screen the query string against it before firing. **Same spend-failure class the 12-13 seat convicted itself
  of, and catching it afterwards is not a defence.**
- **Q3, measure-side falsifier** (a formulation class deliberately *not* fired on 12-11 or 12-13 — every prior
  falsifier named the asset; this one names the measure, so a claim pleaded on compelled disclosure of a
  confidential regulatory dossier could surface without the project's asset vocabulary) — **null**. Its one
  interesting-looking locator, an `icsid.worldbank.org/.../parties_publications/C8394/...` exhibit, is 96 days
  old in this tree with its own candidate claim. **Nothing claimed as new.**

**Three handed back**, because after screening Q2's returns I could see that further unscoped variants of the
asset-side class would reproduce the held corpus, and the 12-13 record convicts host-scoping the same string as
duplication by another name.

---

## 6. What I could not do, plainly

1. **I cannot reproduce or refute the 12-10 memo's 741-ref / 250-blob screen, or `:378`'s 355-ref / 248-blob
   screen, at all. This repository is a SHALLOW CLONE.** `.git/shallow` exists, HEAD has **141 commits**, there
   are **3 refs**, and `git rev-list --all -- analytics/fetch-results/` returns **7 commits**; the shallow
   boundary includes `e8242a7` (2026-12-09), so no change history for that directory exists before then. My
   widest reachable scope is 147 blobs. **Every figure I state is at a scope strictly narrower than two prior
   sittings', and where mine agrees with theirs that is corroboration, not reproduction.**
2. **I did not resolve the referent of the `secret` match myself** — I took it from
   `2026-09-16.md:663` and corroborated the mechanism from `:340`'s chrome window. The quarantine forbids me
   the direct route and I did not take it.
3. **Nothing was fetched.** No relay row, no `curl`, no WebFetch. Every page-level fact in this memo is from
   reductions already in the repository.
4. **`ARB/22/2`'s monthly docket re-read is due 2026-12-18 and I did not round it backwards.** The carried 24
   and 51 stay at the 12-09 pin, differenced against nothing. Neither carried docket was read today and no
   figure moved.
5. **`GAP-UNRESOLVED` markers emitted: NONE.** No named provision or document gap was worked this session.
   The counter is deterministic and incrementing it on a non-attempt would manufacture an escalation out of a
   budget decision.

---

## 7. Carrying-span marks for the one proposition I ask to be logged

```
P — The 2026-09-16 record diagnosed the `secret` match as `Secretariat`/`Secretary General` in ICSID site
    navigation chrome and instructed that it be carried into any future carrier of the IP screen; the carrier
    is STATE_OF_THE_ANSWER.md:1220, it was edited after that instruction, and it still does not contain it.
Q — "It resolves to `Secretariat` / `Secretary General` in the site navigation chrome. It is a correctly
    designed substring positive control and not an IP hit. Not an objection; worth one sentence in any future
    carrier of the IP screen, so that a later seat reading `trade secret → false` knows what the page's
    `secret` occurrences are." [analytics/daily-research/2026-09-16.md:663]
    And, for the carrier's omission: "Nine intellectual-property literals — `patent`, `trademark`, `trade
    secret`, `copyright`, `know-how`, `licen` …, `technology`, `know` and `propriet` — all returned
    `find_matched: false` … on an instrument validated against a known positive ON THE SAME BYTE-STREAM
    (`Construction` → matched, blob `75f46fd8…` `records[1]`)." [STATE_OF_THE_ANSWER.md:1220]
D — analytics/daily-research/2026-09-16.md, dated 2026-09-16, integrity-officer vetting return on the
    2026-09-14/09-16 ICSID case-detail IP screen; the dispute was whether ten IP literals' nulls on that page
    were sound; stage: vetting of a same-day memo; outcome ON THE POINT CITED: "Not an objection" — the
    observation was raised, diagnosed and expressly declined as a ground of objection, with a propagation
    instruction attached. Finality is not load-bearing here, so no post-history is recruited.
V — checked 2026-12-14 at working tree 3a71a31 (and the same text at 1f75b40).
    Screened over analytics/insights.jsonl: "'secret'" 0; "secretariat" 4 — all four read, and none is this
    diagnosis: :40 an ICSID Secretariat slide deck, :190 a struck phrase about who writes a docket field, :290
    a guard-silence finding over Secretariat narration, :340 the chrome window quoted above; "secretary
    general" 0; "substring" 13 — ALL THIRTEEN READ (:182 :211 :238 :239 :240 :243 :277 :280 :286 :309 :320 :339 :341): nine
    concern a screen's or a scorer's own matching predicate, one a quotation verification, one a token length,
    and TWO ARE THE GOVERNING PRIOR ART FOR SECTION 3.4 — :277's superstring entailment and :341's proper-substring
    inference — which is why section 3.4 was rewritten and its novelty claim withdrawn; "nest(ed|ing)|subsum" 3
    (:221 :318 :320) — all read, none about control design. CORRECTION ON THE RECORD: my first pass reported
    "substring 1" because I read an alternation's hit list rather than the term's own count.
    Screened over STATE_OF_THE_ANSWER.md, whitespace-reflowed: "`secret`" 0; "Secretary General" 0;
    "Secretariat" 4 — all four read at :867, :1152, :2082, :2085, none this diagnosis; "Construction" 5.
    Screened over analytics/**/*.md whitespace-reflowed on three patterns: carriers are 2026-09-16.md and the
    chairman's own 2026-12-14.md, and no other.
    RIGID DESIGNATOR: `Secretariat` (a token the field cannot paraphrase away) and the blob `75f46fd8`.
    EXIT TAKEN: step 3 exit (iii), find another source — the chrome referent is corroborated from
    analytics/insights.jsonl:340, a host-level window on icsid.worldbank.org, so no part of this rests on
    reading the quarantined page.
    REJECTS: insights.jsonl:329 (nearest prior art, named in §3.3, distinguished on the instruction limb and
    not relied on); :348 and :243 (adjacent dormancy/novelty shapes, screened and not used); :78 and :50 (used
    only in §3.4 for the matcher's published semantics, not for this proposition).
```

---

## 8. Insight proposed: ONE. Everything else today is prior art, and I say so rather than pad the ledger

The census is not new, the kill is not new, and the matcher observation is 89 days old and was diagnosed at the
time. **Three of the chairman's three items die on the screen, two of them on entries his own sittings wrote — and a
fourth, mine, died on it after I had drafted it.**
What survives is the propagation failure at §3.3, and I propose it once. **And a fourth item died on my own
screen after I had drafted it: the firing-order corollary at §3.4, killed by `:277` and `:341`, which I found
only because I re-ran one grep without its alternation.** If the chairman rules it a restatement
of `:329`, the honest output of this sitting is **"no new insight; standing watch"**, with what I checked set
out at §3.2 and §7 — and that is a result I will sign.

---

```json
{"candidate_claims": [
  {"claim_text": "In the working tree at commit 3a71a31e97c53e3a51bfa18ad90006a202ecdb18, which is byte-identical to 1f75b40eda3d9e9f5e54cef7aa4f541560948970 on the path analytics/fetch-results/, that directory holds 144 JSON files carrying 976 records with 224 distinct non-null find values; all 144 files satisfy control_ok true and void false, so the admission test removes zero batches and 976 is both the filtered and the unfiltered total; percent-decoding each record URL and matching (ARB|ARB/AF|UNCT|CONC)/NN/N yields exactly 32 distinct ICSID case numbers, and that 32-member set is identical member for member to the set enumerated in the chairman's census.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "This is a count and no span in the source carries a count, so supporting_quote is null rather than a self-generated string. Reproduced by a script over json.load of each file, urllib.parse.unquote on each record url; output: files 144, records 976, distinct find 224, distinct CaseNo 32."},

  {"claim_text": "Over the same 144 files, records whose find value lower-cased and stripped is one of {patent, trademark, trade mark, trade secret, copyright, intellectual, intellectual property, clinical trial, clinical data, pharmaceutical} AND whose percent-decoded URL yields a CaseNo number exactly six rows, falling on exactly two ICSID matters: ARB/24/16 with five (intellectual, patent, trademark, trade secret, copyright) and UNCT/20/6 with one (patent). The chairman's 2-of-32 coverage figure therefore reproduces exactly at this seat's scope.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "Rows at 2026-09-13-daily.json records[5]; 2026-09-14-daily.json records[1]-[4]; 2026-12-10-daily.json records[4]. Count, so no span carries it."},

  {"claim_text": "The same census re-run over every analytics/fetch-results/ blob reachable from any ref in this clone, superseded writes included (147 distinct blob-path pairs, 1002 records, all admitted), returns the SAME two matters and the SAME 32 distinct case numbers, with 17 IP-literal rows instead of 16; the seventeenth is the superseded 2026-12-10 write at blob 22c1cd46, whose UNCT/20/6 page sha256 is 4ab4f69fda39 against e4d34b8e8423 at HEAD. The chairman's coverage figure therefore survives the correction required by analytics/insights.jsonl:332, although it was not computed in a way that satisfies it.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "WHEN A PATH IS WRITTEN TWICE, THE EARLIER WRITE IS DATA, AND HEAD IS NOT THE CORPUS.",
   "supporting_locator": "analytics/insights.jsonl line 332, entry INSTRUMENT-neither-the-hash-nor-the-byte-count-is-a-movement-test-and-the-relay-result-path-is-overwritten-at-merge, dated 2026-11-22. Blob enumeration by git rev-list --all -- analytics/fetch-results/ (7 commits) then git ls-tree -r per commit, deduplicated."},

  {"claim_text": "The predicate underlying the 32-matter denominator selects matters NAMED IN A FETCHED URL, not matters the corpus has addressed, because the corpus demonstrably addresses matters whose designator is carried only inside a returned span: the literal ARB/24/16 matched as a find on https://icsid.worldbank.org/cases/content/tables-of-decisions/manifest-lack-of-legal-merit, a URL carrying no CaseNo, at status 200 on page sha256 64eb3f52bfc4. 2 of 32 is therefore an UPPER BOUND on IP-literal coverage over matters addressed, not a measurement of it.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "analytics/fetch-results/2026-09-12-zz-icsid-table-header.json records[1] (find ARB/24/16, 400-character excerpt) and records[10] (find Intellectual, excerpt empty), both on page sha256 64eb3f52bfc4."},

  {"claim_text": "All three byte-streams on which an IP literal returned null at an ICSID case-detail URL carry at least one positive control row on the IDENTICAL sha256 in the committed corpus: 4b260927df26 (four IP nulls; Construction, secret and The ad hoc Committee each returning a 400-character excerpt), da8b441f33bd (intellectual null; eight companion rows, all eight returning a 400-character excerpt), and e4d34b8e8423 (patent null; Status of Proceeding and December 16, 2025 Each party both returning 400 characters). The chairman's kill of his own uninterpretability candidate is therefore correct, and at whole-corpus scope the figure is eight interpretable IP-literal negatives rather than six, the two additions being 2026-09-08-daily.json records[2] on sha256 a9468944775f and 2026-09-12-zz-icsid-table-header.json records[10] on sha256 64eb3f52bfc4.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "Companion test is len(excerpt) > 0, NOT find_matched, per analytics/insights.jsonl:298 ('a successor must NOT read find_matched'). Files: 2026-09-13-daily.json, 2026-09-13-zz-docket-chronology.json, 2026-09-14-daily.json, 2026-09-14-zz-positive-control.json, 2026-09-14-zzz-annulment-and-ip-repair.json, 2026-12-10-daily.json, 2026-09-08-daily.json, 2026-09-12-zz-icsid-table-header.json."},

  {"claim_text": "analytics/insights.jsonl:178 (2026-09-14) is the governing prior art for the proposition that a relay null is uninterpretable without a known positive on the same byte-stream, and it names this very ARB/24/16 firing by hash as its worked example; the project's canonical baseline carries the same kill independently at STATE_OF_THE_ANSWER.md:1220.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "seven IP literals returned null on sha256 4b260927df26a437 (98,122 bytes) and licensed nothing until 'Construction' matched on the IDENTICAL sha256 two minutes later",
   "supporting_locator": "analytics/insights.jsonl line 178, dated 2026-09-14, type method, confidence high."},

  {"claim_text": "analytics/insights.jsonl:298 (2026-10-24) is NOT additional governing prior art for that kill but a different proposition: its subject is which row to fire as a companion control, namely that scripts/fetch_relay.py:136 returns body[:EXCERPT_CHARS] when find is empty so an empty-find row cannot return an empty excerpt on a text or html response. It assumes the README rule the chairman's dead candidate asserted rather than establishing it, and it binds the design of any future batch rather than the adjudication of these nulls.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "analytics/fetch-requests/README.md:37-41 requires a COMPANION CONTROL ROW on every URL expected to produce a null, because a missed find returns the empty string rather than a head excerpt (:132-133) and so hands back no window at all",
   "supporting_locator": "analytics/insights.jsonl line 298, entry INSTRUMENT-the-relay-holds-a-companion-control-that-cannot-null-on-a-text-response-and-the-readme-defect-has-a-one-word-cure, dated 2026-10-24."},

  {"claim_text": "analytics/insights.jsonl:378 (2026-12-09) already holds the whole-corpus IP-literal screen whose matter-level numerator the 2026-12-14 census restates, and it reproduces to the row at this seat's narrower scope: reading its own eight-literal set as 'the find value contains one of these literals' returns 16 rows at HEAD, of which 15 predate 2026-12-09, with FIVE on ARB/24/16 all find_matched false and TEN elsewhere. Its characterisation of those ten as 'every one a refusal carrying no find_matched key at all' is however inaccurate as to one row: 2026-09-08-daily.json records[2], find 'intellectual property' on https://uncitral.un.org/en/tenth-intersessional-meeting, is outcome ok, status 200, 63,029 bytes, sha256 a9468944775f, carries find_matched false, and has a same-sha256 companion row (find 'UNCITRAL') returning a 400-character excerpt.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "returns FIFTEEN rows in this project's entire history: FIVE on the quarantined ARB/24/16, all find_matched false, and TEN on treaty files, UNCITRAL pages, a Navigator record and two commentary pages, every one a refusal carrying no find_matched key at all",
   "supporting_locator": "analytics/insights.jsonl line 378, dated 2026-12-09; the contradicting row at analytics/fetch-results/2026-09-08-daily.json records[2]."},

  {"claim_text": "The matter-level numerator is also prior art in this seat's own chair four days earlier: the 2026-12-10 analyst memo records eighteen IP-literal find rows in the project's history at 741 refs and 250 blobs, six of them on an ICSID case-detail page, and names UNCT/20/6 expressly as the second matter and the sixth row, while ruling that the firing should not be logged as an insight.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/daily-research/2026-12-10-analyst-memo.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "eighteen IP-literal `find` rows exist in this project's history, and six of them are on an ICSID `case-detail` page",
   "supporting_locator": "analytics/daily-research/2026-12-10-analyst-memo.md section 4.1(iii), lines 325-334."},

  {"claim_text": "On page sha256 4b260927df26 the literal `secret` returned a 400-character excerpt while `trade secret` returned an empty one, and this is a consequence of the relay matcher being a case-insensitive substring search with no word boundary: scripts/fetch_relay.py computes idx = body.lower().find(find.lower()) over a tag-stripped, whitespace-collapsed, entity-undecoded body. The observation is OUTSIDE the ARB/24/16 quarantine because its subject is the matcher and the referent of the match is ICSID site navigation chrome, attested at host level and independently of that page.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/scripts/fetch_relay.py",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "idx = body.lower().find(find.lower())",
   "supporting_locator": "scripts/fetch_relay.py line 131 within excerpt_of; rows at analytics/fetch-results/2026-09-14-zz-positive-control.json records[2] (find 'secret', 400 chars) and 2026-09-14-daily.json records[3] (find 'trade secret', 0 chars), both bytes 98122, both sha256 4b260927df26."},

  {"claim_text": "The ICSID site navigation chrome served by icsid.worldbank.org contains the token Secretariat, attested in a window quoted verbatim in this project's own insight ledger from a Role of Member States match on that host, so the `secret` match requires no reading of any case page to explain.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "to main content File a Request Languages English Francais Espanol Home About Member States Overview Role of Member States Administrative Council Database of Member States Joining ICSID Secretariat ... Designation Procedure Young ICSID Contac",
   "supporting_locator": "analytics/insights.jsonl line 340, entry INSTRUMENT-G21-adopted-2026-08-27-..., dated 2026-11-27, limb (d) leg (2)."},

  {"claim_text": "The `secret` / `trade secret` pair is not new: the 2026-09-16 record observed it, diagnosed the referent as Secretariat / Secretary General in site navigation chrome, ruled the row a correctly designed substring positive control and not an IP hit, declined it as a ground of objection, and left an express instruction that it was worth one sentence in any future carrier of the IP screen.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/daily-research/2026-09-16.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "It resolves to `Secretariat` / `Secretary General` in the site navigation chrome. It is a correctly designed substring positive control and not an IP hit. Not an objection; worth one sentence in any future carrier of the IP screen, so that a later seat reading `trade secret → false` knows what the page's `secret` occurrences are.",
   "supporting_locator": "analytics/daily-research/2026-09-16.md line 663."},

  {"claim_text": "That instruction was never executed. The carrier it named is STATE_OF_THE_ANSWER.md:1220, which records nine IP literals returning find_matched false on sha256 4b260927df26a437 and names Construction as the validating positive control on the same byte-stream, but the file contains zero occurrences of the backticked token `secret`, zero of Secretary General, and none of its four Secretariat occurrences is this diagnosis; analytics/insights.jsonl contains zero occurrences of 'secret' in quotes and none of its four Secretariat occurrences is this diagnosis either; and the carrier was edited after the instruction, since the same file carries the line THE TEN-IP-LITERAL SENTENCE IS RESTATED ACCORDINGLY. The measured consequence is that on 2026-12-14 the chairman re-derived the bare observation from the rows and offered it as possibly the sitting's only live item, 89 days after it was diagnosed.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/STATE_OF_THE_ANSWER.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Nine intellectual-property literals — `patent`, `trademark`, `trade secret`, `copyright`, `know-how`, `licen` (a substring covering licence/license/licensed/licensing), `technology`, `know` and `propriet` — all returned `find_matched: false` on the rendering received three times on 2026-09-14 at 98,122 bytes, `sha256 4b260927df26a437587dd69f60ec80484aec529f8930a8ba9e7d2f50e87b603f`, **on an instrument validated against a known positive ON THE SAME BYTE-STREAM** (`Construction` → matched, blob `75f46fd8…` `records[1]`).",
   "supporting_locator": "STATE_OF_THE_ANSWER.md line 1220. Counts taken on the whitespace-reflowed file: `secret` 0, Secretary General 0, Secretariat 4 (lines 867, 1152, 2082, 2085, all read and none this diagnosis), Construction 5."},

  {"claim_text": "The entailment that a null on a single rare word implies a null on any compound containing it is PRIOR ART and not this seat's: analytics/insights.jsonl:277 (2026-10-14) states it and derives it from the same line of source that governs today's pair. The nearest prior art to the whole shape of the 2026-12-14 hand-off is analytics/insights.jsonl:341 (2026-11-27), which used the proper-substring relation between two fired literals on this same host as a load-bearing inference; its pair runs in the informative direction (longer literal matched, shorter failed, which cannot occur within one byte-stream and therefore proves two documents) whereas the 2026-12-14 pair runs in the uninformative direction (shorter matched, longer failed), which is the ordinary case for any substring matcher. No novelty is claimed for the entailment or for the firing-order corollary.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "The entailment over superstrings is sound because scripts/fetch_relay.py:131 is a plain case-insensitive substring test.",
   "supporting_locator": "analytics/insights.jsonl line 277, dated 2026-10-14; the proper-substring inference at line 341, dated 2026-11-27, quoted in full at section 3.4 of this memo; matcher source at scripts/fetch_relay.py:131; entity and zero-width blindness at analytics/insights.jsonl:78."},

  {"claim_text": "Over the 144 committed relay result files, 26 of the 32 matters have at least one record whose find is exactly 'Subject of Dispute' and every one of those 26 returned a non-empty excerpt, while six matters have never had that field fired: ARB/22/28, ARB/23/2, ARB/24/14, ARB/24/16, ARB/25/54 and ARB/25/9. Since ARB/24/16 is quarantined and Subject of Dispute is closed as a ring-1 route, a whole-page IP literal fired at the remaining five unquarantined matters would reach, in the matching direction, only the closed field, a document designation barred by G16, or site chrome barred as a relay anchor.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "Count, so no span carries it. Predicate: record find equals 'Subject of Dispute' case-insensitively after stripping, grouped by percent-decoded CaseNo, hit test len(excerpt) > 0. This 26 is NOT to be differenced against the 26 flagged at analytics/daily-research/2026-12-13.md section 5.8 item 6 or against the 30-matter population at analytics/daily-research/2026-12-10-analyst-memo.md:164 without re-deriving both series."},

  {"claim_text": "This session cannot reproduce or refute either prior whole-history relay screen, because the repository in this session is a shallow clone: .git/shallow exists, HEAD carries 141 commits, three refs exist, git rev-list --all over analytics/fetch-results/ returns seven commits, and the shallow boundary includes e8242a7 dated 2026-12-09, so no change history for that directory exists before then. The 741-ref screen of the 2026-12-10 memo and the 355-ref screen of analytics/insights.jsonl:378 are therefore outside this seat's reach, and agreement between this seat's figures and theirs is corroboration rather than reproduction.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/3a71a31e97c53e3a51bfa18ad90006a202ecdb18",
   "access_status": "partial",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "git rev-parse HEAD, git rev-list --count HEAD, test -f .git/shallow, git show-ref, git rev-list --all -- analytics/fetch-results/, cat .git/shallow, all run 2026-12-14 in this session."},

  {"claim_text": "A web search run on 2026-12-14 in the falsifying direction only, three calls, returned no title naming any matter in which pharmaceutical trade secrets, undisclosed test data or clinical-trial data are the pleaded covered investment, and no title naming a matter in which a measure compelling disclosure of a confidential regulatory dossier is the challenged conduct. STATE_OF_THE_ANSWER.md section II is not falsified and, per analytics/insights.jsonl:234, these nulls raise it by nothing. No body was read, no engine synthesis is relied on, and nothing is asserted about any returned document.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/3a71a31e97c53e3a51bfa18ad90006a202ecdb18/analytics/search-results/2026-12-14.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "analytics/search-results/2026-12-14.json, calls Q1-Q3, archived this session. Engine synthesis REFUSED IN FULL per the 2026-12-07 closed-corpus ruling; only returned titles and URLs are recorded."}
]}
```

<!-- graph:auto start -->
Map: [[Evidence Ledger]]
<!-- graph:auto end -->
