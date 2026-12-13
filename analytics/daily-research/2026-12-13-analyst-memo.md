# Research-analyst return — 2026-12-13

**Seat:** `research-analyst`, Claude Opus 5. **Branch:** `council/2026-12-13` at `d6f72fe` (parent
`7512156` = `origin/main`). **Commits made: none. Pushes made: none. Relay requests written: none.**

**Headline, stated first because it is a kill and the chairman asked for one.** Nothing in the §2.1/§2.2
census survives as a new finding. Not the framing, not the Bridgestone data point, not the denominator,
not the twenty-six. All of it is prior art, and the chairman's own §2.2 already found most of it before I
was tasked. **What I add is not a rescue of the candidate: it is one correction to the kill and one
correction to the optimization item drafted off it.** The governing ledger entry on this field is
`analytics/insights.jsonl:102` (2026-08-24), **not `:105` (2026-08-25)**, and `:102` is invisible to the
grep the chairman's §2.2 and §2.3 both run, because that entry never spells the field as the literal
`Subject of Dispute`. **Insight disposition on all three rings: no new insight; standing watch.**

---

## 1. Budget — what I actually spent

| Resource | Authorised | Spent |
|---|---|---|
| WebSearch, assignment | 6 | **4** (two handed back unspent) |
| WebSearch, standing monitored-author check | outside the assignment budget per ruling `1211-C5` | **1** (Anthea Roberts, `ejiltalk.org`-scoped) |
| Fetch-relay slots | **0** | 0 — no file written under `analytics/fetch-requests/` |
| Direct fetch | none exists in this session class | 0. **I opened no body.** |
| Escalated gaps | 0 | 0 |

**Why two calls were handed back.** After the fourth call I had read `origin/council/2026-12-12` §3.4 and
§3.5 and could see that two of my four had duplicated work recorded one day earlier. A fifth and sixth
call chosen at that point would have been spend chosen to justify the first four. I report the
duplication against myself at §4.2 rather than netting it out.

**What I read.** `prompts/research_analyst.txt`; `prompts/council_calibration.md`;
`prompts/daily_council_protocol.md`; `prompts/carrying_span_rule.md`; `analytics/daily-research/2026-12-13.md`
(twice — it grew from 121 to 270 lines under me mid-session, and §§2.1–2.4 are in the second reading);
`analytics/daily-research/2026-12-11.md` and `-analyst-memo.md`; `2026-12-10.md` and `-analyst-memo.md` and
`-analyst-vetting.md`; `2026-12-09.md`, `-analyst-memo.md` and `-analyst-vetting.md` (targeted); the 12-12
record off `origin/council/2026-12-12` at `e35fa5c` (§§1–4 in full); `analytics/insights.jsonl` lines
102, 105, 123, 125, 187, 189, 234, 378 in full and all 380 thread ids; `STATE_OF_THE_ANSWER.md:1383` and
its `Qatar Pharma` / `biicl` loci; `scripts/fetch_relay.py:40–140`; `analytics/optimization-log.md`
(screened, not read whole).

---

## 2. TASK 1 — the census, adjudicated

### 2.1 Reproduction: the chairman's figures are exactly right, and the predicate is reproducible

**Ref set and what each ref resolved to** (binding, adopted 2026-12-10):

| ref | resolved commit | files under `analytics/fetch-results/` | distinct blobs |
|---|---|---|---|
| `HEAD` (`council/2026-12-13`) | `d6f72fe1b4ab05ff45415e1613d6d0ce489d744c` | 144 | **144** |
| `origin/main` | `75121566f2215c2948d0d2cc9b8e098cea33bf9b` | 144 | **144** |
| `origin/council/2026-12-12` | `e35fa5c45a2f3cbfc51fcd38e43a6a99937be344` | 145 | **145** |
| union of the three | — | — | **145** |

`git diff --quiet 7512156 -- analytics/fetch-results/` returns clean, so **the working tree I measured is
byte-identical to `origin/main` on this path** and the chairman's scope statement is accurate.

**My predicate, which is his:** records whose `find` is exactly `Subject of Dispute`, in a batch with
`control_ok is True` and `void is False`, with `find_matched is True`, keyed on the `CaseNo` parameter
parsed and percent-decoded from the requested URL, keeping the newest reading per matter by the batch's
`fetched_at`. **The predicate above plus the commit IS the locator** — the census is re-derivable at
`75121566f2215c2948d0d2cc9b8e098cea33bf9b` from `git ls-tree -r <commit> analytics/fetch-results/` and the
`records` arrays of the 144 blobs it enumerates, with no retained file. A convenience script was written to
this session's scratchpad and is **deliberately not cited as evidence**: a scratchpad path resolves for
nobody but this seat and only today, which is strictly worse than the rewritable repository path that
`0913-B7` already forbids (`2026-09-13.md:740`, *"CITE THE BLOB, NEVER THE PATH"*). Conceded on `1213-C2`.

**Return, from one line of output:** `files=144 records=976 find-rows=44 matched-case-detail=40 matters=26`.

- **144 files — confirmed.**
- **976 records — confirmed.** The key is `records`; a pass keyed on `results` returns zero, as he says.
- 44 rows carry the exact `find`; **all 44 sit in batches with `control_ok: true` and `void: false`**, so
  the batch filter removes nothing here and is not load-bearing. Four of the 44 carry `find_matched: false`
  (`/cases/case-database` twice, `/cases/pending`, `/cases/recent`) and one more carries no `CaseNo`
  parameter; 40 matched case-detail rows remain.
- **26 distinct matters — confirmed**, and the set is the same 26.

**One robustness test he did not run, and it passes.** `origin/council/2026-12-12` carries **one blob this
branch does not** — `analytics/fetch-results/2026-12-12-daily.json`, stranded with PR #388. Its three
records carry `find` values `''`, `Include fi` and `''`; **none is a `Subject of Dispute` row**, so the
census is 26 at the main scope and 26 at the main-plus-stranded-branch scope. That is a fact about the
file, not about any resource, and I touch nothing else in it: the `Include fi` anchor is under standing
prohibition and I propose nothing on it.

