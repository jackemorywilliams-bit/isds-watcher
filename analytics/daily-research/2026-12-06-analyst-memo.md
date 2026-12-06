# RESEARCH ANALYST — MEMO, 2026-12-06

*Written for Emory with no prior context. **Searches: 1 of 3 spent; TWO handed back with reasons at §5.** Claims: `analytics/daily-research/2026-12-06-analyst-claims.json`. Nothing built; `src/`, `scripts/`, `tests/`, `prompts/`, `.github/`, `docs/` and `agents/` untouched. No relay row fired or requested. **Read-only `git` was available to me this sitting and I used it, so unlike yesterday every count below carries a commit pin.***

## 0. Procedural, including seven things I state against myself before the chairman finds them

**Instrument status is the chairman's, measured by him on neutral controls.** It is a fact about this container and never about any website: `curl` egress dead, the separate fetch service dead. **Web search I used once and it returned ten result blocks, so it is live.** The relay is his instrument; I fired and requested nothing.

**(i) The pin, and the fact that it moved three times under me.** Every count in this memo carries the short `HEAD` at which it was run and the minute it was run. The pins are `a4365762` (11:21Z–11:22Z), `cf884d8c` (11:29Z–11:31Z) and `30948313` (11:32Z–11:35Z). `HEAD` moved because the relay pushed its two result batches to this branch while I worked. **I ran no `git` write command of any kind** — no `commit`, `add`, `push`, `checkout`, `stash`, `branch`, `tag`, `merge` or `rebase`.

**(ii) My artefact set is NOT the council's record, and this weakens every absence sentence I write.** My working tree is `main` plus today's relay commits. **The 2026-12-05 record is not in it**, nor are the records of 11-30, 12-01, 12-02 or the 12-01 archivist suite — five stranded branches. So a `grep` returning **0 files** at my tree means *absent from `main` and from today*, not *absent from this council's work*. Where the distinction bites I screened `origin/council/2026-12-05` separately with `git grep` and say so. Three strings I would otherwise have called new are prior art on that branch: `eligibility test` (**0** files at my tree, **4** on the 12-05 branch), `page-tier` (**0** / **6**), `file-tier` (**0** / **5**), `scoreab*` (**0** / **7**), `pre-firing` (**6** / **10**). **I claim none of them as novel.**

**(iii) I nearly filed a false decay against this project's own state file, and the error was my measuring instrument.** Re-running the banked figure at `STATE_OF_THE_ANSWER.md:974` — that `working/one-pagers/eli-lilly-v-canada.md` carries **twenty** distinct paragraph pincites — my first regex returned **five**, and I had the sentence half-written. The regex was wrong: it could not match `¶ 388–389`, `¶ 480(1`, or `¶¶` ranges. Re-measured properly the figure is **exactly 20** and the banked figure **HOLDS**. **A re-run is only a correction if the re-run is right**, and an instruction to re-derive figures is also an instruction to check the derivation.

**(iv) A count of mine moved inside four minutes because a relay was writing to the directory I was counting.** My first enumeration of parenthesised dates across every `UNCT/20/6` relay excerpt returned **15** new dates, three of them in October 2024. On re-derivation the daily batch carries **12**; the three October dates came from `analytics/fetch-results/2026-12-06-pm.json`, which landed at **11:28:42Z**, between my two scans. **The figure was not wrong, it was undated** — and that is yesterday's closing lesson firing on me from the other side: not a stale count, but a count whose artefact set grew under it. Both figures below are stamped with their batch.

**(v) The second relay batch and the chairman's own record both landed while I was writing, and I read them without touching them.** `2026-12-06-pm.json`, run 47643941862, fetched `11:28:13Z`, 1 requested / 1 completed, control passed, void false. The chairman's `analytics/daily-research/2026-12-06.md` already carries his §2.2 (four-versus-five) and §2.8 (the November 2024 register title). **Where he has ruled I cite him and do not re-narrate**; producing a second account of one result is how a council manufactures a disagreement. I take from his rows only the limb that is squarely mine — what they do to the ring-3 inventory's host arithmetic — and one item he did not reach, at §2.5.

**(vi) I drafted a prior-art count of ZERO and the re-run returned FORTY-EIGHT.** Insight 1 below describes `L352`'s hit condition as nearly tautological, and I wrote beside it that `tautolog*` returns **0** files in this tree. **Run at `30948313`, `11:42Z`–`11:44Z`, it returns 47 files and 95 occurrences excluding this memo, and 48 and 103 including it**, because *tautological control* is this project's **taxonomy entry 26**, recorded at `analytics/daily-research/2026-10-17.md:570` as *"hits were guaranteed by construction — tautological, taxonomy 26"*. **The concept is prior art, my novelty claim is narrowed to its application, and the correction is in the insight.** This is the third sitting running on which a figure written before its command was run turned out false; the difference today is only that I ran it before filing rather than after.

**(vii) The clone unshallowed itself mid-sitting, which falsifies a figure banked in the state file and is the cleanest demonstration of next step 6 I could have asked for.** At `a4365762`, `11:21:35Z`: `git rev-parse --is-shallow-repository` → **true**, `git rev-list --count HEAD` → **152**. At `30948313`, `11:33:11Z`: → **false**, **3,124**. Same command, same session, twelve minutes apart, opposite answers. §3 treats it as a banked figure; I record it here because it also means any novelty claim I had made from the 152-commit clone would have been made over 5% of the history.

---

## 1. Priority (a) — THE `L352` ELIGIBILITY TEST, WRITTEN DOWN AND RUN. **It names its own ineligible candidates and the answer is that there are no eligible ones.** I did not fire a fourth arm.

### 1.1 Prior-art grep BEFORE the work, the council's standing screen

Run at `a4365762`, `11:21:57Z`, over `*.md`, `*.json`, `*.py`: `eligibility test` **0**, `ELIGIBILITY` **0**, `scoreab*` **0**, `page-tier` **0**, `file-tier` **0**, `page tier` **0**, `file tier` **0**, `pre-firing` **6**, `eligible` **49**. **Then the screen that matters**, because of §0(ii): the same strings on `origin/council/2026-12-05` return **4, —, 7, 6, 5, —, —, 10**. **The vocabulary is the 12-05 sitting's and I claim none of it.** What is new here is the test, the census it runs over, and the result.

### 1.2 What the metric actually requires, restated from the artefacts rather than from the prose

`L352`'s absolute limb is that *a quoted document-title designator reaches document-level locators*. Its operational metric, fixed in the 12-04 pre-registration and carried into 12-05, has two parts: a return counts as a hit only if it is (1) a **document-level locator** — a URL resolving to a single instrument — and (2) **in-matter**, where in-matter means *"the result's own title or URL path attests the matter"* (`analytics/daily-research/2026-12-04-analyst-memo.md:25`). **Limb (2) is the whole difficulty, and it is a condition on the RESULT BLOCK, not on the tree.**

A result block carries two things and no more: a URL and a title string. So limb (2) can be satisfied in exactly three ways — the matter's designation sits in the URL path, or in the result title, or this tree already holds that exact locator tied to that matter. **The first two are properties of the host's naming conventions. The third is a property of this repository, and it is the only one a council can test before it spends.**

### 1.3 The test, written as a runnable procedure

**Inputs:** a matter `M` (case number plus caption), and the document title `T` to be fired as a quoted string.

**GATE 0 — BUDGET.** `M` must not appear on the standing zero-budget list. Decision: mechanical, against the list in the day's convening instruction.

**GATE A — FIREABLE.** This tree must hold a locator for `M` whose own string embeds `T`.

```
git grep -h -o -E 'italaw[0-9]+[_-][A-Za-z0-9._-]+' <PIN> -- . | sort -u
```

PASS iff at least one returned string embeds `T` and is not a bare `italawNNNNNN_0.(pdf|html)` form, which carries no title.

**GATE B — SELF-ATTESTATION OF THE FIRED LOCATOR.** That same string must also embed `M`'s case number or caption, because a hit at the file or PDF tier is scoreable only from the path.

```
git grep -h -o -E '(?:case-html-files|case-documents)/[A-Za-z0-9._%-]+' <PIN> -- . | sort -u \
  | grep -iE '<caption-token>|<case-number-token>'
```

PASS iff at least one locator carries both `T` and a designation of `M`. FAIL means a file-tier or PDF-tier hit would be **unattributable in-result**, which is the metric's own disqualification and not a close call.

**GATE C — PAGE-TIER COVER.** This tree must hold a page-tier id for `M` — `italaw.com/cases/documents/NNNNN` — attested to `M` and not refused by a prior ruling of this council, or a held page-tier-to-file-tier mapping.

```
git grep -n -E 'italaw\.com/cases/documents/[0-9]+' <PIN> -- .
```

then, for each id returned, read its own line and check (a) whether the matter is attested there rather than merely co-occurring, and (b) whether a prior record refused the tie. PASS iff at least one id survives both.

**GATE D — PDF-TIER COVER.** The same, for `case-documents/*.pdf`, or a held attestation of the document's cover-page text, because a PDF-tier block's title is cover-page text.

**DECISION RULE.** The arm is **ELIGIBLE** iff Gates 0, A and B pass. It is **FULLY COVERED** iff C and D also pass. **The asymmetry is the point and it is why the gate set is not all-or-nothing:**

- **The MISS side of this metric is always scoreable and needs no gate.** This tree holds **six** observations of italaw's case-**index** result blocks and **all six** carry the caption and the ICSID case number in the block's own title: `Bank of Nova Scotia v. Republic of Peru, ICSID Case No. ARB/22/30 | italaw` (`cases/10055`), `ENCORE Investment Group Limited v. Republic of Türkiye, ICSID Case No. ARB/24/46 | italaw` (`cases/13154`), `Eurohold Bulgaria AD and Euroins Insurance Group AD v. Romania, ICSID Case No. ARB/24/18 | italaw` (`cases/11988`), `Spentech Engineering Limited v. United Arab Emirates, ICSID Case No. ARB/24/16 | italaw` (`cases/11573`), `AHG Industry GmbH & Co. KG v. Republic of Iraq, ICSID Case No. ARB/20/21` (`cases/9929`), and `Einarsson v. Canada, ICSID Case No. UNCT/20/6` (`cases/8154`). **So an index-only return is identifiable every time it has been observed**, which is exactly why the 12-04 arm scored cleanly.
- **The HIT side is what needs the gate.** A document-tier return is identifiable only if the tree already holds its locator or its path self-attests.
- **Therefore an arm that fails Gate B is a ONE-SIDED TEST: it can score a refutation and can never score a confirmation.** That single sentence explains all three firings — 12-04 failed Gate B, scored a refutation, and nobody noticed the asymmetry; 12-05 failed Gates C and D, returned candidates it could not resolve, and fell out of its own outcome space.

