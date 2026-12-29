# Security Policy (`blood-billing`)

> **Pre-Alpha / Unaudited:** `blood-billing` is experimental, built on pre-alpha `anomalyco/blood` (`v0.0.26`), and has not undergone an independent security or financial audit.

## Security Scope

High-priority issues for `blood-billing` include:
- Arithmetic overflow, underflow, or precision loss in 128-bit widening proration (`mul_divmod_u64` / `prorate_amount` / `compute_plan_change`)
- Violations of exact proration conservation (`used + unused == old_amount`) or same-plan neutrality
- Subscription state-machine bypasses (e.g., mutating terminal `Canceled` or billing while `Paused`)
- Unbounded/malformed metering tier acceptance or integer overflow in usage pricing
- Double-entry imbalance in `finalize_invoice` (`sum(debits) != sum(credits)` or `!= total_due_minor`)
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
