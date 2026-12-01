# HANDOFF — operating the ISDS watcher

- **Repository:** https://github.com/jackemorywilliams-bit/isds-watcher
- **Website (GitHub Pages):** https://jackemorywilliams-bit.github.io/isds-watcher/
- **Digest format:** an annotated bibliography (citation + descriptive-and-evaluative
  annotation + a verbatim notable line + matched rings), emailed and archived per run.
- **Recipient:** `jackemorywilliams@icloud.com` (single; `ximena.s.benavides@gmail.com`
  is commented out in `src/config.py` and can be restored).
- **Threshold:** 40. **Default classifier:** Claude Haiku (`MODEL_PROVIDER=claude`).

> [!warning] A RECORD THAT IS NOT ON `main` NEVER REACHED EMORY — recorded 2026-12-01
> `.github/workflows/vault-log.yml` emails the archivist's session records, and its
> `actions/checkout@v4` step takes no `ref`, so it reads the **default branch**. A record sitting on
> an unmerged pull request is therefore invisible to the emailer as well as to `main`: it cannot be
> mailed until it is merged, and nobody learns it needs merging because it was not mailed.
> **This happened.** The 2026-11-28 sitting's record sat on **PR #365** for three days with no
> `analytics/vault-sessions/.sent/2026-11-28` marker, while `main` went on carrying a
> characterisation that record had already withdrawn. **If you are looking for an archivist record
> and it is not under `analytics/vault-sessions/`, check the open pull requests before concluding
> the sitting did not happen.** Thread **D38**.

**Currency anchor.** *Audited against `20e018b9`; paths: `.github/workflows/`, `src/config.py`,
`scripts/`, `.claude/agents/`.* **Re-anchored 2026-12-01 by the archivist on a measurement, not a
stamp:** `git log a015ff2a..20e018b9 -- .github/workflows/ src/config.py scripts/
.claude/agents/` returns **no commit** across the **95**-commit window, so nothing this file
declares has moved since 2026-11-25 and the content is true as written. **The 2026-11-28
amendment to the `fetch-relay` callout below reached this file only on 2026-12-01**, because the
sitting that wrote it could not merge — see the callout immediately below and
`agents/Workflow Threads.md` **D38**. **Previously re-anchored 2026-11-25 by the archivist on a
measurement, not a stamp:** `git log 1ca3e196..a015ff2a -- .github/workflows/ src/config.py scripts/
.claude/agents/` returns **no commit** across the 67-commit window, so nothing this file declares
has moved and the content is true as written. **One behaviour of a declared workflow is newly
documented below** — `fetch-relay`'s write-back can silently discard a batch — which is a fact
about the workflow, not a change to it. **Previously re-anchored 2026-11-22 on a measurement, not a
stamp:** `git log bc55080..HEAD -- .github/workflows/ src/config.py scripts/ .claude/agents/`
returns **no commit**, and neither does the same query from `7834fe2` across the full
`f272ce32..1ca3e196` window of **284** commits, so nothing this file declares has moved since
2026-10-22 and the content is true as written. **Previously re-anchored 2026-11-19 on a
measurement, not a stamp:** `git log 7834fe2..HEAD -- .github/workflows/ src/config.py scripts/ .claude/agents/`
returns **no commit** across the window's **566**, so nothing this file declares has moved since
2026-10-22 and the content is true as written. **Previously re-anchored 2026-10-22 on the same
test:** `git log f7e4bf5..HEAD -- .github/workflows/ src/config.py scripts/ .claude/agents/`
returns **no commit** across the window's 53, so nothing this file declares has moved since
2026-10-19 and the content is true as written. The 2026-10-19 re-anchoring applied the same test
over `7f10729..f7e4bf5` and likewise returned **no commit**, so the content
below was true as written then too. The anchor advances because it was re-audited, not because a session
ran. Added 2026-10-10 by the archivist. This file had **no** anchor
of its own until that date, so staleness in it was a judgement call rather than a query — the
one thing the snapshot-anchor convention exists to prevent. Note the honest limit: this anchor
is **not machine-checked**, because `scripts/check_currency.py`'s `TRACKED` map covers five
notes and `HANDOFF.md` is not among them (`HANDOFF` returns 0 occurrences in that script at
this head). Adding it there is a `scripts/` edit and therefore not the archivist's; escalated
in `analytics/vault-sessions/2026-10-10.md`.

## What runs, when
- **scholar-intake** — daily 06:30 UTC (`.github/workflows/scholar-intake.yml`): reads the Scholar alert mailbox, queues new papers for Monday's classification, commits `state/deferred.json` + `analytics/scholar-intake/<date>.json` `[skip ci]`. Added 2026-09-08 because only the weekly run read that mailbox and a Tuesday alert waited six days.
- **daily-update** — `0 12,15,18 * * *` plus a `0 21 * * *` fallback
  (`.github/workflows/daily-update.yml`): emails the day's chairman + researcher meeting record
  once it exists, de-duplicating through a marker committed to
  `analytics/daily-research/.sent/<DATE>`. SMTP only, no model API. It runs several times a day
  deliberately — the routine finishes at an unpredictable hour and commits with `[skip ci]`, which
  GitHub honours by SKIPPING workflows, so the `on: push` trigger does **not** fire on the
  routine's own commit and the cron is the real delivery path. The 21:00 run escalates with an
  ALERT subject if the day's record never landed.
- **vault-log** — daily `0 16 * * *` (`.github/workflows/vault-log.yml`): emails the Obsidian
  archivist's session record from `analytics/vault-sessions/<DATE>.md`, marker at
  `analytics/vault-sessions/.sent/<DATE>`. Scheduled after the archivist's 15:00 window, and for
  the same `[skip ci]` reason as daily-update it is a cron rather than a push trigger. **This is
  the channel by which an archivist session reaches you at all**, so a silent failure here looks
  exactly like a session that found nothing. As of 2026-10-19 it is healthy: 25 dated records under
  `analytics/vault-sessions/` and 25 markers, with no unsent dated record.
