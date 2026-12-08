# RESEARCH ANALYST — MEMO, 2026-12-08

## 0. Procedural, and five things against myself before anything else

**(i) Instruments.** I probed nothing. The chairman probed `curl` and the separate fetch service on neutral
controls at session open and both are dead in this container; I take that from his batch note and I repeat his
caution rather than soften it — **those are facts about this container and about no website whatever.** The
committed GitHub Actions relay is the only live retrieval instrument, the chairman fired today's eleven rows
under his own hand before I was convened, and I requested nothing. My own work used `git`, `python3 -I` and
`grep` over committed blobs, and **zero web searches** — not out of thrift but because all three priorities are
answered inside this repository and the relay result, and a search would have added engine synthesis that this
council refuses anyway. The monitored-author checks were not tasked today and I did not run them, so this memo
makes no claim about them.

**(ii) What I read, and off which refs.** The ruling that seeds today is on a branch, not on `main`. I read
`analytics/daily-research/2026-12-07.md` and its memo and vetting answers off `origin/council/2026-12-07`; the
three-limb standard off `analytics/daily-research/2026-12-06.md` and `2026-12-06-analyst-memo.md` on `main`;
today's relay request off `main` and today's relay **result off `origin/council/2026-12-08`.** Every figure
below was measured in this session at a named pin with a command I publish.

**(iii) I did not re-open the search corpus.** The 12-07 ruling closes `analytics/search-results/*.json` as a
source of quotations, 390 of 390 `retrieved_body` false. I used it for nothing and I did not re-derive it.

**(iv) The thing I most want to say about my own figures, said first.** Next step 7 of the 12-07 record is
addressed to this seat and I have obeyed it literally: **every number below is accompanied by the command that
produces it, and I re-ran each command at the pin I stamp it with before writing the sentence around it.** Two
of my numbers disagree with numbers the chairman wrote in today's batch note. I state the disagreement plainly
and I state what it does and does not change — which in both cases is less than it first looks.

**(v) The one place I am weaker than I would like.** My redraft of Limb 3(b) at §1.4 and my reproduction mark
at §1.6 are **lines, not principles** — the same complaint the 12-07 record made of the clause I am replacing.
I say where each strains rather than letting a successor find it. Neither has yet been tested against a real
reproduction, so in the carrying-span rule's own R8 sense both are **UNVALIDATED**.

---

## 1. Priority (a) — THE RING-3 ATTESTATION STANDARD. **I redraft it in three limbs applied IN ORDER, carriage first. I recommend adoption. AND THE UNCT/20/6 COUNT DOES NOT MOVE: it stays THREE CARRIERS WITH ZERO NAMED DOCTRINES.**

### 1.1 The defect nobody has named, and it is the reason the redraft reorders rather than rewords

The standard of record is at `analytics/daily-research/2026-12-06.md:976` and
`2026-12-06-analyst-memo.md:176-186`. Limb 1 is a predicate over *"the carrier's own attested words"*; Limb 3
is the rule that says which words count as attested. **So Limb 3 is logically prior to Limb 1, and the
proposal presents them in the opposite order.** As a conjunction the order cannot change a verdict, which is
why nobody caught it. **It changed the published table.**

At `2026-12-06-analyst-memo.md:194` carrier (1), the NAFTA Article 1121 waiver-consistency objection, carries
the Limb 1 cell **`PASS — names a provision and an objection`**, and at `:198` carrier (5), the NAFTA Articles
1116(2)/1117(2) limitations bar, carries **`PASS — names provisions and an objection`**. In the same two rows
the Limb 3 cells read **`FAIL — no quoted span from either host exists in this tree`** and **`FAIL — no span at
that host`**. **Both carriers have zero attested words. Limb 1 was therefore applied to the seat's own
description of the carrier** — the phrases "NAFTA Article 1121 waiver-consistency objection" and "NAFTA
Articles 1116(2)/1117(2) three-year limitations bar", which are the inventory's own labels. **That is exactly
what Limb 3(a) forbids: a citation is not a carriage.** The prohibition leaked into the limb that was supposed
to be protected by it, and the table published two PASS cells over text that does not exist.

I re-measured the premise rather than taking it from either record. **Across the relay corpus at seven refs —
150 committed result files, 1,008 rows — the literals `1121`, `waiver`, `1116(2)` and `1117(2)` occur in ZERO
excerpts**, and `jusmundi.com` has **0 rows of any kind**. So the two carriers have no span from their two
cited hosts and **no span from any host at all**, which is a cleaner statement than the one of record.

```bash
# RUN AT b1eaa23 (working tree) / origin/council/2026-12-08, 2026-12-08, ALL SEVEN REFS
python3 -I - <<'PY'
import json,subprocess
refs=['origin/main','origin/council/2026-11-30','origin/council/2026-12-01','origin/council/2026-12-02',
      'origin/council/2026-12-05','origin/council/2026-12-07','origin/council/2026-12-08']
blobs={}
for ref in refs:
    for line in subprocess.run(['git','ls-tree','-r',ref,'--','analytics/fetch-results/'],
                               capture_output=True,text=True).stdout.splitlines():
        meta,p=line.split('\t'); _,ot,sha=meta.split()
        if ot=='blob': blobs[sha]=p
hits=0; rows=0
for sha,p in blobs.items():
    d=json.loads(subprocess.run(['git','cat-file','blob',sha],capture_output=True,text=True).stdout)
    for i,r in enumerate(d.get('records',[])):
        rows+=1
        for t in ('1121','waiver','1116(2)','1117(2)'):
            if t in (r.get('excerpt') or ''): print('HIT',t,p,i,r['url']); hits+=1
print('blobs',len(blobs),'rows',rows,'excerpt hits on those four literals:',hits)
PY
# →  blobs 150 rows 1008 excerpt hits on those four literals: 0
```

### 1.2 The redraft, in operative language. Three limbs, APPLIED IN ORDER, renamed A/B/C so the order is on the face of the text

> **A thing enters a matter's ring-3 inventory as a CARRIER if and only if it passes Limbs A, B and C, and the
> limbs are applied IN THAT ORDER.**
>
> **LIMB A — CARRIAGE, AND IT IS APPLIED FIRST.**
> **A.1** A candidate enters the inventory only through one or more SPANS. A **span** is a passage of a named
> host's own words, held in this repository at a pinpoint a reader can open, with the retrieval that produced
> it identified by file, record index, status, run and fetch time. Three consequences, each mechanical and
> each carried unchanged from the proposal: **(a)** a citation is not a carriage — a URL or host name inside a
> sentence written by a seat is the seat's citation, not the host's words; **(b)** a host whose body no seat
> has opened carries only the triple at A.3 and nothing else; **(c)** a source cited elsewhere in the same
> record for a different proposition does not count toward this carrier.
> **A.2 — THE GATE.** If a candidate has **no span**, its verdict is **`NO ATTESTED SPAN`** and **Limbs B and
> C are not scored at all**: their cells read *not reached — nothing to evaluate*. **It is an error to write
> `PASS` in a Limb B or C cell for a candidate with no span**, because both limbs are predicates over attested
> words and there are none. **`NO ATTESTED SPAN` is an OPEN state, not an exclusion**, and it asserts nothing
> about whether the objection was raised.
> **A.3 — WHAT AN UNOPENED HOST LICENSES, STATED AS A TRIPLE.** Where a host's body has not been opened, what
> it licenses is **(matter, designation, date)** and nothing else, and **all three must come from one span.** A
> span carrying a designation without the matter licenses **nothing** admissible to that matter's inventory. A
> span carrying matter and designation but no date licenses (matter, designation) and the inventory must mark
> the date **absent** rather than supply it from elsewhere.
>
> **LIMB B — SUBJECT MATTER, ON THE FACE OF THE SPAN.**
> **B.1** A span passes where its own words contain `jurisdiction` or `admissibility`, or one of the closed
> list {`competence`, `ratione materiae`, `ratione personae`, `ratione temporis`, `objection to jurisdiction`,
> `preliminary objection`}, used of this proceeding.
> **B.2** **A span that names a treaty provision but contains none of those terms does NOT pass on its own
> face.** Whether a provision governs jurisdiction or admissibility is a legal question and **this gate does
> not decide it.** Such a candidate passes only on a **second span**, from a host qualifying under Limb C, in
> which **the tribunal or a party** characterises that provision as jurisdictional or admissibility-related in
> **this matter**. Absent that second span the verdict is **`LIMB B UNATTESTED — provision named, subject not
> attested`**, which is an **OPEN** state and not an exclusion.
> **B.3** A designation naming only the merits, damages, costs, or an item of evidence does not pass.
>
> **LIMB C — TIER AND INDEPENDENCE, ON TWO AXES THE PROPOSAL CONFLATED.**
> **C.1 Document class.** A span is **INSTRUMENTAL** if it is (i) the administering institution's own register,
> chronology, case page or news page for the matter, or (ii) an instrument in the matter — a pleading, order,
> decision or award — or that instrument's own designation. A span is **CHARACTERISING** if it is anyone else's
> account of what the instruments say.
> **C.2 Host class.** A host is the **SOURCE'S OWN** where it is the administering institution, a party, or the
> tribunal's publisher of record. Any other host is a **REPRODUCING** host.
> **C.3 Thresholds.** An INSTRUMENTAL span at the SOURCE'S OWN host is admitted on **one** host. An
> INSTRUMENTAL span at a REPRODUCING host is admitted on **one** host **and the inventory must carry the mark
> `REPRODUCTION — not authenticated against the institution's own copy`.** A CHARACTERISING span requires
> **two INDEPENDENT** hosts.
> **C.4 "Independent" is defined by PROVENANCE, not by domain.** Two hosts are independent for a proposition
> only if **(i)** neither span is a verbatim or near-verbatim reproduction of the other — the mechanical screen
> is a contiguous run of **twelve or more identical words** — and **(ii)** the two spans do not attribute the
> proposition to the same upstream source. **A host reproducing a third party's text is, for this purpose,
> that third party.** And the consequence that does the work: **where two hosts are not independent because
> both quote the same instrument, the carrier is THE INSTRUMENT**, scored under C.3's first or second sentence,
> **not the two hosts.**
> **C.5 DISCLOSURE LINE, MANDATORY.** Every inventory states, beside its carrier count, the number of distinct
> **hosts**, distinct **documents or pages**, and distinct **retrievals** behind those carriers. **A count of
> carriers is not a count of sources and an inventory must not be readable as one.**