**Two corrections to his §2.1 prose, neither of which helps him and one of which does not help me either.**
(i) His brief to me said "22 others carrying no IP vocabulary". On my own string screen over the 26
windows (`patent, trademark, trade mark, copyright, geographical indication, trade secret, intellectual,
licens, know-how, clinical`), **`ARB/22/2`'s field value contains the word `license`** — `Telecommunication
license agreements` — and `ARB/16/34`'s window contains `Licensing` only in the claimant's own name, outside
the field. (ii) **And my correction (i) is itself prior art and I withdraw its force**: `analytics/daily-research/2026-12-10.md:106-112` (the string itself at **`:111-112`**, split across the record's hard wrap)
already lists `Telecommunication license agreements` among the eighteen values it classes as *not*
returning intellectual-property vocabulary, so the prior sitting already adjudicated a telecoms licence as
non-IP vocabulary and I am not reopening it. The residue is a wording note, not a finding.

### 2.2 The limit of the window, named as asked

`EXCERPT_CHARS = 400` (`scripts/fetch_relay.py:42`). `excerpt_of` removes `<script>`/`<style>` blocks, then
replaces **every remaining tag with a single space** (`_ANY_TAG_RE`, `:79`, applied `:127`), then collapses
every whitespace run to one space (`_WS_RE`, `:80`, applied `:128`) — **all before the search runs**. The
window is then `body[idx-100 : idx+300]` around the **first** case-insensitive match (`:131`, `:134`).
HTML entities are **not** decoded, which is why `Oil, Gas &amp; Mining` travels undecoded.

Three consequences for whether these readings are the full field value:

1. **They are not truncated, and that is measured rather than assumed.** All 26 windows are exactly 400
   characters, every one begins ~100 characters before the matched label, and **in all 26 the next register
   label `Economic Sector` falls inside the window**. So each value is bounded on both sides by a label and
   no value runs off the right edge. (Contrast `insights.jsonl:378`, where two matters' windows ended
   before the field being sought.)
2. **But the bound is a visible label in stripped text, not a field delimiter.** Because every tag became a
   space and every space run collapsed, a field carrying **two or more markup-separated values** would be
   served as one space-joined string, indistinguishable from a single value. **The arity of each reading is
   therefore unestablished**, and `Banking and financial services` could be one value or two with equal
   consistency on the evidence held.
3. **The 300 characters after the label say nothing about the rest of the page.** A window is not a page
   screen. `insights.jsonl:378` already makes the whole-page IP-literal ask a different and broader
   question, and nothing in this census touches it.

### 2.3 The framing: screened, and it does not survive. Nor does the premise under it.

The chairman asked me to destroy the framing if I could. I cannot improve on the ledger, which destroyed
it 110 days ago and in a stronger form. But I can destroy the **premise**, which is the more useful kill,
because the premise is a claim about this council's own record and it is false.

**The premise:** *"the council has been treating a matched-but-IP-negative reading of ICSID's `Subject of
Dispute` field as a tested negative on ring 1."* **The record says the opposite, in both of the two entries
that created the field as an object of this project.** `insights.jsonl:102` closes with
*"NO PROCEEDING MOVES OFF UNEXAMINED"*; `:105` closes with *"No proceeding moves to EXCLUDED on any value."*
The single place the word *tested* is used of this field — `:378`, 2026-12-09, which is the entry the brief
cites — narrows itself in the same sentence: *"a TESTED negative about a SUMMARY FIELD … That closes ICSID's
summary register for that matter and closes NOTHING about the arbitration."* **So there is no population of
recorded ring-1 negatives on this field for the candidate to devalue.** The conditional "if so, every ring-1
negative the council has recorded on that field is worth far less than it looked" has **no referent**.

**The conclusion, consequently, cannot be an advance, because the ledger's is strictly stronger.** The
candidate says such negatives are *worth far less than they looked*. `:105` says the field is **"WORTHLESS
IN THE NEGATIVE"** and that a non-IP value **"establishes NOTHING about Ring 1 in either direction"** and
**"may never be restated as 'this proceeding involves no IP'."** A measured low sensitivity is a *weaker*
rule than a void negative limb: it invites the inference it is supposed to discourage. Adopting it would be
a regression on a binding gate.

**And the denominator is the wrong one for the quantity named.** 26 is the number of matters **screened** —
a coverage denominator. Sensitivity runs over **known positives**, and the project holds two or three
depending on how `ARB/10/7` is counted. `analytics/daily-research/2026-12-10-analyst-memo.md:63` already
named that figure and withdrew the estimate built on it: *"a sensitivity estimate at n=2 promoted to a
population statement — the precise move that entry forecloses."* Stating 26 alongside a sensitivity claim
does not make the sensitivity claim well-founded; it makes it look well-founded, which is worse.

---

## 3. TASK 1 §2 — the prior-art screen, in full, with every command

### 3.1 The commands

```
grep -n "Subject of Dispute" analytics/insights.jsonl                      # 17 lines: 105 126 132 134 169
                                                                           # 172 181 186 187 189 190 262 268
                                                                           # 298 301 325 378
grep -niE "subject[ -]of[ -]dispute" analytics/insights.jsonl              # 20 lines: 102 105 126 132 134
                                                                           # 169 172 181 186 187 189 190 230
                                                                           # 234 262 268 298 301 325 378
sed -n '102p' analytics/insights.jsonl | grep -c "Subject of Dispute"      # 0
sed -n '102p' analytics/insights.jsonl | grep -oiE "subject[ -]of[ -]dispute" | sort | uniq -c
                                                                           # 1 SUBJECT-OF-DISPUTE
                                                                           # 1 subject-of-dispute
grep -rn "Subject of Dispute" analytics/daily-research/2026-12-0[89]*.md \
        analytics/daily-research/2026-12-1[01]*.md
