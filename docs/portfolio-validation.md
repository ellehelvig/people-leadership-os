# Validation and limits

Dated review: 17 December 2026. These are executed software checks on fictional data, not recruiter feedback or evidence of organizational effectiveness.

Baseline commit: `37852ee0d817018ba93c68711d7cf3bf956a8c95`. The after column records execution from a fresh local clone of the review branch. GitHub PR checks are separate.

| Check | Command or method | Before | After |
|---|---|---|---|
| Saved brief checker | `python3 scripts/check_brief.py --issues-json tests/fixtures/issues-2026-w46.json` | Pass | Pass |
| Tests | `python3 -m unittest discover -s tests -v` | 8 passed | 8 passed |

## Reproduce and interpret

Use the supported Python version and commands in the README. Python checks used 3.12 on macOS ARM64. Browser checks used Node 22.23.4 and the locked Playwright browser.

A passing test proves only its asserted behavior and cases. It does not prove fair summarization, independent routing coverage, authenticated approval, legal compliance, employee adoption or business outcomes.

## Not run

- A new paid live-model evaluation or provider cost/latency measurement.
- An unseen practitioner-authored evaluation or real employee pilot.
- Windows execution in this local audit, production access/privacy certification, or an exhaustive assistive-technology audit.

Check the PR’s exact-head CI before merging. Independent examples do not establish organizational outcomes.
