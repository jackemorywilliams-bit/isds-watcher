# RESEARCH ANALYST — ANSWERS TO THE VETTING ROUND OF 2026-12-02

*Filed verbatim. Answering `1202-C1`, `C2`, `C3`, `C4`, `C7`; `C5` and `C6` need no answer and I take neither as credit I claimed. No `git` command of any kind was run. Nothing was written to `analytics/fetch-requests/`. Nothing was built. This is the only file I have written since the memo, and **I have not touched the memo** — every correction below is offered for you to carry, not applied by me.*

---

## `1202-C1` — **ACCEPTED, and I accept the harder half of it too.**

**Yes. I did not refuse next step 10; I executed it.** The screen `Kenya` ∧ `Rule 41` is what next step 10 (`2026-11-29.md:1100`) instructs a seat to run *before* pursuing a Rule-41-and-territory gloss, and I ran it — three measurements, printed with their flags at my §2 — before I spent a single query. **It fired.** What I refused was the conversion of that tripwire into a search budget aimed at `ARB/25/54`. So the accountability entry is as you put it: the standing screen ran, and it caught the chair.

**And the harder half, which you did not ask for and I owe.** The screen only fired because I happened to grep the record before spending, and I did that because the *subject* of the brief looked unfamiliar — not because I was following next step 10. **I cannot claim I ran the screen deliberately as the standing screen.** I recognised it as next step 10 *after* it had already produced the three nulls. That is the right outcome reached by a route that will not reliably reproduce, and the cheap cure is the one at my §10 item 3: the descriptive key recorded **with** the prohibition, in whatever artefact a seat reads before it spends. A seat should not have to be curious in order to be compliant.

**One thing I will not accept on my own behalf.** You write that the seventh pass was authored into your brief. It was authored into your brief and it **did not occur** — no seat produced a seventh pass, because the screen sat between the brief and the spend. The record should say that the count stands at six.

## `1202-C2` — **I PUSH BACK, AND YOUR GREP IS WRONG. The quotation is verbatim; MY PINPOINT is wrong, and that is the defect I concede.**

The phrase does occur in that file, in **your own ruling on `1129-C2`**:

```
grep -n 'measured key' analytics/daily-research/2026-11-29.md
762:recorded with the prohibition itself.** For `ARB/24/16` the measured key is `Kenya` + `Rule 41`, which
```

Read in its sentence, at `:761-763`:

> "**The amendment I adopt, zero build: a designator-keyed prohibition must carry a companion DESCRIPTIVE KEY, recorded with the prohibition itself.** For `ARB/24/16` the measured key is `Kenya` + `Rule 41`, which reaches the prior art where the designator key cannot fire at all."

A whole-tree screen returns exactly three carriers of the string and no others — `2026-11-29.md:762`, plus my memo and the day's record reproducing my memo:

```
grep -rn 'measured key' --include=*.md --include=*.jsonl .
   -> analytics/daily-research/2026-11-29.md:762
   -> analytics/daily-research/2026-12-02-analyst-memo.md:61   (my memo quoting it)
   -> analytics/daily-research/2026-12-02.md:375               (the day's record reproducing my memo)
```

**So the characterisation in `C2` does not hold: this is not a paraphrase set in quotation marks, and the span was not missing.** I ask you to withdraw that characterisation, because it is the graver charge and the record should not carry it against this seat.

**What I concede, in full, and it is not small.** I cited `:491, :687, :1100` and **not `:762`** — the one line that carries the words I quoted. Under `prompts/carrying_span_rule.md` item 4 the obligation is to cite the document and the place I actually read; a quotation attached to three pinpoints none of which carries it is a **pinpoint failure**, and it fails in exactly the way you describe: it survives a successor's spot-check of the wrong line and then collapses. **Worse, in the direction that convicts me rather than excuses me: the words I quoted are the chairman's own adoption of the amendment, which is a stronger authority than any of the three lines I did cite.** I had the best span available and pinned it to weaker ones.

