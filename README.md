# International Fixed Income Quant Workspace

This workspace is for international fixed income quantitative research, strategy analysis, curve work, portfolio analytics, and reproducible research notes.

## Folder Structure

- `data/raw/`: Original market, reference, and vendor data. Avoid editing files here.
- `data/processed/`: Cleaned datasets, feature tables, and reproducible intermediate outputs.
- `notebooks/`: Exploratory research notebooks.
- `src/`: Reusable Python modules.
- `models/`: Model artifacts and calibration outputs.
- `reports/`: Research memos, charts, and presentation-ready outputs.
- `configs/`: Dataset, model, and environment configuration files.
- `scripts/`: Repeatable command-line workflows.
- `docs/`: Methodology notes, assumptions, and project documentation.

## Suggested Git Workflow

1. Keep raw data out of Git unless it is tiny and legally shareable.
2. Commit code, configs, notebooks, and documentation.
3. Use clear commit messages, for example:
   - `Add USD curve bootstrap notebook`
   - `Implement FX-hedged carry signal`
   - `Document sovereign spread data assumptions`

## First Setup Commands

After Apple Command Line Tools are installed:

```bash
cd /Users/chenyiyang/Documents/Codex/2026-05-30/codex-mac/fixed-income-quant
git init
git add .
git commit -m "Initial fixed income quant workspace"
```

