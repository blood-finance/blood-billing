<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-billing — 128-bit recurring billing, proration, metering & balanced double-entry invoices" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>128-bit recurring billing, proration, metering &amp; balanced double-entry invoices.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-100.00%25-238636?style=flat-square" alt="Mutation kill rate 100.00%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · explicit `now_unix: u64` · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`lexicon: true`) · 14/14 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (1,359 cases, 39 corpus, **549 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **100.00%** (102/102 viable killed, **0 unviable**, 0 survived, 0 timeouts) |
| **Native `-O3` Speed** | `bench_finalize_invoice_20_lines`: **137.6 ns/iter** (~7.27M/s) · `bench_prorate_and_meter_100`: **11.57 µs/iter** (300 ops/iter) |

## Features (`v0.1.0`)

- **Subscription State Machine & Dunning (`subscription.blood`):**
  - `SubStatus` (`Trialing`, `Active`, `PastDue`, `Paused`, `Canceled`), `Subscription` (tracking `last_event_unix` and `paused_at_unix`), and `DunningPolicy { retry_delays_secs, max_attempts, cancel_on_exhaust }`.
  - Pure explicit-clock transitions (`transition_trial_end`, `record_payment_succeeded`, `record_payment_failed`, `pause`, `resume`, `cancel`) enforcing strict guards (`Canceled` is strictly terminal; `pause` accepts only `Active` and `resume` conserves only the remaining pre-pause period without resetting dunning; `Paused` rejects payment events until `resume`; monotonic `last_event_unix` rejects `now_unix == 0` and stale out-of-order replays) and deterministic `next_retry_unix` scheduling with `RetryNotDue` retry-window gating and exhaustion handling.
- **Exact 128-bit Widening Proration (`proration.blood`):**
  - `prorate_amount(period_amount, elapsed_secs, total_period_secs)` via checked 128-bit widening division (`std.u64.mul_hi`), handling full 64-bit divisors without intermediate overflow or underflow while rejecting `total_period_secs == 0` and `elapsed_secs > total_period_secs`.
  - `compute_plan_change(old_amount, new_amount, elapsed_secs, total_period_secs) -> ProrationResult { unused_credit, new_charge, net_due_signed, is_credit }` guaranteeing exact conservation (`used + unused_credit == old_amount`) and same-plan neutrality across every denominator.
- **Tiered & Volume Usage Metering (`metering.blood`):**
  - `MeterTier { up_to, unit_price_minor, flat_fee_minor }` and `PricingModel` (`Graduated` vs `Volume`).
  - `validate_tiers` enforces non-empty brackets, strictly ascending positive `up_to` bounds, and a final unbounded `.None` tier; `compute_usage_charge` computes exact overflow-checked totals.
- **Invoicing & Balanced Double-Entry Postings (`invoice.blood`):**
  - `InvoiceLine`, `Discount` (`FixedMinor(u64)` | `PercentBps(u64)` capped at `10_000`), `TaxRateBps` (capped at `10_000`), `Invoice`, `InvoiceAccounts`, and `AccountingPosting { debit_account, credit_account, amount_minor }`.
  - `finalize_invoice(...)` computes exact integer subtotal, subtotal-clamped discount, taxable base, half-up basis-points tax, total due, and balanced double-entry journal legs (Accounts Receivable vs Revenue + Tax Payable) guaranteeing `sum(debits) == sum(credits) == total_due_minor`.

## Install

```sh
blood pkg add github:blood-finance/blood-billing@v0.1.0 --name blood_billing
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_billing"
        source: .Git {
            url: "https://github.com/blood-finance/blood-billing"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_billing
```

## Quick Example

```blood
namespace demo

pub fn bill_upgrade_invoice(now_unix: u64) -> blood_billing.Invoice fails { blood_billing.Error } {
    let pr: blood_billing.ProrationResult = blood_billing.compute_plan_change(
        9_900,
        29_900,
        10 * 86_400,
        30 * 86_400,
    )?
    let tiers: [blood_billing.MeterTier; 2] = [
        blood_billing.MeterTier { up_to: .Some(1_000), unit_price_minor: 5, flat_fee_minor: 0 },
        blood_billing.MeterTier { up_to: .None, unit_price_minor: 3, flat_fee_minor: 0 },
    ]
    let usage_minor: u64 = blood_billing.compute_usage_charge(
        2_500,
        blood_billing.PricingModel.Graduated,
        tiers,
    )?
    let lines: [blood_billing.InvoiceLine; 2] = [
        blood_billing.InvoiceLine { quantity: 1, unit_amount_minor: pr.new_charge },
        blood_billing.InvoiceLine { quantity: 1, unit_amount_minor: usage_minor },
    ]
    let accounts: blood_billing.InvoiceAccounts = blood_billing.InvoiceAccounts {
        receivable_account: 1100,
        revenue_account: 4000,
        tax_payable_account: 2100,
    }
    blood_billing.finalize_invoice(
        1,
        now_unix,
        lines,
        .Some(blood_billing.Discount.FixedMinor(pr.unused_credit)),
        blood_billing.TaxRateBps.new(825)?,
        accounts,
    )
}
```

> Star `blood-billing` to keep explicit-clock dunning, exact 128-bit proration, and balanced invoice postings handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_billing.bench_finalize_invoice_20_lines` | **137.6 ns/iter** | 138.3 ns/iter | 1.7 MiB | 20-line invoice + 10% bps discount + 8.25% half-up tax + balanced double-entry postings (~7.27M/s) |
| `blood_billing.bench_prorate_and_meter_100` | **11,565 ns/iter** | 11,707 ns/iter | 1.7 MiB | 100× mid-period plan changes (128-bit widening) + 100× 4-tier graduated + 100× 4-tier volume metering |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
