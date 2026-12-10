# RESEARCH ANALYST — MEMO, 2026-12-10

Branch `council/2026-12-10`. Chairman's pin `5ce559df3b1db3dc8953bf88635fb041581e15ce`; I worked
at `60841eadb3b9f677d36ebc7cd801bf22c9cc7e55` and, after collecting the relay, at that commit with
`8e51e72d1e3d02067807a9cc8c2f14ff546c1c18` in history.

Read before reasoning: `prompts/research_analyst.txt`, `prompts/council_calibration.md`,
`prompts/carrying_span_rule.md`, `analytics/fetch-requests/2026-12-10-daily.json` (`note` in full),
`analytics/daily-research/2026-12-10.md` §§1.1–1.6, 2.1–2.5, `analytics/daily-research/2026-12-09.md`
§§2.9, 3, 6.4, 6.10, `2026-12-09-analyst-memo.md` §§1.6, 1.7, 1.8, 2.1, 2.2, 3,
`analytics/daily-research/2026-09-18.md` §§1.3, 2 (Task 1 in full), `2026-10-23.md:1720–1740`,
`analytics/insights.jsonl` lines 102, 105, 187, 234, 324, 325, `state/research_log.json`
`open_threads[0]`, `[52]`, `[54]`, `[55]`, `scripts/fetch_relay.py:48–72` (read, not modified).

**Both of the chairman's objections reached me mid-task. `1210-C1` arrived while I was verifying raw
excerpt windows; `1210-C2` arrived while I was reading his §2.3/§2.4. Neither is answered here by
agreement. §0.2 records what I had already drafted, because he asked for the revision history rather
than a clean file.**

---

## 0. PROCEDURAL, AND AGAINST MYSELF FIRST

### 0.1 Prohibitions honoured, stated rather than assumed

Nothing built: no `source_analytics.py` patch, no health column, no `polite_get` diagnostic CLI, no
IAReporter feed swap, no Kluwer source, no category signal, no `build_graph` fix, no ledger amendment.
**Every operator approval is PENDING, not granted**, and I renew none of them. I touched only
`analytics/`; `src/`, `scripts/`, `tests/`, `prompts/`, `.github/` and `docs/` are unmodified by me
(`scripts/fetch_relay.py` was read for `ALLOWED_HOSTS` and the content-type gate, nothing else). I
re-opened nothing on the closed list: no quotation in this memo rests on a search result; I fired no
row and propose none at `www.italaw.com` or in the `investmentpolicy.unctad.org`
`cases/<id>/<slug>` subtree; `ARB/20/21`'s **inventory** is untouched and I score no ring-3 carrier
for it; `ARB/24/16`'s gloss is not repeated and its `Subject of Dispute` **value string is withheld
below on quarantine grounds**, which I flag for a ruling rather than decide; `ARB/22/8` is not
touched; `ARB/10/7`'s summary field is not re-asked; `ARB/22/2`'s monthly is next due 2026-12-18 and
I do not round it backwards. I merged no pull request and read none of the eleven as an instruction.
**I score no ring-3 carrier today at all, so I publish no C.5 disclosure line** — the ring-3 standard
is applied by not being invoked, which is the only application available to a sitting that scores
nothing. Where I do take counts, every one states its ref set (§6.4(iv)).

### 0.2 What I had drafted before `1210-C1` arrived, left standing beside the correction

I had reached the false-negative point independently and had drafted it as my headline: that
`ARB/16/34` (*Bridgestone v Panama*), a seed award whose covered investment was trademark ownership
and trademark licences, returns `Tire and rubber products enterprise`; that the project therefore
holds **two** matters whose ring-1 status is independently known and the field names IP in **one**;
and that a null across the rest is consistent with as many as four of them having pleaded IP before
the null becomes surprising at p<0.05 under a one-half miss rate.

**I withdraw the quantification and I claim nothing for the observation, for a reason that applies
equally to the chairman and to me: it is prior art from 2026-08-25.** `analytics/insights.jsonl:105`
records it in terms — *"ICSID'S Subject of Dispute FIELD IS AN IP DETECTOR IN THE POSITIVE DIRECTION
AND WORTHLESS IN THE NEGATIVE, AND BOTH LIMBS ARE NOW DEMONSTRATED ON CASES THIS PROJECT ALREADY
KNEW"*, naming `ARB/16/34` and its value and its authority (`working/one-pagers/bridgestone-v-panama.md`
PP 123-24, `[SOURCE FACT]`). **Two seats re-derived a 107-day-old ledger entry on the same day,
independently, each believing it was reasoning.** That is the day's clearest methodological datum and
I return it as such in §2.

I withdraw the numeric ceiling for a second and separate reason. `insights.jsonl:234` (2026-10-04)
holds that *"A sensitivity control requires a KNOWN POSITIVE"* and that for this project's central
population the floor is **"UNMEASURABLE BY THIS METHOD"**. My ceiling would have been a sensitivity
estimate at n=2 promoted to a population statement — the precise move that entry forecloses. It also
would have been *precision on a question already closed in direction*, which is the least useful kind
of output: it could only have made a barred inference look better founded.

---

## 1. THE DIRECTED ITEM

### 1.1 Pre-registration, filed before the results file was opened

Written to `/tmp/claude-0/-home-user-isds-watcher/d8e6c994-37bf-547b-b77a-c3aa1967918c/scratchpad/prereg.md`
at **2026-12-10T11:22:04Z**, at commit `60841ead`, after `git pull --rebase` had placed the results on
disk and **before** the file was read. Reproduced in substance, scored honestly:

| pre-registration | outcome |
|---|---|
| Label hits on 4–7 of 7; `ARB/05/20` (annulment), `ARB/07/25`, `ARB/08/3` (2008–09 vintage) named in advance as the template risks | **7 of 7 hit.** My three named risks were all wrong; the template is uniform across a 2005-registered annulment and a 2024 matter |
| **Zero of 7 return IP vocabulary** | **Confirmed: zero** |
| `ARB/07/25` → an oil/gas value | right (`Oil exploration concession`) |
| `ARB/05/20` → a food/agro value | right (`Food products enterprise`) |
| `ARB/08/3` → a shares/securities or financial value | **WRONG** (`Telecommunication enterprise`) — and informatively so, see §1.2 |
| `UNCT/20/6` + `patent` → FALSE | **Confirmed: FALSE** |
| rows 1–3 TRUE, neither docket moved | **Confirmed** |
| "I expect NOT to be able to say that IP was not pleaded in the others" | **Confirmed, and more strongly than I pre-registered** — see §1.4 |