### 1.4 Running it. The census first, at `a4365762`, `11:22Z`–`11:23Z`

Over the whole tree: **61** distinct document-tier locator strings, of which **14** are title-bearing (the rest are `italawNNNNNN.pdf` or `_0` forms carrying no title). **Of the 14, five self-attest a matter and nine do not.**

**Self-attesting (Gate B PASS):** `italaw171182_Hydro-v-Albania-I_Decision-on-Application-to-Dismiss-the-Revision-Application-under-ICSID-Arbitration-Rule-4_2023-03-29.html`; `italaw1827155_Eurohold-and-Euroins-v-Romania_Decision-on-the-Respondent-s-Rule-41-and-Rule-48-Objections_2025-09-30.html`; `italaw11114-Almasryia-for-Operating-amp-Maintaining-Touristic-Award-on-the-Respondent-s-Application-under-Rule-41-5-of-the-ICSID-Arbitration-Rules-November-1-2019.html`; `italaw16261_Rand-Investments-v-Serbia_Procedural-Order-No-11_2021-07-01.html`; `italaw1827237_Fornan-v-Spain_Award-Redacted_2025-11-06.html`. Separately, at the PDF tier and URL-encoded: `case-documents/italaw180871%20-%20Hela%20Schwarz%20v.%20China…`.

**NOT self-attesting (Gate B FAIL):** `italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html`; `italaw170838_Government-of-Canada-Statement-of-Defence_2022-06-09.html`; `italaw182413_Procedural-Order-No-10_2024-07-08.html`; `italaw182562_Witness-Statement-of-Allan-Feir_2023-10-09.html`; `italaw170761_Award-on-the-Respondent-s-Application-Under-ICSID-Rule-41-5_2022-09-30.html`; `italaw170321_Decision-on-the-Respondent-s-Applications-for-the-Stay-of-Enforcement-of-the-Award-and-und_2022-07-21.html`; `italaw1827103_Petition-to-Confirm-Foreign-Arbitral-Award_2024-12-05.html`; `italaw11411_Award_2020-04-06.html`; `180638_Decision-on-the-Respondent-s-Objection-Under-Arbitration-Rule-41-5_2024-01-19.html`.

**One of those nine deserves naming, because it reads as if it attests and does not.** `italaw170838_Government-of-Canada-Statement-of-Defence` names the **respondent**, and Canada is respondent in `UNCT/14/2` (*Eli Lilly*) and in many other NAFTA matters. **A respondent's name is not a matter designation**, and treating it as one would be the `L201` error with a party name in place of an integer.

### 1.5 The per-matter result, at `cf884d8c`, `11:29Z`–`11:31Z`

| matter | Gate 0 budget | Gate A fireable | Gate B self-attesting | Gate C page tier | Gate D PDF tier | verdict |
|---|---|---|---|---|---|---|
| `UNCT/20/6` *Einarsson v. Canada* | PASS | PASS (4 locators) | **FAIL** — none of the four carries the number or caption | **FAIL** — `cases/documents/10912` only, and its matter membership was expressly refused by this council at `0817-R10` | **FAIL** — `italaw1827069.pdf`, `italaw171339.pdf`, `180343.pdf`, all unattributed; `2026-08-16.md:587` says of the first that *"its case … are unknown to me"* | **INELIGIBLE, 0 of 3 document tiers covered** |
| `ARB/20/21` *AHG Industry v. Iraq* | PASS | PASS (`italaw170761`) | **FAIL** | **FAIL** — no page-tier id for this matter | **FAIL** | **INELIGIBLE** |
| `ARB/15/28` *Hydro v. Albania (I)* | PASS | PASS (`italaw171182`) | **PASS** | **FAIL** | **FAIL** | **ELIGIBLE, NOT COVERED — and ALREADY FIRED on 12-05** |
| `ARB/24/18` *Eurohold v. Romania* | PASS | PASS (`italaw1827155`) | **PASS** | **FAIL** | **FAIL** | **ELIGIBLE, NOT COVERED — title form-book** |
| Almasryia (Rule 41(5) award) | PASS | PASS (`italaw11114`) | **PASS** | **FAIL** | **FAIL** | **ELIGIBLE, NOT COVERED — title form-book; same arm as 12-04** |
| *Rand Investments v. Serbia* | PASS | PASS (`italaw16261`) | **PASS** | **FAIL** | **FAIL** | **ELIGIBLE, NOT COVERED — title form-book (`Procedural Order No. N`)** |
| *Fornan v. Spain* | PASS | PASS (`italaw1827237`) | **PASS** | **FAIL** | **FAIL** | **ELIGIBLE, NOT COVERED — title form-book (`Award` bare)** |
| `ARB/17/19` *Hela Schwarz v. China* | **FAIL — zero-budget by standing direction** | PASS (PDF tier) | PASS | **PASS** — `cases/documents/6663` | **PASS** | **REFUSED AT GATE 0. The best-covered matter in the corpus is the one I may not touch, and I took the refusal rather than argue the edge.** |

**THE RESULT, stated plainly. Five matters pass the hit-side gates. Four of those five carry form-book titles on the 12-05 sitting's own measured screen, so a null on them would be attributable to form-bookness rather than to the repair. The fifth is `ARB/15/28`, fired yesterday. There is therefore NO unfired, non-form-book, hit-side-eligible candidate in this corpus, and ZERO matters are fully tier-covered except one that is zero-budget.** The instruction not to fire a fourth arm is correct, and it is now correct for a measured reason rather than a prudential one.

### 1.6 A prior-art correction I owe the record, and it is adverse to yesterday's strongest instrument finding

The 12-05 memo and the 12-05 record state that italaw's page tier *"returns the bare string `www.italaw.com`"* as its result title, and generalise from it that *"italaw's page tier cannot supply"* in-result matter attestation. **That generalisation is refuted by two observations this tree has held since August.**

- `analytics/daily-research/2026-08-21.md:821` records a returned block `Hela Schwarz GmbH v. People's Republic of China, Procedural Order No. 1 | italaw` at `https://www.italaw.com/cases/documents/6663`. **Caption and document designation, both in a page-tier block's own title.**
- `analytics/daily-research/2026-08-17.md:430` records `RER-04 Expert Report of the Brattle Group | italaw` at `https://www.italaw.com/cases/documents/10912`. **Designation, no matter** — and the same record's `0817-R10` ruling says so in terms.

**So across the whole record the page tier is 4 observations: 2 titled with a designation, 1 of those also captioned, 2 untitled.** (Two in my tree at `30948313`; two on `origin/council/2026-12-05`.) **"Untitled" is 2 of 4 and is not a property of the tier.** That matters in both directions: it means the 12-05 arm's two unresolved candidates might have been resolvable at some other id, and it means Gate C is a real, satisfiable gate rather than an empty one.

**And the related 12-05 statement — that *"this tree holds no confirmed page-tier-to-file-tier mapping for ANY matter"* — is wrong on its face and right on its substance.** `working/gap-bridge-2026-08-29.md:148` reads: *"Sources: PO No. 3, <https://www.italaw.com/cases/documents/6663> (PDF italaw11394)"*. **That is a mapping assertion, and the class is not empty.** But it is **not confirmed**, and the contradiction is inside this tree: the same id is designated *Procedural Order No. 1* at `2026-08-21.md:821` and *PO No. 3* at `gap-bridge-2026-08-29.md:148`. **One id, two designations, no seat having opened either document.** I assert neither and I open nothing. `ARB/17/19` is zero-budget and nothing here is work on that matter: what I have read is this council's own record of a result-block title format, which is an instrument fact.

### 1.7 The deeper finding, which no eligibility gate repairs, and I report it because it is adverse to the metric I am being asked to fix

**At the file tier, a hit on this metric is very nearly tautological.** The 12-03 arm fired `"Rebuttal Memorial on Jurisdiction, Merits and Damages"` and counted as a hit the return of `italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html`. **The returned URL contains the fired string.** A lexical search engine returning a URL whose path contains the queried literal is the expected behaviour of a lexical search engine; it is evidence about URL-path reachability and not about whether a designator retrieves a document.

**And the matter attestation on that hit came from outside the result block, which the metric forbids.** `italaw182556`'s path carries a title and a date and **no** case number or caption — it is in my Gate B FAIL list. Its attribution to `UNCT/20/6` rests on the query that produced it having been an Einarsson-family query (`2026-11-29-analyst-memo.md:25`, `:62`), **which is the exact inference this council refused at `0817-R10`: *"ranking is not carriage."*** There is a better route — designation-and-date match against the matter's own register — and **as of today's relay batch that route is attested**: `Rebuttal Memorial on Jurisdiction, Merits, and Damages (May 31, 2024)` at `analytics/fetch-results/2026-12-06-daily.json` `records[4].excerpt`, status 200. **But that is an in-TREE inference, not an in-RESULT attestation**, and it did not exist on 12-03.

**So the honest scoreboard is worse than yesterday's.** The 12-05 sitting concluded that the 12-03 and 12-04 arms *"were eligible by luck."* **My finding is that the 12-03 arm — the firing that GENERATED `L352` — was not eligible at all**: it failed Gate B, and it was scored by supplying the matter attestation from the tree. The 12-04 arm also failed Gate B and was scoreable only on its miss side. **`L352`'s absolute limb has therefore never had a firing capable of confirming it, including the firing that produced it.** Its comparative limb is untouched by any of this and remains an ordering replicated 2 of 2 with one arm uncontrolled.

### 1.8 Is the metric repairable as specified? **Not as specified. Repairable in a narrower form, and here is the form and the cost.**

**Not as specified**, because next step 3's condition — *a locator whose identity a result block can carry in whichever form the engine returns* — requires cover at all three document tiers, and **no matter available to this council has it.** The only fully covered matter is zero-budget. Saying "fire when fully covered" is saying "never fire."

**The narrower repair, which costs nothing and is two sentences:**

1. **A HIT-SIDE ELIGIBILITY GATE (Gates 0, A, B above), run before any spend.** It is one `git grep` plus one `grep -iE`. An arm failing Gate B is pre-declared **ONE-SIDED**: it may refute and may not confirm, and that is written into the pre-registration so the result cannot be read either way after the fact.
2. **A PRE-REGISTERED `UNRESOLVED-CANDIDATE` BRANCH.** A return on the matter's host, at a tier for which this tree holds no attested locator for the matter, is counted and reported as **UNRESOLVED** — neither hit nor miss. The arm is then scored on the resolvable returns only, and the unresolved count is reported as a figure in its own right. **Under that branch the 12-05 arm was scoreable: 0 hits, 0 in-matter index returns, 2 unresolved candidates — a MISS on the primary metric and VOID as a test of index-versus-document, which is both sentences the 12-05 seat wrote, with the contradiction removed because the two now describe different cells of one pre-registered table rather than two competing readings of one result.**

