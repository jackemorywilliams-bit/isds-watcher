# RESEARCH ANALYST — MEMO, 2026-12-09

**First real application of the ring-3 attestation standard adopted 2026-12-08.** Operative text:
`2026-12-08-analyst-memo.md` §1.2, with A.3 refined to three classes at
`2026-12-08-analyst-vetting.md` §C4(iv). **I apply it. I do not re-draft it.** One narrow defect found
in the applying is named at §1.8 in one paragraph and the standard is applied as written anyway.

---

## 0. Procedural, short, and against myself first

**(i) Instruments.** I probed nothing. The chairman probed `curl` and the fetch service on neutral
controls at session open and both are dead in this container; **that is a fact about this container and
about no website whatever.** The committed relay is the only instrument that returns a document
reduction, and it had already been fired under his hand before I was convened. **I requested no rows.**
Search: **2 of 5 queries spent, 3 returned unspent** (§3). My own work used `git`, `python3 -I` and
`grep` over committed blobs.

**(ii) Refs and pins.** Working tree at `a4c6ed68`, measurements taken **2026-12-09, 11:25Z–11:42Z**.
Every figure below carries the command that produces it and the ref set it was taken over. The relay
reduction I read is cited **by blob and branch ref, never by bare path**:
`origin/council/2026-12-09:analytics/fetch-results/2026-12-09-daily.json`, blob
`77fb814ac431bdfdcea4e3a7a89c6f9b22421c1b`, committed at `fdaad399`. `requested 11 / completed 11`,
`control_ok true`, `void false`, run **48290683777**, `fetched_at 2026-12-09T11:23:15.508378Z`,
`excerpt_chars 400`. **The control passed; the batch is not void.**

**(iii) What I did not do.** I did not re-open the search corpus (12-07 ruling; 390 of 390
`retrieved_body` false). I did not re-test `www.italaw.com` and requested no row there. No
`investmentpolicy.unctad.org` case row. `ARB/22/8` untouched; **`ARB/24/16` / Spentech quarantined —
one held span of it surfaced inside my own mechanical screen and I score it for nothing (§1.7), and I
assign no ordinal to any count of prior passes because I have not measured one.** `ARB/20/21`'s
inventory closed. `ARB/22/2`'s monthly not rounded backwards. `ARB/12/1` and `ARB/17/19` are standing
zero-budget for retrieval and **I spent no query and requested no row on either** — §4 assembles them
from material this repository already holds. **Nothing built:** `src/`, `scripts/`, `tests/`,
`prompts/`, `.github/`, `docs/` untouched; every operator approval still pending.

**(iv) The thing I most want said against me.** My largest figures (§2) are **six to nine times** the
figures of record, and the reason is a ref-scope choice I made and the records did not. **A number that
large on a first measurement is more likely to be my predicate than a discovery**, so I publish four
labelled scopes rather than one number, and I state which scope each record's figure reproduces at.
That is the whole of my defence and I do not claim more.

---

## 1. THE STANDARD'S FIRST APPLICATION

### 1.1 How I enumerated the matters, and why I ran two predicates rather than one

A matter is in scope if this repository holds **either** (a) a sentence asserting a ring-3 inventory or
a ring-3 carrier for it, **or** (b) a held span that passes the mechanical Limb A+B screen. **(a) alone
would have reproduced the council's own blind spots; (b) alone would have missed every entry that rests
on a citation — which is exactly the class A.1(a) exists to catch.** Both, at `a4c6ed68`, `11:25Z`:

```bash
# PREDICATE (a) — prose enumeration.  working tree a4c6ed68, 2026-12-09 11:25Z
grep -rhiE "ring[ -_]?3" --include=*.md --include=*.json --include=*.jsonl \
     analytics/ STATE_OF_THE_ANSWER.md | grep -iE "carrier" \
  | grep -oE "(ARB\(AF\)/[0-9]{2}/[0-9]{1,2}|ARB/[0-9]{2}/[0-9]{1,2}|UNCT/[0-9]{2}/[0-9]{1,2}|PCA Case No\.? ?[0-9]{4}-[0-9]{1,3}|2019-39)" \
  | sort | uniq -c | sort -rn
# → 183 lines carry both tokens; 24 distinct designators, led by UNCT/20/6 (98), ARB/25/54 (18),
#   ARB/22/28 (16), ARB/24/16 (8), ARB/17/19 (8), ARB/22/2 (6), 2019-39 (5), ARB/20/21 (5).
#   INSPECTED LINE BY LINE: most are co-occurrence, not a ring-3 carrier assertion.  Genuine
#   ring-3 inventories or carrier assertions: UNCT/20/6 (the only formal inventory), Jason Yu Song
#   v PRC / PCA 2019-39 (ring-3-only near-miss), and the three pca-cpa.org /en/news/ matters
#   scored on 2026-12-08 (Bilcon, Tennant Energy, Mesa Power).
```

**Predicate (b)** is the mechanical screen, and it is the one that did the work. Limb B.1's closed term
list, applied to **every excerpt in every relay result blob reachable at any ref**:

```bash
# PREDICATE (b) — Limb A+B mechanical screen.  a4c6ed68, 2026-12-09 11:28Z
# A span = a held excerpt.  Terms = Limb B.1's list.  Blobs deduped by sha across every origin ref
# plus my own branch; control_ok != True or void == True discarded.
cd /home/user/isds-watcher && python3 -I - <<'PY'
import subprocess,json,re
def sh(*a): return subprocess.run(a,capture_output=True,text=True).stdout
RUNID=re.compile(r"run (\d+)")
TERMS=["jurisdiction","admissibility","competence","ratione materiae","ratione personae",
       "ratione temporis","objection to jurisdiction","preliminary objection"]
refs=[r.strip() for r in sh("git","for-each-ref","--format=%(refname)","refs/remotes/origin").splitlines()
      if r.strip() and not r.endswith("/HEAD")] + ["refs/heads/council/2026-12-09"]
blobs={}
for ref in refs:
    for line in sh("git","ls-tree","-r",ref,"--","analytics/fetch-results/").splitlines():
        meta,p=line.split("\t"); _,ot,sha=meta.split()
        if ot=="blob" and p.endswith(".json"): blobs[sha]=p
hits={}; rows=0
for sha,p in blobs.items():
    d=json.loads(sh("git","cat-file","blob",sha))
    if d.get("control_ok") is not True or d.get("void") is True: continue
    run=RUNID.search(d.get("environment","") or "").group(1)
    for i,r in enumerate(d.get("records",[])):
        rows+=1; ex=(r.get("excerpt") or "").lower()
        if not any(t in ex for t in TERMS): continue
        e=hits.setdefault((r.get("url") or "").replace("%2F","/"),{"rows":0,"runs":set()})
        e["rows"]+=1; e["runs"].add(run)
print("refs",len(refs),"| blobs",len(blobs),"| rows",rows,"| URLs with a Limb B.1 term:",len(hits))
for u,v in sorted(hits.items(),key=lambda x:-len(x[1]["runs"])):
    print(f"  {len(v['runs']):3d} retrievals | {v['rows']:3d} rows | {u}")
PY
# → refs 355 | blobs 248 | rows 1661 | URLs with a Limb B.1 term: 13
```

**Thirteen URLs.** Eleven matters at `icsid.worldbank.org`, two at `pca-cpa.org`, plus one cross-matter
ICSID table page. **Eight of those matters have never been scored into any ring-3 inventory by any
sitting**, and I did not find them by looking for them — the screen returned them.

**Corpus validation, because a 248-blob corpus where the records speak of 150 needs one.** All 248 blobs
carry `environment` containing `github-actions-runner`; **248 distinct run ids for 248 blobs; zero run
ids held by two distinct blobs; zero blobs without a parseable run id.** So blob ↔ run is 1:1 and the
`(url, run)` reading key is sound on the whole corpus, not only on the part `main` holds.

### 1.2 `UNCT/20/6` — RE-DERIVED, not inherited. **THREE CARRIERS, and three cells move from `EXCLUDED` to `NO ATTESTED SPAN`**

The nine candidates of the 12-06 table, re-scored **A → B → C, in that order**. A.2 honoured strictly:
where there is no span, **Limb B and C cells read *not reached — nothing to evaluate*.**