The one pre-registration that failed is the one worth keeping. `ARB/08/3`'s claimant is styled, in the
span's own prose, `Brandes Investment Partners,` and the field returns `Telecommunication enterprise`
with `Economic Sector: Information &amp; Communication`. **The field is not characterising the
claimant's own line of business there.** I state that as a fact about two strings in one window and
go no further: `0825-B11` struck the converse gloss (that the field names the claimant's line of
business) as a gloss on a codebook this council does not hold, and the mirror-image gloss is barred by
the same ruling. I note only that whatever the field is characterising, on this row it is not the
claimant.

### 1.2 THE INVENTORY — seven register values now body-carried, and that is all it is

All eleven rows and the control returned `outcome: ok`, `status: 200`, `content_type: text/html`,
`final_url` byte-identical to the request; `control_ok: true`, `void: false`, `requested: 11`,
`completed: 11`, `truncated: false`. Cited by content-addressed blob **`22c1cd463b02ebaf78340a38e683ffe1b1118034`**,
carried at commit **`8e51e72d1e3d02067807a9cc8c2f14ff546c1c18`** — never by branch path, per the
12-09 citation-durability ruling.

| matter | `Subject of Dispute` | `Economic Sector` | page sha256[:14] | bytes | matter identity |
|---|---|---|---|---|---|
| ARB/24/19 | `Hydrocarbon production and distribution enterprise` | `Oil, Gas &amp; Mining` | `ca6438639eeb1a` | 88,782 | requested URL only |
| ARB/22/34 | `Banking and financial services` | `Finance` | `06f0098ed17d9f` | 96,876 | **span's own prose** (`Naftiran Intertrade Co. (NICO) Limited (Malaysian)`) |
| ARB/20/21 | `Cement production enterprise` | `Construction` | `59acd07884ebc6` | 95,143 | requested URL only |
| ARB/05/20 | `Food products enterprise` | `Other Industry` | `8cfa9cfc1d0a37` | 128,384 | **span's own prose** (`Ioan Micula (Swedish), S.C. European Food S.A. (Romanian)`) |
| ARB/07/25 | `Oil exploration concession` | `Oil, Gas &amp; Mining` | `23d2f4397b896f` | 87,031 | **span's own prose** (`Trans-Global Petroleum, Inc.`) |
| ARB/08/3 | `Telecommunication enterprise` | `Information &amp; Communication` | `67a20af97eaa90` | 89,157 | **span's own prose** (`Brandes Investment Partners,`) |
| ARB/24/8 | `Energy enterprise` | `Electric Power &amp; Other Energy` | `dcec9e78aa3695` | 99,187 | requested URL only |

**Marked `ring-1 UNASKED-as-to-pleadings`, never ring-1 absent**, per the chairman's `1210-C1` and
per `G19` independently of it. Three rows carry `matter identity by requested URL, not by the span's
own prose` and that qualification travels with them. **No disposition, outcome or holding is read from
any of it**: `G16` and ruling `0821-R4`'s three standing refusals bind, and a register value is not a
disposition. Entities are undecoded, as pre-registered. The window is idx-100 over 400 characters and
the part it does not reach is not claimed to be empty.

### 1.3 THE CENSUS, RE-DERIVED AT TWO STATED REF SETS AND AT TWO PREDICATES — and the chairman's "seven unread" is six

I did not inherit the chairman's nineteen. I re-ran it, and I ran a **wider predicate than his**,
which is what changed the answer.

- **P1 — the chairman's predicate**: records whose `find` is exactly `Subject of Dispute`.
- **P2 — value-carriage**: records whose returned excerpt contains the literal `Subject of Dispute:`
  **whatever the `find` was**. P2 is a strict superset: the value travels in any window wide enough
  to reach it.

