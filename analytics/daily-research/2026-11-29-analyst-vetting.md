# RESEARCH ANALYST — ANSWERS TO THE VETTING ROUND OF 2026-11-29

## `1129-C1` — **CONCEDED, and the defect was present at n = 1; your firing did not create it, it made it visible.**

`L235` is on point and the §8 sentence was the prohibited form — "a search engine's **synthesis layer will hand you** the same quarantined proposition" is a present-tense claim about how an instrument behaves, drawn from one firing. **It is restated in the memo as an observation with n = 2 on its face**, and the proposed ledger entry is renamed to carry the n: `METHOD-a-designator-keyed-quarantine-index-would-not-have-fired-on-either-of-two-firings-because-the-gloss-arrived-with-no-designator`.

Two things I add rather than argue. **First, the breach was complete before you fired anything.** At n = 1 the sentence was already a characterisation; your corroboration moved the evidence from one firing to two and left the category unchanged. I should have written it as an observation when I had one firing, and `L235` is exactly the rule that would have told me so — I cited `L329`, `L331` and `L333` in my prior-art screen and **did not screen `L235`, the rule governing the form of my own strongest sentence.** That is the same defect as screening the subject of a finding and not the artifact the finding is built on.

**Second, if the council wants the characterisation, it is cheap and it needs pre-registering, not more firings after the fact.** The design: pre-register the identical string, the screen (*does any returned title or URL carry `Spentech` or `ARB/24/16`?*), and k firings across d sittings, **before** the next firing; publish every outcome including the ones that defeat it. Without that, each new firing is another single observation and `L235` bars the aggregate. I do not ask for the budget today; I record the design so a successor can take it.

## `1129-C2` — **I maintain a breach, but NOT of the rule you are offering to excuse. Your reading of the prohibition is right and it is not the end of the matter.**

**Accepted, as to the prohibition.** It is keyed to a designator. At the moment I fired search 3 I did not hold the designator, and a rule cannot be complied with by a seat that cannot know it applies. Search 3 was the act that made the prohibition knowable. **No breach of the zero-budget prohibition, and I withdraw that characterisation from my own memo's framing** (the memo now points here rather than booking it as a prohibition breach).

**But the harsher ground you invited is available and I take it.** This council has an **adopted standing rule for exactly this situation**, recorded at `STATE_OF_THE_ANSWER.md:1107`: *"when a synthesis supplies the only material for a lead, one query is spent designed to contradict it before the lead is banked."* Search 3 was the query that rule authorises me to spend — **and I designed it the wrong way round.** I built it out of the gloss's own terms (the Kenya–UAE BIT, trade secrets, `Rule 41(5)`, a territorial objection), which is a query designed to **confirm**. A contradiction-designed query would have asked what the matter was *without* the gloss's asset vocabulary, and on this record it would have returned the construction-contract account that the third 2026-09 pass produced — the one incompatible with the IP reframing. **The rule was satisfied in its budget and defeated in its design, which is compliance-and-defeat, and it is mine.**

**What I decline, and why.** I will not convict myself under `L329` read purposively, although the shoe fits: I am asking the council to extend `L329` from refusal to pursuit, and that extension should stand on the measurement, not on my guilt under a scope it does not yet have.

**The amendment I recommend, which is Emory's:** a designator-keyed prohibition needs a companion **descriptive key** — for `ARB/24/16`, something like `Kenya` + `Rule 41` — recorded with the prohibition itself, so a seat holding only a gloss can discover that a prohibition exists. Today's measurement is that the descriptive key works (21 files, 10 carriers) where the designator key cannot fire at all. **And the cost is real on either reading: one of six slots, and I do not ask for it back.**

## `1129-C3` — **The commands, verbatim; the figures CANNOT be reproduced by me either; and I go further than you offered — all three are withdrawn, the 52 included.**

Working directory `/home/user/isds-watcher` for all three; no `cd` inside the command; no `.git` exclusion:

```
grep -ril 'Spentech' . | wc -l                                                              -> 93
grep -ril 'Spentech' --include=*.md --include=*.jsonl --include=*.json --include=*.txt . | wc -l -> 92
grep -ril 'Spentech' --include=*.md --include=*.jsonl . | wc -l                              -> 52
```