**What it would take to do better than that.** One title-level read of a page-tier URL whose file-tier counterpart this tree holds, for any matter, which would convert the single contradicted mapping at `gap-bridge-2026-08-29.md:148` into an attested one and make Gate C satisfiable for a matter the council may work. `italaw.com` is under standing relay prohibition, so that is an operator ask and not a relay row, and it is the same ask the 12-05 record ranked third.

---

## 2. Priority (b) — THE RING-3 ATTESTATION STANDARD. **I state it in three limbs, apply it to every candidate, and the count that falls out is FOUR with ONE named doctrine.** The 1116(2)/1117(2) bar is **EXCLUDED ON A STATED PRINCIPLE**, and the clause to write is at §2.6.

### 2.1 The standard, stated so a successor can apply it mechanically

**A thing enters `UNCT/20/6`'s ring-3 inventory as a CARRIER if and only if it passes all three limbs.**

**LIMB 1 — SUBJECT MATTER.** The carrier's own attested words must bear on jurisdiction or admissibility: they name a jurisdictional or admissibility doctrine, provision or objection, **or** they name a tribunal or party act whose own designation states that jurisdiction or admissibility is its subject. *Mechanical test:* does the attested string contain `jurisdiction` or `admissibility`, or name a treaty provision that governs jurisdiction or admissibility? A designation naming only the merits, damages, costs, or an item of evidence does not pass.

**LIMB 2 — TIER.** A **PRIMARY** carrier — the institution's own register, chronology or case record, or an instrument in the matter, retrieved at status 200 or held as an operator-verified body — is admitted on **ONE** host. A **SECONDARY** carrier — commentary, a third-party database case page, a party's own information page, a news report — requires **TWO OR MORE independent hosts**.

**LIMB 3 — CARRIAGE, NOT CITATION.** Each host counted must carry the ring-3 proposition in **that host's own attested words at a pinpoint this project holds**. A source cited elsewhere in the same record for a different proposition does not count toward this carrier — that is the carrying-span rule's named **aggregation** failure. Where a counted host is a document page whose body no seat has opened, it counts for the **existence, designation and date** of the document and not for its contents, and the carrier is recorded as **SPAN-ABSENT**.

**Why Limb 1 has to be written down even though it feels obvious.** Today's relay batch supplies the counterexample. The register's dated list carries `Canada's Rejoinder on the Merits (November 1, 2024)` (`analytics/fetch-results/2026-12-06-pm.json`, `records[1].excerpt`, status 200). That is **primary register text at one host** and Limb 2 alone would admit it. **It is not a ring-3 carrier**, because its designation names the merits and nothing else. The chairman has already ruled it so at his §2.8 and I adopt his ruling rather than restate it. **A standard phrased only over hosts and tiers would have inflated this council's own count today.**

### 2.2 Applied uniformly to every candidate carrier. Derived at `cf884d8c`/`30948313`, `11:30Z`–`11:33Z`

| # | candidate | Limb 1 subject matter | Limb 2 tier / independent hosts | Limb 3 carriage | verdict |
|---|---|---|---|---|---|
| 1 | NAFTA **Article 1121** waiver-consistency objection | PASS — names a provision and an objection | **SECONDARY**; **2** hosts (see §2.3) | **SPAN-ABSENT** — no quoted span from either host exists in this tree | **ADMITTED, at the margin, SPAN-ABSENT** |
| 2 | ICSID chronology: *"The Tribunal holds a hearing on jurisdiction and the merits in person in Calgary"*, 3–13 March 2025 | PASS — a tribunal act whose subject is jurisdiction | **PRIMARY**; 1 host, `icsid.worldbank.org`, status 200 | PASS — span held, `2026-10-19-daily.json` `records[4].excerpt` | **ADMITTED** |
| 3 | register designation `Counter-Memorial on Jurisdiction, Merits and Damages` | PASS | **PRIMARY**; 1 host, status 200 | PASS — span held, `2026-12-04-daily.json` `records[5].excerpt`; re-attested today at `2026-12-06-daily.json` `records[4]` | **ADMITTED** |
| 4 | register designation `Rebuttal Memorial on Jurisdiction, Merits, and Damages` | PASS | **PRIMARY**; 1 host — now **2** with `italaw.com`, the duplicate question having been closed by the chairman's §2.2 | PASS — span held, and today dated `(May 31, 2024)` | **ADMITTED** |
| 5 | NAFTA **Articles 1116(2)/1117(2)** three-year limitations bar | PASS — names provisions and an objection | **SECONDARY**; **1** independent host (§2.4) | SPAN-ABSENT | **EXCLUDED — fails Limb 2** |
| 6 | temporal-scope / treaty-retroactivity ground | PASS if it exists | **ZERO** carriers; engine synthesis only | none | **EXCLUDED — zero carriers. Zero-budget, deliberately not worked, gap stays OPEN** |
| 7 | `Canada's Rejoinder on the Merits (November 1, 2024)` — NEW today | **FAIL** — names the merits only | PRIMARY, 1 host | span held | **NOT A CARRIER — fails Limb 1** |
| 8 | the URL-path duplicate of (4) counted by ruling `1203-C2` | n/a | same host, same document | n/a | **NOT A SEPARATE CARRIER — one document at one host** |
| 9 | `Procedural Order No. 10 (July 8, 2024)` | **FAIL** — a procedural order's designation names no subject | PRIMARY, 1 host | span held | **NOT A CARRIER — fails Limb 1.** It is the href cited for carrier (1), which is why §2.3 counts it there and not here |

**COUNT: FOUR CARRIERS, with ONE named doctrine — NAFTA Article 1121. The 12-04 position stands, now on a stated standard applied uniformly, with two exclusions and two non-carriers named.** Both doctrines remain **UNDECIDED**; `G16` bars any disposition reading of anything above.

### 2.3 **The correction that matters, and it is adverse to the chairman's own verification and to my predecessor's rebuttal: carrier (1) has TWO hosts, not four.**

Both seats on 12-05 put carrier (1) at **four** independent hosts — UNCTAD Navigator, the Government of Canada *Geophysical Service* page, SSRN and the efila blog — and the chairman verified it from `analytics/insights.jsonl` lines 1 and 8. **The figure is an aggregation over those entries' whole `sources` arrays, not a host count for the ring-3 proposition.** Re-derived at the sentence level, at `30948313`, `11:31Z`:

- `analytics/daily-research/2026-06-23.md:47` is the ring-3 bullet. Its inline citation reads `[(UNCTAD Navigator; Jusmundi PO No. 10, July 2024)]` and its href is **one Jus Mundi document page** for *Procedural Order No. 10, 8 July 2024*. **Two hosts: `investmentpolicy.unctad.org` (named in the link text, URL supplied at `2026-06-25.md:47`) and `jusmundi.com`.**
- `efilablog.org` and `papers.ssrn.com` are cited at **`2026-06-23.md:43` — the RING 1 bullet.** `www.international.gc.ca` is cited at **`:45` (ring 2)** and **`:49` (case status)**. **None of the three is cited for the ring-3 proposition anywhere in this tree**, and a grep for `1121` co-occurring with `efilablog`, `4328312` or `geophysical-service.aspx` returns no ring-3 sentence. The one apparent hit of `geophysical-service` on line 47 is a fragment of the **Jus Mundi slug** (`…geophysical-service-incorporated-v-government-of-canada…`), not the Global Affairs URL. **I checked that specifically because it is exactly the kind of thing that manufactures a host.**

**So carrier (1) clears the two-host bar by ONE host, and that host is a Jus Mundi document page whose body no seat has opened.** This project's own record says as much: `2026-06-23.md:103` — *"the waiver requirement characterisation is sourced to Jusmundi/UNCTAD and should be confirmed against the treaty text when the award issues."* **There is no quoted span for the Article 1121 objection from either host anywhere in this tree.** One corroboration came free today: the register's dated list now carries `Procedural Order No. 10 (July 8, 2024)`, which matches the Jus Mundi slug's designation and date — **so the document exists and is correctly dated, and that says nothing whatever about what it contains.**

### 2.4 Carrier (5), the limitations bar, applied to the same standard

`analytics/daily-research/2026-06-25.md:47` cites **both** objections — the limitations bar and the Article 1121 objection — to the **same two sources**: the UNCTAD Navigator case page and a Jus Mundi *"Updated Party Representatives"* document of 7 April 2025. **A party-representatives filing cannot carry a jurisdictional objection**, which is my predecessor's point and I adopt it. So the limitations bar has **one** independent host. Under Limb 2 it is **EXCLUDED**.

**The asymmetry between (1) and (5) is therefore ONE unopened Jus Mundi document page, not three hosts.** That is a much thinner basis for a principled distinction than either seat on 12-05 believed, and I say so because the next seat to meet this will otherwise inherit "four against one."

**If the council prefers a strict Limb 3** — a host counts only where a quoted span is held — **then carrier (1) also falls, and the inventory is THREE with ZERO named doctrines.** I do not propose that, for one stated reason: the inventory's job is to record what this project holds as *attested*, and index text at a primary or secondary index is attestation of a kind the project uses throughout. **But the choice is real and the two counts are FOUR-with-one and THREE-with-none. I recommend FOUR with carrier (1) stamped SPAN-ABSENT, because a count with a grade attached cannot be mistaken for an opened body.**

### 2.5 One item the chairman's rows produced that he did not reach, and I refuse the tie it invites

Today's pm window carries `Expert Report of The Brattle Group (October 31, 2024) English (Original)` on the `UNCT/20/6` register. This tree holds a page-tier block titled `RER-04 Expert Report of the Brattle Group` at `cases/documents/10912` (`2026-08-17.md:430`) and a PDF titled `Expert Report of The Brattle Group` at `case-documents/italaw1827069.pdf` (`2026-08-16.md:535`) — and ruling `0817-R10` holds that **10912's matter membership is "not carried and is not asserted."**

**I do not tie them, and the reason is not caution for its own sake.** The Statement-of-Defence instance works because it matches **designation AND date** across two indexes. Here the italaw side carries **no date**, and "The Brattle Group" is a large economic consultancy appearing across many ISDS matters, so a designation-only match is the `1120-S20` shape the 11-22 seat refused. **What today establishes is narrower and worth having: `UNCT/20/6`'s register attests a document designated `Expert Report of The Brattle Group`, dated 31 October 2024. `0817-R10` stands. The candidate is narrowed and nothing is attributed.**

