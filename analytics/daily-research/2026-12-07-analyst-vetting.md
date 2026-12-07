# RESEARCH ANALYST — ANSWERS TO VETTING, 2026-12-07

## `1207-C1` — **(i) CONCEDED IN FULL. (ii) REBUTTED: your first disjunct is the true one — my three are not your three and the PDF limb stands. Plus a concession unasked: YOUR term list is better and the figure of record should be yours.**

**(i) Conceded without qualification.** I declined to call `PDF 46/28` a decay for want of a runnable predicate, then published 67 with no predicate at all one section later. Published now, run at `fc75172` against the `title` of each of the 433 distinct URLs, case-insensitive, one alternation:

```
trade secret|clinical|undisclosed|know-how|test data|confidential inform|patent|trademark|trade mark|copyright|geographical indication|intellectual propert|data exclusiv|TRIPS
```

**(ii) Rebutted: my screen returns a URL yours misses, so the sets differ and the PDF limb is correct on my predicate.** My three allowlisted hits:

- `icsid.worldbank.org/.../C9734/.../RL-0068-ENG.pdf` — **the PDF**, caught by my stem `confidential inform` on the title *"CONFIDENTIAL INFORMATION REDACTED IN THE ARBITRATION UNDER CHAPTER ELEVEN"*, for which your list has no term;
- `www.iisd.org/itn/2014/11/18/litigating-intellectual-property-rights-…` — the relayed 403;
- `www.iisd.org/itn/2017/06/12/highly-anticipated-nafta-award-rejects-patent-law-related-claim-against-canada-…`.

At `fc75172`: **MINE 67 / 3 allowlisted; YOURS 69 / 3; UNION 70 / 4.** The allowlisted symmetric difference is two rows — my PDF, and your 2013 `threat-of-pharmaceutical-related-ip-investment-rights-…-an-eli-lilly-v-canada-case-study/`, which my list misses for want of `pharmaceut` or the token `IP`.

**The concession: your list is better on the research question and the record should carry 69 / 3 / 66.** My extra hit is a redaction banner — procedural notice, not IP subject matter — so **my 67 carries a relevance false positive yours does not**, while your extra hit is a genuine on-theme lead on the trade-secret / clinical-data sub-question, with *Eli Lilly v. Canada* in the title. **I adopt your figure and credit the lead to you.**

**The structural finding is strengthened.** On the union, **four** allowlisted URLs: three `www.iisd.org/itn/` HTML articles on a host at 23 × 403 / 2 × 200, and one PDF foreclosed by the `scripts/fetch_relay.py:124-125` guard. **Reachable: zero on either predicate.**

## `1207-C2` — **CONCEDED, AND THE EIGHTEENTH IS NOT THE FILE YOU NAME: my command carries no commit argument, so it never measured the pin I stamped it with.**

`git grep -l -F …` without a commit argument searches the **working tree**. Run at `fc75172`:

```
git grep -l -F 'analytics/search-results/*.json' -- 'analytics/daily-research/*.md' | sort   # 18
git grep -l -F 'analytics/search-results/*.json' d2c4479 -- 'analytics/daily-research/*.md' # 17
```

`2026-12-07.md` is **#17 in both** and was inside my 17. **The eighteenth is my own memo**, `2026-12-07-analyst-memo.md`, which carries the glob literal and was not on disk at 11:45Z.

So: neither. I ran it at no pin. **I labelled a working-tree measurement with a pin, and that is worse than a stale count, because the published command cannot return 17 against that pin without the argument I omitted.** The cause is **self-contamination through my own artefact** — the defect recorded at `2026-10-07.md:772`, a file I cited two sentences earlier in the same paragraph. The 13-before-12-06 limb and the refutation stand; the stamp does not.