- **heartbeat** — daily `0 22 * * *` (`.github/workflows/heartbeat.yml`): a dead-man's switch for
  the daily meeting. If the newest `analytics/daily-research/*.md` is older than ~36h, or none
  exists, it emails an ALERT. The workflow states its own limit in terms: the alert travels over
  the **same SMTP path** as the thing it watches, so if SMTP is down the alert is lost with it. It
  also re-checks branch protection daily (see below).
- GitHub Actions workflow `.github/workflows/weekly.yml`, cron `0 13 * * 1` (Mondays 13:00 UTC),
  plus manual `workflow_dispatch`. Concurrency group `isds-watcher` prevents overlap.
- `.github/workflows/human-review.yml` (the operator's Monday review packet) fires at
  `30 16 * * 1` — deliberately AFTER the weekly council so the packet's roundtable
  section can read the council's committed record. The section is sourced from
  `state/council_log.json` (never a side-channel directory); a session whose chairman
  minutes failed renders a loud MISSING banner, and a missing/stale weekly entry flags
  the pipeline itself. Guarded by `tests/test_monday_packet.py`, including a test that
  fails if the two crons are ever put back within two hours of each other.
- The job: fail-fast on missing secrets → install deps → `python -m src.main --since 7d` →
  rebuild the website → commit `state/`, `digests/`, `docs/`, and `briefs/` back as
  `github-actions[bot]`.
- Each run sends **two emails**: the **Thematic Watch digest** (annotated bibliography,
  unchanged) and the interpretive **ISDS Research Brief** produced by the research council
  (chairman → analyst+web search → deterministic integrity gate → editor). See `COUNCIL.md`.
  The brief needs the Anthropic provider (web search is an Anthropic server tool); disable
  with `RESEARCH_BRIEF_ENABLED=0`. Model ids come from the single config location
  `src/models.py` (chairman `claude-opus-5`; heavy `claude-opus-5`; utility
  `claude-opus-4-8`; digest classifier id `claude-haiku-4-5-20251001`, defined in
  `src/models.py` and imported by `src/classify.py`); `RESEARCH_MODEL` remains an explicit
  operator override for every stage, and any requested-vs-actual runtime fallback is
  appended to this file automatically. Issues land in `briefs/<date>.html`; the full council deliberation is
  preserved at `briefs/<date>-memo.md`. Continuity: each issue's open threads persist in
  `state/research_log.json` and feed the next week's chairman.

**What this section covers, stated so the next reader knows its edges — added 2026-10-19 by the
archivist.** `.github/workflows/` holds **15** workflows. The **6** that run on a schedule are all
listed above: `scholar-intake`, `daily-update`, `vault-log`, `heartbeat`, `weekly` and
`human-review`. **Three of those six — `daily-update`, `vault-log` and `heartbeat` — were absent
from this section until today, and `vault-log` appeared nowhere in this file at all**, which meant
the operator's handbook did not name the job that delivers the archivist's own session record. The
remaining **9** are event-driven, not scheduled, and are described where they are relevant rather
than here: `aggregate` and `send-digest` (`workflow_dispatch` only), `claims-consistency`,
`model-consistency`, `pipeline-guards`, `reanchor` and `site-sync` (on `push` and/or
`pull_request`), `fetch-relay` (`push`), `lit-review` (`pull_request`). Verified by reading every
`on:` block at `f7e4bf5`; the schedules above are quoted from the `cron:` lines themselves.

> [!warning] `fetch-relay` CAN THROW AWAY A RUN IT HAS ALREADY COMPLETED — recorded 2026-11-25, **counts and characterisation corrected 2026-11-28 (read the amendment at the end of this callout before quoting any figure in it)**
> **This is the only one of the event-driven workflows above with a known data-losing failure
> mode, and the handbook should say so.** `.github/workflows/fetch-relay.yml:59-60` is one
> `git pull --rebase --autostash` followed by one `git push`, with **no retry and no loop**. If any
> other job pushes to `main` between that rebase and that push, the push fails with
> `cannot lock ref 'refs/heads/main'`, the runner is reclaimed, and the fetched batch is **gone
> with no trace, no alert and no entry in `analytics/fetch-results/`**.
>
> **Counted across the workflow's whole history on 2026-11-25: 234 runs, 226 success, 7 failure,
> 1 cancelled — and all seven failures are on `main`** (runs 19, 51, 78, 132, 199, 210, 234). Four
> occurred in the first 198 runs; **three in the last 36**. The most recent is run **234**
> (2026-11-25T12:04:27Z), whose commit `cb54546` — 1 file changed, 5 insertions(+), 5 deletions(-)
> under `analytics/fetch-results/` — no longer exists anywhere (`git cat-file -t cb54546` returns
> `fatal: Not a valid object name`). It lost to `e126f5fb`, *"chore: daily-update sent marker"*,
> pushed at 12:04:57 +0000; run **210** lost to the same commit class on 2026-11-11.
>
> **Practical consequence for whoever reads this file:** if a daily relay batch is ever missing
> from `analytics/fetch-results/`, **the first hypothesis is a lost push race, not a fetch
> failure** — the council's own adopted diagnostic rule
> (`analytics/daily-research/2026-11-05.md:924`). The cause was established at source by the
> council on 2026-11-05 (`:845-860`), and `.github/workflows/fetch-relay.yml` has been edited
> exactly once in its existence (`fe02f395`, 2026-08-03). **ACTION — Emory or the systems
> designer: a retry loop on that push.** Thread **D37** in `agents/Workflow Threads.md`.
>
> ---
>
> **AMENDED 2026-11-28 — the defect is real and unfixed, two more runs failed today, and the *data loss* above is withdrawn as unmeasured.** The paragraphs above are left as the dated 2026-11-25 reading; where they conflict with this amendment, the amendment is current.
>
> - **Counts.** **244 runs — 234 success, 9 failure, 1 cancelled.** The new failures are `46140988958` (2026-11-28T11:40:30Z) and `46142260211` (11:57:02Z).
> - **“All failures are on `main`” is false.** `46140988958` failed on **`council/2026-11-28`** — the first non-`main` failure in the workflow's history. Any concurrent writer to the ref being pushed to will cause this, including the council pushing to its own branch.
> - **A second refusal string.** `46142260211` failed with `! [rejected] HEAD -> main (fetch first)`, not `cannot lock ref`. **If you are grepping for this defect, grep for both.**
> - **No research content has been lost in any of the three instances examined.** Run 234's own log reads `fetch-relay: 2026-11-25-daily.json -> ok; 3/5 completed` and the file at HEAD, from the *successful* run `45603239549`, records `"requested": 5, "completed": 3` — the same three rows; `cb54546`'s 5 insertions / 5 deletions were its own `fetched_at` and `environment`. Today's `main` failure was a re-fire of a complete batch (`2/2 completed`). Today's council-branch failure did hold a real 54-line payload, which reached `main` three minutes later as `3fa4d09f` via the next run — not via any retry.
> - **So the practical consequence for whoever reads this file changes.** A relay batch missing from `analytics/fetch-results/` is still **first** suspected to be a lost push race — that diagnostic rule stands. But a *failed* `fetch-relay` run is **not** by itself evidence that data was lost: read the run's `fetch-relay: … N/M completed` line and compare it with the result file at HEAD before saying anything was. One `gh run view` settles it. Rule **17** in `agents/obsidian-archivist.md`.

## Website stays in sync with source (guardrail)
The website (`docs/`) is generated from source (`METHODOLOGY.md`, the digest folders, the
site templates) by `scripts/build_site.py`. To stop the site drifting from source — which
recurred because `build_site` stamps each page with a wall-clock footer, masking real
drift — `.github/workflows/site-sync.yml` enforces it both ways: a **PR gate**
(`scripts/check_site_sync.py`, which rebuilds and fails on any change other than the build
stamp) and a **push-to-main auto-sync** that rebuilds and commits `docs/` whenever a source
edit lands directly on main. So editing `METHODOLOGY.md` (or any site source) updates the
website automatically; no manual rebuild needed. Locally: `python scripts/check_site_sync.py`.

## Branch protection (main)
Applied 2026-07-27 after the council found main fully unprotected (force-pushable and
deletable — able to silently rewrite the append-only research record): force pushes and
deletion are blocked for everyone including admins, with NO pull-request or status-check
requirement — deliberately, because daily-update, site-sync, weekly, and the Max routine
all push directly to main (GitHub's one-click default would have broken them all). The
heartbeat workflow re-checks `.protected` daily and emails a BRANCH PROTECTION ALERT if
it ever reads false again.

## Secrets / variables (set on the repo)
Secrets: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, and `ANTHROPIC_API_KEY`
**or** `GEMINI_API_KEY`. Variable: `MODEL_PROVIDER` (`claude` is the live default; `gemini`
is a supported alternate). The available Gemini key had no free-tier quota, which is why
Claude (~$1/mo) runs live.

**Incident 2026-09-07 — the classifier was dead for five weekly executions across three weekly dates (2026-08-24 ×2, 08-31, 09-07 ×2), before the 09-07 23:25 UTC execution that carried the fix — see `analytics/incidents/2026-08-classifier-outage.md` (08-24 → 09-07).**
The anthropic 1.x SDK removed `temperature` from `Messages.create()`; `requirements.txt`
had no ceiling, the runner installed 1.4.0, and every classify call raised `TypeError`
while every run still reported success ("DEGRADED: 24 of N could not be classified" sat
in each summary, unread). Eight candidates were abandoned after three attempts that were
all the instrument's own failure. Fixed by: a signature-aware kwarg builder in
`src/classify.py`, tested against the *installed* SDK in pipeline-guards;
`anthropic>=0.40,<2`; a one-call **provider canary** before any fetch (retried for API
errors, never for contract errors) — when it fails, no model call is made, no item is
charged an attempt (`state/deferred.json` records `uncharged_runs`), and the weekly
workflow's **provider gate** fails the run *after* state is committed so the failure
alert fires; and `scripts/requeue_abandoned.py`, which returned the eight to the queue.
`analytics/requeued_candidates.jsonl` is the record of that; `abandoned_candidates.jsonl`
is append-only and keeps its lines.

```bash
gh secret set SMTP_HOST --body "smtp.gmail.com"
gh secret set SMTP_PORT --body "465"
gh secret set SMTP_USER --body "you@gmail.com"
gh secret set SMTP_PASS --body "your16charapppassword"
gh secret set ANTHROPIC_API_KEY --body "sk-ant-..."   # or GEMINI_API_KEY AIza...
gh variable set MODEL_PROVIDER --body "claude"         # default; or gemini
```

## Trigger / observe
```bash
gh workflow run weekly.yml
gh run list --workflow=weekly.yml --limit 1
gh run watch
gh run view --log-failed      # if it fails
```

## Recipients
Hard-coded in `src/config.py`: one recipient, `jackemorywilliams@icloud.com`.
`ximena.s.benavides@gmail.com` is commented out in that file — uncomment it to resume
sending to both. Edit that list and push to change recipients.

## If no email arrives
1. **Check spam/junk** on first send (new sender).
2. Confirm the run was green and the logs show `email: sent ...`. If they show
   `email: missing secrets` → a secret is empty. If `email: send failed (...534...)` →
   the Gmail App Password is wrong/expired or 2FA isn't enabled on that account.
3. A green run **always sends an email**, even a quiet week: a week with nothing above the
   relevance floor (25) sends a one-sentence "no thematically relevant developments this
   week — N candidates screened" note. So an empty inbox usually means a delivery/secret
   issue, not "nothing matched". (The very first run sends only a one-time baseline note
   while it indexes existing items.)
4. Re-run manually with `gh workflow run weekly.yml`.

## Tuning the theme / threshold
- **Threshold** lives in `fingerprint.yaml` (`threshold: 40`, lowered from an initial 60 to
  broaden recall) and is read by `src/config.py`. Raise it if the digest is noisy; lower it
  if real cases are being missed. Digest size is a hybrid (see `src/config.py`): every match
  at/above threshold with no cap, a minimum of six filled from the closest near-misses but
  only down to `RELEVANCE_FLOOR=25`, so a quiet week may carry only 0–3 items.
  **Two flags currently override that description, and both are ON by default** — read them
  as a pair, because neither can disable the other (`src/config.py:59-62`):
  `FILL_FLOOR_SUSPENDED` (since 2026-08-08) stops items scoring 25–39 from surfacing at all;
  `VALIDATION_STATUS_ONLY` (since 2026-08-09, `src/config.py:73-74`) then holds **every**
  item-level entry **including items at or above 40**, plus the Research Brief, and sends a
  single status note carrying the count of what it held. **So the sentence above describes
  the machinery, not what the instrument publishes today: today it publishes no items at
  all.** Set `VALIDATION_STATUS_ONLY=0` to publish items again — that is the validation
  decision, not a runtime convenience. Divergence tracked at `agents/Claim Map.md` **C16**.
- **Vocabulary / weights**: edit `fingerprint.yaml` rings (within-ring weights should sum to
  100). `tests/test_pipeline.py::test_scorer_matches_fingerprint_examples` guards the bands —
  update the `few_shot_examples` if you change the model and re-run `pytest`.
- **LLM prompt**: `prompts/classifier.txt` (few-shot examples + strict-JSON contract). The
  pipeline substitutes `{{TITLE}} {{SOURCE}} {{URL}} {{TEXT}}`.

## Sources — current reality (from the build-time scout)

**Count, measured 2026-08-22 at `c4f6825`:** `src/sources.all_sources()` returns **10**
instances — `iisd_itn`, `google_alerts`, `gmail_scholar`, `italaw`, `icsid`,
`iareporter_headlines`, `unctad_isds`, `pca_press`, `bing_news`, `gdelt`. The table below
inherits the original build-time scout's scope and so covers eight of them; `google_alerts`
(operator's own subscribed feeds, polled as RSS) and `gmail_scholar` (credential-gated Scholar
alerts to a designated mailbox) are documented at `METHODOLOGY.md:33` rather than here. Since 2026-09-08 `gmail_scholar` is also read every morning by the `scholar-intake` workflow, which queues new papers for the weekly run and records the newest alert's date; a zero-item weekly run is probed and says when the last alert arrived. Said
plainly because the heading claims "current reality" and a reader should not have to infer
which ten the ten are.

| Source | Status |
|--------|--------|
| `iisd_itn` | RSS walled by a Cloudflare bot-challenge (HTTP 403, observed 2026-08-29, after 9 zero runs); the fetcher now falls back to the `/itn/` homepage listing (200, headline-level) and is archive-recoverable on a full wall. A zero is now either QUIET or NOT-READ, never a silent fetcher mismatch. |
| `italaw` | HTML homepage "Newly Posted" feed. The origin has served a Cloudflare managed challenge (403, `Cf-Mitigated: challenge`) on every path for non-browser clients since ~2026-07; we never evade anti-bot. **As of 2026-08-17 a 403 no longer goes dark: the pipeline's archive-recovery guard** (`src/source_recovery.py`, spec `italaw`), which captures italaw case pages within days. The guard reads recently-captured case snapshots via the public CDX index (verified live: 18 case pages in one run), keys each candidate to the real italaw URL, and lets seen-state dedup re-crawls; `body_final` metadata tells `enrich` to keep the snapshot body rather than 403 on a re-fetch. This lags live italaw by the Archive's capture latency and is disclosed as such; it auto-reverts to the live parser the moment the origin stops challenging us. Because the source now returns items, the zero-streak guard no longer flags it and no `SOURCE ACCESS FAILURE` line reaches the email. |
| `icsid` | Case DB is JS-only; falls back to `/news-events` announcements. A zero-item run is probed: QUIET (page live, newest release dated) or NOT-READ — never the generic fetcher-mismatch alarm (added 2026-09-08 after a false DEGRADED on three same-day runs). |
| `iareporter_headlines` | Homepage **headlines only** (paywalled — no body fetch). |
| `unctad_isds` | Worked from the build host; may 403 from some IPs (robots disallows ClaudeBot, not our UA). Returns `[]` + log on a block, and the pipeline's **archive-recovery guard** (`src/source_recovery.py`, spec `unctad_isds`) then reads the same case pages from the Internet Archive — so a 403 self-heals instead of going dark. Reverts to live automatically when the origin is reachable. |
| `bing_news` | Keyword news search via Bing RSS (robots-permitted, live-verified 2026-07-29). Replaced the retired `google_news_rss`. **As of `44550ca` (2026-08-17) it carries 12 queries, not 8** — the intent of the three retired Google Alerts queries (treaty shopping; IP as covered investment; promise doctrine) plus an italaw-outage backstop query moved into this lane. Counted from `src/sources/bing_news.py:23` (`len(QUERIES) == 12`), not from the commit message. |
| `pca_press` | Low priority; degrades to `[]` if unreachable. |
| `gdelt` | **Added `44550ca` (2026-08-17)**, `src/sources/gdelt.py`. GDELT DOC 2.0 — free and keyless, one combined OR query per run because the API rate-limits shared IPs. Title-level items, enriched downstream like the ICSID/PCA listings; health-tracked with its own probe (JSON = live, rate-limit text = NOT-READ). Four hermetic tests in `tests/test_gdelt.py`. |

## Design guarantees
- `state/seen.json` bootstraps to `{"sources": {}}` if missing; corrupt state is treated as empty.
- Per-source and per-item failures are logged and skipped — the run always finishes and writes a digest.
- `classify_item` never raises: provider error → keyword fallback; parse error → one retry → score 0.

## Local debugging
```bash
source .venv/bin/activate
python -m src.main --dry-run --since 400d --no-email --verbose     # wide window, offline
python -m src.main --dry-run --since 7d --no-email --limit-sources iisd_itn,italaw
```
Generated digests land in `digests/<YYYY-MM-DD>.html` — open in a browser to preview the email.

<!-- graph:auto start -->
Map: [[00 - Project Map]]
<!-- graph:auto end -->

## Verification ledger & vault graph (July 2026)

- **Ledger:** `analytics/verification_ledger.jsonl` is an append-only event log; state is
  derived by replay. Only you can change a claim's status:
  `python scripts/verify.py list --status unverified` · `python scripts/verify.py mark
  <claim_id> --verified|--rejected --note "..."` · `python scripts/verify.py status`.
  Paywalled/blocked claims are labeled "forward to professor" — never self-verify those.
  Operator convention (2026-07-27): a claim the operator verifies in chat, or whose
  source the operator supplies verbatim (one-pagers, pasted primary text, a freely
  fetchable primary PDF checked by exact substring), is marked by the assistant on the
  operator's behalf with a provenance note; only genuinely operator-only or
  professor-only sources go back as action items, always with live URLs.
- **Seeded claim_ids awaiting your CLI mark** (created as candidates only; your in-chat
  review of 2026-07-18 is logged in HUMAN_REVIEW.md, but the ledger needs your `mark`):
  `721ffab48baf0098ca77…` (USTR 2026 Special 301 characterisation — you verified this),
  `5c25faf36673d6f3d789…` (China–Germany BIT "trade and business secrets" — partial; treaty
  text still with the professor), `7dd2f272f130f859d1d2…` (Hela Schwarz jurisdictional
  dismissal — still open). Run `python scripts/verify.py list` for the full ids.
- **Vault graph:** `python scripts/build_graph.py --dry-run` to preview, then without the
  flag to apply. Hubs live in `moc/`; `.obsidian/` stays untracked/gitignored.
- **One-pagers:** canonical copies in `working/one-pagers/`; the Desktop copies titled
  "(MACHINE-WRITTEN DRAFT)" are exports of those canonicals. The WalterWrites style pass
  did NOT run (runtime permission denial); to apply it manually, paste a canonical into
  the WalterWrites humanizer with quotes/case names/¶ pinpoints protected, then diff
  against the canonical before using — quotes must remain exact substrings.

## Model runtime assignments (requested)

- chairman: `claude-opus-5` · analyst: `claude-opus-5` (**operator directive 2026-08-03**, the
  Fable 5 credit balance being exhausted — `939deaa`. The 2026-07-29 directive, "the researcher
  gets the most advanced model", set `HEAVY_MODEL = "claude-fable-5"` at `4f8f981`; attaching the
  Opus 5 id to that date is the blanket-replacement error the vault records as a standing trap)
  · one-pager drafting: `claude-opus-4-8` ·
  utility (integrity helper, editor, graph classifier): `claude-opus-4-8` · digest
  classifier: unchanged `claude-haiku-4-5-20251001` (id defined in `src/models.py` as
  `DIGEST_CLASSIFIER_MODEL` and imported at `src/classify.py:58`; `src/classify.py` itself
  is outside the change manifest, which is why the *assignment* is "unchanged", but the id
  is not a second config location). ~~Any runtime fallback appends a REQUESTED vs ACTUAL line
  below automatically (`src/models.py record_fallback`).~~ **Struck 2026-08-16 as false.** It
  describes a mechanism that exists but has never run on any council path:
  `record_fallback()`'s only caller is `src/research_brief.py:161`, and no REQUESTED-vs-ACTUAL
  line has ever been appended here. The sentence read as a guarantee that a discrepancy would
  surface itself, which is part of why four separate self-reports of one went unrecorded in this
  file. This session's one-pager drafting ran on Opus 4.8 subagents as assigned; the
  orchestrating session itself runs on `claude-opus-5` (requested and actual).

### Model runtime fallbacks — recorded by hand, 2026-08-16

Written by the archivist, **not** by `record_fallback()`, and labelled so nobody mistakes it for
machine output. The heading is the one `src/models.py:18` directs runtime discrepancies to, so
the facts are filed where the code says to look for them.

| Date | Seat | REQUESTED | ACTUAL | Source |
|---|---|---|---|---|
| 2026-08-12 | integrity-officer | `claude-opus-4-8` | `claude-opus-5` | `analytics/daily-research/2026-08-12.md:750` |
| 2026-08-14 | integrity-officer | `claude-opus-4-8` | `claude-opus-5` | `analytics/daily-research/2026-08-14.md:576` |
| 2026-08-15 | integrity-officer | `claude-opus-4-8` | `claude-opus-5` | `analytics/daily-research/2026-08-15.md:693` |
| 2026-08-16 | integrity-officer | `claude-opus-4-8` | `claude-opus-5` | `analytics/daily-research/2026-08-16.md:731` |
| 2026-08-16 | obsidian-archivist | `claude-opus-4-8` | `claude-opus-5` | session runtime: `session_context.model`, `last_served_model` |
| 2026-08-15 | research-analyst | `claude-opus-5` | `claude-opus-5` | `analytics/daily-research/2026-08-15.md:497` — no discrepancy |
| 2026-08-16 | research-analyst | `claude-opus-5` | `claude-opus-5` | `analytics/daily-research/2026-08-16.md:456` — no discrepancy |
| 2026-08-22 | obsidian-archivist | `claude-opus-4-8` | `claude-opus-5` | session runtime: `session_context.model`, `last_served_model` |
| 2026-08-23 | integrity-officer | `claude-opus-4-8` | `claude-opus-5` | `analytics/daily-research/2026-08-23.md:723` |
| 2026-08-24 | research-analyst | `claude-opus-5` | `claude-opus-5` | `analytics/daily-research/2026-08-24.md:195` — no discrepancy |
| 2026-08-25 | integrity-officer | `claude-opus-4-8` | `claude-opus-5` | `analytics/daily-research/2026-08-25.md:791` |
| 2026-08-25 | obsidian-archivist | `claude-opus-4-8` | `claude-opus-5` | session runtime: `session_context.model`, `last_served_model` |

Every seat reporting a discrepancy is one documented as **Claude Opus 4.8**; every seat
documented as **Claude Opus 5** reports REQUESTED = ACTUAL. That is consistent with the cause
being the `model: opus` tier alias resolving to the platform's current Opus, and not with any
per-seat misconfiguration. Three 4.8-documented seats — `systems-researcher`, `editor`,
`analytics-officer` — have not been convened in this window and are unobserved. See
[[Workflow Threads]] **D6**.

**Extended 2026-08-25, and the pattern has not broken in thirteen days.** Eleven observations
now, across three seats. Every 4.8-documented seat that has been convened reports the gap;
every 5-documented seat reports agreement; not one counter-example. **This table is maintained
by hand and will stop growing the day this seat stops writing it** — `record_fallback()`, the
function `src/models.py:18` directs runtime substitutions to, still has exactly one caller
(`src/research_brief.py:161`), which no council seat enters. The table is evidence, not
instrumentation, and should not be read as the latter.

## Currency anchors (guardrail)
**Re-anchoring (2026-09-08).** `.github/workflows/reanchor.yml` moves each tracked note's `Audited against` sha in a notes-only `[skip ci]` commit. It runs on every same-repo PR and, since 2026-09-08, on every push to `main` — a PR opened by the cron with the repo token (the daily council PRs) never fires pull_request workflows, so its merge used to leave main's currency job red until the next human PR happened to re-anchor it.

**Ordered behind the mover (2026-09-10).** The `currency` job no longer lives in `pipeline-guards.yml`. It is now a second job inside `.github/workflows/reanchor.yml`, declaring `needs: reanchor`, so it cannot start until the re-anchor has landed. Before this, the two workflows fired on the same push with no ordering between them and the guard read the anchors while the mover was still computing the commit that fixes them — which is the whole explanation of the red-then-green flicker on every council merge. Its gate is `if: always() && (needs.reanchor.result == 'success' || needs.reanchor.result == 'skipped')`: `always()` is what lets it run when `reanchor` is *skipped*, which is what happens on a fork PR whose read-only token cannot push, and the result test is what stops it running when `reanchor` *failed*, where the anchors are in an unknown state. It checks out the head branch **by name** at `fetch-depth: 0` rather than the pull-request merge ref, because that merge ref was computed when the event fired and does not contain the `[skip ci]` commit `reanchor` just pushed; on the fork path, where that branch does not exist in this repository, the ref falls back to checkout's own default. The guard itself is untouched — same `scripts/check_currency.py`, same four predicates, same check-run name `currency`.

**What the ordering costs, stated because it is a real fail-open.** GitHub reports a job skipped by its own `if:` as **Success**, and `currency` is skipped by design whenever `reanchor` does not succeed. So a *failed* re-anchor now leaves a green `currency`, where the old independent job would have run and could have gone red. Nothing is armed by this today: checked 2026-09-10 during integrity review, `gh api repos/:owner/:repo/branches/main/protection` returns no `required_status_checks` and rulesets is `[]`, consistent with the deliberate no-status-check decision recorded under "Branch protection" above. **But if either check is ever made required on `main`, `reanchor` must be made required ALONGSIDE `currency`, never `currency` alone** — required alone, it is fail-open on exactly the path where the anchors are least trustworthy. There is nothing to *re-pin*: required status checks key on the check name, and the job id is `currency` in both the old and the new location with no `name:` override, so any existing pin keeps resolving without action.

**Two things for a session.** A red `currency` is now a real finding rather than the known false alarm, so do not wait it out and do not hand-write an anchor. And the old workaround — re-running `pipeline-guards.yml` on the branch to clear it — no longer applies, because the job is not in that workflow. The replacement is `gh workflow run reanchor.yml --ref <branch>`, and it is **not the same kind of action**: the old re-run was read-only, whereas this one **writes** — it runs `scripts/reanchor.py` and pushes a `[skip ci]` re-anchor commit to your branch. Expect a new commit, and `git pull` before you continue.

## Checkpoint — 2026-08-08 master-prompt repair session (uncommitted, branch fix/restore-council-label)

> **Superseded as a statement of current state — read the 2026-08-09 checkpoint below first.**
> This section is kept as the dated record of what 2026-08-08 completed and measured. Its
> figures are that day's: **the suite stands at 564 passed / 5 xfailed as of 2026-08-09, not
> 414**, `check_currency` is now fully green (9 claims, 0 failed) rather than carrying 5 stale
> anchors, and the comment-reply package described below as "finalized" had five audit
> contradictions still open, all of which were closed on 2026-08-09. Nothing here is rewritten;
> the corrections live in the newer section.

Completed and tested: Phase 0 telemetry + Phase 1 seen-state + Workstream H fill-floor
suspension (414 tests green, 32 new; all guards green except check_currency's 5 known
stale anchors and check_site_sync, which correctly reports docs/ vs HEAD until this
session is committed). Telefónica double-publication root cause fixed
(research-brief exception discarded seen-state; regression test in place). Comment-reply
package audited and finalized (working/benavides-comment-replies-2026-08-08.md); canonical
memos parity-verified; Vanda CFC opinions retrieved into seeds/ and the kim-memo gap
closed on verified spans. Desktop deliverables: revised methodology, reply packet, final
Claude Chat prompt (hashes verified). Archive corrections: 9 dated appends. METHODOLOGY
§VI.B correction + §IX addition; README zero-cost corrected.

Vault reconciled the same day — record at `analytics/vault-sessions/2026-08-08.md`; open work
by thread and owner at `agents/Workflow Threads.md` (B5–B8, C11–C14). **One item this
checkpoint does not carry, and it is the largest:** suspending the fill changed the behaviour
in code and left **eight** files stating the old rule, including `METHODOLOGY.md:49` —
eighteen lines above the §IX addition that suspends it — and the public homepage. The numbers
did not move, so no existing guard catches it. The full list with owners is
`agents/Claim Map.md` **C15**, and it wants one coordinated change set rather than six
separate edits. *(2026-08-09: five of the eight are now repaired and three remain — and the
same day's second gate made four of the five stale again in the opposite direction. See
**C16**.)*

*(A mid-day 2026-08-09 line stood here reporting D/E done at 449 tests with F and G still to
come, and Emory's CI wiring still outstanding. All three have since been overtaken; it is
replaced by the checkpoint below rather than left to be read as current.)*

## Checkpoint — 2026-08-16 archivist session (`main` @ `d997c32`, clean tree)

**Nothing in the runtime changed in this window.** `git log 8ea2ee1..HEAD -- .claude/agents/
prompts/ src/models.py METHODOLOGY.md README.md scripts/site_templates/
views/isds-workflow-3d/workflow.json` returns **no commit**. The 44 commits since the last
checkpoint are the 2026-08-14/15/16 council sessions and fetch-relay chores. Every figure in the
2026-08-13 checkpoint below therefore still stands as measured; nothing was re-measured here that
did not need to be.

**Read the "Model runtime fallbacks" section above before trusting any model statement in this
file.** Five seats are documented as Claude Opus 4.8 and none is pinned to it by any file in the
repository — `model: opus` selects a tier, not a version. Two seats have now observed
`claude-opus-5` serving against a 4.8 note. `scripts/check_models.py` exits 0 over twelve cards
and is correct to: it compares declarations, and cannot see a runtime. **That the guard is green
is not evidence the models are right.**

**Clone hygiene, because it changed an answer.** The container's clone arrived shallow (201
commits). On the shallow object set, `git log -- analytics/verification_ledger.jsonl` reported
the ledger's last-touching commit as `cf7d99b` (2026-08-05); after `git fetch --unshallow` (621
commits) the true answer is `8891c21` (2026-07-27) — nineteen days earlier. The shallow read made
the ledger look **more** current than it is. Unshallow before any history or ancestry query.