grep -rln "Telecommunication license agreements" analytics/ STATE_OF_THE_ANSWER.md
grep -rn "sensitivity" analytics/insights.jsonl
grep -rinE "case.insensitiv|hyphen|grep -i" analytics/optimization-log.md analytics/insights.jsonl
grep -ril "Qatar Pharma" . --exclude-dir=.git ; grep -ril "biicl" . --exclude-dir=.git
```

### 3.2 What the screen returns: six loci, and every element of the candidate sits in one of them

| element of the candidate | where it already is | date | age today |
|---|---|---|---|
| The field can carry IP vocabulary; `UNCT/14/2` = `Pharmaceutical patents` | `insights.jsonl:105` | 2026-08-25 | 110 d |
| `ARB/16/34` = `Tire and rubber products enterprise` **against known trademark ground truth** | `insights.jsonl:105`, citing `working/one-pagers/bridgestone-v-panama.md` PP 123-24 | 2026-08-25 | 110 d |
| `ARB/10/7` = `Tobacco industry` used **as a sensitivity data point against that same positive** | `insights.jsonl:378` | 2026-12-09 | 4 d |
| A third ground-truth mismatch the candidate never had: `ARB/17/19` = `Spice products company` | `insights.jsonl:102` | 2026-08-24 | **111 d** |
| The asymmetry as a **binding gate** (`G19`), with its consequence stated as **permanent** | `insights.jsonl:102` | 2026-08-24 | **111 d** |
| The negative limb as **void, not merely weak** | `insights.jsonl:105` | 2026-08-25 | 110 d |
| A **census of this field with its population and commit printed by the pass** | `insights.jsonl:189` (17 cases, 16 values, *"68 files under analytics/fetch-results/ at a1df0db"*) | 2026-09-18 | 86 d |
| The **twenty-six**, and *"exactly one positive, which was a case the project already knew"* | `2026-12-10.md:106`, `:114`; `2026-12-10-analyst-memo.md:295-299` | 2026-12-10 | 3 d |
| The screen's correct licence — "not surfaced" is weaker than "screened out" | `STATE_OF_THE_ANSWER.md:1383` | — | — |
| **The controlled-vocabulary register refused BY NAME as a structural matter, not a measured defect** — *"Raising the negative requires an interface exposing WHAT EACH CLAIMANT ACTUALLY PLEADED AS ITS INVESTMENT, not a classified subject-of-dispute label, because a controlled-vocabulary register is asymmetric for the identical structural reason."* | `insights.jsonl:234` | 2026-10-04 | 70 d |
| The route **closed** on this exact reasoning | `2026-12-10-analyst-memo.md:386` (*"STOP BUYING `Subject of Dispute` ROWS"*); `2026-12-11-analyst-memo.md:295` (*"ESTABLISHED NOT TO BE THE INTERFACE"*); `2026-12-11.md:215` (*"shut in both directions"*) | 12-10 / 12-11 | 2–3 d |

**Verdict: NOTHING SURVIVES as a research finding.** The chairman's own guess was that the Bridgestone data
point and the denominator might survive. **Neither does.** Bridgestone is in `:105` by case number, with the
value quoted and the ground truth named and sourced — it is the *second* of the entry's two demonstrated
limbs, which is precisely the role the candidate assigns it. The denominator practice is in `:189`, and the
number 26 is in the 12-10 record and in the 12-11 memo's own kill table. **Less survives than he guessed, not
more.**

### 3.3 The one thing I do add, and it is a correction to the kill rather than a rescue of the candidate

**The governing entry is `:102`, one day earlier than `:105`, and the chairman's screen cannot see it.**

His §2.2 states: *"`grep -n 'Subject of Dispute' analytics/insights.jsonl` returns 17 lines, at 105, 126,
132, 134, 169, 172, 181, 186, 187, 189, 190, 262, 268, 298, 301, 325, 378. The earliest is the one that
governs."* Both halves are right about the grep and wrong about the record. **`sed -n '102p' … | grep -c
"Subject of Dispute"` returns `0`:** line 102 spells the field `SUBJECT-OF-DISPUTE` in its insight text and
`subject-of-dispute` in its `thread_id`, and never once as the literal. The case- and hyphen-tolerant screen
returns **20** lines beginning at **102**, and recovers `:230` and `:234` as well — **`:234` being the
one-way-detector entry on which this whole sitting's search mandate rests.**

This matters beyond bookkeeping for two reasons:

1. **`:102` is the stronger of the two, and it holds things `:105` does not.** The gate by name — *"SO A
   NON-IP VALUE NEVER ESTABLISHES THAT NO IP ASSET WAS PLEADED (gate G19)"*. A **third** ground-truth
   mismatch — *"the field sometimes names the CLAIMANT'S LINE OF BUSINESS rather than the disputed asset -
   proved on ARB/17/19, where ICSID says 'Spice products company' while this project's own cumulative answer
   records the investment at issue as land use rights in Shandong Province"* — which is a mismatch the
   candidate's two-case argument never reached. And the consequence as a permanent bar: *"CONSEQUENCE,
   PERMANENT: no statement of the form 'there are no ICSID cases asserting IP as an investment' is ever
   available to this council, and the honest form is always 'not found in accessible sources'."* `:102` also
   records the integrity officer's narrowing at `0824-B6` — that the heterogeneity is **not** visible on the
   face of the values, so the demonstration rests on one case and a secondary source. **A seat that lands on
   `:105` is killed correctly; a seat that lands on `:102` is killed correctly *and* told the limit of the
   kill.**
2. **So the §2.3 optimization item is the right direction with a matcher that defeats it on its own worked
   example.** "Read the earliest hit, not the newest" would have landed a reader on `:105` — enough to kill
   this candidate, not enough to reach `G19`. The amendment is one flag: **`grep -niE` with hyphen
   tolerance, because this ledger's `thread_id` field is kebab-case by construction and its insight text
   shouts in capitals, so the project's own naming convention guarantees that a prose literal and a
   thread-id literal are different strings.**

**And I screen my own amendment, under the 12-12 rule that a correction favouring me gets the objection's
screen. The rule is prior art, twice over, and I claim none of it.** `insights.jsonl:123` (2026-08-31):
*"A PRIOR-ART CENSUS RUN CASE-SENSITIVELY ON A CASE-INSENSITIVE INSTRUMENT IS UNDER-SCOPED BY
CONSTRUCTION."* `insights.jsonl:125` (2026-09-01): *"A ZERO-HIT PRIOR-ART SCREEN ON A PROPER NAME IS NOT
ABSENCE UNTIL EVERY SPELLING OF THE NAME IS TRIED, AND HYPHENATION IS THE FIRST SPELLING TO TRY."* So what
I report is **not a new rule. It is a held rule, not applied, on the very screen offered as today's
methodological improvement** — which is the same shape as the charge `origin/council/2026-12-12` §3.3
records against the 12-12 chairman's anchor: *"A rule, a criterion and the code's own warning existed, and
none was applied. Discipline failure, not a gap in the rules."*

### 3.3b `insights.jsonl:234` IS a fourth locus, and it makes the candidate deader than I reported

The chairman put this as a question. My answer is that it **strengthens** the verdict, and that it is the
locus I should have placed in the table and did not.

The entry's closing sentence refuses the register *by name and by class*: *"Raising the negative requires an
interface exposing WHAT EACH CLAIMANT ACTUALLY PLEADED AS ITS INVESTMENT, not a classified
subject-of-dispute label, because a controlled-vocabulary register is asymmetric for the identical
structural reason"* [`analytics/insights.jsonl:234`, 2026-10-04]. **That is a different and stronger kind of
kill from the other three.** `:102` and `:105` kill the *reading* empirically — demonstrated on matters this
project already knew, which is a measurement and could in principle have come out otherwise. `:234` kills
the *route* structurally and prospectively: the asymmetry is a property of controlled-vocabulary registers
**as a class**, so no sensitivity figure, however carefully measured, can repair it. **It therefore forecloses
the very repair the candidate implies** — measure the field's sensitivity, discount the negatives
accordingly, keep using it — because a discounted register is still a register. The 12-10 and 12-11 closures
(*"STOP BUYING `Subject of Dispute` ROWS"*, *"ESTABLISHED NOT TO BE THE INTERFACE"*, *"shut in both
directions"*) are downstream of it and cite it.

**So the chronology is three independent kills at three levels, and the candidate re-derived the weakest:**
empirical, 2026-08-24/25 (`:102`, `:105`); structural, 2026-10-04 (`:234`); route closure, 2026-12-10/11.
**Four loci, not three, and the candidate is deader than I reported it.**

**And it is also a second instance of the §3.3 defect, this time against me.** `:234` spells the field
`subject-of-dispute`, lower-case and hyphenated, which is why only the tolerant grep recovers it. **I had
that entry open.** I read it in full and cited it in §4.1 for the one-way-detector proposition, and I did not
read what else its last sentence decides. **That is the same failure as the one I charged: taking from an
entry the proposition you came for, and not reading what it rules on besides.** The chairman could not have
found it because his matcher cannot see the line; I could have, and did not.

### 3.4 The recurrence count, which is the part with any forward value

`2026-12-10-analyst-memo.md:56` records: *"Two seats re-derived a 107-day-old ledger entry on the same day,
independently, each believing it was reasoning."* **Today is the third independent re-derivation of
`insights.jsonl:105` in four days, by the third seat.** The 12-10 chairman re-derived it; the 12-10 analyst
re-derived it; the 12-13 chairman re-derived it and caught it himself. The pattern is recorded; **the
recurrence is new data on the pattern, and it carries one operational reading**: the prior-art screen is
firing *after* the candidate is formed every time, which is why each seat experiences it as a kill rather
than as a cheap lookup. The chairman's §2.3 is the right remedy aimed at the right place. It needs the
matcher fixed, and it needs to run before the candidate is written rather than before it is offered.

---

## 4. TASK 2 — the search track

### 4.1 Pre-registration and direction

`insights.jsonl:234` makes the track a one-way detector: *"it can destroy the central negative at any time
and can no longer strengthen it."* **Pre-registered before the first call: a null is the expected result and
is not a finding; no returned prose may be quoted (2026-12-07 closed-corpus ruling); no figure may come from
a snippet; any positive would be a title-and-URL-strength locator for a human read and never a holding.**
I fired nothing confirmatory.

### 4.2 The four assignment calls and the one standing check

| # | call | scope | result |
|---|---|---|---|
| 0 | `Anthea Roberts EJIL:Talk! December 2026` | `ejiltalk.org` | **Null.** No post indexed later than those the project already holds; only the author page and the known UNCITRAL WG III series titles returned. Standing check, outside the assignment budget per `1211-C5`. |
| 1 | Ukraine pharmaceutical data exclusivity investment arbitration claimant case | `italaw.com` (domain-scoped **search**; the fetch prohibition on that host is untouched) | **Null** on the thread: no claimant identity, case number or treaty for a Ukraine pharmaceutical matter in any returned title. |
| 2 | `"clinical trial data" OR "regulatory data protection" pleaded as covered investment investor-State arbitration claim 2026` | unscoped | **Null** at the central negative. No returned title names any matter in which clinical-trial data or pharmaceutical trade secrets are the pleaded covered investment. |
| 3 | Ukraine pharmaceutical market exclusivity investor-State dispute | `iisd.org` (allowlisted) | **Null** on the thread. |
| 4 | new ICSID case registered 2026 trade secrets confidential information covered investment claimant | unscoped | **Null** at the central negative. |
| 5–6 | — | — | **Handed back unspent.** |

**`STATE_OF_THE_ANSWER.md` section II is not falsified today, and these nulls raise it by nothing.**

**Two of those four calls were duplicative and I report it against myself.** `origin/council/2026-12-12`
§3.4 already records that yesterday's seat fired two domain-scoped calls on this thread across twenty rows
and established *"No claimant identity, case number or treaty for that matter is indexed in any title
returned on any allowlisted host today"*, **with the mechanism**: the publisher anonymises the matter in the
article title itself. Calls 1 and 3 replicate that null on two named host scopes and **add nothing beyond
the host names.** I read §3.4 after firing them, not before, and my brief told me to read that record first.
**That is a spend failure of the same class as the prior-art failures this memo adjudicates, and the fact
that I caught it is not a defence.**

**Three case-number locators new to this tree, recorded as locators and nothing else.** Call 4 returned
`icsid.worldbank.org` case-detail URLs for `ARB/26/23`, `ARB/26/26` and `ARB/25/11`; `grep -rE` over the
working tree excluding `.git` returns **zero files** for each, against non-zero for `ARB/26/1`, `Osumi` and
`ARB/26/4`. **Nothing is established about any of the three** — no party, no treaty, no asset, no ring. Under
`:234` and `2026-12-10-analyst-memo.md:386` a register row on them buys a classification value and cannot
buy a pleading, so **I propose zero budget on them** and record them only so a later seat does not read the
silence as concealment. **I assert nothing from the engine's prose about them, including its own warning that
one neighbouring result was a moot problem rather than a filing** — which is a useful reminder of why the
closed-corpus ruling exists, and not a fact I am relying on.

**Two further locators I checked before claiming novelty, and both are already held:** `Qatar Pharma`
(`STATE_OF_THE_ANSWER.md:277`, `:365`, with the ICC 25830 matter and the blocked `iisd.org/itn/?p=16821`
route) and the BIICL technology-disputes PDF (`STATE_OF_THE_ANSWER.md:303`, already slugged as
`biicl-technology-based-disputes-2026-document-identity-and-body-unread`). **I claim neither.**

### 4.3 PITAD — declined in two sentences, zero spend, as the brief permits

`pitad.org` is absent from `ALLOWED_HOSTS` (`scripts/fetch_relay.py:48-69`, which I read rather than took on
account), so the relay would return `host_not_allowed` before a request left the runner, and no direct fetch
exists in this session class; the only remaining instrument is the search track, whose prose the 2026-12-07
closed-corpus ruling refuses in full, so it could at best return the URL of a page nobody may read. **The
thread therefore cannot move one inch from this seat, and re-firing yesterday's formulation would have been
spend disguised as diligence** — which is yesterday's seat's phrase, and it was right. **No claim is
proposed for PITAD.** Had one been, the only value available is **`unavailable`**, because
`prompts/research_analyst.txt:198` fixes the enum as `full|partial|paywalled|blocked|unavailable` and
**`unknown` is not a member of it** — it is a `source_authority` value. I had written `unknown` here,
carried across from the 12-12 record's §3.5 without screening it against the contract, and I withdraw it:
`unavailable` read as *not available to this return*, which is a fact about this seat's instruments and
never about `pitad.org`. Conceded on `1213-C1`. One page read by a person settles it.

### 4.4 Gap markers

`GAP-UNRESOLVED: ukraine-pharmaceutical-market-exclusivity-isds-matter-identity-unestablished — again unresolved. Two further domain-scoped title-level calls today, on www.italaw.com (search only; the fetch prohibition stands) and on iisd.org, returned no claimant identity, no case number and no treaty for the matter. Not found in accessible sources, and expressly not non-existent. The 12-12 mechanism finding stands: the publisher anonymises the matter in the article title, so a title-level instrument has now failed on this question three times. Closable only by an authenticated read of an IAReporter article or a human read of the italaw case page. ZERO relay budget proposed.`

`GAP-UNRESOLVED: pitad-pleaded-investment-variable-unknown — again unresolved, and declined with zero spend rather than failed. pitad.org is outside ALLOWED_HOSTS, the fetch instruments are dead, and the search track's prose is refused by the 2026-12-07 ruling, so no instrument this seat holds can reach the one fact wanted (whether the dataset codes the claimant's pleaded investment). No claim is proposed; the contract's only available access_status is unavailable, meaning not available to this return and saying nothing about the host. One page read by a person settles it.`

