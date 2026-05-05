# Animal-to-Human Translation Dashboard

A Quarto + Shiny (Python) dashboard for exploring linked preclinical (animal) and clinical (trial) evidence relating drugs and diseases.

Goals
- Interactive exploration of drug–disease pairs, linked preclinical publications (PMIDs) and clinical trials (NCT IDs).
- Low-memory, Arrow-first data access using `pyarrow.dataset` with projection + predicate pushdown.

Quick start (development)

Prerequisites
- Python 3.10+ (use the conda environment in `environment.yml`)
- Quarto + Quarto Python support
- Posit/rsconnect if deploying to a server

Install (recommended via conda)

```bash
conda env create -f environment.yml
conda activate a2h-dashboard
pip install -e .  # optional if you add a package wrapper
```

Run locally

```bash
# remove stale generated artifacts
rm -f dashboard.html dashboard.quarto_ipynb || true
# preview the Quarto dashboard (will generate app.py)
quarto preview dashboard.qmd
```

Where to edit
- Primary application source: [dashboard.qmd](dashboard.qmd)
  - UI + server reactives live here for now; prefer editing this file and re-running `quarto preview`.
- Data preparation: [Process_Data_for_Viz.ipynb](Process_Data_for_Viz.ipynb) — generates the Parquet files under `data/for_viz/`.

Data files (generated)
- `data/for_viz/transl_table_with_study_chars_NEURO_17.parquet` — mapped translation table (drug↔disease + study-level flags)
- `data/for_viz/clinical_table_drug_disease_NEURO_17.parquet` — clinical trials preview
- `data/for_viz/animal_table_drug_disease_NEURO_17.parquet` — preclinical (animal) studies

Memory & performance notes
- The app is Arrow-first: use `pyarrow.dataset` filters and column projection to avoid loading full tables into Pandas.
- `MAX_ROWS_GRID` (currently set in `dashboard.qmd`) limits rows converted to Pandas for UI tables — adjust conservatively.
- For very large ID-lists the code streams using `to_batches(...)` to avoid constructing giant in-memory arrays.
- If you see high RSS on Posit, check multiple sessions/processes and consider increasing swap or reducing `MAX_ROWS_GRID`.
- Use `PROFILE=1` (environment variable) to enable profiling logs that show Python/Arrow allocations.

Testing & validation
- Small smoke test: run `quarto preview` and exercise filters for multiple selections.
- For unit-like tests, extract pure functions (parsers, aggregations) into modules and add `pytest` tests.

Contributing
- Open issues / PRs for fixes or feature requests.
- Keep commits small and focused; regenerate Parquet artifacts only from the notebook `prep_data.ipynb` if needed.

TODO: Recommended refactor / development structure
- Split code into modules under `dashboard_lib/` (e.g. `data.py`, `plots.py`, `utils.py`) and import them in `dashboard.qmd`.
- Keep `dashboard.qmd` focused on layout + wiring; move heavy transforms and dataset access to `dashboard_lib.data`.

License & contact
- Project maintained by the STRIDE Lab. For questions, contact simona.doneva@uzh.ch or benjamin.ineichen@unibe.ch.
