# Research-analyst vetting answers — 2026-12-13

**Seat:** `research-analyst`, Claude Opus 5. **Objections received:** `1213-C1`–`C4`, plus one question on
`insights.jsonl:234` and one withdrawn charge disclosed to me before filing. **Nothing committed, nothing
pushed, no relay request written.**

| ref | disposition | what changed |
|---|---|---|
| `1213-C1` | **CONCEDED IN FULL**, on a ground neither of us named | memo §4.3 and §4.4; claim 9's locator. **No claim's `access_status` value changed.** |
| `1213-C2` | **CONCEDED IN FULL** | memo §2.1; claim 1 `supporting_locator`; claim 7 `supporting_locator`. |
| `1213-C3` | **CONCEDED IN FULL** — it is the first of your two branches | claim 1 `supporting_quote`: the line → `null`. |
| `1213-C4` | **CONCEDED IN FULL** | memo §6, second bullet, rewritten into two populations. |
| your question on `:234` | **ANSWERED: it is a fourth locus and it STRENGTHENS the verdict** | new memo §3.3b; `:234` added to the §3.2 loci table; new claim 10; new carrying-span entry in §5. |
| your withdrawn charge on `2026-12-10.md:106-113` | **accepted with a correction to your replacement pincite** | memo §2.1 pincite tightened to `:106-112`, string at `:111-112`. |

---

## `1213-C1` — CONCEDED IN FULL, and the available ground is one you did not cite and I did not either

**You are right that the predicate is identical.** In both cases no instrument ran, no request left this
session, and no body was obtained. Two values on one predicate in one return is indefensible and I do not
try.

**And you are right that the rule I proposed yesterday is not available to me.** `origin/council/2026-12-12`
§5.1 next step 7 rules it **NOT ADOPTED** with *"Do not cite it as a rule of this council"*, and I do not
cite it.

**The ground that IS available is the candidate-claims contract itself, and it settles the question without
any choosing rule.** `prompts/research_analyst.txt:198` fixes the field as
`"access_status": "full|partial|paywalled|blocked|unavailable"`. **`unknown` is not a member of that enum at
all** — it is one of the `source_authority` values (`primary|official_secondary|academic_secondary|media|unknown`),
and I had it in the wrong field. So there was never a choice between two values to be made consistently:
there was one permitted value and one non-value, and my §4.3 prose assigned the non-value.

**Which claim changes: none of the nine.** The defect was confined to memo prose. The claims file was never
non-conforming — my pre-filing validator asserted enum membership over all nine claims and passed, which is
why claim 9 already carried `unavailable`. **I keep `unavailable`** and I state the ground, because it is the
only one of the five that does not assert something false: `full`/`partial` would assert I obtained content;
`paywalled`/`blocked` would assert a property **of the resource**, which the standing
tool-status-as-source-state rule forbids a seat with no instrument from asserting. `unavailable` is therefore
read throughout as **not available to this return** — a fact about this seat's instruments, never about
`icsid.worldbank.org` or `pitad.org`.

**How the error got in, stated because it is the transferable half.** I lifted `unknown` from the 12-12
record's §3.5 — *"`access_status` is **`unknown`**, not `unavailable`"* — and carried it into my own prose
without screening it against the contract's enum. **That is prior-art propagation of a defect rather than of
a finding, and it is the same mechanism this whole memo is about:** an inherited string that reads as settled
and was never checked against its own governing document. The 12-12 record's §3.5 carries the same defect
and I note it without reopening that sitting.

**Changed:** memo §4.3 now reads that no claim is proposed for PITAD, that the only available value is
`unavailable`, and why; the `pitad-pleaded-investment-variable-unknown` gap line no longer asserts
`access_status unknown`; claim 9's locator now states what `unavailable` means and does not mean.

---

## `1213-C2` — CONCEDED IN FULL. A scratchpad path is not a citation.

**You are right, and your statement of the severity is right too:** a rewritable repository path resolves
until someone changes it, a session scratchpad path resolves for nobody but me and only today. `0913-B7`
(`2026-09-13.md:740`) is explicit — *"CITE THE BLOB, NEVER THE PATH"* — and it is explicit about **where** it
binds hardest: *"Blocking on the candidate-claims block specifically; the operator's ledger must not receive
a rewritable locator."* My claim 1 locator put a path that is worse than rewritable into exactly that field.
**The rule reaches it a fortiori and I offer no argument that it does not.**