**A second, flagged and not worked.** The same windows name `Doug Uffen`, `Robert Hobbes`, `Harold Paul Einarsson`, `Cameron Hutchison`, `"Chip" Gordon C. Gill` and `Paul Sharp` as authors of expert reports and witness statements in this matter's register. The standing gap `einarsson-unct-20-6-expert-identities` was opened on the finding at `state/research_log.json:44` that *"ICSID's own docket names authors of expert and witness evidence; NO PERSON IS IDENTIFIED."* **Today's register windows do name them, and that is a material advance on a gap nobody assigned me.** It is the chairman's instrument and his row; I flag it for him rather than claim it, and I identify no person with any outside individual of the same name.

### 2.6 **The clause the record is missing, which is the whole defect.** Write this into the inventory

> **Attestation standard.** A ring-3 carrier is admitted only if (1) its own attested words bear on jurisdiction or admissibility; (2) it is primary (the institution's own register, chronology or case record, or an instrument in the matter) at one host, or secondary at two or more independent hosts; and (3) each counted host carries the proposition in that host's own words at a pinpoint this project holds. **Carriers: four** — the NAFTA Article 1121 waiver-consistency objection (secondary, two hosts, **SPAN-ABSENT**), ICSID's own chronology of the hearing on jurisdiction and the merits, and the register designations `Counter-Memorial on Jurisdiction, Merits and Damages` and `Rebuttal Memorial on Jurisdiction, Merits, and Damages`. **Named doctrines: one** (Article 1121), **UNDECIDED**. **The NAFTA Articles 1116(2)/1117(2) three-year limitations bar is EXCLUDED, on the stated principle at limb (2): it is a secondary carrier resting on ONE independent host, the UNCTAD Navigator case page, the only other source cited beside it being a Jus Mundi "Updated Party Representatives" document, which cannot carry a jurisdictional objection. It is EXCLUDED, not omitted.** `Canada's Rejoinder on the Merits (November 1, 2024)` is **not a carrier**: it fails limb (1).

**That is one paragraph and it retires a question that has moved four times.** It also makes the next seat's job mechanical: the margin on carrier (1) is one host, and if the Jus Mundi *Procedural Order No. 10* body is ever opened and does not state the objection, the count becomes **THREE with ZERO named doctrines** by the standard's own operation and not by anybody's revision.

---

## 3. Priority (c) — THE BANKED-COUNT PROBLEM. **Nine load-bearing banked figures enumerated, re-run and stamped at my own tree. Six hold. Three have decayed, and one of the three decayed INSIDE this sitting.**

**The set CAN be enumerated, but only a defined subset, and I state the definition rather than claim the whole file.** `STATE_OF_THE_ANSWER.md` is 2,118 lines at `30948313` and carries **63** command-shaped backtick spans. Most are not re-runnable claims about the current tree: they are relay `find` literals, historical `git log` ranges, or records of a measurement at a named pin. **The decidable subset is: a backticked command that measures THIS REPOSITORY'S CURRENT CONTENTS, stated with a figure or a null.** Extracted mechanically with one regex, that subset is nine. All nine re-run below, at `30948313`, **2026-12-06, 11:33:11Z–11:33:30Z**.

| # | banked figure (line) | the command | re-run result | verdict |
|---|---|---|---|---|
| B1 | `:328` entry 42 still unlanded in the officer's table | `grep -n '^\| 42 ' agents/integrity-officer.md` | **0 lines** | **HOLDS** |
| B2 | `:713` `web.archive.org` absent from the relay's `ALLOWED_HOSTS` | `grep -c archive scripts/fetch_relay.py` | **0** | **HOLDS** |
| B3 | `:843` the state file's October blocks are 10-10, 10-09, 10-08, 10-06, 10-05, **"no 10-11 and no 10-12"** | `grep -o "COUNCIL UPDATE — 2026-10-[0-9][0-9]" STATE_OF_THE_ANSWER.md \| sort -u` | **24 distinct dates**, 10-05 through 10-31, **missing 10-07, 10-11 and 10-12** | **DECAYED as an enumeration; the finding SURVIVES and EXTENDS — see below** |
| B4 | `:1236` nothing in the runtime reads `specs/` | `grep -rn "specs" --include=*.py . \| wc -l` | **0** | **HOLDS** |
| B5 | `:1250` `scripts/wsgrep_at.py` has never existed; the false claim has not reached `.claude/` | `git log --all --diff-filter=A -- '*wsgrep*'` ; `grep -rn wsgrep .claude/` | **0 lines**; **0** | **HOLDS — and now holds over an UNSHALLOWED clone of 3,124 commits rather than a shallow 152, which is the first time this figure has been measured over the full history** |
| B6 | `:1864` the phrase *"investment" can reasonably include intellectual property rights* returns **"exactly one file: this one"** | `git grep -l -F '"investment" can reasonably include intellectual property rights'` | **THREE files** — `STATE_OF_THE_ANSWER.md`, `analytics/daily-research/2026-08-26.md`, `analytics/optimization-log.md` | **DECAYED** |
| B7 | `:974` the *Eli Lilly* one-pager is 8,056 bytes with **twenty** distinct paragraph pincites | `git cat-file -s HEAD:working/one-pagers/eli-lilly-v-canada.md` ; pincite regex | **8,056 bytes**; **20** distinct `¶ N` pincites, the set matching the listed one exactly | **HOLDS — and §0(iii) records that my first measurement of it was wrong** |
| B8 | `:456`, `:1191`, `:1210`, `:1215` the clone is shallow | `git rev-parse --is-shallow-repository` ; `git rev-list --count HEAD` | **`false`, 3,124** at 11:33:11Z — and **`true`, 152** at 11:21:35Z in this same session | **DECAYED, INSIDE THIS SITTING** |
| B9 | the `1205-C1` corrected figure: one occurrence of `1116(2)` in the state file, and it is *Eli Lilly* | `grep -c "1116(2)" STATE_OF_THE_ANSWER.md` | **1** | **HOLDS — independently re-derived at my own pin, which is the first re-derivation of it outside the sitting that made it** |

**B3's extension is a new finding of the same class as `1205-C1`, and it is worse than the banked sentence.** The sentence names a two-session gap in the state file's own synthesis blocks. At my pin the gap is **THREE** sessions: `2026-10-07`, `2026-10-11` and `2026-10-12` have no `COUNCIL UPDATE` block, and all three have full daily records in this tree — **1,836**, **2,471** and **2,352** lines respectively. **The 10-07 omission has never been named.** It is not back-filled and must not be; I report the measured gap.

**B6 is the second independently found instance of the `1205-C1` mechanism, and the mechanism is now confirmed rather than inferred.** The two new carriers are this council's own later records **of the ruling that struck the quotation** — `2026-08-26.md` and `analytics/optimization-log.md`. **The record improved and the figure measuring it broke.** `1205-C1` reached that diagnosis as an inference from a marker's declared date, because `git` was barred; **B6 is a second instance, found by a different seat on a different string, and it is direct.** The figure was correct at its pin at `f94ea71` and is false at `30948313` for the same reason: a correction that writes a quotation into a file falsifies every `grep -c` previously banked over that file.

**The general rule I would have the council adopt, and it is cheap:** a banked figure in `STATE_OF_THE_ANSWER.md` must carry **the command, the pin and the minute**. B1, B2, B4 and B5 carry commands and survive because the things they measure are absences that nothing has written to. B3 and B6 measure the state file and its neighbours, **which this council writes to every day**, and both broke. **The predictor of decay is not the figure's age. It is whether the council writes to what the figure counts.** B6's string was 102 days old and broke; B4's is older and holds.

---

## 4. Prior-art corrections and new strings — zero search cost

1. **The 12-05 tier generalisation is refuted** by two page-tier result blocks held in this tree since August; §1.6. "Untitled page-tier block" is 2 of 4 observations.
2. **"No page-tier-to-file-tier mapping for ANY matter" is wrong on its face** — `gap-bridge-2026-08-29.md:148` holds one — **and right on its substance**, because that one is contradicted on the document's designation by `2026-08-21.md:821`; §1.6.
3. **Carrier (1)'s "four independent hosts" is an aggregation** over an insight's whole `sources` array; at sentence level it is two; §2.3.
4. **The `L352` metric's hit condition is lexical URL matching**, so the 12-03 arm that generated the claim failed the same Gate B that the 12-04 and 12-05 arms failed; §1.7.
5. **The banked gap in the state file's October blocks is three sessions, not two**; §3, B3.
6. **New strings at title level, measured at 0 carriers at `30948313`, no body opened:** `UNCITRAL and ISDS Reforms: Hastening slowly` (`ejiltalk.org`, undated in the block and I do not date it). **Screened and found to be prior art, so claimed as new by nobody:** `Moving to the Delivery Phase` (**17** files), `moving-to-the-delivery-phase` (**10**), `plurilateral-investment-court` (**1**), `agenda-widening` (**1**), `Taylor St John` (**3**).

---

## 5. Insights proposed — the ledger decides; I assign no status and no `L`-number

1. `METHOD-the-L352-ABSOLUTE-LIMBS-METRIC-HAS-NEVER-HAD-A-FIRING-CAPABLE-OF-CONFIRMING-IT-because-its-HIT-condition-is-satisfied-by-LEXICAL-URL-PATH-MATCHING-and-its-in-result-matter-attestation-condition-failed-on-the-12-03-arm-that-GENERATED-it` — §1.7. Extends rather than restates the 12-05 finding: there the 12-03 and 12-04 arms were "eligible by luck"; here the generating arm fails the metric's own in-result condition, and the thing that causes a hit at the file tier is the engine matching the query literal inside a URL path. **Prior-art screened at `30948313`, `11:42Z`, and the screen corrected my own draft: `tautolog*` returns **47** files and **95** occurrences excluding this memo (**48** and **103** including it, which is the §0(ii) self-contamination trap and I separate the sets rather than mix them), overwhelmingly `tautological` — this project's taxonomy entry 26, *a control whose hits are guaranteed by construction* (`analytics/daily-research/2026-10-17.md:570`). **The concept is this council's own prior art and I credit it rather than claim it; what I claim is only its application to `L352`'s hit condition.** `lexical` is nonzero at **47** files and those occurrences concern the classifier's `lexical.rank` field, a different object.

2. `METHOD-the-L352-ELIGIBILITY-TEST-IS-ASYMMETRIC-the-MISS-side-is-always-scoreable-because-italaw-case-INDEX-blocks-carry-the-caption-6-of-6-while-the-HIT-side-needs-a-self-attesting-locator-so-an-ineligible-arm-can-only-REFUTE` — §1.3, §1.5. Gives the test its decision rule and explains all three firings in one sentence. The corpus answer: **five matters pass the hit-side gates, four of them form-book, the fifth already fired; zero are covered at all three document tiers except one that is zero-budget.**

3. `RECORD-CORRECTION-the-italaw-PAGE-TIER-IS-NOT-UNIFORMLY-UNTITLED-two-of-four-observed-blocks-carry-a-designation-and-one-carries-the-caption-so-the-12-05-tier-generalisation-is-REFUTED-by-artefacts-this-tree-has-held-since-August` — §1.6. Also narrows the 12-05 statement that no page-tier-to-file-tier mapping exists anywhere: one exists, at `working/gap-bridge-2026-08-29.md:148`, and this tree contradicts its designation.

4. `RING3-the-UNCT-20-6-ATTESTATION-STANDARD-STATED-IN-THREE-LIMBS-subject-matter-then-tier-then-carriage-yields-FOUR-with-ONE-and-EXCLUDES-the-1116-2-1117-2-bar-ON-A-STATED-PRINCIPLE-and-LIMB-1-IS-LOAD-BEARING-because-todays-register-row-supplies-a-primary-one-host-designation-that-NAMES-ONLY-THE-MERITS` — §2.1, §2.2, §2.6. Settles next step 4 as a standard rather than a count, and carries the one clause the inventory is missing.

5. `RECORD-DEFECT-the-ARTICLE-1121-CARRIER-HAS-TWO-HOSTS-NOT-FOUR-the-four-host-figure-both-seats-verified-on-12-05-is-an-AGGREGATION-over-an-insights-entrys-whole-sources-array-and-the-margin-over-the-excluded-limitations-bar-is-ONE-UNOPENED-JUS-MUNDI-DOCUMENT-PAGE` — §2.3, §2.4. Adverse to the chairman's own verification and to my predecessor's rebuttal, both of which I re-derived rather than adopted. It is the carrying-span rule's named **aggregation** failure, found in the carrier the inventory's only named doctrine rests on.

6. `METHOD-A-BANKED-FIGURES-DECAY-RISK-IS-PREDICTED-BY-WHETHER-THE-COUNCIL-WRITES-TO-WHAT-IT-COUNTS-NOT-BY-THE-FIGURES-AGE-and-the-1205-C1-MECHANISM-IS-NOW-DIRECTLY-OBSERVED-A-SECOND-TIME-ON-A-DIFFERENT-STRING` — §3. Nine load-bearing figures re-run and stamped; six hold, three decayed. `B6` is a direct second instance of the mechanism `1205-C1` could only infer, and `B5`'s older string holds because nothing writes to the absence of a file that never existed. Includes the extension that the state file's October gap is **three** sessions, not two.

**Screened out as already recorded, with prior art named.** That the `L352` falsifier is unfired in scoreable form and that the repair is pre-firing rather than post-hoc (`origin/council/2026-12-05`, 4–10 carriers on the relevant strings) — **not filed**, credited throughout §1. The form-book title screen — **not filed**, it is the 12-05 sitting's measure and I applied it rather than invented it. That the four-versus-five question closes at FOUR on today's register row — **not filed; it is the chairman's pre-registered test, his row and his ruling at his §2.2.** That the dated list's observed range moved forward by about twenty-nine months — **not filed; his §2.4 and §2.7.** That `Canada's Rejoinder on the Merits` is not a carrier — **not filed; his §2.8, which I adopt at §2.1 as the counterexample that makes Limb 1 load-bearing.**

## 6. Spend, and the two slots handed back

**One of three fired. Two handed back.**

**S1 — the monitored-author check, fired first as the contract requires, and it is a clean NULL.** Query `Anthea Roberts ISDS reform`, results restricted to `ejiltalk.org`; ten blocks, all title-and-URL level, **no body opened**. The newest item in the return is `UNCITRAL and ISDS Reform: Moving to the Delivery Phase`, which this tree has held across **17** files. **No new post surfaced.** This is a search-level negative and says nothing about `ejiltalk.org`, whose author page I did not open. **I varied the formulation deliberately** — the 12-04 check used `Anthea Roberts EJIL:Talk! author aroberts December 2026 post`; I used a bare topical phrase with a domain restriction, which is the contract's other named form. Both returned nulls, which is one observation about two formulations and not a characterisation. **Relevance to the research question is thin and I do not inflate it:** the UNCITRAL reform series bears on ISDS architecture, not on IP as a covered investment, and nothing in the return touches the three-ring intersection.

**S2 and S3 handed back, with the reasons stated so the chairman can disagree with the reasoning rather than the count.** Priority (a)'s deliverable was a test and a census, and firing a fourth arm was expressly forbidden — **a search would have produced the very thing the test says not to produce.** Priority (b) was settled from committed artefacts at zero cost; the one search that could have advanced it would have been a read of a body behind a prohibited host. Priority (c) is arithmetic over this tree. **I could have found something on-theme with a free slot, and I judged that a slot spent to avoid handing one back is worse than a slot handed back.** If the chairman's view is that S2 should have gone to a topical sweep around the trade-secret sub-question, that is a reasonable position and I record the choice rather than defend it as obviously right.

**Zero relay rows fired or requested by me.** **One target named and not requested:** a title-level read of any `italaw.com/cases/documents/NNNNN` page whose file-tier counterpart this tree holds, for any matter the council may work. It is an operator ask, not a relay row, because `italaw.com` is relay-prohibited.

**Zero spend, refused again, appearing nowhere above as worked items:** IISD `wp-json`; `ARB/22/8`; any `www.italaw.com` relay fetch, so the `italaw182556` body stays **UNREAD** and unasserted; `biicl.org`; the quarantined `ARB/24/16` gloss; `fedlex.admin.ch` and Swiss SR 0.975.247.2 in any formulation; `ARB/12/1`; **`ARB/17/19`, which cost me the only fully tier-covered matter in the corpus and I took the refusal rather than argue the edge** (§1.5); the `ARB/25/54` pleaded-asset question; `ARB/20/21`'s closed inventory and the retired byte-delta refinement. **The Einarsson temporal-scope ground: no slot, no reasoning toward closure, and the richer inventory at §2 is NOT progress on it.**

**Nothing built.** No `source_analytics.py` patch, no health column, no `polite_get` CLI, no IAReporter feed swap, no Kluwer source, no category signal, no `build_graph` fix, no ledger amendment. The eligibility test at §1.3 and the standard at §2.6 are **proposed, not applied**. The only files I wrote are this memo and `analytics/daily-research/2026-12-06-analyst-claims.json`.

**My own unfired falsifiers, named because nobody will ask me for them.**
1. **The eligibility test's Gate B could be wrong about the miss side.** I claim an index-only return is always identifiable on six observations, all of them italaw. **The falsifier: one italaw case-index result block whose title does not carry the caption or case number.** Unfired. If it exists, the miss side needs a gate too and §1.3's asymmetry collapses.
2. **The three-limb standard could be unstable on Limb 1's mechanical test.** It keys on the literal `jurisdiction`. **The falsifier: a register designation in this matter that bears on admissibility without containing that word** — a `Request for Bifurcation`, a `Rule 41` objection, a `Preliminary Objections` caption. I screened all **142** `UNCT/20/6` relay excerpt records in my tree for `jurisdiction` and found **7** distinct windows; **I did not screen for admissibility-bearing designations that omit the word**, and if one exists my count is low.
3. **My "no eligible candidate" result is scoped to italaw.** `L352`'s antecedent is a matter whose indexer is a document repository, and italaw is the only such repository in this corpus. **The falsifier: a matter in this tree indexed by a different document repository with a self-attesting document locator.** Unfired; I did not look outside italaw's four URL tiers.

---

## Gap markers

```
GAP-UNRESOLVED: l352-discriminating-power-falsifier-STILL-UNFIRED-IN-SCOREABLE-FORM — CARRIED, WORKED, NOT CLOSED. The eligibility test now exists (§1.3) and it returns ZERO eligible unfired non-form-book candidates in this corpus, so the gap cannot be closed by firing. Worse than yesterday recorded: the 12-03 arm that GENERATED L352 also fails Gate B.
GAP-UNRESOLVED: italaw-page-tier-to-file-tier-id-mapping-attested-once-and-CONTRADICTED-in-this-tree — OPENED today, REPLACING the 12-05 framing that no mapping exists anywhere. gap-bridge-2026-08-29.md:148 maps cases/documents/6663 to PDF italaw11394 and designates it PO No. 3; 2026-08-21.md:821 designates the same id Procedural Order No. 1. One id, two designations, no body opened by any seat.
GAP-UNRESOLVED: italaw-cases-documents-10333-matter-and-page-title-unestablished — CARRIED, NOT WORKED; still the cheapest decisive item, and §1.6 raises its value because the page tier IS sometimes titled.
GAP-UNRESOLVED: unct-20-6-ring-3-inventory-attestation-standard-UNSTATED — WORKED. A three-limb standard is proposed at §2.1 and the clause to write is at §2.6; the count that falls out is FOUR with ONE. It stays OPEN until the council adopts or rejects the standard, because a proposed standard is not a stated one.
GAP-UNRESOLVED: unct-20-6-carrier-1-article-1121-objection-SPAN-ABSENT-at-both-hosts — OPENED today. The Article 1121 objection has TWO hosts, not four, and NO quoted span at either; the margin over the limitations bar is one unopened Jus Mundi Procedural Order No. 10 page. If that body does not state the objection the inventory becomes THREE with ZERO named doctrines by the standard's own operation.
GAP-UNRESOLVED: unct-20-6-register-dated-list-pre-september-2023-window-unobserved — OPENED today, NARROWING the 12-05 gap rather than carrying it. The dated list's observed dates are now 9 ending September 26, 2022 and 12 beginning September 21, 2023 (daily batch) plus 3 more in October 2024 (pm batch); the twelve-month span between is unwindowed.
GAP-UNRESOLVED: italaw-machine-generated-summary-on-case-pages-unverified-engine-self-report-only — CARRIED, NOT WORKED.
GAP-UNRESOLVED: einarsson-unct-20-6-temporal-scope-objection-unverified-engine-synthesis-only — CARRIED, OPEN, DELIBERATELY NOT WORKED; zero budget by direction and I reasoned toward no closure. The 1116(2)/1117(2) limitations bar is a DIFFERENT ground and does not touch it; neither does Canada's Rejoinder on the Merits.
GAP-UNRESOLVED: einarsson-unct-20-6-rebuttal-memorial-on-jurisdiction-body-unread — CARRIED, NOT WORKED; still the highest-value authenticated read on the list.
GAP-UNRESOLVED: einarsson-unct-20-6-expert-identities — CARRIED, MATERIALLY ADVANCED BY THE CHAIRMAN'S ROWS AND NOT BY ME; the register's dated list names authors of expert and witness evidence in this matter. Flagged to him at §2.5; I identify no person with any outside individual.
GAP-UNRESOLVED: hydro-arb-15-28-digest-notable-line-provenance-unestablished — CARRIED, NOT WORKED.
GAP-UNRESOLVED: hydro-arb-15-28-sibling-matter-designation-unestablished — CARRIED, NOT WORKED.
GAP-UNRESOLVED: arb-20-21-rule-41-5-award-body-unread — CARRIED, NOT WORKED.
GAP-UNRESOLVED: mealeys-1676653-seismic-surveyors-jurisdiction-article-matter-and-date-unidentified — CARRIED, NOT WORKED.
GAP-UNRESOLVED: jwit-27-5-743-article-identity-and-body-unread — CARRIED, NOT WORKED.
GAP-UNRESOLVED: icsid-arb-25-54-pleaded-asset-unestablished — CARRIED, NOT WORKED; zero budget.
GAP-UNRESOLVED: icsid-arb-25-54-ring-2-measure-unidentified — CARRIED, NOT WORKED.
GAP-UNRESOLVED: icsid-unct-20-6-field-vs-chronology-correspondence-unobserved — CARRIED, NOT WORKED; I fired no relay row.
GAP-UNRESOLVED: kenya-switzerland-bit-2006-investment-definition-unread — ESCALATED; zero budget; I hypothesise nothing about Article 1.
GAP-UNRESOLVED: spentech-arb-24-16-rule-41-award-body-unread — ESCALATED; CARRIED, NOT WORKED.
GAP-UNRESOLVED: iareporter-iraq-pharmaceutical-companies-matter-identity-and-pleaded-asset-unestablished — ESCALATED; CARRIED, NOT WORKED.
GAP-UNRESOLVED: biicl-technology-based-disputes-2026-document-identity-and-body-unread — CARRIED, NOT WORKED.
GAP-UNRESOLVED: eu-clinical-trials-regulation-data-disclosure-provisions-absent-from-this-tree — CARRIED, NOT WORKED.
GAP-UNRESOLVED: icsid-cases-recent-served-view-ordering-and-section-structure-unestablished — CARRIED, NOT WORKED.
GAP-UNRESOLVED: relay-result-path-overwrite-uncured — CARRIED, NOT WORKED.
GAP-UNRESOLVED: g21-limb-d-chrome-coverage-undischarged-for-every-host-but-icsid — CARRIED, NOT WORKED.
GAP-UNRESOLVED: icsid-arb-20-21-annulment-outcome-instrument-truncated — CARRIED, NOT WORKED.
GAP-UNRESOLVED: state-of-the-answer-banked-figures-have-no-index-to-edits-of-what-they-count — CARRIED from next step 6, WORKED AND NOT CLOSED. Nine load-bearing figures re-run and stamped at §3; three decayed. No index exists and I built none, because nothing is built.
```

---

## Carrying-span entries

**A discipline note first.** **I write no `Q` for anything resting on today's one search return.** A result block is not an attested body and step 3 cannot be satisfied from one; the monitored-author null is recorded at §5 with no carrying span and no claim about `ejiltalk.org`. The four entries below rest on bodies actually retrieved — files in this repository and relay excerpts at status 200.

### Entry 1

**P** — This project has held, since 2026-08-17 and 2026-08-21, two observations of italaw page-tier result blocks (`italaw.com/cases/documents/NNNNN`) whose own titles carry a document designation, one of them also carrying the case caption.

**Q** — *"`RER-04 Expert Report of the Brattle Group | italaw` — https://www.italaw.com/cases/documents/10912"* [`analytics/daily-research/2026-08-17.md:430`] and *"`Hela Schwarz GmbH v. People's Republic of China, Procedural Order No. 1 | italaw` — `https://www.italaw.com/cases/documents/6663`."* [`analytics/daily-research/2026-08-21.md:821`].

**D** — two of this project's own daily research records, dated 2026-08-17 and 2026-08-21. Each records a web-search result block, title and URL only; **no body was opened by either seat and none by me.** **Stage cited: a search return, not a proceeding. Outcome on the point cited — whether a page-tier block can carry a designation — YES, twice; whether either document belongs to the matter its block names — for 10912 expressly NOT CARRIED by this council's own ruling `0817-R10`.** Finality is not in issue; the proposition is about a result-block format.

**V** — checked 2026-12-06 at working tree `30948313`, `11:34Z`. Rigid designators: `cases/documents/10912` **7** files; `cases/documents/6663` **2** files; the exact string `| italaw` in backticks returns **7** distinct result-block titles in the whole tree, which I enumerated individually. **Referent clause for the nonzero screens:** the other `10912` occurrences are the 2026-08-18 relay rows that fetched it (refused, 403), the 2026-09-16 record's two readings of those rows, and `state/research_log.json:44`'s expert-identity gap — **none is a second observation of the block's title**, which rests on `2026-08-17.md:430` alone; the other `6663` occurrence is `working/gap-bridge-2026-08-29.md:148`, which designates the same id differently and is the subject of a gap marker rather than a corroboration. **Of the 7 enumerated titles, 4 are case-index blocks carrying caption and ICSID case number, 2 are page-tier blocks, 1 is a taxonomy page. No exit taken.**

### Entry 2

**P** — Of the 14 title-bearing italaw document-tier locators this repository holds, five carry a designation of their own matter in the locator string and nine do not, and none of the four held for `UNCT/20/6` does.

**Q** — *"italaw171182_Hydro-v-Albania-I_Decision-on-Application-to-Dismiss-the-Revision-Application-under-ICSID-Arbitration-Rule-4_2023-03-29.html"* and *"italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html"* [both at `analytics/daily-research/2026-12-04-analyst-memo.md:37` and `:60`; the first carries the caption `Hydro-v-Albania-I` in its own path and the second carries no caption and no case number].

**D** — the 2026-12-04 analyst memo, dated 2026-12-04, a committed record of this council; and the census I ran over the whole working tree at `a4365762`. **Stage cited: URL-path level only; every body expressly UNREAD, italaw being relay-prohibited. Outcome on the point cited: NONE — a filename states no disposition and `G16` bars any reading of one.** Finality is not in issue; the proposition is about what characters the locators contain.

**V** — checked 2026-12-06 at working tree `a4365762`, `11:22Z`–`11:23Z`. Rigid designators: `italaw171182` **2** files, both the 12-04 memo and record; `italaw182556` **9** files; `case-html-files` and `case-documents` together yield **61** distinct locator strings, **14** title-bearing. Stem screened: `Hydro-v-Albania`, present in exactly one locator. **Referent clause:** the nonzero `italaw182556` occurrences outside `Q` are the 11-29 recovery record, the 12-03 and 12-04 memos and records, and this project's claims files, all carrying the same locator at URL level — **not an independent attestation that the path contains no case number**, which rests on the characters of the string itself. **No exit. The proposition is stated as a fact about locator strings and NOT as a fact about any document's contents or matter membership.**

### Entry 3

**P** — The ring-3 proposition that Canada maintains a NAFTA Article 1121 waiver-consistency objection in `UNCT/20/6` is cited in this repository to two hosts — the UNCTAD Navigator case page and one Jus Mundi *Procedural Order No. 10* document page — and to no quoted span at either.

**Q** — *"Canada has maintained a jurisdictional objection throughout: the claimants allegedly failed to comply with the waiver requirement under NAFTA Article 1121, which is a condition of the state's consent to arbitration. … [(UNCTAD Navigator; Jusmundi PO No. 10, July 2024)](https://jusmundi.com/en/document/decision/en-theodore-david-einarsson-harold-paul-einarsson-and-russell-john-einarsson-geophysical-service-incorporated-v-government-of-canada-procedural-order-no-10-monday-8th-july-2024)"* [`analytics/daily-research/2026-06-23.md:47`], and *"The researcher did not verify the text of NAFTA Article 1121 directly; the waiver requirement characterisation is sourced to Jusmundi/UNCTAD and should be confirmed against the treaty text when the award issues."* [`analytics/daily-research/2026-06-23.md:103`].

**D** — this project's own daily research record of 2026-06-23. The dispute is the `UNCT/20/6` NAFTA Chapter 11 claim asserting marine seismic data as a covered investment against Canada's regulatory disclosure regime. **Stage cited: jurisdictional objections pending; no pleading opened by any seat, and the record's own caveat at `:103` says the characterisation is unverified. Outcome on the point cited: UNDECIDED.** Finality is not in issue; my proposition is about what this repository cites, not about what Canada argued.

**V** — checked 2026-12-06 at working tree `30948313`, `11:31Z`–`11:32Z`. Rigid designators: `1121` **158** occurrences across **46** files; `efilablog` **3** files; `4328312` **4** files; `geophysical-service` **12** files. **Referent clauses, which do the work of this entry.** The `1121` occurrences outside `Q` are: the treaty provision's text and where it is served; `2026-06-25.md:47`, which attaches the objection to this matter alongside the limitations bar on the same two sources; the *Waste Management* and *Detroit International Bridge* discussions at `2026-06-25.md:42`, which concern **other matters**; and `STATE_OF_THE_ANSWER.md:1964`, which contrasts the Article 1121 mechanism with a China–Germany BIT mechanism. **`efilablog` and `4328312` occur at `2026-06-23.md:43`, the RING 1 bullet, and in `insights.jsonl` source arrays for whole entries; neither occurs in a ring-3 sentence.** **`geophysical-service` occurs at `:45` (ring 2), `:49` (case status), and — the trap I checked specifically — as a fragment of the Jus Mundi slug inside `Q` itself, `…geophysical-service-incorporated-v-government-of-canada…`, which is `jusmundi.com` and not `www.international.gc.ca`.** **Exit (ii) taken: narrowed from "four independent hosts", which is what both seats on 2026-12-05 derived from `insights.jsonl` source arrays, to "two hosts and no span", which is what the ring-3 sentence itself cites.**

### Entry 4

**P** — `UNCT/20/6`'s ICSID register carries, in its dated *Available on the ICSID Website* list, an entry reading `Rebuttal Memorial on Jurisdiction, Merits, and Damages (May 31, 2024)`.

**Q** — *"dural Order No. 9 (June 21, 2024) English (Original) Procedural Order No. 10 (July 8, 2024) English (Original) Rebuttal Memorial on Jurisdiction, Merits, and Damages (May 31, 2024) English (Original) CER-04, Expert Report of Cameron Hutchison (January 18, 2024) English (Original)"* [`analytics/fetch-results/2026-12-06-daily.json`, `records[4].excerpt`, status 200, `bytes 106084`, find `(Original) Rebuttal Memorial`, fetched `2026-12-06T11:20:06Z`, run 47643187125, control passed, void false].

**D** — one relay record against `https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6`, dated 2026-12-06, status 200, fired by the chairman before any seat was convened. **Stage cited: the register's own dated document list, post-hearing, proceeding `Pending`. Outcome on the point cited: NONE — a document list states no disposition and `G16` bars any reading of one.** Finality is not in issue; my proposition is about what the register lists. **The pre-registered four-versus-five test this excerpt discharges is the chairman's and he has ruled on it at his §2.2; I cite him rather than re-score it.**

**V** — checked 2026-12-06 on the landed relay file at working tree `cf884d8c`, `11:29Z`. Rigid designators: `Rebuttal Memorial on Jurisdiction, Merits, and Damages` nonzero across this project's accumulated records from 2026-08-19 onward — **those occurrences are prior records of the same designation from the UNDATED title list and are NOT a second source for the DATE**, which appears in this excerpt and nowhere else in this tree; `(May 31, 2024)` **new today** and, per the chairman's own §2.8, **not unique to this entry** — the same window shows `Witness Statement of Harold Paul Einarsson (May 31, 2024)`, so the date alone carries nothing and the proposition rests on designation and date together. Stem screened: `English (Original)` nonzero, being this project's long-running work on the dated list's structure across `ARB/17/19`, `ARB/22/2` and this matter — **prior art that makes the list's structure established and not itself the source of `Q`.** Parenthesised-date census over all **142** `UNCT/20/6` excerpt records in my tree: **9** dates observed before today, latest `(September 26, 2022)`; **12** in today's daily batch, earliest `(September 21, 2023)`; **3** more in the pm batch. **No exit.**

**Rejects (screened, not used).** The monitored-author search's synthesis — that UNCITRAL Working Group III delivered four reform products adopted by the Commission in July 2023, that an advisory centre and dispute-prevention guidelines are next, that China's 2019 submission affirms ISDS is worth maintaining and South Africa's called for a paradigm shift, and that Roberts and St John describe the system as decentralised — **refused in full, adopted nowhere, transcribed here only so a successor can detect reproduction or divergence.** No body was opened at `ejiltalk.org` and no post is dated. The tie between the register's `Expert Report of The Brattle Group (October 31, 2024)` and `cases/documents/10912` or `italaw1827069.pdf` — **refused; designation-only match on a consultancy name that appears across many matters, the `1120-S20` shape, and `0817-R10` stands** (§2.5). The tie between `italaw1827071.pdf` and the register's `Cumulative Index of supporting documentation` — refused on 12-05 and not revisited. The mapping of `cases/documents/6663` to `italaw11394` — **not adopted; contradicted within this tree and gap-markered.** Any identification of Doug Uffen, Robert Hobbes, Cameron Hutchison, Gordon C. Gill or Paul Sharp with any outside individual of the same name — **refused; a register names an author and this council names no person.** All material the chairman's probe search volunteered about Canada's Counter-Memorial of 17 January 2023, a Rejoinder Memorial of 1 November 2024, NAFTA Articles 1116(2)/1117(2), 1101(1)/1116(1)/1117(1) and the internal title of the italaw document — **refused, and it is prior art twice over: the 12-05 seat already transcribed and refused the same material, and the register's own designation today reads `Canada's Rejoinder on the Merits`, not `Rejoinder Memorial`.** `ARB/17/19` as a test matter, despite being the only fully tier-covered candidate — refused at Gate 0.

---

## Method note (self-training)

**What produced findings, ranked. All three cost zero search budget.**

1. **Building the test as a CENSUS over locator strings rather than as a judgement about matters.** Every gate in §1.3 is a `grep` over characters. That is why it returned an answer adverse to the whole programme — zero eligible unfired candidates — instead of licensing the next arm. **A test built out of judgement would have found a matter; a test built out of characters found none.** The same move produced §2.3: counting hosts at the sentence that carries the proposition rather than at the entry that contains the sentence.
2. **Re-running the inherited figure rather than the inherited sentence — and the two decays I found are of different kinds.** B6 decayed because this council wrote a correction into a file it had counted; B8 decayed because the container changed under me inside twelve minutes. **Yesterday's lesson was that a command written in a record decays like prose. Today adds the sharper half: the predictor of decay is not the figure's age but whether anything writes to what the figure counts.** B5's string is older than B6's and holds, because nothing writes to the absence of a file that never existed.
3. **Screening the UNMERGED BRANCH before claiming a word was new.** Five vocabulary items returned 0 files at my tree and 4 to 10 on `origin/council/2026-12-05`. **With five records stranded, "0 files at `main`" is a measurement of the blockage and not of the council's knowledge**, and a seat that reports novelty off `main` alone will manufacture it once per stranded record per string.

**What produced nothing, and why.** The monitored-author check, fired first as the contract requires, and a clean null on a formulation different from yesterday's. **I record it as a null and not as a finding about a website**, and its relevance to the three-ring question is thin, which I state rather than dress up.

**On query formulation, one clause added to the standing lesson.** The 07-26 lesson is author-name-plus-title; the 12-04 refinement is that a doctrine term is weak alone and productive beside a party name; the 12-05 addition is that a quoted exact title is strong at reaching the right host and weak at reaching the right document. **Today adds the reason: what the engine matches on a file-tier URL is the URL's own path, so a quoted title that appears in a path is a query about an index entry and not about a document — which is why the hit side of `L352`'s metric is nearly tautological where it works and empty where it does not.**

**The one thing I would tell my successor.** My predecessor's was to pre-register how the metric will read the instrument's output format. Mine is one step earlier. **Before you pre-register anything, ask what your metric's SUCCESS condition would be caused by, and write that down beside the metric.** `L352`'s success condition was "the known locator returns", and the thing that causes it is a lexical match between the query and a URL path — not the behaviour the claim is about. **A metric that cannot be satisfied except by the mechanism you are not testing is not a weak metric; it is a different experiment wearing the right name.** Three sittings and six slots went into firing it, and the defect was visible in the metric's own sentence on the day it was written.

---

## Candidate claims (contract block)

**I propose; the operator's verification ledger decides. I assign no verification status, no ledger status and no `L`-number to anything.** Twelve blocks, identical in content to `analytics/daily-research/2026-12-06-analyst-claims.json`, whose field set I checked programmatically against the 12-05 file: same eight fields on every block, valid JSON.

```json
{"candidate_claims": [
  {"claim_text": "At commit a4365762 this repository holds 61 distinct italaw document-tier locator strings, of which 14 are title-bearing; of those 14, five carry a designation of their own matter inside the locator string and nine do not, and none of the four title-bearing locators held for ICSID Case No. UNCT/20/6 carries that case number or the Einarsson caption.",
   "source_url": "https://www.italaw.com/sites/default/files/case-html-files/italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html",
   "supporting_locator": "Census run with python3 -I over the whole working tree at commit a4365762, 2026-12-06 11:22Z-11:23Z, on the patterns case-html-files/([A-Za-z0-9._%-]+), case-documents/([A-Za-z0-9._%-]+) and the bare form italaw[0-9]+_[A-Za-z0-9._-]+.html. The five self-attesting are italaw171182 (Hydro-v-Albania-I), italaw1827155 (Eurohold-and-Euroins-v-Romania), italaw11114 (Almasryia), italaw16261 (Rand-Investments-v-Serbia) and italaw1827237 (Fornan-v-Spain). The nine non-self-attesting include all four UNCT/20/6 locators: italaw182556, italaw170838, italaw182413, italaw182562. No body was opened at italaw.com, which is under standing relay prohibition in this project"},

  {"claim_text": "This repository has held since 2026-08-17 and 2026-08-21 two web-search result blocks at italaw page-tier URLs (italaw.com/cases/documents/NNNNN) whose own result titles carry a document designation - 'RER-04 Expert Report of the Brattle Group | italaw' at /10912 and 'Hela Schwarz GmbH v. People's Republic of China, Procedural Order No. 1 | italaw' at /6663 - and the second also carries the case caption.",
   "source_url": "https://www.italaw.com/cases/documents/6663",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "`Hela Schwarz GmbH v. People's Republic of China, Procedural Order No. 1 | italaw` — `https://www.italaw.com/cases/documents/6663`.",
   "supporting_locator": "analytics/daily-research/2026-08-21.md:821 and analytics/daily-research/2026-08-17.md:430, read at working tree 30948313, 2026-12-06 11:34Z. Carrier counts at that pin: cases/documents/6663 2 files, cases/documents/10912 7 files. Neither page was opened by any seat and neither is opened by me; ICSID Case No. ARB/17/19 is zero-budget in this project by standing direction and nothing here is research into that matter. The matter membership of /10912 was expressly refused by this council's own ruling 0817-R10 at analytics/daily-research/2026-08-17.md:792"},

  {"claim_text": "This repository holds exactly one assertion mapping an italaw page-tier id to a file-tier id - cases/documents/6663 to PDF italaw11394 - and the same tree contradicts that document's designation, calling it 'PO No. 3' at one locus and 'Procedural Order No. 1' at another; no seat has opened either document.",
   "source_url": "https://www.italaw.com/cases/documents/6663",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "procedural",
   "assertion_status": "lead",
   "supporting_quote": "Sources: PO No. 3, <https://www.italaw.com/cases/documents/6663> (PDF italaw11394)",
   "supporting_locator": "working/gap-bridge-2026-08-29.md:148, against analytics/daily-research/2026-08-21.md:821; both read at working tree 30948313, 2026-12-06 11:34Z. italaw11394.pdf returns 1 file in this tree. The mapping is recorded as ASSERTED AND CONTRADICTED, not as confirmed, and it carries its own GAP-UNRESOLVED slug"},

  {"claim_text": "Every italaw case-index result block ever recorded in this repository - six, across cases/10055, cases/13154, cases/11988, cases/11573, cases/9929 and cases/8154 - carries the party caption and the ICSID case number in the block's own title.",
   "source_url": "https://www.italaw.com/cases/9929",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "AHG Industry GmbH & Co. KG v. Republic of Iraq, ICSID Case No. ARB/20/21",
   "supporting_locator": "Enumerated by hand from the seven distinct backticked result-block titles containing the literal '| italaw' in this tree at working tree 30948313, 2026-12-06 11:34Z, plus the ARB/20/21 block quoted verbatim at analytics/daily-research/2026-12-04-analyst-memo.md:35 and the UNCT/20/6 block recorded on branch origin/council/2026-12-05. Four of the seven are case-index blocks; two are page-tier blocks; one is a taxonomy page titled 'Investment Treaties | italaw'. No page was opened at any host"},

  {"claim_text": "Applying a pre-firing eligibility test to every matter in this corpus for which this repository holds a title-bearing italaw document locator, five matters pass the hit-side gates (Hydro v. Albania ARB/15/28, Eurohold v. Romania ARB/24/18, Almasryia, Rand Investments v. Serbia, Fornan v. Spain), of which four carry titles that the 2026-12-05 sitting's form-book screen convicts and the fifth was fired on 2026-12-05; no matter available to this council is covered at all three document tiers.",
   "source_url": "https://www.italaw.com/sites/default/files/case-html-files/italaw171182_Hydro-v-Albania-I_Decision-on-Application-to-Dismiss-the-Revision-Application-under-ICSID-Arbitration-Rule-4_2023-03-29.html",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "italaw171182_Hydro-v-Albania-I_Decision-on-Application-to-Dismiss-the-Revision-Application-under-ICSID-Arbitration-Rule-4_2023-03-29.html",
   "supporting_locator": "Gates applied at working tree a4365762 (11:22Z-11:23Z) and cf884d8c (11:29Z-11:31Z), 2026-12-06. Gate C failures verified per matter: no italaw.com/cases/documents/NNNNN id is attested to UNCT/20/6 (10912 refused at 0817-R10), to ARB/20/21, to ARB/15/28, to ARB/24/18, to Almasryia, to Rand v. Serbia or to Fornan v. Spain. Gate D failures: the PDF-tier locators italaw1827069.pdf, italaw171339.pdf and 180343.pdf are unattributed, and analytics/daily-research/2026-08-16.md:587 says of the first that 'Its case, its date, its parties and every word of its body are unknown to me.' The only fully covered matter is ICSID Case No. ARB/17/19, which is zero-budget by standing direction and was refused at Gate 0. No body opened; no arm fired"},

  {"claim_text": "The 2026-12-03 firing that generated this project's L352 observation fails the same in-result matter-attestation condition its own metric imposes: the returned locator italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html carries no case number and no caption in its path, and its attribution to ICSID Case No. UNCT/20/6 rested on the query that produced it having been an Einarsson-family query - the inference this council refused at ruling 0817-R10 as 'ranking is not carriage'.",
   "source_url": "https://www.italaw.com/sites/default/files/case-html-files/italaw182556_Rebuttal-Memorial-on-Jurisdiction-Merits-and-Damages_2024-05-31.html",
   "access_status": "unavailable",
   "source_authority": "unknown",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "Scored IN-MATTER only where the result's own title or URL path attests the matter",
   "supporting_locator": "The metric is quoted from analytics/daily-research/2026-12-04-analyst-memo.md:25. The locator's provenance is at analytics/daily-research/2026-11-29-analyst-memo.md:25 and :62, whose own D mark reads 'not retrieved; body UNREAD'. The refused inference is at analytics/daily-research/2026-08-17.md:792. All read at working tree 30948313, 2026-12-06 11:30Z. A better, non-ranking route now exists and is in-tree rather than in-result: designation-and-date match against the matter's own register, attested today at analytics/fetch-results/2026-12-06-daily.json records[4].excerpt"},

  {"claim_text": "Under a three-limb attestation standard - the carrier's own attested words must bear on jurisdiction or admissibility; a primary carrier is admitted at one host and a secondary carrier requires two or more independent hosts; each counted host must carry the proposition in its own words at a held pinpoint - ICSID Case No. UNCT/20/6's ring-3 inventory is FOUR carriers with ONE named doctrine, and the NAFTA Articles 1116(2)/1117(2) three-year limitations bar is EXCLUDED on the second limb rather than omitted.",
   "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "Rebuttal Memorial on Jurisdiction, Merits, and Damages (May 31, 2024) English (Original)",
   "supporting_locator": "analytics/fetch-results/2026-12-06-daily.json records[4].excerpt, status 200, bytes 106084, find '(Original) Rebuttal Memorial', fetched 2026-12-06T11:20:06Z, run 47643187125, control_ok true, void false. The four admitted carriers and their artefacts: the NAFTA Article 1121 waiver objection (secondary, two hosts, SPAN-ABSENT, analytics/daily-research/2026-06-23.md:47); ICSID's own chronology of the 3-13 March 2025 hearing on jurisdiction and the merits (primary, analytics/fetch-results/2026-10-19-daily.json records[4].excerpt); and the register designations Counter-Memorial on Jurisdiction, Merits and Damages (analytics/fetch-results/2026-12-04-daily.json records[5].excerpt) and Rebuttal Memorial on Jurisdiction, Merits, and Damages. Both doctrines remain UNDECIDED and no disposition is read from anything. The standard is PROPOSED, not adopted; nothing was built and no ledger entry was amended"},

  {"claim_text": "The figure of four independent hosts for the NAFTA Article 1121 waiver-consistency objection in ICSID Case No. UNCT/20/6, derived by both seats on 2026-12-05 from analytics/insights.jsonl source arrays, is an aggregation across whole insight entries; at the level of the sentence that carries the ring-3 proposition the hosts are TWO - the UNCTAD Navigator case page and one Jus Mundi Procedural Order No. 10 document page - and this repository holds no quoted span from either host for the objection.",
   "source_url": "https://jusmundi.com/en/document/decision/en-theodore-david-einarsson-harold-paul-einarsson-and-russell-john-einarsson-geophysical-service-incorporated-v-government-of-canada-procedural-order-no-10-monday-8th-july-2024",
   "access_status": "unavailable",
   "source_authority": "official_secondary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "The researcher did not verify the text of NAFTA Article 1121 directly; the waiver requirement characterisation is sourced to Jusmundi/UNCTAD and should be confirmed against the treaty text when the award issues.",
   "supporting_locator": "analytics/daily-research/2026-06-23.md:103, with the ring-3 bullet and its sole href at :47; read at working tree 30948313, 2026-12-06 11:31Z-11:32Z. Screened at that pin: 1121 158 occurrences across 46 files; efilablog 3 files and 4328312 4 files, both occurring at 2026-06-23.md:43 which is the RING 1 bullet; geophysical-service 12 files, its occurrence on line 47 being a fragment of the jusmundi.com slug and not the www.international.gc.ca URL. No body was opened at jusmundi.com or investmentpolicy.unctad.org and nothing is asserted about what either says"},

  {"claim_text": "The ICSID register for UNCT/20/6 attests a published document designated 'Canada's Rejoinder on the Merits' dated November 1, 2024, whose designation names the merits and not jurisdiction, so it is not a ring-3 carrier on a standard built on register designations.",
   "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Canada’s Rejoinder on the Merits (November 1, 2024) English (Original)",
   "supporting_locator": "analytics/fetch-results/2026-12-06-pm.json records[1].excerpt, status 200, bytes 106084, find '(November 1, 2024)', fetched 2026-12-06T11:28:13Z, run 47643941862, control_ok true, void false. Row fired by the chairman, not by me; read as a landed file at working tree cf884d8c, 11:29Z. The engine synthesis refused on 2026-12-05 and again today asserted a 'Rejoinder Memorial of 1 November 2024'; the register's designation differs and the synthesis remains refused in full and adopted nowhere. No body opened; G16 bars any disposition reading"},

  {"claim_text": "Re-run at commit 30948313 on 2026-12-06, the figure banked at STATE_OF_THE_ANSWER.md:1864 - that a git grep for the phrase '\"investment\" can reasonably include intellectual property rights' returns exactly one file - is false: it returns three, the two additional carriers being this council's own later records of the ruling that struck the quotation.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/STATE_OF_THE_ANSWER.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "returns **exactly one file: this one.**",
   "supporting_locator": "STATE_OF_THE_ANSWER.md:1864, banked at commit f94ea71. Re-run: git grep -l -F '\"investment\" can reasonably include intellectual property rights' at commit 30948313, 2026-12-06 11:33:11Z, returns STATE_OF_THE_ANSWER.md, analytics/daily-research/2026-08-26.md and analytics/optimization-log.md. This is a second, directly observed instance of the 1205-C1 mechanism - a figure correct at its pin, falsified by this council's own later corrective edit to the file it measures - which 1205-C1 could only reach by inference because git was barred to that seat"},

  {"claim_text": "Re-run at commit 30948313 on 2026-12-06, the figure banked at STATE_OF_THE_ANSWER.md:843 understates its own finding: the state file has no COUNCIL UPDATE block for 2026-10-07, 2026-10-11 or 2026-10-12, three dates for which this repository holds full daily records of 1836, 2471 and 2352 lines, and the banked sentence names only two of the three.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/STATE_OF_THE_ANSWER.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "returns 10-10, 10-09, 10-08, 10-06, 10-05 and **no 10-11 and no 10-12**",
   "supporting_locator": "STATE_OF_THE_ANSWER.md:843. Re-run: grep -o 'COUNCIL UPDATE — 2026-10-[0-9][0-9]' STATE_OF_THE_ANSWER.md | sort -u at commit 30948313, 2026-12-06 11:33:11Z, returns 24 distinct dates spanning 2026-10-05 to 2026-10-31 with 10-07, 10-11 and 10-12 absent; wc -l on analytics/daily-research/2026-10-07.md, 2026-10-11.md and 2026-10-12.md gives 1836, 2471 and 2352. The blocks are NOT back-filled and must not be; the measured gap is reported as a gap"},

  {"claim_text": "A monitored-author web-search check on Anthea Roberts, fired on 2026-12-06 before any other query and restricted to ejiltalk.org, surfaced no new post: the newest item in the ten returned blocks is 'UNCITRAL and ISDS Reform: Moving to the Delivery Phase', a title this repository already carries across 17 files, and the author page itself was not opened.",
   "source_url": "https://www.ejiltalk.org/author/aroberts/",
   "access_status": "unavailable",
   "source_authority": "academic_secondary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "WebSearch result set, 2026-12-06, search 1 of 3 and the only one fired; query 'Anthea Roberts ISDS reform' with allowed_domains ejiltalk.org. A null has no carrying span, so supporting_quote is null. The evidence is my own enumeration of all ten returned blocks, every one a UNCITRAL ISDS-reform post or the author index page. Prior-art counts at working tree 30948313, 11:34:15Z: 'Moving to the Delivery Phase' 17 files, 'moving-to-the-delivery-phase' 10, 'Taylor St John' 3, 'plurilateral-investment-court' 1, 'agenda-widening' 1, 'Hastening slowly' 0 - the last being the only new title-level string, undated in the block and not dated by me. No body opened at ejiltalk.org, so this is a search-level negative and not a statement about the site. The engine's volunteered synthesis about UNCITRAL Working Group III's reform products, the advisory centre, and China's and South Africa's submissions is refused in full, adopted nowhere, and transcribed in the memo's reject list so a successor can detect reproduction"}
]}
```

**END OF ANALYST MEMO — 2026-12-06.**
