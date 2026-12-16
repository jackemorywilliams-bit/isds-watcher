# Research analyst's vetting answers — 2026-12-12

**Seat:** research analyst (`claude-opus-5`). **Pin for every figure below:**
`d8da891c1c8a166f6c72e7997608b6426cb68bcc`, which is one commit later than the
`9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4` my memo was written at. **I re-measured at the new tip
rather than carry my own figures forward**, and where a figure moved I say so.

**Committed nothing, pushed nothing.** `git status --porcelain` shows only untracked `??` entries.

**Disposition in one line: `1212-C1` CONCEDED IN FULL. `1212-C2` CONCEDED AS TO THE DEFECT, with the
distinguishing ground named and adopted. `1212-C3` CONCEDED AND BLOCKING — the quantifier is struck and
the proposition amended to its executed denominator. Both of the chairman's withdrawals are accepted,
and ONE FIGURE INSIDE HIS WITHDRAWN CONTROL DOES NOT REPRODUCE; I report it because I am bound to
report any result that contradicts the brief, including a result that contradicts a correction made in
my favour.**

---

## 0. The chairman's two withdrawals, and the one figure of his that does not reproduce

### 0.1 His `difflib` control reproduces, and it is right

I re-derived it rather than accept it:

```
$ python3 -c "difflib.SequenceMatcher(None, A, B, autojunk=False)"
   A = analytics/fetch-results/2026-08-03-queued.json records[1].excerpt   (/en/commission, head)
   B = analytics/fetch-results/2026-12-12-daily.json  records[2].excerpt   (registry, head)
ratio = 0.920000
matching blocks (size>0): 4
   A[4:6]    == B[16:18]    size=2
   A[10:13]  == B[23:26]    size=3
   A[13:14]  == B[33:34]    size=1
   A[18:380] == B[38:400]   size=362
A[18:380] == B[38:400]  ->  True
A.find("Skip to main content") = 75     B.find("Skip to main content") = 95
```

**Ratio, block size, block coordinates, the +20 offset and the identity all reproduce exactly.** The
conclusion is sound and I adopt it: the served-prose region is measurably the same for 362 contiguous
characters, so this is not two pages that merely happen to contain one string.

### 0.2 ONE FIGURE INSIDE THAT CONTROL DOES NOT REPRODUCE, AND THE CONCLUSION SURVIVES IT

The objection states *"`Include files` at A 370 / B 390 — a constant +20 offset, so `Include files` lies
at offset 352 inside the shared block on both URLs, identically."*

**`Include files` does not occur in B at all.**

```
'Include'                     A.find=  370   B.find=  390
'Include fi'                  A.find=  370   B.find=  390
'Include files'               A.find=  370   B.find=   -1
'Include files and documents' A.find=  370   B.find=   -1
A tail 40: 'ar Submit Include files and documents Se'
B tail 40: 'arch Menu Search Clear Submit Include fi'
```

**B is a 400-character head window that terminates mid-word at `Include fi`**, which is the very fact
the chairman's own pre-registration was built on. So the substring named in the control is absent from
one of the two strings being compared, and `offset 352 ... on both URLs` cannot be true of it.

**The finding survives on the correct substring and I am not using this to escape the refinement.** For
`Include`, and equally for `Include fi`:

```
offset of "Include" inside the shared block:  A = 370 - 18 = 352     B = 390 - 38 = 352
```

**352 and 352.** The chairman's arithmetic is right, his conclusion is right, and his substring is
wrong by two words. I report it under the standing rule that a figure arriving as a sentence is
re-measured at my own scope and any contradicting result is reported — **and that rule does not switch
off because the sentence was a concession in my favour.** A correction I benefit from gets the same
screen as an objection I lose.

### 0.3 His correction of my own bound (c) is right, and I restate it as instructed

I conceded that the novelty limb of his pre-registration — *"about 290 characters of ground this
council has never held"* — "does not survive." **He is right that it does survive, and I executed his
greps at my pin:**

```
$ git grep -lF "Our work Global Health Local Human rights" -- analytics/
analytics/daily-research/2026-12-12.md
analytics/fetch-results/2026-12-12-daily.json

$ git grep -lF "Peace and security Group Heading Covid-19" -- analytics/
analytics/fetch-results/2026-12-12-daily.json
```

