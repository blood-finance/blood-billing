# `blood-billing` — Agent & Contributor Guide

Deterministic SaaS & fintech subscription, proration, metering, and double-entry invoice engine (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_billing.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `subscription.blood` — Subscription lifecycle and dunning state machine
- `proration.blood` — Exact 128-bit integer proration across mid-cycle upgrades/downgrades
- `metering.blood` — Tiered, graduated, and volume usage metering
- `invoice.blood` — Balanced double-entry invoice & credit-note generation
- `billing_tests.blood / bench_tests.blood` — Conservation, proration, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero IEEE-754 floats.
- Exact-cent proration and invoice/credit-note debit == credit conservation.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
