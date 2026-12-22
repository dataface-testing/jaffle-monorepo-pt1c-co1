# jaffle-monorepo

Everything Jaffle Games runs, in one repo.

- `services/api` — player-facing API
- `infra` — Terraform
- `analytics/jaffle_games` — the dbt project (see its README)

## dbt Charts

The Jaffle Games boards live in `analytics/jaffle_games/charts/` and publish
through dbt Charts Cloud, organization `pt1c-06co1`, project
`jaffle-monorepo-pt1c-co1`. They read the committed CSV extracts in the
analytics project's `seeds/` directory, so Cloud does not need access to the
local DuckDB database.
