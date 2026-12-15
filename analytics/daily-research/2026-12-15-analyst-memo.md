# Research-analyst memo — 2026-12-15

**Seat:** research analyst (Claude Opus 5 configured; **model conformance unattestable** — the seat definition at `.claude/agents/research-analyst.md:4` carries the alias `model: opus`, not a pinned id, and no tool in this session class reports a served model).
**Scope of every figure below:** the **working tree** at `04df31e`, which `git status --short` reports clean, so it equals HEAD's tree for tracked files. **This repository is a shallow clone** (`.git/shallow` present; `git rev-list --count HEAD` = 135 in *this* session, against 141 measured by the 2026-12-14 sitting in *its* session — clone depth varies per session and is itself not a stable quantity). **Nothing below is a quantifier over history.** Where my figures agree with an earlier sitting's I say which I have: a re-derivation from the same committed artifacts is **reproduction**; a figure obtained by a different route is **corroboration**.
**Instrument:** fetch DEAD on both direct instruments, taken from the chairman's session-open probe on neutral controls and **not re-derived**; neither refusal is restated anywhere as a fact about any source. Search ALIVE. Relay **not fired, zero slots authorised, no request file written.**

---

## 0. The one-line version

Both of the chairman's measurements survive at their own scope, but **neither is new** — `analytics/insights.jsonl:270` and `:275` (2026-10-13) already carry 1(a) in terms, including the ruling *"NEVER CITE `omitted_by_cap`"*, and `:274` already carries the divergence that 1(b) points at. What the artifacts settle that the chairman did not: **the recovery guard for `unctad_isds` FIRED on 2026-12-15 and returned nothing** — the code fixes the order and the status, so the blind spot is not "fired or not" but "which of five empty-recovery paths". And **Task 2's expected answer is wrong**: the twelve italaw pages **ARE identifiable by name** from committed artifacts, and every value the pipeline recorded about each is retrievable and joined — though NOT the `relevance_score` the surfacing gate actually compared, which is recorded nowhere (§3.2, corrected on vetting `1215-C4`). **Two insights proposed.** Two search calls fired, two handed back on a pre-fire screen that killed my own best candidate.

---

## 1. TASK 1(a) — `eligible` saturated at the CDX ceiling

### 1.1 The series reproduces exactly, and I add two decimals the chairman did not have

Reading every `recovery` block in `digests/*/meta.json` (they live under `source_health[]`, not `per_source`), italaw's `eligible` reads **68 (09-14), 74 (09-21), 73 (09-28), 398 (10-12), 398 (10-19), 399 (12-01), 399 (12-15)**. That is **reproduction** of the chairman's table from the same files, not corroboration — same artifacts, independent read.

The ceiling is `src/source_recovery.py:69`, `"&collapse=urlkey&output=json&from={frm}&limit=400"`. `eligible` is `len(ordered)` where `ordered` is built only from returned rows, so **`eligible` ≤ rows ≤ 400 by construction**, whatever the Archive holds.

**[CORRECTED on vetting 1215-C1 — withdrawn in part; original claim and reasoning at `2026-12-15-analyst-vetting.md` §1215-C1.]** `src/source_recovery.py:307` strips a header row: `if rows and rows[0] and rows[0][0] == "urlkey": rows = rows[1:]`. That strip is **client-side** and is evidence only that the code expects a header row; it says **nothing** about whether the server counts that row against `limit=400`, and inferring server semantics here is the same move §1.4 correctly refuses. A second gap, which I had not seen: `eligible` is computed **after** `path_regex` filtering and `rstrip("/")` dedup (`:312-320`), so the map from rows returned to `eligible` is **unobserved in every run on record**. What survives: **under either server-semantics reading `eligible` has come within ONE of the maximum the query can attain** — 399 if the header counts (losing nothing to the filter), 400 if it does not (losing exactly one row) — and which obtains is undecidable from this council's instruments. **The saturation reading therefore rests on the pinning, not on this arithmetic**, and `insights.jsonl:270`'s *"398 is two below it"* is strictly more careful than the phrasing I replaced it with. 398 is then one short of it, consistent with a single row failing `path_regex` or colliding after `key = original.rstrip("/")`. Four observations at 398–399 across **64 days**, after September's free variation in a 68–74 band, is a quantity that stopped moving precisely where a query ceiling sits.

**RULING on saturation: SUPPORTED, and upgraded from the 10-13 hedge.** But it remains an **inference**, not a measurement, and the chairman must not round it up: the competing hypothesis — that italaw's true eligible population genuinely sat at 398–399 on four runs — is not excluded by the artifacts. It merely requires a sliding 45-day window (`src/source_recovery.py:296`, `frm = (now - timedelta(days=spec.lookback_days))`, `lookback_days: int = 45` at `:95`) over a continuously-captured site to hold a population constant to ±1 across four samples and 64 days. H1 requires only that the population be ≥ 400. **I rule for H1 on parsimony, and label it as that.**

### 1.2 `omitted_by_cap: 387` — the chairman may state neither reading, because the ledger already closed the question against both

`omitted_by_cap = max(0, eligible - spec.max_items)` (`:326`), `max_items: int = 12` (`:96`), so 399 − 12 = 387 **exactly, as arithmetic on `eligible`**. As a measurement of *what the Archive offered and the cap deferred* — the `RecoveryReport` docstring's own framing, *"how much of the Archive's offer the cap left behind"* — it is a **lower bound**, because `eligible` is itself censored.

**This is prior art and I will not let it be re-filed.** `analytics/insights.jsonl:270` (2026-10-13) already states: *"`_CDX_URL` carries '&limit=400' and 398 is two below it, so eligible may be the request ceiling rather than the Archive's offer, which would make omitted_by_cap a floor and not a count"*. `:275` of the same date goes further and is **binding**: *"NEVER CITE `omitted_by_cap`: it is eligible minus 12 by construction (src/source_recovery.py:326)."* So the answer to "may 387 be stated as a measurement or only as a lower bound" is **neither** — the standing rule is not to cite it at all. The chairman's 1(a) is, in substance, the council's own 63-day-old adopted reading.

