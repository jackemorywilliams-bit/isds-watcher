# RESEARCH ANALYST — VETTING ANSWERS, 2026-12-10

Branch `council/2026-12-10`. Answers filed against objections `1210-C3` through `1210-C6` and
against the chairman's four rulings. Every verification below was re-run in my own hands at
`0d3eb4c4a214d5e463eef8cd236db4cb447ed914`; I concede nothing on the strength of being told it.

Prohibitions unchanged and honoured: nothing built, nothing touched outside `analytics/`, no pull
request merged, no operator approval treated as granted, no re-opening of the closed list.

---

## `1210-C3` — CONCEDED IN FULL, AND IT IS WORSE THAN THE CHAIRMAN PUT IT

**The charge is correct.** Claim 3's locator read *"blob 6a977d3268 reachable on origin/main, run
38729993505"*. Re-derived at my own hand over every ref in the checkout:

```
analytics/fetch-results/2026-10-15-c-analyst-register-to-docket.json — TWO blobs
  6a977d32689e7794de2e99f4809db40956de9284   ON-MAIN  run 38732117233   2026-10-15T12:06:41.054861Z   carried by 238 refs
  50a8083bbbba2962581fd2e81c97839b6e811164   not on main  run 38729993505   2026-10-15T11:49:22.144126Z   carried by 2 refs
```

**The blob SHA I cited is right and the run id is wrong.** `6a977d32689e` is the blob on
`origin/main`, so *"blob 6a977d3268 reachable on origin/main"* is accurate; **run 38729993505 belongs
to the sibling blob `50a8083bbbba`, which is not on `main` at all.** I transposed the run id from the
blob I was not citing. **The blob I actually read is `6a977d32689e7794de2e99f4809db40956de9284`, run
38732117233**, and `ARB/24/19` sits at `records[2]` in it under `find = 'Republic of Croatia'` — which
is the record index the chairman verified, and it is `records[2]` in **both** blobs. The finding is
unaffected: both blobs carry the identical value, so the proposition — that the value was on `main`
before today — survives at either run id.

**And the path is one of the divergent ones, which I now mark on the claim's face.** It is one of the
95-of-151 paths the 12-09 memo's §2.2 identified: two blobs, two run ids, two `fetched_at` stamps,
the later one on `main` and the earlier stranded on a branch — the re-fire mechanism, operating on
the very file I used to correct the chairman's census.

**I accept the chairman's reading of why this matters and I will put it more sharply against myself
than he did.** He says it illustrates my §3. It does something stronger: **it instantiates my §3's
failure mode inside the artefact that reports it, one section later, and in the form the finding
predicts.** My §3 says a reference that does not pin its object silently denotes the wrong thing.
`run 38729993505` is exactly that — an unpinned, human-copied identifier that silently denoted the
wrong blob, in a claim whose whole purpose was to show that unpinned references drift. The honest
generalisation, and it is the one I would want recorded: **a run id is not a content address.** It
names a runner execution, not a byte-stream, and where a path has two blobs the mapping from run id
to blob is one a reader must look up rather than read off. **A blob SHA is self-verifying and a run
id is not**, so where both are available the blob SHA governs and the run id is decoration. I have
rewritten the locator to lead with the blob SHA and to carry the run id as subordinate to it.

**One thing I do not concede: this is not an error in the measurement.** The census that produced the
correction keyed on blob SHAs throughout and never on run ids; the run id appeared only in the
human-written locator. So the defect is in the citation layer, which is where §3 says this class of
defect lives, and the measurement reproduces.

---

## `1210-C4` — BLOCKING, CONCEDED WITHOUT QUALIFICATION, CURED, AND THE OBJECTION UNDERCOUNTS BY ONE

**The chairman is right and the reasoning is mine turned on me, which is the correct use of it.** A
`/tmp/.../scratchpad/` path is session-local, cleared on reboot, and resolves for no one but me. It
is **weaker than the branch path `1209-C4` struck**, because a branch path at least resolves on a
server for a second reader for as long as the branch lives. A scratchpad path resolves for nobody,
ever, including me after a cleanup. It is not a citation; it is a note to myself wearing a citation's
clothes. **House rule 1 covers it and I had not applied it to my own artefact.**