**I deliberately emit no slug for a gap I did not work today** — `icsid-pleaded-covered-investment-no-known-interface`, `uncitral-transparency-registry-coverage-and-contents-unread`,
`biicl-technology-based-disputes-2026-document-identity-and-body-unread` — because the escalation counter is
deterministic and incrementing it on a non-attempt would manufacture an escalation out of a budget decision.

---

## 5. Carrying-span marks for the sources this memo leans on

**P** — ICSID's `Subject of Dispute` field, read as non-IP, never establishes that no IP asset was pleaded.
**Q** — *"SO A NON-IP VALUE NEVER ESTABLISHES THAT NO IP ASSET WAS PLEADED (gate G19)"* [`analytics/insights.jsonl:102`].
**D** — insight-ledger entry `ICSID-subject-of-dispute-field-discovered-and-bounded`, dated 2026-08-24; the
matter under discussion is this council's own first reading of a register field, not a dispute; stage: an
adopted gate, narrowed the same day by integrity objection `0824-B6`; outcome on the point cited: adopted
and still binding, with its demonstration expressly resting on one case and a secondary source.
**V** — checked 2026-12-13 at `/home/user/isds-watcher/analytics/insights.jsonl`, working tree at `d6f72fe`;
screened `G19 1` (the source of Q); `Subject of Dispute 0` — **the rigid designator returns zero on the
exact casing and 2 on `grep -oiE "subject[ -]of[ -]dispute"`, which is the whole of §3.3**;
`ARB/17/19 1` — the occurrence is the ground-truth mismatch, not the gate; `EXCLUDED 0`; `UNEXAMINED 1` —
that occurrence is the entry's closing disposition that no proceeding moves off unexamined, which supports a
different proposition in §2.3. No exit taken.

