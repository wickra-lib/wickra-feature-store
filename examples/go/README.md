# Wickra Feature Store examples — Go

`build_features.go` makes a matrix from raw JSON with the
[Go binding](../../bindings/go). A checkout has no library in the module, so put one there:

```bash
cargo build -p wickra-feature-store-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_feature_store.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `build_features.go` | Prints the version and six rows; `null` marks the warmup and the bars without a future. |
