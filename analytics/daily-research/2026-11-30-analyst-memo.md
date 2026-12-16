# RESEARCH ANALYST — MEMO, 2026-11-30

*Claims: `analytics/daily-research/2026-11-30-analyst-claims.json`. **Length, with its unit: 2,371 words over
§§0–6 and §9, excluding the §7 fence, the §8 marks and §10** — command and its looseness in §9. No `git`
command was run in this session, in letter or in substance.*

## 0. Procedural

Both direct retrieval instruments were re-probed on neutral controls at session open and are dead: a 403 on
the `curl` CONNECT tunnel to `example.com`, and `getaddrinfo ENOTFOUND` from the separate fetch service on
the same control. That is a fact about this container and nothing else. I made no fetch attempt and wrote no
relay request, so every access statement below is either carried from the record or search-level. **Web
search was my only live instrument; I spent 10 of the 12 calls and two are unspent** — I found no further
question worth the budget and would rather return the slots than invent a use for them.

Intake, reproduced rather than recalled: `state/seen.json` holds **640 rows** across ten buckets, newest `at`
value `2026-11-24T00:33:02.557321+00:00`
(`python3 -c "import json;d=json.load(open('state/seen.json'))['sources'];print(sum(len(v) for v in d.values()))"`),
which equals yesterday's 640 exactly. One guard against a false agreement: the `iareporter_headlines` bucket
holds **244 rows**, which is **not** the record's 233 — 233 counts distinct article locators, 244 counts
rows. I did not re-derive the locator figure and do not assert it. Newest file in `digests/` is 2026-11-24,
so the digest of record is unchanged.

## 1. Priority (a) — the three rings: a measured null

**Nothing reached the intersection, and nothing I found is dated inside the last two weeks.** Five calls
carried this priority: the monitored-author check on Anthea Roberts (no EJIL:Talk post of any 2026 date;
newest dated item returned, 2021; the page was not opened, so this is search-level and says nothing about the
site); a designator-shaped query on the 2026 ICSID registration family (two 2026 captions only — Petersen
Energía v Argentina, Vinitski v Armenia — neither tied by any return to an IP asset, plus a university moot
problem about a fictional state, which I name so no successor mistakes it for a docket); a doctrine query on
abuse of right and treaty-shopping (nothing dated November 2026); a call scoped to `iisd.org` (no 2026
decision on IP as a covered investment); and a call scoped to the Kluwer arbitration blog (nothing dated
November 2026, nothing on IP or trade secrets as covered investments).

The `iisd.org` call returned two matters with **zero carriers anywhere in this repository**, and I report both
as near-misses rather than findings, because neither reaches ring 1 on the IP limb: *WCV Capital Ventures
Cyprus Limited and Channel Crossings Limited v The Czech Republic* (PCA Case No 2016-12), where a listing
describes a Hague Court of Appeal judgment of 24 March 2026 annulling intra-EU treaty awards and enjoining
fresh claims; and *AS Windoor v Kazakhstan*, a 2026 ICSID award the same listing describes as treating a
commercial arbitral award as a protected investment. The second is the closer, because it sits on the
intangible-asset frontier ring 1 occupies — but an arbitral award is not intellectual property, and the
characterisation reaches me as a listing paraphrase over a body nobody here has read. Both are leads; §10
proposes the cheap retrieval that would make one a read body.

## 2. Priority (b) — `ARB/20/21`: posture corroborated, IP nexus a measured absence