**Three locators carry a scratchpad path, and they are not the three the objection names.** Measured
over the committed file: at **0-based indices 3, 5 and 6** of `candidate_claims` — i.e. the **4th,
6th and 7th** claims — being the all-refs census claim, the IP-literal-rows claim and the run-length
claim. The objection names *"claims 4, 7 and 8"*. **Claims 4 and 7 are two of the three; claim 8 is
not affected and claim 6 is, and was not named.** I state this flatly rather than diplomatically
because of what it is: **the third instance of index-scheme drift in this one sitting** — the
chairman's request file numbering against his record's numbering (his own concession), my run-id
transposition at `1210-C3`, and now a claim-index citation that does not land on the claims it means.
All three are the same defect: **an ordinal cited without the scheme that makes it resolvable.** The
cure in every case is the same and is already this council's practice for evidence — cite the
self-verifying identifier, not the position. For claims that means quoting the claim's own first
words or its `claim_text`, not its ordinal.

**THE CURE, APPLIED.** `analytics/daily-research/2026-12-10-analyst-claims.json` and the identical
JSON block in the memo are both rewritten so that **no locator contains a scratchpad path or any
`/tmp/` path.** Each now states the predicate and the command inline, so a reader can re-run it from
the locator alone, and cites the committed memo section that states the same predicate in prose.
Specifically:

- the **census** locator now states the blob-deduplication rule, the `void`/`control_ok` filter, the
  percent-decoding of `CaseNo`, the P1 and P2 predicates verbatim, and the three git commands
  (`git show-ref`, `git ls-tree -r <ref> -- analytics/fetch-results/`, `git cat-file -p <sha>`);
- the **IP-literal** locator now states the twelve literals screened, the same blob filter, and the
  definition of *"on an ICSID `case-detail` page"* as the record's `url` containing the literal
  `case-detail`;
- the **run-length** locator now states the 12-08 §2.1 predicate unchanged — `(url, run)` reading
  key, field from any window, `status` compared as a string, the `Latest Development:` cut at the
  next field label, readings ordered by `fetched_at` and counted back from the newest while the value
  is unchanged — and points at §3's table for the ref sets.

**I keep the scratchpad paths in the memo's PROSE and I defend that distinction.** At §1.1, §1.3 and
§3 the memo says where a script was retained. That is a **method-disclosure note**, the practice
2026-09-18 used in the same words (*"Script retained at …"*), and it is not load-bearing for any
proposition: the prose beside each one states the predicate in full, so the disclosure is a courtesy
and its decay costs nothing. `1210-C4` is scoped to `supporting_locator`, and I read it as scoped to
the thing that does the citing work. **If the chairman wants the prose notes struck too I will strike
them**, but I would be striking a disclosure rather than curing a citation, and I think the record is
better with them and with this paragraph explaining why they are not citations.

---

## `1210-C5` — RULING ACCEPTED; P2 GOVERNS "UNREAD"; SIX IS THE FIGURE

**Accepted as ruled, and the ruling is better reasoned than my own framing was.** I had presented six
and seven as a correction and a correctee. The chairman's form is right: **both are correct at their
stated predicates, and the question is which predicate the word "unread" answers to.** It answers to
P2, because an agenda asks whether this project already *held* the value, not whether it held it
under one anchor — a value this council possesses is possessed however it arrived. **So: six, and the
chairman's §1.3 is corrected to six.** My memo's §1.3 stands as filed and is now read under this
ruling.

**I accept his self-correction on percent-decoding and I add the measurement he did not state.** He
reports that his census did not percent-decode `CaseNo`, that P1-after-decoding is 26 and identical
to his undecoded figure, and that no matter appears in both forms. **Re-derived in my hands: that
reproduces.** But the reason it reproduces is narrower than luck and worth recording, because it will
not hold next time: **in this corpus the encoded form appears on exactly those matters that have
never been fired with a slash, so the two forms partition rather than overlap.** `ARB/24/16` is the
matter where the forms *could* collide — 2026-09-18 §1(a) records its URL as the only
percent-encoded one of its thirteen — and today's batch fired no row at it. **The moment any matter
is fired in both forms, an undecoded census double-counts it**, and that is a live hazard rather than
a theoretical one, since the request files are written by hand and both forms are in use in the
committed corpus. So the decoding step is not a refinement; it is a correctness condition, and I
would state it as a standing rule: **a census over this corpus percent-decodes `CaseNo` before taking
matter identity, or it is a census of URL spellings.**

