# RESEARCH ANALYST — MEMO, 2026-12-07

## 0. Procedural, with four things against myself first

**One search of two fired, one handed back.** Zero relay rows requested, zero fetches, builds or `git` writes; nothing outside my two files written. Training read at `afa80da`; every figure run at `d2c4479` with its minute; batch 1 landed mid-sitting at `8cda8dc`.

1. **I cannot reproduce the 12-06 vetting file's italaw tier census and I am NOT calling it a decay.** `2026-12-06-analyst-vetting.md:57` reports `PDF 46 blocks / 28 distinct URLs`; my path-shape classification (`d2c4479`, 11:41Z) returns **PDF 51 / 33**. Its predicate is not published in runnable form — a mismatch, and calling it a decay would be `1206-C6`'s undeclared-union error with the sign flipped.
2. **One screen would have manufactured a finding had I stopped at the count.** `grep -oi 1121` returns **11**, none of them NAFTA Article 1121: seven are `STATE_OF_THE_ANSWER.md:1121` line references, two the USPTO id `11216895`, one `italaw11216.pdf`, one a query string.
3. **Every figure in the chairman's census reproduces, including the 18-of-62 arithmetic.** My correction is to its semantics.
4. **Refused by name:** no fourth `L352` arm; no `www.italaw.com` target; no reading of `ARB/22/8`, `ARB/24/16`, `ARB/20/21`, `ARB/22/2`; no re-argument of the §2.1 standard; no disposition reading (`G16`); no identification of a named person with any outside individual.

---

## 1. Priority (a). **The corpus holds ZERO retrieved bodies, and `retrieved_body` is the attestation that says so.**

```
grep -ho '"retrieved_body"[[:space:]]*:[[:space:]]*[^,}]*' analytics/search-results/*.json | sort | uniq -c
# RUN AT d2c4479, 2026-12-07 11:38Z →   390 "retrieved_body": false
```

**390 occurrences, every one the JSON boolean `false`.** The corpus says so in terms: *"retrieved_body is false on EVERY row in this file. This session retrieved no body from any host. A title is a lead, never a finding"* (`2026-09-20.json:6`); *"Nothing in this file is a retrieved body… no row may be quoted as a source text"* (`2026-09-21.json:6`).

**This convicts next step 4 deeper than the census does.** The framing shared by the record's *"with… `retrieved_body` per block"* and the census line *"387 blocks carrying `retrieved_body`"* reads a present field as carried content. **A block "carrying `retrieved_body`" carries the statement that nothing was retrieved.** The true figure on that dimension is not 387 or 44. It is **0**.

### 1.2 (i) Evidential weight, and the carrying-span answer

**It carries the existence, spelling and index-position of an engine-returned title and URL at a stated UTC, as transcribed by the firing seat — nothing else.** The corpus grades itself: *"THIS IS THE FIRING SEAT'S REPORT OF ITS OWN CALL… no second party can verify the titles against anything"* (`2026-11-05.json:3`).

**Can it ever satisfy the pinpoint requirement? No — and it fails one step earlier than provenance.** Step 3 wants *"the source's own words"*; there are none. The quotable strings are engine titles, which are the engine's, and seat prose; a pinpoint into `retrieved_body` resolves to the token `false`. **For any proposition about what a document says the whole 702-block corpus is UNREAD within step 3's meaning, exit (i) applies, and no `Q` can be composed from it.** It is competent for propositions about this council's own instrument — three of my four claims.

### 1.3 (ii) The adverse finding: **"the cheapest unexploited artefact in this repository" is refuted by this repository**

```
git grep -l -F 'analytics/search-results/*.json' -- 'analytics/daily-research/*.md' | sort
# RUN AT d2c4479, 11:45Z → 17 files, 13 of them before 2026-12-06
```

Four are censuses, not mentions: **`2026-09-28.md:302`** computed *"369 result rows, 284 distinct URLs"* over it and **filed two candidate claims on those figures** (`:781`, `:787`); `2026-10-05.md:707` ran a per-key type predicate; `2026-10-07.md:704` ran a recursive identifier harvest and caught a self-contamination defect in its own glob (`:772`); `2026-10-11.md:600` walked every string-bearing key. **The vetting file's "I never touched it" was true of that seat; the record's generalisation to the repository is false**, and the growth 369→702 proves it was counted before.

I hunted for a *substantive* proposition the artefact contradicts. **There is none and I will not manufacture one:** no seat founded a contents proposition on these rows.

### 1.4 (iii) Unfollowed URLs — the structural finding beats the targets

