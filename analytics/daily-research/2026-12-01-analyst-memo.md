# RESEARCH ANALYST — MEMO, 2026-12-01

*Claims: `analytics/daily-research/2026-12-01-analyst-claims.json`. **Search calls spent: 11 of 12; one
returned unspent.** **Length, with its unit and its looseness: 4436 words over §§0–6 and §9, excluding this
header, the §7 fence, the §8 marks and §10** — a `python3` word count over the file split on `\n## `, summing
those sections, measured after the last write to this file and including the inline commands and grep
literals, so it overstates the running prose. No `git` command was run in this session, in letter or in
substance. Nothing was built; no file outside my two returns was touched.*

## 0. Procedural, including two disclosures against myself

**Instrument status.** I made no fetch attempt. The chairman's session-open probe on neutral controls
(`curl https://example.com` → `CONNECT tunnel failed, response 403`; the fetch service →
`getaddrinfo ENOTFOUND example.com`) is a fact about this container and about nothing else, and I state no
access fact about any resource from any tool failure. **WebSearch was my only live instrument, and it
returns titles, URLs and snippets only.** Every snippet-level proposition below is labelled as such and
none is adopted.

**DISCLOSURE 1 — I read a relay result the chairman's brief described as pending.** The brief convening me
says the 2026-12-01 batch was fired "result pending". It has since landed and it is in my working tree:
`analytics/fetch-results/2026-12-01-daily.json`, `fetched_at 2026-12-01T11:21:20.122163+00:00`,
`environment github-actions-runner (run 46635479294)`, `control_url https://example.com/`,
`control_ok true`, `void false`, `requested 10`, `completed 7`, `excerpt_chars 400`
(`python3 -I -c "import json;d=json.load(open('analytics/fetch-results/2026-12-01-daily.json'));print({k:v for k,v in d.items() if k not in ('note','records')})"`).
I read it. **I could not comply with `L174` — cite every reduction by blob, never by path — because computing
a blob requires `git`, which is prohibited to me today.** Every reduction below is therefore cited by path
with its `fetched_at`, run id and `sha256`, and **the chairman must pin the blob before this record merges**,
because the relay re-fires on the lexicographically last request file and this path will be rewritten in
place. That is not a prediction; it is what happened to the 2026-11-29 reading 33m11s after the record that
interpreted it.

**DISCLOSURE 2 — my priority-(d) falsifier pair was satisfied by accident, exactly as my predecessor's was.**
At §5 I report that one designator query corroborated a docket number and another failed to corroborate a
second. Read together they are a same-shaped positive-and-negative pair on one instrument. **They were not
designed as a pair and no pre-registration was frozen before either firing.** I convict myself of the same
defect the 2026-11-30 chairman convicted himself of, and I do not claim the credit a designed control would
have earned. The practice note at §8 is written as a proposal for tomorrow, not as a compliance claim.

**Ledger I can read.** `wc -l analytics/insights.jsonl` → **348**. The brief states that lines 349–351 exist
only on stranded branch `council/2026-11-30` (open PR #367) and summarises them; **I treat the readable file
as NOT the ledger of record and "absent from `insights.jsonl`" as not meaning "not logged."** I have read the
stranded record and the stranded analyst memo at the scratchpad paths the chairman supplied. Nothing below
re-logs L349, L350 or L351.

**The standing rule, handed to me verbatim and applied.** *Never fire the negative without the same-shaped
positive in the same batch* — both limbs, same byte-stream and same shape. I did not fire anything, so the
rule bound me as a **reader**: I checked it against today's batch before reading any negative, and §2.2
reports that both limbs are discharged on the stream that matters.

## 1. Priority (a) — the three rings against a fully quiet digest

**`Digest 2026-12-01: 21 candidates evaluated, 0 items surfaced (0 matches, 0 watch-list leads).`**
Per-source candidate counts: `iareporter_headlines` 11, `italaw` 5, `pca_press` 3, `gmail_scholar` 2, all six
others 0. Nothing surfaced, so **there is nothing in the digest to interpret and I will not manufacture
something.** Two cautions that are part of the honest reading rather than decoration: `unctad_isds` is
**DEGRADED** (9 consecutive zero runs, 403 on its page), so its zero is not evidence of a quiet week;
`gdelt` is **NOT-READ** (429); `italaw` **RECOVERED via Internet Archive**; `iareporter_headlines` is
**HEADLINE-ONLY**. A zero from a degraded source and a zero from a healthy one are different objects and the
digest's single headline number does not distinguish them.

**The contemporary ring-1 work, and it is a measured null with one new titled lead.** Two calls carried ring
1 proper. A keyword-shaped call on `"trade secrets" OR "clinical trial data" "covered investment" investment
treaty arbitration 2026 tribunal` returned **no 2026 tribunal decision on IP, trade secrets or clinical-trial
data as a covered investment**; its most on-point return was a 2025 FDI Moot problem in which a fictional
company's trade secrets and know-how are a covered investment — **a teaching hypothetical, which I name so no
successor mistakes `BionPro` for a docket** (`grep -rliF "BionPro" --include='*.md' --include='*.jsonl'
--include='*.json' . | wc -l` → **0**, case-insensitive). An author-shaped call (`Upreti 2026 intellectual
property investment arbitration trade secrets article`) **failed to locate that author at all** — the
2026-07-26 lesson that author-name+title beats keyword did not reproduce today, and that is an instrument
observation, not a statement about the author's output.

That second call nonetheless produced the day's only genuinely new ring-1 scholarship, and one further call
identified it: **"From Symbol to Asset: The Trade Mark–Investment Interface and the Future of Regulatory
Sovereignty", *European Investment Law and Arbitration Review* vol. 11 no. 1, Kluwer article id
`EILA2026001`.** Four screens, all zero carriers tree-wide and all case-insensitive
(`for lit in "From Symbol to Asset" "EILA2026001" "European Investment Law and Arbitration Review"
"regulatory sovereignty"; do grep -rliF "$lit" --include='*.md' --include='*.jsonl' --include='*.json' . |
wc -l; done` → **0 0 0 0**). **The title is the finding and the title alone**: it names ring 1's asset (a
trade mark) and ring 2's measure-type (regulatory sovereignty) in one line. The engine offered an abstract
with propositions about rarity of trade-mark ISDS claims, respondent-favourable outcomes and three hurdles;
**I refuse every one of them. They are search-synthesis over a body I did not read, and `kluwerlawonline.com`
is not on `ALLOWED_HOSTS` (`sed -n '47,67p' scripts/fetch_relay.py`), so no row may be fired at it.** Gap
opened at §7.

