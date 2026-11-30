# Changelog

## 1.0.0 (2026-11-30)

First stable release. Pick the set of IT projects that delivers the most value within a fixed budget, respecting dependencies.

### What's in 1.0
- Exact portfolio selection: every combination that fits the budget and honours dependencies, ties broken by lower cost.
- Budget frontier: the best portfolio at each spending level.
- Project contribution: how much value drops if a project, and everything that depends on it, is removed.
- A browser demo, now with a fix so the delete button removes the row it sits on: https://dietricheubank.github.io/demos/investment-optimizer/

### Run it
```bash
python cli.py examples/sample_portfolio.json
python -m unittest discover -s tests -v
```
Python 3.11 or newer, no third-party packages.

### Limits
Exhaustive search is meant for up to 20 candidates. Values are relative points you assign, not ROI. All example data is fictional.
