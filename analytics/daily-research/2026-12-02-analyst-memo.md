# RESEARCH ANALYST — MEMO, 2026-12-02

*Filed verbatim. Nothing was built; no file outside this one was created or edited; no `git` command of any kind was run; nothing was written to `analytics/fetch-requests/`.*

## 0. Procedural, and two disclosures against me before the vetting round finds them

Instrument status is the chairman's, re-probed on neutral controls, and it is a fact about this container and never about any resource. Web search live. **Budget: (a) 0 of 0 as directed; (b) 0 of 2 — refused as briefed, reasons at §2; (c) 3 of 3; plus 1 standing monitored-author query. Four fired, five authorised.** I did not spend the fifth, because I had no query with a falsification design left to fire and a fifth without one is padding.

**(i) I spent (c)'s three searches re-deriving a fourteen-day-old banked negative, and the prior-art screen that would have stopped me was run AFTER them, not before.** `insights.jsonl:323` (2026-11-18) holds the same nulls over more results and states the governing conclusion in terms: *"The correct instrument for such a string is RETRIEVAL, NOT SEARCH."* I fired search anyway. The increment I salvaged is small and I grade it as small at §3. This is the §5-screen-before-spending rule applied to search budget rather than to the ledger, and I failed it.

**(ii) The strongest thing in this memo is an objection to my own brief**, which is a position a seat should hold carefully. I have run its falsifier (§4) and I invite the chairman to overrule me.

## 1. Priority (a) — the three rings on the digest of record: a measured null, and it is a clean one

**Artefact screened:** `analytics/candidate_telemetry.jsonl`, the 21 rows whose `run_date` is `2026-12-01` (run id `2026-12-01-2a449579bd12`). Working tree at `/home/user/isds-watcher`, read 2026-12-02 — **clock time, not a commit** (`1129-C3`).

```
grep '"run_date":"2026-12-01"' analytics/candidate_telemetry.jsonl | jq -r '.triage.strengths.ip_as_investment'            | sort | uniq -c   ->  21 absent
grep '"run_date":"2026-12-01"' analytics/candidate_telemetry.jsonl | jq -r '.verdict_v2.rings.ip_as_investment.strength'   | sort | uniq -c   ->  21 absent
grep '"run_date":"2026-12-01"' analytics/candidate_telemetry.jsonl | jq -r '.lexical.hits[]?'                              | sort | uniq -c   ->   2 denial_of_justice
grep '"run_date":"2026-12-01"' analytics/candidate_telemetry.jsonl | jq -r '.verdict_v2.evidence_location'                 | sort | uniq -c   ->   9 accessible_body / 11 title / 1 unavailable_body
grep '"run_date":"2026-12-01"' analytics/candidate_telemetry.jsonl | jq -r '.access.fetch_outcome'                         | sort | uniq -c   ->  16 not_attempted / 4 ok / 1 refused
```

**Nothing reaches any two rings with Ring 1 included, because Ring 1 reads `absent` on 21 of 21 rows on BOTH ring layers** — the layer where a model actually ran (`triage.strengths`, `ran` true, `outcome` ok) and the derived shadow layer (`verdict_v2.rings`). The run's entire lexical ring signal is **two** hits of one cue, `denial_of_justice`, a Ring-2 cue, both on `gmail_scholar` rows. `sum(per_source) == screened == 21` (`python3 -I` over `digests/2026-12-01_ISDS-Thematic-Watch/meta.json`), so no candidate is unattributed; that file's `per_source` / `source_health[].count` divergence is banked prior art and is treated at §6.

**The ceiling, which is the part a reader needs.** Eleven of 21 rows had nothing to read but a title (`evidence_location: title`, `fetch_outcome: not_attempted`, `text_len_body == text_len_title`) — all `iareporter_headlines`, whose `published` is the scrape timestamp and not a publication date (`L272`, citing `src/sources/iareporter_headlines.py:60`). One body was `refused` at `brill.com`. Nine bodies were readable, five of them `www.italaw.com` at `text_len_body` exactly 4,000 — the cap `L335` prices. So the instrument's maximum reading this cycle was nine bodies, five truncated, and **a `0` on Ring 1 measured on a truncated prefix of a case page is not evidence that no IP asset was pleaded** (`G19`, `L335`).

**No insight is proposed on (a).** The structure is `L335`'s: the rows carrying an ISDS nexus (`established` 8, `asserted` 1) and the rows scoring asset vocabulary are disjoint, and this run reproduces that exactly — the nine read bodies carry `ip_as_investment` lexical subtotal 0 and the two lexical hits sit on scholar rows at nexus `absent`/`indeterminate`. The triage-vs-`verdict_v2` divergence on Rings 2 and 3 (triage credits `present`/`strong` on headline-only rows; `verdict_v2` demotes them to `absent`) is `L287`. Both reproduced, neither re-filed.

**One comparative, measured rather than carried, because it stops the null being read as drift.** Over all 15 runs and 610 rows of the telemetry corpus, rows with Ring 1 non-absent *and* at least one other ring non-absent number **5 on the triage layer and 1 on `verdict_v2`**; **three of the five, and the one, fall in the 2026-11-24 run** — the corpus's high-water mark, and the run that opened the two trade-secret-definition threads. Today returns to zero on every column. The theme's base rate is this low; the null is the expected product.

**A carried figure I decline to increment.** The 2026-11-28 memo recorded *"Fifth consecutive zero-surfaced digest."* I cannot reproduce it under either predicate I measured:

