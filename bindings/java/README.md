<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Feature Store — turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 streaming indicators, deterministic across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/ci.svg)](https://github.com/wickra-lib/wickra-feature-store/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-feature-store)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-feature-store)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-feature-store/license.svg)](https://github.com/wickra-lib/wickra-feature-store#license)

# Wickra Feature Store — Java

---

**Turn OHLCV and microstructure event streams into ML-ready feature matrices over 495 O(1) streaming indicators — for Java. `org.wickra:wickra-feature-store` — prebuilt native library inside the jar, no JNI, no system dependencies.**

A feature step for a JVM pipeline: candles of many symbols go in as one JSON object, a
matrix with columns, row index and labels comes out, and no indicator has to be
reimplemented in Java.

## Requirements

JDK 22 or later. Pass `--enable-native-access=ALL-UNNAMED` to the JVM that runs your job,
otherwise it prints a warning about the native core.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-feature-store</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-feature-store:0.2.3")
```

The jar has the core for all platforms and unpacks the right one when the class is loaded.
In a checkout, `cargo build -p wickra-feature-store-c` builds it and
`-Dnative.lib.dir=target/debug` points to it.

## Quick start

```java
import org.wickra.featurestore.FeatureStore;

String spec = "{\"universe\":[\"AAA\"],"
    + "\"features\":[{\"kind\":\"indicator\",\"name\":\"Sma\",\"params\":[2]},{\"kind\":\"price\",\"field\":\"close\"}],"
    + "\"labels\":[{\"kind\":\"forward_return\",\"horizon\":1}]}";

try (FeatureStore store = new FeatureStore(spec)) {
    String response = store.command(
        "{\"cmd\":\"build_batch\",\"data\":{\"AAA\":[{\"ts\":0,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":1}]}}");
    System.out.println(response);
}
```

### Surface

With a single candle the average is `null`, and so is the return of the next bar; give it
a history and both fill up. A constructor that throws `IllegalArgumentException` did not
like the spec. A command it did not like is told in the answer, `"ok":false` with an
`error`. The commands:
[STREAMING.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/STREAMING.md#command-boundary).

### Determinism

Read `data` as it comes. Numbers are rounded to eight decimals, `NaN` is `null`, and the
rows are sorted by symbol, then by bar, on every run.

## Benchmark

A label adds little: five columns for a thousand symbols take the core 99 ms without one
and 126.5 ms with a forward return
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://feature-store.wickra.org/api/java>
- **Example:** [`examples/java/BuildFeatures.java`](https://github.com/wickra-lib/wickra-feature-store/blob/main/examples/java/BuildFeatures.java)
- **The matrix as JSON, field by field:** [OUTPUT_FORMATS.md](https://github.com/wickra-lib/wickra-feature-store/blob/main/docs/OUTPUT_FORMATS.md)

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