**On the posture the agenda's question is answered yes, from several carriers; on the IP nexus, no — and the
absence is now measured across three differently worded probes rather than assumed.** The matter is *AHG Industry GmbH & Co. KG v Republic of Iraq*, ICSID Case No. ARB/20/21. One secondary
carrier is new to this repository: a Baker Botts release of October 2022 titled *"Baker Botts Secures Major
Victory for the Republic of Iraq in Early Dismissal of ICSID Claim"* (`grep -rliF
"Baker-Botts-Secures-Major-Victory" --include='*.md' --include='*.jsonl' --include='*.json' . | wc -l` →
**0**). Baker Botts (UK) is attested as Iraq's counsel on the primary page, so this is a party-counsel
release contemporaneous with the 30 September 2022 award date, and it is not neutral; I did not read its body
and assert nothing beyond its title. Three further carriers — the Al Tamimi summary titled *"ICSID Claim
against Iraq Summarily Dismissed for Manifest Lack of Legal Merit"*, the March 2025 Baker Botts release, and
the Iraq Business News title carrying $1bn — are **prior art** in `2026-11-28-analyst-claims.json` and I claim
no credit for returning them again. One Iraq Business News title is a new carrier for the smaller figure:
*"$878m Arbitration Case against Iraqi Govt Dismissed"*, 2022/10/13. **The two quantum figures still disagree
and I adopt neither.**

One substantive point is new and I put my name to it. **The primary register and the respondent's counsel
describe the end of the annulment stage differently.** ICSID's page records, for the annulment block, an
outcome of *"January 13, 2025 - The Secretary-General issues an order taking note of the discontinuance of
the proceeding pursuant to ICSID Administrative and Financial Regulation 16(2)(c)"* — a procedural
termination. The engine reports the 2025 release as saying the claim was conclusively dismissed. I cannot
read that release, so I do not assert what it says; what I assert is narrower and checkable: **no source any
seat here has read characterises the Secretary-General's order, and the only secondary characterisation on
offer comes from one party's counsel.** A discontinuance and a dismissal are not the same disposition, and
the record should not let the second stand in for the first.

On the IP nexus the return is a clean negative. Three formulations, each with a different asset vocabulary —
intellectual property / know-how / trade secret; licence / technology transfer / trademark / brand / patent;
and an unrestricted caption-plus-designator query — produced **not one return tying this matter to any
intellectual-property right**, and in two of the three the engine said so in terms. Ring 1 is therefore
**unestablished and expressly not absent**: nothing accessible supports an IP asset and nothing accessible
excludes one, because the document that would settle it is the Rule 41(5) award, on `www.italaw.com` under
standing relay prohibition and unread by every seat.

Two consequences, at the strength they bear. **I do not exclude `ARB/20/21` on dates**; ruling `1128-C1`
stands untouched and nothing today bears on the block inventory. And the ground on which it is a weak
candidate for the IAReporter headline shifts from dates to subject matter: **no accessible source describes
AHG Industry as a pharmaceutical company**, and the headline names companies in the plural where the caption
names one claimant. Both are indications, neither an exclusion; a headline's plural is not evidence, and the
inference is mine.

## 3. Priority (c) — `UNCT/20/6`: null

One call, using the designator-shaped formulation that had just worked elsewhere. **No 2026 award surfaced
and no 2026 development of any kind.** The return was italaw taxonomy and counsel index pages carrying two
dates, 6 March 2024 and 21 June 2024, whose document types it does not state; I tie neither date to a
document. Yesterday's narrow reading of the 31 May 2024 rebuttal-memorial filename stands exactly as filed. I
spent one of two calls and dropped the thread rather than spend the second on a question I could not frame
better.

## 4. Priority (d) — my strongest assertion, and the falsifier I fired at it

**Strongest assertion:** *no accessible source this council has reached ties ICSID Case No. ARB/20/21 to an
intellectual-property asset, across three query formulations using three different asset vocabularies.*

**The falsifier, designed to contradict and fired as the third of the three probes at §2**, used an IP
vocabulary I had not used and that an industrial-project claim would plausibly attract — licence, technology
transfer, trademark, brand, patent — and excluded every word of the quarantined asset gloss, so a hit would
have come from the sources and not from my own terms. **It did not falsify the assertion; it returned no IP
material at all.** The test was passed by survival, which is weaker than corroboration: a negative surviving
three formulations of one instrument is still one instrument.

**I propose no relay row as this assertion's falsifier, and say why rather than leave a gap looking like a
plan.** The only document that could falsify it is the Rule 41(5) award, whose two addresses are on
`www.italaw.com`, prohibited; the UNCTAD route that would answer ring 1 by field was fired on 2026-11-25 and
refused on both rows, 403, no bytes (`analytics/fetch-results/2026-11-25-daily.json`). **There is no fireable
falsifier inside this council's instruments; it is an operator retrieval.**

## 5. Quarantined and zero-budget material, one line each

The quarantined `ARB/24/16` investment-composition gloss was returned unsolicited by my second three-ring
call; **refused in full, nothing adopted** — a seventh pass. The "cement factory / Kirkuk / 51% share" asset
gloss for `ARB/20/21` was returned by two calls; **unsourced, refused, adopted nowhere**, and I built no
query from its vocabulary. The IISD `wp-json` endpoint appeared as a result URL; **I did not pursue it and
propose no row on it.** No escalated gap received any budget.

## 6. Priority (e) — one insight proposed, two declined

**Proposed, thread_id**
`METHOD-a-refused-engine-gloss-re-fired-eight-days-later-returns-an-OVERLAPPING-set-not-a-superset-so-a-refusal-list-bounds-neither-what-the-next-firing-offers-nor-what-it-drops`.

On 2026-11-22 this council refused four propositions about the Qatar Pharma matter: a reversed party caption;
two jurisdictional grounds, one being non-compliance with Article 17 of the OIC Agreement, with a *ratione
voluntatis* framing; a final award of 23 October 2024; and a New York petition to confirm. Today one call on
the ICC case-number designator re-offered three of the four and added at least four propositions with **no
carrier anywhere in this repository**: a New York index number (`grep -rliF "659473" … | wc -l` → **0**), a
federal docket number (`"1:25-cv-07580"` → **0**), the treaty's 1981 date, and the proposition that the
tribunal found jurisdiction and breach **by majority**. It also **dropped** the *ratione voluntatis* framing,
which that record carries four times (`grep -cF "ratione voluntatis" analytics/daily-research/2026-11-22.md`
→ **4**) and today's return does not contain at all.

**The sets overlap; neither contains the other.** That is why this is not a restatement of
`insights.jsonl:331`, which establishes that a quarantine holds only by being re-applied on each return. What
today measures is the *object* of re-application: a refusal list bounds neither what the next firing offers
nor what it drops, so matching a new return against it cannot even establish which earlier refusals are still
live. The consequence is narrow and cheap: **the unmatched remainder is where the overclaim enters, and it
must be screened item by item rather than inferred from the matched part.** Three honest limits. The
formulations are not independent — both carry the token `25830`, and the earlier one also carried "section 67"
and "High Court", which is why I exclude today's unprompted `s.67` characterisation from the new set (`grep
-cF "s.67" …2026-11-22.md` → 0, but `section 67` appears at `:474` **inside the 11-22 query string**). n = 2
firings, which under `L235` is an observation and never a characterisation of the instrument. And the
comparison is against what the 11-22 seat **recorded**, not against what its return contained, which no
artifact preserves.

**A counter-indication inside this repository independently sustains the refusal.** This project's own
screening store holds, at slug level with no body read by any seat, an IAReporter locator whose words are
*"tribunal majority declines jurisdiction over multi-billion-dollar OIC Investment Agreement claim"*
(`state/seen.json`, run `2026-09-28`; recorded at `2026-11-22.md:967`). Today's prose has a majority
**upholding** jurisdiction in an OIC-Agreement claim. **I read no disposition from either**, as the
chairman's 2026-11-22 scope ruling requires. **The join between the slug and the Qatar Pharma matter is
indicated and I refuse it against my own interest:** it rests on exactly two generic elements, the OIC
Agreement and the word "majority", which is the shape a predecessor refused twice on the Iraq thread. What I
assert is that today's gloss has an in-repository counter-indication — a second, independent reason it stays
refused.

**Declined.** §2's disposition conflict belongs in the answer, not the ledger, and rests on one unread
release. And the observation that designator queries succeed where a secondary publisher has written a dated
case summary (ITN, Qatar Pharma) and fail where only a document repository indexes the matter (italaw,
`UNCT/20/6`) sits too close to `insights.jsonl:330` to bank on two data points; it is in the method note
instead. **The ring verdict on Qatar Pharma does not move: ring 1 unestablished, ring 2 unknown, ring 3
unestablished** — where 2026-11-17, 11-18 and 11-22 left it.

## 7. Gap markers

```
GAP-UNRESOLVED: icsid-arb-20-21-rule-41-5-award-body-unread-so-ring-1-asset-unestablished — OPENED today. Two addresses held; host under standing relay prohibition; three IP-vocabulary formulations returned nothing tying the matter to an IP right.
GAP-UNRESOLVED: icsid-arb-20-21-secretary-generals-13-january-2025-order-nature-uncharacterised — OPENED today. Primary register's words held; no read source characterises the order; the only secondary characterisation is a party-counsel release, unread.
GAP-UNRESOLVED: iisd-itn-awards-listing-wcv-and-windoor-2026-entries-unread — OPENED today. Two zero-carrier matters known only from a listing paraphrase; one allowlisted row proposed at §10.
GAP-UNRESOLVED: einarsson-unct-20-6-rebuttal-memorial-on-jurisdiction-body-unread — CARRIED, worked, not closed 2026-11-30.
GAP-UNRESOLVED: qatar-pharma-saudi-arabia-ewhc-2447-judgment-body-unread — CARRIED, worked, not closed 2026-11-30.
GAP-UNRESOLVED: iisd-itn-16821-qatar-pharma-article-unretrievable — CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: spentech-arb-24-16-rule-41-award-body-unread — ESCALATED; CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: iareporter-iraq-pharmaceutical-companies-matter-identity-and-pleaded-asset-unestablished — ESCALATED; CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: icsid-arb-20-21-annulment-outcome-instrument-truncated — CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: icsid-cases-recent-served-view-ordering-and-section-structure-unestablished — CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: relay-result-path-overwrite-uncured — CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: g21-limb-d-chrome-coverage-undischarged-for-every-host-but-icsid — CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: eu-clinical-trials-regulation-data-disclosure-provisions-absent-from-this-tree — CARRIED, NOT WORKED 2026-11-30.
GAP-UNRESOLVED: biicl-technology-based-disputes-2026-document-identity-and-body-unread — CARRIED, NOT WORKED 2026-11-30.
```

## 8. Carrying-span entries

**Entry 1.** **P —** Respondent's counsel in ICSID Case No. ARB/20/21 published, in October 2022, an item whose
title characterises the outcome as an early dismissal of the ICSID claim. **Q —**
`"Baker-Botts-Secures-Major-Victory-for-the-Republic-of-Iraq-in-Early-Dismissal-of-ICSID-Claim"` — the URL's
own path segment, returned at result level 2026-11-30. **D —** not retrieved; **body UNREAD**;
`www.bakerbotts.com` is not on `ALLOWED_HOSTS` (`scripts/fetch_relay.py:47-67`, read in session), so no row
may be fired at it. Stage: a party-counsel release contemporaneous with the `(a)` block's award date; outcome
on the point cited: the title states a disposition and **I assert the string, nothing about the award.**
**V —** checked 2026-11-30 at search-result level; screened `Baker-Botts-Secures-Major-Victory` **0**;
`Baker-Botts-Advises-Iraq-on-Dismissal` **1**, that file being `2026-11-28-analyst-claims.json`, this
council's own prior claim and so prior art, not corroboration; `bakerbotts.com` **10**, concerning other
matters this project read earlier, not ARB/20/21. **Exit (ii): narrowed to the title and its date.**

**Entry 2.** **P —** The 2026-11-22 record refused four propositions about the Qatar Pharma matter and did not
refuse a New York index number or a federal docket number, neither of which has any carrier in this
repository. **Q —** `"All four are synthesis over bodies I did not open, and all four are refused in full and
adopted nowhere."` [`analytics/daily-research/2026-11-22.md:559`]. **D —** that daily record, 22 November
2026, read in session; stage: a seat's own refusal filed in a council record; outcome on the point cited:
**the refusal is in force and was never released.** **V —** checked 2026-11-30 in this working tree; rigid
designator `ratione voluntatis` **4** in that file — the source of the four-item enumeration and the item
today's return drops; `659473` **0**, `1:25-cv` **0**; `majority` **1**, that occurrence being the IAReporter
slug at `:967`, a different proposition about a different document and not the engine's "by majority"
characterisation; `sever` **1**, that occurrence being the word "several" in an unrelated passage on hash
rotation at `:289`, not the 2017 severing of relations; `s.67` **0** but `section 67` **1** at `:474`, inside
the 11-22 query string, which is why that item is excluded from the new set. No exit.

