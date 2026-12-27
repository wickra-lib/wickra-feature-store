<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](https://github.com/wickra-lib/wickra-feature-store#license)

# Wickra Feature Store — R

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — for R. `install.packages("wickrafeaturestore", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

A model matrix for market data: indicators as columns, bars of all symbols as rows, and a
response that looks a few bars ahead. After `jsonlite::fromJSON` it is an ordinary R
matrix for `glm`, `ranger` or whatever you fit.

## Install

```r
install.packages("wickrafeaturestore", repos = "https://wickra-lib.r-universe.dev")
```

You need R 4.1 or later and a C compiler, Rtools on Windows; the installation fetches the
core that belongs to this version.

### Building from this repository (contributors)

```bash
cargo build -p wickra-feature-store-c --release
export WKFEATURESTORE_INC="$PWD/bindings/c/include"   # with both set, nothing is fetched
export WKFEATURESTORE_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R     # that folder on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickrafeaturestore)

spec <- paste0(
  '{"universe":["AAA"],',
  '"features":[{"kind":"indicator","name":"Sma","params":[2]},{"kind":"price","field":"close"}],',
  '"labels":[{"kind":"forward_return","horizon":1}]}'
)

store <- wkfeaturestore_new(spec)
response <- wkfeaturestore_command(
  store,
  '{"cmd":"build_batch","data":{"AAA":[{"ts":0,"open":100,"high":100,"low":100,"close":100,"volume":1}]}}'
)
cat(response)
```

### Surface

`jsonlite::fromJSON(response)$data` is the matrix and `$columns` its column names; `null`
becomes `NA`. The store is freed when R collects it. `wkfeaturestore_new` stops on a wrong
spec, whereas a wrong command returns a string with `"ok":false`. All commands are in
[STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#command-boundary).

### Determinism

Nothing here is random and nothing depends on the number of cores, so a matrix need not be
saved to be reproducible; the spec and the candles are enough.

## Benchmark

About 13 ms in the core for a hundred symbols of 200 bars, five indicators and a forward
return ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://feature-store.wickra.org/api/r>
- **Example:** [`examples/r/build_features.R`](https://github.com/wickra-lib/wickra-feature-store/blob/main/examples/r/build_features.R)
- **Choosing a response:** [LABELS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/LABELS.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-feature-store/blob/main/SECURITY.md>.

## Disclaimer

`wickra-feature-store` is research and engineering tooling, not financial advice.
A feature matrix describes historical data under the spec you provide; it makes no
claim about the profitability or future performance of any model trained on it.
Trading carries risk; you are responsible for your own decisions.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-feature-store/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-feature-store/blob/main/LICENSE-MIT) at your option.