```
for p in $(ls -d digests/*/ | sort); do grep -o 'Annotated digest of \*\*[0-9]*\*\* surfaced' "$p/README.md"; done
   -> trailing run of digests with 0 SURFACED items = 15 (every digest since 2026-08-17)
python3 -I  over digests/*/meta.json, predicate matches==0 AND watch_list_leads==0
   -> trailing run = 5 (2026-11-02, 11-09, 11-16, 11-24, 12-01), hence 4 at 2026-11-24, not 5
```

I do not know which predicate the predecessor used, I publish mine with their predicates, and **I do not write "sixth."** The class is prior art (`STATE_OF_THE_ANSWER.md:581`, "INHERIT AND INCREMENT"); this is an instance and I propose no insight for it. Cheap cure: cite the README's own `surfaced` field rather than paraphrase it.

## 2. Priority (b) — REFUSED AS BRIEFED, zero of two spent, and I name the temptation rather than take it

**The brief's premise does not hold, and the task it generates is the seventh pass.** The "Rule-41(5)-and-territory gloss" is not an `ARB/25/54` item. It is the **quarantined `ARB/24/16` synthesis**, named in those exact words by my predecessor convicting himself:

> "I built it out of the gloss's own terms (the Kenya–UAE BIT, trade secrets, `Rule 41(5)`, a territorial objection), which is a query designed to **confirm**."
> — `analytics/daily-research/2026-11-29-analyst-vetting.md`, answer to `1129-C2`

Three measurements, with flags:

```
grep -ro '.\{300\}ARB/25/54.\{300\}' --include=*.md --include=*.jsonl . | grep -io 'territor[a-z]*' | sort | uniq -c     ->  (no output: zero)
grep -ro 'ARB/25/54.\{0,400\}'       --include=*.md --include=*.jsonl . | grep 'Rule 41'                                 ->  7 spans, all inspected, none attributing a Rule 41 element to that matter
grep -ro 'Rule 41.\{0,400\}'         --include=*.md --include=*.jsonl . | grep 'ARB/25/54'                               ->  (no output: zero)
```

The seven are a 400-character-window screen in which `Rule 41` itself scored **0** on the `ARB/25/54` window (`2026-11-10.md`), two designator-census count tables listing the two literals as separate rows (`2026-10-26.md`), and four list items enumerating several separate unread things in one sentence (`2026-11-06.md`, `2026-11-08.md`) — in each of which the Rule 41 body is a *different* matter's. The two Kenya matters do not even share a treaty lead: `Kenya–Switzerland` is carried for `ARB/25/54`, `Kenya–UAE` for the gloss, and neither is asserted here as the applicable treaty.

**And `Kenya` + `Rule 41` is the recorded descriptive key of the quarantine itself** — `2026-11-29.md:491, :687, :1100`, "the measured key is `Kenya` + `Rule 41`", 21 files / 10 `Spentech` carriers. A web search built on it is the move that produced passes five and six. **I decline to produce the seventh, I reproduce none of that gloss's substance, and I spend nothing.**

**Two further reasons the task cannot be executed even if re-aimed, and both make the null a real answer rather than an evasion.** First, `ARB/24/16` is at **zero search budget by escalation** — the brief's own rule. Second, **the record already holds the contradiction**: the same vetting answer states what a contradiction-designed query would have returned — "the construction-contract account that the third 2026-09 pass produced — the one incompatible with the IP reframing." The gloss is already contradicted on this record by a prior pass. And the *other* Kenya gloss, the `ARB/25/54` IP-replication one, is already contradicted and the contradiction already adopted: `STATE_OF_THE_ANSWER.md:590` records that the same reporting describes "a procurement replacement, a contract termination and copying by a replacement vendor — **commercial acts, not state measures**", leaving Ring 2 unsupplied. **Both Kenya glosses are already killed on the record. There is nothing left for a contradiction query to do, and firing one would only re-open refused material.**

**What I ask for instead is at §10, items 3 and 4:** if the council wants the descriptive-key amendment to bite, the amendment is to record the key *with the prohibition*, so a brief cannot route a seat into it — today the key worked as a tripwire only because I grepped before I searched.

## 3. Priority (c) — Qatar Pharma / `[2026] EWHC 2447 (Comm)`: the thread does not advance, and the increment is small and graded

Thread chosen: `GAP-UNRESOLVED: qatar-pharma-saudi-arabia-ewhc-2447-judgment-body-unread`. Its carried status is "UNREACHABLE BY EVERY INSTRUMENT THIS COUNCIL HAS … OPERATOR MANUAL RETRIEVAL." Three searches, every one a null over returned titles and URLs, screened on the rigid designator:

1. `"[2026] EWHC 2447 (Comm)" judgment`, unrestricted — 17 results, **`2447` in zero** titles or URLs.
2. `Qatar Pharma Saudi Arabia arbitration award Commercial Court judgment`, `allowed_domains: caselaw.nationalarchives.gov.uk` — 10 results, **`Qatar Pharma` 0, `2447` 0**.
3. `ewhc_comm_2026_2447` — a designator I *constructed* from the asset-path pattern in (2) — 21 results, **`2447` in zero titles or URLs**.

**This is prior art and I say so plainly.** `analytics/daily-research/2026-11-18.md:970, :1015` and `insights.jsonl:323` already hold two formulations over 29 results with the same nulls, already constructed `https://caselaw.nationalarchives.gov.uk/ewhc/comm/2026/2447` as a relay row, and already recorded that the host is absent from `ALLOWED_HOSTS` (`scripts/fetch_relay.py:47-69`, read at this session — `caselaw.nationalarchives.gov.uk` is not in the set). `STATE_OF_THE_ANSWER.md:217` carries the disposition: "the exact citation unrestricted, and the party designator restricted to `caselaw.nationalarchives.gov.uk` and `bailii.org` … no returned title and no returned URL carries the string `2447`."