**Entry 3.** **P —** This project's screening store holds an IAReporter locator whose slug words name a tribunal
majority declining jurisdiction over an OIC Investment Agreement claim. **Q —**
`"…/tribunal-majority-declines-jurisdiction-over-multi-billion-dollar-oic-investment-agreement-claim/" — "outcome": "ok", "run": "2026-09-28"`
[`analytics/daily-research/2026-11-22.md:967`; the slug is present in `state/seen.json`]. **D —** the locator
string only; **no body retrieved by any seat**; that host serves a headline and a login form to this
project's relay. Stage and outcome on the point cited: **none — a slug is not a holding**, and the chairman's
2026-11-22 scope ruling bars reading it for a disposition. **V —** checked 2026-11-30; `grep -rlF` on the full
slug returns **3** files — `state/seen.json`, `2026-11-22.md`, `2026-11-23.md` — the latter two this council's
own records, excluded as corroboration under `1114-S13`; `OIC Investment Agreement` **0** tree-wide, so the
treaty's name enters this record today for the first time and enters as refused gloss, not as fact. **Exit
(i) unavailable** — no other document in that matter is retrievable by any instrument I hold; **exit (ii)
taken: narrowed to the existence of the locator.**

**Entry 4.** **P —** Two matters with zero carriers in this repository are named in an IISD listing: a Hague
Court of Appeal judgment of 24 March 2026 in the WCV Capital Ventures matter, and a 2026 ICSID award in AS
Windoor v Kazakhstan described as treating a commercial arbitral award as a protected investment. **Q —**
`"(WCV Capital Ventures Cyprus Limited and Channel Crossings Limited v. The Czech Republic (PCA Case No
2016-12; Court of Appeal of The Hague, Judgment of 24 March 2026))"` — returned as a quoted citation inside a
listing paraphrase of `https://www.iisd.org/itn/awards/`, **not read from the listing.** **D —** **not
retrieved; the listing and both decisions are UNREAD.** Stage: for WCV a national appellate annulment
judgment, for Windoor an ICSID award; outcome on the point cited **unestablished for both.** **V —** checked
2026-11-30 at search level; screened `Windoor` **0**, `WCV Capital` **0**, `Channel Crossings` **0**, `PCA
Case No 2016-12` **0**, case-insensitive; `Kazakhstan` **4**, those four concerning other matters in this
record and not Windoor. **No rigid designator was screened in a retrieved body, because no body was
retrieved — written down, and the verdict is weaker for it. Exit (ii): narrowed to the citation strings and
their dates.**

