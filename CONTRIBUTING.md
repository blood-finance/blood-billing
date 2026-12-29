# Contributing to `blood-billing`

`blood-billing` is a pure, deterministic, zero-capability (`caps: []`), integer-only recurring billing, proration, usage metering, and invoicing library.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions. All time-dependent transitions take an explicit `now_unix: u64`.
- **Zero floats, exact integer arithmetic:** Never introduce `f32`/`f64`. Every multiplication, addition, and 128-bit widening division (`std.u64.mul_hi`) must be overflow-checked and underflow-safe.
- **Conservation & state-machine totality:**
  - `prorate_amount(old, elapsed, total) + unused_credit == old` for every valid denominator.
  - `Canceled` is strictly terminal; `Paused` cannot record payments without explicit `resume`.
  - Finalized invoice double-entry postings satisfy `sum(debits) == sum(credits) == total_due_minor`.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers pass `blood check`. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