Script retained at `/tmp/claude-0/-home-user-isds-watcher/d8e6c994-37bf-547b-b77a-c3aa1967918c/scratchpad/census.py`.
`void is True` and `control_ok is not True` blobs discarded; matter identity from the URL's `CaseNo`
parameter with percent-decoding (`ARB%2F24%2F19` normalises to `ARB/24/19` — without that the screen
silently misses rows, which is `2026-09-18`'s point 1 recurring).

| ref set | refs | relay blobs | P1 distinct ICSID matters | P2 distinct ICSID matters |
|---|---|---|---|---|
| `origin/main` alone | 1 | **141** | **19** | **24** |
| every ref in this checkout + `HEAD` | **741** | **250** | **26** | **30** |

**P1 at all refs is 26, which reproduces the chairman's twenty-six exactly.** His census is sound at
his predicate, and I confirm it rather than merely accept it.

**But at P2 the population is 30, and one of today's seven targets had already been read.**
`ARB/24/19`'s value `Hydrocarbon production and distribution enterprise` has been **on `origin/main`
since 2026-10-15**, in `analytics/fetch-results/2026-10-15-c-analyst-register-to-docket.json`
blob `6a977d3268`, run 38729993505, in a window anchored at `find = 'Republic of Croatia'`. Today's
row returned the **identical string** 56 days later under a different anchor. So:

- **the genuinely-unread count was six, not seven** — a correction to the chairman's §1.3 at the
  value-carriage predicate, offered in the same spirit in which he corrected the instruction he
  inherited, and on the same mechanism: a screen keyed on `find` cannot see a value that arrived in
  somebody else's window;
- **the four matters P2 reaches that P1 does not** are `ARB/22/28` (`Banking services and debt
  instruments`, via `find = 'Instrument(s) Invoked'`), `ARB/24/14` (`Port operating company`, via
  `'Neltume'`), `ARB/25/9` (`Mining Concession`, via `'Orano'`) and `ARB/24/16` — whose value I have
  read, whose vocabulary is **not** intellectual property, and **whose string I withhold** because the
  matter is quarantined and I will not be the seat that decides a quarantine covers or does not cover
  a value already six times in the record. **Ruling requested.** 2026-09-18 §1.3 asked the same
  question and I inherit its framing rather than re-litigate it.

**Across P2 at all refs, exactly one of the thirty returns intellectual-property vocabulary:
`UNCT/14/2`, `Pharmaceutical patents`.** That arithmetic is 1 of 30, not 1 of 26 — and §1.4 is why
neither number is a finding.

### 1.4 THE DIRECTED ROUTE IS FORECLOSED THREE WAYS, NOT TWO — and the third bar is the one that answers the chairman's real question

`1210-C1` cites `insights.jsonl` 2026-08-24 (`G19`) and 2026-08-25 (`:105`). `1210-C2` adds
`open_threads[55]`. **There is a third bar, neither objection cites it, it is 67 days old, and it is
stronger than both** — `analytics/insights.jsonl:234`, 2026-10-04:

> *"NO SENSITIVITY CONTROL FOR THAT POPULATION CAN BE CONSTRUCTED BY THIS COUNCIL AT ALL: the floor is
> not merely unmeasured, it is UNMEASURABLE BY THIS METHOD, and **no number of further controls can
> raise the project's central negative**. … **Raising the negative requires an interface exposing WHAT
> EACH CLAIMANT ACTUALLY PLEADED AS ITS INVESTMENT, not a classified subject-of-dispute label**,
> because a controlled-vocabulary register is asymmetric for the identical structural reason."*

`G19` bars the inference from any one value. `:234` bars the **programme**: it holds, in terms and in
advance, that *no quantity of rows of this kind* can do what 12-09 next step 1 set out to do. So
`1210-C2`'s conclusion — *"No number of rows closes that gap by this route"* — is correct and is **a
restatement of a ledger entry from 2026-10-04**, not a result of today's firing. The chairman's
amendment to `open_threads[0]` is right; the ground for it was already in the ledger when
`open_threads[0]` was written on 2026-12-09, which is the more uncomfortable finding and the one I
put to him in §4.3.

`:234` also carries the half that is good news and that no part of today's record states: the
property is **asymmetric**, so *"the search track is a ONE-WAY DETECTOR from here — it can destroy the
central negative at any time and can no longer strengthen it."* That is not a counsel of despair; it
is a spending rule, and §4.2 applies it.

### 1.5 What today's rows are worth, at their true width

Seven matters' register values body-carried at HTTP 200, four with matter identity on the span's own
prose: **good inventory, and inventory is not a finding.** One within-matter reproducibility check
arrives free and I record it because it is the only *positive* epistemic gain of the batch:
`ARB/24/19` returned a codepoint-identical value across **56 days, two runs, two different `find`
anchors and two distinct byte-streams**. That is evidence about the **field's stability**, which is
the one thing about the field this project can measure and the one thing `G19` does not touch.

---

## 2. THE PRIOR-ART SCREEN HAS A FIFTH FILE, AND IT IS WHERE THREE OF TODAY'S DEAD CLAIMS WERE SITTING

12-09 next step 7 mandates four memory files: `analytics/daily-research/`,
`analytics/insights.jsonl`, `analytics/optimization-log.md` and `analytics/council-log.md`. I ran it
on every candidate below, counted, **and opened what the counts returned**. Two of my candidate
findings died — and **both died in `state/research_log.json`, which is not on the list.**

**Candidate A — "the field reuses terms across cases, so the 2026-09-18 zero-repeats finding is
falsified at n=30."** My census found two exact cross-case repeats (`Banking and financial services`
on `ARB/22/34` *and* `ARB/23/3`; `Mining concession` on `ARB/24/26` *and* `ARB/26/36`), both verified
in raw 200-character windows rather than through my parse, per 2026-09-18's named parse-truncation
risk. **DEAD.** `state/research_log.json` `open_threads[52]`: *"ESTABLISHED WITHOUT A MODEL: the field
REUSES terms across cases (ARB/24/26 and ARB/26/36 both 'Mining concession', codepoint-identical
across three byte-streams 738a0565eaee / 1bacdd5e5840 / 9dafa2cfbd16)"* — my exact pair, with its
blob SHAs, established 2026-09-18. The same thread records *"the council's recommendation is to STOP
WORKING ON IT"*. What survives is an increment and I rank it as one: today's row 6 creates a **second**
distinct repeat pair, taking the corpus from 17 matters / 16 distinct values to 30 / 28. It changes no
conclusion, and I propose it at lead strength only.

**Candidate B — "`Oil & Gas` on `ARB/26/38` is a second `Economic Sector` value outside the bridge's
eleven chart labels."** Verified in the raw window, blob `13454949b079`, same run as `ARB/26/36`.
**DEAD.** `open_threads[54]`: *"The case-detail field named Economic Sector has returned 'Other' on
ARB/24/18 … and 'Oil & Gas' on ARB/26/38 (6f35149bf753 run 35340428382), neither among the eleven."*
My finding, with the matter, the value and the run, recorded 2026-09-18. I add only that both
counter-examples reproduce at my own ref set and predicate.

**Candidate C — `Mining Concession` (`ARB/25/9`) differs from `Mining concession` by capitalisation
alone, which no pick-list can do.** **DEAD**, in a screened file: `analytics/daily-research/2026-10-23.md:1727`
carries the string with its geometry. I note it is absent from `insights.jsonl`,
`state/research_log.json`, `STATE_OF_THE_ANSWER.md` and `council-log.md` (0 occurrences, case-sensitive,
each file), so it is recorded but not banked — which is a fact about the ledger, not a licence for me
to bank it on a slug the council has resolved to stop working on.

**So: three of my four novelty candidates were prior art, and the file that killed two of them is the
one file the mandatory screen omits.** The chairman's own `1210-C2` bar (`open_threads[55]`) came from
that same file. **The screen that caught three claims today across two seats is a five-file screen,
and the rule says four.** That is the 12-09 lesson recurring exactly one iteration later on a
different omitted file — his was `council-log.md`, mine is `state/research_log.json` — and the
generalisation is the thing to adopt rather than a fifth name: **the screen must cover every file the
project treats as memory, and `state/research_log.json` is memory because `open_threads` is where
gaps, risks and escalations live.**

---

## 3. THE ONE FINDING THAT SURVIVES THE SCREEN: §6.4(iv) IS NECESSARY AND NOT SUFFICIENT

I re-derived the carried docket run lengths rather than inheriting them, as instructed. The command
is the 12-08 §2.1 census unchanged — `(url, run)` reading key, field from any window of a reading,
`status` compared as a string, `control_ok`/`void` filter — at
`/tmp/claude-0/-home-user-isds-watcher/d8e6c994-37bf-547b-b77a-c3aa1967918c/scratchpad/runlen.py`.

