# Wickra Feature Store examples

A runnable "build a feature matrix" example in every language. Each one builds a
feature store from the same spec — a 2-period SMA, the close price, and a
1-bar forward-return label — over a two-symbol inline universe (`AAA` rising
`10 → 11 → 12`, `BBB` rising `20 → 22 → 24`) and prints the resulting matrix.

## What every example prints

Every example prints the version and the feature matrix. The matrix has three
columns — `Sma(2)`, `price.close`, `fwd_return(1)` — and six rows (three bars
per symbol, `AAA` before `BBB` in sorted order). The warmup bar has a `null`
SMA and the last bar of each symbol has a `null` label (no future bar), for
example:

```text
wickra-feature-store 0.2.3
columns: ["Sma(2)", "price.close", "fwd_return(1)"]
rows: 6
{"columns":["Sma(2)","price.close","fwd_return(1)"], ...}
```

The commands start from the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q -p wickra-feature-store-example
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | `build(&data, &spec)` on Rust types, then `to_json`. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-feature-store-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `build_features.c` | Asks for the length of the matrix, allocates, prints. |
| `build_features.cpp` | Gets the matrix as a `std::string`. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-feature-store-c --release
dotnet run --project examples/csharp/BuildFeatures
```

| Example | What it does |
| --- | --- |
| `BuildFeatures/Program.cs` | Serializes the candles from two arrays of closes. |

## Go — `examples/go/`

```bash
cargo build -p wickra-feature-store-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `build_features.go` | One `build_batch` for both symbols. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/build_features.R
```

| Example | What it does |
| --- | --- |
| `build_features.R` | Writes the candles with a small helper, `candle(ts, close)`. |

## Java — `examples/java/`

```bash
cargo build -p wickra-feature-store-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/BuildFeatures.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" BuildFeatures
```

| Example | What it does |
| --- | --- |
| `BuildFeatures.java` | Runs without a JSON library. |

## Python — `examples/python/`

```bash
pip install wickra-feature-store
python examples/python/build_features.py
```

| Example | What it does |
| --- | --- |
| `build_features.py` | Prints columns, row count and the JSON; two more lines make it a DataFrame. |

## Node.js — `examples/node/`

`package.json` there takes `wickra-feature-store` from `../../bindings/node`, which has to
be built once:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/build_features.js
```

| Example | What it does |
| --- | --- |
| `build_features.js` | Shows the columns as an array and the matrix as it was received. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/build.html
```

| Example | What it does |
| --- | --- |
| `build.html` | Renders the six rows as an HTML table. |

## Example datasets

[`data/`](data/) holds the same spec and candles as files, for the command line tool:

```bash
cargo run -p wickra-feature-store -- --spec examples/data/specs/momentum.json \
  --data examples/data/universe --format csv
```

```text
symbol,ts,Sma(2),price.close,fwd_return(1)
AAA,1,,10,0.1
AAA,2,10.5,11,0.09090909
```

A larger set, six symbols of 48 bars, is in [`../golden/data/`](../golden).
