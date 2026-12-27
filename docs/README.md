# Documentation

What a spec can ask for and what the matrix then contains, column by column. Installing a
package comes first and is explained at
[feature-store.wickra.org](https://feature-store.wickra.org).

| Page | What it answers |
|------|-----------------|
| [FEATURES.md](FEATURES.md) | The shape of a `FeatureSpec`: feature columns, price fields, microstructure metrics, column keys |
| [FEEDS.md](FEEDS.md) | The side feeds: which indicator needs what, the batch and per-bar shapes, and why a spec is refused rather than answered with a dead column |
| [LABELS.md](LABELS.md) | Forward return and the triple barrier: horizons, the bars they consume, and the cells they leave `null` |
| [SCALING.md](SCALING.md) | Z-score and min-max, applied per feature column after the fold |
| [OUTPUT_FORMATS.md](OUTPUT_FORMATS.md) | JSON, CSV, Arrow and Parquet, and which of them cross the C ABI |
| [STREAMING.md](STREAMING.md) | Pushing bar by bar against building in batch, and where the two are identical |
| [Cookbook.md](Cookbook.md) | Worked feature matrices |

For the inside of an indicator column, its formula and the bars it needs before the first
value, see its page at [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).
How the crates divide the work is in [`../ARCHITECTURE.md`](../ARCHITECTURE.md).

## Editing the docs

A column key such as `Macd(12,26,9).hist` is written into other people's datasets. A pull
request that changes one, or a rounding or a `null`, says so here and re-blesses
[`../golden/`](../golden/README.md). For the website there is
[wickra-feature-store-site](https://github.com/wickra-lib/wickra-feature-store-site).