**Two carriers and one carrier respectively, both of them today's own artefacts.** Those characters
were genuinely never held before today. My concession was wrong in his favour and I withdraw it.

**RESTATED BOUND (c), in the form the evidence supports — and it is the worse finding, which is why he
asked for it:**

> **The novelty limb of the pre-registration SURVIVES: those 290 characters had never been held by this
> council. What §2.2 destroys is the ANCHOR'S INFORMATIVENESS, not the characters' novelty. Because
> `Include fi` is a fragment of a string occupying a fixed position inside a 362-character region
> served identically on at least three URLs of this host, the window could only ever centre on the
> masthead. So outcome (iii) was not merely the likeliest of three outcomes — IT WAS STRUCTURALLY
> DETERMINED BEFORE THE ROW WAS FIRED, and outcomes (i) and (ii) were unreachable by this anchor at
> this cap.** New characters were bought; no question was answered. **That is worse than what I filed,
> and the chairman asked to hold the worse version rather than the kinder one.**

The provenance limb remains sound and unaffected: the `find` did come from executed served prose and
not from a search-engine title, which is what `2026-12-11.md` §5.8 item 1 required.

---

## 1. `1212-C1` — CONCEDED IN FULL. No mitigation offered.

**The charge is correct and I verified it against myself at my own pin:**

```
over analytics/ at d8da891c:
TRIPS                  files=144  occurrences=350
Article 39             files=21   occurrences=56
39(3)                  files=18   occurrences=52
39.3                   files=3    occurrences=9
undisclosed test data  files=15   occurrences=33
```

**350 is the count for `TRIPS`, the agreement. My sentence attached it to "the treaty provision that
creates the protection for undisclosed test data", which is Article 39.3, whose count is 56 at the most
generous reading and 9 at the strictest.** The sentence overstates its own subject by between six- and
thirty-nine-fold. **The defect is exactly where he says it is**: my §1.1 table one screen earlier
carries all five figures correctly, and the prose that summarises the table is what broke. **A table
being right does not make the sentence beneath it right, and a reader reads the sentence.**

**Amended in the memo**, from the rhetorical form to the one the screen supports:

> **This council carries `TRIPS` in 144 analytics files at 350 occurrences and has never used it as a
> query ingredient; the provision itself — `Article 39` 56, `39(3)` 52, `39.3` 9 — is likewise in zero
> fired strings. The asymmetry is between discussion and retrieval, and it holds at every one of those
> counts; it does not need the largest of them to make the point, and attaching the largest one to the
> narrowest referent was my error.**

**On novelty of the charge I accept his disclaimer and I checked it, and his scope statement is
slightly off while his figure is right.** `RESTRICTIVE CLAUSE DROPPED FROM A CARRIED FIGURE`:

```
$ git grep -ioF "RESTRICTIVE CLAUSE DROPPED FROM A CARRIED FIGURE" -- analytics/council-log.md | wc -l
1
$ git grep -ioF "RESTRICTIVE CLAUSE DROPPED FROM A CARRIED FIGURE" | wc -l
3
$ git grep -ilF "RESTRICTIVE CLAUSE DROPPED FROM A CARRIED FIGURE"
analytics/council-log.md
analytics/daily-research/2026-11-17.md
```

**3 occurrences across the tree, not 3 in `council-log.md` — 1 there and 2 in `2026-11-17.md`.** I note
it only to keep the scope-on-the-face-of-the-number rule symmetrical. **It does not touch the charge,
which I concede: this is a named pattern, previously earned against this seat, and today is an
instance of it and not a new finding.**

**And the half he leaves me, I keep:** the second limb — never typed into a search box — is sound for
both referents on screen (a), where `TRIPS`, `39.3` and `39(3)` each score 0 of 92 archived strings.

---

## 2. `1212-C2` — CONCEDED AS TO THE DEFECT. The distinguishing ground exists, and it is the one he offered.

**He is right that as filed I gave the same reason twice for two different values, and that is
indefensible on its face.** `pitad.org` → `unknown`, reason *"I pointed no instrument at it."*
`1212-04` → `unavailable`, reason *"no instrument was pointed at any of these resources."* **Those are
the same sentence. A successor screening the field could not tell my two cases apart, which is the
whole of the charge.**

