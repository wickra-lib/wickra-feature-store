# Wickra Feature Store — C / C++ examples

`build_features.c` builds a small labelled matrix and prints it, with
[`wickra_feature_store.h`](../../bindings/c/include/wickra_feature_store.h) alone.
`build_features.cpp` does so with the C++ class of
[`wickra_feature_store.hpp`](../../bindings/c/include/wickra_feature_store.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-feature-store-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/build_features.c -I bindings/c/include -L target/release -lwickra_feature_store -lm -o build_features
LD_LIBRARY_PATH=target/release ./build_features        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/build_features.c -I bindings/c/include target/release/wickra_feature_store.dll -lm -o build_features.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `build_features.c` | One `build_batch`: two symbols, three candles each. |
| `build_features.cpp` | The same call, with an exception instead of a return code. |
| `streaming_test.c`, `streaming_test.cpp` | Tests: candles pushed one at a time end in the matrix of a batch. |
| `golden_test.c` | A test: the five matrices of [`golden/`](../../golden), byte for byte. |

## Usage shape

The streaming tests are the pattern for a live program: create the store once, `push`
every closed candle, `build` when a prediction is due, and read the last row.