### 1.3 `oldest_capture` — the part that is genuinely new, narrowed on vetting

I computed `utcnow() − 45 days` for each of the seven italaw recovery blocks and differenced it against the reported `oldest_capture`:

| run | `from=` floor | `oldest_capture` | delta (days) |
|---|---|---|---|
| 2026-09-14 | 2026-07-31 | 2026-07-31 | **0** |
| 2026-09-21 | 2026-08-07 | 2026-08-10 | 3 |
| 2026-09-28 | 2026-08-14 | 2026-08-14 | **0** |
| 2026-10-12 | 2026-08-28 | 2026-08-28 | **0** |
| 2026-10-19 | 2026-09-04 | 2026-09-06 | 2 |
| 2026-12-01 | 2026-10-17 | 2026-10-18 | 1 |
| 2026-12-15 | 2026-10-31 | 2026-10-31 | **0** |

**[CORRECTED on vetting 1215-C2 — assumption stated, finding narrowed and its base widened; see `2026-12-15-analyst-vetting.md` §1215-C2.]** **The table above computes every delta from `lookback_days = 45` read at TODAY's tree, on a clone whose `git log` for `src/source_recovery.py` returns one commit creating the file from `/dev/null`** — so the constant is assumed, not dated. It is however **validated by the data**: a capture older than the `from=` floor cannot be returned, so a negative delta falsifies the constant, and across all **twelve** recovery blocks on record (three sources, seven run dates) there are **zero** negative deltas; a sweep of every lookback from 20 to 90 shows 45 is the **smallest** value with no impossible delta (44 → 6, 40 → 10, 30 → 12) and the **unique maximiser** of exact zeros (45 → 6, next best 44 → 2). **`oldest_capture` is bounded below by the query's own `from=` floor and hugs it** — exactly on it in 6 of 12 blocks, median 0.5 days above, **maximum 11** (`iisd_itn`, 2026-09-28) — in the unsaturated regime as much as the saturated one. It is therefore a measurement of **the window the query asked for**, not of how far back the Archive's holdings run. *"A readout of `utcnow() − lookback_days`"*, as the memo first put it, is too strong and is withdrawn. Truncation does not degrade it: **it was already degenerate before truncation.** What it can support is "captures existed on the window's floor day for this prefix". What it cannot support is any statement about the Archive's depth, about any page not fetched, or about the age of anything other than the twelve read (`capture_age_days_max`/`_median` are on the FETCHED basis, pinned deliberately by `test_oldest_capture_is_eligible_basis_while_ages_are_fetched` and already recorded at `insights.jsonl:205`).

### 1.4 Was the chairman right to stop at CDX row ordering? YES — and here is the consequence he did not name

He was right. Nothing in the artifacts fixes whether `limit` applies before or after `collapse=urlkey`, nor the server's row order. I can narrow the field slightly and will state the assumption that costs: in every saturated run the returned slice spans **both** the window floor **and** a capture one to two days before the run (`newest_capture 20261214132522` for a 12-15 run), which is hard to produce by truncating a timestamp-ordered list from either end **unless** italaw's captures are extremely front- or back-loaded within the window — and the artifacts cannot test that. So the live possibility is an ordering that is **recency-blind** (urlkey/SURT order over the path, which for `/cases/<n>` is lexicographic over digits). That *supports* his refusal rather than overturning it.

**The consequence.** If the ordering is lexicographic, then (i) the log line at `:329-331`, *"fetching the %d most recently archived (the rest wait for a later run)"*, is true only **within the returned slice**, and (ii) the docstring's *"deferred to a later run (seen-state carries them), not lost"* fails for the sub-population beyond the ceiling, because nothing ever enumerates those URLs for seen-state to carry. **Whether `omitted_by_cap`'s documented meaning holds at all turns on the ordering question** — that is what the chairman stopped one step short of, and it is the reason the question is worth an operator read rather than a shrug.

GAP-UNRESOLVED: italaw-cdx-eligible-count-saturated-at-request-limit — whether italaw's eligible count 398/398/399/399 measures the Archive's offer or the limit=400 request ceiling; undecidable from this council's instruments, now four observations and 64 days old (slug first emitted 2026-10-13; this is its second emission).

---

## 2. TASK 1(b) — the recovery guard. **The code settles it, in the direction the chairman could not assert**

### 2.1 The guard fired. Here is the chain, with every pinpoint

1. The guard is at `src/main.py:489-491`: `if (entry["count"] == 0 and str(entry.get("status", "")).startswith("NOT-READ") and source_recovery.is_recoverable(entry["name"]))`.
2. The `DEGRADED` rewrite is **not** in the fetch loop. It happens at `src/main.py:592`, `stats["health_warnings"] = source_health.record_run(stats["source_health"], ...)`, which mutates the entries in place and assigns the string at `src/source_health.py:411`, `sh["status"] = f"DEGRADED ({streak} zero runs)"`. **That is 101 lines after the guard.** So at the moment the guard tested `entry["status"]`, no `DEGRADED` string existed.
3. What *was* there? `src/source_health.py:79` sets `_EXEMPT_STATUSES = {"DISABLED", "FAILED"}` and `:388` skips them, documented at `:380-381` as *"Statuses that already explain the zero (DISABLED, FAILED) are left alone."* The artifact's status **is** `DEGRADED (11 zero runs)`, so the pre-rewrite status was **neither FAILED nor DISABLED** — which excludes the one branch (`if failed: status = "FAILED"`, `src/main.py:442`) that would have defeated the guard.
4. `reached` is the only remaining escape: `reached = any(o["outcome"] == "ok" for o in outcomes)` (`:432`). `UnctadIsdsSource.fetch` issues **exactly one** HTTP request — `soup = fetch_html(BASE_URL)` (`src/sources/unctad_isds.py:43`), and `fetch_html` is one `polite_get` (`src/sources/base.py:371`) — against `BASE_URL = "https://investmentpolicy.unctad.org/investment-dispute-settlement"` (`:29`), which is **byte-identical** to the URL in the artifact's single refusal row. `base.reset_fetch_log()` runs per source at `src/main.py:419`, and `polite_get` records *"Every outcome — including success"*, so a successful request would have been logged. `refusal_count: 1` with `count: 0` therefore means one logged outcome, refused. **`reached` was False.**
5. Hence the status at guard time was `NOT-READ (403)` (`src/main.py:451`), all three conjuncts held, `is_recoverable("unctad_isds")` is True (`SPECS` carries it at `src/source_recovery.py:105`), **and the recovery ran.**