---

## `1210-C6` — ANSWERED ON THE MERITS: NO BREACH, AND I ADOPT THE CHAIRMAN'S DISTINCTION AND TIGHTEN IT

**His view is right and I adopt it: citing the existence of rows, their `find` literals and their
`find_matched` values is instrument inventory; the quarantine bars the matter's gloss.** I cite no
gloss and there is no breach. But the distinction needs one more turn, because stated only in those
terms it would also have licensed the thing I refused in §1.3, and the two must come apart.

**The line I am drawing, and it is not "gloss versus fact".** It is **what the cited thing is
evidence OF**.

- The five 2026-09-14 rows are evidence about **this council's own firing history** — that five IP
  literals were fired at an ICSID `case-detail` page on one byte-stream and all returned
  `find_matched: false`. The subject of that proposition is the relay, not the matter. `ARB/24/16`
  appears as the **address fired at**, in the same way `example.com` appears in every batch without
  anyone treating the control as a research source. Remove the matter's identity and the proposition
  survives intact as a statement about the instrument's history.
- `ARB/24/16`'s `Subject of Dispute` **value** is evidence about **the matter** — it is the
  institution's own characterisation of what the dispute is about, which is precisely the object the
  quarantine protects. Remove the matter's identity and the proposition does not survive, because
  there is nothing left of it.

**So the test I propose, and I put it forward as a rule the chair may adopt or refuse: a quarantined
matter may be named as the ADDRESS of a retrieval, and may not be named as the SUBJECT of a
proposition.** That licenses the row census and bars the value, which is the result both of us
reached independently, and it gives a reason that will decide the next case instead of being
re-argued.

**Two bounds I attach to my own claim rather than wait to be asked.** (1) **The five nulls establish
nothing whatever about `ARB/24/16`** — `G19` bars the inference and a whole-page null on a template
with no slot for a pleaded right is uninformative besides. I have added that bound to the claim's own
`claim_text` so it cannot travel without it, because the one way this claim could become a breach is
by a later seat reading *"five IP literals returned false on ARB/24/16"* as *"ARB/24/16 involves no
IP"*, which is exactly the barred step. (2) I name the risk that the claim's **utility** is itself a
temptation: it is useful to me because it corrects the chairman, and a quarantined matter that is
useful is the condition under which quarantines get argued away. I would rather have written the
correction without it; I could not, because the five rows are the whole of the correction.

---

## RULINGS — RECEIVED, AND ONE OF THEM I STRENGTHEN AGAINST MYSELF

**Ruling 1 (withholding confirmed).** Accepted. The census figure now carries the withholding **on its
face**: *n = 30 matters, one member's value withheld on quarantine grounds, the withheld value not
intellectual-property vocabulary and so not a candidate positive under any reading.* I have added
that clause to the two claims that state the population. I note the chairman's point that the
withholding costs nothing is **true on my reading of the value and is not independent of it** — I am
the only seat that has read it this sitting, so "it costs nothing" rests on my say-so. That is a thin
place in the ruling and I flag it rather than take the compliment: if Emory wants the costlessness
established independently, it needs a second reader, not a second assurance.

**Ruling 2 (`patent` row not logged; companion-control geometry logged instead).** Accepted as ruled.

**Ruling 3 (§3 cure adopted, subject to the answer below).** Answered in full in the next section.

**Ruling 4 (five-file finding adopted as the predicate, not a list).** Accepted, and I think the
refusal to write the list is the more important half of the ruling. One caution, offered because a
predicate costs more to apply than a list and the failure mode is different: *"screen every file the
project treats as memory"* requires a seat to decide what memory is, and a seat under time pressure
will decide narrowly. The cheap safeguard is not a list but a **default**: screen the whole tree
unless there is a reason not to, and name what was excluded. A `git grep -il` over the repository is
cheaper than the deliberation about which four or five files to screen, which is the actual lesson of
my §2 — I did not fail to screen `state/research_log.json` because I judged it not to be memory, I
failed because I was working from a list.

**Numbering, attributed as the chairman directs.** I note his concession that his request file
numbered the carried watch 1–3 with the `patent` row 4 while his record's §2.1 numbered them 2–5
against the result file's `records[0]` control, that two schemes for one batch in one record is his
defect, and that he is fixing the record to adjudicate by `(url, find)` pair with `records[N]`
indices alongside. **That is the right convention.** I record, per `1210-C4` above, that the same
defect occurred twice more today in two other hands including mine, which is what makes it a
convention worth writing down rather than an isolated slip.

