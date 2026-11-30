# IT Investment Optimizer

[![Python tests](https://github.com/dietricheubank/it-investment-optimizer/actions/workflows/test.yml/badge.svg)](https://github.com/dietricheubank/it-investment-optimizer/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Pick the set of IT projects that delivers the most value within a fixed budget, respecting which projects depend on which.

**The decision it supports:** when there's more worth doing than money to do it, which combination do you fund? Ranking projects one by one gets this wrong whenever a high scorer depends on something you cut, or two mid-sized projects beat one big one. This tool checks every valid combination and shows the best one, so the conversation can move to the risks the numbers don't capture.

[![Interactive demo: four fictional projects, a budget of 10, and the optimal selection](docs/images/demo.png)](https://dietricheubank.github.io/demos/investment-optimizer/)

**[Try the live demo](https://dietricheubank.github.io/demos/investment-optimizer/)**. All example data is fictional.

## Quick start

Python 3.11 or newer. No third-party packages.

```bash
git clone https://github.com/dietricheubank/it-investment-optimizer.git
cd it-investment-optimizer
python cli.py examples/sample_portfolio.json
python -m unittest discover -s tests -v
```

```text
$ python cli.py examples/sample_portfolio.json
{
  "selected": ["A", "C"],
  "total_value": 19,
  "total_cost": 10,
  "budget": 10
}
```

The scenario file holds a budget and a list of projects, each with a unique code, a whole-number cost and value, and optional dependencies.

## What it answers

- **Which projects to fund:** every combination that fits the budget and honours dependencies, maximizing total value and breaking ties by lower cost ([`app.py`](app.py)).
- **What more money buys:** a budget frontier shows the best portfolio at each spending level ([`scenarios.py`](scenarios.py)).
- **What each project is really worth:** how much total value drops if one project, and everything depending on it, is taken out ([scenario tests](tests/test_scenarios.py)).

The [decision workflow](docs/decision-workflow.md) shows where the calculation sits in a funding process. It supports a decision; it doesn't approve anything.

## Limits

- Exhaustive search is exact but exponential, so it's meant for up to 20 candidates. Use a proper solver for larger portfolios.
- Values are relative utility points you assign, not ROI.
- It doesn't model uncertainty, multi-year spending or staffing capacity.

## How I built this

The problem comes from years of running IT portfolio reviews. I set the rules and decide what goes in; I use AI assistants, including Claude, to draft code, tests and documentation. The test suite runs on every push and pull request.

## License

[MIT](LICENSE)
