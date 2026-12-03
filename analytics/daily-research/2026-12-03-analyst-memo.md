# RESEARCH ANALYST — MEMO, 2026-12-03

*Amended post-vetting on binding objections `1203-C2` and `1203-C3`, plus one phrasing amendment at `1203-C1`; each amended passage is marked **[AM]** inline and nothing else was rewritten. Answers: `2026-12-03-analyst-vetting.md`.*

*Written for Emory with no prior context. Interrupted once by the chairman mid-drafting and resumed on his instruction; nothing below was restarted or re-measured after the interruption. Every file or occurrence count carries, inline, the command that produced it and a `working tree, HH:MMZ` stamp. **Searches: 5 of 7 spent, 2 handed back unspent.** Claims: `2026-12-03-analyst-claims.json`. Nothing was built; `src/`, `scripts/`, `prompts/`, `tests/`, `.github/`, `docs/`, `agents/` untouched; no `git` command except the read-only `git show` / `git log` the chairman expressly permitted mid-session.*

## 0. Procedural, and the screening predicate everything below is stated against

Instrument status is the chairman's, established on neutral controls at session open, and it is a fact about this container and never about any website: `curl` egress dead, the fetch service dead. **WebSearch I verified myself on my first query and it is live** (search 1 returned ten result blocks).