### 1.3 A.2 tested on two real carriers. It changes the VERDICT LABEL on both and the COUNT on neither

| carrier | published cells (12-06) | under A.2 | carrier count |
|---|---|---|---|
| (1) NAFTA Art. 1121 waiver-consistency objection | Limb 1 **PASS**, Limb 3 FAIL → **EXCLUDED** | Limb B/C **not reached** → **`NO ATTESTED SPAN`** | unchanged (not a carrier either way) |
| (5) NAFTA Arts. 1116(2)/1117(2) limitations bar | Limb 1 **PASS**, Limbs 2+3 FAIL → **EXCLUDED** | Limb B/C **not reached** → **`NO ATTESTED SPAN`** | unchanged (not a carrier either way) |

**Why the label is worth the redraft even though the count does not move.** `EXCLUDED` reads as adjudicated.
The 12-06 clause had to bolt on a disclaimer to undo that reading — *"Neither exclusion asserts that the
objection was not raised"* (`2026-12-06.md:727`, and the same sentence at `2026-12-06-analyst-memo.md:245`).
**`NO ATTESTED SPAN` needs no disclaimer, because it says on its face what the project's position actually
is:** nobody here has read anything on the point. A verdict that requires a footnote to stop being misread is a
badly chosen verdict, and this is the second sitting in a row to write that footnote.

### 1.4 A.3 tested THREE ways — it changes a REASON, it passes on brand-new material, and it provably does not reach the two admitted register designations

**(a) Where it changes the reason and not the outcome: the Brattle Group refusal, which the 12-07 record named
as the seam where 3(b) strains.** The italaw page-tier block at `www.italaw.com/cases/documents/10912` is an
unopened host. The span this project holds of it is, in full, *"`RER-04 Expert Report of the Brattle Group |
italaw`"* (`analytics/daily-research/2026-08-17.md:430`) — **a designation, with no matter and no date.** Under
A.3's triple that licenses **nothing** admissible to UNCT/20/6's inventory, and the sentence is one line long.
The 12-06 refusal reached the identical result by a weighing: designation-only match, *"'The Brattle Group' is
a large economic consultancy appearing across many ISDS matters"*, plus ruling `0817-R10`
(`2026-12-06-analyst-memo.md:235`). **Outcome identical. The reason becomes mechanical, which is precisely
what the 12-07 record said 3(b) lacked** — *"defensible, but a line rather than a principle."*

**(b) Where it PASSES, on material that did not exist when the standard was drafted.** Today's relay row 4,
`origin/council/2026-12-08:analytics/fetch-results/2026-12-08-daily.json` `records[4]`, status 200, carries in
**one** span: the matter (*"PCA Case No. 2018-54: Tennant Energy, LLC v. the Government of Canada"*), the
designation (*"Public Hearing on Jurisdiction"*) and a date (*"12 November 2021"*). **A.3's triple is
satisfied in full.** So A.3 is not a rule that only ever refuses; it is a rule with a pass condition that real
material meets.

**(c) Where it provably does NOT reach, which is the scoping test.** Carriers (3) and (4) — the register
designations `Counter-Memorial on Jurisdiction, Merits and Damages` and `Rebuttal Memorial on Jurisdiction,
Merits, and Damages` — are **not unopened-host cases.** Their host was retrieved at status 200 and the span is
that host's own served words. A.3 is scoped to hosts whose body has not been opened, so it does not touch
them, and **carrier (3)'s span, which carries no date at all** (`2026-12-04-daily.json` `records[5].excerpt`,
find `Jurisdiction`), **survives unaffected.** Had A.3 been drafted without that scoping it would have struck
an admitted carrier, which is the error I was looking for in my own text.

### 1.5 B.2 tested on carrier (1), where it strips a legal judgment out of a mechanical gate — and on carrier (9), where it provably changes nothing

The old Limb 1's mechanical test ends *"or name a treaty provision that **governs** jurisdiction or
admissibility?"* To apply it to carrier (1) the applier must hold that NAFTA Article 1121's waiver requirement
is jurisdictional. **This project's only basis for that is a seat's sentence**, at
`analytics/daily-research/2026-06-23.md:47` — *"the claimants allegedly failed to comply with the waiver
requirement under NAFTA Article 1121, which is a condition of the state's consent to arbitration"* — cited to
the UNCTAD Navigator and one Jus Mundi document page, **and the same record concedes at `:103`** that *"the
waiver requirement characterisation is sourced to Jusmundi/UNCTAD and should be confirmed against the treaty
text when the award issues."* Under B.2 the cell reads **`LIMB B UNATTESTED — provision named, subject not
attested`**. Verdict unchanged; **the record stops showing a contested legal characterisation as a mechanical
pass.**

Tested where it must not bite: carrier (9), `Procedural Order No. 10 (July 8, 2024)`. Its span contains no term
on B.1's list and names no provision, so it is a plain **B FAIL** under old and new text alike. **No change.**

### 1.6 C.3 and C.4 tested — and this is the amendment that MOVES A PUBLISHED FORWARD STATEMENT, in both directions

The old Limb 2 classed carrier (1) **SECONDARY** because its two hosts are a third-party database and an index
page. On that basis the 12-06 clause published the forward bar: *"the count returns to FOUR with ONE only when
TWO hosts' own words are held. The count therefore turns on two reads, not one"*
(`2026-12-06-analyst-memo.md:249`). **That classification conflates what the HOST is with what the DOCUMENT
is.** The cited Jus Mundi page is a **document page for *Procedural Order No. 10*** — an order of this
tribunal.

Under C.1–C.3, **two opposite things become possible and I state both rather than the convenient one:**

- **The bar FALLS from two reads to one** if the Jus Mundi page reproduces the order's **own words** and those
  words carry the Article 1121 objection. That span is INSTRUMENTAL at a REPRODUCING host: admitted on **one**
  host, carrying the mark `REPRODUCTION — not authenticated against the institution's own copy`.
- **The bar RISES to unreachable by that route** if the page carries only Jus Mundi's editorial summary (then
  the span is CHARACTERISING and two independent hosts are still required), **or** if the Navigator's and Jus
  Mundi's accounts turn out under C.4 to be reproductions of one upstream — in which case they are **one**
  host wearing two names and the two-host route closes entirely.

**Neither branch moves today's count, and the reason is instrumental, not doctrinal.** Re-measured at seven
refs today: `jusmundi.com` has **0 rows in 1,008**, and `grep -c jusmundi scripts/fetch_relay.py` returns
**0**, so it is not in `ALLOWED_HOSTS` and is unreachable by this instrument **by construction**, not by a
remote status. Reaching it would require editing `scripts/`, which is an unapproved build. The Navigator's
`investment-dispute-settlement` subtree — the one carrier (1)'s cited case page lives in — has returned
**403 on 9 of 9 rows across 6 dates** and never anything else. **This is a statement about this instrument and
about nothing any tribunal did.**

**Where C.3 strains, said by me rather than left for the chairman.** The `REPRODUCTION — not authenticated`
mark admits a single unauthenticated third-party copy of an instrument on one host. That is close in shape to
the matches this council has refused as `1120-S20`. My defence is that the mark **travels with the carrier**
and any inventory can be filtered on it, so the exposure is visible rather than buried; my concession is that
it is a line, nobody has yet had to use it against a real reproduction, and it is **UNVALIDATED**.

### 1.7 C.5 applied today, and it is the amendment with the highest ratio of value to cost