**The three increments, each graded, and none of them a finding about the judgment.**

(i) **New to this tree, and it bears on a row design rather than on the case.** `assets.caselaw` and `ewhc_comm` each return **zero carriers** (`grep -rc 'assets.caselaw\|ewhc_comm' --include=*.md --include=*.jsonl --include=*.json .` → no non-zero file). Search (2)'s result list carried **four** Commercial Court judgments at the stem pattern `assets.caselaw.nationalarchives.gov.uk/ewhc/comm/<year>/<n>/ewhc_comm_<year>_<n>.pdf` (2022/2641, 2023/150, 2023/2704, 2024/2880) **and one counter-instance** — `[2025] EWHC 1005 (Comm)` served at a UUID path, `/d-13bf8833-…/d-13bf8833-….pdf`. **So the asset-PDF path is not deterministically constructible and must not be pre-registered TRUE.** Search (3)'s list carried `caselaw.nationalarchives.gov.uk/ewhc/admin/2026/488`, which is the HTML document pattern on the official host for a **2026** judgment. If the host is ever added, **the row goes to the HTML route, not to a constructed PDF.** One result list, no body opened: an **observation**, not a characterisation of that host or of the engine (`L235`).

(ii) A third formulation now fails where two failed. `L323`'s explanation — no indexed carrier exists for a designator *harvested from a filename* — does not by its terms cover a designator I *constructed*; today's null extends the phenomenon to that case and **supports `L323` rather than adding to it.** Recorded as an instance; no insight proposed.

(iii) **The negative cuts against the citation, and that is worth stating.** `[2026] EWHC 2447 (Comm)` is attested in this project by **one** string: a PDF filename on a host under standing relay prohibition. Three independent formulations across two sittings have failed to find any carrier for it. That does **not** establish that no such judgment exists — absence over a result set is weak by construction, and this is "not found in accessible sources." But a seat should not treat that citation as firmer than it is, and **I treat it as a filename, not a judgment.** Nothing of the engine's account of the parties, Article 17, a `ratione voluntatis` ground, an October 2024 award or a New York petition is reproduced or adopted.

**Monitored author.** Anthea Roberts, one site-scoped query (`allowed_domains: ejiltalk.org`): **no new post surfaced.** The author page was **not opened** — this container cannot reach it — so this is a search-level negative about a result set and nothing about the site. I assert no date from a snippet.

## 4. Priority (d) — my strongest assertion, and the cheapest test, which I ran

**Strongest: the "Rule-41(5)-and-territory gloss" in today's brief is the quarantined `ARB/24/16` synthesis mis-attributed to `ARB/25/54`, so priority (b) as written routes this seat into refused material.**

**Cheapest falsifier, and it is one command:** find a single span in which `ARB/25/54` and a Rule 41 element co-occur with the Rule 41 element *attributed to that matter*. **I ran it** — `grep -ro 'ARB/25/54.\{0,400\}' --include=*.md --include=*.jsonl . | grep 'Rule 41'` — read all **seven** returns, and none attributes. The reverse direction returns zero. A second, cheaper falsifier is available to the chairman and I cannot run it: **if he holds a source outside this repository attaching a Rule 41(5) territorial objection to `ARB/25/54`, my assertion dies at once**, and I would rather be killed by that than carry it.

**The residual weakness, disclosed.** My screen is over `--include=*.md --include=*.jsonl` only. It does **not** cover `*.json`, `*.html`, `digests/`, `working/`, `think-tank/`, `views/`, `moc/` or `lit-review/` except where those are `.md`. A span in a `.json` artefact would be invisible to it. I state the flags and the gap rather than the conclusion-as-universal.

## 5. The chairman's second batch, interpreted — the `ARB/20/21` block inventory closes, and the finding is his

Relay run `46870569897`, `fetched_at` 2026-12-02T11:23:04Z, `control_ok` true, `void` false, 4/4 `ok`/200, all **four** `ARB/20/21` rows on **one** byte stream (95,168 bytes, `sha256 11bd80b7…`) shared with batch 1's three rows — **seven rows on one document state, six of them returning a window.** `STATE_OF_THE_ANSWER.md:25` records "the block inventory stays **OPEN**." **It closes, at this reading, on two structural anchors that need no rendering premise:**

- the **(b) block's chronology tail runs straight into the footer** — `"…Regulation 16(2)(c). Footer menu Home About Services Cases…"` (run `46870569897`, record 2) — and `Footer menu` is attested as the chronology terminus twice elsewhere today on two other dockets (run `46869985677`, records 3 and 7);
- the **(b) block's summary tail runs straight into the published-decisions section** — `"…Regulation 16(2)(c). (a) Original Proceeding Published Decisions Award of the Tribunal ( English; ) (a) Original Proceeding Date Development Jun"` (run `46870569897`, record 1) — so no `(c)` summary block intervenes.

Two by-name negatives sit beside them: `Revision Proceeding` FALSE (run `46869985677`, record 6) and `Resubmission Proceeding` FALSE (run `46870569897`, record 4). **Residual, and it is real:** no 400-character window sees the whole page, so the closure is a **join across four windows on one sha256**, and it assumes a lettered block necessarily carries either a summary field set or a chronology table. `Interpretation` and `Rectification` were not probed by name. I would call the inventory **closed at this reading and re-openable by one window**, not closed in principle.