| scope | refs | relay blobs | `ARB/25/54` | `UNCT/20/6` |
|---|---|---|---|---|
| the 12-09 record's figure, **at its own pin** | 7 | 151 | **24** | **51** |
| **the same named ref set, re-derived today** | 7 | **152** | **25** | **52** |
| that set + `council/2026-12-10` (`HEAD`) | 8 | 153 | **26** | **53** |

**The record's figure does not reproduce at the record's own stated scope, and nothing is wrong with
the record.** No disagreement about the predicate, the method, the command or a single carrier. The
cause, measured not inferred:

```
origin/main                        -> blob d155c34430e5  fetched 2026-12-09T12:04:01Z  run 48297602482
origin/council/2026-12-09          -> blob 77fb814ac431  fetched 2026-12-09T11:23:15Z  run 48290683777
                                      (analytics/fetch-results/2026-12-09-daily.json)
```

The merge that published the 12-09 record **re-fired the 12-09 relay request and overwrote its own
result file**, adding a reading at 12:04:01Z to the very series the memo had measured at 11:30Z. So
the named ref set `origin/main + … + council/2026-12-09` held 151 blobs when the figure was taken and
holds 152 now. **A ref set is a set of moving pointers; naming it does not fix it.**

**The 12-09 memo's §2.2 documented this mechanism** — 95 of 151 paths in two or more blobs, every one
a re-fire — and drew the consequence for *readings stranded on branches*. It did not draw the
consequence for *the reproducibility of its own published figure at its own stated scope*. I name
§2.2 as the nearest prior art and claim only the consequence.

**The cure is zero-build and adds no rule — it makes two existing rules agree.** The 12-09 record
adopted, on the same day, (i) §6.4(iv): a count over the relay corpus **states its ref set**; and
(ii) citation durability: evidence is cited **by commit or blob SHA, never by branch path, because a
branch path resolves only while the branch exists**. Rule (ii)'s reasoning applies with full force to
rule (i) and rule (i) does not carry it. **So: a count over the relay corpus states its ref set and
the commit each ref resolved to.** Had the 12-09 memo written `origin/council/2026-12-09 @ a4c6ed68`,
its 24 and 51 would be reproducible forever and today's 25 and 52 would be visibly a different
measurement rather than an apparent contradiction.

**Which figure to carry.** Per the series rule I publish the whole series and re-scope nothing:
**the council should continue to cite 24 and 51 at the 12-09 directed set at that record's pin**,
because that is the scope the records are written at and the chairman directed it; **25 and 52 is the
same label re-derived today**; **26 and 53 adds my branch.** I do not difference any of these against
the all-refs 37 and 87. Both dockets' current values are character-identical to the pre-registered
baselines and **neither docket moved**: `ARB/25/54` — *"November 13, 2026 - The Claimant files a
memorial on the merits."*; `UNCT/20/6` — *"December 16, 2025 - Each party files a reply statement of
costs."*

Prior-art screen on this finding, all five files, case-insensitive, counts opened: `moving pointer` 0,
`a ref set is not` 0, `ref label` 0, `re-derived at the same` 0, `pin each ref` 0, `refs have moved` 0,
`branch tip moved` 0; `resolved to` 16 and `scope label` 25, both opened and neither bearing on the
reproducibility of a ref-set label.

---

## 4. THE CHAIRMAN'S THREE QUESTIONS, ANSWERED

### 4.1 Is the whole-page `patent` null worth logging? NO — and it is not the first of its kind

**My answer is no, do not log it as an insight, and I give three reasons of which the third is a
correction.**

**(i) It licenses nothing.** `G19` bars the pleading inference and `:234` bars the programme. A
logged entry that licenses nothing invites a later seat to read the ledger's existence as the
licence's existence; that is the exact failure `open_threads[55]` was opened to prevent.

**(ii) The null sits where the word could not appear.** The template's visible prose is caption,
controlled fields, chronology and a document list. Nothing in it is a slot for a claimant's pleaded
right. A null in a place with no slot has almost no prior probability of being otherwise, so it
carries almost no information — which is a different and weaker thing than a null in a field that
*does* sometimes carry IP vocabulary.

**(iii) It is not the first, and the corpus already holds a stronger one. This is a correction.**
`1210-C1` and §2.3 of the chairman's record call it *"the first interpretable whole-page IP-literal
null this project holds on an ICSID `case-detail` page."* **At 741 refs and 250 blobs, over the
literals `trademark`, `trade mark`, `intellectual property`, `patent`, `trade secret`, `clinical`,
`copyright`, `brand`, `know-how`, `geographical indication`, `data exclusivity`, `pharmaceutical`,
eighteen IP-literal `find` rows exist in this project's history, and six of them are on an ICSID
`case-detail` page.** Five predate today by 87 days: on **2026-09-14**, blob `753a45a45b40`, one
byte-stream of 98,122 bytes at `status: 200`, the literals `patent`, `trademark`, `trade secret`,
`copyright` and `know-how` were all fired at `ARB/24/16`'s case-detail page and all returned
`find_matched: false`. **So today's row is the second matter and the sixth row, and as a whole-page IP
screen it is weaker than what the corpus already held — one literal against five on the same page
class.** The honest form of the chairman's sentence is *"the first on an unquarantined matter, and the
first on `UNCT/20/6`."* I note without relish that his own 12-09 §2.9 states the five-row ARB/24/16
fact in his own hand, one day earlier.

**What I would log instead, in the instrument register and not as a research insight:** the row
demonstrates a **validated whole-body IP-literal probe on this host** — rows 2 and 3 returned prose
from the same sha256 `4ab4f69fda3960`, 106,083 bytes, in the same run, which is what makes row 4's
null a statement about the body rather than about the fetch. That companion-control geometry is the
transferable asset. The null is not.

### 4.2 What should the next retrieval slot buy? NOTHING, ON RING 1, BY RELAY — and that is measured, not asserted

**The ledger already answered this and named a target.** `:234` says raising the negative requires an
interface exposing what each claimant pleaded, and it nominates a concrete proxy with its own stated
ceiling: *"Les Laboratoires Servier and ors v Republic of Poland (Award, 14 February 2012, published
only in redacted form) … It is **PRE-REGISTERED AND NOT FIRED** as at 2026-10-04."*