**Ring 3 is where today's contemporary movement actually is, and it is on a carried thread** — §4.

## 2. Priority (b) — `ARB/20/21`: the block inventory closes, and the "dismissal" conflict is probably a block-attribution error

### 2.1 The inventory closes, on positional evidence, from a reading rather than a guess

All four `ARB/20/21` rows read **one page state**: HTTP 200, **95,168 bytes**, `sha256
d7b4dec166cc9b078a9dd9a129cb839b5c74483bc90b5bbe9fd020787ba8425b`, identical across all four records, run
46635479294, same result file. Nothing below compares across fetches.

Row 6's literal `16(2)(c)` returned `find_matched` **TRUE** with a 400-character window. `excerpt_of` centres
the window at `start = max(0, idx - EXCERPT_CHARS // 4)` with `EXCERPT_CHARS = 400`
(`sed -n '120,135p' scripts/fetch_relay.py`), so the match sits at window offset **100** and **292 characters
follow the end of the match** (`python3 -I -c "...; i=e.find('16(2)(c)'); print(i, len(e)-(i+8))"` → `100
292`). Those 292 characters are, verbatim:

> `. (a) Original Proceeding Published Decisions Award of the Tribunal ( English; ) (a) Original Proceeding Date Development June 26, 2020 The Secretary-General registers a request for the institution of arbitration proceedings. December 3, 2020 Following appointment by the Claimant, Lucy Reed `

**What immediately follows the `(b)` annulment block's outcome line is the `(a)` block's Published-Decisions
sub-list, and then the `(a)` chronology table. No third lettered block stands in that position.** The
rendering premise this rests on is attested in **three documents in this same run**: `UNCT/20/6`'s window
runs `Latest Development: December 16, 2025 - Each party files a reply statement of costs. (a) Original
Proceeding Published Decisions Witness Statement of Theodore David Einarsson…`, and `ARB/25/54`'s runs
`…files a memorial on the merits. No References Available. (a) Original Proceeding Date Development December
16, 2025 The Secretary-General registers…`. In each, the summary sequence is immediately followed by the
detail section restarting at `(a)`. **So for `ARB/20/21` the summary sequence is `(a)`, `(b)`, and then the
document restarts at `(a)`; a `(c)` summary block would have to stand inside the 292 characters quoted above,
and it does not.**