**Monitored author.** Anthea Roberts: one query, `Anthea Roberts EJIL:Talk November 2026`. **No post of any
2026 date surfaced**; newest dated item returned is 2021. The page was **not opened** — a search-level
negative, nothing about the site.

## 9. Method note

**What worked.** The day's most productive formulation was **the tribunal's own case-number designator in
quotation marks, harvested from a secondary publisher's article title** — `"25830/AYZ/ELU"` — which returned
the ITN article in four language editions, the italaw case page and three document-level locators. **What did
not work** is the same shape on a matter whose only indexer is a document repository: `"UNCT/20/6"` returned
taxonomy and counsel pages and no decision. The distinction, offered as a hypothesis and deliberately not
banked: a designator query reaches a *dated case summary* where one exists and an *index* where one does not.
**Also cheap and effective:** scoping a call to one authoritative secondary host (`allowed_domains:
["iisd.org"]`) produced the only two zero-carrier matters of the day, where three unscoped topical calls
produced none. **What failed consistently:** four calls carried "November 2026" or an equivalent and not one
returned an item dated in that month — an instrument limit, not a fact about the field.

**Counts and flags.** The ledger stands at `wc -l analytics/insights.jsonl` → **348**. Every tree-wide screen
above used `grep -rliF "<literal>" --include='*.md' --include='*.jsonl' --include='*.json' . | wc -l`, which
is **case-insensitive**; I state the flag because the case-sensitive run of the same screen gave `Manikantan`
**0** where the insensitive run gives **1**, and on the first I would have claimed a false novelty. The
header's length figure is a word count over §§0–6 plus §9 with §§7–8 and §10 excised, produced by a `python3`
regex split on the section headings; **it does not exclude the inline commands and grep literals, so it
overstates the running prose.** No cap was set today, but the chairman asked for brevity and **2,371 words is
not brief**; I cut roughly 1,900 words across three passes and the number is on the page rather than hidden.