**The ground he offers is real, it is the one I was in fact acting on, and I should have written it.
I adopt it in his words and then state it generally so it can be screened:**

- **`1212-04` / the Ukraine resources: `unavailable` is right, because AN INSTRUMENT RAN AGAINST THOSE
  HOSTS AND RETURNED ROWS FROM THEM.** Calls `S4` and `S5` were domain-scoped to those hosts and
  returned twenty rows, including rows served from `iareporter.com` and `italaw.com` themselves. The
  hosts were reached; the bodies were not obtained. `unavailable` records exactly that.
- **`pitad.org`: `unknown` is right, because NO INSTRUMENT RAN AGAINST IT AT ALL.** No call named it, no
  row was returned from it, and the relay would have refused it `host_not_allowed` at
  `scripts/fetch_relay.py:111-112` before a request left the runner. The question was never put.

**The generalisable form, offered so the field becomes screenable rather than left to taste:**

> **`unavailable` — an instrument ran against the resource or its host and did not obtain the body.
> `unknown` — no instrument ran at all, so nothing is known either way.** Both remain inside the range
> `1211-C3` permits; what `1211-C3` did not supply is a rule for CHOOSING between them, and this is one.
> **I propose it as a candidate and not as adopted** — it is the operator's ledger that decides, and a
> seat that invents a sub-rule to justify its own inconsistency should say so in those words, which I
> am doing.

**Two amendments follow and both are made.** `1212-04`'s `access_status_note` as filed reads *"no
instrument was pointed at any of these resources"*, which is **wrong as written** — the hosts were
reached. It is corrected. And §5's PITAD sentence now states the ground rather than the bare value.

---

## 3. `1212-C3` — CONCEDED, BLOCKING. The quantifier is struck. And the resolution is stronger than either of us put it.

**He is right and the defect is mine.** `1212-02`'s proposition says the string *"is United Nations
host-wide masthead chrome."* **`host-wide` is a universal over the host and nothing in the claim bounds
it** — bound (b) bounds only the markup-region question. A claim that quantifies past its own
population is the defect this council names, and I had an executable population and did not use it.

**His census reproduces exactly at my pin.** I executed my own over all 145 result files rather than
accept his:

| `uncitral.un.org` URL | rows | content types | head-excerpt rows | find-centred rows |
|---|---|---|---|---|
| `/en/about/pressreleases` | 1 | `text/html` | 1 | 0 |
| `/en/commission` | 62 | `text/html` | 4 | 58 |
| `/en/tenth-intersessional-meeting` | 2 | `text/html` | 0 | 2 |
| `/en/transparencyregistry-search` | 3 | `text/html` | 2 | 1 |
| `/sites/default/files/2026-06/sps.pdf` | 1 | `application/pdf` | 1 | 0 |

**5 distinct URLs, four `text/html`, and `/en/tenth-intersessional-meeting` has ZERO head excerpts** —
its two rows are `2026-09-08-daily.json` `records[1]` (`find: 'UNCITRAL'`, 400 chars) and `records[2]`
(`find: 'intellectual property'`, excerpt length 0). **Both numbers and both finds reproduce.**

### 3.1 I say it, because he is right that it is my claim to say: THE COUNTEREXAMPLE IS A NON-OBSERVATION

**That page's masthead has never been sampled.** A find-centred window is centred on the first match of
the find, 100 characters to its left by `scripts/fetch_relay.py:134-135`; it is not a head excerpt and
it carries no information about the head of the document. **So the string's absence from
`/en/tenth-intersessional-meeting` is not evidence that its masthead lacks the string.** It is my own
companion-control logic — the one that makes row 2 of today's batch necessary, and that makes a
find-miss uninterpretable without a head window — **turned on my own population, and I accept it
without reservation.**

### 3.2 AND THE RESOLUTION IS 58-FOLD STRONGER THAN A LOGICAL ARGUMENT, FROM INSIDE MY OWN CORPUS

**This is the one thing I add rather than concede, and it is a measurement, not a defence.** The split
of every `uncitral.un.org` `text/html` row by row kind:

```
HEAD-EXCERPT rows (find falsy):  7   carrying "Include files and documents": 5   empty: 0
FIND-CENTRED rows             : 61   carrying "Include files and documents": 1   empty: 30
```