**Why the method is the point.** The vocabulary route must guess the word: the four FALSEs of 2026-11-30
could not exclude a **second annulment** block, which would be headed `Annulment`. The literal route must
guess the rendering: 2026-11-29's `'(c) '` carried a trailing space, and `L86` records the reduction as
entity- and zero-width-blind **and not uniformly so within one document**, so that FALSE was consistent with
`(c)&nbsp;Revision`. **Today's row guesses neither** — and the window itself shows entities survive the
reduction undecoded (`ARB/25/54`'s window carries the literal `proceedings.&nbsp; Febru`), so an
`&nbsp;`-joined `(c)` header **would have appeared in my window as `(c)&nbsp;…`. Nothing of the kind is
there.** The positional read is immune to the exact premise that defeated the literal test.

**Four limits, binding on any use of this.** (i) It is **one reading at one page state**; `L111` holds, and
the position claim rests on the returned window's own characters, not on `find_matched`. (ii) It excludes a
`(c)` **summary** block only; the window does not reach the region after the `(b)` detail table, so I assert
nothing about that region — the falsifier at §6 attacks exactly this residue. (iii) The rendering premise is
attested in three documents and is **not** a documented ICSID convention. (iv) `L179` still binds: the `(a)`
block's `Status of Proceeding: Concluded` is not the matter's status.

**One carried gap closes.** `icsid-arb-20-21-annulment-outcome-instrument-truncated` was opened 2026-11-28
because the `(b)` outcome window cut at `issues an ord`. Today's window supplies that line's **tail** —
`…e of the discontinuance of the proceeding pursuant to ICSID Administrative and Financial Regulation
16(2)(c).`, terminal full stop included — which against the head carried from 2026-11-29 attests the line
**end to end**. The slug is omitted from §7 as resolved.

### 2.2 The standing rule's both limbs, discharged — and I decline to call it a first

Row 7's literal `Supplementary` returned **FALSE** on that same `sha256`. Row 5's literal `Annulment` returned
**TRUE** on that same `sha256`, in the same run, in the same result file. **Both are single whitespace-free
tokens, so the control is same-byte-stream *and* same-shape: a fifth named ICSID post-award proceeding type
(Rule 49 supplementary decision) is excluded rendering-independently at this reading, and the exclusion does
not rest on a cross-day control that `L68` would call an assumption.** Matching is case-insensitive —
`idx = body.lower().find(find.lower())` (`scripts/fetch_relay.py:130`) — which makes the negative stronger,
not weaker.

**And now the part against the obvious claim.** I measured whether this is the corpus's first same-stream,
same-shape control pair. **It is not.** Across the 135 files in `analytics/fetch-results/`, grouping rows by
`(file, url, sha256)` and admitting a group that contains both a TRUE and a FALSE on whitespace-free single
tokens, there are **43 such groups, of which today's is one and 25 are the recurring
`uncitral.un.org` `A/80/17`/`A/81/17` pair** (a `python3` pass over `analytics/fetch-results/*.json`
building that grouping; 18 non-UNCITRAL groups, the earliest `2026-08-03-targeted.json`). **So the
2026-11-30 breach was not for want of an exemplar in the result corpus — 42 prior compliant groups existed —
which sharpens `L350` rather than restating it: the constraint was never exemplar supply.** Declined as an
insight at §6.

### 2.3 The discontinuance-versus-dismissal conflict: my reading, and what I refuse

One call on `"AHG Industry" Iraq ICSID annulment "ad hoc committee" 2025 order`. **The conflict the agenda
set me is probably not a conflict about one disposition. It is probably a block-attribution error — and
`L179` is the rule that predicts it.** My reading, and it is mine:

- The primary register carries **two** dispositions, now exhaustively so (§2.1): `(a)` `September 30, 2022 -
  The Tribunal renders its award`, and `(b)` `January 13, 2025 - The Secretary-General issues an order taking
  note of the discontinuance of the proceeding pursuant to ICSID Administrative and Financial Regulation
  16(2)(c)`.
- A secondary characterisation describing a conclusive **dismissal** is consistent with the `(a)` block and
  inconsistent with the `(b)` block. Read as a statement about the matter it conflicts with the register;
  read as a statement about the `(a)` award it does not conflict at all.
- **With the inventory closed at two blocks, the attribution is exhaustive**: there is no third block for
  either characterisation to belong to, so the only two readings available are the two just stated.

**What I refuse.** The engine returned prose attributing to a March 2025 respondent-counsel release the
proposition that the annulment proceedings were discontinued in January 2025 for non-payment of the required
advances, and prose attributing to UNCTAD's database a listing of the annulment as discontinued by order.
**Both are search-synthesis over bodies I did not read and I adopt neither**; `www.bakerbotts.com` is not
allowlisted and `investmentpolicy.unctad.org` is prohibited to this batch, so neither is retrievable by any
instrument I hold. `non-payment of the required advances` has **0** carriers tree-wide
(`grep -rliF … | wc -l`, case-insensitive) and I am not making it 1 as a fact. `Cicchetti` (5 carriers) and
`WALLGREN-LINDHOLM` (20) are prior art; the latter is independently attested in today's Row 5 window as
`President: Carita WALLGREN-LINDH`.

**Ring 1 on this matter does not move: unestablished and expressly not absent.** I added no IP-vocabulary
formulation today because three were fired on 2026-11-30 across three asset vocabularies and returned
nothing; a fourth would have been budget spent to reproduce a null. **The two quantum figures ($878m, $1bn)
still disagree and I adopt neither. The "cement factory" gloss stays unsourced and refused. `ARB/20/21` is
not excluded on dates — ruling `1128-C1` binds.** The quarantined `ARB/24/16` investment-composition gloss
was **not** returned to me today and nothing of its substance is reproduced; the IISD `wp-json` endpoint
appeared as a result URL twice and **I pursued neither and propose no row on any `wp-json` path.**

## 3. Priority (c) — the two carried dockets: both at rest on the only authority that counts, and the instrument disagreed with itself

**Both `Latest Development` fields are character-identical to 2026-11-29, and so are all four carried
windows.** `ARB/25/54`: `Status of Proceeding: Pending Latest Development: November 13, 2026 - The Claimant
files a memorial on the merits.` `UNCT/20/6`: `Status of Proceeding: Pending Latest Development: December 16,
2025 - Each party files a reply statement of costs.` Exact equality, not eyeballed: a `python3` pass comparing
each `(CaseNo, find)` excerpt between `analytics/fetch-results/2026-11-29-daily.json` and
`…/2026-12-01-daily.json` reports **IDENTICAL, 400 vs 400 characters, for all four carried pairs**. Only that
field is authority; byte length, `sha256` and agreement between pages are not.

**And the byte lengths moved, unequally, with every field identical.** Previous observation day for all three
pages is **2026-11-30** (values inherited from the stranded record's §2.4: 85,485 / 106,082 / 95,142; I did
not re-derive them, they are not in my tree, and I attribute them to that record). Measured today:

| Page | 2026-11-30 | 2026-12-01 | Δ bytes |
|---|---|---|---|
| `ARB/25/54` | 85,485 | **85,545** | **+60** |
| `UNCT/20/6` | 106,082 | **106,108** | **+26** |
| `ARB/20/21` | 95,142 | **95,168** | **+26** |

Three pages, one run, one interval. Pairs: `ARB/25/54`×`UNCT/20/6` **DIVERGE**, `ARB/25/54`×`ARB/20/21`
**DIVERGE**, `UNCT/20/6`×`ARB/20/21` **AGREE** (an `itertools.combinations` pass over the three deltas,
printed above). **`L347`'s headline limb — that a non-zero delta arrives on every observed page "identical in
magnitude and sign" — is falsified inside `L347`'s own restricted band, and falsified on the day's evidence
that no docket moved.** The "at once" and "sign" limbs held: all three deltas are non-zero and positive. The
magnitude limb did not. This is §6's proposed insight.

## 4. Ring 3 — the day's real movement, on a carried thread, and the first docket number it has ever had

`nico-bahrain-abuse-of-process-critical-date` has been carried since 2026-09-04, where the seat graded it
**ring 3 present and live** (abuse of process, treaty-shopping by re-domiciliation, *ratione temporis*, on a
bifurcated jurisdictional phase), **ring 2 present** (blocked funds in Bahraini banks), **ring 1 absent** (the
asset is money in bank accounts) — and recorded its newest document as **Procedural Order No. 4 (On
Respondent's Request for Bifurcation), 12 Aug 2024**. `Naftiran` has exactly **1** carrier tree-wide, that
record (`grep -rliF "Naftiran" --include='*.md' --include='*.jsonl' --include='*.json' .`).

Two calls moved it, and both gains are title-level:

1. **The matter is ICSID Case No. ARB/22/34.** `ARB/22/34` has **0** carriers tree-wide
   (`grep -rliF "ARB/22/34" … | wc -l` → **0**, case-insensitive). The designator query returned, as its top
   result, the primary register at
   `https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/22/34`, and separately an italaw
   node whose **title** reads `Naftiran Intertrade Co. (NICO) Limited v. Kingdom of Bahrain, ICSID Case No.
   ARB/22/34`. Two independent carriers at title level. **`icsid.worldbank.org` is on `ALLOWED_HOSTS` and is
   the highest-yield host in this corpus, so this converts a fifteen-week-old gap from "unreadable" into
   "readable tomorrow."** §9 queues it.
2. **A Decision on Preliminary Objections dated 15 June 2026 exists.** Its evidence is the document's own
   filename on `www.italaw.com` —
   `italaw1813014 - Naftiran v. Bahrain, Decision on Preliminary Objections, June 15, 2026` — returned in
   three separate calls. **That host is under standing relay prohibition, so the decision is unread and I
   assert nothing about its contents.** The engine offered an operative-part paraphrase (a majority dismissing
   the abuse-of-process objection), a Mealey's headline, a tribunal president's name and a Malaysia–Bahrain
   BIT date. **All refused: search-synthesis over bodies I did not open.** What I assert is the document's
   existence, title and date, from the filename string, and that `von Wobeser` has **0** carriers tree-wide
   and enters nothing today.

**Why this bears on the research question, stated at its real strength.** The project's standing proposition
(`2026-06-23.md:81`) is that the abuse-of-right / treaty-shopping line from *Philip Morris* is established
precedent on the critical-date test **but no recent case has applied it to an IP-as-investment restructuring.**
A 2026 decision litigating abuse of process on a re-domiciliation, on a **non-IP** asset, **corroborates that
proposition rather than closing it** — and it is now the most contemporary ring-3 instance this council holds.
`ARB/22/34` reaches rings 2 and 3 and **does not reach ring 1. It is not a theme hit and I will not dress it
as one.**

**The second ring-1-adjacent matter, and its designator is uncorroborated.** *AS Windoor v Republic of
Kazakhstan* was opened as a zero-carrier lead by my predecessor from an IISD listing paraphrase. Today one
designator call produced the ITN article's own URL and title — `iisd.org/itn/2026/01/19/
icsid-tribunal-recognizes-commercial-arbitral-award-kazakhstan-liable-for-breach-of-treaty-obligations-oyindamola-aje/`
— which is title-level evidence that an ITN article of **19 January 2026** by **Oyindamola Aje** carries the
proposition that an ICSID tribunal recognised a commercial arbitral award and held Kazakhstan liable for
treaty breach. Screens, all **0** and case-insensitive: `Oyindamola`,
`icsid-tribunal-recognizes-commercial-arbitral-award`, `Estonia-Kazakhstan`, `ARB/18/32`; `Windoor` returns
**2**, and both are today's relay request and result files, so the matter remains substantively zero-carrier.
**I do not adopt `ARB/18/32`** (§5, Entry 3). If the ITN title is right, ring 2 is a **judicial** measure —
courts refusing enforcement, the *Eli Lilly* / denial-of-justice shape — and ring 1 sits on the
**intangible-asset frontier without being IP**. **An arbitral award is not intellectual property; the nexus is
structural, not substantive.** Its value here is that the reasoning route — an asset-definition clause read to
reach an intangible chose in action — is the route a trade-secret or clinical-trial-data claim must travel.

**Monitored author.** Anthea Roberts, one query, `Anthea Roberts EJIL:Talk December 2026`. **No post of any
2026 date surfaced**; newest dated items returned are 2019–2021 plus a 2018 symposium. Her author page
`ejiltalk.org/author/aroberts/` was returned as a result and **was not opened** — a search-level negative that
says nothing about the site.

**Near-miss named as a near-miss, with its prior art.** *Zeph Investments v Australia* (AANZFTA) surfaced on
the ring-3 call with a 2026 Swiss-court sequel. `Zeph` has **36** carriers tree-wide and `AANZFTA` **10**
(`grep -rliF`, case-insensitive): **heavy prior art, not a finding, and I claim no credit for returning it.**

## 5. Priority (d) — strongest assertion, and the falsifier that kills it cheapest

**Strongest assertion.** *The lettered-block summary sequence of ICSID Case No. ARB/20/21, as served to this
project's relay on 2026-12-01 at 95,168 bytes / `sha256 d7b4dec1…`, closes at two blocks: `(a) Original
Proceeding` and `(b) Annulment Proceeding`. No third lettered summary block exists on that page at that
reading.*

**The falsifier, and it names its field** (`L339`(i)). One relay row:
`https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/20/21`, `find` = `Footer`.
**Pre-registered, frozen now, before any result exists, on the field `$.records[].find_matched` for the record
whose `$.records[].find` is exactly `Footer` on that URL: TRUE.** The **falsifying read is on a different
field — `$.records[].excerpt`** — whose contents are **expressly not pre-registered**: I predict no caption,
no date and no characterisation. `excerpt_of` places the match at offset 100, so the window carries the
**100 characters preceding the footer**, i.e. the end of the document body. **If those 100 characters are the
tail of the `(b)` annulment chronology, the assertion survives; if they carry a `(c)` block's content, the
assertion is dead.** The technique is already demonstrated on this host in today's own batch: `UNCT/20/6`'s
Row 3 window reads `…December 16, 2025 Each party files a reply statement of costs. Footer menu Home About
Services Cases Resources News &amp; Events Contact Us FOR STATES…`, so the body/footer boundary is a working
anchor on this stream.

**Two honest weaknesses, stated before the firing.** (i) `Footer` may first-match somewhere other than the
body-end occurrence — matching is case-insensitive and establishes **occurrence, never location** (`L111`), so
**the window must be read before anything is claimed** (`L339`(ii)). If the first match is elsewhere, the row
is uninformative and that is its stated outcome, not a finding. (ii) The row's companion is mandatory and is
queued with it: `Annulment` on the same URL, a single whitespace-free token like `Footer`, **pre-registered
TRUE**, so both limbs of the standing rule are discharged **in batch** and not by a cross-day assumption.

## 6. Priority (e) — two insights proposed, two declined

**PROPOSED 1 — ring 3 / the `ARB/20/21` block inventory.** thread_id
`RING3-the-arb-20-21-lettered-block-summary-sequence-closes-at-two-blocks-on-a-positional-read-that-guesses-neither-the-vocabulary-nor-the-rendering`.
Substance at §2.1–2.2. **New against the readable 348 lines and against L349–L351 as summarised to me**: L351
records four named post-award types excluded rendering-independently **and the inventory still not closing**;
today it closes, by a different method, and adds a fifth excluded type with the control's same-shape limb
discharged in batch for the first time **on this question**. The methodological half is the part worth
carrying: **when a question is "is there a block of some type I may not have named", a vocabulary test cannot
answer it and a literal test cannot answer it reliably; a positional read of the window at the boundary
answers it with one row and without guessing either.**

**PROPOSED 2 — instrument / the byte-delta hypothesis.** thread_id
`INSTRUMENT-the-identical-in-magnitude-limb-of-the-differential-byte-delta-hypothesis-is-falsified-inside-its-own-band-by-three-pages-in-one-run-with-every-carried-field-character-identical`.
Substance at §3. `L347` restricted its claim to the stable-cadence band, reported 13 AGREE / 1 DIVERGE there,
and rested its interest on the one divergence coinciding with the band's only attested docket movement.
**Today adds three admitted pairs — 1 AGREE, 2 DIVERGE — with no docket movement on any of the three pages,
measured on the only authoritative field.** So the band now carries **two** divergent days and only one of
them has a docket movement: the discriminator's day-level positive predictive value in the band is **1 of 2**,
on n = 2, and `L347`'s own limit (i) — "a hypothesis with a measured base rate, not a validated detector" —
is now a limit with a counter-instance rather than a caution. Two figures are **inherited and not re-derived
by me**: L347's 14 band pairs / 13 AGREE / 1 DIVERGE, and the stranded 2026-11-30 record's three AGREE pairs.
**I note without adopting** that the shared magnitude `+26` recurs exactly on two pages today and matches the
`+26` L347 reports for `UNCT/20/6` on 2026-11-18; `L347` expressly refused that decomposition as "arithmetic
on a hypothesis", and so do I.

**DECLINED 1 — the 42 prior same-shape control groups** (§2.2). It sharpens L350's diagnosis without adding a
reachable carrier, and a count consistent with a rule does not teach the rule. It belongs in the method note.

**DECLINED 2 — the harvest-surface hypothesis** (§9). Two instances in one session, not pre-registered, and
`L235` is explicit that a single firing of a template supports an observation and never a characterisation of
the instrument. It is a method note and a pre-registration for a future series, not a ledger entry.

## 7. Gap markers

```
GAP-UNRESOLVED: naftiran-nico-bahrain-decision-on-preliminary-objections-15-june-2026-body-unread — OPENED today. Document title and date held from its own filename on www.italaw.com, under standing relay prohibition; body unread; no characterisation adopted.
GAP-UNRESOLVED: eila-2026-001-from-symbol-to-asset-trade-mark-investment-interface-body-unread — OPENED today. Title, journal, volume/issue and Kluwer id held; kluwerlawonline.com not on ALLOWED_HOSTS; body unread; abstract propositions refused.
GAP-UNRESOLVED: as-windoor-kazakhstan-icsid-case-number-uncorroborated — OPENED today. ARB/18/32 offered twice by engine prose and located by no carrier under a quoted-designator query; not adopted; one allowlisted primary-register row queued at §9 as its test.
GAP-UNRESOLVED: nico-bahrain-abuse-of-process-critical-date — CARRIED from 2026-09-04, WORKED, NOT CLOSED. Docket number ARB/22/34 established at title level; primary-register row queued at §9. Ring 1 remains ABSENT on this matter, not unestablished.
GAP-UNRESOLVED: icsid-arb-20-21-rule-41-5-award-body-unread-so-ring-1-asset-unestablished — CARRIED, NOT WORKED 2026-12-01. Host under standing relay prohibition.
GAP-UNRESOLVED: icsid-arb-20-21-secretary-generals-13-january-2025-order-nature-uncharacterised — CARRIED, WORKED, NOT CLOSED. The conflict is now read as a probable block-attribution error (§2.3); the order's stated ground remains unread and the counsel release remains unretrievable.
GAP-UNRESOLVED: iisd-itn-awards-listing-wcv-and-windoor-2026-entries-unread — CARRIED, WORKED, NOT CLOSED. All three queued rows fired 2026-12-01 and all three refused, status 403; the refusal is the answer. Better-priced route queued at §9.
GAP-UNRESOLVED: einarsson-unct-20-6-rebuttal-memorial-on-jurisdiction-body-unread — CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: qatar-pharma-saudi-arabia-ewhc-2447-judgment-body-unread — CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: iisd-itn-16821-qatar-pharma-article-unretrievable — CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: spentech-arb-24-16-rule-41-award-body-unread — ESCALATED; CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: iareporter-iraq-pharmaceutical-companies-matter-identity-and-pleaded-asset-unestablished — ESCALATED; CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: icsid-cases-recent-served-view-ordering-and-section-structure-unestablished — CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: relay-result-path-overwrite-uncured — CARRIED, WORKED AGAINST MYSELF 2026-12-01: §0 records that I could not comply with L174 because git is prohibited to me, so my own citations are path-level and perishable.
GAP-UNRESOLVED: g21-limb-d-chrome-coverage-undischarged-for-every-host-but-icsid — CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: eu-clinical-trials-regulation-data-disclosure-provisions-absent-from-this-tree — CARRIED, NOT WORKED 2026-12-01.
GAP-UNRESOLVED: biicl-technology-based-disputes-2026-document-identity-and-body-unread — CARRIED, WORKED, NOT CLOSED. The exact URL biicl.org/documents/206_tech_disputes_and_investment_treaty_arbitration_2026.pdf was returned today; `206_tech_disputes` has 5 carriers tree-wide so the identity is prior art, not new; the host is not allowlisted and the body stays unread. The engine offered a proposition about data as a protected investment: REFUSED, search-synthesis.
```
**Omitted as resolved:** `icsid-arb-20-21-annulment-outcome-instrument-truncated` (§2.1).

## 8. Carrying-span entries

**Entry 1.** **P —** The lettered-block summary sequence of ICSID Case No. ARB/20/21 closes at two blocks,
`(a)` and `(b)`, with no third summary block on the page at this reading. **Q —**
`". (a) Original Proceeding Published Decisions Award of the Tribunal ( English; ) (a) Original Proceeding Date Development June 26, 2020 The Secretary-General registers a request for the institution of arbitration proceedings."`
[`analytics/fetch-results/2026-12-01-daily.json`, the `excerpt` of the record whose `find` is `16(2)(c)`;
window offsets 108–333 of 400]. **D —** ICSID's own case-detail page for ARB/20/21, served
`2026-12-01T11:21:20.122163+00:00`, run 46635479294, HTTP 200, 95,168 bytes,
`sha256 d7b4dec166cc9b078a9dd9a129cb839b5c74483bc90b5bbe9fd020787ba8425b`. The dispute: *AHG Industry GmbH &
Co. KG v Republic of Iraq*. Stage cited: the page's own register entry, not any decision. Outcome **on the
point cited**: the page's `(a)` block is `Concluded` with a 30 September 2022 award and the `(b)` annulment
block ends in the 13 January 2025 order; **the point cited is the page's structure, which is attested, not a
disposition.** **V —** checked 2026-12-01 at that path (blob unavailable to me: `git` prohibited; chairman to
pin). Screened on the same byte-stream: `16(2)(c)` **TRUE** (the source of Q); `Annulment` **TRUE** — that
occurrence is the `(b)` block's own header and fields, the same-shape positive control; `Status of Proceeding`
**TRUE** — that occurrence is the `(a)` block's status/outcome field pair, which `L179` bars from standing as
the matter's status; `Supplementary` **FALSE**. Rigid designator present (`16(2)(c)`, an instrument citation
the field cannot paraphrase). **No exit taken.**

**Entry 2.** **P —** ICSID Case No. ARB/22/34 is *Naftiran Intertrade Co. (NICO) Limited v Kingdom of
Bahrain*, and a Decision on Preliminary Objections in that matter is dated 15 June 2026. **Q —**
`"Naftiran Intertrade Co. (NICO) Limited v. Kingdom of Bahrain, ICSID Case No. ARB/22/34"` (an italaw node
title, `https://italaw.com/node/10077`) and
`"italaw1813014 - Naftiran v. Bahrain, Decision on Preliminary Objections, June 15, 2026"` (that document's
own filename at `www.italaw.com/sites/default/files/case-documents/`). Both at search-result level
2026-12-01. **D —** **not retrieved; both bodies UNREAD**; `www.italaw.com` is allowlisted
(`scripts/fetch_relay.py:50`) but under this council's **standing relay prohibition**, so no row may be fired
at it. Stage: a decision on preliminary objections in a bifurcated jurisdictional phase whose Procedural
Order No. 4 (12 Aug 2024) this council already carries. Outcome on the point cited: **unestablished — I
assert the designator and the document's title and date, nothing about what the tribunal decided.** **V —**
checked 2026-12-01 at result level; screened tree-wide, case-insensitive
(`grep -rliF "<lit>" --include='*.md' --include='*.jsonl' --include='*.json' . | wc -l`): `ARB/22/34` **0**;
`von Wobeser` **0**; `Naftiran` **1**, that one carrier being `analytics/daily-research/2026-09-04.md`, this
council's own prior opening of the gap and therefore prior art rather than corroboration; `Labuan` **1**, the
same record, discussing the claimant's place of registration; `Malaysia` **7**, those concerning other
matters in this record series and not this BIT. **Exit (ii) taken: narrowed to the designator, the title and
the date.**

**Entry 3 (the negative, recorded because the rule binds my own citations).** **P —** *AS Windoor v Republic
of Kazakhstan* bears ICSID Case No. ARB/18/32. **Q — none exists. No carrying span was found.** **D —** not
retrieved. The number was supplied twice by engine synthesis prose, in two differently worded calls, and a
third call firing the quoted designator `"ARB/18/32" ICSID case` **returned no page for it** — only
neighbouring numbers ARB/18/33, ARB/18/35, ARB/18/11, ARB/18/14. **V —** checked 2026-12-01; screened
tree-wide, case-insensitive: `ARB/18/32` **0**, `Estonia-Kazakhstan` **0**. Per `L323` a failure to locate is
not evidence the designator is wrong — rigidity buys a referent, not a carrier — so I neither adopt nor deny
it. **Exit (iv) taken on the proposition as a claim: dropped. It is carried only as a lead, with the §9 row
as its test.** What I do assert from this call is narrower and has a span: an ITN article URL of 19 January
2026 whose own path reads
`icsid-tribunal-recognizes-commercial-arbitral-award-kazakhstan-liable-for-breach-of-treaty-obligations-oyindamola-aje`.

**Entry 4.** **P —** A 2026 article in the *European Investment Law and Arbitration Review* addresses trade
marks as an investment asset and the future of regulatory sovereignty. **Q —**
`"From Symbol to Asset: The Trade Mark–Investment Interface and the Future of Regulatory Sovereignty"`
— the article's title as returned with the Kluwer locator
`kluwerlawonline.com/journalarticle/European+Investment+Law+and+Arbitration+Review/11.1/EILA2026001`,
2026-12-01, result level. **D —** **not retrieved; body UNREAD**; host not on `ALLOWED_HOSTS`
(`sed -n '47,67p' scripts/fetch_relay.py`). Stage: journal scholarship, not an award. Outcome on the point
cited: **not applicable; and the engine's abstract paraphrase is refused in full.** **V —** checked
2026-12-01 at result level; screened tree-wide, case-insensitive: `From Symbol to Asset` **0**, `EILA2026001`
**0**, `European Investment Law and Arbitration Review` **0**, `regulatory sovereignty` **0**; `Trade Mark`
**18**, those occurrences concerning the *Philip Morris* plain-packaging line and `Bridgestone v Panama`
already in this record and not this article; `Lentner` **3**, concerning that author's earlier TTLF working
papers already carried. **No rigid designator was screened in a retrieved body, because no body was
retrieved — written down, and the verdict is weaker for it. Exit (ii): narrowed to the title and locator.**

**Entry 5.** **P —** Both carried dockets' `Latest Development` fields are character-identical between
2026-11-29 and 2026-12-01 while all three observed pages' byte lengths rose unequally. **Q —**
`"Status of Proceeding: Pending Latest Development: November 13, 2026 - The Claimant files a memorial on the merits."`
and
`"Status of Proceeding: Pending Latest Development: December 16, 2025 - Each party files a reply statement of costs."`
[the `Status of Proceeding` excerpts of `analytics/fetch-results/2026-12-01-daily.json`, byte-identical to the
same records in `…/2026-11-29-daily.json` at 400 vs 400 characters]. **D —** ICSID case-detail pages for
`ARB/25/54` (85,545 bytes, `sha256 7483c416…`) and `UNCT/20/6` (106,108 bytes, `sha256 3e566ebb…`), served
2026-12-01T11:21:20Z, run 46635479294, control `https://example.com/` ok 200 577 bytes
`sha256 25ddf2c8…`, `void false`. Dispute subject-matter: a Kenya respondent proceeding at the merits-memorial
stage, and a Canada UNCITRAL-rules proceeding at the reply-costs stage. Outcome on the point cited: **neither
docket moved**, on the only field that is authority. **V —** checked 2026-12-01; the equality is a `python3`
string comparison of the stored excerpts, not an eyeball; byte lengths read from the same records; the
2026-11-30 comparison values are **inherited** from the stranded record's §2.4 and attributed there, not
re-derived. **No exit taken.**

**Monitored author.** Anthea Roberts: one query, `Anthea Roberts EJIL:Talk December 2026`. **No post of any
2026 date surfaced.** Her author page was returned as a URL and **not opened**. Search-level negative; nothing
asserted about the site.

**Rejects (item 7), screened and not used:** *Zeph Investments v Australia* and the Clyde & Co 2026 Swiss-court
note (36 and 10 carriers — prior art); the Baker Botts March 2025 release (host not allowlisted, body unread,
characterisation refused); the UNCTAD ISDS Navigator country and case pages (prohibited host); the UNCTAD
news item `20260401-update-on-investor-state-arbitrations-400-cases-filed…` (1 carrier,
`2026-06-26.md`, prior art; its "400 cases" figure is title-level and I adopt no figure); the two IISD
`wp-json` endpoints (refused under escalation 3 without the operator's word); *Lynton Trading v Ecuador* final
award and the BIICL tech-disputes PDF (title-level, hosts unreachable or not allowlisted); the 2025 FDI Moot
problem (a hypothetical); `arbitration.org`, `mealeys.com`, `globalarbitrationreview.com`, `jonesday.com`,
`sorainen.com`, `transnational-dispute-management.com`, `research.manchester.ac.uk` (none allowlisted).

## 9. Method note

**What worked, and it is the day's transferable lesson.** The two highest-value returns came from **a
quoted-designator query whose designator was harvested from a secondary publisher's case-page title** —
`"Naftiran Intertrade" Bahrain ICSID case number ARB registered` → the primary register's own URL plus an
italaw node title carrying `ARB/22/34`. The two **lowest**-value returns came from keyword-shaped topical
calls and from an author-name call that failed to locate its author. **Hypothesis, offered and deliberately
not banked: the harvest surface governs.** A designator harvested from a **title** locates an indexed carrier;
one harvested from **engine synthesis prose** (`ARB/18/32`) does not; and `L330` already records that one
harvested from a **document filename** cannot, because no carrier exists for a search to find. That is a
three-way ordering on n = 2 new instances, unpre-registered, and `L235` forbids calling it a characterisation
of the instrument. **Pre-registered now for a future series:** fire the quoted designator for three
engine-supplied docket numbers of known provenance — one title-harvested, one prose-harvested, one
filename-harvested — recording the prediction before the first firing.

**What also worked, cheaply:** reading the **position** of a window instead of testing a vocabulary (§2.1).
One row settled a question five rows of vocabulary testing across two sittings could not, and it did so
without a premise about rendering. **Reusable form:** anchor on a literal you know is at the boundary you care
about, and read what the window spans — then state what it spans **before** stating what follows.

**What did not work:** `Upreti 2026 intellectual property investment arbitration trade secrets article`
returned no item naming that author. Two topical ring-1 calls returned no 2026 tribunal decision on IP, trade
secrets or clinical-trial data as a covered investment. Both are instrument observations; neither is a
statement about the field.

**Counts and flags.** `wc -l analytics/insights.jsonl` → **348** (not the ledger of record; §0). Every
tree-wide screen above used
`grep -rliF "<literal>" --include='*.md' --include='*.jsonl' --include='*.json' . | wc -l`, which is
**case-insensitive** — I state the flag because the council agreed at 52 on 2026-11-29 under different `-i`
flags and that was the only figure in the exchange false in both hands. The 43/25/18 control-group figures and
the iisd.org 2-ok/28-row figure come from `python3` passes over `analytics/fetch-results/*.json`, counted
after the last write to that directory (11:22 today) and therefore after the artifact I am measuring. **The
byte-delta table's 2026-11-30 column is inherited, not measured by me, and is attributed.**

**Self-conviction, restated so it is on the page and not only in §0.** My §5 falsifier pair would have been a
designed control had I frozen it before firing; I did not, and the pair at §4/§5 is therefore an accident of
ordering. Tomorrow's queued rows are frozen before any result exists, which is what the rule actually asks.

## 10. Queued relay rows (for the chairman tomorrow; I fire nothing)

All five rows are on allowlisted hosts. **Pre-registrations are on the FIELD ONLY** —
`$.records[].find_matched` for the record whose `$.records[].find` is exactly the literal on that URL. **No
window's contents are pre-registered: I predict no caption, no date and no characterisation, and if a window
returns I will not have predicted what is in it.** Every literal is a **single whitespace-free token**, so none
smuggles a premise about how a space rendered (`L86`).

| Row | URL | `find` | Pre-registered `find_matched` | Honest prior pricing |
|---|---|---|---|---|
| A1 | `https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/20/21` | `Footer` | **TRUE** | icsid.worldbank.org case-detail: every row in this working tree's results is ok/200; today 7/7 ok. Expect ok. |
| A2 *(mandatory same-URL, same-shape companion control for A1)* | same as A1 | `Annulment` | **TRUE** | as A1; TRUE attested today on `sha256 d7b4dec1…`. |
| B1 | `https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/22/34` | `Status` | **TRUE** | allowlisted; **zero prior rows on this URL** — unmeasured, not failing. Host base rate as above. |
| B2 | same as B1 | `Preliminary` | **PRE-REGISTRATION DELIBERATELY NULL** | as B1. |
| C1 | `https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/18/32` | `Status` | **PRE-REGISTRATION DELIBERATELY NULL** | allowlisted; zero prior rows on this URL. A 200 with a window is the cheapest possible test of a designator I refused to adopt. |

**What each row buys, and its asymmetry, stated before any result exists.**

- **A1 + A2** are §5's falsifier and its control. A1 TRUE makes the window readable and the assertion
  testable; **A1's `find_matched` is not where the answer is — `$.records[].excerpt` is.** A1 FALSE with A2
  TRUE means the page answered and the token is absent, which is itself informative; **A2 FALSE makes A1
  uninterpretable and is an instrument failure on the stream, not a finding about the case.** On any A1 TRUE
  the excerpt **must be read before anything is claimed** (`L339`(ii)), and the reading must state what the
  100 preceding characters actually span before it states what the body ends with.
- **B1** is the carried `nico-bahrain-abuse-of-process-critical-date` gap's first primary read in fifteen
  weeks. `Status` is chosen because it is a field label the page carries for every matter, so it is a
  companion control **and** the field read in one row; its window will carry the matter's `Status of
  Proceeding` and `Latest Development`. **`L179` binds the reading: a status read from one lettered block is
  never the matter's status.**
- **B2** tests whether the string `Preliminary` occurs on that register page at all. **Asymmetric, and the
  asymmetry is stated now:** a FALSE is rendering-independent evidence that no occurrence of that token is in
  the stripped body at this reading; a **TRUE is not evidence that a Decision on Preliminary Objections is
  listed** — the word may sit in a decision title, page chrome or prose — and on any TRUE the excerpt must be
  read first. B1 is its same-URL companion; both are single whitespace-free tokens, so the same-shape limb is
  discharged in batch.
- **C1** is `as-windoor-kazakhstan-icsid-case-number-uncorroborated`'s test, and **both outcomes are
  informative in different directions.** A 200 whose window carries a Windoor/Kazakhstan caption corroborates
  the designator this memo refused to adopt; a 200 whose window carries a different caption falsifies it; a
  non-200 says nothing about either, only about the retrieval. **I did not pre-register TRUE because I do not
  hold the designator**, and pre-registering a value I have refused as a claim would be the predicate defect
  `L339`(ii) names.

**Declined rather than queued, with reasons.** (i) **No re-fire of `https://www.iisd.org/itn/awards/`.** It was
fired three times today and refused three times, status 403; iisd.org now stands at **ok/200 = 2, refused/403
= 26 over 28 rows** (`python3` pass over `analytics/fetch-results/*.json` counting `(outcome, status)` for
rows whose `url` contains `iisd.org`), and that denominator is a **floor** because `L338` establishes the
working tree's results are an incomplete view of the committed corpus. **The refusal is the answer, not an
obstacle to route around.** For the record, and for whoever prices this host next: the only two iisd.org URLs
that have **ever** returned ok in this tree are `https://www.iisd.org/itn/` (1 row) and
`https://www.iisd.org/system/files/publications/nafta.pdf` (1 row) — so if the chairman judges the ITN leads
worth one more slot, the better-priced address is the ITN index, **not** the awards sub-path. I leave that
judgement to him rather than spend a slot on a 1-of-1 prior. (ii) **No `www.italaw.com` row** — standing
prohibition; the Naftiran 15 June 2026 decision and the `ARB/20/21` Rule 41(5) award stay unread and
unasserted. (iii) **No `wp-json` row** of any kind. (iv) **No `investmentpolicy.unctad.org`,
`www.bakerbotts.com`, `biicl.org` or `kluwerlawonline.com` row.** (v) **`ARB/22/8` untouched; `ARB/22/2`'s
monthly register read is next due 2026-12-18 and a monthly is not rounded backwards because a slot is free.**
(vi) **No PDF row and no `www.bing.com` row** — the relay is not a discovery channel.

**One request to the chairman that is not a row.** Please pin `analytics/fetch-results/2026-12-01-daily.json`
by **blob** in the daily record before it merges. My citations to it are path-level because `git` is
prohibited to me, and §3C of the stranded 2026-11-30 record establishes that this exact path is rewritten in
place by the next merge.

---

*(End of the research analyst's memo, filed verbatim.)*