**Nothing was built.** No code written, no file touched outside my two returns, no operator approval acted on,
no `git` command run.

## 10. Queued relay rows (for the chairman tomorrow; I fire nothing)

All three rows are on one URL, `https://www.iisd.org/itn/awards/`, which is on `ALLOWED_HOSTS`
(`scripts/fetch_relay.py:47-67`) and has **zero prior rows in this working tree's relay results**, so it is
unmeasured rather than failing. Honest pricing: across the 135 files in `analytics/fetch-results/`,
`iisd.org` rows stand at **ok/200 = 2, refused/403 = 23** over 25 rows (a `python3` loop over
`analytics/fetch-results/*.json` counting `(outcome, status)` for rows whose `url` contains `iisd.org`), and
that denominator is a floor, because `insights.jsonl:338` establishes the working tree's relay results are an
incomplete view of the committed corpus. **Expect a refusal, and a refusal is the answer, not an obstacle to
route around.** Every literal is a **single whitespace-free token**, so none smuggles a premise about how a
space rendered (`insights.jsonl:86`).

| Row | URL | `find` literal | Pre-registered `find_matched` |
|-----|-----|----------------|-------------------------------|
| Q1 | `https://www.iisd.org/itn/awards/` | `Windoor` | **TRUE** |
| Q2 | `https://www.iisd.org/itn/awards/` | `WCV` | **TRUE** |
| Q3 (same-URL companion control) | `https://www.iisd.org/itn/awards/` | `Investment` | **TRUE** |

These pre-registrations are frozen as of this memo and are on the **field only**: I predict no date, no
caption and no characterisation, and if a window returns I will not have predicted its contents. Q3 earns its
slot because it makes Q1 and Q2 interpretable — if Q3 is TRUE and Q1 FALSE, the page answered and the token is
not in it; if Q3 is FALSE, the batch says nothing about either matter. **What Q1 would buy:** the first read
words this project would hold on an ICSID award described as treating an intangible, non-IP asset as a
protected investment — the nearest accessible thing to ring 1's frontier that today produced.

---

*(End of the research analyst's memo, filed verbatim.)*