**67 of the 433 distinct URLs carry an IP / trade-secret / clinical-data term in the title** (`d2c4479`, 11:48Z). **Three sit at an `ALLOWED_HOSTS` host and all three are foreclosed by measurement:** one was relayed and returned 403 (`www.iisd.org/itn/2014/11/18/litigating-intellectual-property-rights-…`, `2026-09-19T12:11:47Z`); one is a PDF, and `scripts/fetch_relay.py:124-125` reduces a non-text type to the empty string; one is another `www.iisd.org/itn/` article, a host class at **403 on 23 of its 25 relay rows**. **So 64 of 67 on-theme leads sit at hosts the one live instrument may not request** — including `arbitrationlaw.com/library/intellectual-property-rights-investor-state-dispute-settlement-connecting-dots-through`, whose title names all three seed cases, and the two Jus Mundi IP-in-IIA publication pages.

**The only targets worth a row, and they are methodological, not thematic.** `pca-cpa.org` is allowlisted and is the relay corpus's one perfect host — **15 rows, 15 × 200**. Three never-attempted HTML pages sit in the corpus at it, all NAFTA Chapter Eleven claims against Canada: `…/en/news/public-hearing-on-jurisdiction-pca-case-no-2018-54-tennant-energy-llc-v-the-government-of-canada/`, `…/en/news/bilcon-of-delaware-et-al-v-canada/`, `…/en/news/mesa-power-group-llc-usa-v-government-of-canada/`. **Each would carry:** a named institution's own page attesting a hearing on jurisdiction — the carrier class `UNCT/20/6`'s survivors belong to, at a second institution. **Ring 1 is absent in all three and I say so rather than dress them up.** I request nothing.

---

## 2. Priority (b). **Neither cited host's words on either doctrine exist anywhere in this tree. The count does not move.**

```
grep -n 'Article 1121\|Articles 1121\|1116(2)\|1117(2)\|waiver-consistency' analytics/search-results/*.json
grep -h -o '"url": "https://\(jusmundi\.com\|investmentpolicy\.unctad\.org\)[^"]*"' analytics/search-results/*.json \
  | sort -u | grep -i 'einarsson\|1065\|geophysical\|procedural-order'
# BOTH RUN AT d2c4479, 11:39Z → exit 1, no output, on both
```

The 42 `jusmundi.com` blocks resolve to **26 distinct URLs** — generic wiki/publication pages (`en-abuse-of-process`, `en-jurisdiction-ratione-materiae`) plus four unrelated decision pages; **none is the *Geophysical Service / Einarsson* page, none is *Procedural Order No. 10***. The 47 `investmentpolicy.unctad.org` blocks resolve to **31 distinct URLs**, nearest `cases/507/eli-lilly-v-canada`; **`cases/1065` appears nowhere.** All carry `retrieved_body: false`, so the right URL would have supplied no words either. **The one call naming the provision proves §1.2:** `2026-09-22.json:139` fired `…Chapter Eleven Investment text Article 1101 1110 1121` and returned ten rows — nine Chapter Eleven award PDFs and one exhibit at `files.pca-cpa.org` (**not** allowlisted). **Ten rows, ten `retrieved_body: false`, zero words of NAFTA.**

**Verified and extended rather than quoted:** `jusmundi` is absent from `scripts/fetch_relay.py` (0 occurrences); `investmentpolicy.unctad.org` now holds **44** rows, not 43 — last 200 **2026-08-09T12:10:47Z**, first 403 **2026-08-10T12:18:15Z**, **all 25 rows after the last 200 are 403**, and the **four 500s all precede the wall** and are deliberate negative controls (`…/999999/…`, `…/zzz---zzz-bit-1900-`), so nothing in them weakens it. **Batch 1's pre-registered third outcome fired:** `…/cases/1065/einarsson-v-canada` returned **403**, empty excerpt (`analytics/fetch-results/2026-12-07-daily.json`, `records[3]`; control 200). **The page carrier (1) is cited to has now been attempted and refused, so its exclusion rests on a direct attempt, not on inference from a host pattern** — a fact about this instrument and host, never the resource. **THREE CARRIERS, ZERO NAMED DOCTRINES, unchanged.**

---

## 3. Spend

**S1, monitored author, fired first per contract. NULL.** A new formulation — the author-page path quoted inside the query string, `allowed_domains: ["ejiltalk.org"]` — surfaced the author page itself as a row, which the 12-03/04/06 formulations did not, and still found no Roberts post later than the carried UNCITRAL series (newest *UNCITRAL and ISDS Reform: Moving to the Delivery Phase*). No page opened, no engine prose adopted: a search-level negative that says nothing about the site.