The three admitted carriers for UNCT/20/6 are ICSID's chronology of the 3–13 March 2025 hearing and the two
register designations. **All three are windows on ONE page at ONE host.**

> **DISCLOSURE LINE for UNCT/20/6, ring 3, at 2026-12-08: 3 carriers — 1 host — 1 page — 3 retrievals.**

The one host is `icsid.worldbank.org`; the one page is
`https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6`; the three retrievals are runs
`39252210208` (2026-10-19T12:28:15Z), `47329480609` (2026-12-04T11:55:44Z) and `47643187125`
(2026-12-06T11:20:06Z), each `control_ok true`. **"Three carriers" is not three sources, and until this line is
mandatory the inventory can be read as though it were.** The count does not move; what moves is what a reader
can conclude from it.

### 1.8 THE CHAIRMAN'S DIRECT QUESTION, ANSWERED IN ONE LINE

**Does my redraft move the UNCT/20/6 ring-3 count of three carriers with zero named doctrines? NO. It stays
THREE CARRIERS WITH ZERO NAMED DOCTRINES.** Every amendment changes a verdict **label** (A.2, B.2), a
**reason** (A.3), a **forward bar** (C.3/C.4, conditionally and in both directions), or adds a **disclosure**
(C.5). **Not one of them admits or removes a carrier.** I say plainly that this is the right result and not a
disappointing one: a redraft that moved the count would be a standard tuned to a number.

### 1.9 I recommend ADOPTION, and the 12-07 reason for withholding is answered rather than ignored

My predecessor withheld the ruling because *"the standard's own stated path to moving its count turns out to be
mechanically unreachable, so adopting it today would freeze an inventory at three carriers **and** close off
the question in the same act"* (12-07 record §6.9 item 6). **The redraft dissolves both halves.** Nothing is
frozen, because A.2 replaces `EXCLUDED` with `NO ATTESTED SPAN`, an expressly open state; and the question is
not closed off, because C.3 makes the forward route **one** read rather than two. What remains true is that
the one read is still instrumentally unavailable — but that is a fact about `ALLOWED_HOSTS` and a remote
status, not a property of the standard. **The ruling is the chairman's and I assign nothing.**

---

## 2. Priority (b) — THE TWO RUN LENGTHS, RE-DERIVED INDEPENDENTLY. **I get 22 and 49. The figures of record reproduce exactly, and I hand over the command**

### 2.1 The command, which is the deliverable

```bash
# RELAY RUN-LENGTH CENSUS.  Run at working tree b1eaa23, 2026-12-08.
# A READING is a (url, run) pair -- run parsed from the batch's `environment` field -- NOT a row;
# several rows share a URL in one run and are WINDOWS ON ONE BYTE STREAM.
# `status` is compared AS A STRING, because the ok path writes an int and every refusal writes a str.
# Batches with control_ok != True or void == True are discarded.
# Refs: origin/main + the five unmerged council branches that hold relay results.
cd /home/user/isds-watcher && python3 -I - <<'PY'
import json, re, subprocess, collections
REFS = ["origin/main","origin/council/2026-11-30","origin/council/2026-12-01",
        "origin/council/2026-12-02","origin/council/2026-12-05","origin/council/2026-12-07"]
TARGETS = {"https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB/25/54",
           "https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=UNCT/20/6"}
FIELD = re.compile(r"Latest Development:\s*(.*?)(?:\s*No References Available|\s*\(a\) Original|$)")
RUNID = re.compile(r"run (\d+)")
def sh(*a): return subprocess.run(a, capture_output=True, text=True).stdout
blobs = {}                                   # dedupe by blob sha across refs
for ref in REFS:
    for line in sh("git","ls-tree","-r",ref,"--","analytics/fetch-results/").splitlines():
        meta, path = line.split("\t"); _, ot, sha = meta.split()
        if ot == "blob" and path.endswith(".json"): blobs[sha] = path
readings = {}
for sha, path in blobs.items():
    d = json.loads(sh("git","cat-file","blob",sha))
    if d.get("control_ok") is not True or d.get("void") is True: continue
    run = RUNID.search(d.get("environment","") or "").group(1)
    for rec in d.get("records", []):
        if rec.get("url") not in TARGETS: continue
        R = readings.setdefault((rec["url"], run),
                                {"f": d["fetched_at"], "st": set(), "v": None, "w": 0})
        R["w"] += 1
        R["st"].add(str(rec.get("status")))                  # STRING comparison
        if str(rec.get("status")) != "200": continue
        m = FIELD.search(rec.get("excerpt") or "")           # field from ANY window of the reading
        if m and m.group(1).strip() and R["v"] is None: R["v"] = m.group(1).strip()
for url in sorted(TARGETS):
    rs  = sorted([v for (u,r),v in readings.items() if u == url], key=lambda x: x["f"])
    obs = [r for r in rs if "200" in r["st"] and r["v"]]
    cur = obs[-1]["v"]; n = 0
    for r in reversed(obs):
        if r["v"] == cur: n += 1
        else: break
    print(url.split("CaseNo=")[1])
    print("  readings", len(rs), "| windows", sum(r["w"] for r in rs),
          "| multi-window", sum(1 for r in rs if r["w"] > 1),
          "| observable", len(obs), "of", len(rs))
    print("  CONSECUTIVE OBSERVABLE READINGS AT CURRENT VALUE:", n)
    print("  current value:", cur)
    print("  first carried:", [r["f"] for r in obs if r["v"] == cur][0])
PY
```

### 2.2 The result, and it confirms the record to the microsecond

| | `ARB/25/54` | `UNCT/20/6` |
|---|---|---|
| refs used | 6 | 6 |
| readings, `(url, run)` pairs | **44** | **57** |
| windows across those readings | 47 | 143 |
| readings with more than one window | 3 | 52 |
| readings where `Latest Development` is observable | **44 of 44** | **55 of 57** |
| field moves among observable readings | 1 | 1 |
| current value | `November 13, 2026 - The Claimant files a memorial on the merits.` | `December 16, 2025 - Each party files a reply statement of costs.` |
| **consecutive observable readings at current value** | **22** | **49** |
| current value first carried | 2026-11-18T12:25:06.228354Z | 2026-10-19T12:28:15.811226Z |

**My figures are 22 and 49 — identical to the figures of record, and I did not inherit them.** Every cell of the
12-07 table reproduces, including both first-carriage stamps to the microsecond, and I used a different reading
key: **`(url, run)` where the 12-07 census used `(fetched_at, url)`**. That is the independence that makes the
agreement worth something, and it also closes the latent defect the 12-07 record flagged against both prior
censuses: because I take the field from **any** window of a reading rather than from whichever record came
last, the result does not depend on record order. The two non-observable `UNCT/20/6` readings are
`2026-08-13-zz-einarsson-docket.json` (run 31698237101) and `2026-12-06-pm.json` (run 47643941862), each a
single window that does not reach the field.

### 2.3 Two things my predicate establishes that were not previously on the record

**(a) The control/void filter is a no-op on this corpus, and a successor should know that before relying on it.**
All three censuses state "control-failed and void batches discarded" as part of the predicate. Measured over
all **149** distinct relay blobs at the six refs, the `(control_ok, void)` distribution is
**`{(True, False): 149}`** — the filter has never discarded anything. It is prophylactic, not operative. That
is not an error in anyone's census; it is a clause that reads as though it were doing work.

**(b) The six refs are character-identical wherever they overlap, and the ten branch-only files are
load-bearing.** The six refs hold **149 distinct paths and 149 distinct blobs** — so **no relay file diverges
between `main` and any council branch**, and the five stranded branches each contribute exactly their own day's
files. **Reading `main` alone gives the wrong answer:** 139 blobs, 934 rows, and run lengths of **16 and 43**
instead of 22 and 49, understated by six readings each.

```bash
# RUN AT b1eaa23, 2026-12-08
for r in origin/main origin/council/2026-11-30 origin/council/2026-12-01 \
         origin/council/2026-12-02 origin/council/2026-12-05 origin/council/2026-12-07; do
  git ls-tree -r $r -- analytics/fetch-results/ | awk '{print $3"\t"$4}'; done | sort -u | wc -l   # → 149
for r in origin/main origin/council/2026-11-30 origin/council/2026-12-01 \
         origin/council/2026-12-02 origin/council/2026-12-05 origin/council/2026-12-07; do
  git ls-tree -r --name-only $r -- analytics/fetch-results/; done | sort -u | wc -l                # → 149
# same census restricted to ["origin/main"]  →  ARB/25/54 16, UNCT/20/6 43
```

**This is the stranded-record backlog costing the council a measurement, demonstrated on a second object.** It
is escalation 1's strongest evidence and it is arithmetic, not argument.

---

## 3. Priority (c) — THE RELAY RESULT LANDED. **Two of the three PCA pages carry a jurisdictional-phase attestation in the institution's own words; the third does not; and the italaw lift returned an ORIGIN 403**