| # | candidate | LIMB A | LIMB B | LIMB C | verdict |
|---|---|---|---|---|---|
| 1 | NAFTA Art. 1121 waiver-consistency objection | **NO SPAN** — literals `1121`, `waiver`: **0 of 1,661 rows, 248 blobs** | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |
| 2 | ICSID chronology, *"hearing on jurisdiction and the merits"*, 3–13 Mar 2025 | PASS — class **(2) held in a bounded window**, 400 of 106,083 bytes at the newest reading; **4 retrievals** | **PASS** — `jurisdiction` in the host's own words, of this proceeding | INSTRUMENTAL C.1(i) · SOURCE'S OWN host C.2 · **one host suffices**, C.3 | **ADMITTED** |
| 3 | register designation `Counter-Memorial on Jurisdiction, Merits and Damages` | PASS — class (2); **10 retrievals** | **PASS** | INSTRUMENTAL · own host | **ADMITTED** |
| 4 | register designation `Rebuttal Memorial on Jurisdiction, Merits, and Damages (May 31, 2024)` | PASS — class (2); **9 retrievals** | **PASS** | INSTRUMENTAL · own host | **ADMITTED** |
| 5 | NAFTA Arts. 1116(2)/1117(2) limitations bar | **NO SPAN** — `1116(2)`, `1117(2)`: **0 of 1,661** | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |
| 6 | temporal-scope / treaty-retroactivity ground | **NO SPAN** — `ratione`, `abuse of right`: **0 of 1,661**; engine synthesis only, and that corpus is closed | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |
| 7 | `Canada's Rejoinder on the Merits (November 1, 2024)` | PASS — span held | **FAIL** — B.3, names the merits only | *not reached* | **NOT A CARRIER** |
| 8 | the URL-path duplicate of (4) | same document, same host | — | C.4: one document | **NOT A SEPARATE CARRIER** |
| 9 | `Procedural Order No. 10 (July 8, 2024)` | PASS — span held | **FAIL** — designation names no subject | *not reached* | **NOT A CARRIER** |

**COUNT: THREE CARRIERS, ZERO NAMED DOCTRINES.** Unmoved, as the 12-08 ruling expected. **What moved is
candidate (6):** the 12-06 table gave it Limb 1 *"PASS if it exists"* and verdict `EXCLUDED`. Under A.2
that is the error the limb exists to prevent — a predicate scored over a thing with no attested words —
and its verdict is now `NO ATTESTED SPAN`, **an open state.** Three of nine cells now read open rather
than adjudicated. I re-measured the premise rather than take it from the 12-08 memo: that memo found 0
hits on four literals across **150 blobs / 1,008 rows**; **at 248 blobs / 1,661 rows it is still 0**, and
I added `ratione` and `abuse of right`, also 0.

> **C.5 DISCLOSURE LINE — `UNCT/20/6`, ring 3, 2026-12-09:
> 3 carriers — 1 host — 1 page (2 URL spellings) — 19 retrievals.**
> Host `icsid.worldbank.org`; page
> `https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6`, also served to us at
> the `UNCT%2F20%2F6` spelling; retrievals = distinct relay runs in which a span carrying one of the
> three carriers was held, **measured over all 355 refs.**

**The 12-08 line read `3 carriers — 1 host — 1 page — 3 retrievals`, and the retrieval figure does not
reproduce at any scope.** Mine: **10** on `main` alone, **11** at the chairman's directed ref set, **19**
at all refs. The 12-08 figure named **one retrieval per carrier** — the most recent — where C.5 asks for
distinct retrievals *behind* the carriers. **The carrier count is right; the disclosure figure was low by
a factor of three to six.** This is the first thing C.5 caught, and it caught its own author's line.

### 1.3 `Jason Yu Song v PRC` / PCA Case No. 2019-39 — **FIVE candidates, ZERO carriers. The largest fall of the day, and it is the standard working**

The entry is at `analytics/daily-research/2026-06-23.md:135-141`. Its institutional citation is a bare
URL in a list headed **"Sources consulted on the search track (all unread — titles and URLs only)"**
(`2026-09-03.md:466`). **A.1(a): that is the seat's citation, not the host's words.**

| # | candidate | LIMB A | LIMB B | LIMB C | verdict |
|---|---|---|---|---|---|
| S1 | PCA case page `/en/cases/241/` | **PASS, as of today** — class **(2)**, 400 of **98,260** bytes, 1 retrieval, run 48290683777 | **FAIL** — `jurisdiction` false (row 4) **and** `admissibility` false (row 8); the `find` is a **whole-body** screen, and the head control (row 5) returned 400 characters of prose at the same byte length in the same run | *not reached* | **NOT A CARRIER — Limb B fails on the institution's own served words** |
| S2 | `blog.ifila.org` post, Mar 2026 | **NO SPAN** | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |
| S3 | `hfw.com` insight page | **NO SPAN** | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |
| S4 | UNCTAD Navigator case 1159 | **NO SPAN** | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |
| S5 | `italaw.com/cases/11746` | **NO SPAN** | *not reached* | *not reached* | **`NO ATTESTED SPAN`** |

**COUNT: ZERO CARRIERS.**

> **C.5 DISCLOSURE LINE — Yu Song / PCA 2019-39, ring 3, 2026-12-09:
> 0 carriers — 0 hosts — 0 documents or pages — 0 retrievals.**
> Disclosed beside it so the zero is not read as "nothing was done": **1 host read today, 1 page, 1
> retrieval, 5 windows — and it produced no admitted carrier.**

**What was resting on a seat's citation rather than on a host's words, named plainly as the chairman
asked.** Every one of these propositions in the 06-23 entry: the **Final Award of 24 January 2025**; the
**China–UK BIT** as the instrument; the **abuse-of-rights / nationality-planning jurisdictional defence**;
the quantum **USD 26,045,613.90 plus interest**; and the reason **"the relevant evidence was inadmissible
on time-bar grounds."** **Not one has a span from any host in this repository.** The first reading this
project has ever taken of the administering institution's own page for the matter **does not corroborate
any of them.**

**What that page does corroborate, from one span each, with the window width and byte count on the face
of the entry (A.3 class (2)):** the matter caption *"Jason Yu Song (United Kingdom) v. People's Republic
of China"*, the designation *"Case number 2019-39"*, *"Administering institution Permanent Court of
Arbitration (PCA)"*, *"Case status Concluded"*, *"Type of case Investment arbitration"* and *"Subject
matter or economic sector - Other -"*. **Row 7's window carries matter AND designation in ONE span;
neither window carries a date**, so under A.3 the licence is `(matter, designation)` with the **date
marked absent** rather than supplied from the entry's prose. `Case status Concluded` attests that the
proceeding concluded; **it does not attest when, and it is not authority for 24 January 2025.**

**And one absence worth stating at exactly its strength, because it bears on the entry's treaty
attribution.** The field *"Treaty or contract under which proceedings were commenced"* is followed in
this rendering by a bare hyphen — **the field is served empty in the tag-stripped visible prose of this
byte stream.** That is a fact about this rendering at this reading. **It is not a fact about the
arbitration**, and it does not establish that no treaty was invoked. What it does establish is that the
China–UK BIT attribution in the 06-23 entry **is not corroborated by the administering institution's own
page**, and remains sourced to material no seat has opened.

**Ring 1 is absent.** The PCA's own page gives the economic sector as *"- Other -"*. The 06-23 entry says
so itself: *"This is not an IP case."* **Nothing here advances ring 1.**

### 1.4 The three `pca-cpa.org` `/en/news/` matters scored on 12-08, re-derived at my own scope

