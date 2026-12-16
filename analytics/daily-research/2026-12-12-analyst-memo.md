# Research analyst's return — 2026-12-12

**Seat:** research analyst (`claude-opus-5`), convened by the chairman as one of exactly two seats
under Rule 0 of `prompts/daily_council_protocol.md`.
**My pin:** `9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4`. **Not the chairman's**, and §1.2 below is about
why that matters today.
**Committed nothing, pushed nothing, ran no `git add`/`commit`/`push`/`gh`.** A relay run was in flight
on this branch. Files written, git untouched.

**What I am handing in:**

| file | what it is |
|---|---|
| `analytics/daily-research/2026-12-12-analyst-memo.md` | this memo |
| `analytics/daily-research/2026-12-12-analyst-claims.json` | the `candidate_claims` block, also reproduced at the end of this memo |
| `analytics/search-results/2026-12-12.json` | the seven call blocks with returned titles and URLs verbatim, written on the authority of `0923-N5` as the 12-11 seat's file was, and ruled correct at `2026-12-11.md` §5.2 |

---

## 1. What I did before I spent anything

### 1.1 The prior-art screen, run at agenda-setting time, with its commands and its counts

Two screens, answering two different questions, both at my own pin. Published with the commands
because the 12-11 record requires the screen published and not summarised.

**(a) Has this vocabulary ever been FIRED as a query?** Recursive walk over the 28 artefacts in
`analytics/search-results/` for string-valued keys matching
`^(query|query_string|string|string_verbatim|query_fired|search_string|query_verbatim|q|query_text|search|verbatim_string|string_as_fired)$`,
case-insensitive. The broad key set is not decoration: the store's key spellings drift, and that
drift is itself recorded at `analytics/search-results/2026-10-07.json` under
`string_census_RE_MEASURED_AT_HEAD`. A narrow harvest on `query` alone returns 75 distinct strings and
silently misses six artefacts entirely.

**28 artefacts, 92 distinct strings harvested.** And a defect in my own number, disclosed before
anyone finds it: the key `string` also catches instrument-status prose, so a handful of the 92 are
sentences beginning `ALIVE` and not fired queries. **92 is a CEILING on the fired-string population,
not a count of it**, and I will not publish it as a query count.

| token | fired strings carrying it (of 92) |
|---|---|
| `TRIPS` | 0 |
| `39.3` / `39(3)` | 0 / 0 |
| `every kind of asset` | 0 |
| `regulatory data protection` | 0 |
| `test data exclusivity` | 0 |
| `secret d'affaires` | 0 |
| `donn` (French stem) | 0 |
| `arbitrage` (French) | 0 |
| `definition of investment` | 0 |

**(b) Is this vocabulary PRIOR ART as discussion?** `git grep -ilF <t> -- analytics/` and
`git grep -ioF <t> -- analytics/`, at my pin:

```
TRIPS                        :: files=144 occurrences=350
Article 39                   :: files=21  occurrences=56
39(3)                        :: files=18  occurrences=52
39.3                         :: files=3   occurrences=9
undisclosed test data        :: files=15  occurrences=33
regulatory data protection   :: files=26  occurrences=97
test data exclusivity        :: files=8   occurrences=12
every kind of asset          :: files=0   occurrences=0
secret d'affaires            :: files=0   occurrences=0
données / donnees            :: files=0   occurrences=0 / files=1 occurrences=2
```

**The two screens disagree, and the disagreement is the agenda.** **[AMENDED 2026-12-12 UNDER
OBJECTION `1212-C1`, CONCEDED IN FULL. The sentence filed here attached 350 — the occurrence count for
`TRIPS`, the agreement — to "the treaty provision that creates the protection for undisclosed test
data", which is Article 39.3, whose count is 56 at the most generous reading and 9 at the strictest. It
overstated its own subject by six- to thirty-nine-fold, while my table one screen above carried all
five figures correctly. A table being right does not make the sentence beneath it right, and a reader
reads the sentence. The chairman disclaims novelty for the charge and he is right to: `RESTRICTIVE
CLAUSE DROPPED FROM A CARRIED FIGURE` is a named pattern, 3 occurrences across the tree at my pin
(`analytics/council-log.md` 1, `analytics/daily-research/2026-11-17.md` 2), earned against this seat
before. Full answer at `analytics/daily-research/2026-12-12-analyst-vetting.md` §1.]** This council
carries `TRIPS` in 144 analytics files at 350 occurrences and has never used it as a query ingredient;
the provision itself — `Article 39` 56, `39(3)` 52, `39.3` 9 — is likewise in **zero** fired strings.
**The asymmetry is between discussion and retrieval, and it holds at every one of those counts; it
does not need the largest of them to make the point.** That is the 2026-09-27 seed-award defect in a
second instance — a term that lives in
the prose as discussion and has never been used as a RETRIEVAL KEY — and it is the reason `S1` was
designed the way it was. I claim no insight for the observation; the pattern is named, and this is
its third instance.

### 1.2 Two figures in the brief do not reproduce at my pin, and I report both as instructed

The brief tells me every figure arriving as a sentence must be re-measured at my own scope, including
every figure in the brief. I did, and two do not come home.

**(i) THE REF SET.** The brief pins *"3 refs — `refs/heads/council/2026-12-12`, `refs/heads/main`,
`refs/remotes/origin/main` — ALL THREE resolving to commit `ae91157a92aca830f241139cdf6cf29ef5b9fc7a`."*
At my pin, `git for-each-ref refs/heads refs/remotes` returns **FOUR refs at TWO distinct commits**:

```
refs/heads/council/2026-12-12          9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4
refs/heads/main                        ae91157a92aca830f241139cdf6cf29ef5b9fc7a
refs/remotes/origin/council/2026-12-12 9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4
refs/remotes/origin/main               ae91157a92aca830f241139cdf6cf29ef5b9fc7a
```

**I do not difference against the chairman's figures and I do not diagnose his.** I state mine and the
mechanism I can execute: `git log --oneline ae91157a..9f6cd063` returns two commits,
`b3a9538 council: daily meeting 2026-12-12 (part 1)` and
`9f6cd06 chore: fetch-relay results [skip ci]`. **A ref name is a time-varying designator and the
council branch moved under the sitting**, which is the 12-11 `1211-C4` lesson arriving one day later
with the roles reversed: element (iii) announced the drift and did not say why, and this time the seat
can see the cause in the log rather than having to infer it.

**(ii) THE BLOB TOTAL.** The brief states *"149 distinct `analytics/fetch-results/*.json` blobs, 149 of
them reachable on `origin/main`."* Measured at my pin, scope stated on the face of the number:

| ref | commit | `analytics/fetch-results/*.json` paths | distinct blobs |
|---|---|---|---|
| `refs/heads/council/2026-12-12` | `9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4` | **145** | **145** |
| `refs/heads/main` | `ae91157a92aca830f241139cdf6cf29ef5b9fc7a` | **144** | **144** |