**RULING: the chairman's narrowed claim is NOT the strongest form available. The code settles the sub-question he left open.** `state/source_health.json` corroborates independently by a different route: `unctad_isds.last_nonzero` is `"2026-09-21"` — the last run on which the guard both fired and returned items — with `zero_streak: 11`.

### 2.2 The blind spot restated at its real shape — five paths, not two

Because every telemetry write sits inside `if recovered:` (`src/main.py:503-519`), `meta.json` cannot distinguish:

1. CDX unreachable after all three attempts (`_cdx_get` → None → `return [], RecoveryReport()`);
2. CDX returned non-JSON (`except ValueError` → same);
3. CDX returned rows but **none** matched `path_regex` → `eligible 0`;
4. snapshots were attempted and **all** dropped — refused, or a title in `_GENERIC_TITLES` (`_snapshot_item` → None);
5. the call raised and was caught at `src/main.py:495-497`.

Each has a different remedy — a rate-limit problem, a CDX-contract problem, a selector problem, a title-boilerplate problem, a code bug — and **`meta.json` names none of them.** `src/source_recovery.py` logs (1) and (2) distinctly at `logger.warning`, but **no run log is a committed artifact in this tree**, so the discrimination exists only in a CI job's scrollback. *That* is the artifact finding, and it is sharper and more actionable than "cannot distinguish fired from not-fired".

### 2.3 The one explanation the council already holds does not fit, and that matters

`analytics/insights.jsonl:275` (2026-10-13) established *"A PER-RUN ARCHIVE.ORG SNAPSHOT BUDGET … IT SATURATES AT ABOUT SEVENTEEN, AND IT IS ALLOCATED IN SOURCE ORDER"*, with reading-order item (1): *"does every NOT-READ recoverable source have a recovery block — no block is a starved recovery, not a quiet Archive"*. On 12-15 `italaw` sits at index 3 and `unctad_isds` at index 6 of `source_health`, so italaw drew first: 1 CDX call + 12 snapshots.

**But the September precedent points the other way.** On **2026-09-14** and **2026-09-21**, in the *same* source order, italaw also fetched exactly **12** first — and `unctad_isds` still returned a recovery block with `fetched 5` (`eligible 44` and `40`). On 09-14 `iisd_itn` additionally RETURNED 17 items without touching the Archive, so the archive draw those days was the same 12 + 5 = 17 the ledger named as the saturation point. **On 12-15 italaw was the only archive draw at all, so there was *more* headroom, not less.** Same leading consumption, more headroom, and this time no block. The budget explanation therefore does not reach 12-15, and I decline to substitute it.

**What I do NOT claim.** Not that recovery is broken. Not that `unctad_isds` is reachable or unreachable. **And nothing whatever about what `investmentpolicy.unctad.org` holds** — `STATE_OF_THE_ANSWER.md` §IV.2's register-untested gap is untouched by this and is not advanced one inch by it. This is a diagnostic finding about a telemetry surface on a primary register, and the distinction is the whole point.

GAP-UNRESOLVED: a-starved-recovery-is-indistinguishable-from-an-empty-archive-in-meta-json — an empty recovery writes nothing, so five distinct failure paths share one artifact signature; established today that the guard DID fire for unctad_isds on 2026-12-15 (slug first emitted 2026-10-13; second emission).

---

## 3. TASK 2 — **the twelve ARE identifiable by name, and their recorded screen values are fully retrievable**

**[CORRECTED on vetting 1215-C5 — heading narrowed from *"the audit is not only possible, it is already done"*; see `2026-12-15-analyst-vetting.md` §1215-C5.]** Three things must be kept apart, and the original heading did not keep them apart: (1) **done** — the twelve are named and every value the pipeline recorded about each is retrieved and joined, 12 of 12; (2) **not possible here** — auditing whether the screen was *right*, which needs the pages, and they are unread; (3) **not possible from the artifact set at all** — auditing *how* the decision was reached, which needs `relevance_score`, recorded nowhere (see §3.2).

### 3.1 The answer the brief did not expect

`state/seen.json` carries, under `sources.italaw`, **exactly twelve** entries stamped `"at": "2026-12-15T10:30:31.878416+00:00"` with `"run": "2026-12-15"` and `"outcome": "ok"`, and their keys are the plaintext canonical origin URLs:

```
https://www.italaw.com/cases/3198        https://www.italaw.com/cases/documents/11543
https://www.italaw.com/cases/9591        https://www.italaw.com/cases/documents/13265
https://www.italaw.com/cases/11696       https://www.italaw.com/cases/documents/13266
https://www.italaw.com/cases/30324       https://www.italaw.com/cases/documents/13267
https://www.italaw.com/cases/31723       https://www.italaw.com/cases/documents/13268
https://www.italaw.com/cases/34623
https://www.italaw.com/cases/36685
```

