# Wickra Feature Store WASM examples

`build.html` shows what a feature matrix looks like: six rows, three columns, and the empty
cells where an average is still warming up or a return has no future.

## Build

```bash
wasm-pack build bindings/wasm --target web     # build.html imports it from bindings/wasm/pkg
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/build.html>. From `file://` the browser
would block the module.

## Demos

| Demo | What it shows |
|------|---------------|
| `build.html` | The matrix as a table. Add a feature to the spec in its source and a column appears. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — from npm, with a bundler and
  without `init()`.
- [`docs/FEATURES.md`](../../docs/FEATURES.md) — what else can be a column.