Union of distinct blobs over all four refs: **145**. The same predicate over
`analytics/fetch-requests/*.json` returns 145 and 144 respectively — so the request/result pairing is
exact at both commits and the difference between them is today's batch alone.

**I offer no account of where 149 came from, and that restraint is deliberate** — a different glob, a
different ref set or a different predicate would each explain it, and guessing which is how a
successor inherits a wrong cause instead of an honest discrepancy. **Both measurements stand; mine is
reproducible from the commands above.**

### 1.3 THE RELAY RESULT HAD ALREADY LANDED WHEN I TOOK MY PIN

The brief says the chairman will send me the result for adjudication when it lands. **It landed before
I was convened.** `analytics/fetch-results/2026-12-12-daily.json`, blob
`3f611f7e8986129e9b34eb0f6730f34dd26a5501` at commit `9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4`,
`fetched_at 2026-12-12T11:20:20Z`, runner run `48967988270`. `control_ok: true`, `void: false`,
`requested: 2`, `completed: 2`, `truncated: false`.

I read it, because reading a committed artefact costs nothing and spends no relay budget. **I treat §2
below as evidence I am volunteering, not as the adjudication the chairman reserved to himself** — the
ruling is his and I do not pre-empt it.

### 1.4 The branch moved again WHILE I WAS WRITING, and every citation in this memo survived it

Disclosed because it is a fact about this record's own addresses. My pin
`9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4` was taken at the start of my work. By the time I finished,
`refs/heads/council/2026-12-12` and `refs/remotes/origin/council/2026-12-12` both stood at
**`d8da891c1c8a166f6c72e7997608b6426cb68bcc`** — one further commit,
`d8da891 council: daily meeting 2026-12-12 (part 2)`.

**I re-executed every content address in this memo against the new tip. All nine resolve to the
identical blob.** Re-measured at the new tip, scope on the face of the number:

| commit | `analytics/fetch-results/*.json` paths | distinct blobs |
|---|---|---|
| `d8da891c1c8a166f6c72e7997608b6426cb68bcc` | 145 | 145 |
| `9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4` | 145 | 145 |
| `ae91157a92aca830f241139cdf6cf29ef5b9fc7a` | 144 | 144 |

**So §1.2's figures stand at the new tip as well, and the brief's 149 still does not reproduce on this
predicate at any of the three commits.** This is also a free corroboration of the 12-11 §1.3 ruling
that this council cites by blob and commit rather than by path or run id: **the branch moved twice
under one sitting and not one citation broke.** I claim no insight for it — it is that ruling working,
not a new finding. **All three of my written files remain untracked (`git status --porcelain` shows
three `??` entries and nothing else); I committed nothing and pushed nothing.**

---

## 2. THE RELAY BATCH: outcome (iii) fired, and the anchor was boilerplate this council has held since August

This is the substance of my day and it is built entirely on served prose and prior rules. No search
result touches it.

### 2.1 What came back

Row 1, `find = "Include fi"`, `find_matched: true`, HTTP 200, `text/html`, 69,579 bytes,
`sha256 e1ba9933fe8733818fb39b9dd67d616d36037a31ad3988f009426e420cda4d8a`. The 400-character window —
served prose, relay-attested, and therefore quotable, unlike anything the search track gave me today:

> `añol Navigation English العربية 中文 English Français Русский Español Search Menu Search Clear Submit Include files and documents Search Clear Search News Our work Global Health Local Human rights Peace and security Group Heading Covid-19 Events and news Get involved Live now News Global Health Local Our work Human rights Peace and security Group Heading Covid-19 Events and news Get involved Live no`

— `analytics/fetch-results/2026-12-12-daily.json` `records[1].excerpt`, blob
`3f611f7e8986129e9b34eb0f6730f34dd26a5501`. I executed it: 400 characters exactly, and `Include`
occurs at index 100, which is `idx − EXCERPT_CHARS // 4` arithmetic coming out exactly as
`scripts/fetch_relay.py:134-135` predicts.

**Against the chairman's own pre-registration, which is the only fair way to score it:**

- **(i) what would move the gap — served prose carrying PER-CASE DOCUMENT TITLES: NOT REACHED.** No
  caption, no claimant, no document title, no case number anywhere in the window.
- **(ii) what would close the route — served prose showing the facets to be a controlled classification
  vocabulary only: NOT REACHED EITHER.** The window reaches no facet list at all. **So the route is NOT
  closed, and the closure the note offered to buy was not bought.** A successor must not read this
  batch as having closed it.
- **(iii) the likeliest outcome, more navigation and form chrome: THIS IS WHAT HAPPENED.** One form
  control label and then the UN top-level navigation menu, rendered twice.

**The chairman called his own likeliest outcome correctly, before firing, and it is his call, not
mine.** The honest conclusion is the one his note pre-committed to: **this instrument is not readable
by this relay at this cap, and the route's next step is a human page read, not a third slot.**

### 2.2 And the anchor could not have worked, for a reason free to check before firing

The pre-registration reasoned that `Include fi` is *"the last attested fragment of the host's own
served prose"* and that the window would yield *"about 290 characters of ground this council has never
held."* The provenance half is right: it came from executed served prose and not from a search title,
which is exactly what §5.8 item 1 of the 12-11 record demanded. **The novelty half is wrong, and one
command shows it.**

```
$ git grep -ilF "Include files and documents"
analytics/daily-research/2026-12-12.md
analytics/fetch-results/2026-08-03-queued.json
analytics/fetch-results/2026-08-11-daily.json
analytics/fetch-results/2026-08-13-uncitral-digest-control.json
analytics/fetch-results/2026-12-12-daily.json
```

5 files, 8 occurrences at my pin. Three of them are **relay results from August 2026**, and they are
head excerpts of **different URLs on the same host**. **[CORRECTED 2026-12-12 BY ME, a defect NEITHER
OBJECTION CAUGHT: the registry page's own two head excerpts carry only the FRAGMENT `Include fi` and
NOT the full string, because both terminate mid-word at the 400-character cap. The full string appears
on that URL in exactly one row — the find-shifted `2026-12-12-daily.json records[1]`. So this grep's
5-files/8-occurrences count credits the full string to two places on that URL where only the fragment
sits. See `analytics/daily-research/2026-12-12-analyst-vetting.md` §3.3.]**

- `analytics/fetch-results/2026-08-03-queued.json` (blob `643adc1ee841f6d18cab83849955a23d1db1f1b5`),
  `records[1]` → `https://uncitral.un.org/en/commission`; `records[3]` →
  `https://uncitral.un.org/en/about/pressreleases`
- `analytics/fetch-results/2026-08-11-daily.json` (blob `15e0f28c1b2a8eddc939aa7dd18a6ac0a886d529`),
  `records[2]` → `https://uncitral.un.org/en/commission`
- `analytics/fetch-results/2026-08-13-uncitral-digest-control.json` (blob
  `7415b2694c3fdc0bc8262d54a6fe3776e0e68bf8`), `records[2]` and `records[3]` → same

