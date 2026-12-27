<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/status.svg)](https://github.com/wickra-lib/wickra-feature-store)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codeql.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/release.svg)](https://github.com/wickra-lib/wickra-feature-store/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/crates.svg)](https://crates.io/crates/wickra-feature-store)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/pypi.svg)](https://pypi.org/project/wickra-feature-store/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/npm.svg)](https://www.npmjs.com/package/wickra-feature-store)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/nuget.svg)](https://www.nuget.org/packages/Wickra.FeatureStore)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-feature-store)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-feature-store-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-feature-store)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/best-practices.svg)](https://www.bestpractices.dev/projects/18838)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/provenance.svg)](https://github.com/wickra-lib/wickra-feature-store/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/docs.svg)](https://feature-store.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/verified.svg)](golden/)

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — deterministic across ten languages.**

A first matrix in your language: **[feature-store.wickra.org](https://feature-store.wickra.org)**.
What a column named `Rsi(14)` holds, and from which bar on, is in the
[indicator catalogue](https://docs.wickra.org/Indicators-Overview).

Wickra Feature Store is one data-driven core, `wickra-feature-store-core`: a serde
**`FeatureSpec`** is folded over each symbol's history with the
[Wickra](https://github.com/wickra-lib/wickra) indicator library — the 495
indicators the backtest registry resolves by name — emitting one **feature row per bar**, joining forward-looking
**labels**, optionally scaling, and materializing a **feature matrix** — in
parallel (rayon) or sequentially (the WASM fallback), **byte-for-byte
identical**.

Because the spec is **data, not code**, the exact same feature build crosses the
C ABI and WASM unchanged. The core is exposed as a **JSON-over-C-ABI data API**
(`FeatureStore::command`) in **Rust, Python, Node.js, WASM, C, C++, C#, Go, Java
and R**, so a developer in any language builds the same features.

- **Batch** — `build(data, spec)` folds every symbol over its full history and emits one row per bar.
- **Streaming** — `push(symbol, candle)` + `build()`, O(1) per tick, over the state accumulated so far.
- **Side feeds** — a column whose indicator reads a reference series, a derivatives tick, an order book, the bar's trades or the market cross-section gets it, or the spec is refused by name.

```rust
use wickra_feature_store_core::{build, FeatureSpec, SymbolInput};
use std::collections::BTreeMap;

let spec: FeatureSpec = serde_json::from_str(r#"{
    "universe": ["AAA"],
    "features": [{"kind": "indicator", "name": "Rsi", "params": [14]},
                 {"kind": "price", "field": "close"}],
    "labels":   [{"kind": "forward_return", "horizon": 5}]
}"#)?;

let mut data: BTreeMap<String, SymbolInput> = BTreeMap::new();
data.insert("AAA".into(), candles.into());

let matrix = build(&data, &spec)?;
println!("{}", matrix.to_json());
```

## Status

**0.2.4 — the current release.** The API is settling; the matrix format and
command protocol are stable and pinned by [golden tests](golden/).

## Documentation

- [docs/FEATURES.md](docs/FEATURES.md) — indicator, price and microstructure feature columns.
- [docs/FEEDS.md](docs/FEEDS.md) — the side feeds an indicator reads beyond the candle, and why a spec is refused rather than answered with a dead column.
- [docs/LABELS.md](docs/LABELS.md) — forward-return and triple-barrier targets.
- [docs/SCALING.md](docs/SCALING.md) — optional z-score / min-max column scaling.
- [docs/STREAMING.md](docs/STREAMING.md) — the command boundary, warmup and row emission.
- [docs/OUTPUT_FORMATS.md](docs/OUTPUT_FORMATS.md) — JSON, CSV, Arrow and Parquet.
- [docs/Cookbook.md](docs/Cookbook.md) — task-oriented recipes.
- [ARCHITECTURE.md](ARCHITECTURE.md) — how the crate is laid out.
- [BENCHMARKS.md](BENCHMARKS.md) — throughput at scale.

## Quickstart

Build a matrix from a directory of per-symbol CSV files (`<SYMBOL>.csv`, header
`ts,open,high,low,close,volume`):

```bash
wickra-feature-store --spec spec.json --data ./data            # JSON to stdout
wickra-feature-store --spec spec.json --data ./data --format csv
wickra-feature-store --spec spec.json --data ./data --format parquet --out features.parquet
```

`cargo install wickra-feature-store --features arrow` installs the tool; without the
feature it knows JSON and CSV only. To try it in a checkout, take
`golden/specs/momentum_features.json` and `golden/data`.

A spec lists the feature columns (in order) and the label columns:

```json
{
  "universe": ["sym-01", "sym-02"],
  "features": [
    {"kind": "indicator", "name": "Sma", "params": [10]},
    {"kind": "indicator", "name": "Rsi", "params": [14]},
    {"kind": "indicator", "name": "Macd", "params": [12, 26, 9], "field": "hist"},
    {"kind": "price", "field": "close"}
  ],
  "labels": [{"kind": "forward_return", "horizon": 5}]
}
```

produces columns `["Sma(10)", "Rsi(14)", "Macd(12,26,9).hist", "price.close", "fwd_return(5)"]`.

## Features and labels

- **Features** are `indicator`, `price` or `microstructure` columns — see
  [docs/FEATURES.md](docs/FEATURES.md). Any of the 495 streaming indicators
  is available by its registry name (`Sma`, `Ema`, `Rsi`, `Macd`, …).
- **Labels** are `forward_return` (arithmetic or log) or `triple_barrier`
  (`+1 / -1 / 0`) — see [docs/LABELS.md](docs/LABELS.md). Look-ahead cells with no
  future are `NaN`.

## Scaling and output formats

Optional per-column [scaling](docs/SCALING.md) (`z_score` or `min_max`) applies to
feature columns only. Matrices serialise as [JSON, CSV, Arrow or
Parquet](docs/OUTPUT_FORMATS.md); JSON and CSV are available in every language and
target, Arrow and Parquet on native builds with the `arrow` feature.

## Use in any language

Train in Python and serve from Go: the spec is a JSON file both can read, and the row a Go
service computes for the newest bar is the row Python trained on. Where to begin:

- **the model side:** [Python](bindings/python/README.md) and [R](bindings/r/README.md)
- **the serving side:** [Node.js](bindings/node/README.md), [Go](bindings/go/README.md),
  [Java](bindings/java/README.md), [C#](bindings/csharp/README.md),
  [C and C++](bindings/c/README.md), or the crate `wickra-feature-store-core`
- **in the browser:** [WebAssembly](bindings/wasm/README.md)

[`examples/`](examples/) has the same small matrix in each of them.

## Project layout

```
crates/feature-store-core   # the data-driven core: spec, fold, matrix, formats
crates/feature-store-cli    # wickra-feature-store reference CLI
crates/feature-store-bench  # criterion benchmarks
bindings/{c,python,node,wasm,go,csharp,java,r}   # ten-language surface over the C ABI hub
examples/                   # runnable programs per language
golden/                     # blessed specs + expected matrices (cross-language pin)
docs/                       # deep-dive documentation
```

## Building everything from source

```bash
cargo build --workspace --all-features                 # Rust core + CLI + C ABI
(cd bindings/python && maturin develop --release)      # Python
(cd bindings/node   && npm ci && npm run build)        # Node
(cd bindings/wasm   && wasm-pack build --target web)   # WASM
(cd bindings/csharp && dotnet build)                   # C#
(cd bindings/go     && go build ./...)                 # Go
(cd bindings/java   && mvn -q package)                 # Java
R CMD INSTALL bindings/r                               # R
```

Before C#, Go, Java and R comes `cargo build -p wickra-feature-store-c`; they load the
library it makes, so put it on the loader path.

## Testing

```bash
cargo test --workspace --all-features                  # native, Arrow/Parquet on
cargo test --workspace --no-default-features            # sequential / WASM path
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all --check
```

Each binding also builds the five matrices of [`golden/`](golden/), up to 288 rows over six
symbols, and compares them with the stored ones byte for byte.
`python scripts/check_binding_surface.py` asserts the ten surfaces stayed in step.

## Requirements

To use a package: Python 3.9, Node.js 22, Go 1.23 with a C compiler, Java 22, .NET 8 or
R 4.1, or later. To build the workspace: Rust 1.86, for the Node.js binding 1.88.

## Benchmarks

A thousand symbols of 200 bars each become a matrix with five indicator columns in about
99 ms, with twenty in about 322 ms (Criterion, Windows x86-64 laptop). Labels, JSON output
and how to run it yourself: [BENCHMARKS.md](BENCHMARKS.md).

## Ecosystem

The columns are computed by [**wickra**](https://github.com/wickra-lib/wickra) and looked
up by name in the registry of
[**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest), so a feature that
helps a model can become a rule of a strategy under the same name. Before and after a
feature matrix come:

- [**wickra-synth**](https://github.com/wickra-lib/wickra-synth) — candles from a seed,
  when you need more history than there is.
- [**wickra-gym**](https://github.com/wickra-lib/wickra-gym) — an environment for agents
  that learn by acting instead of from labels.

More of the family: [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Report vulnerabilities per [SECURITY.md](SECURITY.md).

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

`wickra-feature-store` is research and engineering tooling, not financial advice.
A feature matrix describes historical data under the spec you provide; it makes no
claim about the profitability or future performance of any model trained on it.
Trading carries risk; you are responsible for your own decisions.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-feature-store">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-feature-store/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-feature-store/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-feature-store star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/star-history.svg">
</p>