| matter | LIMB A | LIMB B | LIMB C | verdict | **C.5 line** |
|---|---|---|---|---|---|
| **Bilcon of Delaware et al. v Canada** | PASS — class (2), 400 of 48,579 bytes, **2 retrievals** | **PASS** — `jurisdiction` in body prose at an interior offset | INSTRUMENTAL C.1(i) · own host C.2 · one host, C.3 | **ADMITTED, 1 carrier** | **1 — 1 — 1 — 2** |
| **Tennant Energy, LLC v Canada**, PCA 2018-54 | PASS — class (2), 400 of 50,078 bytes, **2 retrievals** | **PASS** — *"Public Hearing on Jurisdiction"* | INSTRUMENTAL · own host | **ADMITTED, 1 carrier** | **1 — 1 — 1 — 2** |
| **Mesa Power Group, LLC v Canada** | PASS — span held, class (2), **2 retrievals** | **FAIL** — `jurisdiction` absent from the whole tag-stripped body; **0 Limb-B hits in 4 held rows across 2 runs** | *not reached* | **NOT A CARRIER** | **0 — 0 — 0 — 0** *(1 page read at 2 retrievals, no carrier)* |

The 12-08 record gave each of these one retrieval; at all refs each is **two**, because that batch was
read twice (runs 48048529953 and 48055286226, 41.88 minutes apart — the overwrite-at-merge mechanism its
own addendum identified). **Same carriers, truer disclosure.**

### 1.5 The `/en/cases/` path class — the chairman's rows 9–11 question, answered at corpus scope rather than at three rows

The chairman has already published the path-class finding at `2026-12-09.md` §2.4 and **narrowed his own
first draft by measurement**; I do not restate it and I claim none of it. My screen adds a **different
predicate at a wider scope**, and it agrees:

- `pca-cpa.org/en/cases/<id>/` — **5 URLs, 30 rows at all refs, every row HTTP 200, and ZERO rows whose
  held 400-character span contains any Limb B.1 term.**
- `pca-cpa.org/en/news/` — **5 URLs, 17 rows, 8 rows carrying a Limb B.1 term (`jurisdiction`), on 2 of
  the 5 pages.**

His figure is the **whole-body `find` screen**, which is stronger evidence of absence from the body;
mine is over the **held spans**, which is what Limb B is a predicate over. **So: no span of a PCA case
page that this project holds could serve as a Limb B span, and no find-screen of one has ever matched a
doctrinal term.** Reachability is not attestation.

**One scope correction, offered because the 12-08 record ruled against the chair for this exact figure on
this exact host.** His §2.4 states **29** `pca-cpa.org` rows ever, all at 200. At my scopes it is **21**
on `main` alone, **30** at his own directed ref set, and **47** at all refs. **29 = 21 + today's 8** — the
arithmetic signature of a `main`-only count with today's batch added, one row short of the directed set
because one PCA row sits on an unmerged council branch. I cannot see his predicate and I do not assert
it; I assert that **29 reproduces at no scope I can construct**, and that his own 12-08 ruling corrected
a `pca-cpa.org` figure for exactly this reason. The 200-of-200 part holds at **every** scope. **[AM —
`1209-C1`: the chairman conceded this in full in the vetting round and supplied the predicate I could not
see — `analytics/fetch-results/*.json` on the working tree, which is `main` plus today's results file,
i.e. exactly `main`-only + 8. The arithmetic fit was right, and it is now his stated method rather than
my inference.]**

### 1.6 The eight matters nobody has scored. **Each gains ONE carrier, and in all eight ring 1 is UNASKED** **[AM — post-filing, adopting the chairman's §2.9: this heading read "all eight are ring-1 absent"]**

All eight are **ICSID's own case-detail register** — INSTRUMENTAL C.1(i), SOURCE'S OWN host C.2, admitted
on **one** host under C.3's first sentence. All spans are A.3 class **(2)**, held in a 400-character
window. Limb B.1 passes on the span's own words, used of the proceeding named by the URL fired, whose
`final_url` returned byte-identical to the request in each case.

| matter | the span's own words (abridged) | B.1 term | C.5 line |
|---|---|---|---|
| **ARB/24/46** | *"Latest Development: July 29, 2026 - The Claimant files observations on the request to address the objections to jurisdiction as a preliminary question"* | `jurisdiction` | **1 — 1 — 1 — 8** |
| **ARB/22/30** | *"Published Decisions Respondent's Preliminary Objections pursuant to ICSID Arbitration Rule 41 / Claimant's Observations on the Respondent's Preliminary Objections"* | `preliminary objection` | **1 — 1 — 1 — 7** |
| **ARB/24/18** | *"The Respondent files a reply on jurisdiction and observations on the Republic of Bulgaria and the non-disputing party's written submissions"* | `jurisdiction` | **1 — 1 — 1 — 4** |
| **ARB/12/1** | *"Published Decisions … Decision on Jurisdiction and Liability ( English; ) Decision on Respondent's Application to Dismiss the Claims (With Reasons)"* | `jurisdiction` | **1 — 1 — 1 — 2** |
| **ARB/24/19** | *"The Respondent files a rejoinder on the merits and reply on jurisdiction"* | `jurisdiction` | **1 — 1 — 1 — 2** |
| **ARB/10/7** | *"Published Decisions Decision on Jurisdiction … Decision on Jurisdiction (July 2, 2013) English (Original) ; Spanish (Original)"* | `jurisdiction` | **1 — 1 — 1 — 1** |
| **ARB/22/34** | *"Decision on Preliminary Objections"* in `Published Decisions` | `preliminary objection` | **1 — 1 — 1 — 1** |
| **ARB/20/21** | *"April 6, 2021 The Respondent files preliminary objections pursuant to ICSID Arbitration Rule 41(5). … May 13, 2021 The Claimant files observations on the Respondent's preliminary objections"* | `preliminary objection` | **inventory CLOSED — not scored (§1.7)** |

**Two limits I put on my own table.** (a) For **ARB/12/1, ARB/10/7 and ARB/22/34** the span's own words
do **not** name the matter: the matter identity rests on the `CaseNo` parameter of the URL fired plus
`final_url` byte-identity, not on the host's prose. I grade those three **`ADMITTED — matter identity by
requested URL, not by the span's own prose`**, and that qualification travels with them. (b) **No
disposition, outcome or holding is read from anything above.** `G16` binds and ruling `0821-R4`'s three
standing refusals bind: a register value is not a disposition.

**Ring 1 is UNASKED in all eight, and the distinction is not mine — it is the chairman's and it is a
real correction to me.** **[AM — post-filing, adopting `2026-12-09.md` §2.9.]** As filed I wrote *"Ring 1
is absent in all eight"*. **"Absent" is ambiguous between *tested and negative* and *never asked*, and
those are different states** — precisely the shape of standing rule 3, which I invoked against myself
four times elsewhere in this memo and failed to invoke here. The chairman screened the whole relay
corpus for every row whose `find` was an IP literal and found that **no IP literal has ever been fired
at any of these matters**, so the correct form is **UNASKED**. The one genuine tested negative he
identifies is `ARB/10/7`'s `Subject of Dispute` field, read twice at 200 and returning `Tobacco
industry` — **a tested negative about a summary field in those renderings, and not about what was
pleaded.** I adopt his form throughout and claim none of his measurement. With that correction, the
closest matter remains **ARB/10/7**, *Philip Morris
v Uruguay* — and ruling `0825-R6` holds, on this council's own screen of the whole tree, that **the
covered investment pleaded in ARB/10/7 is not established by any source in this repository**, that
`trademark` co-occurring with `ARB/10/7` returns nothing, and that the plain-packaging-and-trademarks
framing belongs to a different matter (*Philip Morris Asia v Australia*, PCA 2012-12, the seed, which is
not ICSID). **I inherit that ruling rather than reopen it.**

### 1.7 The single largest ring-3 carrier this project holds, and no sitting has ever scored it

`https://icsid.worldbank.org/cases/content/tables-of-decisions/manifest-lack-of-legal-merit` —
**12 retrievals, 17 rows, 18 distinct held spans, every row HTTP 200.** It is INSTRUMENTAL at the
SOURCE'S OWN host. Its held spans carry **matter caption + ICSID case number + instrument designation +
date, all from ONE span** — the **A.3 triple satisfied in full**, repeatedly, for matters this council
has never connected to ring 3:

| matter | designation, in the institution's own words | date |
|---|---|---|
| Ioan Micula, Viorel Micula and others v. Romania (ARB/05/20) – Annulment | *"Decision on the applicable arbitration rules and on the preliminary objections filed by the Respondents on Annulment (English)"* | June 25, 2014 |
| Trans-Global Petroleum, Inc. v. Hashemite Kingdom of Jordan (ARB/07/25) | *"Decision on the Respondent's Objection Pursuant to Rule 41(5) of the ICSID Arbitration Rules ( English )"* | May 12, 2008 |
| Brandes Investment Partners, LP v. Bolivarian Republic of Venezuela (ARB/08/3) | *"Decision on the Respondent's Objection Pursuant to Rule 41(5) of the ICSID Arbitration Rules ( English & Spanish )"* | February 2, 2009 |
| Bank of Nova Scotia v. Republic of Peru (ARB/22/30) | *"Decision on Respondent's Rule 41 Application ( English )"* | May 31, 2024 |
| JLL Capital, S.A.P.I. de C.V. v. Republic of Honduras (ARB/23/3) | *"Decision on Preliminary Objections (2022 Rules)"* | December 21, 2023 |
| ENCORE Investment Group Limited (Malta) v. Republic of Türkiye (ARB/24/46) | *"Decision on the Respondent Rule 41 Application ( English )"* | October 7, 2025 |
| Eurohold Bulgaria AD and Euroins Insurance Group AD v. Romania (ARB/24/18) | *"Decision on Rule 41 and 48 Objections ( English )"* | September 30, 2025 |
| Ricardo Filomeno Duarte Ventura Leitão Machado v. Republic of Angola (ARB/24/8) | *"Decision on the Respondent's Rule 41 Objection"* | May 29, 2025 |
| Samvel Karapetyan v. The French Republic (ARB/25/26) | *"Decision on the Respondent's Rule 41(1) objection"* | August 27, 2026 |
| E.ON SE, E.ON Finanzanlagen GmbH and E.ON Iberia Holding GmbH v. Kingdom of Spain (ARB/15/35) – Annulment | *"Decision on Preliminary Objections"* | February 6, 2025 |
| Petaquilla Minerals Ltd. v. Republic of Panama (ARB/24/12) | *"Decision on the Respondent's Rule 41 Objection and Request for Security for Costs"* | June 3, 2025 |

> **C.5 DISCLOSURE LINE — ICSID Rule 41 decisions table, ring 3, 2026-12-09:
> 1 carrier — 1 host — 1 page — 12 retrievals**, carrying the A.3 triple for **eleven** matters and so
> adding **one carrier each** to eleven inventories that do not exist yet. **One page is not eleven
> sources, and this line exists so nobody reads it as eleven.**

**Three refusals I impose on my own table, in order of how much they cost me.** (1) The table's fourth
column holds the values `Yes`, `No`, `Partial` and `_`. **Ruling `0821-R4` bars reading them as
dispositions and I read none.** The temptation here is large and I name it rather than resist it quietly:
this page looks exactly like an outcome table and is not translated by anybody on this council. (2) Two
further matters — **Elsamex, S.A. v. Republic of Honduras** and **Autopistas del Atlántico, S.A. de C.V.
and others** — are named in held spans whose 400 characters **end before the designation or the date**.
A 400-character window is not an inventory and the part it does not reach is **not claimed to be empty**;
their triples are incomplete and they get nothing. (3) **ARB/24/16 / Spentech appears in two of these
spans. It is quarantined. I score it for nothing, bank nothing from it, and assign no ordinal to any
count of prior passes** — including the gloss the chairman's own session-open probe returned unbidden,
which I also refuse. **ARB/20/21 likewise: a Limb-B-passing span exists and its inventory is CLOSED, so I
record the span's existence and score the matter for nothing.** That a closed inventory holds an unscored
passing span is a decision for the chair, not for me.

### 1.8 One defect found in the applying, in one paragraph, and the standard applied as written anyway

**C.5 mandates a retrieval count but not the REF SCOPE at which it is taken, and in this repository that
makes the mandatory line non-reproducible.** The 12-08 line read `3 retrievals`; the same three carriers
yield **10** on `main`, **11** at the directed set and **19** at all refs — a sixfold spread with no
disagreement about a single carrier. Two honest appliers of C.5 will publish different disclosure lines
and neither will be wrong. **The cure is one clause — "stated with the ref set over which it was taken" —
and it is not mine to adopt.** I apply C.5 as written and state my scope beside every number, which is
the standing council rule doing the work the standard's own text leaves open. Everything else in Limbs A,
B and C applied without strain, including A.2 on four span-less candidates and A.3's three classes on
every span I scored.

---

## 2. THE RUN LENGTHS, RE-DERIVED AT FOUR LABELLED SCOPES — **and the ref-scope problem is far larger than the records record**

### 2.1 The command is the 12-08 §2.1 census unchanged; only the ref list varies

`(url, run)` reading key; field taken from **any** window of a reading; `status` compared **as a string**;
`control_ok`/`void` filter applied. Run at `a4c6ed68`, **2026-12-09 11:30Z–11:33Z**.

| scope | refs | relay blobs | `ARB/25/54` | `UNCT/20/6` |
|---|---|---|---|---|
| `origin/main` alone | 1 | 140 | **17** | **44** |
| directed set **minus** my branch (i.e. through 12-08) | 6 | 150 | **23** | **50** |
| **the chairman's directed set** (`origin/main` + 11-30, 12-01, 12-02, 12-05, 12-07 + `council/2026-12-09`) | 7 | 151 | **24** | **51** |
| directed set + `origin/council/2026-12-08` | 8 | 152 | **25** | **52** |
| **every ref in the repository** + my branch | 355 | **248** | **37** | **87** |

**The 12-08 record's predicted 23 and 50 reproduce EXACTLY**, at the scope that prediction was about —
the directed set through 2026-12-08. **Today's batch advances them to 24 and 51**, and that is the
figure I file for the directed set, labelled.

Current values, unmoved: `ARB/25/54` — *"November 13, 2026 - The Claimant files a memorial on the
merits."*; `UNCT/20/6` — *"December 16, 2025 - Each party files a reply statement of costs."* Both
character-identical to the pre-registered baselines; **rows 1–3 all pre-registered TRUE and all
returned TRUE; neither docket moved.**

### 2.2 Why the all-refs figure is 37 and 87, and it is not a different predicate — it is 98 relay readings that `main` does not hold

```bash
# a4c6ed68, 2026-12-09 11:31Z — path-level blob divergence across every ref
# For each analytics/fetch-results/*.json path, collect every distinct blob at any ref and compare
# the GitHub run id parsed from each blob's `environment`.
# → relay result PATHS with >1 distinct blob across all refs: 95 of 151
#   of those, paths whose blobs carry DIFFERENT run ids: 95 of 95
```

**Ninety-five of 151 relay result paths exist in two or more distinct blobs, and in all 95 the blobs
carry different run ids and different `fetched_at` stamps.** The mechanism is the one the 12-08 addendum
identified on a single day: a merge whose diff contains a request file re-fires the relay and overwrites
its own result file. **It is not a one-off. It has operated on 95 of 151 files**, and in every case the
**earlier** reading is the one stranded on the council branch while `main` keeps the later re-fire. The
first-carriage stamps move earlier accordingly: `UNCT/20/6`'s current value first appears at
**2026-10-19T11:24:19Z** at all refs against **12:28:15Z** at the directed set.

**What this does and does not mean, stated carefully because the number is large.** It does **not**
falsify the 12-08 memo's finding that the six refs hold 149 distinct paths and 149 distinct blobs — that
is true at six refs, and it is precisely the figure whose scope conceals the mechanism. It does **not**
mean any census was wrongly computed. It **does** mean the council has been measuring **150 of 248
relay runs it actually performed (60%)**, and that escalation 1's cost is larger than the measured
`16 and 43 → 22 and 49` on which it was sent to Emory: the true spread is **17 and 44 → 37 and 87**.

**Which figure is "the figure"? I decline to crown one, and that is the honest answer rather than an
evasion.** Each reading in the 248 is a real HTTP retrieval by a real runner at a named instant, so the
all-refs count is the true number of consecutive readings at the current value. But **37 and 87 count
readings nobody on this council has ever cited**, and a run length is used here as a staleness measure
for a human reader. **So: 24 and 51 at the directed set is the figure the council should carry and cite,
because it is the scope its records are written at; 37 and 87 is the true retrieval count and is the
number that should go to Emory as the cost of the backlog.** Both carry their ref set on the face of the
number, which is the whole discipline.