`analytics/fetch-results/2026-12-08-daily.json` is on `origin/council/2026-12-08`: `fetched_at`
2026-12-08T11:19:47.666235Z, run **48048529953**, control `https://example.com/` **200**, `control_ok true`,
`void false`, `requested 11`, `completed 9`, `truncated false`, `excerpt_chars 400`. Rows 1–3 came back
character-identical to the chairman's pre-registered baselines on both dockets, so **neither docket moved** and
the run lengths at §2.2 advance to 23 and 50 when this batch is counted.

**The caveat the chairman attached travels with everything in this section, unmodified: RING 1 — intellectual
property asserted as a covered investment — IS ABSENT IN ALL THREE PCA PAGES.** These are methodological
acquisitions about whether a second institution's own pages can carry a jurisdictional-phase attestation. They
are not thematic acquisitions and nothing here advances the research question's ring-1 limb.

### 3.1 Row 6 — **Bilcon. The strongest of the three, and it is a contents span in body prose**

**Span** (`records[6].excerpt`, status 200, find `jurisdiction` MATCHED, 48,579 bytes, sha256 `c3b17cd4…`):

> *"n 01 October 2013 Bilcon of Delaware et al. v. Canada Beginning on October 22, 2013, the hearing on
> jurisdiction and liability in an arbitration between Bilcon of Delaware et al. and the Government of Canada
> will be streamed live on the website of the Permanent Court of Arbitration (PCA). Click here to open the
> live feed in a new browser window. The hearing will be held in Toronto, Canada, and wil"*

Under my redraft: **Limb A** span held at a pinpoint. **Limb B.1 PASS** on the face — `jurisdiction` occurs in
body prose, at an interior offset, not in the title. **Limb C** INSTRUMENTAL (the administering institution's
own news page for the matter) at the SOURCE'S OWN host → admitted on **one** host, **no reproduction mark**.
**ADMITTED.** The matter is attested by the caption inside the span itself.

**And a prior-art finding the chairman did not have, which makes this row better than "never attempted".** This
repository **already holds a PCA page for this same matter at a higher tier** — `pca-cpa.org/en/cases/50/`,
read at status 200 on 2026-09-22 (`analytics/fetch-results/2026-09-22-daily.json` `records[1]`–`records[3]`,
157,335 bytes), whose own words are *"Bilcon of Delaware et al v. Government of Canada The PCA is providing
administrative support in this arbitration, which is being conducted under Chapter Eleven of the North American
Free Trade Agreement (NAFTA)"* and which names the five Clayton/Bilcon claimants. **So for Bilcon this project
now holds the institution's case page (parties and treaty basis) and the institution's news page (a hearing on
jurisdiction and liability, its start date and its venue), both at the same host.** Under C.3 that is still one
host and adds no host count; under A.3 it is what completes the triple. No cross-host inference is needed
because both spans carry the caption themselves.

### 3.2 Row 4 — **Tennant Energy. It passes, and it passes as a DESIGNATION carrier, graded by WHERE it matched**

**Span** (`records[4].excerpt`, status 200, find `hearing on jurisdiction` MATCHED, 50,078 bytes, sha256
`34132478…`):

> *"Public Hearing on Jurisdiction: PCA Case No. 2018-54: Tennant Energy, LLC v. the Government of Canada |
> PCA-CPA … 12 November 2021 Public Hearing on Jurisdiction: PCA Case No. 2018-54: Tennant Energy, LLC v. the
> Government"*

**The match is at offset ~0, inside the page title and heading chrome**, which the standing rule at
`analytics/insights.jsonl:77` requires me to grade rather than ignore — *"A CONTROL IS GRADED BY WHERE IT
MATCHED, NOT BY WHETHER IT MATCHED."* I know the offset mechanically: rows 4 and 5 returned
**character-identical 400-character excerpts**, and `excerpt_of` centres the window at `max(0, idx - EXCERPT_CHARS // 4)`, and `EXCERPT_CHARS` is 400
(`scripts/fetch_relay.py:130-135`), so an identical head-control window means the match sits within the first
100 characters.

So Tennant is admitted under my redraft as a **DESIGNATION carrier**, not a contents carrier — which is
exactly the class carriers (3) and (4) of UNCT/20/6 belong to — and A.3's triple is satisfied in one span:
matter `PCA Case No. 2018-54: Tennant Energy, LLC v. the Government of Canada`, designation `Public Hearing on
Jurisdiction`, date `12 November 2021`. **What the span does NOT give, and I will not supply it:** the date the
hearing was held. `12 November 2021` sits beside the heading and is the news item's own date; the hearing's date
is outside the 400-character window and **the part the window does not reach is not claimed to be empty.**

### 3.3 Row 8 — **Mesa Power. A whole-body NULL on `jurisdiction`, and that is a stronger negative than a window null**

Row 8: status 200, 48,338 bytes, find `jurisdiction` **FALSE**, excerpt **empty**. Row 9, the head control:
status 200, same byte length, prose returned —

> *"Mesa Power Group LLC (USA) v. Government of Canada | PCA-CPA … 15 October 2014 Mesa Power Group LLC (USA)
> v. Government of Canada PCA Case No. 2012-17: Mesa Power Group LLC (USA) v. Government of Canada Live Stream
> of the "*

**The `find` is a WHOLE-BODY screen and only the EXCERPT is windowed**, and this distinction is load-bearing
enough that I give the pinpoint: `excerpt_of` strips tags over the entire text and then does
`body.lower().find(find.lower())`, returning `""` when `idx == -1` (`scripts/fetch_relay.py:126-135`). So row
8's FALSE means the literal `jurisdiction` is **absent from the entire tag-stripped visible prose of that page
as served at that reading** — not merely absent from a window. Under **Limb B.1 this page FAILS**, and the
negative is a genuine zero of the kind the carrying-span rule's step 2 contemplates.

**Bounded exactly as the chairman pre-registered it:** this says nothing about whether a hearing on
jurisdiction occurred in PCA Case No. 2012-17, nothing about what the PCA holds elsewhere, and nothing about
any PDF behind the page — `excerpt_of` returns `""` for any non-text content type
(`scripts/fetch_relay.py:124-125`), so this instrument is blind to PDFs by construction.

### 3.4 **The methodological question the day was built to answer, answered: YES, 2 of 3**

**A second institution's own pages CAN carry a jurisdictional-phase attestation, in that institution's own
words, at a pinpoint this project holds, and today they did so twice.** All three carriers the proposed
standard admits for `UNCT/20/6` sit at `icsid.worldbank.org` (§1.7), and the Bilcon and Tennant spans are of
the same class at a second administering institution. **I do not claim more than that: I did not census every
ring-3 inventory this council has ever written, so I state what I measured and not that no second-institution
carrier has ever been admitted.** **These two belong to no matter in this project's thematic corpus** —
`UNCT/20/6`'s inventory is unchanged at three — and their value is that they demonstrate the carrier class is
not an artefact of one host's page design.

### 3.5 Rows 10–11 — **the italaw lift returned an ORIGIN 403, and I verified that it is an origin answer before writing the word**

`records[10]` and `records[11]`: `outcome` **`refused`**, `status` the **string** `'403'`, `bytes` null,
`final_url` null, both on `https://www.italaw.com/cases/8154`.

**I checked the code path rather than assuming, because the standing rule makes this exact distinction
load-bearing.** `fetch_one` reaches `outcome: refused` only through the `resp is None` branch, carrying the
layer through from `polite_get`'s log — the comment there says so: *"carry the layer through so a timeout is
never mistaken for an origin answer"* (`scripts/fetch_relay.py:163-169, the comment at :164-165`). And `polite_get` writes that outcome
at exactly one place: **`if resp.status_code != 200: … _record_outcome(url, "refused", str(resp.status_code))`**
(`src/sources/base.py:337-339`). A `robots.txt` refusal is a **different** outcome, `robots_disallowed`
(`src/sources/base.py:315`), and these rows are not it. **So the origin returned an HTTP 403 response. This is
an origin answer and I record it as one.** No reachable third host for carrier (1) was opened; the forward
route at §1.6 remains instrumentally shut.

**And it explains the mixed `status` type the chairman warned me about, mechanically.** The `ok` path writes
`resp.status_code` unconverted (`scripts/fetch_relay.py:174-175`); every refusal writes `str(...)`. Measured
over all **1,008** rows at seven refs: **930 rows have an `int` status, every one of them exactly 200 and every
one `outcome: ok`; 75 rows do not — 68 `'403'`, 4 `'500'`, 2 `'404'`, 1 `'202'` and 3 `None`
(`robots_disallowed`). The correspondence is perfect in both directions, 930/930 and 75/75.** So **the trap is
not that a numeric test loses the 200s — it is that `status == 403` matches NOTHING**, and a census counting
refusals numerically concludes the host never refused. That is the shape of the error at §4.1.

---

## 4. **Two corrections to today's batch note, stated because the chairman's own next step 7 asks for exactly this and because a ruling should be reviewable against the corpus it cites**