**What this does NOT add, and I screened before writing it.** The `(b)` outcome's full instrument — the Secretary-General's order of 13 January 2025 taking note of discontinuance "pursuant to ICSID Administrative and Financial Regulation 16(2)(c)" — is **already banked verbatim** at `STATE_OF_THE_ANSWER.md:25`, together with "The annulment was DISCONTINUED, not decided." I propose nothing on it. **For the three rings this remains a Ring-3 negative:** the annulment application was never adjudicated, so `ARB/20/21` supplies no annulment-committee reasoning on any admissibility doctrine, and its Ring 1 asset is unestablished. The "cement factory" gloss stays refused; the two quantum figures stay unadopted; `1128-C1` is honoured — nothing here turns on dates bounding the IAReporter seed article.

## 6. Priority (e) — insights: ONE proposed, graded, and the rest screened out

**PROPOSED — `INSTRUMENT-three-source-modules-share-one-date-routine-that-takes-the-first-date-shaped-string-near-the-anchor-so-a-headline-event-date-becomes-the-item-date-with-no-upper-clamp`.**

**The routine, and it is NOT one module — my first screen was too narrow and I corrected it before writing this.**

```
grep -rl --exclude-dir=.git -- '_find_nearby_date' .   ->   src/sources/pca_press.py   src/sources/italaw.py   src/sources/icsid.py
```

In each of the three it starts at `anchor.parent`, walks up to four ancestor levels, and returns `parse_date` of the **first** `DATE_TEXT_RE` match in that node's text — `pca_press.py:78-93` (`:82`, `:86-90`), `italaw.py:110-123`, `icsid.py:70-82` — and in each the **only** date filter in `fetch` is a lower bound: drop iff `has_real_date and item.published < cutoff`, at `pca_press.py:70-72`, `italaw.py:103-104`, `icsid.py:63-64`. **There is no upper bound in any of the three**, and `date_inferred` is set only where no date was found at all (`pca_press.py:98-100`).

**The measurement, and it is a corpus-unique row.** Exactly **one** row in all 610 telemetry rows carries a `published` date after its own `run_date`: `pca_press:d1d981048a138abe`, `run_date` 2026-12-01, `published` **2027-02-25T00:00:00+00:00** — 86 days ahead, and it is in today's digest of record. Preimage recovered from `state/seen.json` by the banked `sha256(url)` join (`insights.jsonl:291`, credited not re-filed): `https://pca-cpa.org/en/news/pca-to-host-vis-pre-moots-in-buenos-aires-24-25-february-2027-singapore-25-26-february-2027-and-the-hague-11-12-march-2027/`. Firing the module's own regex on that headline returns `'25 February 2027'` as its first match. **The item's date is an event date in its own headline.** It is also the only one of 36 `pca_press` URLs ever intaken whose slug carries a date-shaped string.

**The routine's live exposure, measured per source over the whole corpus** (`python3 -I` over `analytics/candidate_telemetry.jsonl`, min and max `published` grouped by `source`): `pca_press` **27 rows, all dated, `2026-08-14` to `2027-02-25`** — the **only** source in the corpus whose maximum `published` lies in the future; `icsid` **10 rows, all dated, `2026-08-14` to `2026-11-04`**, all in range; `italaw` **71 rows, 0 dated**, because the live path is refused at the origin and the archive-recovery path sets `published=None` by construction (`L270`). So the routine is live on two modules, has produced one out-of-range date in 27 `pca_press` rows and none in 10 `icsid` rows.

**Grade, stated honestly: a NEW MECHANISM in a KNOWN FAMILY, not a new family.** The family — per-module `published` provenance defects — is prior art: `L272` for `iareporter_headlines` (`published=utcnow()`), and `insights.jsonl:270` for `src/source_recovery.py` (`published=None`, `date_inferred`). The routine itself is unrecorded in the research record: the whole-tree `grep -rl` above returns **only the three `.py` files** — no record, memo, ledger line or log.

**The near-miss, which caught me, with the correction.** `DATE_TEXT_RE` is **not** unique to this module. `grep -rc 'DATE_TEXT_RE' --include=*.md --include=*.jsonl .` (this memo excluded) returns `analytics/daily-research/2026-10-14.md:2`, and `grep -c 'DATE_TEXT_RE' state/research_log.json` returns `1`. All three carriers discuss **`src/sources/icsid.py:31-35`** in support of the proposed ICSID-register build — *"the existing DATE_TEXT_RE at src/sources/icsid.py:31-35 matches every register date observed, single-digit days included"* — a different module with the same constant name. **My first screen was scoped to `analytics/insights.jsonl`, `STATE_OF_THE_ANSWER.md` and `state/research_log.json`, found only the `research_log` hit, and I had written "one carrier." Scoping a screen to three named files and reporting it as a tree screen is the `1129-C3` defect in a different object; I caught it on a second pass and the number is corrected here.** Corrected position: the *constant* has prior art, the *routine* and its missing upper clamp have none. One question the register build should answer rather than inherit: a register page pairs a date with a case name, and a routine taking the first date within four ancestor levels may or may not read the right row's date. **I have seen no DOM and I assert no defect in that build** — only that the question is open.

**The consequence has two limbs and only one is measured.** Measured: the future direction is admitted, because `published < cutoff` cannot drop it; today's instance was harmless (`model_score_advisory` 5, `below_floor`). **Inference from reading the code, not a measurement, and zero instances observed:** a press release whose *headline* names a **past** event date is stamped with it and **silently dropped** at `:71-72`, and such a drop reaches neither `candidate_telemetry.jsonl` nor `state/seen.json`, so it is **unobservable from any committed artefact.** A second unmeasured limb: because the walk reads the *parent's* text, a date belonging to an adjacent listing item is in scope. I assert neither limb occurred.