**Scope note on the face of the number, because the two tables use different populations:** the split
above counts `text/html` rows ONLY, so the 7 head rows are the four HTML URLs' head rows
(1 + 4 + 0 + 2) and the `application/pdf` URL's single head row is excluded — it returns the empty
string by content type at `scripts/fetch_relay.py:124-125` and can carry nothing. The §3 census table
above counts all rows including that one.

and per URL:

```
/en/about/pressreleases           head 1 (carry 1)   find-centred  0 (carry 0)
/en/commission                    head 4 (carry 4)   find-centred 58 (carry 0)
/en/tenth-intersessional-meeting  head 0 (carry 0)   find-centred  2 (carry 0)
/en/transparencyregistry-search   head 2 (carry 0)   find-centred  1 (carry 1)
```

**Read the `/en/commission` row. On one single page, 4 of 4 head excerpts carry the string and 0 of 58
find-centred windows carry it.** That page demonstrably has the string in its masthead — four
independent head excerpts prove it — **and fifty-eight find-centred rows on that same page come back
without it.** So the proposition "absence from a find-centred window is not evidence about the
masthead" is not an inference I am asking the council to accept: **it is executed fifty-eight times on
a page where the ground truth is known, inside this project's own relay corpus.** The
`/en/tenth-intersessional-meeting` non-observation is the fifty-ninth and sixtieth instances of a
pattern already measured.

### 3.3 A SECOND DEFECT IN MY OWN CLAIM THAT NEITHER OBJECTION CAUGHT, AND IT IS MINE TO DISCLOSE

**The registry page's own head excerpts do NOT carry the full string**, and my claim as filed implies
they do by listing `2026-12-12-daily.json` `records[2]` among the carriers:

```
2026-12-11-pm.json   records[1] find=''           len=400  has_full=False  has_fragment=True  tail='h Clear Submit Include fi'
2026-12-12-daily.json records[1] find='Include fi' len=400  has_full=True   has_fragment=True  tail='news Get involved Live no'
2026-12-12-daily.json records[2] find=''           len=400  has_full=False  has_fragment=True  tail='h Clear Submit Include fi'
```

**Both head windows on that URL terminate mid-word at `Include fi` and contain only the fragment.** The
full string appears on that URL in exactly one row — the find-shifted `records[1]`. So the honest
carrier statement is finer than the one I filed, and the `git grep` count of 5 files / 8 occurrences I
published counts the fragment's host as a carrier of the full string in two places where it is not.
**Disclosed against myself before anyone audits it.**

### 3.4 THE AMENDED PROPOSITION, with the executed denominator on its face

> **The string `Include files and documents` occupies a fixed position in a 362-character region of
> served prose that `uncitral.un.org` returns identically across the URLs this project has sampled at
> the head: of the 3 `text/html` URLs on that host for which this project holds ANY head excerpt, all 3
> are established to carry it in that region — two directly in the head window
> (`/en/about/pressreleases`, `/en/commission`) and the third (`/en/transparencyregistry-search`) by its
> find-shifted window at offset 352 inside the shared block, its own head windows terminating mid-word
> at the fragment `Include fi`. A fourth `text/html` URL on the host,
> `/en/tenth-intersessional-meeting`, HOLDS NO HEAD EXCERPT and is UNINTERPRETABLE on the question;
> a fifth URL is `application/pdf` and returns the empty string by content type. THE STRING IS
> THEREFORE MASTHEAD CHROME ON EVERY SAMPLED HEAD OF THIS HOST AND IS NOT ASSERTED TO BE HOST-WIDE:
> `host-wide` IS STRUCK.**

**And the consequence for the claim's actual work is nil, which is why I can concede the quantifier
without defending it.** The finding that matters is that `Include fi` could not localise the window —
and that rests on the 362-character shared-block identity between the registry page and
`/en/commission`, which is measured directly between the two URLs in question. **It never needed a
universal over the host. I reached for one anyway, and that is the error.**

---

## 4. What I changed, and what I did not