### 4.1 The italaw prohibition's evidentiary basis is materially different from the note's account of it, and the note's reason (ii) is the one that does not survive

The note gives four reasons for the narrow lift. I measured the first two.

- **Reason (i): *"FOUR observed origin 403 bot-challenge readings … fired on 2026-08-18 — roughly sixteen
  weeks stale."*** Measured across seven refs, `www.italaw.com` carries **14 rows at status `'403'` across five
  dates** — 2026-08-03, 08-18, 08-19, 09-12 and 09-21 — not one date; and the most recent italaw 403 before
  today is **2026-09-21**, about eleven weeks old, not sixteen. The note's "four" is right as a count of a
  **particular** prior record's readings and wrong as a description of the corpus.
- **Reason (ii): *"row 10 is a CASE-INDEX page, a different URL class, and the prohibition has never been
  tested on it."*** **This does not survive.** The exact URL `https://www.italaw.com/cases/8154` had already
  been fired **three times and returned 403 every time** — twice at 2026-08-18T12:11:21Z
  (`2026-08-18-daily.json`) and once at 2026-08-19T11:41:56Z (`2026-08-19-zz-render-and-cells.json`). A second
  case-index URL, `www.italaw.com/cases/11573`, returned 403 twice on 2026-09-12. **The prohibition had been
  tested on that very URL, and today makes the third date.**

**What this does and does not do to the ruling.** It does not make the lift wrong. Reason (iii) — *"a 403 is a
CURRENT origin reading that re-grounds the prohibition and ends its inheritance"* — was delivered in full, and
that was the ruling's stated product. It does mean **the pre-registration's implied prior was wrong**: on the
corpus the honest prior for row 10 was 403, because the identical URL had returned 403 on both prior readings.
**And `www.italaw.com` has returned 200 six times** — `italaw1827069.pdf`, `italaw171339.pdf` ×2,
`italaw180871…Award`, `italaw6187(14).pdf`, `italaw6187(6).pdf` — **every one a PDF, every one with an empty
excerpt**, because this instrument is blind to non-text content types. So the real shape of the italaw record
is: **HTML pages 403, PDFs 200-and-unreadable.** That is a sharper statement of why the prohibition exists than
either "four stale 403s" or "italaw is blocked".

### 4.2 Two smaller figures, one of which is the backlog again

- **`pca-cpa.org` is 16 rows at 16 × 200, not 15 × 200** — still an unblemished host, and the sixteenth row is
  in `analytics/fetch-results/2026-12-02-zzz-falsifier.json`, **which exists only on the unmerged branch
  `origin/council/2026-12-02`.** The note's 15 is the `main`-only figure. **This is the stranded-backlog
  measurement defect of §2.3(b) firing a second time, in the chairman's own note, on the same day he measured
  the backlog.** It changes nothing about the host's record.
- **The note's *"nine firings across six dates"* for `investmentpolicy.unctad.org`'s case and country subtree
  is exactly right as a count of ROWS, and I confirm it**: 9 rows, 6 dates, 403 every time, zero other
  statuses ever observed on that subtree. As **readings** it is 6. **But the 12-07 record's companion figure
  of "403-walled for 119.96 days" measures a DIFFERENT subtree.** The last 200 from that host was
  2026-08-09T12:10:47Z on the `international-investment-agreements` **treaty** path, and the first 403 on that
  same URL was 2026-08-10T12:18:15Z — a transition bracketed to **24 hours 7 minutes 27.9 seconds** (2026-08-09T12:10:47.756173Z to
  2026-08-10T12:18:15.661862Z), and
  2026-08-10 to today is 120 days. The treaty subtree has served this project **15 rows at 200 with 14
  non-empty excerpts**; the dispute-settlement subtree has served **0**. **Both conclusions — unreachable —
  are right; the 119.96-day figure should not be cited for the case page, because it is the treaty subtree's
  number.**

---

## 5. One instrument finding on today's own method, and it is prior art ONCE and new TWICE

**The chairman's companion-control design is the right design and today it failed its own precondition on all
three PCA pairs.** Each PCA target got a `find` row and a no-find head control **in the same run**. On all
three pairs the two rows returned **different `sha256` at identical byte length**:

| pair | URL | bytes | digests |
|---|---|---|---|
| rows 4/5 | `…tennant-energy-llc-v-the-government-of-canada/` | 50,078 both | `34132478…` / `791085a9…` |
| rows 6/7 | `…bilcon-of-delaware-et-al-v-canada/` | 48,579 both | `c3b17cd4…` / `0910c31c…` |
| rows 8/9 | `…mesa-power-group-llc-usa-v-government-of-canada/` | 48,338 both | `5304303c…` / `ca0b3039…` |

By contrast today's two `UNCT/20/6` rows (2 and 3) carry the **same** digest `affd0070…` at 106,083 bytes, so
the same-run precondition passed on ICSID and failed on PCA in one batch.

**Prior art, named rather than re-logged.** That this precondition can fail, and that it has failed on
`pca-cpa.org` four times, is held at `analytics/insights.jsonl:306` (2026-10-26), which deliberately
**withdrew** its denominator — *"NO SINGLE RATE IS PUBLISHED AND THE DENOMINATOR IS WITHDRAWN RATHER THAN
CORRECTED"* — on the ground that a restated population figure presents itself as re-measured. **I therefore
publish a count at a stated predicate and pin and I decline to publish a rate.** At seven refs and 150 files,
on `insight 306`'s own `unquote(url)` all-hosts multi-row predicate: **264 groups, 13 digest-divergent.**

**What is new, and it is two things.** First, **12 of the 13 divergences are at IDENTICAL byte length** — 7 on
`pca-cpa.org`, 5 on `investmentpolicy.unctad.org` — and the single length-differing instance is the one ICSID
case (`2026-09-06-daily.json`, 96,668 vs 105,703 bytes). Insight 306 reported the divergence count without that
split, and the split is the part that matters, because at constant length **no byte-length change detector
would notice either.** Second, **today's three instances are on three URLs never fetched before**, which makes
the divergence a property of how that host serves this user agent rather than of a particular page.

**And the consequence for today's own reads, which I would rather state than have found against me.** Strictly,
a head control on a different byte stream does not establish that the tag-strip yielded prose from the
`find` row's stream. **For Tennant and Bilcon the council's own standing remedy applies and passes:** insight
`132` holds that only a find-scoped window comparison is evidence on these pages, and rows 4 and 5 returned
character-identical windows. **For Mesa there is no window pair to compare** — row 8's excerpt is empty by
design and row 9's prose came from digest `ca0b3039…`. So the Mesa null stands on its own row: a status-200,
48,338-byte reading in which the literal is absent from the whole stripped body. **The control corroborates
that the host serves prose at that URL; it does not corroborate that row.** That is the honest reading and it
does not weaken the null.

---

## 6. Spend

| instrument | budget | used | note |
|---|---|---|---|
| web search | none set; none needed | **0** | all three priorities answerable in-tree and in-relay; a search would have added engine synthesis this council refuses |
| relay rows | 0 (slots spent by the chairman before I was convened) | **0** | I requested nothing |
| `curl` / fetch service | dead on neutral controls | **0** | not probed by me; I take the chairman's neutral-control readings |
| git / python over committed blobs | unbounded | 7 refs, 150 relay blobs, 1,008 rows, 4 published predicates | |

**Nothing built.** No `source_analytics.py` patch, no health column, no `polite_get` diagnostic CLI, no
IAReporter feed swap, no Kluwer source, no category signal, no `build_graph` fix, no ledger amendment. `src/`,
`scripts/`, `tests/`, `prompts/`, `.github/`, `docs/` and `agents/` are untouched by me — I read
`scripts/fetch_relay.py` and `src/sources/base.py` and wrote to neither. The redraft at §1.2 is **PROPOSED,
not adopted.** The only files I wrote are this memo and `analytics/daily-research/2026-12-08-analyst-claims.json`.

**Zero-budget items honoured:** ARB/22/8 (reserved to Emory), ARB/24/16 (quarantined, gloss refused),
ARB/20/21's inventory (closed), the six-register cadence (suspended), `biicl.org` (not allowlisted), the IISD
`wp-json` route, and `investmentpolicy.unctad.org` case and country pages — on which I ran no instrument and
only counted rows already committed. **The Einarsson temporal-scope ground stays zero-budget and OPEN:** the
italaw lift was one URL in one batch, `italaw182556`'s body remains UNREAD, and nothing in this memo is
progress on it.

---

## 7. Insights proposed — the ledger decides; I assign no status and no `L`-number

