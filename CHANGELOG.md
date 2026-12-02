# Changelog

All notable changes to this project are listed here. Versions are dated by month, like `v2026.11`.

## Unreleased

- bezel-charts is now pinned to exactly 1.12.0 instead of a minimum version. The checks redraw every chart
  and compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests.
  Future upgrades come as a Dependabot pull request, with the charts redrawn on that branch before merging
- Charts redrawn with Bezel Charts 1.12.0. The numbers are unchanged; only small drawing details differ
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts 1.12.1, so a fix there reaches every project
- Dependabot now gives bezel-charts a pull request of its own, checked monthly, and groups the other packages
  and the GitHub Actions
- The checks can be run by hand from the Actions tab
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before

## v2026.11 · November 2026

A full rebuild, from a single notebook into a tested, reproducible analysis.

### Fixed

- The first version counted loans still being repaid as "no default" and late loans as defaults. Default rates now use
  loans that had time to finish, and tests guard the labels
- The model used a random split, so it could learn from loans issued after the ones it was tested on. It now trains on
  earlier loans and is tested on later ones
- The data wasn't in the repo, so the notebook couldn't run. The repo now holds exact summaries and a fixed sample
- Insights read from box plots are replaced with figures calculated from every loan

### Added

- A findings report with seven findings, including what lenders actually got back by grade
- Nine charts and three headline tiles, all drawn with [bezel-charts](https://pypi.org/project/bezel-charts/)
- A fair comparison of four methods against the lender's own sub-grade
- `data/prepare.py` to rebuild the data from the full Kaggle download
- Tests, an automatic check on every pull request, Dependabot and a security policy
- Social preview image in `assets/social-preview.png`

### Changed

- New folder structure: `data/`, `findings/`, `notebooks/`, `charts/` and `tests/`
- README rewritten around the findings
- Notebook rewritten and moved to `notebooks/lending_club_analysis.ipynb`

## February 2026

- First version: one notebook and a README
