<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/nuget.svg)](https://www.nuget.org/packages/Wickra.FeatureStore)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](https://github.com/wickra-lib/wickra-feature-store#license)

# Wickra Feature Store — C#

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — for C#. `dotnet add package Wickra.FeatureStore` — prebuilt native library, no system dependencies.**

Rows for an ONNX or ML.NET model, straight from candles. Push each bar as it closes and
build: the last row is what the model wants to see now.

## Install

```bash
dotnet add package Wickra.FeatureStore     # .NET 8 or later
```

.NET finds the native core for your platform inside the package. In a checkout build it
with `cargo build -p wickra-feature-store-c --release`.

## Quick start

```csharp
using System.Text.Json;
using Wickra.FeatureStore;

const string spec = """
{"universe":["AAA"],
 "features":[{"kind":"indicator","name":"Sma","params":[2]},
             {"kind":"price","field":"close"}]}
""";

using var store = new FeatureStore(spec);
store.Command("""{"cmd":"push","symbol":"AAA","candle":{"ts":1,"open":10,"high":10,"low":10,"close":10,"volume":1}}""");
store.Command("""{"cmd":"push","symbol":"AAA","candle":{"ts":2,"open":11,"high":11,"low":11,"close":11,"volume":1}}""");

using var matrix = JsonDocument.Parse(store.Command("""{"cmd":"build"}"""));
Console.WriteLine(matrix.RootElement.GetProperty("data")[1]); // Sma(2) and the close of the newest bar
```

The first row has `null` where the average is still warming up; with `"warmup":"skip"` in
the spec such rows are left out.

A column whose indicator reads a side feed — a reference series, a derivatives
tick, an order book, the bar's trades, the market cross-section — needs that feed
supplied, either on the `push` (`"feeds":{…}`) or per symbol in a `build_batch`
payload. A spec naming one without it is refused by name rather than answered
with a column that is `null` for its whole length.

`ArgumentException` means the spec was not accepted. The eight commands are in
[STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#command-boundary).

## Benchmark

Writing a matrix of 200 symbols and eleven columns as JSON takes the core 118 ms, so ask for
a trailing `window` in the spec when only the newest rows count
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://feature-store.wickra.org/api/csharp>
- **A labelled matrix for two symbols:** [`Program.cs`](https://github.com/wickra-lib/wickra-feature-store/blob/main/examples/csharp/BuildFeatures/Program.cs)
- **Which indicator needs which feed:** [FEEDS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/FEEDS.md)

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