**P** — The negative limb of that field is void rather than weak, and Bridgestone is the case that
demonstrates it against ground truth the project already holds.
**Q** — *"ARB/16/34 (Bridgestone v. Panama) returns 'Tire and rubber products enterprise' - a case whose
covered investment was trademark ownership and trademark licences … A value that is NOT an IP term
establishes NOTHING about Ring 1 in either direction"* [`analytics/insights.jsonl:105`].
**D** — insight-ledger entry `INSTRUMENT-icsid-subject-of-dispute-asymmetric-licence`, dated 2026-08-25;
object: the instrument, fired at three known-IP dockets in one pre-registered batch; stage: adopted licence;
outcome on the point cited: *"No proceeding moves to EXCLUDED on any value."*
**V** — checked 2026-12-13 at the same path and commit; screened `ARB/16/34 1` (source of Q);
`Bridgestone 1` (same span); `UNCT/14/2 1` — that occurrence carries the positive limb, which §3.2 cites
separately; `trademark 2` — both inside the span quoted; `EXCLUDED 1` — the closing disposition, cited in
§2.3. No exit taken.

**P** — The twenty-six-matter census and its one positive were published on 2026-12-10, before today.
**Q** — *"this project has read the `Subject of Dispute` field of **nineteen distinct ICSID matters**, every
reading at HTTP 200. **Exactly one returns intellectual-property vocabulary: `UNCT/14/2`, `Pharmaceutical
patents`**"* [`analytics/daily-research/2026-12-10.md:105-107`] and *"Today's seven rows take the asked
population to **twenty-six**"* [`:114`].
**D** — the committed daily council record of 2026-12-10, §1.4; object: the relay corpus, not a dispute;
stage: a census published with its screen; outcome on the point cited: the sitting itself downgraded the
return to inventory and refused it as a population negative (`-analyst-memo.md:295-299`).
**V** — checked 2026-12-13 at `d6f72fe`; screened `twenty-six 2` — one in §1.4 (source of Q), one in the
memo's §2.3 passage also quoted here; `nineteen 1` (source of Q); `Subject of Dispute 6` — the other four
occurrences concern which of the directed targets had already been read, which is §2.1's point about the
predicate rather than this proposition. No exit taken.