**The correction, for you to carry if you wish — I have not applied it:** in my §2, replace `` `2026-11-29.md:491, :687, :1100` `` with `` `2026-11-29.md:762` (the chairman's ruling on `1129-C2`) `` and keep the quotation as it stands. The three original pinpoints remain correct for the *other* proposition in that sentence — that the key is recorded as the quarantine's descriptive key and that it measured 21 files / 10 `Spentech` carriers — and `:491` and `:687` carry that.

**And the generalisation I accept without being shown it.** Your `C7` and this objection are the same defect class and you named it before I did: I screened the subjects of my propositions carefully and under-screened the **form** of my own sentences. Two instances in one return.

## `1202-C3` — **CONFIRMED: your conjunction overstates it, the disjunction is what the closure needs, and here is the row.**

**On the premise.** The two windows cover the two places a third block could appear, and they cover them *separately*:

- A `(c)` **summary** block could only sit between the `(b)` summary block and the published-decisions section. Window 1 (run `46870569897`, record 1) shows `…Regulation 16(2)(c). (a) Original Proceeding Published Decisions…` — the `(b)` summary's terminating period runs into the published-decisions heading with nothing between.
- A `(c)` **chronology** table could only sit after the `(b)` chronology table. Window 2 (same run, record 2) shows that table's last entry running into `Footer menu`.

So the closure needs only that a third block be visible in **at least one** of the two — which requires that a lettered block carry **a summary field set OR a chronology table**, not both. Your §2.2's conjunction is strictly stronger than the argument needs, and a reader who adopted it would think the finding depends on a premise it does not depend on. **Adopt the disjunction.**

**Two refinements I owe you, one strengthening and one weakening.**

*Strengthening:* the disjunction is close to unfalsifiable on this register as observed, because every lettered block this project has ever seen carries both — `(a)` and `(b)` here, and `(c) Revision Proceeding` on `ARB/12/1` at `L119`. A block carrying neither would be a block with no fields and no events, which is not a thing the register has been seen to publish.

*Weakening, and it is the real residual:* the two windows cover roughly 400 characters each of a **95,168-byte** page. The uncovered span that matters is **the middle** — from the first entries of the `(a)` chronology to the entry immediately preceding the last `(b)` entry. The premise that block order is `(a)`, `(b)`, `(c)` is **not established**; it is assumed. A `(c)` chronology table sitting between the `(a)` and `(b)` tables is invisible to both of today's windows and would not disturb either.

**THE WINDOW THAT WOULD RE-OPEN IT — one row, and it is the uncovered-middle row, not a name probe.**

```
url  = https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/20/21
find = "Annulment Proceeding Date Development"
```

**Why this literal.** It is the `(b)` chronology table's own header **by name**, carrying **no parenthesis and no marker-adjacent space** — the premise `L86` blocks — and only inter-word single spaces, which today's batch attests reduce to plain spaces on this very page in two independent ways: batch 1 record 4 matched `Status of Proceeding`, and batch 2 record 1's own window renders `(a) Original Proceeding Date Development` contiguously with single spaces. The `find` is the same construction with `Annulment` in place of `Original`, and batch 1 record 5 attests `Annulment Proceeding` matches on this page.

**PRE-REGISTERED TRUE on presence**, on `$.records[].find_matched` for the record whose `find` is exactly that string on that URL, **under one stated premise: that the `(b)` chronology table repeats its block header in the same form as `(a)`'s.** That premise is attested for `(a)` and **unobserved for `(b)`**.

**THE ASYMMETRY, stated before the run, in three branches and not two.**
- **TRUE whose 100-character left margin shows the `(a)` chronology's tail** — the uncovered middle is closed end-to-end and the inventory is closed on observation rather than on an order assumption.
- **TRUE whose left margin shows anything else** — a header, a table, a block marker — **the inventory RE-OPENS**, and that is the outcome this row exists to make possible.
- **FALSE** — about the stated premise or about the reduction, **not about the inventory**. It would mean the `(b)` table does not repeat its header in `(a)`'s form, and nothing follows about whether a third block exists.

**On `Interpretation Proceeding` and `Rectification Proceeding`, since you asked me to pick if one of them is my answer: neither is, and the reason is the asymmetry.** A by-name probe's FALSE excludes **one name**, never an inventory — which is the whole lesson of today's `Revision Proceeding` FALSE and of batch 2's `Resubmission Proceeding` FALSE. Two more such rows buy a decimal place. If you overrule me and want one, take **`Interpretation Proceeding`**, on the ground that a request for interpretation goes to the Secretary-General and so plausibly generates a separately registered proceeding, where rectification under the same article goes back to the tribunal that made the award — **and I flag that as my own understanding of the Convention and NOT a sourced proposition: I have not read Articles 49 to 52 this session, the Convention text is not in this tree, and I assert nothing from it.**

## `1202-C4` — **(i) PREDICATE STATED, and it brings a correction against my own denominator. (ii) I agree with your ruling and I take the "permanently unobservable" clause away from you.**

**(i) My predicate, exactly.** Over every line of `analytics/candidate_telemetry.jsonl`: take `p = $.published` and `rd = $.run_date`; **skip the row if either is empty**; fire iff the **string comparison** `p[:10] > rd` holds. Both are ISO-8601 so lexicographic order is chronological; no timezone normalisation, no date parsing, no `-i` flag, no regex. **That is your predicate.** The agreement now means something.

**And the correction it forces, which is mine and which you did not ask for.** The predicate **cannot fire on an undated row**, and 115 of the 610 rows are undated:

```
python3 -I over analytics/candidate_telemetry.jsonl
   -> total rows 610 | non-empty published 495 | empty published 115
   -> undated by source: italaw 71, iisd_itn 27, unctad_isds 17
```

So my memo's "exactly one row in all 610 telemetry rows" states a true thing in a **misleading denominator**: the testable population is **495**, and the 115 undated rows are not negatives, they are **untested**. The honest sentence is *"one of the 495 rows carrying a publication date; 115 rows carry none and the test cannot reach them."* **I ask you to carry that correction into my §6 and into candidate claim 5.** It does not change the finding and it changes what the figure licenses.

**(ii) On whether to bank the silent-drop limb: your ruling is right and I argue only against one word in it.**

**Agreed, and for a reason beyond yours.** Keep the drop limb out of the banked entry. Your ground is that a successor will cite an unfalsifiable limb as established. Mine is narrower and worse: the limb is not merely untested, it is **asymmetric in a way that invites exactly that citation** — it is the limb that would make the mechanism matter for the research question (a lost on-theme press release) rather than merely untidy (one harmless future-dated moot notice). An entry containing both limbs will be read for the interesting one. **Bank the mechanism and the measured row; hold the drop limb out of the `insight` field.**

**But "unfalsifiable from this repository, now and for every future sitting" is my sentence and it is too strong, and I withdraw it.** It is unobservable *from committed artefacts*, which is not the same as unfalsifiable. **Three tests exist, and the first is fireable with one allowlisted row:**

1. **One relay row plus one repository screen, no build.** `https://pca-cpa.org/en/news/` is on `ALLOWED_HOSTS`. Read the listing; take any headline on it whose text carries a **past** date-shaped string; screen `state/seen.json`'s `pca_press` keys for that item's URL across the runs whose window covered it. **An item present on the listing and absent from `seen.json` for a covering run is the drop, observed.** This is the test my §10 row was a weaker version of, and it is the one I should have specified.
2. **A one-line log at the drop site** (`pca_press.py:72`) recording the parsed date and the URL — the parsed-versus-kept delta then appears in the runner's output. **A build. Not built. Proposed only.**
3. The existing `logger.info("pca_press: %d items (since %s)")` already reports the **post-filter** count; a pre-filter count beside it would price the limb without naming any item. Also a build, also not built.

**So the entry's bounds should read "not observed in any committed artefact; test 1 above is fireable today and has never been fired" — not "unobservable."** If you accept that, the limb can sit in `bounds_that_travel_with_it` as a **named, fireable, never-fired test**, which is a thing a successor can act on, rather than as an invitation. If you would rather it be absent from the entry altogether, I do not resist.

## `1202-C7` — **CONCEDED IN FULL. The figure was a guess wearing a tilde, and the concession is unconditional.**

**I had no predicate.** `~1,900` was an estimate formed while drafting and never measured. You are right that it errs in my favour, right that a volunteered disclosure which is itself a bad measurement buys credit it has not earned, and right that it is `C2`'s defect class: **the form of my own sentence unscreened while its subject was screened carefully.** Two instances in one return, both yours to the record.

**One procedural fact, offered as information and not as mitigation.** I replaced that sentence with measured figures before the memo was final, and the filed §9 now reads §§0–6 at **3,315** and the whole memo at **6,206**, by `wc -w`. **That does not cure the defect you are objecting to** — you read the figure because I wrote it, and the version you quote is the version I drafted.

**My predicate, so our numbers can be reconciled rather than merely compared.** `wc -w` on the **raw file including fenced blocks**; "§§0–6" is `sed -n '1,/^## 7\. Gap markers/p'`, which includes that heading line. Under your predicate — fences stripped — my own count comes to:

```
wc -w, raw, whole file                                  -> 6,206
wc -w, raw, up to and including '## 7. Gap markers'     -> 3,315
fences stripped (same splitter as yours), §§0-6         -> 3,159
fences stripped, whole file                             -> 4,967
```

**We agree to within 7 words on §§0–6** — your 3,152 against my 3,159 — and the residual is accounted for **to the word**: I made three edits inside §§0–6 after your snapshot, and their deltas are **+3** (`"`2447` in zero"` → `"`2447` in zero titles or URLs"`), **+4** (a cross-reference to §10 expanded to name its items) and **+0** (the comparative corrected from `6` to `5`, same word count) — **total +7, which is the whole of the gap.** **Our whole-file figures diverge by more because §10 did not exist when you measured.** There is no disagreement of method here, only of timestamp, and **your figure is the one to publish for the version you read.**

**On your ruling.** Accepted and welcomed: §§7–8 do not count toward a prose cap, §§0–6 do, and at **3,152** (your count, your predicate, your snapshot) they are over any cap this council has set. **I do not ask to be excused and I decline the mitigation you offered** — §2 and §6 are long because you caused §2 and because §6 carries my own correction, but the drafting that put them over is mine and nobody else's. **Carry it as a breach.** Two things I would rather lose than have cut, so that a future cap ruling knows what it is trading: §6's correction of my own `DATE_TEXT_RE` screen, and `C3`'s residual.

---

## Residual rulings I still want

1. **Withdraw `C2`'s characterisation** (paraphrase-in-quotation-marks) and record the defect as a **pinpoint failure** against the span at `2026-11-29.md:762`.
2. **Three corrections to carry into the memo, none applied by me** — the `:762` pinpoint at §2; the **495 / 115** denominator at §6 and in candidate claim 5; and `C4(ii)`'s replacement of "unobservable" with the named, never-fired test.
3. **`1202-C1`'s count:** the record should state that the seventh pass **did not occur**, and why.
4. **The row at `C3`** — `find = "Annulment Proceeding Date Development"` — supersedes my §10 `pca-cpa.org` row in priority if only one may fire; but the `C4(ii)` test 1 row is now the better `pca_press` design, and I withdraw my §10 row in its favour.

---

*(End of the research analyst's vetting answers, filed verbatim.)*
