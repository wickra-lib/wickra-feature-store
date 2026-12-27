<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/npm.svg)](https://www.npmjs.com/package/wickra-feature-store-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](https://github.com/wickra-lib/wickra-feature-store#license)

# Wickra Feature Store — WASM

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — for WASM. `npm install wickra-feature-store-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A model that runs in the page, with TensorFlow.js or ONNX Runtime Web, needs its inputs in
the page too. This module computes them from the candles the page has already loaded.

## Install

```bash
npm install wickra-feature-store-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # without a bundler: import init and await it first
wasm-pack build --target nodejs   # for node:test / Node.js
```

## Quick start

```js
import { FeatureStore } from "wickra-feature-store-wasm";

const spec = JSON.stringify({
  universe: ["AAA"],
  features: [
    { kind: "indicator", name: "Sma", params: [2] },
    { kind: "price", field: "close" },
  ],
  labels: [{ kind: "forward_return", horizon: 1 }],
});

const store = new FeatureStore(spec);
const candle = (ts, close) => ({ ts, open: close, high: close, low: close, close, volume: 1.0 });

const response = store.command(JSON.stringify({
  cmd: "build_batch",
  data: { AAA: [candle(0, 100.0), candle(1, 110.0), candle(2, 121.0)] },
}));

const matrix = JSON.parse(response);
console.log(matrix.columns); // ['Sma(2)', 'price.close', 'fwd_return(1)']
```

### Surface

Whatever is wrong throws, in the constructor as in `command`. `matrix.data` holds arrays of
numbers and `null`; flatten it into a `Float32Array` and it is a tensor. `store.free()`
gives the memory back. The commands, among them `push` for one bar at a time:
[STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#command-boundary).

### Determinism

The symbols are folded one by one here and on all cores natively, and the matrix is the
same: a training run on a server and a prediction in the page agree on their inputs.

## Benchmark

No browser has been timed. The native, parallel build needs 9.9 ms for a hundred symbols
and five columns; expect more on the page's single thread
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://feature-store.wickra.org/api/wasm>
- **A page that draws the matrix:** [`examples/wasm/build.html`](https://github.com/wickra-lib/wickra-feature-store/blob/main/examples/wasm/build.html)
- **Formats that work without a file system:** [OUTPUT_FORMATS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/OUTPUT_FORMATS.md)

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