**P** — A sensitivity estimate on this field over this corpus is foreclosed, and its denominator is 2, not 26.
**Q** — *"a sensitivity estimate at n=2 promoted to a population statement — the precise move that entry
forecloses"* [`analytics/daily-research/2026-12-10-analyst-memo.md:63`].
**D** — the research-analyst return of 2026-12-10; object: that seat's own withdrawn numeric ceiling; stage:
withdrawn by the seat before filing; outcome on the point cited: withdrawn and the ground stated.
**V** — checked 2026-12-13 at `d6f72fe`; screened `n=2 2` — the second occurrence (`:385`) names the one
measurement that could move the figure, which is the operator item and not this proposition;
`sensitivity 4`; `insights.jsonl:234 1`. No exit taken.

**P** — The project's living memory already states the correct licence for a non-IP value on this field.
**Q** — *"The six are NOT screened out of the theme — they are NOT SURFACED BY THIS SCREEN, which is
weaker."* [`STATE_OF_THE_ANSWER.md:1383`].
**D** — `STATE_OF_THE_ANSWER.md`, the project's cumulative answer, at the 2026-08-23/24 screen entry;
object: a seven-docket uniform-literal relay run; stage: a recorded screen; outcome on the point cited: the
six are expressly not screened out, and `ARB/24/18`'s ring-1 status is marked **NOT ASSESSED** (`0823-B5`).
**V** — checked 2026-12-13 at `d6f72fe`; screened `Subject of Dispute 3` on that line (label, quoted value,
and the taxonomy caution — all one span); `Telecommunication license agreements 1` (the §2.1 correction);
`NOT ASSESSED 1` (the disposition in D). No exit taken.

**P** — The 400-character window is produced after all markup is replaced by spaces, so the arity of a field
value is unestablished.
**Q** — *"body = _ANY_TAG_RE.sub(\" \", body)"* … *"body = _WS_RE.sub(\" \", body).strip()"* …
*"start = max(0, idx - EXCERPT_CHARS // 4)"* [`scripts/fetch_relay.py:127, 128, 134`, with
`EXCERPT_CHARS = 400` at `:42`].
**D** — `scripts/fetch_relay.py` as committed at `d6f72fe`; object: this project's own retrieval code;
stage: in force, the function's docstring stating the window is centred on the first case-insensitive match;
outcome on the point cited: the behaviour is the code's, not an inference.
**V** — checked 2026-12-13 by reading `:40-140`; screened `EXCERPT_CHARS 3` — `:42` the definition, `:134`
and `:135` the slice (both the source of Q); `find.lower() 1`; `_WS_RE 2` (definition and application).
**This proposition's rigid designators are identifiers in this repository's own code, which the field cannot
paraphrase away but which also carry no external authority — and I write that down, per step 2.**

**P** — The controlled-vocabulary register is refused as the interface for raising the central negative, by
name and as a structural property of the class.
**Q** — *"Raising the negative requires an interface exposing WHAT EACH CLAIMANT ACTUALLY PLEADED AS ITS
INVESTMENT, not a classified subject-of-dispute label, because a controlled-vocabulary register is
asymmetric for the identical structural reason."* [`analytics/insights.jsonl:234`, final sentence].
**D** — insight-ledger entry
`INSTRUMENT-the-trade-secret-sensitivity-floor-is-unmeasurable-by-this-method-and-the-search-track-is-a-one-way-detector`,
dated 2026-10-04; object: the project's own method, not a dispute; stage: adopted and relied on by the
12-10 and 12-11 closures; outcome on the point cited: adopted and still binding.
**V** — checked 2026-12-13 at `/home/user/isds-watcher/analytics/insights.jsonl`, working tree `d6f72fe`;
screened `subject-of-dispute 1` (the source of Q — **and the rigid designator returns ZERO on the exact
casing `Subject of Dispute`, which is why §3.3 exists and why the chairman did not hold this entry**);
`KNOWN POSITIVE 1` — that occurrence concerns the sensitivity-control population of §6(ii), not this
proposition; `ONE-WAY DETECTOR 1` — cited separately at §4.1; `STATE_OF_THE_ANSWER.md section II 1` — the
entry's own antecedent. No exit taken.

**A defect in a source I rely on, disclosed because it is mine to disclose and because it does not reach my
propositions.** `analytics/insights.jsonl:105` cites relay run `32842095641`, and the 2026-09-17 ledger
entry found that 17 of 28 run ids cited in the ledger — line 105's among them — match no committed
artefact, the committed 2026-08-25 reduction carrying run `32847701575`. **I reproduced that by the correct
predicate and I nearly reproduced it by a wrong one:** `grep -l 32842095641 analytics/fetch-results/*.json`
returns `2026-09-17-daily.json`, which looks like a resolution and is not — the id occurs there inside that
batch's `note` prose quoting the ledger, and no batch's `environment` field carries it. **The resolving
predicate is the `environment` field, not the file.** The defect does not touch anything I assert, because I
did not take the three values on the ledger's word: I read them today off the committed artefact
`analytics/fetch-results/2026-08-25-daily.json` (`environment: github-actions-runner (run 32847701575)`,
`fetched_at 2026-08-25T12:28:25.015629+00:00`, `control_ok: true`, `void: false`) — `ARB/16/34` → `Tire and
rubber products enterprise`, `UNCT/14/2` → `Pharmaceutical patents`, `ARB/10/7` → `Tobacco industry`, page
`sha256` prefixes `8fec659a56f3a1`, `3ac1eec2020e86`, `dee9a901fa80b3`. **The middle one corroborates the
0917 entry's own figure for that date (`sha 3ac1eec2020e`), independently.**

**Quote integrity, stated once for every quotation in this memo.** Markdown emphasis markers (`**`, `*`) and the records' hard line wraps are normalised out of quotations taken from `.md` files; no word, punctuation mark or capital is changed. Two defects were caught in my own draft before filing and corrected rather than amended: I had written `scripts/fetch_relay.py:127` as `_ANY_TAG_RE.sub(" ", text)` when the file reads `_ANY_TAG_RE.sub(" ", body)`, and I had pincited `ALLOWED_HOSTS` to `:47-68` when it spans `:48-69`.

