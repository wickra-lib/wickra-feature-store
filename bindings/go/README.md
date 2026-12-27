<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-feature-store-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](https://github.com/wickra-lib/wickra-feature-store#license)

# Wickra Feature Store — Go

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — for Go. `go get github.com/wickra-lib/wickra-feature-store-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

The usual trouble with a model in production is that its features are computed twice, once
in the notebook and once in the service. Give this module the notebook's spec file and
they are computed the same way.

## Install

```bash
go get github.com/wickra-lib/wickra-feature-store-go     # cgo, so with a C compiler
```

The core comes along, one library per platform under `lib/`. A Windows binary has to find
`wickra_feature_store.dll`: copy it next to the `.exe`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-feature-store-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_feature_store.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-feature-store-go"
)

func main() {
	spec := `{"universe":["AAA"],` +
		`"features":[{"kind":"indicator","name":"Sma","params":[2]},{"kind":"price","field":"close"}],` +
		`"labels":[{"kind":"forward_return","horizon":1}]}`

	store, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer store.Close()

	resp, err := store.Command(`{"cmd":"build_batch","data":{"AAA":[{"ts":0,"open":100,"high":100,"low":100,"close":100,"volume":1}]}}`)
	if err != nil {
		panic(err)
	}
	fmt.Println(resp)
}
```

### Surface

For live data call `push` with every closed bar and `build` when you need a row; both, and
the other six commands, are in
[STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#command-boundary).
`New` returns an error for a wrong spec. A wrong command does not make `Command` return
one, so look for `"ok":false` in the string.

### Determinism

`go test` builds the matrices of
[`golden/`](https://github.com/wickra-lib/wickra-feature-store/tree/main/golden) and
compares them with the files the other nine languages are held to.

## Benchmark

About 330 µs a symbol for twenty columns over 200 bars, the same for a hundred symbols as
for a thousand
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://feature-store.wickra.org/api/go>
- **Example:** [`examples/go/build_features.go`](https://github.com/wickra-lib/wickra-feature-store/blob/main/examples/go/build_features.go)
- **When a row is complete:** [STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#warmup-and-row-emission)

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