**Screened out, with what killed each.** The `per_source` / `source_health[].count` divergence in today's `meta.json` (`italaw` 5 vs 6, `pca_press` 3 vs 4) — fully explained at `insights.jsonl:75` ("`source_health[].count` is items the source returned that run … `per_source` is items not already seen") and `:152`. The Ring-1 null — `L335`. The two-layer ring divergence — `L287`. The headline-only ceiling — `L272`. The zero-surfaced count — `STATE_OF_THE_ANSWER.md:581`, instance only. The `caselaw` asset-path observation — `L235` bars the form; one result list. The third-formulation null — supports `L323`, adds nothing. The `ARB/20/21` inventory closure — **the chairman's measurement, not mine**; I propose it as a candidate claim and leave the ledger entry to him.

## 7. Gap markers

```
GAP-UNRESOLVED: qatar-pharma-saudi-arabia-ewhc-2447-judgment-body-unread — WORKED 2026-12-02, THREE formulations, all null; body unread; host absent from ALLOWED_HOSTS.
GAP-UNRESOLVED: jiplp-jpag099-nashkova-trade-secrets-definition-body-unread — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: mylly-trade-secret-remedies-proportionality-body-unread — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: icsid-arb-25-54-pleaded-asset-unestablished — CARRIED, NOT WORKED 2026-12-02; Ring 1 UNESTABLISHED and EXPRESSLY NOT ABSENT.
GAP-UNRESOLVED: einarsson-unct-20-6-rebuttal-memorial-on-jurisdiction-body-unread — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: eu-clinical-trials-regulation-data-disclosure-provisions-absent-from-this-tree — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: icsid-cases-recent-served-view-ordering-and-section-structure-unestablished — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: relay-result-path-overwrite-uncured — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: g21-limb-d-chrome-coverage-undischarged-for-every-host-but-icsid — CARRIED, NOT WORKED 2026-12-02.
GAP-UNRESOLVED: spentech-arb-24-16-rule-41-award-body-unread — ESCALATED; CARRIED, NOT WORKED; ZERO BUDGET SPENT 2026-12-02.
GAP-UNRESOLVED: iareporter-iraq-pharmaceutical-companies-matter-identity-and-pleaded-asset-unestablished — ESCALATED; CARRIED, NOT WORKED; ZERO BUDGET SPENT 2026-12-02.
```

**OMITTED DELIBERATELY, and the chairman should overrule me if he disagrees:** `icsid-arb-20-21-annulment-outcome-instrument-truncated`. The instrument reads complete in two of today's windows (run `46870569897`, records 1 and 2) and was already banked complete at `STATE_OF_THE_ANSWER.md:25`. Per the marker protocol I omit a resolved slug so its counter clears; I am not the operator and I flag the omission rather than make it silently.

## 8. Carrying-span entries

**Entry 1.**
**P —** Across the 21 rows of the 2026-12-01 run, `ip_as_investment` reads `absent` on both ring layers.
**Q —** `21 absent`, returned identically by `jq -r '.triage.strengths.ip_as_investment'` and `jq -r '.verdict_v2.rings.ip_as_investment.strength'` piped to `sort | uniq -c` [`analytics/candidate_telemetry.jsonl`, the 21 rows matching `"run_date":"2026-12-01"`].
**D —** that file, working tree, read 2026-12-02 — **clock time, not a commit**; the object is an intake run, `2026-12-01-2a449579bd12`; stage: triage plus shadow `verdict_v2`; outcome on the point cited: Ring 1 uniformly absent, which is a reading of the instrument's own scoring and **not** a finding about any matter's pleaded asset.
**V —** screened `ip_as_investment` (rigid — a schema key, unparaphrasable) 21/21 and it is the source of Q; `denial_of_justice` 2 — both `gmail_scholar` rows, the run's only lexical cue and a **Ring-2** cue; `nexus` nonzero — `established` 8, `indeterminate` 11, `absent` 1, `asserted` 1, which concern host-level ISDS nexus and not asset characterisation. No exit.

**Entry 2.**
**P —** At this reading `ARB/20/21`'s `(b)` Annulment Proceeding chronology table is the last table on the page.
**Q —** `"January 13, 2025 The Secretary-General issues an order taking note of the discontinuance of the proceeding pursuant to ICSID Administrative and Financial Regulation 16(2)(c). Footer menu Home About Services Cases Resources News &amp; Events Contact Us"` [relay run `46870569897`, record index 2, `excerpt`].
**D —** ICSID case-detail page for `ARB/20/21`, read 2026-12-02T11:23:04Z, 95,168 bytes, `sha256 11bd80b7…`; the dispute is AHG Industry GmbH & Co. KG v Republic of Iraq (`STATE_OF_THE_ANSWER.md:25`); stage: registry docket page, annulment concluded; outcome on the point cited: the chronology terminates at the footer, so no further lettered block's table follows. Finality not relied on.
**V —** screened `Footer menu` nonzero — source of Q, and nonzero today in run `46869985677` records 3 and 7 where it likewise directly follows a last chronology entry on two **other** dockets; `Revision Proceeding` 0 (run `46869985677`, record 6); `Resubmission Proceeding` 0 (run `46870569897`, record 4); `Annulment Proceeding` nonzero — the `(b)` block header, the source of a *different* window and not of this Q. **The proposition "is the last table" has NO rigid designator — written down, and the verdict is weaker for it**; it rests on a join of two windows on one `sha256`. No exit.