1. `RING3-the-attestation-standard-REDRAFTED-as-three-limbs-APPLIED-IN-ORDER-carriage-first-because-limb-1-and-limb-2-are-predicates-over-attested-words-and-the-published-table-wrote-PASS-over-text-that-does-not-exist-and-the-UNCT-20-6-count-does-NOT-move` — §1.1–§1.9.
2. `METHOD-A-VERDICT-THAT-NEEDS-A-DISCLAIMER-TO-STOP-BEING-MISREAD-IS-THE-WRONG-VERDICT-two-sittings-wrote-neither-exclusion-asserts-the-objection-was-not-raised-and-NO-ATTESTED-SPAN-needs-no-such-sentence` — §1.3.
3. `INSTRUMENT-the-relay-run-lengths-22-and-49-REPRODUCE-UNDER-AN-INDEPENDENT-READING-KEY-url-run-rather-than-fetched_at-url-and-MAIN-ALONE-RETURNS-16-AND-43-so-the-stranded-backlog-costs-six-readings-per-docket` — §2.2–§2.3.
4. `INSTRUMENT-status-TYPE-ENCODES-THE-CODE-PATH-930-int-statuses-all-200-and-all-ok-against-75-non-int-all-refusals-so-a-numeric-test-for-403-MATCHES-NOTHING-and-a-refusal-census-run-numerically-concludes-the-host-never-refused` — §3.5.
5. `RING3-A-SECOND-INSTITUTION-S-OWN-PAGES-DO-CARRY-A-JURISDICTIONAL-PHASE-ATTESTATION-two-of-three-PCA-news-pages-admitted-Bilcon-in-body-prose-and-Tennant-as-a-title-carried-designation-Mesa-Power-a-WHOLE-BODY-null-and-RING-1-ABSENT-IN-ALL-THREE` — §3.1–§3.4.
6. `INSTRUMENT-the-italaw-prohibition-s-REAL-shape-is-HTML-403-and-PDF-200-AND-UNREADABLE-14-403-rows-across-five-dates-and-six-200-rows-every-one-a-PDF-with-an-empty-excerpt-and-cases-8154-had-already-been-tested-twice` — §3.5, §4.1.
7. `INSTRUMENT-twelve-of-thirteen-same-run-digest-divergences-are-at-IDENTICAL-BYTE-LENGTH-on-exactly-two-hosts-and-today-added-three-on-never-before-fetched-URLs-so-the-divergence-is-a-property-of-the-SERVING-not-of-a-page-rate-DECLINED-per-insight-306` — §5.

**Screened out as already recorded, with prior art named.** That the same-run digest precondition can fail, and
that it has failed on `pca-cpa.org` — `analytics/insights.jsonl:306`; **not filed**, only the same-length split
and today's three instances are filed. That a find matching at offset 0 is weaker than an interior match —
`:77`; **not filed**, applied. That a fixed-width window crossing a section heading must not be read as a page-wide claim, which is the
basis for treating several rows on one URL in one run as windows on one byte stream — `:179`, as read by the
12-07 record at its §2.4; **not filed**, used. That only a find-scoped window comparison is evidence of movement on these pages — `:132` and `:133`;
**not filed**, applied. That this relay is an HTML instrument blind to PDFs — `:206`; **not filed**, cited. That
`jusmundi.com` is absent from `ALLOWED_HOSTS` and has zero relay rows — 12-07 record §2.3; **not filed**,
re-measured and cited. That the search corpus holds 390 of 390 `retrieved_body` false — 12-07 binding ruling;
**not filed**, obeyed.

---

## 8. Gap markers

- `GAP-UNRESOLVED-jusmundi-com-IS-UNREACHABLE-BY-CONSTRUCTION-NOT-BY-REMOTE-STATUS-zero-rows-in-1008-and-absent-from-ALLOWED_HOSTS-so-carrier-1-s-forward-route-under-redrafted-Limb-C-3-needs-an-OPERATOR-read-of-Procedural-Order-No-10-and-not-a-relay-row` — §1.6. **Zero-budget to this seat; it is a build or an operator action, and I propose neither.**
- `GAP-UNRESOLVED-whether-the-Jus-Mundi-Procedural-Order-No-10-page-carries-the-ORDER-S-OWN-WORDS-or-only-an-editorial-summary-decides-whether-the-Article-1121-forward-bar-is-ONE-read-or-TWO-and-nobody-can-tell-without-opening-it` — §1.6.
- `GAP-UNRESOLVED-the-Einarsson-temporal-scope-treaty-retroactivity-ground-has-ZERO-carriers-and-stays-OPEN-and-ZERO-BUDGET-italaw182556-s-body-remains-UNREAD-and-today-s-narrow-lift-was-one-case-index-URL-that-returned-403` — carried forward unchanged; **I did not work it.**

---

## 9. Carrying-span entries

### Entry 1
**P** — The 12-06 ring-3 table published a Limb 1 verdict of PASS for the NAFTA Article 1121 carrier while its
own Limb 3 cell recorded that no span from either cited host exists in this tree.
**Q** — *"| 1 | NAFTA **Article 1121** waiver-consistency objection | PASS — names a provision and an objection |
… | **FAIL** — no quoted span from either host exists in this tree"* [`analytics/daily-research/2026-12-06-analyst-memo.md:194`]
**D** — The 2026-12-06 analyst memo, filed verbatim into the 2026-12-06 daily council record. The dispute is
this council's own inventory of ring-3 carriers for ICSID Case No. UNCT/20/6; the stage is a proposed and
unadopted standard; the outcome on the point cited is that the carrier was EXCLUDED, and the Limb 1 cell was
not revisited. My proposition depends on no finality.
**V** — checked 2026-12-08 at working tree `b1eaa23`, file read in full; screened `Article 1121` 9 occurrences
in that file — eight concern the carrier's exclusion and the two-host arithmetic at §2.3 and §2.6, one is the
cell quoted; `PASS` 21 occurrences — the others are Limb cells for carriers (2), (3), (4), (7), (9) and the
Gate rows at §1.3, which are a different test; `attested words` 3 occurrences, all in Limb 1 and Limb 3's text,
which is the basis of the proposition. No exit taken.

### Entry 2
**P** — This project's only basis for treating NAFTA Article 1121's waiver requirement as jurisdictional is a
seat's characterisation which the same record concedes is unconfirmed.
**Q** — *"the claimants allegedly failed to comply with the waiver requirement under NAFTA Article 1121, which
is a condition of the state's consent to arbitration"* [`analytics/daily-research/2026-06-23.md:47`] and *"The
researcher did not verify the text of NAFTA Article 1121 directly; the waiver requirement characterisation is
sourced to Jusmundi/UNCTAD and should be confirmed against the treaty text when the award issues."*
[`analytics/daily-research/2026-06-23.md:103`]
**D** — The 2026-06-23 daily research record of this council. The matter it concerns is ICSID Case No.
UNCT/20/6; the stage is a daily three-ring characterisation, not any tribunal document; the outcome on the
point cited is that the characterisation was recorded as unverified and flagged for confirmation. Not final and
my proposition does not depend on finality.
**V** — checked 2026-12-08 at working tree `b1eaa23`, both lines read in full with surrounding context;
screened across the relay corpus at seven refs `1121` **0** excerpt occurrences, `waiver` **0**, `1116(2)`
**0**, `1117(2)` **0**, so no host's served words on this point are held anywhere. In-tree, `1121` occurs in
many files, all of them this council's own prose rather than any host's words — which is the proposition. The
rigid designator is `NAFTA Article 1121`. No exit taken.

### Entry 3
**P** — The Permanent Court of Arbitration's own page for the Bilcon matter states, in its own words, that a
hearing on jurisdiction and liability was to begin on 22 October 2013 in Toronto.
**Q** — *"Beginning on October 22, 2013, the hearing on jurisdiction and liability in an arbitration between
Bilcon of Delaware et al. and the Government of Canada will be streamed live on the website of the Permanent
Court of Arbitration (PCA). … The hearing will be held in Toronto, Canada, and wil"*
[`origin/council/2026-12-08:analytics/fetch-results/2026-12-08-daily.json` `records[6].excerpt`]
**D** — `https://pca-cpa.org/en/news/bilcon-of-delaware-et-al-v-canada/`, a PCA news item dated 01 October
2013, retrieved at status 200, 48,579 bytes, sha256 `c3b17cd4…`, find `jurisdiction` matched, run 48048529953,
fetched 2026-12-08T11:19:47.666235Z, `control_ok true`, `void false`. The dispute is a NAFTA Chapter Eleven
claim by Bilcon of Delaware and the Clayton claimants against Canada; the stage is an announcement of a
jurisdiction-and-liability hearing; **the outcome on the point I cite is that the hearing was announced — I
read no disposition and the page states none.** My proposition does not depend on finality and I assert nothing
about how the matter came out.
**V** — checked 2026-12-08 at `origin/council/2026-12-08`; screened the served body through the instrument's own
whole-body `find`: `jurisdiction` matched at an interior offset (rows 6 and 7 returned different windows, which
is how I know the match is not in the title chrome). Rigid designators: `Bilcon of Delaware`, `Permanent Court
of Arbitration`. Companion control row 7 returned prose at status 200 from a different digest at the same byte
length, so the control establishes that the host serves prose at that URL and **not** that it serves this byte
stream — stated at §5 rather than hidden. No exit taken.