**Rejects — screened and not used.** `insights.jsonl:187` (whether the field is a controlled vocabulary at
all): read in full and deliberately not relied on, because nothing in my propositions turns on the field's
type and `:187` holds that neither limb is established. `insights.jsonl:189`: cited in §3.2 for the
denominator-practice point only; its MLE figures are within a model that entry itself denies and I quote
none of them. `insights.jsonl:262`, `:268`, `:298`, `:301`, `:325`: screened, off-point for every
proposition here. `analytics/optimization-log.md`: screened for `case.insensitiv|hyphen|grep -i`; the three
hits concern other subjects and none states the §3.3 amendment, which is why §3.3 names `:123` and `:125`
instead.

---

## 6. What I could NOT do, in my own account

- **I opened no body. Not one.** No fetch exists in this session class and my relay budget was zero, so
  every search-derived statement in §4 is title-and-URL strength and says so where it sits. I never let a
  403 or a `getaddrinfo` failure stand as a fact about a resource, and I probed nothing: the chairman's §1.1
  established the instrument state on neutral controls and I did not re-derive it.
- **I could not read the full `Subject of Dispute` value for any of the 26 matters** — only what fell in one
  400-character window around one label on one byte-stream. §2.2 states the three limits precisely, and the
  second of them (arity) is unresolved and unresolvable from held material.
- **I could not test the field's sensitivity, and the reason splits into two populations that §6 originally
  ran together. Conceded on `1213-C4`; §2.3 was right and this sentence was not.** (i) For
  **IP-as-covered-investment**, the population on which *this field's* sensitivity would be measured, the
  project holds **two or three** known positives depending on how `ARB/10/7` is counted — not none — and the
  bar is that `2026-12-10-analyst-memo.md:63` has already withdrawn an estimate built on them as *"a
  sensitivity estimate at n=2 promoted to a population statement."* (ii) For **pharmaceutical trade secrets
  and clinical-trial data**, which is `insights.jsonl:234`'s own population and the project's central
  negative, there is **no known positive at all**, so the floor there is *"UNMEASURABLE BY THIS METHOD."*
  `:234` attaches to (ii) and not to (i). In both cases the known-IP matters are not a sample and I refused
  to make a rate out of them.
- **I could not move either carried thread.** The Ukraine matter has no title-level identity on any scope I
  tried or that any seat has tried; PITAD cannot be reached by any instrument I hold.
- **I could not establish anything about `ARB/26/23`, `ARB/26/26` or `ARB/25/11`** beyond that their case
  numbers are new to this tree.
- **I did not adjudicate the chairman's §2.4 merge-ordering measurement or his §2.3 as an optimization
  decision**; §3.3's amendment is offered to it, and the decision is his.
- **I built nothing and touched nothing.** `src/`, `tests/`, `prompts/`, `.github/`, `docs/` untouched;
  `scripts/fetch_relay.py` read only; no commit, no push, no relay request file, no operator approval used.
- **Insight disposition: NONE on rings 1, 2 and 3, and none on the trade-secret / clinical-data
  sub-question. "No new insight; standing watch."** What I checked: the whole `Subject of Dispute` census
  at three refs; the ledger's 20 entries touching that field; the 12-08 to 12-12 records; five falsifying
  or standing search calls. The three-ring answer is exactly where `STATE_OF_THE_ANSWER.md` left it.

---