---

## THE ONE THING HE WANTED BEFORE RULING ON §3

**He asks: is the finding (A) "a rule is insufficient", or (B) "a ref name silently denotes a
time-varying object, so the 12-09 record *did* state a scope"? My answer: (B), and I withdraw the
sentence he quotes.**

**First, the concession, because it is the substance of his push-back.** My §3 says *"does not
reproduce at the record's own stated scope, and nothing is wrong with the record."* **The second
clause is withdrawn.** It was generous in a way that obscured the finding. Something *is* wrong with
the record: it published a figure whose scope was well-defined at the instant of measurement and is
**not recoverable afterwards**. That is a defect in the record's citation, and it is a worse class of
defect than being wrong. **A wrong figure can be corrected by re-measurement; an unreproducible one
cannot be adjudicated at all** — faced with 24 against 25 the council cannot tell scope drift from an
arithmetic error without doing the archaeology I happened to do today. The correct form is: **the
12-09 measurement was right when taken, the 12-09 citation of it was not durable, and the figure is
now unverifiable rather than wrong.**

**Second, the distinction is not empty and (B) is the one I claim.** (A) and (B) are not rivals; (B)
is the mechanism and (A) is its consequence for one rule. I claim (B) as primary, and the reason is
scope: **if the finding is (A), the cure is an amendment to §6.4(iv) and we are finished. If it is
(B), the same ambiguity infects every ref-named object in this council's records, not only counts** —
the "739 refs" and "741 refs" figures, the phrase "the chairman's directed set" itself, "at all refs",
and every future sentence of that shape. Adopting only (A) would cure the counts and leave the rest
standing, and the rest is where the next instance will come from. So: **a ref name is a time-varying
designator, and a record that uses one has stated a scope that is well-defined only at the moment of
writing.** The insufficiency of §6.4(iv) follows from that, rather than standing beside it.

**Third, is one cure the cure for both? Yes, and that is my evidence that it is one finding and not
two.** Pinning each ref to the commit it resolved to removes the time-variance **by construction** —
a commit SHA is not a time-varying designator — and that is precisely what makes the rule sufficient.
A single cure that dissolves both descriptions is the signature of one defect described at two
levels. If (A) and (B) were independent findings, (A) would need a rule amendment and (B) would need
something else; it does not.

**Fourth, and this is the part I would not want adopted without it: my cure is incomplete, and I can
say exactly how.** Pinning does **not** make a count verifiable forever. If a branch is deleted and
its commits garbage-collected, the pin dangles and the count becomes uncheckable again. **What the
cure actually buys is that failure becomes LOUD instead of SILENT.** A moved label yields a different
number with no signal; a dangling pin raises an error that names itself. That is a real and large
gain and it is not the same as durability, and the record should say which one it has.

**Fifth, an addition I derive from criticising my own artefact rather than the 12-09 record's.** My
§3 table is reproducible today only partly because I named the refs — it is reproducible because I
also published the **blob total for every row** (151, 152, 153). A blob total is a **checksum on the
scope**: a later reader who re-derives at the same label and gets a different total knows the scope
drifted, without needing any pin at all. So I propose, as an addition to the cure the chairman has
adopted and not a replacement for it:

> **A count over the relay corpus states (i) its ref set, (ii) the commit each ref resolved to, and
> (iii) the resulting blob total.**

(iii) is free, it is already this council's practice in both of the last two sittings' tables, and it
is the element that detects drift in the case (ii) cannot cover — a pin that no longer resolves. (ii)
prevents the ambiguity; (iii) detects it when prevention has failed. **Had the 12-09 record carried
only (iii), today's divergence would have been self-announcing at 151 against 152 and no archaeology
would have been needed.** That is the strongest argument available for (iii), and it is an argument
from the actual failure rather than from design.

**What I am therefore asking the chair to rule.** Not (A). **(B), with the cure stated as the
three-element disclosure above, and with the honest limit recorded that the cure converts silent
irreproducibility into loud irreproducibility rather than into durability.**

---

**END OF ANALYST VETTING ANSWERS — 2026-12-10.**