Twelve matches `source_health.italaw.count` **and** `per_source.italaw`, which are different quantities (`len(items)` at `src/main.py:465` versus `len(fresh_rec)` at `:513`) — their agreement means all twelve were unseen and none was reserved.

**And every one carries a full per-candidate screen record.** `analytics/candidate_telemetry.jsonl` holds 12 rows at `run_date: "2026-12-15"`, `source: "italaw"`; I hashed the twelve plaintext URLs and matched `url_hash` **12 of 12**, each row's `candidate_id` being `italaw:` + the first sixteen hex. `analytics/tail_audit.jsonl` adds one row, `italaw:8e7f72a64e9d11d1`, which resolves to `https://www.italaw.com/cases/documents/13268`. All three files are tracked.

**The identification METHOD is banked prior art and I credit it rather than re-file it**: `analytics/insights.jsonl:271` (2026-10-13) established that *"url_hash IS THE SHA-256 OF THE CANDIDATE URL AND candidate_id IS THE SOURCE NAME JOINED TO THAT HASH'S FIRST SIXTEEN HEX CHARACTERS"* and resolved 35 of 35 rows of an earlier run this way; `:291` (2026-10-20) applied it to one page and says so expressly. **What is new today is the particular, not the mechanism**, and I say so plainly.

### 3.2 What the twelve's own screen record says

Across all twelve: `lexical.hits == []` and `lexical.per_ring_subtotal == {}` — **zero lexical signal on every one**, so the entire screen rested on semantic triage, which ran on all twelve (`triage.ran: true`, `basis: "semantic:claude-haiku-4-5-20251001"`, `outcome: "ok"`). `triage.strengths.ip_as_investment` reads **`"absent"` on all twelve.** The non-absent readings are: ring 2 `weak` on `/cases/30324`, `/cases/31723`, `/cases/34623`; ring 3 `weak` on `/cases/9591`, `/cases/documents/13265`, `/cases/documents/13266`; and ring 3 **`strong`** on `/cases/documents/11543` and `/cases/documents/13267`.

**[CORRECTED on vetting 1215-C4 — the determinacy claim is WITHDRAWN IN FULL; see `2026-12-15-analyst-vetting.md` §1215-C4.]** I wrote that `ip_as_investment: absent` on twelve of twelve made *"0 surfaced" a determinate consequence of the recorded ring-1 nulls, not a threshold near-miss*. **It does not, and I had not read the gate.** `src/main.py:1101-1102` sets `below_floor` when `match.relevance_score < config.RELEVANCE_FLOOR`, and `src/config.py:28` sets **`RELEVANCE_FLOOR = 25`** — the 40 in the README is `cfg.threshold` (`src/main.py:1083`), so **the recorded reason is a statement about 25, not 40**, and the warning I give in the next paragraph named the wrong number for the gate it was guarding. `src/triage.py:223` is decisive against me in the pipeline's own words: *"Deliberately NOT `relevance_score`. The score applies combination rules, caps and a negative-signal penalty, all of which exist to decide publication."* **And `relevance_score` occurs ZERO times in `analytics/candidate_telemetry.jsonl`** (positive control, same invocation: `"triage"` → 653) — the quantity the gate compared is **absent from the artifact set**. What may be stated is only the two separate recorded facts: `surfacing.reason` is `"below_floor"` on all twelve, and `triage.strengths.ip_as_investment` is `"absent"` on all twelve. The memo welded them into an entailment that nothing supports. This is an **instance** of findings the ledger already holds (`insights.jsonl:286`, `:287`, `:335` on ring-1 and ring-3 behaviour), applied to today's twelve; it is not offered as new.

**Two things I must not do with it, and do not.** `triage.semantic_rank` is **not** a relevance score on the 40 floor's scale — `src/triage.py:192` defines it as `ip * 16 + max(jrm, ja) * 4 + min(jrm, ja)`, *"A single integer in [0, 63] ordering candidates by triage strength"*, an enrichment-budget sort key. The values 0/4/12 observed here are **not** comparable to `threshold 40`, and I will not let that comparison be made. And I infer **nothing** about what any of the twelve pages contains: `access.title_sha256` and `body_sha256` are one-way, `published` is empty on the italaw rows, and `www.italaw.com` is under a standing fetch prohibition. **The twelve are identified as URLs; what they are remains unestablished.**

### 3.3 The 10-13 divergence recurred, on eight of the twelve, two at STRONG

`verdict_v2` on all twelve records every ring `"strength": "absent"`, `"semantic_credited": "absent"`, `"basis": "lexical"`, with `lane: "REJECTED_CLASSIFICATION"`, `lane_reason: "three_rings_absent_on_read_body"`, `public_label: "Off-theme on a body we read"`, `v2_basis: "lexical_only"`, `mode: "shadow"`. **This is prior art** — `insights.jsonl:274` (2026-10-13) and `:287` (2026-10-17) record it in full, including the shadow-mode limitation and the proposal that the label be conditioned on `v2_call.called`.

What I add is the measurement, run with a positive control in the same invocation. Over the 653 rows of `analytics/candidate_telemetry.jsonl`: rows carrying `lane_reason: "three_rings_absent_on_read_body"` **and** a non-absent `triage.strengths` value number **44**, across 10 run dates (italaw 28, iisd_itn 12, pca_press 4), of which **3 carry a STRONG ring — one on 2026-10-12 and TWO today.** **The control fires:** where `v2_basis == "semantic:claude-haiku-4-5-20251001"` (42 rows, the v2 call actually made) `semantic_credited` is non-absent on **39**; where `v2_basis == "lexical_only"` (611 rows) it is non-absent on **0 of 611**, including the 173 rows whose triage recorded a non-absent ring. So the predicate is not vacuous and the field is not dead everywhere. **Still shadow, still no predicate affected, still not an accuracy claim** — and the two STRONG carriers today are named above where the 10-13 instance's path was named but its content could not be reached either.

