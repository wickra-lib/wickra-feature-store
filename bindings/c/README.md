<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/release.svg)](https://github.com/wickra-lib/wickra-feature-store/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](https://github.com/wickra-lib/wickra-feature-store#license)

# Wickra Feature Store — C / C++

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — for C / C++. `cargo build -p wickra-feature-store-c --release` — a prebuilt shared/static library plus a generated `wickra_feature_store.h`, no system dependencies.**

For inference in C or C++: the program that asks a model needs the columns the model was
trained on, in that order and to the last digit. It gets them from the spec file used for
training.

## Install

```bash
# wickra-feature-store-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-feature-store/releases
# or from a checkout, into target/release/:
cargo build -p wickra-feature-store-c --release
```

`wickra::FeatureStore` for C++ is not in the archives; copy
[`wickra_feature_store.hpp`](https://github.com/wickra-lib/wickra-feature-store/blob/main/bindings/c/include/wickra_feature_store.hpp)
from the repository.

## Quick start

[`examples/c/build_features.c`](https://github.com/wickra-lib/wickra-feature-store/blob/main/examples/c/build_features.c) builds a matrix of three columns and six rows:

```c
/* A minimal C example: build a feature matrix through the wickra-feature-store
 * C ABI. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_feature_store.h"

static const char *SPEC =
    "{\"universe\":[\"AAA\",\"BBB\"],\"features\":["
    "{\"kind\":\"indicator\",\"name\":\"Sma\",\"params\":[2]},"
    "{\"kind\":\"price\",\"field\":\"close\"}],"
    "\"labels\":[{\"kind\":\"forward_return\",\"horizon\":1}]}";

static const char *CMD =
    "{\"cmd\":\"build_batch\",\"data\":{"
    "\"AAA\":["
    "{\"ts\":1,\"open\":10,\"high\":10,\"low\":10,\"close\":10,\"volume\":1},"
    "{\"ts\":2,\"open\":11,\"high\":11,\"low\":11,\"close\":11,\"volume\":1},"
    "{\"ts\":3,\"open\":12,\"high\":12,\"low\":12,\"close\":12,\"volume\":1}],"
    "\"BBB\":["
    "{\"ts\":1,\"open\":20,\"high\":20,\"low\":20,\"close\":20,\"volume\":1},"
    "{\"ts\":2,\"open\":22,\"high\":22,\"low\":22,\"close\":22,\"volume\":1},"
    "{\"ts\":3,\"open\":24,\"high\":24,\"low\":24,\"close\":24,\"volume\":1}]}}";

int main(void) {
    WickraFeatureStore *store = wickra_feature_store_new(SPEC);
    if (!store) {
        fprintf(stderr, "failed to build feature store\n");
        return 1;
    }

    /* Length-out protocol: learn the length, then read into a caller buffer. */
    int len = wickra_feature_store_command(store, CMD, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        wickra_feature_store_free(store);
        return 1;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        wickra_feature_store_free(store);
        return 1;
    }
    wickra_feature_store_command(store, CMD, buf, (size_t)len + 1);

    printf("wickra-feature-store %s\n", wickra_feature_store_version());
    printf("matrix: %s\n", buf);

    free(buf);
    wickra_feature_store_free(store);
    return 0;
}
```

### Surface

```c
#include "wickra_feature_store.h"

WickraFeatureStore *wickra_feature_store_new(const char *spec_json);
void                wickra_feature_store_free(WickraFeatureStore *handle);
int32_t             wickra_feature_store_command(WickraFeatureStore *handle,
                                                 const char *cmd_json,
                                                 char *out, size_t cap);
const char         *wickra_feature_store_version(void);
```

A matrix is large, so ask for its size and allocate:

```c
int32_t len = wickra_feature_store_command(s, cmd, NULL, 0);     /* builds the matrix, keeps it */
char *matrix = malloc((size_t)len + 1);
wickra_feature_store_command(s, cmd, matrix, (size_t)len + 1);   /* hands the kept one out */
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

Between the two calls nothing is computed again and no `push` is counted twice. `NULL`
from `wickra_feature_store_new` means the spec is wrong; a wrong command is answered with
`{"ok":false,"error":...}`. What goes in and what comes out per command:
[STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#command-boundary).
Parquet and Arrow files are written by the command line tool, not here.

### Header generation

```sh
# after a change to the ABI; CI builds the header anew and compares
cbindgen --config cbindgen.toml --crate wickra-feature-store-c --output include/wickra_feature_store.h
```

## Benchmark

The core folds 100 symbols of 200 bars into five columns in 9.9 ms, about 99 µs a symbol
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/BENCHMARKS.md)).

## Documentation

- **C and C++ API page:** <https://feature-store.wickra.org/api/c>
- **Examples:** [`build_features.c`, `build_features.cpp` and two streaming tests](https://github.com/wickra-lib/wickra-feature-store/tree/main/examples/c)
- **Columns, their names and their order:** [FEATURES.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/FEATURES.md)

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

[cbindgen]: https://github.com/mozilla/cbindgen