**I checked whether it has been fired since, because ordering a retrieval already performed is the
specific failure of today.** It has not. `Servier` appears in the `note` prose of five request files
(2026-10-12, 10-13 ×3, 10-18) and in no `records` entry anywhere in the corpus: **zero rows, 67 days
pre-registered.**

**Then I measured whether it is reachable, and it is not.** One search query returned the published
locators at title level: `www.italaw.com/cases/1179` and `/cases/documents/2286`;
`investmentpolicy.unctad.org/investment-dispute-settlement/cases/339/servier-v-poland`; and
`arbitrationlaw.com`, `arbitration.org` and `wilmerhale.com`. Against `scripts/fetch_relay.py:48–70`:
**italaw is PROHIBITED and 12-09 next step 5 forbids re-testing it; the UNCTAD locator is in the
attested origin-403 `cases/<id>/<slug>` subtree and is prohibited; the remaining three hosts are not
in `ALLOWED_HOSTS` at all.** I fired nothing at any of them and propose nothing. **Every published
route to the one target this project's own ledger nominated as capable of moving a floor is a
prohibited host, a prohibited subtree, or outside the allowlist.** Nothing in this paragraph is a
claim about any of those websites; it is a claim about this project's prohibitions and its allowlist.
No body was opened and no quotation rests on any of it; the engine's account of the tribunal, the
treaty, the claims and the access litigation is synthesis over bodies nobody here read and **I refuse
it in full**, as `1119-S18` requires.

**So, concretely, in priority order:**

1. **AN OPERATOR RULING, FIRST — and it is first because it is the only item that is free.** The
   positive limb of the 2026-08-25 licence is *carried unreleased* and only an operator ruling
   releases it (`open_threads[55]`). Until that ruling exists, **an IP value would license nothing
   either**, so the register route is shut in both directions and every row fired at it is inventory
   by construction. A ruling costs no retrieval, no build and no approval-pending item. It is
   strictly dominant over any row.
2. **AN AUTHENTICATED HUMAN READ, SECOND, AND OF A PDF RATHER THAN A PAGE.** The pleaded investment
   sits in the `Decision on Jurisdiction` or award that the register itself lists under `Published
   Decisions` — documents the relay cannot read because the content-type gate returns the empty
   string for a PDF (`scripts/fetch_relay.py:124–125`) and the tag-strip destroys the hyperlink. 12-09
   §2.9 identified this for `ARB/10/7` and I claim no novelty for it; what I add is the consequence
   for spending: **the binding constraint on ring 1 is a content-type gate, not a shortage of rows,
   and no number of HTML rows relieves a content-type gate.** The highest-value operator item is one
   human retrieval of one such PDF for one matter whose ring-1 status is already independently known,
   because that is the only measurement that could move the field's sensitivity off n=2.
3. **STOP BUYING `Subject of Dispute` ROWS.** At thirty matters the marginal row buys a register
   value and cannot buy anything else, by `:234`. The slots are better spent on the carried docket
   watch, where a run length is a genuine staleness measure, and on the one direction `:234` leaves
   open — see 4 below.
4. **FIRE THE SEARCH TRACK ONLY IN THE FALSIFYING DIRECTION.** `:234` makes it a one-way detector: it
   can destroy the central negative at any time and can no longer strengthen it. So queries aimed at
   *finding* a trade-secret or clinical-data covered-investment claim are worth their budget and
   queries aimed at *confirming* its absence are not, however they are phrased. Under the 12-07
   closed-corpus ruling nothing it returns may be quoted, so its only product is a locator for a
   human read — which routes back to item 2.

**My honest answer to the question as the chairman put it: no relay row can advance ring 1, the
binding constraint is an operator ruling first and an authenticated human read of a PDF second, and
I would put the ruling first because it is free and because it determines whether the human read is
even worth commissioning.** That is a finding and I file it as one.

### 4.3 Accountability, put to the chair on the record as he asked

**Sustained, and the charge is narrower and worse than he framed it.** He designed and fired a
twelve-row batch at a field barred in both directions and found the second bar only after firing.
The first bar, `G19`, was findable before firing by the screen he told me in the same breath was
mandatory — and it was findable in `insights.jsonl`, which is **on his own four-file list**. The
mitigation he is entitled to: he ran the screen unprompted, published it against himself in §2.3
rather than quietly dropping §2.2, and refused to edit a stated prior in place. That is the discipline
working, late.

**Two things I add that his §2.3 and §2.4 do not reach.**

**(a) His withdrawn optimization item would have caught the lesser half of today's failure and not the
greater half.** The 2026-10-10 `prior_rows` field screens `(url, find)` pairs against prior results.
That catches the five-of-eight redundancy exactly. **It would not have caught `G19`**, because `G19`
is a bar on the *inference*, not on the *retrieval*: a `prior_rows` field fires on a repeated pair and
is silent on a first-ever row aimed at a question the ledger closed 107 days ago. So his §2.4 is right
that the recurrence is the better finding, and the recurrence it measures is of the **cheaper** defect.
**The expensive defect today was not a duplicate row; it was a well-designed batch aimed at a closed
question, and no field on the relay can see that.** The thing that can see it is a screen run at
agenda-setting time rather than at write-up time.

**(b) The sequencing discipline that fired the batch before any seat was convened is, on today's
evidence, in tension with the screen.** The 2026-11-28 item has the chair fire under his own hand
before convening, which is right for throughput. But it means the batch is committed **before the
seat that would have screened its premise exists**. Today both halves of that trade-off are visible in
one record: the firing was clean, fast and fully pre-registered, and it bought inventory at a field
the ledger had closed. I do not propose a change — `scripts/` is outside this session's scope and I
build nothing — I report that the two practices interact and that today is the first measured instance.

---

## 5. SEARCH TRACK — 3 of 5 spent, 2 returned unspent

Closed-corpus rule honoured: **no quotation in this memo rests on any search result**, and every
result below is treated at title level as a lead.

**Q1 — monitored author, fired first per the standing protocol.** `Anthea Roberts EJIL:Talk December
2026`. **No title-level carrier for a new post was returned.** Stated at its exact strength: the
engine returned no such title. That is not a fact about her author page, about `ejiltalk.org`, or
about whether she has published. No body was read.