### 3.4 What would have to carry what, for the audit to be *easy*

It already is possible. What is missing is only that **no artifact in the digest directory names any of it**: `digests/2026-12-15_ISDS-Thematic-Watch/` holds `README.md`, `index.html` and `meta.json`, no `articles/`, and the single occurrence of "italaw" in `index.html` is a source-name label. The audit requires joining three files outside the digest. One line in `meta.json`'s `recovery` block — the fetched URLs, already in `to_fetch` — would remove the join. **[CORRECTED on vetting 1215-C4: that is not sufficient. The decisive missing field is `relevance_score`, which appears nowhere in `analytics/candidate_telemetry.jsonl`; the URL line removes a join, it does not make the surfacing decision auditable.]** Both are observations, not proposals to build.

GAP-UNRESOLVED: italaw-cases-documents-11543-13267-identity-unread — the two 2026-12-15 italaw pages whose semantic triage recorded jurisdictional_admissibility STRONG; URLs established, matters and titles unestablished, every council route barred (origin fetch prohibition; both direct instruments dead; web.archive.org absent from relay ALLOWED_HOSTS).

---

## 4. The ALLOWED_HOSTS question — **already ruled, 54 days ago, and I will not re-file it**

**Ruling: the standing `www.italaw.com` fetch prohibition does NOT reach an Internet-Archive snapshot of the same page — and this is prior art, not my finding.** `analytics/insights.jsonl:294` (2026-10-22): *"an archived capture is not the live host, so a capture row would not breach a standing prohibition aimed at a live host's refusal behaviour."*

The reasoning, shown as asked. The prohibition is **host-scoped and aimed at a refusal behaviour**, not at content identity. Two facts fix that reading rather than merely suggest it. First, `scripts/fetch_relay.py:48-52` lists `italaw.com` and `www.italaw.com` *inside* `ALLOWED_HOSTS` — so the prohibition is a **council rule layered over a permissive host list**, which only makes sense as a rule about *our* conduct toward *that origin*. Second, and decisively, **the pipeline has read italaw case pages through `web.archive.org` on seven runs on this record**, and the council has never treated one of those reads as a breach: it has published them in digests, marked them seen, and built four separate insights on them (`:270`, `:274`, `:275`, `:294`). A content-identity reading would make the council's own weekly conduct a standing violation. `src/source_recovery.py`'s header says it directly — *"web.archive.org is a distinct domain from the walled origin"*.

**Three boundaries, because the answer is narrow.** (i) "Not prohibited" is **not** "available": `web.archive.org` is absent from `ALLOWED_HOSTS`, so the relay cannot reach it, and that is an operator host-list question that this ruling does not touch and I propose nothing on. (ii) The reads the council has blessed are **mediated** — `polite_get`, robots, per-domain rate limit, a 12-item cap, capture timestamps disclosed; a relay read would carry none of those. If the host list is ever extended, the distinction worth preserving is **mediated vs. unmediated**, not origin vs. archive. (iii) One narrow advance on `:294`, which closed with *"NOBODY HAS ESTABLISHED THAT A CAPTURE OF ANY URL THIS COUNCIL WANTS EXISTS IN ANY WINDOW"*: for the `italaw.com/cases` **prefix** specifically, today's block establishes that captures exist in a 45-day window (`eligible 399`, `newest_capture 20261214132522`). That says nothing about any *particular* wanted URL, which is what `:294` was about.

---

## 5. TASK 3 — two fired, two handed back, screened before firing

Full parameters, screens and row sets: `analytics/search-results/2026-12-15.json`. Summary only here.

- **Handed back (SCREEN-A):** the monitored-author string `"Anthea Roberts EJIL:Talk December 2026"`, held and fired on **2026-12-11, 2026-12-13 and 2026-12-14**, each NULL. A fourth byte-identical firing one day after the third cannot detect what the third could not. **This departs from the letter of `prompts/research_analyst.txt`**, which mandates the check each session; I take the departure on this brief's express instruction and record it so the operator can overrule it. Nothing is asserted about her author page or about `ejiltalk.org`.
- **Handed back (SCREEN-B):** a TRIPS Art. 39(3) rigid-designator arm — my strongest candidate. The screen killed it: `analytics/search-results/2026-10-06.json` call `Q-1006-2` already fired that arm, self-described as *"REFUTATION ATTEMPT on the central negative - TRIPS art.39 vocabulary"*, with a pre-registered null licence. A `39(3)` variant is duplication by another name. **The screen ran before the slot was spent, not after.**
- **Fired (Q1), falsifying:** `CIRDI arbitrage investissement "secret des affaires" OR "données d'essais cliniques" investissement protégé compétence du tribunal`. **NULL at the central negative.** No returned row title names any matter in which trade secrets or clinical-trial data are the pleaded covered investment. Per `insights.jsonl:234` this is the **expected** result, is **not a finding**, and **raises Section II by nothing.** Engine synthesis REFUSED IN FULL.
- **Fired (Q2), known-positive control on the same partition:** `"Eli Lilly" Canada ALENA arbitrage investissement brevet sentence arbitrale`. **OBSERVATION, n = 1 — NOT a PASS. [CORRECTED on vetting 1215-C3; see `2026-12-15-analyst-vetting.md` §1215-C3.]** `STATE_OF_THE_ANSWER.md:2142` binds: *"single firings produce OBSERVATIONS; only pre-registered series produce VERDICTS, with n ≥ 3 fixed and recorded in the artefact before the first firing"*, and `:2164` holds the Spanish arm to exactly *"OBSERVATION, n = 1 per language arm"*. The French arm is not exempt. So Q1's null reads: *not found under one French-language formulation, at title level, on one firing, by an instrument whose responsiveness on that partition has itself been observed once* — **weaker** than an English null of the same shape. The row set carries `icsid.worldbank.org/.../case-detail?CaseNo=UNCT/14/2` and two Global Affairs Canada ALENA/NAFTA Chapter 11 dispute pages whose row titles carry the chapter designator. So Q1's null is interpretable rather than an artefact of an unresponsive partition. Engine synthesis REFUSED IN FULL; this project holds Eli Lilly v Canada as a seed award (`working/one-pagers/eli-lilly-v-canada.md`) and took nothing about it from a search result.

