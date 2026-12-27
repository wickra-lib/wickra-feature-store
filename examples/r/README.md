# Wickra Feature Store examples — R

`build_features.R` prints the matrix the [R package](../../bindings/r) returns for six
candles. For a run against this checkout:

```bash
cargo build -p wickra-feature-store-c --release
export WKFEATURESTORE_INC="$PWD/bindings/c/include" WKFEATURESTORE_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKFEATURESTORE_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/build_features.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `build_features.R` | Shows the JSON; `jsonlite::fromJSON` would turn its `data` into a matrix. |