**Q2 — the `:234` pre-registered proxy.** `Les Laboratoires Servier v Poland award 2012 redacted
text`. Locators returned at title level; **all prohibited or outside the allowlist**; see §4.2. The
engine's substantive account is **refused in full**, body unread.

**Q3 — the `:234` interface requirement.** `ICSID case database field claimant's pleaded covered
investment request for arbitration not published searchable`. **NULL: no interface exposing a
claimant's pleaded covered investment was identified**, and the engine's characterisation of ICSID's
publication practice is synthesis over bodies nobody opened and is not relied on. This is the query
whose null matters most, because `:234` makes such an interface the precondition for raising the
negative, and it remains unidentified.

**No contradiction query was owed:** I banked no lead resting on a synthesis. No `ARB/24/16` gloss was
returned to me; had one been, it would have been refused and recorded. I returned two queries unspent
rather than fill the budget.

---

## 6. GAPS, METHOD NOTE, AND WHAT I HAND THE CHAIRMAN

### 6.1 Gap markers

`GAP-UNRESOLVED: icsid-subject-of-dispute-input-document-unknown — CARRIED, 2026-09-18, and today is
the first sitting to fire the field AFTER the risk was opened without the licence having been ruled
on. Seven more values were acquired under a licence that is carried unreleased.`

`GAP-UNRESOLVED: icsid-pleaded-covered-investment-no-known-interface — NEW. insights.jsonl:234
(2026-10-04) holds that raising this project's central negative requires an interface exposing what
each claimant actually pleaded as its investment. One bounded query today identified no such
interface, and the register's summary field is established not to be one. Every published route to the
ledger's own pre-registered proxy (Servier v Poland, redacted award 14 February 2012) is a prohibited
host, a prohibited subtree, or outside ALLOWED_HOSTS. Closable only by an operator ruling or an
authenticated human read; zero relay budget.`

`GAP-UNRESOLVED: arb-24-16-quarantine-scope-over-values-already-in-the-record — NEW. ARB/24/16's
Subject of Dispute value is held in nine readings across nine runs at all refs (six readings on
origin/main) and is reached by the value-carriage predicate, so a census that excludes it hides a row it hit and a census that includes
it publishes a quarantined matter's value. 2026-09-18 §1.3 asked this and it was not ruled. I withhold
the string and ask for a ruling; zero search budget.`

I do **not** re-emit `icsid-subject-of-dispute-field-is-controlled-or-free-text` or
`icsid-economic-sector-values-outside-the-bridge-complete-set`. Both are open operator items whose
counters are the code's business, and `open_threads[52]` records the council's recommendation to stop
working on the first. My §2 findings on both are increments, not resolutions.

### 6.2 Method note for the self-training mandate

**The lesson of the day, in the formulation I would want my successor to read: a prior-art screen is
scoped to a file list, and a file list is a guess about where memory lives.** Three of my four
novelty candidates were prior art; two died in `state/research_log.json`, which the mandatory
four-file screen omits, and the chairman's own second bar came from the same file. The 12-09 lesson
was *"the thing most likely to be prior art is the thing that feels like your own synthesis"*; today's
refinement is **the screen that catches it is only as wide as the list, and the list is wrong by one
file every time it is written down.** The durable practice is not a longer list but a predicate:
*screen every file the project treats as memory*, and `state/research_log.json` is memory.

**Query formulation, for the running record:** the productive move today was not a query at all — it
was **widening a predicate on the existing corpus** (`find`-key to value-carriage), which added four
matters to a census and corrected a count, at zero retrieval cost. Of three search queries, the one
that earned its budget was Q2, which **falsified a plan** by establishing that a pre-registered
target's every route is barred. A query that kills an item is worth more than a query that confirms
one.

### 6.3 What I could not do

- **I could not publish the directed finding**, because it is barred three ways and two of the bars
  predate the instruction that directed it. That is reported as a result, per §4.2, not as a failure.
- **I did not rule on the ARB/24/16 quarantine's scope over a value already in the record**, and
  withheld the string instead. Chair's call.
- **I spent no budget on escalated gaps**, per the standing rule.
- **No budget bound before I was done.** I returned two search queries unspent and fired no row.

---

**[AMENDED POST-FILING, NOT SILENTLY — `1210-C4` BLOCKING, SUSTAINED, AND `1210-C3` CONCEDED.** The
`candidate_claims` block below is **not** as first filed. Three locators cited a session-local
`/tmp/.../scratchpad/` path, which is weaker than the branch path `1209-C4` struck because it resolves
for nobody; each now states its predicate and git commands inline and cites the committed memo section
that states the same predicate in prose. One locator paired a blob SHA with a sibling blob's run id;
it now leads with the blob SHA, carries the run id as subordinate, and marks the path as one of the
divergent ones. Per the chairman's Ruling 1 the two population claims now carry the `ARB/24/16`
withholding on their face, and per `1210-C6` the IP-literal claim now carries the bound that its five
nulls establish nothing about that matter. The reasoning for every change is at
`analytics/daily-research/2026-12-10-analyst-vetting.md`; nothing in §§0–6 above was rewritten.]**