**Why a language partition and not another keyword.** Screened over 29 archive files, each term alone, with positive controls in the same invocation: `CIRDI` 0, `secret des affaires` 0, `essais cliniques` 0, `ALENA` 0, `brevet` 0, `sentence arbitrale` 0 — against `Eli Lilly` 55, `NAFTA` 109, `patent` 189, so the zeros are real. `analytics/insights.jsonl:245` (2026-10-07) is the warrant: *"THE CENTRAL NEGATIVE HAS ONLY EVER BEEN TESTED IN ONE LANGUAGE PARTITION"*, the one Spanish block returning *"A CORPUS THIS PROJECT HAS NEVER SAMPLED"* with 5 of 7 hosts absent from the archive. **Today reproduces that shape on a second partition: 4 of 6 distinct hosts in Q1's return (`t4.oecd.org`, `access.archive-ouverte.unige.ch`, `hal.parisnanterre.fr`, `erudit.org`) are absent from the entire 29-file archive; `www.iisd.org` and `icsid.worldbank.org` are heavily held.** That is a statement about the archive's host coverage, not about any document, none of which was opened.

---

## 6. What I could not do, plainly

No fetch of anything. No relay (zero slots, no request file). The twelve italaw pages are named but **unread**, and I assert nothing about their contents. The CDX row-ordering question is undecidable here and stays open. I did not re-probe either dead instrument and I restate neither refusal as a fact about any source. I did not touch `STATE_OF_THE_ANSWER.md`, `analytics/insights.jsonl` or `state/research_log.json`.

---

## 7. Carrying-span marks for the one proposition I ask to be logged

**P —** On 2026-12-15 the autonomous recovery guard at `src/main.py:489-491` **was reached and did execute** for `unctad_isds`, because the `DEGRADED (N zero runs)` status in that run's `meta.json` is assigned 101 lines later at `src/main.py:592` → `src/source_health.py:411`, and the artifact's own `DEGRADED` label excludes the only pre-rewrite status (`FAILED`) that would have defeated the guard.

**Q —** `src/main.py:489-491`: `"if (entry[\"count\"] == 0 and str(entry.get(\"status\", \"\")).startswith(\"NOT-READ\") and source_recovery.is_recoverable(entry[\"name\"])):"`. `src/main.py:592`: `"stats[\"health_warnings\"] = source_health.record_run("`. `src/source_health.py:411`: `"sh[\"status\"] = f\"DEGRADED ({streak} zero runs)\""`. `src/source_health.py:79`: `"_EXEMPT_STATUSES = {\"DISABLED\", \"FAILED\"}"`, documented at `:380-381` as `"Statuses that already explain the zero (DISABLED, FAILED) are left alone, as are sources not documented active."` `digests/2026-12-15_ISDS-Thematic-Watch/meta.json`, `source_health[6]`: `"status": "DEGRADED (11 zero runs)"`, `"count": 0`, `"refusals": [{"url": "https://investmentpolicy.unctad.org/investment-dispute-settlement", "outcome": "refused", "detail": "403"}]`, `"refusal_count": 1`. `src/sources/unctad_isds.py:43`: `"soup = fetch_html(BASE_URL)"`. `src/sources/base.py:371`: `"resp = polite_get(url)"`.

**D —** Documents: `src/main.py`, `src/source_health.py`, `src/source_recovery.py`, `src/sources/unctad_isds.py`, `src/sources/base.py`, `digests/2026-12-15_ISDS-Thematic-Watch/meta.json`, `state/source_health.json`, all at working tree `04df31e`, read 2026-12-15. **What the dispute was about:** whether `meta.json` can distinguish a recovery that never fired from one that fired and returned nothing. **Stage cited:** the committed source of the run that produced the 2026-12-15 digest, plus that digest's own artifact. **Outcome on the point cited:** the code **settles** the ordering and the status, so the guard fired; the artifact still cannot distinguish **five** empty-recovery paths, which is the surviving gap. **Finality:** the proposition does not depend on finality; the clone is shallow and no history claim is made.

**V —** checked 2026-12-15 at the working tree, `git status --short` clean, 135 commits reachable (session-local). **Screened, each term alone, never inside an alternation:** `DEGRADED` — 9 lines in `analytics/insights.jsonl` and present in `src/source_health.py:411`, the assignment that is the source of Q; `_EXEMPT_STATUSES` — 4 lines in `insights.jsonl`, discussing the earlier probe-override/exemption question and **not** the guard's ordering; `record_run` — **0** in `insights.jsonl`, which is the rigid designator for this proposition and the reason the proposition is new; `NOT-READ` — 10 lines in `insights.jsonl`, concerning the status string's meaning for source-health reading, **not** its position relative to the recovery guard; `source_recovery` — 6 lines, the 2026-09-22 and 2026-10-13 recovery-telemetry entries, which are the prior art I credit in §1.2 and §2.3 and not the source of Q; `the guard fired` / `guard was never reached` / `empty recovery` — **0** each. **Positive control fired through the same predicate in the same invocation:** `italaw` 51, `source_health` 10, so the zeros are real zeros. **Rigid designator present:** `record_run` and `_EXEMPT_STATUSES` are function/constant names the field cannot paraphrase away. **Exit taken:** none — the span carries the proposition.