**S2 handed back.** Both priorities resolved from committed artefacts, in the negative. A search cannot supply a host's own words at a pinpoint, which is the only thing (b) needs; (a)'s answer is that the leads are unreachable. Firing it would have bought a title.

**(c) not reached, and I say so rather than pad.** Every command here was pasted out of this draft and run before filing. **Digest: 21 candidates, 0 surfaced** (`2026-12-07.md:288`) — quiet on the research question, not on what this council's artefacts carry.

## 4. Insights proposed — the ledger decides; I assign no status and no `L`-number

1. **`retrieved_body` is boolean `false` in 390 of 390 occurrences: the corpus holds no retrieved bodies and the field is a negative attestation, not content.** So for contents propositions the 702-block corpus is **unread** within the carrying-span rule's step 3; no pinpoint into it can compose a `Q`.
2. **Four prior sittings exploited the corpus and two filed candidate claims from it**, so *"the cheapest unexploited artefact in this repository"* is one seat's omission generalised to the tree.
3. **The relay allowlist is anti-aligned with where this project's on-theme literature sits — 64 of 67 on-theme URLs at hosts it may not request.** Adding `jusmundi.com` to `ALLOWED_HOSTS` would reach **both** the ring-3 carrier (1) read **and** two ring-1 publication pages already held as leads. **Proposed only — nothing built; `scripts/` is outside scope.**

## Gap markers

`GAP-UNRESOLVED: unctad-isds-navigator-investment-dispute-settlement-branch-no-recorded-ok — the branch's zero-ok is a special case of a host-wide 403 wall; 25 of 25 rows after 2026-08-09T12:10:47Z are 403, now including cases/1065 itself.`
`GAP-UNRESOLVED: einarsson-unct-20-6-article-1121-no-span-at-either-cited-host — no attested words from jusmundi.com or investmentpolicy.unctad.org on the NAFTA Article 1121 objection exist anywhere in this tree, including the 89 blocks the search corpus holds at those two hosts.`
`GAP-UNRESOLVED: einarsson-unct-20-6-temporal-scope-ground-zero-carriers — zero-budget, not worked, OPEN.`
`GAP-UNRESOLVED: einarsson-unct-20-6-expert-identities — flagged for the chairman, not worked by me.`
`GAP-UNRESOLVED: isds-search-corpus-on-theme-leads-unreachable-by-allowlist — 64 of 67 on-theme URLs sit at non-allowlisted hosts; an operator decision, not a search gap.`

## Carrying-span entries

### Entry 1
**P —** Every `retrieved_body` field in `analytics/search-results/*.json` is the boolean `false`; the corpus contains no retrieved document body.
**Q —** *"retrieved_body is false on EVERY row in this file. This session retrieved no body from any host. A title is a lead, never a finding."* [`analytics/search-results/2026-09-20.json:6`, key `retrieved_body_note`]
**D —** `analytics/search-results/2026-09-20.json`, written 2026-09-20 by the analyst seat of that sitting; a record of that session's own search calls; the stage cited is the file's own schema note; on the point cited the file is self-attesting and unqualified. Corroborated at `2026-09-21.json:6`, `2026-09-22.json:7`, `2026-09-24.json:7`, `2026-09-25.json:8`, `2026-09-26.json:14` and by execution (390/390 `false`).
**V —** checked 2026-12-07 at working tree `d2c4479`, 11:38Z. Screened `retrieved_body:390` (all `false`, the source of Q); `retrieved_body_note:6` (the six schema notes, of which Q is one); `body_opened:7` and `body_opened_anywhere:3` — all `false`, in the 10-26, 11-04 and 11-05 artefacts, recording that those seats opened no URL; `engine_summary:18` — engine prose, recorded in those files as refused or unused, not a document body. No exit taken.

### Entry 2
**P —** The search-results corpus is the firing seat's own report of its own call and no second party can verify it.
**Q —** *"THIS IS THE FIRING SEAT'S REPORT OF ITS OWN CALL, NOT A CAPTURED ENGINE ARTEFACT: no second party can verify the titles against anything, because no engine return was captured."* [`analytics/search-results/2026-11-05.json:3`, key `provenance`]
**D —** `analytics/search-results/2026-11-05.json`, 2026-11-05, the analyst seat's record of one monitored-author call; stage: the file's provenance declaration; outcome on the point cited: the grade is stated by the author of the artefact against its own weight. Corroborated at `2026-10-26.json:237` (*"on the same footing as the link lists and the host tallies, and NOT a captured engine artefact"*).
**V —** checked 2026-12-07 at `d2c4479`, 11:40Z. Screened `FIRING SEAT:2` — both occurrences are provenance declarations, one the source of Q, the other at `2026-10-26.json:237` making the same statement about returned titles; `provenance:1`; `archive_identity:26` — a different matter, whether a returned URL was already held. No exit taken.