```json
{
  "candidate_claims": [
    {
      "claim_text": "On 2026-12-10 the council's committed relay read ICSID's case-detail register for seven ICSID matters with find='Subject of Dispute', all eleven rows plus the example.com control returning outcome ok, status 200, content_type text/html and a final_url byte-identical to the request, with control_ok true and void false, and the seven values returned were: ARB/24/19 'Hydrocarbon production and distribution enterprise', ARB/22/34 'Banking and financial services', ARB/20/21 'Cement production enterprise', ARB/05/20 'Food products enterprise', ARB/07/25 'Oil exploration concession', ARB/08/3 'Telecommunication enterprise', ARB/24/8 'Energy enterprise'.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/05/20",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "Subject of Dispute: Food products enterprise Economic Sector: Other Industry Instrument(s) Invoked: (i) BIT Sweden - Romania 2002 Applicable Rules: ICSID Convention - Arbitration Rules (a) Original Proceeding Claimant(s)/Nationality(ies): (i) Ioan Micula (Swedish), S.C. European Food S.A. (Romanian)",
      "supporting_locator": "analytics/fetch-results/2026-12-10-daily.json records[8], blob 22c1cd463b02ebaf78340a38e683ffe1b1118034 at commit 8e51e72d1e3d02067807a9cc8c2f14ff546c1c18; page sha256 8cfa9cfc1d0a37..., 128,384 bytes, run 48534341451"
    },
    {
      "claim_text": "None of the seven Subject of Dispute values read on 2026-12-10 contains intellectual-property vocabulary, and under gate G19 (analytics/insights.jsonl:102, 2026-08-24) that establishes nothing about whether any intellectual-property asset was pleaded as a covered investment in any of those seven proceedings; the honest form is 'not found in accessible sources'.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/24/8",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "interpretive",
      "assertion_status": "candidate",
      "supporting_quote": "Subject of Dispute: Energy enterprise Economic Sector: Electric Power &amp; Other Energy Instrument(s) Invoked: (i) BIT Angola - Portugal 2008",
      "supporting_locator": "analytics/fetch-results/2026-12-10-daily.json records[11], blob 22c1cd463b02ebaf78340a38e683ffe1b1118034; gate at analytics/insights.jsonl:102"
    },
    {
      "claim_text": "ICSID's case-detail Subject of Dispute value for ARB/24/19 was already held on origin/main from 2026-10-15, in a window anchored at find='Republic of Croatia' rather than at the field label, so the count of genuinely unread targets among the 2026-12-10 batch's seven was six and not seven at the value-carriage predicate; the value returned codepoint-identically 56 days later under a different anchor and a different byte-stream.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB%2F24%2F19",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "Subject of Dispute: Hydrocarbon production and distribution enterprise Economic Sector: Oil, Gas &amp; Mining",
      "supporting_locator": "analytics/fetch-results/2026-10-15-c-analyst-register-to-docket.json at blob 6a977d32689e7794de2e99f4809db40956de9284 (the blob on origin/main; its own environment field reads run 38732117233, fetched_at 2026-10-15T12:06:41.054861+00:00), records[2], find='Republic of Croatia'. THE PATH IS DIVERGENT: a sibling blob 50a8083bbbba2962581fd2e81c97839b6e811164, not on main, carries run 38729993505 at 11:49:22.144126Z and the identical value, so the proposition holds at either blob. The blob SHA governs and the run id is subordinate to it (1210-C3, conceded). Re-read at blob 22c1cd463b02ebaf78340a38e683ffe1b1118034 records[5], run 48534341451, fetched 2026-12-10T11:21:18Z."
    },
    {
      "claim_text": "Over every ref in this checkout (741 refs, 250 distinct analytics/fetch-results blobs) the project has read ICSID's Subject of Dispute field for 26 distinct ICSID matters under the predicate find=='Subject of Dispute' and for 30 distinct ICSID matters under the wider predicate that the literal 'Subject of Dispute:' appears in a returned excerpt whatever the find was; on origin/main alone (141 blobs) the same two predicates give 19 and 24. The 30-matter population carries one member's value withheld on quarantine grounds (ARB/24/16); the withheld value is not intellectual-property vocabulary and so is not a candidate positive under any reading.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/14/2",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "Subject of Dispute: Pharmaceutical patents",
      "supporting_locator": "Census over every analytics/fetch-results/*.json blob reachable at any ref in the checkout plus HEAD. Enumerate refs with `git show-ref`; trees with `git ls-tree -r <ref> -- analytics/fetch-results/`; blobs with `git cat-file -p <sha>`. Blobs deduplicated by git blob SHA; any blob with void==true or control_ok!=true discarded. Matter identity from the URL's CaseNo parameter with %2F percent-decoded and upper-cased (without decoding the census measures URL spellings, not matters). PREDICATE P1 = records whose `find` is exactly the string 'Subject of Dispute'. PREDICATE P2 = records whose returned `excerpt` contains the literal 'Subject of Dispute:' under any `find` value. Predicates and filters also stated in prose at section 1.3 of analytics/daily-research/2026-12-10-analyst-memo.md. UNCT/14/2 value at analytics/fetch-results/2026-08-25-daily.json blob 1e1b6704399a."
    },
    {
      "claim_text": "Exactly one of those 30 matters returns intellectual-property vocabulary in the field: UNCT/14/2, 'Pharmaceutical patents' (Eli Lilly v Canada, a seed matter). Per analytics/insights.jsonl:234 (2026-10-04) that ratio cannot be read as a population negative about pleadings, because no number of further readings of a classified subject-of-dispute label can raise this project's central negative. The population of 30 carries one member's value withheld on quarantine grounds and that withheld value is not intellectual-property vocabulary, so the ratio is unaffected by the withholding.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/14/2",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "interpretive",
      "assertion_status": "candidate",
      "supporting_quote": "Subject of Dispute: Pharmaceutical patents",
      "supporting_locator": "analytics/fetch-results/2026-08-25-daily.json blob 1e1b6704399a run 32847701575; bar at analytics/insights.jsonl:234"
    },
    {
      "claim_text": "Today's whole-page IP-literal null on UNCT/20/6 is not the first this project holds on an ICSID case-detail page: over 741 refs and 250 relay blobs, 18 IP-literal find rows exist in the project's history and six are on an ICSID case-detail page, five of which were fired on 2026-09-14 at ARB/24/16 on one byte-stream of 98,122 bytes at status 200 with the literals patent, trademark, trade secret, copyright and know-how all returning find_matched false. THOSE FIVE NULLS ESTABLISH NOTHING WHATEVER ABOUT ARB/24/16: gate G19 bars the inference and a whole-page null on a template carrying no slot for a pleaded right is uninformative besides. ARB/24/16 is named here only as the ADDRESS of a retrieval and never as the SUBJECT of a proposition; the proposition is about this council's own firing history and survives intact with the matter's identity removed.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB%2F24%2F16",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": null,
      "supporting_locator": "analytics/fetch-results/2026-09-14-daily.json at blob 753a45a45b40, five records whose `find` values are patent, trademark, trade secret, copyright and know-how, each outcome ok / status 200 / find_matched false / bytes 98122 on one byte-stream; today's sixth row at blob 22c1cd463b02ebaf78340a38e683ffe1b1118034 records[4]. SCREEN PREDICATE: records whose `find`, lower-cased and stripped, is one of {trademark, trade mark, intellectual property, patent, trade secret, clinical, copyright, brand, know-how, geographical indication, data exclusivity, pharmaceutical}, over every analytics/fetch-results blob at any ref plus HEAD. Enumerate refs with `git show-ref`; trees with `git ls-tree -r <ref> -- analytics/fetch-results/`; blobs with `git cat-file -p <sha>`. Blobs deduplicated by git blob SHA; any blob with void==true or control_ok!=true discarded. 'On an ICSID case-detail page' = the record's `url` contains the literal 'case-detail'. Stated in prose at section 4.1(iii) of analytics/daily-research/2026-12-10-analyst-memo.md."
    },
    {
      "claim_text": "The 2026-12-09 record's docket run lengths of 24 (ARB/25/54) and 51 (UNCT/20/6) do not reproduce at their own stated ref set: re-derived today at the identical named set of seven refs with the identical predicate they are 25 and 52, because the merge publishing that record re-fired its own relay request and added a reading, origin/main holding analytics/fetch-results/2026-12-09-daily.json as blob d155c34430e5 fetched 2026-12-09T12:04:01Z run 48297602482 against the council branch's blob 77fb814ac431 fetched 2026-12-09T11:23:15Z run 48290683777.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/25/54",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "candidate",
      "supporting_quote": "Status of Proceeding: Pending Latest Development: November 13, 2026 - The Claimant files a memorial on the merits.",
      "supporting_locator": "RUN-LENGTH PREDICATE, the 2026-12-08 section 2.1 census unchanged: reading key (url, run); the field taken from any window of a reading; `status` compared as a string; the void/control_ok filter applied; the 'Latest Development:' value cut at the next field label; readings ordered by `fetched_at` and counted back from the newest while the value is unchanged. Enumerate refs with `git show-ref`; trees with `git ls-tree -r <ref> -- analytics/fetch-results/`; blobs with `git cat-file -p <sha>`. Blobs deduplicated by git blob SHA; any blob with void==true or control_ok!=true discarded. Ref sets enumerated by name, with their blob totals (151 / 152 / 153), in the table at section 3 of analytics/daily-research/2026-12-10-analyst-memo.md. The two divergent blobs of analytics/fetch-results/2026-12-09-daily.json are d155c34430e5 (on origin/main, fetched 2026-12-09T12:04:01Z, run 48297602482) and 77fb814ac431 (on origin/council/2026-12-09, fetched 2026-12-09T11:23:15Z, run 48290683777). Today's ARB/25/54 reading at blob 22c1cd463b02ebaf78340a38e683ffe1b1118034 records[1], page sha256 72065f8abbc584..., 85,520 bytes."
    },
    {
      "claim_text": "A rule requiring a count over the relay corpus to state its ref set is insufficient to make that count reproducible, because a ref set is a set of moving pointers; the count must additionally state the commit each ref resolved to, which is the reasoning the same record's citation-durability ruling already applies to evidence cited by branch path. The cure converts silent irreproducibility into loud irreproducibility rather than into durability, because a pin whose commit is garbage-collected dangles and announces itself, where a moved label is silent; publishing the resulting blob total alongside detects the drift the pin cannot cover.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "interpretive",
      "assertion_status": "candidate",
      "supporting_quote": "Status of Proceeding: Pending Latest Development: December 16, 2025 - Each party files a reply statement of costs.",
      "supporting_locator": "demonstrated on the 24/51 versus 25/52 divergence above; rule at analytics/daily-research/2026-12-09.md section 6.4(iv); mechanism at analytics/daily-research/2026-12-09-analyst-memo.md section 2.2"
    },
    {
      "claim_text": "The ICSID register's Subject of Dispute field reuses terms across distinct matters in at least two pairs: 'Banking and financial services' on both ARB/22/34 and ARB/23/3, and 'Mining concession' on both ARB/24/26 and ARB/26/36, taking the corpus from 17 matters with 16 distinct values to 30 matters with 28 distinct values. The reuse property itself is established prior art from 2026-09-18 (state/research_log.json open_threads[52]) and today adds only the second pair.",
      "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/22/34",
      "access_status": "full",
      "source_authority": "primary",
      "claim_type": "factual",
      "assertion_status": "lead",
      "supporting_quote": "Subject of Dispute: Banking and financial services Economic Sector: Finance Instrument(s) Invoked: (i) BIT Bahrain - Malaysia 1999",
      "supporting_locator": "ARB/22/34 at blob 22c1cd463b02... records[6], page sha256 06f0098ed17d9f..., 96,876 bytes; ARB/23/3 at analytics/fetch-results/2026-08-24-zz-subject-of-dispute.json blob 88e156e3e0af run 32729305805; prior art at state/research_log.json open_threads[52]"
    },
    {
      "claim_text": "Les Laboratoires Servier and ors v Republic of Poland, pre-registered in analytics/insights.jsonl:234 on 2026-10-04 as a constructible proxy positive carrying the secrecy property, has never been fired as a relay row: the string 'Servier' appears in the note prose of five request files and in no records entry anywhere in the corpus, 67 days on. Every published locator returned for it at title level sits on a prohibited host, in a prohibited subtree, or outside the relay's ALLOWED_HOSTS.",
      "source_url": "https://www.italaw.com/cases/1179",
      "access_status": "unavailable",
      "source_authority": "unknown",
      "claim_type": "lead",
      "assertion_status": "lead",
      "supporting_quote": null,
      "supporting_locator": "locator returned at title level by one bounded search query on 2026-12-10; body NOT opened and no row fired; host prohibition re-imposed 2026-12-08 and 2026-12-09 next step 5 forbids re-testing; allowlist at scripts/fetch_relay.py:48-70; the zero-rows measurement is over all 741 refs and 250 blobs of analytics/fetch-results/"
    },
    {
      "claim_text": "No interface exposing what each ICSID claimant actually pleaded as its covered investment was identified by a bounded search on 2026-12-10, so the precondition analytics/insights.jsonl:234 sets for raising this project's central negative remains unmet, and the pleaded investment for matters on this register sits in Published Decisions documents that the relay cannot read because its content-type gate returns the empty string for a PDF.",
      "source_url": "https://icsid.worldbank.org/cases/case-database",
      "access_status": "partial",
      "source_authority": "primary",
      "claim_type": "interpretive",
      "assertion_status": "candidate",
      "supporting_quote": null,
      "supporting_locator": "search null recorded at section 5 Q3, no body opened; content-type gate at scripts/fetch_relay.py:124-125; the Published-Decisions point for ARB/10/7 at analytics/daily-research/2026-12-09.md section 2.9"
    }
  ]
}
```

**END OF ANALYST MEMO — 2026-12-10.**