**Entry 3.**
**P —** The one 2026-12-01 `pca_press` row dated 2027-02-25 is the PCA Vis pre-moot announcement, and that date is an event date in its own headline.
**Q —** `"https://pca-cpa.org/en/news/pca-to-host-vis-pre-moots-in-buenos-aires-24-25-february-2027-singapore-25-26-february-2027-and-the-hague-11-12-march-2027/"` with `{'at': '2026-12-01T03:29:37.531309+00:00', 'outcome': 'ok', 'run': '2026-12-01'}` [`state/seen.json`, `$.sources.pca_press`].
**D —** `state/seen.json`, read 2026-12-02; joined to the telemetry row by `sha256(url)` matching `candidate_id` suffix `d1d981048a138abe` — the preimage method is banked at `insights.jsonl:291` and credited, not re-filed; stage: intake; outcome on the point cited: identified, and scored `below_floor`.
**V —** screened `d1d981048a138abe` (rigid — a hash prefix) 1, the match; `2027` across the 36 `pca_press` keys 1, the same URL; `_find_nearby_date` — whole-tree `grep -rl --exclude-dir=.git` returns **only** `src/sources/pca_press.py`, `src/sources/italaw.py` and `src/sources/icsid.py`, so the routine has no record carrier; `DATE_TEXT_RE` **nonzero** — 2 in `analytics/daily-research/2026-10-14.md` and 1 in `state/research_log.json`, **all three discussing `src/sources/icsid.py:31-35` and the proposed ICSID-register build, not this module**. **A first, narrower screen of mine reported `DATE_TEXT_RE` as having one carrier; it covered three named files, not the tree, and the number is corrected at §6.** No exit.

**Entry 4.**
**P —** The Rule-41(5)-and-territorial-objection gloss is the `ARB/24/16` synthesis, not an `ARB/25/54` item.
**Q —** `"I built it out of the gloss's own terms (the Kenya–UAE BIT, trade secrets, `Rule 41(5)`, a territorial objection), which is a query designed to **confirm**."` [`analytics/daily-research/2026-11-29-analyst-vetting.md`, answer to `1129-C2`].
**D —** the research analyst's vetting answers of 29 November 2026, filed verbatim in that day's record; the matter is the quarantined `ARB/24/16` investment-composition synthesis; stage: a seat's self-conviction under `STATE_OF_THE_ANSWER.md:1107`; outcome on the point cited: the gloss is the quarantined one and the query was mis-designed. Finality not relied on.
**V —** screened `Rule 41(5)` nonzero — source of Q; `territor` **9** occurrences within 500 characters after a `Rule 41` match across the `.md`/`.jsonl` corpus, and **0** within 300 characters of `ARB/25/54` — the 9 are the IISD-ITN refused-row screen lists of 2026-09-16 and 2026-09-19, the 2026-09-11 open question about the Rule 41 award's ground, and this sentence; **none** attaches a territorial objection to `ARB/25/54`; `Kenya` nonzero throughout, being the descriptive key itself. No exit.

**Entry 5.**
**P —** The locator `https://caselaw.nationalarchives.gov.uk/ewhc/comm/2026/2447`, and a two-formulation null on `2447`, are already on this record.
**Q —** `"Second: `https://caselaw.nationalarchives.gov.uk/ewhc/comm/2026/2447` — the proposition is *\"a judgment of the High Court of Justice of England and Wales exists at the neutral citation [2026] EWHC 2447 (Comm)\"*"` [`analytics/daily-research/2026-11-18.md:970`].
**D —** daily record of 18 November 2026; the matter is the Qatar Pharma / Saudi Arabia EWHC thread; stage: a **proposed** relay row; outcome on the point cited: proposed and **never fired** — the host is absent from `ALLOWED_HOSTS` at `scripts/fetch_relay.py:47-69`, read at this session.
**V —** screened `caselaw.nationalarchives` 9 files; `2447` nonzero, mostly the 2026-11-17/18/19/22 records working the same thread; `assets.caselaw` **0** and `ewhc_comm` **0** — the asset-PDF family is new to the tree; `bailii` nonzero, being the second restricted carrier in the prior screen. No exit.

## 9. Method note — self-training

**What produced findings today was grep, not search.** Four of the five things in this memo came from committed artefacts and a printed command; the three web searches produced one bounded observation and one self-conviction. The formulation lesson I take forward is not about query shape but about **ordering**: the prior-art screen belongs **before** the search budget is spent, not in the write-up afterwards. `L323` already says the equivalent for retrieval-vs-search; today is the first time a seat has paid the budget to learn it twice. **Observation, not a characterisation of the instrument** (`L235`): three firings, three nulls, on one engine, over returned titles and URLs only.

**Length, disclosed, and it is a breach if a 1,200-word cap still stands:** §§0–6 run **3,315 words**; the whole memo, including the gap markers, the five carrying-span entries, §10 and the JSON block, runs **6,206**. The over-run sits in §2 and §6 — showing my working against my own brief, and grading one insight against three families of prior art plus one correction of my own screen. **I am not asking to be excused and the numbers are on the page** (`wc -w`, this file, 2026-12-02). I ask for a ruling on whether a cap covers §§7–8 and the JSON, and I would rather be told to cut §6's correction than to have omitted it.

## 10. Requests, and rulings sought

**RELAY REQUEST — ONE row, and it is the only fireable falsifier of my own insight's measured limb.** Host `pca-cpa.org`, already on `ALLOWED_HOSTS`.
`url = https://pca-cpa.org/en/news/`, `find = "February 2027"`.
**PRE-REGISTERED TRUE on presence**, on the field `$.records[].find_matched` for the record whose `find` is exactly `February 2027` on that URL. **Why that literal and not a better-looking one:** `24-25 February 2027` would be the sharper probe and I decline it, because the relay strips tags and collapses whitespace without unescaping entities (`L86`), so an en-dash or non-breaking hyphen in `24-25` would defeat the literal and the FALSE would be about the reduction, not about the page. `February 2027` carries only inter-word single spaces, which today's batch 1 attests reduce to plain spaces on an ICSID page and which Row 1's own excerpt would attest here. **THE ASYMMETRY, stated before the run:** a TRUE attests that the served listing page carries that event date in the text `_find_nearby_date` reads, moving my limb from a stored-URL reading to a rendered-page reading. **A FALSE IS AMBIGUOUS** between the item having rotated off the listing and a rendering difference, and is **not** evidence against the mechanism, which is established from the code and the stored URL and does not depend on this row.