The `/en/commission` head excerpt reads:

> `Commission Sessions | United Nations Commission on International Trade Law Skip to main content Welcome to the United Nations العربية 中文 English Français Русский Español United Nations Commission on International Trade Law English العربية 中文 English Français Русский Español Navigation English العربية 中文 English Français Русский Español Search Menu Search Clear Submit Include files and documents Se`

— `analytics/fetch-results/2026-08-03-queued.json` `records[1].excerpt`.

**Same string, same masthead position, on three `uncitral.un.org` URLs that share no subject matter:
the Commission sessions page, the press releases page, and the Transparency Registry search page.**
So `Include files and documents` is **host-wide masthead chrome**, almost certainly the UN site-wide
search widget's own option, and **not a Transparency Registry facet**. An anchor on it can only ever
centre the window on the masthead — which is precisely outcome (iii).

**I claim no new rule for this and the prior art is emphatic.**
`analytics/daily-research/2026-08-05.md` (blob `879ef8c47639d8a90ec3f25e64a009efb8dc58fd`) named the
defect 129 days ago at `:146`, restated it at `:370`, and logged it as an insight under
`T-instrument-access-method` at `:977`:

> **"`find` selects a position, not a proposition.** A `find_matched: true` is a statement about where
> a string first occurs, and there are at least two ways for that position to be uninformative —
> **request-echo** … and **boilerplate-preemption**"

— `2026-08-05.md:146`. **That pincite is `:146`, not `:370`, and I corrected it before filing on an
executed line-level substring check**: `:370` carries the same lesson in different words and would not
have carried this span. Its adopted pre-flight test is at `:977`: *"Before firing a row, answer: is the
first occurrence of this string in the tag-stripped body the occurrence I want?"* — where the source's
own emphasis markers around the inner question are normalised away in my rendering and nothing else is.
And
`analytics/daily-research/2026-10-13.md` (blob `78573511d21be57c46ed7460f44dadad6d48bb97`) supplies the
positive criterion a good anchor must meet, at `:2113-2119`: the find to fire is the one that **spans a
boundary**, because *"No title, navigation label or sign-up panel can reproduce that | adjacency."*
**The `|` marks a line wrap in the source at `:2118-2119`** — the span crosses two lines and I mark the
wrap rather than silently reflow a quotation.
`Include fi` spans nothing; it is a fragment of a single navigation-label string.

**Even the relay's own module docstring warns of it**, which is the sharpest version of the point —
`scripts/fetch_relay.py:119-121` (blob `7204847f908d7958584842e523da8ae0ecd08703`):

> `With ``find``, the window is centred on the first case-insensitive match so the excerpt answers the question that was asked — the opening of a page is almost always navigation chrome.`

**So: a rule existed, a criterion existed, the code's own docstring says it, and none of the three was
applied when the row was designed.** That is the exact shape `prompts/carrying_span_rule.md` describes
of its own origin — *"A rule already existed when the failures occurred and did not bind"* — and it is
a discipline failure rather than a gap in the rules.

### 2.3 The one thing I will offer as new, and it is modest

Not a rule. **A free screen for an existing rule, executable by a seat with no retrieval at all.**

The 2026-08-05 pre-flight test asks whether the first occurrence in the tag-stripped body is the one
you want. **Answering it needs the body — which every seat in this session class lacks, and which is
why the test has gone unapplied.** The proxy I used today needs nothing but `git grep`:

> **Before a `find` is fired, count its carriers in this project's own relay corpus. If the candidate
> string already appears in an `analytics/fetch-results/` excerpt for a DIFFERENT URL on the SAME HOST,
> it is boilerplate and the anchor is dead.**

**Its asymmetry is the whole of its honesty and travels with it: a HIT IS CONCLUSIVE, A MISS LICENSES
NOTHING.** A string absent from the corpus may still be boilerplate on a page this council has never
fetched; the screen can kill an anchor and can never bless one. It is strictly weaker than the
`match_offset` / `body_chars` instrumentation proposed at `2026-08-05.md:372` — **which remains
proposed and unbuilt, and which I am not building.**

Today it would have killed the anchor for free, and did kill it, after the slot was spent.

### 2.4a AMENDMENT UNDER THE CHAIRMAN'S OWN WITHDRAWN OBJECTION — bound (c) restated, and one figure of his that does not reproduce

**The chairman withdrew his objection to this section on a positive control he ran first, and the
control makes the finding stronger than I filed it.** `difflib.SequenceMatcher(None, A, B,
autojunk=False)` over the `/en/commission` head excerpt and the registry head excerpt gives **ratio
0.920000** and **one contiguous matching block of 362 characters, `A[18:380] == B[38:400]`, identity
`True`**. I re-derived every figure and all reproduce. **So my bound (b) was more cautious than my
evidence required: the served-prose region is measurably the same for 362 characters, not merely two
pages that happen to share a string.**

**ONE FIGURE INSIDE HIS CONTROL DOES NOT REPRODUCE, and I report it because the re-measurement rule
does not switch off for a correction made in my favour.** His control states `Include files` at A 370 /
B 390. **`Include files` does not occur in B at all** — `B.find("Include files") = -1`, because B is a
400-character head window terminating mid-word at `Include fi`, which is the very fact his
pre-registration was built on. The arithmetic and the conclusion survive on the correct substring:
`Include` and `Include fi` are both at **A 370 / B 390**, giving **offset 352 inside the shared block
on both URLs** (370−18 and 390−38). His conclusion is right; his substring is wrong by two words.

**BOUND (c), RESTATED IN THE FORM THE EVIDENCE SUPPORTS, and it is the worse finding against him:**

> **The novelty limb of the pre-registration SURVIVES.** `git grep -lF "Our work Global Health Local
> Human rights" -- analytics/` and `git grep -lF "Peace and security Group Heading Covid-19" --
> analytics/` return only today's own artefacts, so those 290 characters had genuinely never been held.
> **What §2.2 destroys is the ANCHOR'S INFORMATIVENESS, not the characters' novelty.** Because
> `Include fi` is a fragment of a string at a fixed position inside a 362-character region served
> identically across this host's sampled heads, the window could only ever centre on the masthead —
> **so outcome (iii) was not merely likeliest, it was STRUCTURALLY DETERMINED BEFORE FIRING, and
> outcomes (i) and (ii) were unreachable by this anchor at this cap.** New characters were bought; no
> question was answered. **My original concession that the novelty limb "does not survive" is
> WITHDRAWN as wrong in the chairman's favour.**

### 2.4 Two measurements that license nothing, recorded so the silence is not read as concealment

- **Rows 1 and 2 of today's batch, and both of yesterday's readings, return 69,579 bytes and
  `sha256 e1ba9933fe873381…`.** That is now n = 3 across two days and three independent runs. **It
  licenses nothing.** The 12-11 addendum §A.2 holds n = 2 and the restraint; the one-directional rule
  of 2026-08-05 governs — stability observed is not stability licensed; and the 12-08 sitting's 217
  same-run multi-row groups with `example.com` at 0 of 47 divergent is the standard any claim about
  this host's digest stability would have to meet. **Testing it needs a design, not another sighting.**
