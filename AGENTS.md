# Engineering instructions

## Engineering decision policy — time, commercial value, security

These three primary factors govern every project and meaningful implementation. Apply them together, not as independent optimization targets.

- **Time:** state the shortest path to a working result, a realistic timebox, and implementation/maintenance/opportunity cost.
- **Commercial value:** identify the user or business outcome, expected benefit and measurable acceptance criteria. Separate assumptions from evidence. For paid products, account for marginal costs and contribution, not just gross revenue.
- **Security:** identify concrete threats, exposure and mandatory controls. Match additional controls to the risk and phase. Never waive critical security, payment, privacy, licensing or authorization invariants to save time; reduce scope or exposure instead.
- **Vertical first:** prove one real, bounded end-to-end outcome before adding breadth, scale or autonomy. Component tests are evidence, not the commercial definition of done.
- **Reuse first / KISS / YAGNI:** inventory existing entrypoints, contracts and tests before coding. Reuse working components. Avoid speculative abstractions, duplicate implementations, extra services, branches and frameworks. Prefer a small reversible change.
- **Stop and reassess:** agree on a timebox before substantial work; when it expires or the plan expands without demonstrated progress, stop adding features and report the blocker, options and trade-offs. Do not silently extend scope.
- **Operational simplicity:** maintain one concise current plan with owners, existing entrypoints, remaining gaps, evidence and next action. Update it instead of creating redundant reports. Provide one clear operator command where feasible.
- **Verification:** use focused tests for the changed behavior and affected boundaries; run existing relevant regressions. Distinguish offline/synthetic tests, live verification and actual commercial results. Never claim an unexecuted check passed.
- **Authorization:** preserve repository-specific constraints and explicit approvals; no unapproved network access, spending, production deployment, publication, destructive operations, or access to secrets. Do not bypass isolation, provider terms, usage limits or payment gates.

Before a substantial change, write a short plan: objective | timebox | commercial outcome | risks and required controls | reused components | acceptance test | stop condition. Small fixes need only a brief proportional assessment. Prefer delivering working software over producing more plans.

For CentQuery-owned work, read the current authorized project plan if one exists. Repository-specific rules below or above remain binding; if a conflict prevents progress, report it rather than broadening permissions.
