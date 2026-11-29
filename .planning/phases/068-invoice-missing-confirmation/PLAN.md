# Plan

Allowed write paths: `scripts/campaign_execution.py`, `scripts/run_live_campaign.py`, `evals/live-execution.json`, `tests/test_campaign_execution.py`, `.planning/phases/068-invoice-missing-confirmation/**`, `docs/harness/failures.md`, and new output under `artifacts/evals/live/p02-dev-v5-invoice-missing/`.

Forbidden: historical reports/ledgers, datasets, holdout, other cases, retries, and unrelated changes.

LLM mode: fake for regressions; live only for the exact one-call authorization in root phase 070.

1. Restrict the campaign executor to the one case and reject any `max_trials` other than one; add red regression tests first.
2. Add the sealed campaign ID, exact root authorization fingerprint, and owner allocation.
3. Run focused and full fake suites, record outputs, commit, and freeze the source-bound manifest.
4. Execute exactly one live attempt, reconcile root usage, and stop without retry.

Validation: `uv run --with pytest python -m pytest tests/test_campaign_execution.py -q`; `uv run --with pytest python -m pytest tests -q`.