**Not re-run this session:** the test suite, `scripts/check_site_sync.py` (rebuilds `docs/` in
place — see **B9**), and `scripts/build_graph.py` in write mode (whole-vault, still 3 of 27
planned files outside archivist merge authority — see **C12**).

## Checkpoint — 2026-08-13 archivist session (`main` @ `8ea2ee1`, clean tree)

**The 2026-08-08/09 work below is no longer uncommitted.** It was integrated to `main` on
2026-08-11 (`667772c` runtime/tests, `bffe79a` documentation/vault, `60f2a5b` site rebuild,
`9a6f3e8` currency fix). The two checkpoints below are kept as dated records of what those
sessions measured; their branch labels are historical, not current.

**Suite, measured in a clean clone: 562 passed, 1 failed, 3 skipped, 5 xfailed.** The failure is
**environmental, not a regression**: `tests/test_one_pagers.py:73` asserts that every one-pager's
source PDF exists under `seeds/`, which `.gitignore:2` excludes as private source material.
`scripts/check_sources.py` fails the same way (5 failures, by design — it fails closed rather
than skipping). Both pass on Emory's machine, where `seeds/` is populated. **CI never runs the
full suite** — `.github/workflows/pipeline-guards.yml` invokes named test files only — so every
"N passed" figure in this repository is a reading from one machine and should be read as one.