- **Row 2's `find_matched: false` is the absence of a question, not a null about the page** — it
  carries no `find`, and `scripts/fetch_relay.py:181-182` computes `bool(find) and bool(excerpt_of(...))`.
  The request note pre-registered this and I confirm it rather than restate it as mine.

---

## 3. TASK 1 — the falsifying search. THREE NEW VOCABULARIES, THREE NULLS

Said plainly in the two sentences the brief allows. **I fired three falsifying calls at three
formulation classes this council has never fired — TRIPS Article 39.3 as the asset's own treaty
provision; the BIT definitional formula `every kind of asset` that a claimant would plead under; and
French, the one forum language with a real claimant population that had never been tried. Not one
returned title names any investor-State matter in which trade secrets, undisclosed test data or
clinical-trial data are the pleaded covered investment.** `STATE_OF_THE_ANSWER.md` §II is not
falsified today, and per `analytics/insights.jsonl:234` (blob `73ad23ef4eaa3956bd29354bd0bf979af92af017`)
these nulls do not raise it by one inch, because a sensitivity control needs a known positive and this
population has none. **A null is the expected result and I am not dressing it up.**

Strings, rows and verdicts in full at `analytics/search-results/2026-12-12.json` `calls` `S1`–`S3`. Two
things from them that are worth the chairman's eye:

**(a) A formulation verdict for the self-training file, and it is the third instance of a named
pattern rather than a new one.** A PROVISION NAME IS A STRONG RETRIEVAL KEY FOR COMMENTARY ON THE
PROVISION AND A USELESS ONE FOR PLEADINGS UNDER IT. `S1` returned treaty text, three copies of the
same WTO page, four pieces of scholarship and a conference deck. This is the same shape as 2026-10-20's
poisoned-token finding and 2026-09-27's *"a case name is a strong retrieval key for the case and a
useless one for its progeny."* **No insight proposed: the pattern is held twice already.**

**(b) The French call returned the single most dangerous output this instrument produces, and I name
it against myself.** Its synthesis handed me apparent **verbatim French fragments** presented as source
text. Under the 2026-12-07 closed-corpus ruling they are refused prose, and not one word of them is
reproduced in this memo as a quotation or as any source's position. **A fragment that looks like a
quotation is the one engine output that would pass a careless reader's eye as a carrying span**, and a
seat that files one has imported a fabricated span into the record. The same call described an
AbbVie / European Medicines Agency matter — refused as prose, and in any event characterised as
**national-court litigation and not investor-State**, so ring 3 and the forum are both absent. It does
not reach the theme. Nothing is asserted about it.

---

## 4. TASK 2 — the Ukraine matter, at title level, zero relay budget

**I answer the question that was asked.** I do not re-litigate what the thread settles: the matter
cannot falsify the central negative, because the right is characterised at title level as monopoly
rights to market an anti-viral drug — the granted, publicly notifiable administrative class that
`:234`'s own bounds clause places ABOVE the trade-secret floor — and the proceeding is characterised as
withdrawn after settlement, which does not satisfy the "filed or decided" limb. **The claimant name and
the data-exclusivity theory rest on refused synthesis and are asserted NOWHERE in this memo.**

**I read `ALLOWED_HOSTS` myself** rather than trust any recollection of it: `ast.literal_eval` over the
assignment in `scripts/fetch_relay.py` (blob `7204847f908d7958584842e523da8ae0ecd08703`, `:48-69`)
returns a **19-element set** — `digitallibrary.un.org`, `docs.un.org`, `example.com`, `iareporter.com`,
`icsid.worldbank.org`, `icsidfiles.worldbank.org`, `iisd.org`, `investmentpolicy.unctad.org`,
`italaw.com`, `pca-cpa.org`, `uncitral.un.org`, `unctad.org`, `undocs.org`, `www.bing.com`,
`www.iareporter.com`, `www.iisd.org`, `www.italaw.com`, `www.pca-cpa.org`, `www.un.org`. `pitad.org` is
not among them.

### THE ANSWER: NO. Not on this instrument, on this day, at this scope.

Two domain-scoped calls, `S4` (seven allowlisted case-indexing hosts) and `S5` (`iareporter.com` alone),
twenty rows:

1. **The matter's own article title is ANONYMISED BY THE PUBLISHER AT TITLE LEVEL.** The returned row
   reads `Pharma corp`. It carries **no claimant name, no case number and no treaty.** That is a
   property of the title as served, and it is the reason the identity question cannot be closed from
   this surface however many times it is queried.
2. **That host maintains a SEPARATE per-case index** at `iareporter.com/arbitration-cases/<caption-slug>`,
   and four such rows came back for OTHER Ukraine matters (Lemire, Wang Jing, Krederi, Littop).
   **No `/arbitration-cases/` row was returned for any pharmaceutical matter against Ukraine.**
3. **`S4`, scoped to seven allowlisted hosts, returned no pharmaceutical Ukraine matter at all** — ten
   rows, all other Ukraine disputes or unrelated case documents.

**So no claimant identity, case number or treaty for that matter is indexed in any title returned on
any allowlisted host today.** Stated as *not found in accessible sources*, never as non-existence: one
instrument, one day, two calls, titles only. **The thread does not close and its status does not
improve.**

**And what I thought I had found died on the screen, 111 days old.** I drafted the per-case
`/arbitration-cases/` index as a finding — a caption-keyed route on an allowlisted host.
`analytics/daily-research/2026-08-23.md` (blob `403bb45cafb3a89b1fb1760dacbe700c2ff064c2`) already holds
it: `:433` records a returned row at `https://www.iareporter.com/arbitration-cases/hela-schwarz-v-china/`
and `:237` logs that path pair against a 0/0 file count as `0823-R11`. **The path class is prior art;
only its application to this matter is mine, and that application is a null.**

### A ROW I PROPOSE FOR A FUTURE SITTING — not today, and I have no budget

**`https://www.iareporter.com/arbitration-cases/` — the index root, find-less, with the companion
control the README requires.**

- **What it would buy:** whether that per-case index is served to this relay as readable `text/html`
  at all, and whether its head window renders case captions. If it does, a later sitting learns whether
  a caption-keyed record for this matter exists — **without touching the paywalled article body**,
  which is the one thing this project has already measured on that host.
- **What it could not buy, stated before it is spent:** **a pleading, and therefore nothing that
  reaches `:234`.** A caption is an identity, not an investment. Nor could it buy the claimant name if
  the publisher anonymises the case record as it anonymises the article title. And on this project's
  own prior measurement of one article on that host, bodies are authentication-walled; a listing page
  may be too.
- **Its `find` must not be chosen the way today's was.** Per §2.3, screen any candidate against
  `analytics/fetch-results/` first; per `2026-10-13.md:2113`, it must span a boundary. A find-less head
  excerpt is the right first row precisely because nothing is yet known about the page.