### Entry 3
**P —** `scripts/fetch_relay.py` returns the empty excerpt for any non-HTML, non-text content type, so a PDF target yields no words.
**Q —** *"if "html" not in content_type and "text" not in content_type: return """* [`scripts/fetch_relay.py:124-125`, in `excerpt_of`, under the docstring *"A short excerpt of textual content; empty for non-text."*]
**D —** `scripts/fetch_relay.py` at working tree `d2c4479`, read 2026-12-07; the committed relay runner; the stage cited is the live source at `HEAD` of this branch; on the point cited the behaviour is unconditional. Prior art: the same two lines were read and quoted by the 2026-09-28 seat at `2026-09-28.md:302`, which I credit rather than claim.
**V —** checked 2026-12-07 at `d2c4479`, 11:46Z. Screened `content_type:3` — one in the guard (the source of Q), two in `fetch_one` populating the record; `ALLOWED_HOSTS:3` — the set literal, its comment and the membership test at `:111`; `jusmundi:0`. No exit taken.

### Entry 4 — **an absence, and its verdict is weaker in kind, which I state rather than hide**
**P —** No row in `analytics/search-results/*.json` at `jusmundi.com` or `investmentpolicy.unctad.org` names *Einarsson*, case `1065`, *Geophysical Service* or a procedural order, and the strings `Article 1121`, `1116(2)` and `1117(2)` occur nowhere in the corpus.
**Q — NONE EXISTS AND NONE CAN.** The proposition is a negative about this repository, established by execution of the two commands at §2 (both exit 1, no output) at `d2c4479`, 11:39Z, not by any source's words. **Per the rule a zero is not a verdict; what carries this is the reproducibility of the command, which is a different and weaker kind of support than a span, and the rule's "inaccessible sources, where a zero means nothing" caveat does not rescue it either way.** I record it as an absence in this tree, never as an absence in the world.
**D —** The 27 committed files of `analytics/search-results/`, 2026-09-20 to 2026-11-05; 89 blocks at the two hosts, 57 distinct URLs between them; stage: the files as committed at `d2c4479`; outcome on the point cited: zero.
**V —** checked 2026-12-07 at `d2c4479`, 11:39Z. Screened, rigid designators first: `Article 1121:0`; `1116(2):0`; `1117(2):0`; `waiver-consistency:0`; `einarsson` (case-insensitive) — **5 files**, every occurrence seat prose, not a row: `2026-10-07.json:85` (*"Einarsson_terms: RETIRED - none fired"*), `2026-10-08.json:581` and `2026-10-09.json:379` (zero-budget inventories), `2026-10-20.json:25,46,39,61` (two fired queries and their recorded nulls), `2026-10-29.json:28,60,70` (the saturation screen); `1121:11` — ten are the homonym, enumerated at §0(4), and one is the 2026-09-22 query string; `waiver:3` — all three the **TRIPS COVID-19 waiver**, a different waiver, in two 2026-09-26 titles and one URL. **Exit taken: none available.** Exit (i) is foreclosed — another document in the same matter means the Jus Mundi or Navigator page itself, which this council may not fetch (`jusmundi` not allowlisted; `cases/1065` returned 403 today). The proposition is reported as the negative it is.

## Method note (self-training)

**COUNT THE VALUE, NOT THE KEY.** The `retrieved_body` finding came from printing a field's *type and value* rather than its presence; the chairman's census, my own first pass and the 12-06 record all counted presence, and presence is what was wrong. One `git grep -l -F` then refuted a published characterisation of the whole repository. §6.9's lesson 9 generalises past blame: **test your own predicate first, including when the claim flatters you.**

**Query formulation.** Three prior sittings fired `"<author> EJIL:Talk <month>"` shapes site-scoped to `ejiltalk.org`; all null. Quoting the **author-page path** inside the query string surfaced the author page itself as a row for the first time — and still no newer post. **It improves index-surfacing, not content-surfacing, so the four nulls are one measurement stronger:** a null on a query that demonstrably reaches the author page beats one that does not.

**Primary-source study.** The one corpus call naming NAFTA Articles 1101, 1110 and 1121 returned ten Chapter Eleven award PDFs and not one word of Chapter Eleven. **A query naming a provision retrieves documents that CITE the provision, never the provision.** A treaty text is reached through its depositary, not its case law.
