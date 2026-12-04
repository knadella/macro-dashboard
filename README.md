# Canadian Macro Monitor

Inflation, jobs, wages and productivity for Canada, from Statistics Canada,
rendered with D3. Served via GitHub Pages: https://knadella.github.io/macro-dashboard/

`index.html` and `data.json` are built by the pipeline in
[knadella/macro_kpi_update](https://github.com/knadella/macro_kpi_update)
(`pipelines/dashboard_export.py`, `dashboard/index.html`).

`.github/workflows/refresh.yml` runs every weekday after StatCan's 8:30 ET
release window: it checks out that repo, rebuilds `data.json` and copies the
latest `index.html`, then commits here if anything changed. No access token is
needed because the source repo is public.

The source branch defaults to `main`; set the repository variable `SOURCE_REF`
to build from another branch.