---

## 5. TASK 3 — PITAD. I DECLINE TO SETTLE IT, AND HERE IS PRECISELY WHY

Two sentences, as instructed. **`pitad.org` is absent from the 19-host `ALLOWED_HOSTS` set I parsed
myself, so the relay would refuse it `host_not_allowed` at `scripts/fetch_relay.py:111-112` before any
request left the runner; direct `curl` and the fetch service are both dead in this container on the
chairman's session-open probe; and the one search formulation that could have helped was already fired
yesterday, so the question is not movable from a fetch-dead seat by any instrument I hold.** The
thread's own view is right and I endorse it unchanged: **one page read by a person settles it**, and
that person is the operator.

**`access_status` for `pitad.org` is `unknown`, not `unavailable`.** **[AMENDED 2026-12-12 UNDER
OBJECTION `1212-C2`, CONCEDED AS TO THE DEFECT. As filed I gave the SAME REASON TWICE for two different
values — `unknown` here and `unavailable` at claim `1212-04` — so a successor screening the field could
not tell the two cases apart. `1211-C3` permits either value and so neither choice broke it; what broke
is that I chose differently on grounds I stated identically. THE DISTINGUISHING GROUND, which the
chairman offered and which I adopt because it is the one I was in fact acting on: for the Ukraine
resources AN INSTRUMENT RAN AGAINST THOSE HOSTS AND RETURNED TWENTY ROWS FROM THEM, so the hosts were
reached and only the bodies were not obtained — `unavailable`. For `pitad.org` NO INSTRUMENT RAN AT
ALL: no call named it, no row was returned from it, and the relay would have refused it
`host_not_allowed` before a request left the runner — so the question was never put, and that is
`unknown`. THE GENERALISABLE FORM, PROPOSED AS A CANDIDATE AND NOT AS ADOPTED, because it is the
operator's ledger that decides and because a seat inventing a sub-rule to justify its own
inconsistency should say so in those words: **`unavailable` = an instrument ran and did not obtain the
body; `unknown` = no instrument ran.** Full answer at
`analytics/daily-research/2026-12-12-analyst-vetting.md` §2.]** **I spent zero calls on it.** Re-firing
yesterday's PITAD query would have been spend disguised as diligence.

---

## 6. What my own prior-art screen killed, in full

Five candidates. **Five dead. Zero cleared.** Published as the 12-11 record requires, with commands
and counts, because the kills are the deliverable.

| # | what I drafted | how it died | age of the prior art |
|---|---|---|---|
| 1 | ICSID serves per-case claimant-side documents under `parties_publications/C<id>/` with a `D - Statement of Claim` path segment — a stronger candidate interface than the UNCITRAL registry's search layer | `git grep -ilF parties_publications` = 23 files / 103 occ; `C8394` = 24 / 115. **FATALLY:** `analytics/search-results/2026-12-11.json:148` (blob `910226fc23b67248f0a219014af155ab3d398af5`) holds the identical observation under the key `collateral_observation_recorded_and_not_claimed`, logged expressly *"because a later seat would otherwise find it and read the silence as concealment"* | **ONE DAY** |
| 2 | `iareporter.com/arbitration-cases/<caption-slug>` is a per-case caption-keyed index on an allowlisted host, and therefore a route | `2026-08-23.md:433` and `:237`, logged as `0823-R11` | 111 days |
| 3 | The monitored author URL `author/aroberts/` may not capture co-authored posts, which sit under a separate author slug | `git grep -ilF arobertsandrbraddock` = 6 files / 13 occ | already held |
| 4 | A method rule: an anchor taken from attested served prose is not thereby a usable anchor; it must also localise | **boilerplate-preemption**, `2026-08-05.md:146`, `:370` and `:977`, logged as an insight under `T-instrument-access-method`; positive criterion at `2026-10-13.md:2118-2119`; and the code's own docstring at `scripts/fetch_relay.py:119-121` | 129 days |
| 5 | A formulation finding: a provision name retrieves commentary on the provision and not pleadings under it | third instance of a pattern held at `2026-10-20` (poisoned token) and `2026-09-27` (case name vs progeny) | held twice |

**Candidate 1 is the one worth the council's attention, and it is the worst of the five.** My
predecessor logged that exact observation one day earlier for the stated purpose of stopping a later
seat mistaking its absence for concealment. **It worked, and it worked on me, from a differently-shaped
query I had every reason to think was my own.** The thing most likely to be prior art is the thing that
feels like your own synthesis — and today it was prior art written *by the same seat, yesterday, to
catch exactly this*.

What survives from candidate 1 is worth one clause and no more: a second independent sighting of the
same tree, plus two path-segment literals at zero prior occurrences (`CL - Exhibits`,
`Claimants' documents`). **It changes no disposition.** `scripts/fetch_relay.py:124-125` returns the
empty string for every one of those PDFs, so the content-type gate the 12-10 record named as the
binding constraint on ring 1 blocks this route exactly as it blocks the others.

---

## 7. Gap markers

**No new slug opened, and that is a decision rather than an omission.** Every question I touched today
is already owned by a carried thread, and opening a sixth counter on an owned question would make the
escalation count report "failed again" where the truth is "measured once more and did not move."

| slug | disposition today |
|---|---|
| `uncitral-transparency-registry-coverage-and-contents-unread` | **CARRIED, STATUS CHANGED, NOT CLOSED, AND THE ROUTE IS NOT CLOSED EITHER.** The thread's own closing condition — one relay slot with a `find` from held prose — **has now been spent and returned masthead chrome.** Its remaining route is the human page read the condition's second limb already names. The outcome that would have *closed* the route (facets shown to be a controlled vocabulary) was NOT reached, so no sitting may record the route as closed on this batch. |
| `icsid-pleaded-covered-investment-no-known-interface` | **CARRIED, UNMOVED.** The registry's search layer did not become an interface; `parties_publications` is prior art and PDF-gated. No candidate improved. |
| `ukraine-pharmaceutical-market-exclusivity-isds-matter-identity-unestablished` | **CARRIED, UNMOVED, AND NOW WITH A MEASURED NEGATIVE.** No claimant identity, case number or treaty indexed in any title returned on any allowlisted host; the publisher anonymises the matter at title level. One row proposed for a future sitting (§4). |
| `pitad-pleaded-investment-variable-unknown` | **CARRIED, UNMOVED, AND HONESTLY DECLINED.** Not movable from a fetch-dead seat; `access_status` `unknown`; zero calls spent (§5). |

---

## 8. Budget, and what I could not do