Guards re-run this date, all exit 0: `check_models` (12 cards), `check_lock`,
`check_headline_lane`, `check_claims`, `check_seen_integrity`, `check_telemetry_privacy`, and
`node tools/isds-workflow-3d/validate.mjs` (30 cards / 9 chips / 44 edges, manifest v2.2, SVG
fresh). **`check_currency` reports 3 of 9 claims stale**: `STATE_OF_THE_ANSWER.md` (2 commits),
`agents/Claim Map.md` (3), `agents/Workflow Threads.md` (34 — refreshed by this session).
`check_site_sync.py` was **not** run; per **B9** it rebuilds in place and is a write.

**NEEDS EMORY — seventeen of your own ledger marks never reached `main`, and the vault said they
had.** `analytics/verification_ledger.jsonl` on `main` is blob `f3dbbf6`, last written
2026-07-27 by `8891c21`. `origin/chore/operator-marks-2026-07-27` holds 40 claims / 38 marks
against `main`'s 37 / **21**. The 2026-08-11 change-log line claiming the merge carried them is
retracted — `git show --stat 0a67756 -- analytics/verification_ledger.jsonl` is empty. Three
claims are absent outright and read `unverified` to `src/integrity_gate.py`: *Hela Schwarz v.
China*, UNCITRAL WG III's 53rd session, and the Svea Court of Appeal annulment in *Okuashvili v.
Georgia*. The ledger is operator-owned; no agent has touched it. See [[Workflow Threads]] **F1**.

