# Three more weeks at Harbor

The [week 46 brief](../briefs/2026-w46-cpo-brief.md) asked the CPO for two decisions. This folder shows what happened next. It is where the operating rhythm gets tested: decisions close, a risk appears, and one of the Chief of Staff's calls turns out to be wrong.

**Everything here is invented.** The live issues in this repository stay at week 46. Weeks 47 to 49 are saved snapshots, so nothing here claims that these events took place.

| Week | What the CPO sees | What changed |
|---|---|---|
| [46](../briefs/2026-w46-cpo-brief.md) | Two decisions needed | Starting point |
| [47](briefs/2026-w47-cpo-brief.md) | No decision needed. Protect one date | Both decisions made. Two other issues closed |
| [48](briefs/2026-w48-cpo-brief.md) | A boundary was crossed, and a signal was misread | The AI register worked. "Noise" became a real problem |
| [49](briefs/2026-w49-cpo-brief.md) | One decision needed by Friday | The cause was a calendar clash, not a training gap |

Decision record: [0002, adapt the performance cycle](decisions/0002-adapt-the-performance-cycle.md).

## What to look for

- **The register earned its keep.** [Decision record 0001](../decisions/0001-ai-enabled-people-operating-model.md) let teams come forward without penalty for two weeks. A team did, and an AI use that should never have started was stopped before it reached a review.
- **The Chief of Staff was wrong in writing.** Weeks 46 and 47 called manager workload noise. Week 48 says so plainly and shows the evidence that changed the call. A brief that never corrects itself should not be trusted.
- **The fix was smaller than the ask.** The team wanted a training package and an intake redesign. The answers were a paragraph and a date change.

## Check it

```bash
python3 scripts/check_brief.py --all-simulated
```

The checker confirms that each open item cites an open issue, that each item under "Closed since last week" cites a closed one, and that owner gaps are named. It does not judge whether the brief is fair.