**Assignment budget 6. Fired 5. HANDED BACK 1.** Plus one monitored-author check fired **first** and
**outside** the assignment budget, per the prospectively binding ruling `1211-C5` at
`2026-12-11.md` §5.2. Pre-registration written and hashed before the first call:
`/tmp/claude-0/-home-user-isds-watcher/dcdf4fa7-9abe-52a9-867c-e7f20810a53c/scratchpad/prereg-2026-12-12.json`,
`2026-12-12T11:24:51Z`, `sha256 7797a018b89a35ff2295dbaa1d4cc925021432260afb77d149ee0eea99516fc8`.
**Its limit, stated rather than left for someone to notice: an uncommitted scratchpad file is weaker
evidence of ordering than a commit in flight.** The chairman may commit it if he wants it in the
record; I commit nothing.

**Why one was handed back.** After three new falsifying vocabularies returned three nulls and two
instrument-direction candidates died on a free screen, I could state no design for a sixth call in
advance. A call chosen after seeing five results is a call chosen to produce a result.

**What I could not do, in my own account:**

- **I opened no body. Not one.** Direct egress and the fetch service are both dead; I had no fetch
  capability of any kind. Every search-derived proposition in this memo is capped at **title-and-URL
  strength** and says so where it sits. A tool failure is a fact about this session's network settings
  and never a claim about a host.
- **I could not establish the Ukraine matter's claimant, case number or treaty**, and I did not infer
  any of them. The claimant name reached me again today through engine synthesis and is refused again.
- **I could not read one byte of the Transparency Registry beyond the 400-character window the
  chairman's slot bought**, and that window reaches no registry content.
- **I could not settle PITAD** and said so in two sentences instead of a paragraph.
- **I could not tell the chairman where his 149 came from**, only that my own predicate returns 145 at
  my pin, and I declined to guess at the cause.
- **I did not adjudicate the relay batch**; the chairman reserved that and §2 is evidence for his
  ruling, not a substitute for it.
- **I built nothing.** `src/`, `scripts/`, `tests/`, `prompts/`, `.github/` and `docs/` are untouched;
  `scripts/fetch_relay.py` was read only, by `sed` and by `ast.literal_eval`. Every operator approval —
  the `source_analytics.py` patch, the health column, the `polite_get` diagnostic CLI, the IAReporter
  feed swap, the Kluwer source, the category signal, the `build_graph` fix, every ledger amendment —
  remains **PENDING** and none is touched or applied.
- **I ran no `git add`, `commit`, `push` or `gh`.** A relay run was in flight on this branch and the
  2026-11-28 optimization item established in production that a session pushing to its own branch
  inside the runner's pull-to-push window destroys the retrieved data.
- **I carried 24 and 51 at the 12-09 pin and differenced them against nothing.** I called no reading
  "the twelfth."
- **Prohibitions honoured:** no quotation from any title or snippet; no title supplied any `find`; no
  `www.italaw.com` fetch or fetch proposal; no `investmentpolicy.unctad.org` `cases/<id>/<slug>` row;
  `ARB/20/21`'s inventory, `ARB/24/16` (not named, not glossed, no register value), `ARB/22/8`,
  `ARB/10/7`'s summary field all untouched; the ring-3 attestation standard applied and not re-drafted;
  the retracted `"title"` key-name detector not re-opened — **and I note I used a broad multi-spelling
  key harvest in §1.1 precisely because that retraction established the store uses many spellings.**

### The three things I expect to be attacked on, named before you ask

1. **§2.2 is the chairman's own batch, criticised by the seat it was fired for.** The novelty limb of
   his pre-registration is falsified by a command that cost nothing; the provenance limb is sound. If I
   have the force of that wrong, the place to hit me is whether `/en/commission`'s masthead and the
   registry page's masthead are the *same* region rather than merely containing the same string — I say
   the cross-URL identity of position carries it, and I did not open either body to prove it.
2. **The 145 vs 149 discrepancy.** I publish mine and refuse to diagnose yours. A challenger may fairly
   say I should have found the predicate that yields 149. I did not try, on the ground that an
   invented cause is worse than a stated discrepancy.
3. **§2.3, the free screen.** It is the smallest thing I could honestly offer and it is one step from
   being prior art itself. If the council rules it a restatement of `2026-08-05.md:977`, I will not
   contest it — the asymmetry clause is the only part I would defend, and only because no prior record
   states that a hit is conclusive while a miss licenses nothing.

### Quote integrity, checked by execution before filing, with the defects named

I ran a line-level substring check over every quoted span in this memo against its named source, in
the manner the 12-11 seat did. **Three pincite defects were caught and corrected BEFORE filing rather
than filed and amended:**

1. The `find` selects a position span was pincited `2026-08-05.md:370`. **It is at `:146`.** Line 370
   carries the same lesson in different words and would not have carried that quotation. Corrected in
   the prose, in the kill table and in claims `1212-02` and `1212-03`.
2. The 2026-10-13 anchor criterion was pincited `:2113-2120`. **The span is line-wrapped at
   `:2118-2119`** and is now quoted with the wrap marked rather than silently reflowed.
3. The `:977` pre-flight question is rendered with the source's inner emphasis markers normalised away.
   **Disclosed rather than left for a reader to find.**

**Everything else passed:** the two relay excerpts are byte-verbatim against
`analytics/fetch-results/2026-12-12-daily.json` `records[1]` and
`analytics/fetch-results/2026-08-03-queued.json` `records[1]`; `Include` sits at index 100 of a
400-character window exactly as `scripts/fetch_relay.py:134-135` arithmetic predicts; and every
`scripts/fetch_relay.py` line reference (`:111-112`, `:119-121`, `:124-125`, `:134-135`, `:181-182`),
the `analytics/search-results/2026-12-11.json` `:86` and `:148` pinpoints, and the
`2026-08-23.md` `:237` and `:433` pinpoints were each confirmed by executing them.

**Every content address in this memo was produced by `git rev-parse 9f6cd063:<path>` and pasted from
the command's output. None was composed by hand or recalled.**

---

## 9. Insight disposition

**NO INSIGHT PROPOSED. "No new insight; standing watch."**

What I checked: three unfired falsifying vocabularies against the central negative; two domain-scoped
allowlist sweeps on the Ukraine matter; the landed relay batch against all three limbs of its own
pre-registration; the `find` anchor against this project's whole served-prose corpus; the brief's ref
set and blob total at my own pin; and five candidate findings of my own against the record.

**Five candidates, five kills, zero clearing the bar — and the day still bought something.** The
council now knows, from served prose and executed commands rather than from inference, that the one
relay slot its own thread named as the closing condition has been spent and reached masthead chrome;
that the anchor it was spent on was host-wide boilerplate held in this repository since 2026-08-03; and
that the Ukraine matter is anonymised by its publisher at the title level, which is why the identity
question has resisted a title-level instrument twice. **A council that logged an insight on a day like
this would be padding.**

---

## `candidate_claims`