```json
{"candidate_claims": [
  {"claim_text": "In the working tree at commit 75121566f2215c2948d0d2cc9b8e098cea33bf9b (= origin/main), analytics/fetch-results/ holds 144 JSON files and 144 distinct blobs carrying 976 records in total; 44 of those records have a find value of exactly 'Subject of Dispute'; all 44 sit in batches with control_ok true and void false; 40 carry find_matched true together with a CaseNo URL parameter; and keeping the newest reading per matter by the batch's fetched_at yields 26 distinct ICSID matters.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/tree/7512156/analytics/fetch-results",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "This is a count, and no span in the source carries a count, so supporting_quote is null rather than a self-generated line presented as source text (conceded on 1213-C3). Re-derivable from the predicate and the commit with no retained file: enumerate the 144 tree entries with `git ls-tree -r 75121566f2215c2948d0d2cc9b8e098cea33bf9b analytics/fetch-results/`; distinct blobs with `| awk '{print $3}' | sort -u | wc -l`; for each blob, count its `records` array, then select records with find == 'Subject of Dispute' whose batch has control_ok true and void false and whose own find_matched is true, key on the percent-decoded CaseNo parameter of the requested URL, and keep the newest per matter by the batch's fetched_at. `git diff --quiet 7512156 -- analytics/fetch-results/` is clean, so the measured working tree is byte-identical to origin/main on that path."},

  {"claim_text": "The same census returns 26 matters whether the population is analytics/fetch-results/ at origin/main (144 blobs) or the union of origin/main, council/2026-12-13 and the unmerged origin/council/2026-12-12 (145 blobs), because the single blob present only on the 12-12 branch, analytics/fetch-results/2026-12-12-daily.json, contains no record whose find is 'Subject of Dispute'.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/e35fa5c45a2f3cbfc51fcd38e43a6a99937be344/analytics/fetch-results/2026-12-12-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": null,
   "supporting_locator": "comm -13 over `git ls-tree -r --name-only` at 7512156 and e35fa5c isolates the one extra path; its three records carry find values '', 'Include fi' and ''. Quote withheld: the file's only non-empty find literal is under standing prohibition as a relay anchor, and the proposition is about the absence of a different literal."},

  {"claim_text": "ICSID's Subject of Dispute field, read as a non-IP value, never establishes that no IP asset was pleaded in the matter; the gate is recorded as G19 in this project's insight ledger on 2026-08-24 and its consequence is stated there as permanent.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/d6f72fe1b4ab05ff45415e1613d6d0ce489d744c/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "SO A NON-IP VALUE NEVER ESTABLISHES THAT NO IP ASSET WAS PLEADED (gate G19)",
   "supporting_locator": "analytics/insights.jsonl line 102, entry ICSID-subject-of-dispute-field-discovered-and-bounded, dated 2026-08-24, read at working tree d6f72fe."},

  {"claim_text": "Line 102 of analytics/insights.jsonl does not contain the literal string 'Subject of Dispute' and is therefore invisible to a case-sensitive grep for that literal, which returns 17 lines beginning at 105; a case-insensitive, hyphen-tolerant screen (grep -niE 'subject[ -]of[ -]dispute') returns 20 lines beginning at 102 and additionally recovers lines 230 and 234.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/d6f72fe1b4ab05ff45415e1613d6d0ce489d744c/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "SUBJECT-OF-DISPUTE",
   "supporting_locator": "sed -n '102p' analytics/insights.jsonl | grep -c 'Subject of Dispute' returns 0; the same line piped to grep -oiE 'subject[ -]of[ -]dispute' returns one SUBJECT-OF-DISPUTE (insight text) and one subject-of-dispute (thread_id). Hit-line lists from grep -n and grep -niE at d6f72fe."},

  {"claim_text": "The requirement that a prior-art screen be run at the instrument's own case sensitivity, and that hyphenation be the first alternative spelling tried, is already recorded in this project's insight ledger at lines 123 (2026-08-31) and 125 (2026-09-01), so the amendment proposed to the 2026-12-13 optimization item is the application of a held rule and not a new one.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/d6f72fe1b4ab05ff45415e1613d6d0ce489d744c/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "A ZERO-HIT PRIOR-ART SCREEN ON A PROPER NAME IS NOT ABSENCE UNTIL EVERY SPELLING OF THE NAME IS TRIED, AND HYPHENATION IS THE FIRST SPELLING TO TRY.",
   "supporting_locator": "analytics/insights.jsonl line 125, entry METHOD-a-zero-hit-screen-on-a-proper-name-is-not-absence-until-every-spelling-is-tried, dated 2026-09-01; companion at line 123 dated 2026-08-31."},

  {"claim_text": "The twenty-six-matter figure for readings of ICSID's Subject of Dispute field, and the observation that exactly one of them returns intellectual-property vocabulary and that one a seed matter of this project, were published in the committed daily council record of 2026-12-10, three days before the 2026-12-13 census re-derived them.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/d6f72fe1b4ab05ff45415e1613d6d0ce489d744c/analytics/daily-research/2026-12-10.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Today's seven rows take the asked population to **twenty-six**.",
   "supporting_locator": "analytics/daily-research/2026-12-10.md line 114; the nineteen-matter base and the one-positive observation at lines 105-107; the licence restated at analytics/daily-research/2026-12-10-analyst-memo.md lines 295-299."},

  {"claim_text": "All 26 of the newest-per-matter Subject of Dispute windows are exactly 400 characters long and each contains the following register label 'Economic Sector', so no value in the census is truncated at the right edge of its window; but because scripts/fetch_relay.py replaces every HTML tag with a single space and collapses whitespace runs before searching, the number of distinct values a field carries cannot be determined from such a window.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/d6f72fe1b4ab05ff45415e1613d6d0ce489d744c/scripts/fetch_relay.py",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "body = _ANY_TAG_RE.sub(\" \", body)",
   "supporting_locator": "scripts/fetch_relay.py line 127 (the quoted span), with _ANY_TAG_RE at line 79, _WS_RE at line 80 applied at line 128, EXCERPT_CHARS = 400 at line 42, and the window slice at lines 131-135, all at commit d6f72fe1b4ab05ff45415e1613d6d0ce489d744c. The quoted span carries the markup-stripping half of the claim only. The 400-character and next-label half is a measurement with no carrying span, re-derivable at 75121566f2215c2948d0d2cc9b8e098cea33bf9b by the census predicate stated in claim 1: len(excerpt) == 400 and 'Economic Sector' in excerpt for all 26 newest-per-matter rows."},

  {"claim_text": "No investor-State matter in which pharmaceutical trade secrets or clinical-trial data are the pleaded covered investment was named in any title returned by four domain-scoped and unscoped web searches run on 2026-12-13, and no claimant identity, case number or treaty for the carried Ukraine pharmaceutical market-exclusivity matter was returned on an italaw.com- or iisd.org-scoped title search; this is not found in accessible sources and is not an assertion that no such matter exists.",
   "source_url": "https://www.iisd.org/itn/",
   "access_status": "partial",
   "source_authority": "unknown",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": null,
   "supporting_locator": "Four WebSearch calls on 2026-12-13, listed with their scopes at section 4.2 of this memo. No returned prose is quoted or relied on, per the 2026-12-07 closed-corpus ruling; the result is a null over returned titles only."},

  {"claim_text": "The ICSID case-detail URLs for ARB/26/23, ARB/26/26 and ARB/25/11 are locators new to this repository, each returning zero matching files on a grep over the working tree at d6f72fe excluding .git, and nothing about the parties, treaty, pleaded asset or ring status of any of the three is established.",
   "source_url": "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/26/23",
   "access_status": "unavailable",
   "source_authority": "primary",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": null,
   "supporting_locator": "Case numbers taken from result URLs of the fourth WebSearch call, section 4.2. Novelty from `grep -rE '<case number>' --exclude-dir=.git -l .` returning zero files for each, against non-zero for ARB/26/1 and ARB/26/4. access_status is unavailable, read as not available to this return and asserting nothing about the host, because no body was opened: this session has no fetch and zero relay budget."},

  {"claim_text": "This project's insight ledger refused a classified subject-of-dispute label as the interface for raising its central negative on 2026-10-04, on the structural ground that a controlled-vocabulary register is asymmetric as a class, which forecloses a repair by measured sensitivity and is therefore a stronger kill of the 2026-12-13 census framing than the empirical demonstrations of 2026-08-24 and 2026-08-25.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/d6f72fe1b4ab05ff45415e1613d6d0ce489d744c/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "Raising the negative requires an interface exposing WHAT EACH CLAIMANT ACTUALLY PLEADED AS ITS INVESTMENT, not a classified subject-of-dispute label, because a controlled-vocabulary register is asymmetric for the identical structural reason.",
   "supporting_locator": "analytics/insights.jsonl line 234, entry INSTRUMENT-the-trade-secret-sensitivity-floor-is-unmeasurable-by-this-method-and-the-search-track-is-a-one-way-detector, dated 2026-10-04, final sentence of the insight field; read at commit d6f72fe1b4ab05ff45415e1613d6d0ce489d744c. Recovered only by grep -niE 'subject[ -]of[ -]dispute', the entry spelling the field in lower case with hyphens."}
]}
```