**The screening predicate, which changed mid-session and changes the value of every absence sentence in this memo.** The chairman briefed me that `main` carries no daily record for 2026-11-30, 2026-12-01 or 2026-12-02 and that the last sitting was 2026-11-29. The first half is true; the inference was not. **All three sittings ran and produced complete records, and all three are stranded on unmerged branches** (`origin/council/2026-11-30`, `.../2026-12-01`, `.../2026-12-02`; PRs #367, #368, #370). So this checkout's `STATE_OF_THE_ANSWER.md`, `analytics/insights.jsonl` and `analytics/daily-research/` are **four days stale and three sittings short**, and an absence screened only here is screened against a corpus missing three days.

Accordingly: **every absence and novelty claim below was screened on `main`'s working tree AND on the three stranded branches**, the latter read with `git show origin/council/<branch>:<path>` and exported for screening. Where I screened only one of the two, I say so in those words. Absence is reported as *not found in accessible sources*, never as *does not exist*.

**Figures are stamped to clock time, not to a commit.** `HEAD` moved from `69d4826` to `1ff404f` between my first and last measurement, because the chairman was committing while I read; the object I measured is a shared working tree both seats write into (`1129-C3`).

## 1. Priority (a) — the three rings and the null: **HANDED BACK. The 12-02 sitting did this, and did it better than I would have.**

I built a full ring census of the 21 candidates in the digest of record before I knew the stranded records existed. Then I screened them. **`analytics/daily-research/2026-12-02-analyst-memo.md` §1 on `origin/council/2026-12-02` had already run it, on the same artefact and the same predicate.** It measured Ring 1 `absent` on 21 of 21 rows on *both* ring layers, the run's entire lexical ring signal as two hits of one Ring-2 cue (`denial_of_justice`, both on `gmail_scholar` rows), `evidence_location` 9 `accessible_body` / 11 `title` / 1 `unavailable_body`, and `fetch_outcome` 16 `not_attempted` / 4 `ok` / 1 `refused`. It then declined to file an insight, correctly, naming `insights.jsonl:335` as the governing structure.

**I reproduced all four of those censuses independently and they agree to the row.** Predicate, run at `working tree, 11:28Z`:

```
python3 -I  over analytics/candidate_telemetry.jsonl, rows with run_date == "2026-12-01"  (21 rows)
  triage.strengths.ip_as_investment            -> 21 absent
  verdict_v2.rings.ip_as_investment.strength   -> 21 absent
  lexical.hits                                 -> 2 denial_of_justice (and nothing else, on any ring)
  verdict_v2.evidence_location                 -> 9 accessible_body / 11 title / 1 unavailable_body
  access.fetch_outcome                         -> 16 not_attempted / 4 ok / 1 refused
```

Two seats agreeing is not evidence they measured the same thing, so: the 12-02 seat's predicate was `grep '"run_date":"2026-12-01"' | jq -r '<path>' | sort | uniq -c`; mine was a `python3 -I` JSON pass keyed on `run_date == "2026-12-01"`. **Note the flag that matters: `grep '"run_date": "2026-12-01"'` — with a space after the colon — returns 0, and the unspaced form returns 21** (`working tree, 11:28Z`). The two predicates reach the same 21 rows for a reason, not by luck: the file is written without spaces after its colons.

**The 12-02 reading of the null is the one that should enter the record, and I adopt it rather than restate it:** eleven of 21 rows had nothing to read but a title, nine bodies were readable, five of those truncated at exactly 4,000 characters — so a Ring 1 zero measured on a truncated prefix of a case page **is not evidence that no IP asset was pleaded** (`G19`, `L335`). Its 15-run comparative is the part a reader needs: rows with Ring 1 non-absent *and* another ring non-absent number 5 on the triage layer and 1 on `verdict_v2` across all 610 corpus rows, three of the five falling in the 2026-11-24 run. **The theme's base rate is that low. The null is the expected product of the instrument, not a signal about the field.**

### 1.1 The one increment on (a) that is mine, and it is narrow

**In the 2026-12-01 run, exactly five rows carry `access.body_fetched` `true` together with `access.fetch_outcome` `not_attempted` — and all five are the same cluster.** Predicate and output, `working tree, 11:38Z`:

```
python3 -I  over analytics/candidate_telemetry.jsonl, rows with run_date == "2026-12-01"
  body_fetched True AND fetch_outcome != "ok"   -> 5
  their source values            -> ['italaw']
  their fetch_outcome values     -> ['not_attempted']
  their text_len_body values     -> [4000]
  their evidence_location values -> ['accessible_body']
  their nexus values             -> ['established']
  their ip_as_investment strength-> ['absent']
```

**The mechanism, read from the code rather than inferred.** `fetch_outcome` is the last entry of the polite fetcher's own log, or the literal `"not_attempted"` when that log is **empty**; `body_fetched` is set from `it.metadata["enriched"]` (`src/main.py:754-759`). So `body_fetched: true` with `fetch_outcome: "not_attempted"` is the telemetry signature of **text that entered without any origin request being made at all** — here, the Internet Archive recovery path. The distinction is deliberate, not a defect: the code comment at `src/main.py:748-751` says in terms that *"'no body' and 'refused' are different facts about a source and only one of them is about the source."*

**Why it is worth a reader's attention.** The 12-02 memo uses `fetch_outcome: not_attempted` as the marker of *"nothing to read but a title"* for eleven rows — which is right for those eleven — while five further rows carry the identical value and had 4,000 characters read and classified. A successor screening `fetch_outcome == "ok"` to count bodies read gets **4** and understates this run by **5**; `evidence_location == "accessible_body"` gets **9** and is the field that tracks what was actually scored. **Nothing in the 12-02 memo is wrong; the mis-read is latent, not realised, and I am naming it before the next seat inherits it.**

**Nearest prior art, named.** `analytics/insights.jsonl:291` (2026-10-20) already holds the archive-recovery pair — but in its instance `body_fetched` is **false** and `fetch_outcome` `not_attempted`, i.e. the two fields **agreed**. Today they disagree. `body_fetched` occurs in **no** branch memo or record (`grep -rniE 'body_fetched' over the nine exported branch files` → three hits, all the carried `insights.jsonl:291` line itself). If the ledger judges this an instance of `L291` rather than an increment on it, I will not argue.

### 1.2 The run's highest-scored candidate cannot be identified by any instrument this council has

The top `verdict_v2.model_score_advisory` in the run is **35**, on `https://brill.com/view/journals/jwit/27/5/article-p743_2.xml` — *Journal of World Investment & Trade* 27(5), p. 743. Its `fetch_outcome` is `refused`, `body_fetched` false, `evidence_location` `unavailable_body`: it was scored on a **320-character summary and a 104-character title**, with Ring 2 credited `present` and Ring 3 `weak` on verified semantic spans and Ring 1 `absent` on a lexical zero. It entered on the Google Scholar *"denial of justice"* alert, queued `2026-11-29T15:45:51Z` (`analytics/scholar-intake/2026-11-29.json`).

**I spent two searches trying to identify it and failed both times.** Neither a volume/issue/page designator query nor a journal-plus-doctrine query scoped to `brill.com` returned any JWIT volume 27 issue 5 item; the indexed volume-27 issues that surfaced were 1-2 and 3. **Not found in accessible sources — never that the article does not exist.** Two incidental products, both small and both honest:

- **A homonym hazard for anyone backsourcing from that URL:** `article-p743_2.xml` is *not* unique across the journal. The identical filename sits at volume **17** issue 5 (*"A Legal History of the EU's International Investment Policy"*, 2016). Only the `/27/5/` path segment distinguishes them.
- **The title still exists, and the pipeline keeps only its hash.** `access.text_len_title` is 104 and `access.title_sha256` is stored (`src/telemetry.py:346`), while `state/seen.json` stores **no** title at all — predicate `python3 -I` over `state/seen.json`, `working tree, 11:21Z`: **661 rows, 0 with a non-empty `title`**. The object my own contract requires me to backsource *from* is computed, hashed and discarded. Carriers of the designator anywhere in the corpus: `grep -rliF 'article-p743' --include=*.md --include=*.json --include=*.jsonl --exclude-dir=.git .` → **2 files**, both intake artefacts (`state/seen.json`, `analytics/scholar-intake/2026-11-29.json`), **0 council records**; and **0** across the nine exported stranded-branch files.

`GAP-UNRESOLVED: jwit-27-5-743-article-identity-and-body-unread`.

## 2. Priority (b) — `ARB/25/54`: **the contradiction query is HANDED BACK, because the contradiction is already on the record**

The chairman's rule 6 would have me spend one query designed to contradict the gloss that supplies the only material for this lead. **I screened before I searched, and that query has already been discharged.** The 12-02 memo §2 establishes it and `STATE_OF_THE_ANSWER.md:590` records the adopted contradiction in terms: the same reporting that frames the matter as intellectual-property replication describes *"a procurement replacement, a contract termination and copying by a replacement vendor — commercial acts, not state measures"*, leaving **Ring 2 unsupplied**. The 12-02 seat's conclusion, which I adopt: *"Both Kenya glosses are already killed on the record. There is nothing left for a contradiction query to do, and firing one would only re-open refused material."* **Zero spent. I reproduce no part of the quarantined `ARB/24/16` composition gloss and no part of the `ARB/25/54` press gloss.**

**One primary-source increment, at zero search cost, and it is only available because of the chairman's correction.** The docket is not merely at rest at the two endpoints of the four-day gap — **the field was observed on each of the three intervening days and did not move.** On `origin/council/2026-11-30`, `.../2026-12-01` and `.../2026-12-02`, each branch's own relay result carries an `ARB/25/54` record reading `Latest Development: November 13, 2026 - The Claimant files a memorial on the merits.` with `No References Available` (predicate: `python3 -I` over each branch's `analytics/fetch-results/<date>-daily.json`, records with `CaseNo=ARB/25/54`, read `11:33Z`). **The interval is covered, not bridged.**

And the reason the pleaded-asset gap cannot close is itself now measured. Predicate: working-tree result files carrying `No References Available` on an `ARB/25/54` record → **35**, earliest `2026-10-24-daily.json`, latest `2026-12-03-daily.json` (`working tree, 11:33Z`), **plus one each on the three stranded branches**, which the working tree does not hold — **38 dated observations in the reachable corpus, none of them finding a published document on this docket**. The memorial on the merits was filed 20 days ago and ICSID has published nothing from it. **[AM — `1203-C1`]** Stated at the ceiling the evidence reaches: **across 35 dated observations ICSID's register renders no document-list label on this docket, where 16 other dockets render `Published Decisions` on the same find literal and the same window geometry — so no document has been observed published on `ARB/25/54`, and whether one exists unpublished is beyond every instrument here.** My filed phrase *"no body exists for any seat to read"* was an existence claim about the world and is **WITHDRAWN**. That is why `icsid-arb-25-54-pleaded-asset-unestablished` is an operator item and not a search problem. Figures are working-tree-plus-branches, and the relay's result-path overwrite means they are a **lower bound** (`insights.jsonl:112`, the 2026-11-26 overwrite entry).

## 3. Priority (c) — `UNCT/20/6`: the day's real yield, and the discipline is most of the work

*Einarsson v. Canada* (ICSID **UNCT/20/6**) is the project's closest pending matter: a NAFTA Chapter 11 claim asserting copyright and trade-secret protection over marine seismic survey data as the covered investment, post-merits-hearing (March 2025, Calgary), `Status of Proceeding: Pending`, `Latest Development: December 16, 2025 - Each party files a reply statement of costs.` — character-identical in today's landed relay (which I read; I neither fired nor requested it) and on all three stranded days.

**The formulation.** The 11-30 seat fired the quoted case-number designator `"UNCT/20/6"` and recorded in its method note that it *"returned taxonomy and counsel pages and no decision"*. **The phrase `"Rebuttal Memorial on Jurisdiction, Merits and Damages"` — the document title recovered on 2026-11-29 as a bare filename — had never been fired as a query on `main` or on any of the three branches** (`grep -ricF` for that phrase, `Jurisdiction-Merits-and-Damages`, `182556` and `Rebuttal Memorial` across the six exported branch records and memos → **zero in all four, in all six files**). I fired it. **A document-title designator returned document-level locators where the case-number designator returned an index.**

**What I take, at title and URL level only.** Carrier counts by `grep -rliF <s> --include=*.md --include=*.json --include=*.jsonl --exclude-dir=.git .` on `main` and `grep -rlicF` over the nine exported branch files, both `working tree, 11:38Z`:

| locator / title | main | branches |
|---|---|---|
| `italaw170838_Government-of-Canada-Statement-of-Defence_2022-06-09.html` | **0** | **0** |
| `https://www.mealeys.com/mealeys/articles/1676653` (`1676653`) | **0** | **0** |
| title *"Seismic Surveyors Urge Tribunal To Find Jurisdiction In NAFTA Claim Against Canada"* | **0** | **0** |
| `https://law360.com/amp/articles/1599809` (`1599809`) | **0** | **0** |
| `italaw182556` (the 2026-11-29 locator, now at a full URL) | 3 | 0 |

**The one that bears on the research question.** The result title *"Seismic Surveyors Urge Tribunal To Find Jurisdiction In NAFTA Claim Against Canada"*, returned by **two differently-shaped queries** at `https://www.mealeys.com/mealeys/articles/1676653`, asserts at title level that the claimants **urged a tribunal to find jurisdiction** in a NAFTA claim against Canada. Ring 3 of this project's structure requires a jurisdictional doctrine that is *live and litigated, whether or not it disposes of the case*. The record previously held ring 3 in this matter on two carriers: Canada's Art. 1121 waiver objection, maintained "throughout" (`2026-06-23.md:47`), and a filename naming jurisdiction, merits and damages together. **[AM — `1203-C2`, SUSTAINED AND CONCEDED IN FULL]** My filed sentence — *"This is a third, independent carrier that jurisdiction was contested and argued"* — is **WITHDRAWN**. It counted an entry into *this* matter's ring-3 inventory on an identification I had already disclaimed in the same paragraph. **What the carrier actually is:** a title-level carrier, in a NAFTA-against-Canada seismic claim that is INDICATED, NOT IDENTIFIED, that the claimants urged a tribunal to find jurisdiction. **I infer that matter is `UNCT/20/6` and I cannot attest it.** It enters this matter's ring-3 inventory only when the identification is attested; until then the inventory stands at two carriers, not three. **The matter is INDICATED, NOT IDENTIFIED** (the register at `STATE_OF_THE_ANSWER.md:159`): the headline carries **no case number and no party name**, so tying it to `UNCT/20/6` is my inference from the respondent and from ICSID's `Subject of Dispute: Seismic data enterprise`, not an attestation. **No body was opened. The article is undated in the return, so it is not presented as a recent development** — on this matter's chronology it most likely belongs to the 2022–2024 pleading phase, and I assert no date.

**What I refuse, and I am listing it because every item is exactly what this project is built to want.** The search returns carried engine-synthesis prose asserting: a Notice of Arbitration dated 18 April 2019; a Claimant's Memorial of 27 September 2022, a Counter-Memorial of 17 January 2023 and a Rejoinder of 1 November 2024; section headings *"Whether Copyright Subsists in the Seismic Works"* and a NAFTA **Article 1110** expropriation limb; a Brattle Group valuation opinion; a quantum figure of at least US$370 million in a Law360 headline; and **a Canadian objection that NAFTA does not apply retroactively to seismic materials made public before its entry into force.** **I bank none of it and I quote none of it as a source quote, because I opened no body.** Three further grounds for refusing rather than hedging:

1. **The synthesis is internally inconsistent.** It reports the Mealey's teaser as ICSID publishing *a memorial on the merits* on 18 April and separately dates 18 April **2019** to a Notice of Arbitration. Both cannot describe one event, and neither matches this docket's chronology. **The article's subject matter is therefore not established, which is a second reason the headline stays a lead.**
2. **The quantum figure is unadopted on the chairman's rule 3 and on this record's own standing refusal** (2026-10-19: *"The result block's own synthesis prose named a tribunal composition and a damages figure. I bank none of it."*).
3. **The record already holds the better carrier for one of the refused items.** `analytics/daily-research/2026-08-20.md:412` carries, from **ICSID's own page**, a window reading *"Canada's Rejoinder on the Merits Expert Report of Mr. Doug Uffen Expert Report of The Brattle Group Expert Report of Mr. Robert Hobbes"*. The designations are primary-sourced prior art; the synthesis adds only dates I cannot verify.

**The temporal-scope lead is the one worth escalating, and its status must be exact.** If Canada has pleaded that NAFTA does not reach seismic data made public before the treaty's entry into force, that is a **ring-3 mechanism doctrinally distinct from the Art. 1121 waiver** — a temporal-scope objection in the project's closest pending data-as-investment matter, which would make it the **third** such mechanism this record names. **It has zero title-level carriers and exists only in engine synthesis.** Screened on `main`: `grep -rniE 'einarsson|UNCT/20/6' --include=*.md . | grep -icE 'retroactiv|ratione temporis|temporal'` → **7 lines, all inspected, none attaching a temporal ground to this matter** (`working tree, 11:36Z`); `ratione temporis` 30 files and `retroactiv` 34 files corpus-wide, none of them this matter's ring-3 inventory. **Screened on `main` only — I did not re-run this one against the three branches, and I say so rather than write an unqualified absence.** Gap opened; nothing asserted.

## 4. Priority (d) — my strongest assertion, and the single cheapest thing that kills it

**Strongest assertion:** *on this matter, a quoted DOCUMENT-TITLE designator outperforms a quoted CASE-NUMBER designator, because the only indexer of `UNCT/20/6` is a document repository, which names documents and not cases.* The comparison is controlled as well as this council can control one: same matter, same instrument, three days apart, two shapes — `"UNCT/20/6"` returned taxonomy and counsel index pages and no document (11-30 branch); `"Rebuttal Memorial on Jurisdiction, Merits and Damages"` returned four document-level locators and two practitioner-press headlines, four of them with zero carriers on `main` and zero on all three branches.

**What kills it most cheaply, named as one query:** fire `"Claimant's Memorial"` or `"Statement of Defence"` **unquoted-matter**, i.e. a second document-title designator on a *different* matter whose indexer is also a document repository. If the shape fails there, my assertion collapses from a property of the shape to a property of this one document title. **I did not fire it; it is one of my two handed-back slots and I would rather return it than half-test my own claim.** The weaker falsifier, which I did fire and which passed, is search 4: the headline reproduced under a second, differently-shaped query rather than appearing once.

**And the honest limit: n = 1 against n = 1.** Two firings of two shapes license an **observation, never a characterisation of the instrument** (`L235`). I state it as an observation.

## 5. Insights proposed (two; the ledger decides, and I do not assign status)

1. `INSTRUMENT-body-fetched-true-with-fetch-outcome-not-attempted-is-the-archive-recovery-signature-and-a-fetch-outcome-screen-undercounts-bodies-read` — §1.1. **Narrow, and I flag it:** if the ledger reads it as an instance of `insights.jsonl:291` rather than an increment on it, reject it. The increment is that `L291`'s instance has the two fields **agreeing** and today's five have them **disagreeing**, with the mechanism read off `src/main.py:748-759`.
2. `METHOD-on-a-matter-indexed-only-by-a-document-repository-a-quoted-DOCUMENT-TITLE-designator-reaches-document-level-locators-where-the-quoted-CASE-NUMBER-designator-returns-an-index` — §3, §4. Refines the standing rule of 2026-09-09 (*"the productive queries name a rigid designator — a case number, a document symbol, a party, an author"*) and the 11-30 branch's method note, which recorded the case-number failure on this exact matter three days ago. **n = 1 against n = 1; an observation, not a characterisation.**

**Screened out as recorded, with their prior art named:** the 21-row ring census (12-02 memo §1, which declined an insight on `L335` grounds — handed back, not re-filed); the triage-vs-`verdict_v2` layer divergence I measured at **24 of 63 ring-judgement cells** before screening, which is `insights.jsonl:287` and was adjudicated on 2026-10-17 and ruled on 2026-10-20 (**replication, not news; I publish the figure and claim nothing by it**); the byte-delta material (12-01 falsified it, 12-02 **retired** it, the chairman withdrew his own); the `ARB/20/21` inventory (**closed** on the 12-01 branch); the `published`-field defect on the brill row, whose value `2026-11-28T20:50:26+00:00` is **string-identical to `mailbox.newest_alert_date`** in `analytics/scholar-intake/2026-12-03.json` — a corroboration of the 12-02 branch's `_find_nearby_date` entry from a different artefact, **credited to it and not re-filed**.

## 6. Gap markers

```
GAP-UNRESOLVED: jwit-27-5-743-article-identity-and-body-unread — OPENED today; the run's highest-scored candidate; two searches spent, both null; body refused at origin.
GAP-UNRESOLVED: einarsson-unct-20-6-temporal-scope-objection-unverified-engine-synthesis-only — OPENED today; zero title-level carriers; nothing asserted about Canada's position.
GAP-UNRESOLVED: mealeys-1676653-seismic-surveyors-jurisdiction-article-matter-and-date-unidentified — OPENED today; title-level only, matter INDICATED NOT IDENTIFIED, undated.
GAP-UNRESOLVED: einarsson-unct-20-6-rebuttal-memorial-on-jurisdiction-body-unread — CARRIED, WORKED, NOT CLOSED; full URL now in hand, host relay-prohibited, body still unread.
GAP-UNRESOLVED: icsid-arb-25-54-pleaded-asset-unestablished — CARRIED; 38 dated observations find no published document on the docket.
GAP-UNRESOLVED: icsid-arb-25-54-ring-2-measure-unidentified — CARRIED, NOT WORKED; Ring 2 unsupplied on the adopted contradiction.
GAP-UNRESOLVED: icsid-unct-20-6-field-vs-chronology-correspondence-unobserved — CARRIED; 36 working-tree pairs plus 3 on the stranded branches, every one at a single sha256; does not close on an at-rest pair (L295).
GAP-UNRESOLVED: kenya-switzerland-bit-2006-investment-definition-unread — CARRIED; ESCALATED, zero budget; I hypothesise nothing about Article 1 or SR 0.975.247.2.
GAP-UNRESOLVED: spentech-arb-24-16-rule-41-award-body-unread — ESCALATED; CARRIED, NOT WORKED.
GAP-UNRESOLVED: iareporter-iraq-pharmaceutical-companies-matter-identity-and-pleaded-asset-unestablished — ESCALATED; CARRIED, NOT WORKED.
GAP-UNRESOLVED: biicl-technology-based-disputes-2026-document-identity-and-body-unread — CARRIED, NOT WORKED; host not allowlisted, zero budget.
GAP-UNRESOLVED: eu-clinical-trials-regulation-data-disclosure-provisions-absent-from-this-tree — CARRIED, NOT WORKED.
GAP-UNRESOLVED: icsid-cases-recent-served-view-ordering-and-section-structure-unestablished — CARRIED, NOT WORKED.
GAP-UNRESOLVED: relay-result-path-overwrite-uncured — CARRIED, NOT WORKED; it is why §2's 38 is a lower bound.
GAP-UNRESOLVED: g21-limb-d-chrome-coverage-undischarged-for-every-host-but-icsid — CARRIED, NOT WORKED.
GAP-UNRESOLVED: icsid-arb-20-21-annulment-outcome-instrument-truncated — CARRIED; the 12-01 branch's inventory closure may bear on this slug and the ruling is the chairman's, not mine.
```

## 7. Carrying-span entries

### Entry 1

P — The 2026-12-02 sitting already measured the 2026-12-01 run's ring census and declined to file an insight on it.

Q — *"**No insight is proposed on (a).** The structure is `L335`'s"* [`analytics/daily-research/2026-12-02-analyst-memo.md` §1, read via `git show origin/council/2026-12-02:`].

D — that memo, dated 2026-12-02, on an unmerged branch (PR #370); the question was whether the digest of record's null reaches the theme; stage: analyst memo, filed, unmerged; **outcome on the point cited: null recorded, no insight filed.** Finality is not in issue — my proposition does not depend on the PR merging.

V — checked 2026-12-03 at `origin/council/2026-12-02`; screened `ip_as_investment` 8 — the census and the source of Q's context; `L335` nonzero — the prior-art attribution, not the census; `candidate_telemetry` 16 — the same section's artefact citations; **`body_fetched` 0, which is the gap §1.1 occupies.** No exit.

### Entry 2

P — In the 2026-12-01 run, exactly five rows carry `access.body_fetched` true with `access.fetch_outcome` `not_attempted`, all five `italaw` at `text_len_body` 4000.

Q — the artefact's own field values on those five rows: `"body_fetched": true`, `"fetch_outcome": "not_attempted"`, `"text_len_body": 4000`, `"evidence_location": "accessible_body"` [`analytics/candidate_telemetry.jsonl`, the five rows matching `"run_date":"2026-12-01"` with `url_host` `www.italaw.com`].

D — `analytics/candidate_telemetry.jsonl`, read at `working tree, 11:38Z` — **clock time, not a commit** (`1129-C3`); mechanism document `src/main.py:748-759`, read in session. Not a case; no disposition.

V — rigid designators `body_fetched` and `fetch_outcome`, both schema keys the field cannot paraphrase, both nonzero and both the source of Q; `not_attempted` nonzero at 16 rows in this run, of which 11 are the title-only rows where the 12-02 memo's reading of it is correct. No exit.

### Entry 3

P — An accessible result title from a named practitioner-press host asserts that seismic surveyors urged a tribunal to find jurisdiction in a NAFTA claim against Canada.

Q — *"Seismic Surveyors Urge Tribunal To Find Jurisdiction In NAFTA Claim Against Canada"* — the result title at `https://www.mealeys.com/mealeys/articles/1676653`, returned by two differently-shaped WebSearch queries, 2026-12-03.

D — **NOT RETRIEVED; body UNREAD** — paywalled, teaser only, no body opened, **undated in the return**. Outcome on the point cited: **none** — the title states a party's submission, never a disposition.

V — rigid designator: the exact headline string; in-tree `Seismic Surveyors` **0** and `1676653` **0**, on `main` and on all three stranded branches; `mealeys` 4 files on `main` and 1 on the 12-01 branch, **all of them other articles** — the `main` hits are a Peru ICSID committee piece (`2026-07-26.md:38`) and a Portuguese-jurisdiction piece (`2026-11-20.md:744`), the branch hit a host-allowlist enumeration. **No rigid designator ties the headline to `UNCT/20/6` — written down, and the verdict is weaker for it:** the title carries no case number and no party name. **Exit (ii) taken:** narrowed to the headline and its host; the matter is INDICATED, NOT IDENTIFIED.

### Entry 4

P — The only ring-3 ground this project's record attaches to `UNCT/20/6` is the NAFTA Article 1121 waiver objection, and it is undecided.

Q — *"the claimants continued to pursue damages claims elsewhere after submitting the waiver. If sustained, the tribunal would be dismissed without ever reaching the data-as-investment question"* [`STATE_OF_THE_ANSWER.md:1974`]; and *"No seat may read the chronology as the NAFTA Article 1121 waiver objection having been decided"* [`:723`].

D — `STATE_OF_THE_ANSWER.md`, read in session `11:30Z`; the dispute is whether a tribunal has jurisdiction over a data-as-investment claim; **stage cited: objection pending; outcome on the point cited: UNDECIDED.** Finality is not in issue.

V — `1121` nonzero — occurrences at `:723`, `:994`, `:1928`, `:1953`, `:1974`; of these `:994` concerns where Art. 1121's **text** is served and `:1928` compares the mechanism to a China–Germany BIT ground, neither being this matter's ring-3 inventory. `retroactiv` 34 files and `ratione temporis` 30 files corpus-wide; their intersection with `Einarsson`/`UNCT/20/6` is 7 lines, all inspected, **none attaching a temporal ground to this matter.** Screened on `main` only — stated, not hidden. No exit.

**Rejects (screened, not used).** The engine-synthesis dates, section headings, Brattle opinion, Art. 1110 limb and the US$370M headline figure (§3 — no body opened; one better primary carrier already in the record); the `italaw170838` and `ogel.org` locators, which are **new addresses for documents whose designations and dates the record already holds** and so change no proposition; the Kluwer *"Einarsson v Canada and data as asset"* blog post and the Global Affairs Canada `geophysical-service.aspx` case page, both already carried on `main` (2 and 3 files) and neither opened.

**Monitored author.** Anthea Roberts: one site-scoped query on `ejiltalk.org`, fired **before** any topical search as the contract requires. **No new post surfaced**; the Roberts-attributed items returned are the carried UNCITRAL ISDS-reform series. Two December 2026 EJIL:Talk posts appeared in the result set (Rohingya reparation; children and armed conflict) and **neither is attributable to Roberts from the return and neither reaches this theme.** The engine's age stamp on her newest item is **not adopted as a figure** (rule 3). The page was not opened: this is a search-level negative and says nothing about the site.

## 8. Method note (self-training)

**What produced findings, ranked.** (1) **Screening the stranded branches before writing a sentence.** It handed back a whole priority, demoted my layer-divergence measurement to replication, and killed two novelty claims of mine before they were written. The chairman lost two findings to the same gap; the cost of the screen was four `git show` commands. **Generalise it: the corpus is not the checkout, and a seat that screens only the checkout is screening a corpus of unknown completeness.** (2) **The document-title designator** (§3, §4) — the only new substance of the day came from it, and it is a *refinement* of a rule this project already had rather than a new rule. (3) **Reading the source module before interpreting its output** — `src/main.py:748-759` is the difference between "five rows disagree" and the mechanism that makes them disagree, and it cost one `sed`.

**What produced nothing, and why.** Two searches on the JWIT designator (§1.2) returned adjacent volumes and no identification; the volume/issue/page form has no behavioural advantage over the journal-plus-doctrine form when the index does not carry the issue. **And a doctrine-term designator is a weak designator** — the 2026-09-09 lesson holds and today adds nothing to it.

**Two slots handed back, with the reason rather than a number.** One was the (b) contradiction query, already discharged on the record (§2). One was the falsifier of my own strongest assertion (§4), which needs a *different matter* to be worth firing and which I would rather leave undone and visible than fire half-aimed. **A fifth-and-sixth search spent to show I had spent them is the failure mode this seat was warned about.**

**Where the research question actually stands, once the three stranded records are counted.** No new matter reached the three-ring intersection. Ring 1 is the binding leg and it is **invariant across every row this instrument has screened [AM — `1203-C3`; the word "field-invariant" is WITHDRAWN as a claim about the world that §1 of this memo forbids]**: `absent` on 21 of 21 candidates on both ring layers, and across all 610 corpus rows only 1 row on `verdict_v2` has ever carried Ring 1 non-absent together with another ring. **That is a property of this instrument's output on what it collected, not of ISDS activity** — eleven of 21 rows carried nothing but a title and five readable bodies were truncated at 4,000 characters. The movement this cycle is **two leads on ring 3, and no addition to any matter's inventory [AM — `1203-C2`]**: a title-level carrier that claimants urged a tribunal to find jurisdiction in a NAFTA-against-Canada seismic claim I infer but cannot attest to be `UNCT/20/6`, and a possible further ring-3 ground — temporal scope — that is **a lead and nothing more**. `UNCT/20/6`'s attested ring-3 inventory is **unchanged at two carriers**. `ARB/25/54` is at rest on the authority field across every one of the four days, with no published document in 38 dated observations. **The theme was quiet; I have not manufactured a nexus, and the one thing I would ask the operator for is the JWIT identification and one authenticated read of the Einarsson rebuttal memorial.**

## 9. Candidate claims (contract block; identical to `2026-12-03-analyst-claims.json`)

**I propose; the operator's verification ledger decides. I assign no verification status to anything below.**

```json
{"candidate_claims": [
  {"claim_text": "Across the 21 rows of analytics/candidate_telemetry.jsonl whose run_date is \"2026-12-01\" (run id 2026-12-01-2a449579bd12), exactly 5 rows carry access.body_fetched true together with access.fetch_outcome \"not_attempted\"; all 5 have source \"italaw\", text_len_body exactly 4000, verdict_v2.evidence_location \"accessible_body\", verdict_v2.nexus \"established\" and verdict_v2.rings.ip_as_investment.strength \"absent\".",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/analytics/candidate_telemetry.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "\"body_fetched\": true, \"fetch_outcome\": \"not_attempted\"",
   "supporting_locator": "analytics/candidate_telemetry.jsonl, the 21 rows matching the literal \"run_date\":\"2026-12-01\" (unspaced; the spaced form matches 0); python3 -I JSON pass, working tree /home/user/isds-watcher at 11:38Z 2026-12-03, clock time and not a commit"},

  {"claim_text": "In src/main.py, access.fetch_outcome is taken from the last entry of the polite fetcher's own log and defaults to the literal \"not_attempted\" when that log is empty, while access.body_fetched is taken from the item's metadata key \"enriched\" - so body_fetched true with fetch_outcome \"not_attempted\" is the signature of body text that entered without any origin request being made.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/src/main.py",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "fetch_outcome = outcomes[-1][\"outcome\"] if outcomes else \"not_attempted\"",
   "supporting_locator": "src/main.py:754 for fetch_outcome, :759 for body_fetched=bool((it.metadata or {}).get(\"enriched\")), and the design comment at :748-751"},

  {"claim_text": "In the 2026-12-01 run the highest verdict_v2.model_score_advisory is 35, on https://brill.com/view/journals/jwit/27/5/article-p743_2.xml, whose access.fetch_outcome is \"refused\", access.body_fetched false, verdict_v2.evidence_location \"unavailable_body\", access.text_len_summary 320 and access.text_len_title 104.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/analytics/candidate_telemetry.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "\"fetch_outcome\": \"refused\"",
   "supporting_locator": "the row with url_hash 346d51badd4a063bebfee9ae1f367e1ed5c41459feb40d53c77602480e64bd16 = sha256 of that URL, run_date 2026-12-01; url_hash is sha256(url) per src/telemetry.py:183 and insights.jsonl:271"},

  {"claim_text": "state/seen.json carries 661 candidate rows of which 0 have a non-empty \"title\" field, while analytics/candidate_telemetry.jsonl stores access.title_sha256 and access.text_len_title - so a candidate's title is computed, hashed and discarded, and is not recoverable from either artefact.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/state/seen.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "python3 -I over state/seen.json $.sources, all 10 source buckets, working tree at 11:21Z 2026-12-03; hash write at src/telemetry.py:346"},

  {"claim_text": "The string \"article-p743\" occurs in exactly 2 files of the isds-watcher working tree under the predicate grep -rliF --include=*.md --include=*.json --include=*.jsonl --exclude-dir=.git - state/seen.json and analytics/scholar-intake/2026-11-29.json, both intake artefacts and neither a council record - and in 0 of the nine files exported from the three unmerged council branches origin/council/2026-11-30, 2026-12-01 and 2026-12-02.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/analytics/scholar-intake/2026-11-29.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "https://brill.com/view/journals/jwit/27/5/article-p743_2.xml",
   "supporting_locator": "analytics/scholar-intake/2026-11-29.json $.queued_urls[0], queued_new 1, at 2026-11-29T15:45:51.819699+00:00; carrier counts at working tree 11:38Z 2026-12-03"},

  {"claim_text": "Two differently-shaped WebSearch queries fired on 2026-12-03 both returned, under the title \"Seismic Surveyors Urge Tribunal To Find Jurisdiction In NAFTA Claim Against Canada\", the URL https://www.mealeys.com/mealeys/articles/1676653; the title carries no case number and no party name, no body on that host was opened, and the return showed no date.",
   "source_url": "https://www.mealeys.com/mealeys/articles/1676653",
   "access_status": "paywalled",
   "source_authority": "media",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": "Seismic Surveyors Urge Tribunal To Find Jurisdiction In NAFTA Claim Against Canada",
   "supporting_locator": "WebSearch result titles, 2026-12-03, queries \"Rebuttal Memorial on Jurisdiction, Merits and Damages\" Canada seismic and \"Seismic Surveyors Urge Tribunal To Find Jurisdiction In NAFTA Claim Against Canada\"; title level only, body unread"},

  {"claim_text": "A WebSearch result on 2026-12-03 returned the URL https://www.italaw.com/sites/default/files/case-html-files/italaw170838_Government-of-Canada-Statement-of-Defence_2022-06-09.html, whose path names a Government of Canada Statement of Defence dated 2022-06-09; the string italaw170838 occurs in 0 files of this working tree and 0 files of the three unmerged council branches, and no body on that host was opened.",
   "source_url": "https://www.italaw.com/sites/default/files/case-html-files/italaw170838_Government-of-Canada-Statement-of-Defence_2022-06-09.html",
   "access_status": "unavailable",
   "source_authority": "official_secondary",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": "italaw170838_Government-of-Canada-Statement-of-Defence_2022-06-09.html",
   "supporting_locator": "the URL's own path segment at URL level, WebSearch 2026-12-03; carrier counts by grep -rliF at working tree 11:38Z"},

  {"claim_text": "A WebSearch result on 2026-12-03 returned https://www.ogel.org/legal-and-regulatory-detail.asp?key=33133 under the title \"Theodore D. Einarsson and others v Canada ICSID Case No. UNCT/20/6 - NAFTA - Claimant's Memorial - 27 September 2022\", a title-level carrier of the case caption, the docket number, a document designation and its date on a host other than italaw; no body was opened.",
   "source_url": "https://www.ogel.org/legal-and-regulatory-detail.asp?key=33133",
   "access_status": "paywalled",
   "source_authority": "official_secondary",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": "Theodore D. Einarsson and others v Canada ICSID Case No. UNCT/20/6 - NAFTA - Claimant's Memorial - 27 September 2022",
   "supporting_locator": "WebSearch result title, 2026-12-03; title level only"},

  {"claim_text": "The only Ring-3 ground this project's record attaches to ICSID Case No. UNCT/20/6 is the NAFTA Article 1121 waiver objection, and the record expressly holds that objection to be undecided; a temporal-scope or non-retroactivity objection in that matter is not found in accessible sources in this record, screened on main's working tree only and not against the three unmerged council branches.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/STATE_OF_THE_ANSWER.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "No seat may read the chronology as the NAFTA Article 1121 waiver objection having been decided",
   "supporting_locator": "STATE_OF_THE_ANSWER.md:723, with :1953 and :1974; absence screened by grep -rniE 'einarsson|UNCT/20/6' --include=*.md . | grep -icE 'retroactiv|ratione temporis|temporal' -> 7 lines, all inspected, at working tree 11:36Z"},

  {"claim_text": "ICSID's case-detail page for ARB/25/54 read \"Status of Proceeding: Pending\" and \"Latest Development: November 13, 2026 - The Claimant files a memorial on the merits.\" together with \"No References Available.\" on each of 2026-11-30, 2026-12-01, 2026-12-02 and 2026-12-03, the three middle readings held only on unmerged council branches and not in the main working tree.",
   "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/25/54",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "Status of Proceeding: Pending Latest Development: November 13, 2026 - The Claimant files a memorial on the merits. No References Available.",
   "supporting_locator": "analytics/fetch-results/2026-12-03-daily.json records[1] (fetched_at 2026-12-03T11:20:40.676200+00:00, status 200, find \"Status of Proceeding\" matched true, control_ok, neutral control sha256 25ddf2c8...); and the same record in each of origin/council/2026-11-30:analytics/fetch-results/2026-11-30-daily.json, origin/council/2026-12-01:.../2026-12-01-daily.json and origin/council/2026-12-02:.../2026-12-02-daily.json"},

  {"claim_text": "Across the reachable corpus, 35 result files in the main working tree and 1 further result file on each of the three unmerged council branches - 38 dated observations in all, earliest 2026-10-24 and latest 2026-12-03 - carry the literal \"No References Available\" on an ARB/25/54 record, so no document has been observed published on that docket at any observation; the relay's uncured result-path overwrite makes 38 a lower bound.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/tree/main/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "No References Available.",
   "supporting_locator": "python3 -I over analytics/fetch-results/*.json, records whose url contains CaseNo=ARB/25/54 and whose excerpt contains the literal, working tree 11:33Z 2026-12-03; plus one per branch result file read by git show; lower-bound limit per analytics/insights.jsonl 2026-11-26 overwrite entry"},

  {"claim_text": "For UNCT/20/6, 36 result files in the main working tree and 1 further result file on each of the three unmerged council branches carry both a record with find \"Status of Proceeding\" whose excerpt contains \"Latest Development: December 16, 2025 - Each party files a reply statement of costs.\" and a record with find \"December 16, 2025 Each party\" whose excerpt contains \"December 16, 2025 Each party files a reply statement of costs.\", every such pair at a single sha256; per the one-sidedness recorded at analytics/insights.jsonl:295 a pair at rest does not close the field-versus-chronology gap.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/tree/main/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "December 16, 2025 Each party files a reply statement of costs.",
   "supporting_locator": "python3 -I over analytics/fetch-results/*.json (135 files scanned) at working tree 11:26Z 2026-12-03, plus the three branch result files read by git show at 11:33Z"},

  {"claim_text": "A quoted document-title designator outperformed a quoted case-number designator on ICSID Case No. UNCT/20/6: the query \"UNCT/20/6\" fired on 2026-11-30 returned taxonomy and counsel index pages and no document, while the query \"Rebuttal Memorial on Jurisdiction, Merits and Damages\" fired on 2026-12-03 returned four document-level locators and two practitioner-press headlines, four of which have zero carriers in the main working tree and zero on all three unmerged branches; n is 1 against 1 and this is an observation, not a characterisation of the instrument.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/analytics/daily-research/2026-11-30-analyst-memo.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "What did not work is the same shape on a matter whose only indexer is a document repository: \"UNCT/20/6\" returned taxonomy and counsel pages and no decision.",
   "supporting_locator": "origin/council/2026-11-30:analytics/daily-research/2026-11-30-analyst-memo.md, Method note; the 2026-12-03 return is this session's own WebSearch result set"},

  {"claim_text": "The 2026-12-02 analyst memo, filed on the unmerged branch origin/council/2026-12-02, had already measured the 2026-12-01 run's ring census - ip_as_investment absent on 21 of 21 rows on both the triage.strengths and verdict_v2.rings layers, two denial_of_justice lexical hits both on gmail_scholar rows, evidence_location 9 accessible_body / 11 title / 1 unavailable_body, fetch_outcome 16 not_attempted / 4 ok / 1 refused - and declined to propose an insight on it, naming analytics/insights.jsonl:335 as the governing structure.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/analytics/daily-research/2026-12-02-analyst-memo.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "No insight is proposed on (a). The structure is `L335`'s",
   "supporting_locator": "origin/council/2026-12-02:analytics/daily-research/2026-12-02-analyst-memo.md section 1, lines 15-29; read by git show 2026-12-03, and every census independently reproduced in session at working tree 11:28Z"},

  {"claim_text": "The value of access.published on the 2026-12-01 brill.com telemetry row, 2026-11-28T20:50:26+00:00, is string-identical to mailbox.newest_alert_date in analytics/scholar-intake/2026-12-03.json, so that row's published field carries the Google Scholar alert's timestamp and not the article's publication date.",
   "source_url": "https://github.com/jackemorywilliams/isds-watcher/blob/main/analytics/scholar-intake/2026-12-03.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "\"newest_alert_date\": \"2026-11-28T20:50:26+00:00\"",
   "supporting_locator": "analytics/scholar-intake/2026-12-03.json $.mailbox.newest_alert_date against analytics/candidate_telemetry.jsonl $.published on the row url_hash 346d51badd4a063b..., read at working tree 11:24Z 2026-12-03; corroborates the _find_nearby_date entry filed on origin/council/2026-12-02 and is credited to it"},

  {"claim_text": "One site-scoped WebSearch query on ejiltalk.org fired on 2026-12-03 surfaced no EJIL:Talk post authored by Anthea Roberts later than her carried UNCITRAL ISDS reform series; two December 2026 posts appeared in the result set and neither was attributable to her from the return; no page was opened, so this is a search-level negative and not a statement about the site.",
   "source_url": "https://www.ejiltalk.org/uncitral-and-isds-reform-not-business-as-usual/",
   "access_status": "unavailable",
   "source_authority": "academic_secondary",
   "claim_type": "factual",
   "assertion_status": "lead",
   "supporting_quote": null,
   "supporting_locator": "WebSearch, 2026-12-03, query 'Anthea Roberts EJIL:Talk author post December 2026' with allowed_domains ejiltalk.org; result titles and URLs only, no body read"},

  {"claim_text": "Two WebSearch queries fired on 2026-12-03 failed to identify any article at Journal of World Investment and Trade volume 27 issue 5 page 743; the indexed volume 27 issues that surfaced were 1-2 and 3, and the filename article-p743_2.xml is not unique across the journal, the identical filename sitting at volume 17 issue 5. The article is not found in accessible sources; nothing is asserted about whether it exists.",
   "source_url": "https://brill.com/view/journals/jwit/17/5/article-p743_2.xml",
   "access_status": "unavailable",
   "source_authority": "academic_secondary",
   "claim_type": "factual",
   "assertion_status": "lead",
   "supporting_quote": "A Legal History of the EU’s International Investment Policy in: The Journal of World Investment & Trade Volume 17 Issue 5 (2016)",
   "supporting_locator": "WebSearch result titles, 2026-12-03, queries 'Journal of World Investment and Trade volume 27 issue 5 article page 743' and 'Journal of World Investment Trade 2026 denial of justice investment arbitration article', both with allowed_domains brill.com; no body read"}
]}
```

---

*(End of the research analyst's memo, filed verbatim.)*