## Checkpoint — 2026-08-09 audit-response session (uncommitted, branch fix/restore-council-label)

**Suite: 564 passed, 5 xfailed.** All guards green, re-run this date: `check_currency`
(9 currency claims across 5 notes, 0 failed — the STATE_OF_THE_ANSWER anchor closed the last
failure), `check_lock` (reports the empty set as the designed state, exit 0),
`check_headline_lane` (no lane output on disk yet, exit 0), `check_models`, `check_claims`,
and `node tools/isds-workflow-3d/validate.mjs` (30 cards / 9 chips / 44 edges).
**One guard is not safe to run** — see the warning below.

Completed and tested this session:

- **Independent-audit correction round.** The previous session's "live e2e" verification is
  relabelled as what it was, a **fixture-backed simulation**; `STATE_OF_THE_ANSWER.md` gained
  the currency anchor it had never carried.
- **VALIDATION_STATUS_ONLY** (`src/config.py:73-74`, default ON) — the second and stronger
  publication gate. Holds **all** item publication *including items at or above 40*, and the
  Research Brief; the status note reports the held count; the fill flag cannot bypass it and
  neither flag can disable the other.
- **STATE_MODEL_V2 is real code, not prose** — `src/rings.py` + shadow derivation on every
  cycle. The semantic V2 path is built end to end (`src/classify_v2.py`,
  `prompts/classifier_v2.txt`), but `V2_SHADOW_CALLS` defaults **off**, so every default-run
  verdict is labelled `lexical_only`; `replace` is refused; verdicts carry `claims_source`
  provenance; `guard_demoted` fires on every V1 ring claim because V1 supplies no spans.