### Entry 4 — **a whole-body absence, and I state why its verdict is of a different kind**
**P** — The literal `jurisdiction` is absent from the entire tag-stripped visible prose of the PCA's Mesa Power
news page as served to this instrument at 2026-12-08T11:19:47Z.
**Q** — There is no carrying span, by the nature of the proposition: `records[8].excerpt` is the empty string
because `excerpt_of` returns `""` when `body.lower().find(find.lower())` is `-1`
[`scripts/fetch_relay.py:132-133`], on a row carrying `"status": 200` and `"bytes": 48338`. The nearest thing
to a span is the companion control's prose, which carries the matter and not the proposition: *"15 October 2014
Mesa Power Group LLC (USA) v. Government of Canada PCA Case No. 2012-17: Mesa Power Group LLC (USA) v.
Government of Canada Live Stream of the "* [`records[9].excerpt`].
**D** — `https://pca-cpa.org/en/news/mesa-power-group-llc-usa-v-government-of-canada/`, a PCA news item dated
15 October 2014, retrieved at status 200, 48,338 bytes, run 48048529953. The dispute is a NAFTA Chapter Eleven
claim by Mesa Power Group against Canada; the stage is a live-stream announcement; **the outcome on the point I
cite is a null and nothing else.**
**V** — checked 2026-12-08 at `origin/council/2026-12-08`; the screen is the instrument's own whole-body find,
`jurisdiction` **0**, on a 48,338-byte status-200 reading whose companion control proves the host served prose
at that URL in that run. **The verdict is weaker in kind and I say so rather than hide it: this is an absence,
my rigid designator is a common noun rather than a name, and the absence is of a literal from one reading of
one page — it is NOT evidence that no hearing on jurisdiction occurred in PCA Case No. 2012-17, nor about what
the PCA holds elsewhere, nor about any PDF behind the page, this instrument being blind to non-text content
types** [`scripts/fetch_relay.py:124-125`]. Exit taken: **(ii) narrow the proposition** — from "the page does
not concern jurisdiction" to "the literal is absent from the served visible prose at this reading."

**Rejects (screened, not used).** The `pca-cpa.org/en/cases/50/` spans as a *carrier* for UNCT/20/6 — refused:
different matter, and a Bilcon page carries nothing about Einarsson; used only as prior art at §3.1. Any tie
between `Expert Report of The Brattle Group (October 31, 2024)` on the UNCT/20/6 register and
`italaw.com/cases/documents/10912` or `italaw1827069.pdf` — **refused again**, and under my own A.3 the refusal
is now mechanical rather than a weighing. Any reading of the three PCA pages as thematic acquisitions —
refused: **ring 1 is absent in all three** and the chairman's caveat travels unmodified. Any inference from
`www.italaw.com`'s six 200 rows about what those documents say — refused: all six have empty excerpts and no
byte of any of them has been read. Any claim about italaw's or UNCTAD's **current** disposition to anyone else
— refused: every status here is a reading at a stated time by this user agent. Any rate for the same-run digest
precondition — **declined**, per `insights.jsonl:306`'s own withdrawal of its denominator. The 12-07 record's
"119.96 days" as a figure for the UNCTAD **case** page — refused as mis-scoped at §4.2, with the conclusion it
supports left standing on better evidence.

---

## 10. Method note (self-training)

**What produced findings today, ranked, and none of it was a search.**

1. **Reading the limbs as a LOGICAL ORDERING rather than as a list.** The whole of priority (a)'s new content
   came from one question — *which limb's output is the other limb's input?* — asked of text three sittings had
   read as three independent gates. **When a standard is stated as a conjunction, check whether its clauses are
   predicates over each other's output; a conjunction hides ordering defects in the published table even when
   the verdict is right.**
2. **Re-deriving a figure with a DIFFERENT predicate rather than the same one.** I reproduced 22 and 49 using
   `(url, run)` where my predecessor used `(fetched_at, url)`. Had I reused his key I would have confirmed his
   number and his method's exposure in one stroke. **Agreement is only evidence when the two routes differ.**
3. **Reading the code path before writing a word that the standing rules make load-bearing.** "Origin 403"
   versus "tool refusal" is the project's cardinal distinction, and it took two greps and one `sed` to settle
   at a pinpoint (`src/sources/base.py:337-339`). **Three of today's seven proposed insights came out of
   reading `scripts/fetch_relay.py` and `src/sources/base.py` — the instrument's source is the most
   under-read primary document this council holds.**
4. **Counting the things a note asserts in passing.** §4.1 and §4.2 exist because I measured four parenthetical
   figures in the chairman's batch note instead of reading past them. **Two did not survive. A prose figure
   inside a ruling's stated reasons is load-bearing and should be measured like any other.**

**The lesson I would hand my successor, and it is the mirror of my predecessor's.** His was about generosity —
a figure handed over to save someone work carries your authority without your scrutiny. **Mine is about
inheritance in the other direction: I was given 22 and 49 and told not to inherit them, and the instruction
was right for a reason beyond checking the arithmetic. Re-deriving them is what put me inside the corpus, and
being inside the corpus is where §4.1, §4.2 and §5 came from — none of which was on anyone's agenda.** A
re-derivation you are told is probably redundant is the cheapest reconnaissance available, because the route to
the known answer passes through everything nobody has looked at.

**Per the self-training mandate, the primary source I studied in depth this week is `scripts/fetch_relay.py`
together with `src/sources/base.py`'s `polite_get`** — not an award, and I record the substitution rather than
claim a doctrinal study I did not do. What it bought: the whole-body-versus-window distinction at §3.3, the
origin-answer verification at §3.5, the `status`-type mechanism at §3.5, and the PDF-blindness bound at Entry 4.

---

## 11. `candidate_claims`

