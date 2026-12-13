<!-- BEGIN shared engineering principles -->
# Engineering principles

Build the simplest reliable solution to the requested outcome. If a simpler approach would work, explain the trade-off and recommend it.

- Reuse what works. Remove obsolete code and duplication in scope. Leave unrelated refactors alone. Add abstractions, dependencies and settings only for a present need.
- Test observable outcomes. Extend existing tests for distinct failure modes. Consolidate duplicates when the same defects are still caught. Preserve regression and integrity checks. Avoid test-count or deletion quotas.
- Question rules that create manual work. Explain their cost and propose changes without silently changing business policy, security boundaries or release controls.
- Update existing guidance when behaviour changes. Replace stale instructions and omit temporary task history.
- Resolve recoverable blockers within your authority. Verify the result, report any gaps and bring genuine decisions back with a recommendation.
<!-- END shared engineering principles -->

## Cascadia data pipeline

Check the actual schema and implemented components before extending the pipeline. Historical design examples are proposals. Use FastAPI and Pydantic for ingestion, Supabase PostgreSQL for data, Prefect for orchestration and Next.js with TypeScript for the dashboard where applicable.

- Validate store IDs, SKUs, required fields, dates and numeric ranges at ingestion. Preserve store and SKU boundaries in inventory, sales and reorder calculations. Check freshness, row counts and duplicate handling on reruns.
- Enforce Supabase authentication and role permissions. Managers are scoped to authorized stores, viewers have read-only access and administrative actions require admin access. Keep credentials out of source.
- Verify affected transformations, failure recovery and access boundaries with representative test data. Check query performance on meaningful workloads and preserve accessible dashboard interactions.