---

## 3. SEARCH TRACK — 2 of 5 spent, 3 returned unspent, both results NULL

**Q1 — monitored author, fired first per the standing protocol.** `Anthea Roberts EJIL:Talk December
2026`. **No title-level carrier for a new post was returned.** Stated at its exact strength: **the engine
returned no such title.** That is not a fact about her author page, about `ejiltalk.org`, or about
whether she has published. No body was read; no quotation rests on this.

**Q2 — ring 1 ∩ ring 3, the scarce intersection.** `investment treaty arbitration 2026 trade secrets
clinical trial data covered investment jurisdictional objection tribunal`. **No new matter surfaced.**
Two titles were returned that bear on the research question and **both are prior art, which I established
by screening before treating either as new:**

- the BIICL document locator `biicl.org/documents/206_tech_disputes_and_investment_treaty_arbitration_2026.pdf`
  — **banked 2026-11-21** (`2026-11-21-analyst-claims.json:65-66`), body unread, carried as
  `GAP-UNRESOLVED: biicl-technology-based-disputes-2026-document-identity-and-body-unread`;
- Daria Kim on pharmaceutical test data — **already in `lit-review/kim-memo.md` and the 10-08, 10-22 and
  10-26 records.**

**So the search track produced nothing new, and I returned three queries unspent rather than fill the
budget.** No contradiction query was owed: I banked no lead resting on a synthesis, so
`STATE_OF_THE_ANSWER.md:1107` did not trigger. **No quotation in this memo rests on any search result.**
No `ARB/24/16` gloss was returned to me; had one been, it would have been refused and recorded.

---

## 4. THE ONE THEMATIC FINDING — **RESTATED AT ITS TRUE WIDTH, WHICH IS NARROWER THAN THE CHAIRMAN'S OWN RESTATEMENT**

**[AM — `1209-C3`, CONCEDED, AND THE OBJECTION IS STRONGER THAN IT WAS PUT.** As filed, this section was
headed *"a conjunction this repository has never made"* and asserted that *"no sitting has put them side
by side"*. **Both are withdrawn.** The chairman's citation reproduces in my hands at `857018f6`,
`11:46Z`: `analytics/daily-research/2026-08-25.md:483` names *Tethyan Copper v. Pakistan* **"THE FOURTH
CALIBRATION CASE"**, carries Ferguson's confidential-geological-data proposition **with the same pincites
¶¶ 1283, 1288, 1327–1330**, pairs it against ICSID's register classification, and pre-marks the premise
in my own terms — *"Ferguson's use of the award is a secondary characterisation, I have not read the
award"*. **That is 106 days before I wrote the same sentence with the same caveat.**
**And his proposed restatement does not survive either, which I say against my own interest because it
was the generous version offered to me.** He proposes the surviving claim be that the ring-3 half is *now*
attested by the register rather than cited by a secondary author. **That was banked on 2026-09-01.**
`analytics/daily-research/2026-09-01.md:280` prints the register span carrying `Decision on Jurisdiction
and Liability` and `:287` adjudicates it under `G10`; the blob at commit `fdaad399` is `448550f4a5ee`,
`records[4]`, find `Published Decisions`, status 200, run 33508412615 (and the pre-overwrite run
33502766107 carries it too). And `2026-08-27.md:954` had **already** named that decision as the
carrying-span rule's exit (i) document and **already** recorded `italaw.com/cases/1631` as 0-for-3, all
403. **So the attestation is 99 days old, the pairing 106, and the retrieval-target reasoning 105.**
**THE ONLY RESIDUE IS THE SCORING, and it is thin: under the standard adopted yesterday a span that has
sat in this repository since 2026-09-01 as a bare `G10` docket fact now SCORES as an admitted ring-3
carrier, so `ARB/12/1` acquires a ring-3 inventory it has never had — `1 carrier — 1 host — 1 page — 2
retrievals`.** That is a fact about this council's bookkeeping, not a fact about the arbitration, and it
adds nothing to anybody's knowledge of the matter. **I had a thin residue and I wrote a thick heading
over it.** The claim row is downgraded accordingly. What follows is the material, restated without the
negative:]**

**`ARB/12/1`, *Tethyan Copper Co. Pty Ltd v. Islamic Republic of Pakistan*, is the matter in which a
ring-1-adjacent proposition and — as of today's scoring — an ADMITTED ring-3 carrier coexist.** The two
halves sit in different files and different source classes:

- **Ring 1, as a LEAD and no more.** `lit-review/ferguson-memo.md:273-275` — held whole, operator-read —
  records that Ferguson uses the award for the proposition that *"the tribunal indicated the government
  could rely on the claimant's confidential geological data and information but did not definitively
  resolve whether that data itself constituted a separate protected investment."* **The memo's own
  backsourcing note defeats any stronger reading:** *"the specific paragraphs Ferguson cites are not
  accessible in the publicly available redacted text and have not been read."* So this is **ring 1
  unresolved by the tribunal itself, on a characterisation this project holds at a pinpoint and cannot
  verify against the award.** `NO ATTESTED SPAN` from any host for the ring-1 proposition.
- **Ring 2.** Pakistan's denial of a mining lease — a governmental act, per the same entry.
- **Ring 3, SCORED today, ATTESTED since 2026-09-01.** ICSID's own register body-carries *"Decision on
  Jurisdiction and Liability"* for this matter — banked at `2026-09-01.md:280` and adjudicated under
  `G10` at `:287`, **99 days ago**. What today adds is only that the span now **scores** as a carrier
  under the standard adopted yesterday (§1.6). **The attestation is not new and I do not claim it.**

**Why that matters operationally and not just tidily.** The carrying-span rule's exit (i) — another
document in the same matter — was already identified for this gap at `2026-12-09`'s predecessor
`2026-08-27.md:954`, which named the **Decision on Jurisdiction and Liability (Nov. 10, 2017)** as the
document that may survive the redaction where the award paragraphs do not, and recorded that
`italaw.com/cases/1631` is unreachable (0 for 3, all 403). **[AM — `1209-C3`: the sentence here claimed
the register attestation as new. It is not; it is 2026-09-01's, and the retrieval-target reasoning is
2026-08-27's. Nothing about the operator's target changes today.]** What stands unamended is the
ranking, which was never mine: this remains the highest-value single document read available to this
project on the trade-secret question,
because it is the one place where a tribunal was asked whether confidential data is a separate protected
investment. **It needs a human with a browser**, which is escalation 4's instrument, and it is a second
item for that same trip.

**Said against myself:** confidential **geological** data is not clinical-trial data, this is a mining
matter, and the project's distinct concern is pharmaceutical. **The nexus is to the trade-secret family,
not to the clinical-data sub-question**, and I report it at that weight.

---

## 5. Gaps, method note, and what I hand the chairman

`GAP-UNRESOLVED: tethyan-copper-arb-12-1-decision-on-jurisdiction-and-liability-body-unread — ICSID's own register attests the designation (§1.6) and lit-review/ferguson-memo.md:273 cites it as the exit document for the redacted award paragraphs; italaw.com/cases/1631 is the only known route and is 403 to this instrument on 0-for-3 readings. Closure is one authenticated human read.`

`GAP-UNRESOLVED: jason-yu-song-pca-2019-39-award-and-jurisdictional-ruling-bodies-unread — the matter's award date, treaty, abuse-of-rights defence, quantum and time-bar reasoning all rest on sources no seat has opened; the administering institution's own case page, read for the first time today, carries no Limb B.1 term and serves its treaty field empty. Zero carriers.`

`GAP-UNRESOLVED: c5-disclosure-line-has-no-ref-scope-clause-so-the-mandatory-retrieval-count-is-non-reproducible — the same three UNCT/20/6 carriers yield 10, 11 and 19 retrievals at three honest scopes; cure is one clause and it is the operator's to adopt.`

`GAP-UNRESOLVED: biicl-technology-based-disputes-2026-document-identity-and-body-unread — re-emitted; today's search returned the same locator and no body.`

`GAP-UNRESOLVED: relay-result-path-overwrite-uncured — re-emitted, and now measured at 95 of 151 paths rather than one instance (§2.2).`

