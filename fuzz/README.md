# Fuzzing Wickra Feature Store

A label looks some bars ahead, and near the end of a history there are none; a price can be
zero, and a return divides by it. The targets here are run by
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) to find an index or a number
nobody thought of.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a `FeatureSpec`. |
| `feature_eval` | Arbitrary bytes as one feature or label, and the column key made from it. |
| `build_matrix` | An arbitrary price path through a fixed spec; the matrix must keep its shape. |
| `label_compute` | `forward_return` and `triple_barrier` with any index and horizon; out of range is `NaN`. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu feature_eval
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu build_matrix
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu label_compute
```

A target runs until it finds a panic or you interrupt it. CI grants half a minute:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