**Rejects (screened, not used):** `analytics/insights.jsonl:270` and `:275` (2026-10-13) — governing prior art on the CDX ceiling and on `omitted_by_cap`; credited in §1.2, **not** re-filed. `:274` and `:287` — governing prior art on the `verdict_v2`/`triage` divergence; credited in §3.3, **not** re-filed. `:271` and `:291` — governing prior art on the `url_hash` identification method; credited in §3.1, **not** re-filed. `:294` — governing prior art on the archive-snapshot/prohibition scope; credited in §4, **not** re-filed. `:205` — the ages-vs-timestamps basis divergence; a different proposition from §1.3's floor result, and not re-asserted. `:245` — the language-partition finding; §5 extends it, and the extension is the second insight proposed below, filed as an extension and not as a discovery.

---

## 8. Insights proposed: TWO. Everything else today is prior art and I say so rather than pad the ledger

1. **The recovery guard's position relative to the `DEGRADED` rewrite settles that it fired, and the blind spot is five-way, not two-way** (§2). Rigid designator `record_run`, zero prior occurrences.
2. **`oldest_capture` is a readout of the `from=` window floor and never was a measurement of the Archive's depth** — 0–3 days above `utcnow() − 45d` in all seven italaw recovery blocks, in both the unsaturated and the saturated regime (§1.3). Screen: `lookback_days` **0** occurrences in `insights.jsonl`; `oldest_capture` 2, neither making this point.

A third candidate — the French-partition host-coverage result (§5) — I file as an **extension of `insights.jsonl:245`** and defer to the operator's ledger on whether an extension warrants a line. It is the weakest of the three and I would rather say so than argue it up.

**Not logged, with reasons:** the CDX saturation upgrade (§1.1) — the hypothesis is `:270`'s, I added two observations and an arithmetic refinement to a 63-day-old entry; the twelve's identification (§3.1) — the method is `:271`'s, mine is the particular; the divergence recurrence (§3.3) — `:274`'s finding, mine is the count and the control; the ALLOWED_HOSTS ruling (§4) — `:294`'s, in terms.