```json
[
  {
    "claim_id": "1212-01",
    "status": "candidate",
    "ring": "instrument / precondition for ring 1",
    "proposition": "The relay slot that the open thread `uncitral-transparency-registry-coverage-and-contents-unread` named as its own closing condition has now been spent with a `find` taken from attested served prose, and the returned 400-character window of https://uncitral.un.org/en/transparencyregistry-search carries United Nations site-wide search-widget and top-level navigation chrome and NO case caption, document title, case number or facet list.",
    "source": "analytics/fetch-results/2026-12-12-daily.json records[1], blob 3f611f7e8986129e9b34eb0f6730f34dd26a5501 at commit 9f6cd06307ec1ff6c43335ff3913b4aeefdf02b4; fetched_at 2026-12-12T11:20:20Z, runner run 48967988270; HTTP 200, text/html, 69579 bytes, control_ok true, void false",
    "carrying_span": "anol Navigation English [...] Search Menu Search Clear Submit Include files and documents Search Clear Search News Our work Global Health Local Human rights Peace and security Group Heading Covid-19 Events and news Get involved Live now [sequence repeated]",
    "access_status": "available",
    "strength": "SERVED PROSE, relay-attested. This is the ONLY proposition in today's return that is not capped at title level.",
    "bounds_that_travel_with_it": "(a) IT DOES NOT CLOSE THE ROUTE. The chairman's pre-registered closing outcome -- served prose showing the facets to be a controlled classification vocabulary only -- was NOT reached; the window reaches no facet list at all. No sitting may record the route as closed on this batch. (b) IT DOES NOT MOVE THE GAP. Per-case document titles were the only outcome that would, and none appeared. (c) THE CONCLUSION IS THE CHAIRMAN'S, PRE-REGISTERED BEFORE FIRING AS OUTCOME (iii), AND THE CREDIT IS HIS, NOT MINE. (d) I did not adjudicate this batch; the chairman reserved that ruling.",
    "amended_post_filing": null
  },
  {
    "claim_id": "1212-02",
    "status": "candidate",
    "ring": "instrument / method",
    "proposition": "The string `Include files and documents` occupies a fixed position in a 362-character region of served prose that `uncitral.un.org` returns identically across the URLs this project has sampled at the head. Of the 3 `text/html` URLs on that host for which this project holds ANY head excerpt, all 3 are established to carry it in that region: two directly in the head window (/en/about/pressreleases, /en/commission) and the third (/en/transparencyregistry-search) by its find-shifted window at offset 352 inside the shared block, its own two head windows terminating mid-word at the fragment `Include fi`. A fourth `text/html` URL on the host, /en/tenth-intersessional-meeting, HOLDS NO HEAD EXCERPT and is UNINTERPRETABLE on the question; a fifth URL is `application/pdf` and returns the empty string by content type. The string is therefore masthead chrome on every sampled head of this host, and the `find` taken from it could not localise the window.",
    "source": "Executed at commit d8da891c1c8a166f6c72e7997608b6426cb68bcc (re-measured at the new tip, not carried from the 9f6cd063 pin). CENSUS over all 145 analytics/fetch-results/*.json files: 5 distinct uncitral.un.org URLs fetched -- /en/about/pressreleases (1 row), /en/commission (62), /en/tenth-intersessional-meeting (2), /en/transparencyregistry-search (3), /sites/default/files/2026-06/sps.pdf (1, application/pdf). Full-string carriers, by row kind: HEAD-EXCERPT rows 7, of which 5 carry; FIND-CENTRED rows 61, of which 1 carries. Per URL -- /en/about/pressreleases head 1 (carry 1), find-centred 0; /en/commission head 4 (carry 4), find-centred 58 (carry 0); /en/tenth-intersessional-meeting head 0, find-centred 2 (carry 0); /en/transparencyregistry-search head 2 (carry 0, fragment only), find-centred 1 (carry 1). REGIONAL IDENTITY: difflib.SequenceMatcher(None, A, B, autojunk=False) over the /en/commission head excerpt (analytics/fetch-results/2026-08-03-queued.json records[1], blob 643adc1ee841f6d18cab83849955a23d1db1f1b5) and the registry head excerpt (analytics/fetch-results/2026-12-12-daily.json records[2]) gives ratio 0.920000 and ONE contiguous matching block of 362 characters, A[18:380] == B[38:400], identity True; `Include` at A 370 / B 390, i.e. offset 352 inside the shared block on both.",
    "carrying_span": "Commission Sessions | United Nations Commission on International Trade Law Skip to main content Welcome to the United Nations [...] Navigation English [...] Search Menu Search Clear Submit Include files and documents Se [analytics/fetch-results/2026-08-03-queued.json records[1].excerpt -- the /en/commission head excerpt, which is one of the two URLs whose head window carries the full string]",
    "access_status": "available",
    "strength": "SERVED PROSE on both sides of the comparison; executed counts, not inferred.",
    "bounds_that_travel_with_it": "(a) `host-wide` IS STRUCK; the claim is now bounded by the executed denominator stated in the proposition. 3 of 3 head-sampled text/html URLs, 1 text/html URL uninterpretable, 1 PDF excluded by content type. (b) THE /en/tenth-intersessional-meeting NON-OBSERVATION IS NOT A REFUTATION AND I SAY SO AS THE CLAIM'S OWNER: its two rows are find-centred (2026-09-08-daily.json records[1] find 'UNCITRAL' 400 chars; records[2] find 'intellectual property' 0 chars), neither is a head excerpt, so that page's masthead has never been sampled -- my own companion-control logic turned on my own population. AND IT IS MEASURED, NOT ARGUED: on /en/commission, 4 of 4 head excerpts carry the string while 0 of 58 find-centred windows on that same page do, so 'absence from a find-centred window is not evidence about the masthead' is executed 58 times on a page whose ground truth is known. (c) NO NEW RULE IS CLAIMED. The defect is `boilerplate-preemption`, named at analytics/daily-research/2026-08-05.md:146, restated at :370 and logged at :977 as an insight under T-instrument-access-method, 129 days before today; the positive criterion that a find must span a boundary is at analytics/daily-research/2026-10-13.md:2118-2119; and scripts/fetch_relay.py:119-121 says in its own docstring that the opening of a page is almost always navigation chrome. THIS IS A NAMED PRIOR RULE GOING UNAPPLIED, NOT A DISCOVERY. (d) THE CHAIRMAN'S PROVENANCE LIMB IS SOUND and is not touched: the find did come from executed served prose and not from a search title, which is what 2026-12-11.md section 5.8 item 1 required. (e) THE NOVELTY LIMB OF HIS PRE-REGISTRATION SURVIVES and my original concession that it 'does not survive' IS WITHDRAWN AS WRONG IN HIS FAVOUR: `git grep -lF \"Our work Global Health Local Human rights\" -- analytics/` and `git grep -lF \"Peace and security Group Heading Covid-19\" -- analytics/` return only today's own artefacts, so those 290 characters had never been held. WHAT THIS CLAIM DESTROYS IS THE ANCHOR'S INFORMATIVENESS, NOT THE CHARACTERS' NOVELTY: outcome (iii) was not merely likeliest but STRUCTURALLY DETERMINED BEFORE FIRING, and outcomes (i) and (ii) were unreachable by this anchor at this cap.",
    "amended_post_filing": "AMENDED UNDER OBJECTION 1212-C3, WHICH WAS BLOCKING AND IS CONCEDED. The proposition as filed asserted the string 'is United Nations host-wide masthead chrome'. `host-wide` was a UNIVERSAL OVER THE HOST that my own measured population does not carry, and nothing in the original bounds bounded it -- bound (b) bounded only the markup-region question. THE QUANTIFIER IS STRUCK and the executed denominator is now on the face of the proposition. SEPARATELY AND ON MY OWN INITIATIVE, a second defect neither objection caught: the filed claim listed analytics/fetch-results/2026-12-12-daily.json records[2] among the carriers, but that row and 2026-12-11-pm.json records[1] carry only the FRAGMENT `Include fi` and not the full string, both terminating mid-word at the 400-character cap. Carrier statement corrected. Full answers at analytics/daily-research/2026-12-12-analyst-vetting.md sections 3.1-3.4."
  },
  {
    "claim_id": "1212-03",
    "status": "candidate",
    "ring": "instrument / method, proposed as a screen and not as a rule",
    "proposition": "The 2026-08-05 pre-flight question on `find` selection has a free proxy that a seat with no retrieval capability can execute: count a candidate `find`'s carriers in this project's own `analytics/fetch-results/` corpus, and reject it if it already appears in an excerpt for a different URL on the same host.",
    "source": "Its one validated instance is claim 1212-02, which killed today's anchor at zero cost. The rule it serves is analytics/daily-research/2026-08-05.md:977 (blob 879ef8c47639d8a90ec3f25e64a009efb8dc58fd): 'Before firing a row, answer: is the first occurrence of this string in the tag-stripped body the occurrence I want?'",
    "carrying_span": "`find` selects a position, not a proposition. A `find_matched: true` is a statement about where a string first occurs, and there are at least two ways for that position to be uninformative -- request-echo [...] and boilerplate-preemption [analytics/daily-research/2026-08-05.md:146 -- pincite corrected from :370 before filing on an executed line-level check]",
    "access_status": "available",
    "strength": "A METHOD PROPOSAL WITH ONE VALIDATED INSTANCE. The weakest item in this return and offered as such.",
    "bounds_that_travel_with_it": "(a) THE ASYMMETRY IS THE WHOLE OF ITS HONESTY: A HIT IS CONCLUSIVE, A MISS LICENSES NOTHING. A string absent from the corpus may still be boilerplate on a page this council has never fetched; the screen can kill an anchor and can never bless one. (b) It is strictly WEAKER than the match_offset / body_chars instrumentation proposed at 2026-08-05.md:372, which remains PROPOSED AND UNBUILT and which I have not built. (c) IT MAY WELL BE RULED A RESTATEMENT of :977 and I will not contest that ruling; the asymmetry clause is the only part I would defend, on the ground that no prior record states it. (d) NOTHING IS BUILT: this is a proposal to the operator, not a change to any file in scripts/.",
    "amended_post_filing": null
  },
  {
    "claim_id": "1212-04",
    "status": "lead",
    "ring": "ring 1 near-miss / matter identity",
    "proposition": "No claimant identity, case number or treaty for the pharmaceutical investor-State matter against Ukraine is indexed in any title returned on any host in ALLOWED_HOSTS by two domain-scoped calls on 2026-12-12; the publisher anonymises the matter in the article title itself, which reads `Pharma corp`, while maintaining a separate caption-keyed per-case index at iareporter.com/arbitration-cases/<slug> in which no pharmaceutical Ukraine matter was returned.",
    "source": "analytics/search-results/2026-12-12.json calls S4 and S5, twenty returned rows with titles and URLs verbatim. ALLOWED_HOSTS read by executing ast.literal_eval over the assignment in scripts/fetch_relay.py (blob 7204847f908d7958584842e523da8ae0ecd08703, :48-69): 19 hosts.",
    "carrying_span": "N/A -- AND THE REASON IS THE CLAIM. No body was opened and no title may be quoted as prose under the 2026-12-07 closed-corpus ruling. The returned row titles are recorded verbatim in the search-results artefact as DATA about what is indexed, not as prose. This claim is TITLE-AND-URL STRENGTH ONLY and is a NEGATIVE, which the cross-BIT consistency rule requires be recorded in the memo and never asserted as fact.",
    "access_status": "unavailable",
    "access_status_note": "CORRECTED 2026-12-12 UNDER OBJECTION 1212-C2, CONCEDED. As filed this note read 'no instrument was pointed at any of these resources', WHICH IS WRONG AS WRITTEN and was moreover the identical ground I gave for the DIFFERENT value `unknown` at memo section 5 (pitad.org). An instrument DID run against these hosts: calls S4 and S5 were domain-scoped to them and returned twenty rows, including rows served from iareporter.com and italaw.com themselves. The hosts were reached; the BODIES were not obtained, and that is what `unavailable` records. The distinguishing ground, proposed as a candidate sub-rule and not as adopted: `unavailable` = an instrument ran and did not obtain the body; `unknown` = no instrument ran at all. Both values remain inside the range 1211-C3 permits; what 1211-C3 did not supply is a rule for choosing between them. Full answer at analytics/daily-research/2026-12-12-analyst-vetting.md section 2.",
    "strength": "A MEASURED NEGATIVE AT ONE INSTRUMENT, ONE DAY, TWO CALLS. 'Not found in accessible sources', NEVER 'no such record exists'.",
    "bounds_that_travel_with_it": "(a) IT CANNOT FALSIFY THE CENTRAL NEGATIVE and is not offered as doing so: the right is characterised at title level as monopoly rights to market an anti-viral drug, the granted publicly notifiable administrative class that insights.jsonl:234's bounds clause places ABOVE the trade-secret floor, and the proceeding is characterised as withdrawn after settlement, which does not satisfy the 'filed or decided' limb. (b) THE CLAIMANT NAME AND THE DATA-EXCLUSIVITY THEORY REMAIN UNASSERTED. Both reached me again today through engine synthesis alone and both are refused again. (c) The /arbitration-cases/ path class is PRIOR ART of 2026-08-23 (analytics/daily-research/2026-08-23.md:433 and :237, logged as 0823-R11, blob 403bb45cafb3a89b1fb1760dacbe700c2ff064c2); only its application to this matter is mine, and that application returns a null. (d) Five ICSID case numbers, registration dates, an award date and treaty bases for OTHER Ukraine matters were offered by the engine's prose and ALL ARE REFUSED; none appears as a fact anywhere.",
    "amended_post_filing": "access_status_note corrected under 1212-C2. The claim's proposition, source, carrying_span, strength and bounds are unchanged."
  }
]
```

**Four claims, all `candidate` or `lead`, NONE proposed as asserted.** Three rest on served prose or on
executed commands; one is an honest title-level negative. **No insight is proposed. No gap marker is
opened.** The operator's ledger decides; I propose.

**END OF ANALYST RETURN — 2026-12-12.**