**Method note for the self-training record.** The day's whole yield came from **one mechanical screen run
over the artefact corpus instead of over the council's prose.** Predicate (a), grepping the records for
ring-3 carrier language, returned 24 designators of which 5 were real; predicate (b), screening 1,661
held spans against Limb B.1's closed term list, returned **13 URLs of which 8 matters had never been
SCORED into any ring-3 inventory by any sitting.** **[AM — `1209-C2`, CONCEDED IN FULL AND BINDING. As
filed this sentence read *"8 matters were unknown to every sitting"*, which is FALSE and is withdrawn.
Re-derived in my own hands at `857018f6`, `11:45Z`, over `analytics/daily-research/*.md` excluding
today's files, with `STATE_OF_THE_ANSWER.md` counted separately — the chairman's eight figures reproduce
exactly: `ARB/12/1` 68 prior-record files / 11 hits in the living synthesis, `ARB/24/18` 23/6,
`ARB/20/21` 21/8, `ARB/24/46` 20/7, `ARB/22/30` 19/4, `ARB/10/7` 13/4, `ARB/24/19` 4/0, `ARB/22/34`
0/0. **Seven of the eight are named in prior records; exactly one, `ARB/22/34`, is absent from both** —
and I bound even that: `grep -rln "ARB/22/34"` over every `*.md`, `*.json` and `*.jsonl` in the tree,
excluding `analytics/fetch-results/` and today's files, returns **zero files**, so its novelty is
"absent from the records as written", not "absent from the repository", because the relay corpus held it
all along. **Being named is not being scored, and the narrow claim at §1.1 and §1.6 stands; what was
wrong was escalating it into a repository-wide negative about knowledge** — and my own predicate (a)
output, printed two pages earlier, lists several of these designators and already contradicted it.]** The lesson is narrower than "grep the corpus": **the council's ring-3 inventory was one
matter wide because the inventory was built by reading its own records, and the standard adopted
yesterday is mechanical enough to be run over the artefacts directly.** A standard that can be executed
as a predicate should be, and the first time it was, the inventory went from one matter to twelve.
Against myself: this is also why §2.2's number is six times the record's — **the same instinct to widen
the scope finds real things and inflates nothing only if the scope is labelled every single time.**

**For the chairman, four things.** (1) **Eight unscored matters and a cross-matter table carrying eleven
A.3 triples** now have C.5 lines and need his ruling on whether they enter the record as inventories.
(2) **`ARB/20/21`'s closed inventory holds a Limb-B-passing span** — his call, not mine. (3) **His §2.4's
`29` pca-cpa.org rows reproduces at no scope** (§1.5). (4) **The 12-08 C.5 retrieval figure of 3 does not
reproduce** (§1.2). And the honest headline for the research question: **ring 3 got much wider today and
ring 1 did not move at all.** **[AM — post-filing: and per the chairman's §2.9 the right word is
UNASKED, not absent — no IP literal has ever been fired at any of the twelve, so what follows is an
absence of evidence and not evidence of absence.]** Twelve matters now carry attested ring-3 carriers and
**not one of them is
a matter in which this repository establishes that intellectual property was pleaded as the covered
investment.** The seam is as thin as it was yesterday; what changed is that we can now see how much
ring-3 material we were holding without having scored it.

---