```json
{
  "candidate_claims": [
    {
      "claim_text": "In the pipeline that produced the 2026-12-15 digest, the autonomous archive-recovery guard at src/main.py:489-491 executes before the DEGRADED status rewrite, which is assigned 101 lines later via src/main.py:592 calling source_health.record_run and src/source_health.py:411.",
      "source_url": "https://github.com/[repo]/blob/04df31e/src/main.py#L489-L491",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "if (entry[\"count\"] == 0\n                    and str(entry.get(\"status\",\"\")).startswith(\"NOT-READ\")\n                    and source_recovery.is_recoverable(entry[\"name\"])):",
      "supporting_locator": "src/main.py:489-491 (guard) and src/main.py:592 (record_run call), working tree 04df31e"
    },
    {
      "claim_text": "src/source_health.py exempts only the statuses DISABLED and FAILED from the DEGRADED rewrite, so a meta.json entry reading 'DEGRADED (N zero runs)' excludes FAILED as its pre-rewrite status.",
      "source_url": "https://github.com/[repo]/blob/04df31e/src/source_health.py#L79",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "_EXEMPT_STATUSES = {\"DISABLED\", \"FAILED\"}",
      "supporting_locator": "src/source_health.py:79; skip predicate at :388; docstring at :380-381"
    },
    {
      "claim_text": "The unctad_isds fetcher issues exactly one HTTP request per run, to https://investmentpolicy.unctad.org/investment-dispute-settlement, so a single recorded refusal on that URL with count 0 entails that no 'ok' outcome was logged for that source in that run.",
      "source_url": "https://github.com/[repo]/blob/04df31e/src/sources/unctad_isds.py#L43",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "soup = fetch_html(BASE_URL)",
      "supporting_locator": "src/sources/unctad_isds.py:43; BASE_URL at :29; fetch_html = one polite_get at src/sources/base.py:371; per-source reset at src/main.py:419"
    },
    {
      "claim_text": "digests/2026-12-15_ISDS-Thematic-Watch/meta.json records unctad_isds with status 'DEGRADED (11 zero runs)', count 0, one refusal with detail '403', and no recovery block.",
      "source_url": "https://github.com/[repo]/blob/04df31e/digests/2026-12-15_ISDS-Thematic-Watch/meta.json",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "\"name\": \"unctad_isds\",\n   \"status\": \"DEGRADED (11 zero runs)\",\n   \"count\": 0,",
      "supporting_locator": "source_health[6] of digests/2026-12-15_ISDS-Thematic-Watch/meta.json"
    },
    {
      "claim_text": "italaw's reported 'eligible' in digests/*/meta.json recovery blocks reads 68, 74, 73, 398, 398, 399, 399 across the seven runs from 2026-09-14 to 2026-12-15, while the CDX query that produces it carries limit=400, so that eligible is bounded above by 400 by construction and the four most recent observations sit within two of that bound. Whether the attainable maximum is 399 or 400 depends on whether the server counts the urlkey header row against limit, which no artifact in this repository shows; eligible is additionally computed after path_regex filtering and rstrip('/') deduplication, so the map from rows returned to eligible is unobserved.",
      "source_url": "https://github.com/[repo]/blob/04df31e/src/source_recovery.py#L69",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "\"&collapse=urlkey&output=json&from={frm}&limit=400\"",
      "supporting_locator": "src/source_recovery.py:69 (limit), :307 (client-side header strip), :312-320 (path_regex filter and rstrip dedup), :325 (eligible = len(ordered)), and the recovery blocks of digests/2026-{09-14,09-21,09-28,10-12,10-19,12-01,12-15}_ISDS-Thematic-Watch/meta.json. Narrowed on vetting objection 1215-C1, conceded in full."
    },
    {
      "claim_text": "Across all twelve recovery blocks in digests/*/meta.json (three sources, seven run dates), the reported oldest_capture is never earlier than the CDX query's from= floor computed as the run date minus a lookback of 45 days, falls exactly on that floor in 6 of 12 blocks, and lies a median of 0.5 days and a maximum of 11 days above it; a sweep of every integer lookback from 20 to 90 shows 45 is the smallest value producing no earlier-than-floor delta and the unique maximiser of exact-zero deltas.",
      "source_url": "https://github.com/[repo]/blob/04df31e/src/source_recovery.py#L296",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "frm = (now - timedelta(days=spec.lookback_days)).strftime(\"%Y%m%d\")",
      "supporting_locator": "src/source_recovery.py:296 (frm computation); lookback_days default at :95 as read at working tree 04df31e, which this shallow clone cannot date; oldest_capture assignment at :348; the twelve recovery blocks of digests/*/meta.json. Assumption stated and finding narrowed on vetting objection 1215-C2."
    },
    {
      "claim_text": "state/seen.json records exactly twelve italaw entries with run '2026-12-15', outcome 'ok' and timestamp 2026-12-15T10:30:31.878416+00:00, whose plaintext keys are the twelve canonical www.italaw.com case and case-document URLs read from the Internet Archive in that run.",
      "source_url": "https://github.com/[repo]/blob/04df31e/state/seen.json",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "{'at': '2026-12-15T10:30:31.878416+00:00', 'outcome': 'ok', 'run': '2026-12-15'}",
      "supporting_locator": "state/seen.json, sources.italaw, the twelve entries carrying run '2026-12-15'"
    },
    {
      "claim_text": "Each of the twelve 2026-12-15 italaw URLs resolves to exactly one analytics/candidate_telemetry.jsonl row by sha256 of the URL matching url_hash, 12 of 12, with candidate_id equal to 'italaw:' plus the first sixteen hex characters.",
      "source_url": "https://github.com/[repo]/blob/04df31e/analytics/candidate_telemetry.jsonl",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "\"candidate_id\": \"italaw:2fbda46631cc3bae\"",
      "supporting_locator": "analytics/candidate_telemetry.jsonl, the 12 rows at run_date 2026-12-15 / source italaw; method credited to analytics/insights.jsonl:271"
    },
    {
      "claim_text": "On all twelve 2026-12-15 italaw candidates the semantic triage recorded triage.strengths.ip_as_investment as 'absent' and lexical.hits as empty, with triage.ran true and outcome ok; the only non-absent readings are ring 2 weak on three pages and ring 3 weak on three and strong on two.",
      "source_url": "https://github.com/[repo]/blob/04df31e/analytics/candidate_telemetry.jsonl",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "\"strengths\": {\"ip_as_investment\": \"absent\", \"judicial_or_regulatory_measure\": \"absent\", \"jurisdictional_admissibility\": \"strong\"}",
      "supporting_locator": "analytics/candidate_telemetry.jsonl, rows italaw:4bfc789ee1b9c5cb and italaw:fab7f9614c163aa2 (strong), run_date 2026-12-15"
    },
    {
      "claim_text": "triage.semantic_rank is an ordering key in [0,63] defined as ip*16 + max(jrm,ja)*4 + min(jrm,ja), not a relevance score comparable to the digest's threshold of 40.",
      "source_url": "https://github.com/[repo]/blob/04df31e/src/triage.py#L192",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "A single integer in [0, 63] ordering candidates by triage strength.",
      "supporting_locator": "src/triage.py:192-196, docstring of semantic_rank"
    },
    {
      "claim_text": "Over the 653 rows of analytics/candidate_telemetry.jsonl, 44 carry verdict_v2.lane_reason 'three_rings_absent_on_read_body' together with a non-absent triage.strengths value, all 44 at v2_basis 'lexical_only' and mode 'shadow'; verdict_v2 semantic_credited is non-absent on 0 of the 611 lexical_only rows and on 39 of the 42 rows where the v2 call actually ran.",
      "source_url": "https://github.com/[repo]/blob/04df31e/analytics/candidate_telemetry.jsonl",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "\"v2_basis\": \"lexical_only\"",
      "supporting_locator": "analytics/candidate_telemetry.jsonl, full file at working tree 04df31e; phenomenon is prior art at analytics/insights.jsonl:274 and :287"
    },
    {
      "claim_text": "scripts/fetch_relay.py's ALLOWED_HOSTS includes italaw.com and www.italaw.com but not web.archive.org, so the relay cannot reach an Internet Archive snapshot of an italaw page irrespective of any council prohibition.",
      "source_url": "https://github.com/[repo]/blob/04df31e/scripts/fetch_relay.py#L48",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "ALLOWED_HOSTS = {\n    \"icsid.worldbank.org\",\n    \"icsidfiles.worldbank.org\",\n    \"www.italaw.com\",\n    \"italaw.com\",",
      "supporting_locator": "scripts/fetch_relay.py:48-69; host check at :111-112"
    },
    {
      "claim_text": "A French-language search of the central negative, run 2026-12-15 with the rigid designator CIRDI, returned no row title naming any matter in which trade secrets, undisclosed test data or clinical-trial data are the pleaded covered investment; four of the six distinct hosts returned are absent from the whole of analytics/search-results/.",
      "source_url": "https://www.iisd.org/itn/fr/news/",
      "access_status": "unavailable",
      "source_authority": "unknown",
      "claim_type": "lead",
      "assertion_status": "lead",
      "supporting_quote": null,
      "supporting_locator": "analytics/search-results/2026-12-15.json, call Q1; no body was opened on any row; per analytics/insights.jsonl:234 this null supports nothing"
    }
  ]
}
```