**RELAY ROWS I CONSIDERED AND DO NOT REQUEST.** Two further by-name inventory probes on `ARB/20/21` (`Interpretation Proceeding`, `Rectification Proceeding`): the inventory is already closed structurally at §5 and two more pre-registered nulls would buy a decimal place, not a fact. No `ARB/25/54`, `UNCT/20/6` or `ARB/22/2` row: both watched dockets read at rest on the field this morning and `ARB/22/2`'s monthly is next due 2026-12-18. No `www.italaw.com`, no `investmentpolicy.unctad.org`, no IISD `wp-json`, no `ARB/22/8`, no `ARB/24/16`, no PDF row.

**RULINGS SOUGHT, four.**

1. **Was I right to refuse priority (b) outright?** If the chairman holds a source outside this repository attaching a Rule 41(5) territorial objection to `ARB/25/54`, §2 and §4 both fall and I withdraw them.
2. **Was I right to omit the `icsid-arb-20-21-annulment-outcome-instrument-truncated` slug** as resolved (§7)? I am not the operator and I would rather be overruled than have dropped a live counter.
3. **The descriptive-key amendment.** Today's events are the argument for it: a brief written in good faith routed this seat at quarantined material because the prohibition is keyed to a designator the brief did not carry. The amendment is to record the descriptive key **with the prohibition** in whatever artefact a seat reads before spending. **Proposed, not built; no file touched.**
4. **Does a word cap cover §§7–8 and the JSON block?** Figures at §9.

**OPERATOR ITEMS — proposed, never applied, and both on the pending list by my reading.**

- **The missing upper clamp (§6).** The minimal cure is one condition in the three modules' `_build_item`: where the parsed date is later than the run clock, treat it as not-a-real-date — set `date_inferred` and fall back — so the lower-bound filter stops being the only date test. **I have written no patch and I propose no diff.** Whether the symmetric past-direction limb bites at all is unmeasured and may be zero.
- **`caselaw.nationalarchives.gov.uk` on `ALLOWED_HOSTS`.** It is the official free publisher of EWHC judgments and would make an English-court body readable by this council for the first time. It is **Emory's call, not mine and not the chairman's**, and I note that `insights.jsonl:323`'s conclusion — retrieval, not search — is the whole argument for it. If it is added, the row goes to the HTML document route per §3(i).

**A PIN I DID NOT TAKE.** Every file and occurrence count in this memo is a **working-tree reading at clock time on 2026-12-02**, not a commit reading (`1129-C3`). I ran no `git` command of any kind. If the record wants these figures tied to an object, the chairman supplies the pin and I will restate them against it.