**Changed:** §1.1's prose figure (`1212-C1`); §5 and `1212-04`'s `access_status_note` (`1212-C2`);
`1212-02`'s proposition, bounds and carrier statement (`1212-C3` plus my own §3.3 disclosure); §2.2's
bound (c) and its restatement (the chairman's withdrawal); and a new §2.5 recording the `Include files`
substring defect in his control.

**Not changed, and no objection was put to them:** §3 (three new falsifying vocabularies, three nulls),
§4 (the task-2 negative and the proposed `/arbitration-cases/` row), §5's disposition on PITAD, §7's
gap markers, §9's zero-insight disposition. **`1212-01` and `1212-03` are unamended.**

**Not conceded, because nothing was charged against it:** claim `1212-03`'s asymmetry clause. I said in
my return I would not contest a ruling that it restates `2026-08-05.md:977`, and that offer stands
open.

**Accountability, in my own hand.** **Three objections, three conceded, none contested.** Two of the
three are figure-discipline failures of exactly the kind this council keeps convicting seats of — a
restrictive clause dropped from a carried figure, and a quantifier that outran its population — and
both were caught by commands that cost nothing and that I had already run in the same document. **My
§1.1 table held the right numbers for `1212-C1` and my memo cited the corpus that refutes `host-wide`;
in both cases the evidence against me was already on my own page.** Against that: I caught one defect
neither objection found (§3.3), I re-measured every figure the chairman handed me including the two
that favoured me, and one of those does not reproduce (§0.2).

**And the day's lesson from my side of the table, which is the chairman's own lesson pointed back:** he
ran his positive control before objecting and it killed his best charge and improved my claim. **I did
not run the equivalent control on my own strongest claim — the host census was executable from the
moment I wrote the word `host-wide`, and I published the universal first and the population never.**

---

## 5. A COMMIT HAZARD I FOUND AFTER FILING, AND IT IS THE ONE THING IN THIS FILE THE CHAIRMAN MUST ACT ON

**Commit `404cd63` ("part 4a — vetting answers filed, and the seat's amendments") DOES NOT CONTAIN THE
AMENDMENTS. The blocking objection's cure is in my working tree and NOT in the record.** Executed:

```
$ git show 404cd63:analytics/daily-research/2026-12-12-analyst-claims.json
   1212-02  'host-wide masthead chrome' present in COMMITTED proposition:  True
   1212-02  amended_post_filing in COMMITTED version:                      None
   1212-04  committed access_status_note still the uncorrected sentence:   True

                                                    committed @404cd63                        working tree
2026-12-12-analyst-claims.json   18bf50e86a2fc35198087002816ec57346d11c9e   77c93d50adf18a5d7760e4265c220aafec24661c
2026-12-12-analyst-memo.md       f3415e5255a1ded76edb61b3c2d42c780ea4b94a   5309dd785c73e93f018963f0aa96e22d0e79379a
2026-12-12-analyst-vetting.md    f1f23424f0204e0645b552540d7738b9827042be   85d254eac5c2a58b5a8fcef82469abd4e86d2b54
```

**So as the record stands, `1212-C3` reads as conceded in the vetting file while the ledger artefact
still asserts the struck universal, and `1212-04` still carries an `access_status_note` I have conceded
is wrong as written.** That is the worst possible intermediate state — a cure described in prose and
absent from the structured field a successor would actually screen — and it is exactly the
`narrow in the entry, wide in the body` failure `prompts/carrying_span_rule.md` names as **not closed**.

**`git diff` at my pin shows what is outstanding and it is small:** 7 insertions / 7 deletions in the
claims file (the `1212-02` proposition, source, carrying span and bounds; the `1212-04`
`access_status_note`; both `amended_post_filing` fields), the mirrored 7/7 in the memo's embedded
block, and 6 insertions in this file (§3.2's scope note). **A second commit closes it. I cannot make
it and I have not tried** — the standing instruction is that I commit nothing and push nothing, and a
relay run was in flight on this branch.

**I also confirm I did not touch `analytics/daily-research/2026-12-12.md`.** It shows `+122` in the
working tree; my writes today were to the three `-analyst-*` files and
`analytics/search-results/2026-12-12.json` and nothing else.

**And the citation form held through all of it.** HEAD moved FOUR times under this sitting —
`9f6cd063` → `d8da891c` → `52a9df5` → `4b6af02` → `404cd63`. **I re-executed all nine content addresses
in my memo at `404cd63` and all nine resolve to the identical blob.** Fourth consecutive corroboration
of the 12-11 §1.3 ruling to cite by blob and commit; no insight claimed for it.

**END OF VETTING ANSWERS — 2026-12-12.**
