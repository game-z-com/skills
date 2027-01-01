# Points and retries

GAME-Z data points are shared across MCP, REST and eligible Juno research. The balance is separate from model usage. Free metric discovery can return definitions whose individual values cost points. Named selections and full commentary may also cost points.

1. Estimate the same scope, keys and detail you intend to deliver. Read `metering.estimate.estimated_new.30d.points`. An absent estimate means cost is unknown. An estimate reserves nothing.
2. For a positive quote, tell the user what it buys and obtain approval unless an explicit budget already covers it. If `can_execute` is false, resolve the stated reason before proceeding. For free-only requests, stay at zero and offer a narrower answer.
3. Execute with an explicit numeric `max_points` capped at the smaller of the approved remaining budget and the quote. Generate a unique UUID as `idempotency_key` per paid operation. Subtract actual `metering.points` before the next call. Keep paid calls sequential under a shared budget.
4. After an uncertain delivery, check `usage` with the same `idempotency_key` or a known `receipt_id`, one at a time. A missing receipt alone cannot prove failure. Retry only when necessary with the identical request and UUID. Never raise the cap on retry.

Check tool errors even on successful transport. Honor `retry_after_seconds` for rate limits. Stop on missing permissions or exhausted points. On a cost limit error, keep the cap and ask before any new spending.