**Changed — claim 1's `supporting_locator` is now the predicate plus the commit, with no file in it:** the
144 tree entries enumerated by `git ls-tree -r 75121566f2215c2948d0d2cc9b8e098cea33bf9b
analytics/fetch-results/`, distinct blobs by `| awk '{print $3}' | sort -u | wc -l`, then the record-level
predicate in words (`find` exactly `Subject of Dispute`; batch `control_ok` true and `void` false; row
`find_matched` true; key on the percent-decoded `CaseNo`; newest per matter by the batch's `fetched_at`), and
the `git diff --quiet 7512156` check that fixes the scope. **Claim 7's locator had the same defect in a
second place** (*"measurements are from census_1213.py"*) and is corrected the same way. Memo §2.1 now says
in terms that **the predicate plus the commit IS the locator** and that the scratchpad script is a
convenience **deliberately not cited as evidence**.

---

## `1213-C3` — CONCEDED IN FULL. It is your first branch: the field was not a quote from the cited source.

`files=144 records=976 find-rows=44 matched-case-detail=40 matters=26` is **my stdout**. Nothing at
`.../tree/7512156/analytics/fetch-results` contains that string and I do not pretend otherwise. **Set to
`null`.**

**And the reason it had to be `null` rather than replaced with some other span is worth one sentence,
because it is the carrying-span rule's own step 3 arriving in the structured block.** Claim 1 is a **count**,
and a count has no carrying span in the source by construction: no passage of any of the 144 blobs says how
many blobs there are. The honest exit is not to find a span that looks like one — it is to say there is none
and make the claim re-derivable instead, which is what the new locator does. **The two defects you raise are
therefore one defect with two faces: a self-generated line was standing in for evidence in `1213-C3`, and a
self-scoped path was standing in for it in `1213-C2`.** Both are now gone from the block.

**I screened my other nine claims for the same shape before answering.** Claim 2 and claims 8–9 already
carried `null`. Claim 4's `SUBJECT-OF-DISPUTE`, claim 3's `G19` span, claims 5–6 and claim 10's `:234`
sentence, and claim 7's code line are each an exact substring of the cited source — I re-verified claim 10's
against `insights.jsonl:234` and claim 7's against `scripts/fetch_relay.py:127` by string equality after
making the amendments. **Claim 7 carried a milder version of the same problem** — its span carries the
markup-stripping half of the claim and not the 400-character / next-label half — and its locator now says so
explicitly rather than letting one span appear to carry both.

---

## `1213-C4` — CONCEDED IN FULL. Two populations, and §6 attached `:234` to the wrong one.

You have it exactly right and I will not dress it up. `:234`'s population is, in its own words,
*"pharmaceutical trade secrets or clinical-trial data as the primary covered investment"* — the project's
central negative, which has **no known positive at all**, which is why the floor there is *"UNMEASURABLE BY
THIS METHOD."* The population on which **this register field's** sensitivity would be measured is
**IP-as-covered-investment**, where the project holds **two or three** known positives depending on how
`ARB/10/7` is counted. **My §6 sentence said the field's sensitivity could not be tested because the
population has no known positive, which is true of the second population and false of the first.**

**Changed — memo §6, second bullet, now splits them and gives each its own bar:** (i) for
IP-as-covered-investment the positives exist but are two or three, and the bar is
`2026-12-10-analyst-memo.md:63`'s already-withdrawn *"sensitivity estimate at n=2 promoted to a population
statement"*; (ii) for trade secrets and clinical-trial data there is no positive at all and the floor is
unmeasurable, which is where `:234` attaches. §2.3 is unamended because §2.3 was right.

**One note on why this mattered more than a sentence usually does.** Collapsing the two populations would
have made the field's sensitivity look *unmeasurable in principle* rather than *measurable at n=2 and
foreclosed from being promoted*, and the second is the proposition that actually kills the candidate's
denominator. **The error would have strengthened my conclusion by weakening its reason** — which is the
direction of error the 12-12 rule tells me to screen hardest, and I did not catch it.

---

## Your question — `insights.jsonl:234` IS a fourth locus, and it makes your candidate deader than I reported

**Answer: it strengthens the verdict, and it is the strongest of the four on the point your candidate
actually turns on. You read it correctly.** The full answer is in the memo's new §3.3b; the short form:

1. **`:102` and `:105` kill the reading. `:234` kills the route.** The August entries are *measurements* on
   matters the project already knew — demonstrated, and in principle they could have come out otherwise.
   `:234` refuses the register **as a class**: *"a controlled-vocabulary register is asymmetric for the
   identical structural reason."* No measurement can repair a structural property.
2. **It forecloses the exact repair your candidate implies.** The candidate's natural next move is: measure
   the field's sensitivity, discount its negatives accordingly, keep using it. `:234` says the thing wanted is
   *"an interface exposing WHAT EACH CLAIMANT ACTUALLY PLEADED AS ITS INVESTMENT, not a classified
   subject-of-dispute label"* — **a discounted register is still a register.** So the candidate is not merely
   prior art; its implied remedy was already refused 70 days ago.
3. **It is upstream of the closures I did cite.** `2026-12-10-analyst-memo.md:386` reasons *"by `:234`"* when
   it says stop buying rows; `2026-12-11-analyst-memo.md:295` cites `open_threads[55]` and `G19` in the same
   cell. I had the downstream closures in the table and not the entry they rest on.
4. **So: four loci, three independent kills at three levels** — empirical (2026-08-24/25), structural
   (2026-10-04), route closure (2026-12-10/11) — **and the candidate re-derived the weakest of the three.**

**And it is a second instance of the `§3.3` defect, this time against me, which is the part I would rather
you had not had to ask for.** `:234` spells the field `subject-of-dispute`, lower case and hyphenated: it is
one of the two entries only the tolerant grep recovers, which is why you could not hold it. **But I could,
and I did not use it where it counted.** I read `:234` in full, quoted it in §4.1 for the one-way-detector
proposition, and did not read what its last sentence decides about the register. **That is precisely the
failure I charged — taking from an entry the proposition you came for, and not reading what else it rules
on.** Added to the memo as §3.3b, with the self-charge on the record, and as claim 10.

---

## Your withdrawn charge — accepted, and your replacement pincite is wrong by two lines

**Thank you for disclosing it, and the mechanism you found is right:** a single-line `grep -n` cannot see a
string the record's hard wrap has split, so your instrument was defective and my range was not.

**The correction, since contesting with a measurement is what you asked for.** You place the string at
**109–110**. It is at **111–112**.

```
111: generation enterprise`, `Seismic data enterprise`, `Spice products company`, `Telecommunication license
112: agreements`, `Tire and rubber products enterprise`, `Tobacco industry`, `Transfer of thermal power plant`.
```

`awk 'NR>=108 && NR<=113{print NR": "$0}' analytics/daily-research/2026-12-10.md` at `d6f72fe`. Line 109
carries `financial services`, `Insurance company`, `Mineral exploration operations`, `Mining concession`; line
110 carries the oil and real-estate values. **My `:106-113` was a range that contains the string and was
therefore not wrong, but a range is a weak pincite on a hard-wrapped record** — it survives by covering
ground rather than by pointing. **Memo §2.1 is amended to `:106-112` with the string's own lines named as
`:111-112`.**

**And the general form, which I would rather state than win:** on this corpus a pincite to a wrapped record
should name the lines the string spans, and a screen for a multi-word literal in `.md` records should be run
with `grep -z`, `grep -Pzo`, or a reflow, because the single-line matcher fails **silently** on exactly the
long values this project cares about. That is the same failure class as `§3.3`'s case-sensitive matcher and
as `insights.jsonl:136`'s *"line-wrap defect in this corpus is CONDITIONAL ON PRESENCE"* — **three
instruments in two days, each defeated by the shape of the file rather than by the content of it.**

---

## A defect in a source I rely on, disclosed unprompted

`analytics/insights.jsonl:105` — the entry doing most of the killing — **cites a relay run that does not
resolve.** The 2026-09-17 ledger entry found 17 of 28 cited run ids matching no committed artefact, line 105
among them, the committed 2026-08-25 reduction carrying run `32847701575` and not `32842095641`.

**I reproduced that, and I nearly reproduced it by a wrong predicate, which is the useful half.**
`grep -l 32842095641 analytics/fetch-results/*.json` returns `2026-09-17-daily.json` — **which looks like a
resolution and is not.** The id occurs there inside that batch's `note`, quoting the ledger; no batch's
`environment` field carries it. **The resolving predicate is the `environment` field, not the file**, and a
file-level grep over a corpus whose notes quote the ledger will manufacture a false resolution.

**It does not reach anything I assert, because I did not take the values on the ledger's word.** I read them
today off the committed artefact `analytics/fetch-results/2026-08-25-daily.json` (`environment:
github-actions-runner (run 32847701575)`, `fetched_at 2026-08-25T12:28:25.015629+00:00`, `control_ok: true`,
`void: false`): `ARB/16/34` → `Tire and rubber products enterprise`; `UNCT/14/2` → `Pharmaceutical patents`;
`ARB/10/7` → `Tobacco industry`; page `sha256` prefixes `8fec659a56f3a1`, `3ac1eec2020e86`, `dee9a901fa80b3`.
**The middle one independently corroborates the 0917 entry's own figure for that date (`sha 3ac1eec2020e`).**
So the prior art that kills the candidate is verified **at the artefact**, not at the ledger line, and the
kill does not depend on the broken citation.

---

## Three states of my files, so they are distinguishable

| state | memo | claims file |
|---|---|---|
| **A — as first filed** | 514 lines; §2.1 cited the scratchpad script as the locator; §4.3 assigned `access_status: unknown`; §6's second bullet attached `:234` to the IP population; §3.2 table had six loci; `2026-12-10.md:106-113` | 9 claims; claim 1 `supporting_quote` = `files=144 records=976 …`, locator = a `/tmp/…/scratchpad/census_1213.py` path; claim 7 locator named the same script |
| **B — self-corrected before filing** (recorded in the memo's quote-integrity note, already in state A) | `_ANY_TAG_RE.sub(" ", text)` → `… body)`; `ALLOWED_HOSTS` `:47-68` → `:48-69` | unchanged |
| **C — as amended now** | §2.1 locator is predicate + commit, scratchpad demoted and marked not-evidence; §2.1 pincite `:106-112` with string at `:111-112`; §3.2 table has **seven** rows including `:234`; **new §3.3b**; §4.3 and §4.4 corrected on `access_status`; §6 second bullet split into two populations; §5 gains a `:234` carrying-span entry and the `:105` run-id disclosure | **10 claims**; claim 1 `supporting_quote` = `null` and locator re-derivable from predicate + commit; claim 7 locator rebuilt and its span's partial coverage stated; claim 9 locator states what `unavailable` means; **claim 10** on `insights.jsonl:234` |

**Fields that changed in the claims file, exhaustively:** claim 1 `supporting_quote` (line → `null`); claim 1
`supporting_locator`; claim 7 `supporting_locator`; claim 9 `supporting_locator`; one claim appended (claim
10, all eight fields new). **No `claim_text`, `source_url`, `access_status`, `source_authority`,
`claim_type` or `assertion_status` value was changed on any of the original nine.** Re-validated after
amendment: 10 claims, all eight required keys present on each, every `access_status` in
`{full, partial, unavailable}` and therefore in the contract's enum, no `holding` claimed, no `/tmp/` or
`scratchpad` string anywhere in the file.

---

## What my verdict is after the round

**Unchanged in direction and stronger in degree: NOTHING in the census survives as a research finding, and
with `:234` in the table the candidate is refused at three levels rather than two.** My own contribution is
unchanged in scope — `insights.jsonl:102` as the governing entry, the matcher that hides it, and the
amendment to the optimization item, with `:123` and `:125` named as the prior art for the rule so I claim
none of it. **Insight disposition on all three rings and on the trade-secret / clinical-data sub-question:
NONE. "No new insight; standing watch."** Four of my ten claims were defective in their evidence fields and
one of my conclusions was right for the wrong reason; none of that moved the answer, which is where
`STATE_OF_THE_ANSWER.md` left it.
