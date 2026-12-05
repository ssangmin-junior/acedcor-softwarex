# acedcor-softwarex: SoftwareX Submission Package

> **Where is the code?** The `acedcor` package source (`acedcor/core.py`) and `generate_assets.py` are in [NonlinearCorr](https://github.com/ssangmin-junior/NonlinearCorr). This repository holds the manuscript source, figures, A1/A2 summary data and review documents for the SoftwareX submission.

This folder is a GitHub-upload-ready bundle for the SoftwareX submission of `acedcor`.

## 1) What this package contains

- `paper/swx.tex`: main SoftwareX manuscript source
- `assets/img/`: figures used by the manuscript
- `data/v3/`: A1/A2 summary CSV outputs
- `code/v3_scripts/scripts/generate_weekly_assets.py`: weekly asset generation utility
- `docs/`: change reports and weekly addendum notes
- top-level reproducibility/config files: `REPRODUCIBILITY.md`, `requirements.txt`, `setup.py`

## 2) Minimal reproducibility flow

From repository root:

```bash
python -m pip install -r requirements.txt
# (If needed) regenerate selected figures / assets
python code/v3_scripts/scripts/generate_weekly_assets.py
```

Main manuscript source:

```bash
cd paper
latexmk -pdf -interaction=nonstopmode -halt-on-error swx.tex
```

## 3) SoftwareX review-facing files

- `docs/SOFTWAREX_REVIEW_CHECKLIST.md`: line-by-line revision checklist for manuscript updates
- `docs/CHANGE_REPORT_2026-03-03.md`: tracked change summary
- `docs/WEEKLY_REPORT_2026-03-03_ADDENDUM.md`: high-order extension write-up

## 4) Notes

- This package includes the high-order heteroscedasticity extension (`x^5`, `x^7`, `x^9`) reflected in manuscript tables and narrative.
- For transparent review, table values and scenario assumptions are documented directly in `swx.tex` and linked change reports.