- **7-vs-4 outcomes resolved losslessly** — seven logical states → four operational outcomes
  plus metadata; enumeration **21,504**; rationale at
  `analytics/state-space-resolution-2026-08-09.md`. Tail provider failures are now counted;
  they were under-counted by the size of the tail.
- **Workstream F** — `src/triage.py` + `prompts/triage.txt`, `TRIAGE_ENABLED` off by default,
  deterministic sort, provider-absence recorded rather than misreported, adversarial tests.
  **Design (c) tail audit is a config stub only** (`TAIL_AUDIT_N = 0`), expressly
  unimplemented.
- **Workstream G** — `src/headline_lane.py`, a closed grammar with **three** location-keyed
  limitation clauses rather than one (a retrieved-body comparator may not claim paywall);
  `scripts/check_headline_lane.py` enforces byte-identity; the public-label mapping no longer
  calls an accessible-body item a library lead.
- **CI** — `.github/workflows/pipeline-guards.yml` wires telemetry-privacy, seen-integrity,
  headline-lane, lock and currency (currency in its own job with `fetch-depth: 0`), each with
  its planted-violation tests. `scripts/check_lock.py` written. **[2026-09-11: the `currency` job moved to `.github/workflows/reanchor.yml` behind `needs: reanchor`, PR #160]**
- **Comment-package parity round** — five audit contradictions closed. **H&H v. Egypt closed by
  retrieval:** Decision on Jurisdiction (`ita1012.pdf`) and Award Rule 48(4) excerpts
  (`italaw7979.pdf`) now in `seeds/`, 21 spans verified; the retrieval **corrected two claims**
  (causal-link scope narrowed to the corruption claim; the sector attribution deleted, not
  re-attributed) and the dead `italaw.com/cases/542` URL was replaced. "Structural" became "a
  deliberate scope boundary"; Item 6 balancing narrowed; disclosure categorical qualified;
  Part 5 items 5/13/15 updated. **The full Award is unpublished — Rule 48(4) excerpts only,
  recorded as a permanent scope limit, not a gap slug.**
- **Walter round 2** — 3 passages, none adopted: 1 exempt by construction (sentinel chain),
  2 rejected at the gate (content dropped + meaning flip; sentinel destroyed). Canonical stands.
- **METHODOLOGY §IX** updated to 21,504, the three off-by-default capabilities, and the CI
  wiring.

> ⚠ **`scripts/check_site_sync.py` is not safe to run as a read-only check.** It rebuilds
> `docs/` **in place** — `:25` invokes `build_site.py` with no temporary directory and `:31`
> then diffs the working tree — so invoking it *mutates* the repository. It reverted `docs/`
> to HEAD this session on the belief that it was stamp-only. `docs/` will be rebuilt from
> source in the integrator's final battery. Open defect: `agents/Workflow Threads.md` **B9**.

**Still Emory's, and now urgent:** merge-or-skip before the **Monday 13:00 UTC** run — the
weekly cron is `0 13 * * 1`, so this expires in about a day
(`agents/Workflow Threads.md` **C12**). The CI wiring that was outstanding at the start of the
day is **built** and sitting uncommitted; authorizing it is still Emory's, because it changes
what fails a PR (**C11**). Externally gated retrievals remain at
`analytics/locked_set/RETRIEVAL_LEDGER.md`: **2 RETRIEVED, 3 BLOCKED, 8 QUEUED**, unchanged
today — the H&H documents were retrieved into `seeds/` but that matter has never had a row in
that ledger.

**What this checkpoint does not carry, stated because the 08-08 one hid the same thing.**
Repairing five files to describe `FILL_FLOOR_SUSPENDED` and then adding
`VALIDATION_STATUS_ONLY` in the same session left four of those five files **stale again, in
the opposite direction** — they now say items at or above 40 are published, and none are.
`METHODOLOGY.md:49` and `:69` contradict each other twenty lines apart, which is the exact
defect 08-08 recorded and resolved to stop producing. The full list with owners is
`agents/Claim Map.md` **C16**, and it must be fixed in one change set together with the
**three** rows of **C15** that are still open (`fingerprint.yaml`, the `quality-bar` card, and
`src/main.py:687-690`) — C15 is **not** resolved, whatever the session reports say.

Vault reconciled the same day — record at `analytics/vault-sessions/2026-08-09.md`; open work
by thread and owner at `agents/Workflow Threads.md`.
