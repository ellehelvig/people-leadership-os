# What was tested

Last run: 28 December 2026. All data is fictional.

| Check | Command | Result |
|---|---|---|
| Week 46 brief | `python3 scripts/check_brief.py --issues-json tests/fixtures/issues-2026-w46.json` | Pass |
| Weeks 47 to 49 | `python3 scripts/check_brief.py --all-simulated` | Pass |
| Connected case | `python3 scripts/check_brief.py --brief examples/connected-case/brief.md --issues-json examples/connected-case/issues.json` | Pass |
| Tests | `python3 -m unittest discover -s tests -v` | 13 pass |

## What this does not prove

- That a brief is a fair summary. The checker reads citations and owners. A person judges the meaning.
- That the rhythm improves decisions. No organization has used it.