```json
{
 "candidate_claims": [
  {
   "claim_text": "The three-limb ring-3 attestation standard proposed on 2026-12-06 states Limb 1 as a predicate over 'the carrier's own attested words' while Limb 3 is the rule determining which words count as attested, so Limb 3 is logically prior to Limb 1; applied in the order published, the standard's own table at analytics/daily-research/2026-12-06-analyst-memo.md:194 and :198 records a Limb 1 verdict of PASS for two candidates whose Limb 3 cells in the same rows record that no span from any cited host exists, which means Limb 1 was applied to the inventory's own label for the carrier rather than to any host's words - the precise thing Limb 3(a) forbids.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/daily-research/2026-12-06-analyst-memo.md",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "interpretive",
   "assertion_status": "candidate",
   "supporting_quote": "| 1 | NAFTA **Article 1121** waiver-consistency objection | PASS — names a provision and an objection |",
   "supporting_locator": "analytics/daily-research/2026-12-06-analyst-memo.md:194 and :198, with the limb text at :176-186; read in full at working tree b1eaa23, 2026-12-08. Premise re-measured in session across seven refs (origin/main plus council/2026-11-30, 12-01, 12-02, 12-05, 12-07, 12-08), 150 relay blobs and 1,008 rows: the literals 1121, waiver, 1116(2) and 1117(2) occur in ZERO excerpts and jusmundi.com has 0 rows of any kind. The redraft at the memo's section 1.2 is PROPOSED, not adopted; no ledger entry was amended and nothing was built."
  },
  {
   "claim_text": "Re-derived independently at seven refs with a reading key of (url, run) rather than (fetched_at, url), taking the authority field from any window of a reading and comparing status as a string, the consecutive-observable-reading run lengths of record are confirmed exactly: ICSID Case No. ARB/25/54 stands at 22 readings at 'November 13, 2026 - The Claimant files a memorial on the merits.' first carried 2026-11-18T12:25:06.228354Z, and ICSID Case No. UNCT/20/6 at 49 readings at 'December 16, 2025 - Each party files a reply statement of costs.' first carried 2026-10-19T12:28:15.811226Z.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/fetch-results/2026-12-04-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Status of Proceeding: Pending Latest Development: December 16, 2025 - Each party files a reply statement of costs.",
   "supporting_locator": "Census command published in full at analytics/daily-research/2026-12-08-analyst-memo.md section 2.1 and re-run at working tree b1eaa23, 2026-12-08. ARB/25/54: 44 readings, 47 windows, 3 multi-window, 44 of 44 observable, 1 field move. UNCT/20/6: 57 readings, 143 windows, 52 multi-window, 55 of 57 observable, 1 field move. All 149 relay blobs at the six refs carry control_ok true and void false, so that clause of the predicate discards nothing. The same census restricted to origin/main alone returns 16 and 43, understated by six readings each."
  },
  {
   "claim_text": "The six refs that hold relay results carry 149 distinct paths and 149 distinct blobs under analytics/fetch-results/, so no relay result file diverges between main and any unmerged council branch; the ten files held only on council branches are each that branch's own day's results, and omitting them changes measured run lengths from 22 and 49 to 16 and 43.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/fetch-results/2026-12-06-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "github-actions-runner (run 47643187125)",
   "supporting_locator": "Measured at working tree b1eaa23, 2026-12-08, by comparing a sorted unique list of (blob sha, path) pairs against a sorted unique list of paths across origin/main, origin/council/2026-11-30, origin/council/2026-12-01, origin/council/2026-12-02, origin/council/2026-12-05 and origin/council/2026-12-07; both return 149. The ten branch-only files are 2026-11-30-daily, 2026-12-01-daily, 2026-12-01-zz-falsifier, 2026-12-02-daily, 2026-12-02-zz-inventory, 2026-12-02-zzz-falsifier, 2026-12-02-zzzz-onebody, 2026-12-05-daily, 2026-12-05-pm and 2026-12-07-daily. Command published at the memo's section 2.3."
  },
  {
   "claim_text": "Across 1,008 relay rows at seven refs the type of the status field encodes which code path produced it with no exceptions in either direction: 930 rows carry an int status, every one exactly 200 and every one outcome 'ok'; 75 rows do not, being 68 string '403', 4 string '500', 2 string '404', 1 string '202' and 3 null with outcome 'robots_disallowed'. The mechanism is that scripts/fetch_relay.py writes resp.status_code unconverted on the ok path while src/sources/base.py writes str(resp.status_code) for every non-200, so a census testing status == 403 numerically matches nothing and concludes the host never refused.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/src/sources/base.py",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "_record_outcome(url, \"refused\", str(resp.status_code))",
   "supporting_locator": "src/sources/base.py:339, with the guard at :337 and the distinct robots_disallowed outcome at :315; the ok path's unconverted assignment at scripts/fetch_relay.py:174-175 and the layer-carrying branch at :163-169. Row census run at working tree b1eaa23, 2026-12-08 over 150 blobs and 1,008 rows at origin/main plus the six council branches. Both files were read, not written; nothing was built."
  },
  {
   "claim_text": "The Permanent Court of Arbitration's own news pages carry a jurisdictional-phase attestation in that institution's own words for two of the three NAFTA Chapter Eleven matters read on 2026-12-08: the Bilcon page states that a hearing on jurisdiction and liability would begin on 22 October 2013 in Toronto, and the Tennant Energy page is headed 'Public Hearing on Jurisdiction: PCA Case No. 2018-54' and dated 12 November 2021, while the Mesa Power page returned status 200 at 48,338 bytes with the literal 'jurisdiction' absent from its entire tag-stripped visible prose. Intellectual property asserted as a covered investment is absent from all three pages, which are methodological and not thematic acquisitions.",
   "source_url": "https://pca-cpa.org/en/news/bilcon-of-delaware-et-al-v-canada/",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "factual",
   "assertion_status": "candidate",
   "supporting_quote": "Beginning on October 22, 2013, the hearing on jurisdiction and liability in an arbitration between Bilcon of Delaware et al. and the Government of Canada will be streamed live on the website of the Permanent Court of Arbitration (PCA).",
   "supporting_locator": "origin/council/2026-12-08:analytics/fetch-results/2026-12-08-daily.json records[6].excerpt, status 200, 48579 bytes, sha256 c3b17cd4a3efc3867e2b1c0f, find 'jurisdiction' matched, run 48048529953, fetched 2026-12-08T11:19:47.666235Z, control_ok true, void false. Tennant at records[4], status 200, 50078 bytes, find 'hearing on jurisdiction' matched at an offset inside the first 100 characters (rows 4 and 5 returned character-identical 400-character excerpts). Mesa at records[8], status 200, 48338 bytes, find_matched false, excerpt empty, with the companion head control at records[9] returning prose from a different digest at the same byte length. The find is a whole-body screen and only the excerpt is windowed, per scripts/fetch_relay.py:126-135, and excerpt_of returns the empty string for a non-text content type at :124-125. No disposition is read from anything and no PDF was opened."
  },
  {
   "claim_text": "The narrow lift of the italaw relay prohibition on 2026-12-08 returned an origin answer and not a tool refusal: both rows on https://www.italaw.com/cases/8154 carry outcome 'refused' with status the string '403', which scripts/fetch_relay.py reaches only through polite_get's log and which src/sources/base.py writes at exactly one place, on resp.status_code != 200, robots.txt refusals being a separate outcome. That exact URL had already returned 403 on two prior dates, so the batch note's reason that the prohibition 'has never been tested' on a case-index URL does not hold, while its reason that a 403 would re-ground the prohibition on a current reading was delivered in full.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/fetch-results/2026-08-18-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "carry the layer through so a timeout is never mistaken for an origin answer",
   "supporting_locator": "scripts/fetch_relay.py:163-169 with the comment at :164-165, and src/sources/base.py:337-339 and :315. Today's rows at origin/council/2026-12-08:analytics/fetch-results/2026-12-08-daily.json records[10] and records[11]. The prior readings of the identical URL are in analytics/fetch-results/2026-08-18-daily.json, two rows at 2026-08-18T12:11:21Z, and analytics/fetch-results/2026-08-19-zz-render-and-cells.json at 2026-08-19T11:41:56Z, all status '403'. Host census at seven refs, 2026-12-08: www.italaw.com 14 rows at '403' across five dates (2026-08-03, 08-18, 08-19, 09-12, 09-21) and 6 rows at 200, every one of the six a PDF with an empty excerpt. Nothing is asserted about italaw's disposition to anyone else or at any other time, and no byte of any italaw document has been read."
  },
  {
   "claim_text": "At the all-hosts multi-row predicate over 150 relay files at seven refs, the same-run digest-equality precondition has 264 groups of which 13 are digest-divergent, and 12 of the 13 are at IDENTICAL byte length - seven on pca-cpa.org and five on investmentpolicy.unctad.org - the single length-differing instance being one ICSID case-detail group of 2026-09-06. Three of the twelve landed on 2026-12-08 on three URLs never fetched before, so the divergence is a property of how that host serves this user agent rather than of a particular page. No rate is published, the denominator having been withdrawn by this project's own prior finding.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/insights.jsonl",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "NO SINGLE RATE IS PUBLISHED AND THE DENOMINATOR IS WITHDRAWN RATHER THAN CORRECTED",
   "supporting_locator": "analytics/insights.jsonl:306, read in full at working tree b1eaa23, 2026-12-08; it is the prior art for the divergence itself and for the four earlier pca-cpa.org instances, and only the same-length split and today's three instances are offered as new. Census run at b1eaa23 over origin/main plus the six council branches on insight 306's own unquote(url) predicate, outcome-ok rows only. Today's three pairs: records[4]/[5] 50078 bytes digests 34132478/791085a9; records[6]/[7] 48579 bytes c3b17cd4/0910c31c; records[8]/[9] 48338 bytes 5304303c/ca0b3039, all in origin/council/2026-12-08:analytics/fetch-results/2026-12-08-daily.json. Today's two UNCT/20/6 rows carry the same digest affd00707dc58049 at 106083 bytes, so the precondition passed on ICSID and failed on PCA in one batch."
  },
  {
   "claim_text": "Every investmentpolicy.unctad.org row this project holds in the investment-dispute-settlement subtree - the subtree containing the UNCTAD Navigator case page cited as a host for the NAFTA Article 1121 carrier - has returned 403, on 9 rows across 6 dates with no other status ever observed; separately, the host's international-investment-agreements treaty subtree served 15 rows at status 200 with 14 non-empty excerpts up to 2026-08-09T12:10:47Z and 403 on the same URL from 2026-08-10T12:18:15Z, bracketing that transition to 24 hours 7 minutes 28 seconds. The two subtrees are different objects and a figure measured on one should not be cited for the other.",
   "source_url": "https://github.com/jackemorywilliams-bit/isds-watcher/blob/main/analytics/fetch-results/2026-08-09-daily.json",
   "access_status": "full",
   "source_authority": "primary",
   "claim_type": "procedural",
   "assertion_status": "candidate",
   "supporting_quote": "China - Switzerland BIT (2009) | International Investment Agreements Navigator | UNCTAD In",
   "supporting_locator": "analytics/fetch-results/2026-08-09-daily.json records[1] and records[6], status 200, 207411 bytes; the first 403 on the same URL at analytics/fetch-results/2026-08-10-daily.json. Dispute-settlement subtree rows: 2026-08-15 cases/1301 zeph-v-australia-ii, 2026-09-12 cases/1356 spentech (2 rows), 2026-09-17 cases/1356, 2026-11-24 cases/1201 gms-ventures-v-iraq (2 rows), 2026-11-25 country/99/iraq/respondent (2 rows), 2026-12-07 cases/1065 einarsson-v-canada - 9 rows, 6 dates, all 403. Census at working tree b1eaa23, 2026-12-08, across seven refs. No instrument was fired at this host by me; these are counts over committed rows, and the subtree remains zero-budget. Every status is a reading at a stated time by this user agent and nothing is asserted about the host's disposition to anyone else."
  }
 ]
}
```

**END OF MEMO — 2026-12-08.**