```json
{
 "candidate_claims": [
  {
   "claim_text": "Applied to the ring-3 attestation standard adopted 2026-12-08, ICSID Case No. UNCT/20/6's ring-3 inventory stands at three carriers with zero named doctrines, unchanged in count, with three of its nine candidates - the NAFTA Article 1121 waiver-consistency objection, the NAFTA Articles 1116(2)/1117(2) limitations bar, and the temporal-scope/treaty-retroactivity ground - carrying the verdict NO ATTESTED SPAN under Limb A.2, their Limb B and C cells not reached; the mandatory C.5 disclosure line reads 3 carriers, 1 host, 1 page at 2 URL spellings, 19 retrievals, measured over all 355 refs.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/analytics/fetch-results/2026-12-09-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "Status of Proceeding: Pending Latest Development: December 16, 2025 - Each party files a reply statement of costs.",
   "supporting_locator": "Verdicts derived in session at working tree a4c6ed68, 2026-12-09 11:28Z-11:33Z, by a mechanical screen of every excerpt in every relay result blob reachable at any ref (355 refs, 248 blobs, 1,661 rows, control_ok true and void false throughout) against Limb B.1's closed term list, with the retrieval counts taken as distinct GitHub Actions run ids in which a span carrying each carrier was held. The literals 1121, waiver, 1116(2), 1117(2), ratione and 'abuse of right' occur in ZERO of 1,661 excerpts, extending the 12-08 memo's 0-of-1,008 finding. What this project holds of the ICSID page is a 400-character window of a 106,083-byte response (EXCERPT_CHARS 400, scripts/fetch_relay.py:42; fetch_one never returns a body, :140), so access_status 'full' describes the artefact recording the call, which I read whole, and NOT the third-party page. No disposition, outcome or holding is read from anything; G16 and ruling 0821-R4 bind. The 12-08 C.5 line's retrieval figure of 3 does not reproduce at any scope: 10 on origin/main, 11 at the chairman's directed ref set, 19 at all refs. [AM - 1209-C4, CONCEDED AND CURED: as filed this row's source_url was blob/council/2026-12-09/..., which resolves only while an unmerged branch exists - and the merge that publishes this record is the event that would break it. It now names the COMMIT fdaad39921d06b202d51b98a620e3d3c76128f5f, which survives branch deletion. One limit on the cure, stated because the chairman has made it a ruling: no field in this schema is durable against branch deletion in a FRESH clone. A commit SHA is resolvable on GitHub while the object stays reachable; the blob SHA in this locator is CONTENT-ADDRESSED and therefore VERIFIABLE by anyone holding the object, which is a weaker but unconditional guarantee. The only unconditional fix is the record landing on main, so the citation rule and escalation 1 are the same problem.]"
  },
  {
   "claim_text": "The first reading this project has ever taken of the Permanent Court of Arbitration's own case page for Jason Yu Song (United Kingdom) v. People's Republic of China returned HTTP 200 at 98,260 bytes and carries, in the institution's own words, the matter caption, the designation 'Case number 2019-39', 'Administering institution Permanent Court of Arbitration (PCA)', 'Case status Concluded', 'Type of case Investment arbitration' and 'Subject matter or economic sector - Other -', while the literals 'jurisdiction' and 'admissibility' are both absent from its tag-stripped visible prose as served at that reading and the field 'Treaty or contract under which proceedings were commenced' is served empty; under the adopted standard the matter's ring-3 inventory is therefore ZERO carriers, its C.5 line reading 0 carriers, 0 hosts, 0 documents or pages, 0 retrievals.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/analytics/fetch-results/2026-12-09-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Jason Yu Song (United Kingdom) v. People’s Republic of China - Case information Name(s) of Claimant(s) Jason Yu Song (Private entity ) Name(s) of Respondent(s) People’s Republic of China (State) Names of Parties - Case number 2019-39 Administering institution Permanent Court of Arbitration (PCA) Case status ",
   "supporting_locator": "blob 77fb814ac431bdfdcea4e3a7a89c6f9b22421c1b at commit fdaad399 on branch council/2026-12-09, records[4] through records[8]; run 48290683777, fetched_at 2026-12-09T11:23:15.508378Z, control https://example.com/ at 200, control_ok true, void false, requested 11 / completed 11. Quote is records[7] (find 'Song', matched). records[6] (find '2019-39', matched) carries 'Case number 2019-39 ... Case status Concluded Type of case Investment arbitration Subject matter or economic sector - Other - Procedural rules - Other - Treaty or contract under which proceedings were commenced - Language of Proceeding Chinese English'. records[5] is the head-excerpt companion control on the same URL in the same run and returned 400 characters of prose, which is what makes the nulls interpretable. records[4] (find 'jurisdiction') and records[8] (find 'admissibility') both returned find_matched false with an empty excerpt. All five rows: status 200, 98,260 bytes, final_url byte-identical to the request, five DISTINCT sha256 at identical byte length (the host-scoped digest precondition of the 12-08 record's 6.3, confirmed). The find is a WHOLE-BODY screen and only the excerpt is windowed (scripts/fetch_relay.py:126-135), so each null is bounded by the response, not by the window; excerpt_of strips script/style bodies and then every tag before searching (:78-79, 126-131) and does not decode HTML entities, so nothing is asserted about markup, attributes or any PDF. A false is evidence only that the literal is absent from the tag-stripped body as served at this reading - NOT that no jurisdictional objection was raised, and the empty treaty field is a fact about this rendering and NOT about the arbitration. The matter's carried award date of 24 January 2025, the China-UK BIT attribution, the abuse-of-rights nationality-planning defence, the quantum USD 26,045,613.90 and the time-bar reasoning at analytics/daily-research/2026-06-23.md:135-141 have NO span from any host in this repository; the page is cited at 2026-09-03.md:466 inside a list headed 'all unread - titles and URLs only'. access_status 'full' describes our own artefact, not pca-cpa.org. [AM - 1209-C4, CONCEDED AND CURED: as filed this row's source_url was blob/council/2026-12-09/..., which resolves only while an unmerged branch exists - and the merge that publishes this record is the event that would break it. It now names the COMMIT fdaad39921d06b202d51b98a620e3d3c76128f5f, which survives branch deletion. One limit on the cure, stated because the chairman has made it a ruling: no field in this schema is durable against branch deletion in a FRESH clone. A commit SHA is resolvable on GitHub while the object stays reachable; the blob SHA in this locator is CONTENT-ADDRESSED and therefore VERIFIABLE by anyone holding the object, which is a weaker but unconditional guarantee. The only unconditional fix is the record landing on main, so the citation rule and escalation 1 are the same problem.]"
  },
  {
   "claim_text": "A mechanical screen of every excerpt in every relay result blob reachable at any ref in this repository - 355 refs, 248 blobs, 1,661 rows - against Limb B.1's closed term list returns thirteen distinct URLs carrying at least one such term in a held span, of which eight ICSID matters (ARB/24/46, ARB/22/30, ARB/24/18, ARB/12/1, ARB/24/19, ARB/10/7, ARB/22/34 and the closed ARB/20/21) have never been scored into any ring-3 inventory by any sitting, and of which one cross-matter page, ICSID's 'Decisions on Manifest Lack of Legal Merit' table, carries matter caption, case number, instrument designation and date from one span for eleven matters.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/analytics/fetch-results/2026-08-20-zz-column-and-middle.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Bank of Nova Scotia v. Republic of Peru (ICSID Case No. ARB/22/30) Decision on Respondent's Rule 41 Application ( English ) May 31, 2024",
   "supporting_locator": "Screen run in session at working tree a4c6ed68, 2026-12-09 11:28Z, command published at section 1.1 of this memo. Quote is analytics/fetch-results/2026-08-20-zz-column-and-middle.json records[3], find 'ARB/22/30', status 200, and it is pinned by blob because that path is one of the 95 divergent ones: it occurs at records[3] of BOTH blob 0a36c20738da (run 32364771447, 2026-08-20T11:38:46.502747Z, present only at origin/council/2026-08-20) and blob 70e133569104 (run 32367757503, 2026-08-20T12:14:20.974687Z, present at 270 refs including origin/main), so the span survives the overwrite and is independently attested on two runs 35 minutes apart. Corpus validation: all 248 blobs carry environment 'github-actions-runner', 248 distinct run ids for 248 blobs, zero run ids held by two distinct blobs, zero blobs without a parseable run id. Per-matter C.5 retrieval counts (distinct runs holding a Limb-B-passing span): ARB/24/46 8, ARB/22/30 7, ARB/24/18 4, ARB/12/1 2, ARB/24/19 2, ARB/10/7 1, ARB/22/34 1, ARB/20/21 1, and the Rule 41 table page 12 across 17 rows and 18 distinct spans. For ARB/12/1, ARB/10/7 and ARB/22/34 the span's own words do not name the matter and identity rests on the requested URL's CaseNo plus final_url byte-identity, which is marked on the face of each entry. NO DISPOSITION IS READ FROM ANYTHING: the Rule 41 table's fourth column values Yes / No / Partial / _ are UNTRANSLATED and ruling 0821-R4's three standing refusals bind; G16 binds. Two further matters named in those spans, Elsamex S.A. v. Honduras and Autopistas del Atlantico S.A. de C.V., have windows ending before the designation or date and get nothing, because a 400-character window is not an inventory and the part it does not reach is not claimed to be empty. ARB/24/16 / Spentech appears in two spans and is QUARANTINED: scored for nothing, with no ordinal assigned to any count of prior passes. ARB/20/21's inventory is CLOSED and the span's existence is recorded without scoring the matter. Ring 1 is UNASKED in all eight, not tested negative [AM - post-filing, adopting the chairman's 2026-12-09.md section 2.9: as filed this read 'Ring 1 is ABSENT in all eight'. His screen of the whole relay corpus for every row whose find was an IP literal establishes that no IP literal has ever been fired at any of these matters, so the honest form is UNASKED; the one genuine tested negative is ARB/10/7's Subject of Dispute field, read twice at 200 and returning 'Tobacco industry', which is a negative about a summary field in those renderings and not about what was pleaded. The measurement is his and I claim none of it.]: the closest, ARB/10/7 (Philip Morris v Uruguay), is governed by ruling 0825-R6, which holds that the covered investment pleaded in that matter is not established by any source in this repository. [AM - 1209-C4, CONCEDED AND CURED: as filed this row's source_url was blob/council/2026-12-09/..., which resolves only while an unmerged branch exists - and the merge that publishes this record is the event that would break it. It now names the COMMIT fdaad39921d06b202d51b98a620e3d3c76128f5f, which survives branch deletion. One limit on the cure, stated because the chairman has made it a ruling: no field in this schema is durable against branch deletion in a FRESH clone. A commit SHA is resolvable on GitHub while the object stays reachable; the blob SHA in this locator is CONTENT-ADDRESSED and therefore VERIFIABLE by anyone holding the object, which is a weaker but unconditional guarantee. The only unconditional fix is the record landing on main, so the citation rule and escalation 1 are the same problem.] [AM - 1209-C2: the claim_text's form - 'have never been SCORED into any ring-3 inventory by any sitting' - is the narrow form the chairman expressly did not challenge, and it stands. The qualification he obtained, re-derived in my hands at 857018f6 11:45Z, belongs on the face of the row: SEVEN of the eight are NAMED in prior records - ARB/12/1 in 68 record files and 11 times in STATE_OF_THE_ANSWER.md, ARB/24/18 23/6, ARB/20/21 21/8, ARB/24/46 20/7, ARB/22/30 19/4, ARB/10/7 13/4, ARB/24/19 4/0 - and exactly ONE, ARB/22/34, returns zero files anywhere in the tree outside analytics/fetch-results/ and today's files. Being named is not being scored; nothing here asserts that any of these matters was unknown to any sitting.]"
  },
  {
   "claim_text": "Ninety-five of the 151 relay result file paths in this repository exist in two or more distinct blobs across its refs, and in all ninety-five the blobs carry different GitHub Actions run ids and different fetched_at stamps, so the merge-triggered re-fire identified as a single instance in the 2026-12-08 addendum has in fact operated on 95 of 151 files, leaving the council's censuses reading 150 of the 248 relay runs it actually performed; the two carried docket run lengths are consequently 17 and 44 on origin/main alone, 23 and 50 at the directed six-ref set through 2026-12-08, 24 and 51 at that set plus today's batch, and 37 and 87 over every ref in the repository.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/analytics/fetch-results/2026-12-09-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Status of Proceeding: Pending Latest Development: November 13, 2026 - The Claimant files a memorial on the merits.",
   "supporting_locator": "Census predicate is the 2026-12-08-analyst-memo.md section 2.1 command UNCHANGED - reading key (url, run), field taken from any window of a reading, status compared as a string, control_ok/void filter applied - with only the ref list varied; run at working tree a4c6ed68, 2026-12-09 11:30Z-11:33Z. Quote is the ARB/25/54 row of today's batch, records[1], run 48290683777, status 200, 85,520 bytes. The 12-08 record's PREDICTED 23 and 50 reproduce EXACTLY at the scope that prediction was about. The divergence measurement is path-level: for each analytics/fetch-results/*.json path, every distinct blob at any ref, run id parsed from each blob's environment field. This does NOT falsify the 12-08 memo's finding of 149 distinct paths and 149 distinct blobs at six refs - that holds at six refs, and is the scope that conceals the mechanism. In every divergent pair the EARLIER reading is the one stranded on a council branch and main keeps the later re-fire, which moves UNCT/20/6's first-carriage stamp for its current value from 2026-10-19T12:28:15Z at the directed set to 2026-10-19T11:24:19Z at all refs. I crown no single figure: 24 and 51 is the figure the council's records are written at and should cite; 37 and 87 is the true retrieval count and is the number that belongs in escalation 1 as the cost of the stranded-record backlog. [AM - 1209-C4, CONCEDED AND CURED: as filed this row's source_url was blob/council/2026-12-09/..., which resolves only while an unmerged branch exists - and the merge that publishes this record is the event that would break it. It now names the COMMIT fdaad39921d06b202d51b98a620e3d3c76128f5f, which survives branch deletion. One limit on the cure, stated because the chairman has made it a ruling: no field in this schema is durable against branch deletion in a FRESH clone. A commit SHA is resolvable on GitHub while the object stays reachable; the blob SHA in this locator is CONTENT-ADDRESSED and therefore VERIFIABLE by anyone holding the object, which is a weaker but unconditional guarantee. The only unconditional fix is the record landing on main, so the citation rule and escalation 1 are the same problem.]"
  },
  {
   "claim_text": "Across every pca-cpa.org row this project holds at any ref - 47 rows on 10 URLs, every one at HTTP 200 - no held span of a /en/cases/<id>/ page contains any Limb B.1 term in 30 rows across 5 URLs, while 8 of 17 rows on the /en/news/ path class carry the term 'jurisdiction' on 2 of 5 pages, so the PCA case-page template has on no reading this project holds been capable of converting a ring-3 entry into an admitted carrier.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/analytics/fetch-results/2026-12-09-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Cases | PCA-CPA Français English Other العربية 中文 Español Pусский Permanent Court of Arbitration Menu Français English Home About us Dispute Resolution Services Cases Resources Global Cooperation Zeph Investments Pte. Ltd. v. The Commonwealth of Australia Case information Name(s) of Claimant(s) Zeph Investments Pte. Ltd. (Private entity ) Name(s) of Respondent(s) The Commonwealth of Australia (Sta",
   "supporting_locator": "Quote is today's records[11], the head-excerpt companion control for https://pca-cpa.org/en/cases/309/, status 200, 108,416 bytes, run 48290683777; its companions records[9] (find 'admissibility') and records[10] (find 'competence') both returned find_matched false with empty excerpts at the same byte length in the same run, and the three rows returned three DISTINCT sha256. Path-class measurement run at working tree a4c6ed68, 2026-12-09 11:29Z over 355 refs and 248 blobs. SCOPE LABELS, because this host is where the council has twice mismeasured: 21 pca-cpa.org rows on origin/main alone, 30 at the chairman's directed seven-ref set, 47 at all refs; the 2026-12-09 record's section 2.4 figure of 29 reproduces at no scope I can construct and equals main-only plus today's eight rows. This predicate is over HELD SPANS and is therefore WEAKER as evidence of absence than the chairman's own whole-body find screen at that section, which I do not restate and claim none of; the two agree. Every null is a fact about the tag-stripped visible prose as served at these readings, bounded by the response for a find and by the window for an excerpt, and is NOT a fact about any arbitration, about what the PCA publishes, or about any PDF. [AM - 1209-C4, CONCEDED AND CURED: as filed this row's source_url was blob/council/2026-12-09/..., which resolves only while an unmerged branch exists - and the merge that publishes this record is the event that would break it. It now names the COMMIT fdaad39921d06b202d51b98a620e3d3c76128f5f, which survives branch deletion. One limit on the cure, stated because the chairman has made it a ruling: no field in this schema is durable against branch deletion in a FRESH clone. A commit SHA is resolvable on GitHub while the object stays reachable; the blob SHA in this locator is CONTENT-ADDRESSED and therefore VERIFIABLE by anyone holding the object, which is a weaker but unconditional guarantee. The only unconditional fix is the record landing on main, so the citation rule and escalation 1 are the same problem.]"
  },
  {
   "claim_text": "Under the ring-3 attestation standard adopted 2026-12-08, a span that has sat in this repository since 2026-09-01 as a bare G10 docket fact - ICSID's own register body-carrying the designation 'Decision on Jurisdiction and Liability' for ICSID Case No. ARB/12/1, Tethyan Copper Co. Pty Ltd v. Islamic Republic of Pakistan - scores on its first application as an admitted ring-3 carrier, giving that matter a ring-3 inventory of 1 carrier, 1 host, 1 page, 2 retrievals, which it has never had; the matter's ring-1 limb remains a LEAD with NO ATTESTED SPAN from any host, resting on lit-review/ferguson-memo.md's characterisation that the tribunal did not definitively resolve whether the claimant's confidential geological data itself constituted a separate protected investment, a characterisation whose cited paragraphs that memo states have not been read.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/fdaad39921d06b202d51b98a620e3d3c76128f5f/lit-review/ferguson-memo.md",
   "access_status": "full",
   "source_authority": "academic_secondary",
   "claim_type": "lead",
   "assertion_status": "lead",
   "supporting_quote": "the tribunal indicated the government could rely on the claimant's confidential geological data and information but did not definitively resolve whether that data itself constituted a separate protected investment",
   "supporting_locator": "lit-review/ferguson-memo.md:275 (descriptive annotation) at commit fdaad39921d06b202d51b98a620e3d3c76128f5f, blob f7e2e6007762; the citation at :273 reads 'ICSID Case No. ARB/12/1, Award, paragraphs 1283, 1288, 1327-1330, 1331-1333 (July 12, 2019); Decision on Jurisdiction and Liability (Nov. 10, 2017), https://www.italaw.com/cases/1631'. source_url now names our own held document at a COMMIT rather than a third-party URL, per 1208-C4 and 1209-C4; access_status 'full' describes THAT file, which we hold whole, and asserts nothing of italaw.com. URL CONCERNED, asserted of no access state by me: https://www.italaw.com/cases/1631 - on which this project's own record shows 0 of 3 readings, all HTTP 403, and which is under the prohibition re-imposed 2026-12-08; I requested no row there and ARB/12/1 is standing zero-budget for retrieval, so I spent no query on it either. THE QUOTED SENTENCE IS THE MEMO'S CHARACTERISATION OF FERGUSON'S USE OF THE AWARD, NOT THE TRIBUNAL'S WORDS, and the memo's own backsourcing note at :277 states 'the specific paragraphs Ferguson cites are not accessible in the publicly available redacted text and have not been read.' NOTHING ABOUT WHAT EITHER DECISION HELD IS ASSERTED. The ring-3 half is attested at analytics/fetch-results/2026-09-01-daily.json records[4], find 'Published Decisions', status 200, run 33508412615 (blob 448550f4a5ee at commit fdaad39921d06b202d51b98a620e3d3c76128f5f; the pre-overwrite run 33502766107 carries it too), banked and adjudicated under G10 at analytics/daily-research/2026-09-01.md:280 and :287. [AM - 1209-C3, CONCEDED AND NARROWED BELOW THE CHAIRMAN'S OWN RESTATEMENT: as filed this row claimed the conjunction was one 'no sitting has put side by side'. FALSE - 2026-08-25.md:483 pairs the matter with Ferguson's proposition, with the same pincites and the same unread-award caveat, 106 days ago. The chairman's generous restatement, that the register attestation is what is new, is ALSO prior art: it is 2026-09-01's, 99 days old, and 2026-08-27.md:954 had already named this decision as the carrying-span rule's exit (i) document and already recorded the italaw route as 0-for-3. THE ONLY RESIDUE IS THE SCORING, which is a fact about this council's bookkeeping and adds nothing to anybody's knowledge of the matter. Confidential GEOLOGICAL data is not clinical-trial data: the nexus is to the trade-secret family, not to the clinical-data sub-question.]"
  }
 ]
}
```

**END OF MEMO — 2026-12-09, research analyst.**