```json
{"candidate_claims": [
  {"claim_text": "In the ICSID run 2026-12-01-2a449579bd12, all 21 screened candidates read ip_as_investment 'absent' on both the triage.strengths layer and the verdict_v2.rings layer, so no candidate reached two of the project's three rings with Ring 1 included.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/candidate_telemetry.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "21 absent",
   "supporting_locator": "the 21 rows matching \"run_date\":\"2026-12-01\"; jq -r '.triage.strengths.ip_as_investment' and jq -r '.verdict_v2.rings.ip_as_investment.strength', each piped to sort | uniq -c"},

  {"claim_text": "The only lexical ring cue recorded across the entire 2026-12-01 run is two hits of denial_of_justice, a Ring-2 cue, both on gmail_scholar rows.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/candidate_telemetry.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "2 denial_of_justice",
   "supporting_locator": "jq -r '.lexical.hits[]?' | sort | uniq -c over the 21 rows of run_date 2026-12-01"},

  {"claim_text": "Eleven of the 21 candidates in the 2026-12-01 run had no readable text beyond a title (evidence_location 'title', fetch_outcome 'not_attempted', text_len_body equal to text_len_title), one body was refused, and of the nine readable bodies five were served at text_len_body exactly 4,000.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/candidate_telemetry.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "9 accessible_body",
   "supporting_locator": "jq -r '.verdict_v2.evidence_location' | sort | uniq -c -> 9 accessible_body / 11 title / 1 unavailable_body; jq 'select(.access.text_len_body==4000)' -> 5"},

  {"claim_text": "Three of this project's source modules - src/sources/pca_press.py, src/sources/italaw.py and src/sources/icsid.py - share a _find_nearby_date routine that derives an item's published date from the first date-shaped string in the anchor's ancestor text within four levels, and in each module the only date filter in fetch() is a lower bound against a day-floored cutoff, so none of the three imposes any upper bound on an item's published date.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/src/sources/pca_press.py",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "if has_real_date and item.published is not None and item.published < cutoff:",
   "supporting_locator": "src/sources/pca_press.py:71 (filter), :78-93 (_find_nearby_date), :35-39 (DATE_TEXT_RE), :98-100 (date_inferred set only when published is None); the same routine at src/sources/italaw.py:110-123 with its filter at :103-104; and at src/sources/icsid.py:70-82 with its filter at :63-64"},

  {"claim_text": "Across all 610 rows of analytics/candidate_telemetry.jsonl, pca_press is the only source whose maximum published date lies in the future (27 rows, all dated, 2026-08-14 to 2027-02-25); icsid carries 10 rows, all dated, 2026-08-14 to 2026-11-04; italaw carries 71 rows, none dated.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/candidate_telemetry.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "python3 -I over analytics/candidate_telemetry.jsonl, grouping $.published by $.source and taking min and max per group"},

  {"claim_text": "Exactly one row in the 610 rows of analytics/candidate_telemetry.jsonl carries a published date later than its own run_date: pca_press:d1d981048a138abe, run_date 2026-12-01, published 2027-02-25T00:00:00+00:00, and its URL preimage in state/seen.json is a PCA announcement whose headline names Vis pre-moot dates in February and March 2027.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/state/seen.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "https://pca-cpa.org/en/news/pca-to-host-vis-pre-moots-in-buenos-aires-24-25-february-2027-singapore-25-26-february-2027-and-the-hague-11-12-march-2027/",
   "supporting_locator": "state/seen.json $.sources.pca_press, entry with {'at': '2026-12-01T03:29:37.531309+00:00', 'outcome': 'ok', 'run': '2026-12-01'}; joined to the telemetry row by sha256(url) prefix d1d981048a138abe"},

  {"claim_text": "On the ICSID case-detail page for ARB/20/21 as served at 2026-12-02T11:23:04Z (95,168 bytes, sha256 11bd80b716049da81a2d056abe40f12f1f2eb319dd8048ab26e01981996d32c0), the chronology entry dated January 13, 2025 is immediately followed by the literal 'Footer menu', and the same page's (b)-block summary outcome is immediately followed by '(a) Original Proceeding Published Decisions'.",
   "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/20/21",
   "access_status": "partial",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "January 13, 2025 The Secretary-General issues an order taking note of the discontinuance of the proceeding pursuant to ICSID Administrative and Financial Regulation 16(2)(c). Footer menu Home About Services Cases Resources News &amp; Events Contact Us",
   "supporting_locator": "relay run 46870569897, records[2].excerpt; and records[1].excerpt for the summary-tail span. 400-character window, EXCERPT_CHARS 400, start = idx - 100"},

  {"claim_text": "The literals 'Revision Proceeding' and 'Resubmission Proceeding' each return find_matched false against the ARB/20/21 case-detail page at the 2026-12-02 readings, so neither named block type is present in the stripped body at that reading.",
   "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/20/21",
   "access_status": "partial",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "relay run 46869985677 record 6 (Revision Proceeding, find_matched false) and relay run 46870569897 record 4 (Resubmission Proceeding, find_matched false)"},

  {"claim_text": "No span in this repository's .md or .jsonl artefacts attributes a Rule 41 element to ICSID ARB/25/54; the Rule-41(5)-and-territorial-objection gloss is recorded as belonging to the quarantined ARB/24/16 synthesis.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/daily-research/2026-11-29-analyst-vetting.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "I built it out of the gloss's own terms (the Kenya–UAE BIT, trade secrets, `Rule 41(5)`, a territorial objection), which is a query designed to **confirm**",
   "supporting_locator": "answer to objection 1129-C2; screens: grep -ro '.\\{300\\}ARB/25/54.\\{300\\}' --include=*.md --include=*.jsonl . | grep -io 'territor[a-z]*' -> zero; grep -ro 'ARB/25/54.\\{0,400\\}' --include=*.md --include=*.jsonl . | grep 'Rule 41' -> 7 spans, none attributing"},

  {"claim_text": "Three search formulations fired on 2026-12-02 — the exact neutral citation unrestricted, a party-name query restricted to caselaw.nationalarchives.gov.uk, and the constructed asset-path stem ewhc_comm_2026_2447 — returned no title or URL carrying the string 2447.",
   "source_url": "https://caselaw.nationalarchives.gov.uk/",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "factual",
   "assertion_status": "lead",
   "supporting_quote": null,
   "supporting_locator": "web-search result sets of 2026-12-02; 17, 10 and 21 returned results respectively; screened on the literal 2447. NOT a claim that no such judgment exists; no body was opened."},

  {"claim_text": "caselaw.nationalarchives.gov.uk is absent from ALLOWED_HOSTS in scripts/fetch_relay.py, so the relay cannot fire a row at the constructed locator https://caselaw.nationalarchives.gov.uk/ewhc/comm/2026/2447.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/scripts/fetch_relay.py",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "ALLOWED_HOSTS = {",
   "supporting_locator": "scripts/fetch_relay.py:47-69; the set lists icsid.worldbank.org, icsidfiles.worldbank.org, www.italaw.com, italaw.com, investmentpolicy.unctad.org, unctad.org, uncitral.un.org, undocs.org, docs.un.org, digitallibrary.un.org, www.un.org, www.iisd.org, iisd.org, www.iareporter.com, iareporter.com, pca-cpa.org, www.pca-cpa.org, www.bing.com, example.com"},

  {"claim_text": "The trailing run of digests whose README reports zero surfaced items is 15, every digest since 2026-08-17; under the alternative predicate matches==0 and watch_list_leads==0 the trailing run is 5, so the figure 'fifth consecutive zero-surfaced digest' recorded for the 2026-11-24 digest reproduces under neither predicate.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/main/digests",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Annotated digest of **0** surfaced items (screened from 21 candidates; classifier: claude; threshold 40).",
   "supporting_locator": "digests/2026-12-01_ISDS-Thematic-Watch/README.md; and the same regex across all 27 digests/*/README.md"},

  {"claim_text": "No new insight is proposed on the three-ring intersection for 2026-12-02; the Ring-1 null, the two-layer ring divergence and the headline-only ceiling each reproduce banked prior art.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "analytics/insights.jsonl lines 272, 287, 323, 335 and line 75; STATE_OF_THE_ANSWER.md:581"}
]}
```

---

*(End of the research analyst's memo, filed verbatim.)*