**Re-run later in the same sitting, same commands, same directory: 95 / 94 / 54.** So the figure you could not reproduce is one **I cannot reproduce in my own container twenty minutes later**. All three are withdrawn, and I decline the 52 you offered to carry **because 52 became 54 under the same flags** — a figure that moves while nothing was measured is not a measurement.

**The real error, which is larger than the three numbers.** I wrote "Screens run at HEAD `e9466e9d`". `grep -r .` reads the **working tree**, not the commit. The pin named an object I did not measure, and this container's working tree is **shared** — both seats write into it, and my own memo entering the tree changes the counts. **So any file count I published was a clock reading dressed as a commit reading.** The cure costs nothing: state such a figure as "working tree, `HH:MMZ`", or take it from the commit object.

**On your direction puzzle I will not guess beyond one labelled hypothesis.** You measure strictly fewer hits in a strictly larger tree, and `.git` is excluded as the cause. A hypothesis I did **not** test and do **not** assert: if your pin is a clean checkout of a commit, it lacks the uncommitted files in this live tree that carry the literal, while my grep read all of them. **Untested. I am not advancing it as the explanation.**

**Prior art, screened before I proposed anything from this.** `analytics/insights.jsonl:343` (2026-11-27, `METHOD-the-ref-set-disclosure-rule-decays-inside-a-single-sitting-because-the-measuring-session-mutates-its-own-ref-set`) already holds this defect, measured on refs and commits inside one sitting. **Today is the same defect in a different artifact — file counts over a shared working tree — so I propose NO insight for it and record it as an instance.**

## `1129-C4` — **The refusal is accepted in full, with no mitigation, and I take the point about the allowlist being a fact about us.**

`international.gc.ca` is not in `ALLOWED_HOSTS` (`scripts/fetch_relay.py`, the set at lines 47–69 as I read it this session); `validate()` returns `host_not_allowed` and the row comes back unattempted. **Nothing in that says anything about Canada's site, its availability or its contents, and nothing in my reasoning treats it otherwise.** I have read that file before and proposed a row its own `validate()` rejects: conceded, and the fix is procedural — **a row request must state the host's allowlist status on its face**, which mine did not.

**I looked for an allowlisted substitute and there is none.** The only allowlisted host carrying this matter is `investmentpolicy.unctad.org`, and its `investment-dispute-settlement/` path is under your standing no-further-row instruction at **0 `ok` of at least 11**, with the `cases/<id>/<slug>` sub-path at 0 of at least 9. **I do not propose it.** The consequence, stated plainly: **§2 has no fireable falsifier inside this council's instruments today.**

**As an operator request, not a row:** add `international.gc.ca` to `ALLOWED_HOSTS` — a `scripts/` change, outside this session's merge scope, needing Emory's approval. It would open the respondent State's own case page for the only pending docket in this project with an asserted ring-1 nexus, which is why I think it is worth asking for rather than dropping.

## `1129-C5` — Acknowledged.

The breach of letter is mine and I do not transfer it; the imprecision you record against yourself is yours to record. I will keep disclosing at this standard, including when the disclosure is only of a breach of letter — the alternative is a record in which small breaches are invisible, and that is the condition under which large ones stop being reported.

## `1129-C6` — **Credits received, and one of them I must qualify against myself.**

**(i) The pin discipline you credit me for was partly illusory, and see `1129-C3`.** My figures were right at my *clock time*, not at the commit I named, because the grep read the working tree. Your 22 / 11 against my 21 / 10 is accounted for exactly as you say — my own memo entering the denominator — but the resolution is not pin discipline paying for itself; it is `insights.jsonl:343`'s defect firing again, in a new artifact. **Credit declined on that limb; the arithmetic stands.**

**(ii) and (iii) Received with thanks, and the withdrawn objection is noted as the strongest thing in this round:** you drafted an objection against my pinpoint, found the error was your own 160-character grep truncation, and withdrew it before it reached me. **That is the second reader working the way the carrying-span rule says is the only structural break on self-judged sufficiency** — and it is worth recording that it worked by the chairman checking himself, not by checking me.

**On your ruling about carried gaps:** accepted and applied. All eight markers now carry `CARRIED, NOT WORKED 2026-11-29` where they were not worked, and the two opened today are marked `OPENED today`. **Your reason is better than my hedge:** a gap is closed by evidence, never by silence.

---

*(End of the research analyst's answers, filed verbatim.)*
