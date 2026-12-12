# Development progress and delivery evidence

| PR | Delivered | Merge commit |
|---|---|---|
| [1](https://github.com/jabrielabdillle/sentinel-analytics/pull/1) | Foundation, simulator, validation, PostgreSQL | d8816d96eb24a24c544f99815598eeba82e34831 |
| [2](https://github.com/jabrielabdillle/sentinel-analytics/pull/2) | Chronological features and four models | 3659b694fc1bab293ed297fb83242cb4402c94e6 |
| [3](https://github.com/jabrielabdillle/sentinel-analytics/pull/3) | Local API and audited investigations | 9d8ad4f5d2ba73fd4df6f6b03514e64bebdc01b9 |
| [4](https://github.com/jabrielabdillle/sentinel-analytics/pull/4) | Dashboard and Pages | 4e4f51ab0c5fb738c34473ea00bc12cec19404ef |
| [5](https://github.com/jabrielabdillle/sentinel-analytics/pull/5) | Policy monitoring, full-scale checks, learning package | 0e284c628f19489fd94e264a0378facd598f1c09 |

Each merged after required checks succeeded. [Run 49021850352](https://github.com/jabrielabdillle/sentinel-analytics/actions/runs/49021850352) passed Python and five PostgreSQL tests, then imported and replayed the complete 170,683-row dataset. Totals remained 960,646,092 SMU minor units. [Dashboard run 49021850296](https://github.com/jabrielabdillle/sentinel-analytics/actions/runs/49021850296) regenerated/trained and passed six browser tests.

[Pages run 48938047677](https://github.com/jabrielabdillle/sentinel-analytics/actions/runs/48938047677) deployed successfully. Live dashboard and zero-capacity behavior verified in Chrome on 2026-12-12. Desktop/mobile screenshots inspected. Site: https://jabrielabdillle.github.io/sentinel-analytics/.

CI retraining differs slightly from the checked-in local macOS benchmark. Reports identify source and environment; browser/Python parity is checked within each run. No real financial savings claimed. Optional Docker/Airflow runtime and PBIX remain unvalidated; Azure is documentation only. See PLAN.md and MEMORY.md for boundaries.
