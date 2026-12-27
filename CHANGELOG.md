# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.3
  -> =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The Go quick start imports the module
  `go get` installs, `wickra-feature-store-go`; the library crate is
  `wickra-feature-store-core`; the command line tool writes Parquet only with
  `--features arrow`; the npm WebAssembly package is wasm-pack's bundler build without
  `init()`; the R example names the two variables `configure` reads.
- **Dependency updates from Dependabot (#127-#130):** `@napi-rs/cli` 3.11.1 and
  `es-toolkit` 1.54.0 in the Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and
  twelve GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.2
  -> =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.1
  -> =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 95 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **parquet 59.3.3** in the lockfile, for RUSTSEC-2026-0595: Bloom filters were
  written as plaintext when writing encrypted Parquet.
- **Assessed as not affecting this project:** RUSTSEC-2026-0543. chrono is
  flagged unmaintained, not vulnerable; it arrives through arrow-array in the
  parquet stack with no chrono-free release. Remove when that dependency drops
  it.
- **The GHSA-6w46-j5rx-g56g entry is gone from `osv-scanner.toml`.** It
  covered the pytest 8.4.2 pin of the Python 3.9 CI row. That row runs the
  suite without pytest, so no lock carries an affected pytest any more, and
  osv-scanner reported the entry as unused.
- **The RUSTSEC-2024-0436 entry (paste) is gone from `osv-scanner.toml`.**
  paste is no longer in `Cargo.lock`, so the entry matched nothing.

## [0.2.1] - 2026-10-28

A maintenance release: the feature store and its outputs are unchanged. It
ships the security fixes in the dependency tree.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.0
  -> =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The documentation quotes the indicator count this repository reaches:** the
  495 indicators the backtest registry resolves -- bar builders, histogram
  profiles and a few struct outputs are out of its scope -- rather than the
  core's 514 or a stale 497. The counts are now set by the family's count
  engine on every release bump.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

### Security

- **zstd-sys 2.1.2.** RUSTSEC-2026-0410: on wasm32 the allocator shim zstd-sys
  hands the C library did not check for allocation failure and wrote decoded
  data over the bottom of linear memory. The lock moves to the patched release;
  nothing in the code changes.
- **Thirteen zstd advisories assessed as not affecting this project**
  (RUSTSEC-2026-0391, -0395 to -0406). zstd reaches the lock only through
  parquet 59, behind the optional `arrow` feature, which calls nothing but the
  `zstd::bulk` API -- one-shot `compress2` / `decompress` -- with zstd's
  default features off, so zstd runs with no features and zstd-safe with only
  `std`. The flaws sit in the stream encoders and decoders, the
  `experimental`, `seekable`, `zstdmt` and `zdict_builder` code paths, and
  legacy-frame streaming. The fixes need zstd 0.14 and zstd-safe 8, which
  parquet 59 cannot take; the exceptions in `osv-scanner.toml` carry the
  reasoning per advisory and go with the move to parquet 60.

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` moves from
  1.0 to 2.0, the formula-audit release of the indicator core; the exact pin on
  `wickra-backtest-core` moves from =0.1.9 to =0.2.0; every tracked lockfile
  follows. Indicators the audit corrected return the values of their published
  definitions; wickra's changelog lists them, with the warmup changes and the
  new defaults.

## [0.1.4] - 2026-09-27

A follow-up release: the feature store and its bindings are unchanged. It pins
wickra-backtest 0.1.9, whose strategy-spec schema is now generated by schemars
1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest-core`
  moves from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the
  family crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27
  (new), `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

### Fixed

- **A release finished by a re-run keeps its sources and javadoc jars.** When
  Maven Central already has the version, the Java job skips the deploy and
  builds the jars for the release page itself. That build ran without the
  release profile, which is what attaches the sources and javadoc jars, so such
  a page would have lacked the two that a normal release carries. It now builds
  with the profile; signing and upload lie past the package phase and do not
  run.

## [0.1.3] - 2026-09-23

A maintenance release: the feature store and its bindings are unchanged. It
publishes the refreshed dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.1.7
  -> =0.1.8 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 72 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `wasip2`, `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The Go install line names the published module.** The badge and `go get`
  in `README.md` and `bindings/go/README.md` pointed at the in-repo path
  `github.com/wickra-lib/wickra-feature-store/bindings/go`, which the Go proxy never
  serves; they now name the mirror `github.com/wickra-lib/wickra-feature-store-go`, as the
  other bindings' READMEs do.

## [0.1.2] - 2026-09-17

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Family pins follow the owners' releases:** wickra-backtest-core =0.1.6 -> =0.1.7. No code of this repository changes; the engine it links is the one those releases ship.
- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest-core 0.1.6.** The pin moves from `=0.1.4` to the release
  the family is on; the lock follows. A cross-repo scan lined the 24 wickra-lib
  repositories up, and the rest is what this one spelled differently: the fuzz
  job runs the family's pinned `nightly-2026-07-01` rather than a rolling
  nightly, and the example job's `dotnet-version` reads `8.0.x`.

### Changed

- **wickra-backtest-core 0.1.6.** The pin moves from `=0.1.4` to the release
  the family is on; the lock follows. A cross-repo scan lined the 24 wickra-lib
  repositories up, and the rest is what this one spelled differently: the fuzz
  job runs the family's pinned `nightly-2026-07-01` rather than a rolling
  nightly, and the example job's `dotnet-version` reads `8.0.x`.

### Changed

- **uv 0.12.15 for the lockfile script.** `scripts/update-lockfiles.sh`
  bootstraps 0.12.15 (was 0.12.13); the pin and all four release
  checksums move together, taken from the release's `.sha256` files.

## [0.1.1] - 2026-09-14

### Fixed

- **The R package installs on macOS and Windows.** r-universe built the
  first release on every platform and failed on ten of thirteen: the package
  object linked the C ABI library but nothing bundled it, so macOS could not
  load `@rpath/libwickra_*.dylib`, and `Makevars.win` still expected the
  header and library through environment variables that r-universe never
  sets, so the Windows link found no symbols at all. The package is in the
  family's form now: `configure` / `configure.win` stage the library into
  `src/`, `install.libs.R` bundles it beside the package object (the DLL under
  its `_abi` name, the dylib and the `.so`), `Makevars.win` links the import
  library `configure.win` builds, a shipped `tests/smoke.R` runs inside the
  tarball, and `DESCRIPTION` states the R floor.

## [0.1.0] - 2026-09-14

### Fixed

- **CI is green again.** The napi glue (`bindings/node/index.js`) was stale
  against the locked CLI, so the in-sync check failed on every Node job; it
  is regenerated.
- **The Maven Central publish is idempotent, and waits as long as Central
  takes.** A sibling's first release deployed successfully and still went red:
  Central published after the plugin's default 30-minute wait had expired,
  and a rerun could only fail on the duplicate. The release workflow now skips
  a version already on Central, the plugin waits up to two hours
  (`waitMaxTime`), and the job has the budget for it.
- **The engine pins are exact** (`wickra-backtest = "=0.1.4"`, and the
  exchange client where it is used), as the released siblings pin them, so a
  newer patch on one side cannot leave two copies of the engine in one graph.
- zizmor's `self-repository` note is a documented policy (`.github/zizmor.yml`)
  rather than an open alert per workflow; uv 0.12.13 for the lockfile script;
  the C# test packages are the family's (Microsoft.NET.Test.Sdk 18.9.0,
  xunit.runner.visualstudio 4.0.0).
- **The Python 3.9 CI row runs without pytest.** pytest 9.x requires 3.10,
  so that row could only pin 8.4.2, below the fix for GHSA-6w46-j5rx-g56g
  with no backport. The 3.9 lock carries maturin only, and the row runs the
  same test modules through `bindings/python/tests/run_without_pytest.py`
  (plain functions, plain asserts); 3.10 and up run them under pytest as
  before.
- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, which would have left the `wasm-release`
  job red on every build. The r-universe wasm image ships cargo and
  emscripten, so `configure` now builds the C ABI staticlib from the release
  tag's source for `wasm32-unknown-emscripten` right there and links it into
  the package object, the way the released siblings do.
- **The exported R functions are documented.** `wkfeaturestore_new`, `wkfeaturestore_command`
  and `wkfeaturestore_version` carried roxygen comments but no generated `man/` pages,
  which `R CMD check` reports as a WARNING on every platform.
- **The core crate carried a name the release could not upload.**
  `feature-store-core` is outside the org's crates.io token scope, which
  creates new crates under the `wickra-` prefix only; `cargo publish` on it
  returns 403 at upload while `--dry-run` passes, and because the publish jobs
  run in parallel the release would have landed on PyPI, npm, NuGet, Maven
  Central and the Go mirror without ever reaching crates.io. The core is now
  `wickra-feature-store-core`, the shape of every released sibling. The
  directory keeps its name; only the package and the
  `wickra_feature_store_core` path moved. The same audit ran across the family
  (xray paid for this with its first tag).

- **The napi bump split a crate in two and the build stopped.**
  `napi-derive-backend` 6.1.3 pulls `convert_case` 0.12 while `napi-derive`
  3.6.3 still uses 0.11, and two versions of a crate are two unrelated types --
  so `napi-derive` itself failed to compile, taking the node binding, the clippy
  job and every `cargo build --workspace` row down with it. Held at 6.1.2, which
  is what the screener runs.

- **`cargo-deny` was set to warn about duplicated crates, so it noted that split
  and moved on.** It is an error now. Only four duplicates exist across this
  workspace and each is a crate part-way through a major release reached through
  two ecosystems; they are skipped by name with the reason recorded, so a fifth
  still fails. Verified by putting 6.1.3 back and watching the check fail on
  `convert_case` before the compiler ever ran.

- **`actionlint` failed on five shell constructs the screener had already
  fixed.** `a && b || c` is not if-then-else -- when the publish succeeded but
  the echo failed, the fallback branch ran and reported "already published";
  `local pkg=$(basename …)` and `export PATH="$(cygpath …)"` hide the command's
  exit status behind `local`/`export`; and an asset count taken from `ls` breaks
  on a filename containing a newline. The runner-label config the linter needs
  for `windows-11-arm` was missing too.

- **`js-yaml` was a runtime dependency of the published npm package.** It was
  added to `dependencies` to force the transitive copy off 4.3.0, the version
  osv-scanner flagged -- but `dependencies` is what every consumer of
  `wickra-feature-store` installs, and nothing in the binding imports it. The
  six sibling packages declare no runtime dependency at all. It is gone; the
  same 4.3.2 now arrives dev-only through `@napi-rs/cli`, which is where the
  other six get it.

- **The C++ example now goes through the C++ hull.** It called the C functions
  directly and rebuilt the two-call length protocol by hand -- the very thing
  `wickra_feature_store.hpp` exists to remove -- which left the shipped C++
  surface built by nothing. Verified by running both: the C and C++ examples
  print byte-identical output.

- **Every C++ hull used the include guard `WICKRA_SCREENER_HPP`.** The C headers
  beside them are guarded correctly; only the `.hpp` files shared one name, so
  including two of the family's headers in the same translation unit dropped the
  second silently. Proven by compiling a file that includes two of them and
  names a class from each: `'Env' is not a member of 'wickra'`. All seven now
  compile standalone and together.

- **The hull's usage example could not run.** It showed a spec shaped
  `{"universe":[...]}` and `{"cmd":"scan"}`, the screener's, which this core
  rejects twice over. It now shows this repository's own spec fields and one of
  its own commands.

- **The issue and pull-request templates asked for a `ScanSpec`**, a type this
  repository does not have, so a contributor was asked to attach something that
  does not exist. `GOVERNANCE.md`, `SUPPORT.md` and `CONTRIBUTING.md` carried
  the same substitution, along with the screener's "condition schema" for a core
  that has no conditions.

- **The R `configure` scripts still defined `wkscreen_download`**, the last
  trace of the screener's prefix — the CI-visible half of which already had to
  be fixed once.

- **Dependabot watched directories that do not exist**, so it reported nothing
  and the silence read as calm. The `pip` ecosystem did not cover
  `/.github/requirements` and the `npm` one did not cover `/examples/node`,
  though both manifests are here.

- **`release.yml` overwrote the binding READMEs before packing.** Three steps
  copied the root README over `bindings/python/README.md` (wheel and sdist) and
  `bindings/node/README.md`. They date from when the bindings had no README of
  their own; they do now, one per registry, and `check_readme_links.py` exists to
  keep their links absolute because a relative link is dead on PyPI and npm. The
  copy threw that away and shipped the root README, whose links are relative by
  design. The remaining relative links in the C, C#, Go and WASM READMEs are
  absolute now.

- **The Python wheel would have shipped without its licence texts.**
  `bindings/python/` carried neither `LICENSE-MIT` nor `LICENSE-APACHE`, so
  maturin had nothing to include, while every crate and the release archive
  carry both.

- **`SECURITY.md` named a support policy for releases that do not exist yet.**
  It promised fixes for "the latest `0.x` release line" where there is no
  released line; it now says plainly that nothing is published and names `0.1.0`
  as the first version that will be.

- **The bench could not measure the sequential path it advertises.** It took the
  core with default features on -- and `default = ["parallel"]` -- so its own
  `parallel` feature was a no-op and `--no-default-features` changed nothing. In
  the feature store the manifest comment even said "default features off
  (inherited from the workspace edge)", which the workspace edge did not do.

- **Three places still carried 514** after the headline count was corrected to
  497: the workspace manifest's own comment, the npm package description and
  the core crate's module docs.

- **The Ecosystem section repeated two claims their own repositories had already
  corrected**: DARWIN at "millions of backtests per second" across "the
  514-indicator space", where its benchmark says hundreds of thousands over the
  registry, and GENOME as "a 514-dim live vector", where the dimension is
  whatever the spec's feature list names.

- **Indicators that read a side feed produced nothing, silently.**
  `IndicatorSet::update` hardcoded the reference series, derivatives tick,
  order book, trades and cross-section to absent, so an indicator needing
  any of them resolved, ticked, and returned nothing every bar. The column
  was `null` for its whole length while a misspelt name failed loudly.
  Measured before the fix: `Microprice`, `FundingRate`,
  `CumulativeVolumeDelta` and `EffectiveSpread` each produced 0 of 288
  finite values and no error.

- **Every example that crosses the JSON boundary sent the wrong field name
  for the bar timestamp.** The wire contract is `ts`; all eight sent
  `time`, which is the native Rust `Candle` field and only the Rust example
  sees it. They failed at run time with `data did not match any variant of
  untagged enum SymbolInputDoc`; no job ran them, so nothing noticed.

- **The C++ hull could not be compiled by its own build.** It requires
  C++17 (`std::string::data()` returning `char*`); `examples/c/CMakeLists.txt`
  asked for C++14. Nothing compiled it, so nothing found out.

- **The microstructure golden fixture pinned nothing it was named for.** It
  blessed `Vwap` and `Obv`, both candle-driven. The advertised order-flow,
  funding and liquidation metrics had no fixture at all.

### Added

- **Side feeds.** `SymbolSeries` carries the batch form (parallel arrays,
  one entry per candle, mirroring `wickra-backtest`'s `RunRequest`) and a
  `push` carries the per-bar form (`StepFeeds`, reused verbatim). The bare
  candle array still works — `SymbolInput` is untagged, so every existing
  spec, fixture and binding payload is unchanged.

- **A feed check that refuses rather than answers.**
  `FeatureSpec::check_feeds` rejects a spec whose column needs a feed the
  build cannot supply, naming the indicator and the feed; a feed whose
  length differs from the candle count is an error rather than a fold that
  runs out part-way.

- **A fed golden corpus.** `golden/data-feeds.json`, generated
  deterministically by `golden/generate_feeds.py`, plus five `feeds_*`
  specs covering one feed family each. Their blessed output carries real
  values, and every binding runs them.

- **Tests for the C binding**, which had none: streaming-equals-batch in C
  and C++, and a golden test holding all ten specs byte-identical from C.

- The blueprint scaffold: `LICENSES/`, `docs/README.md`, the five long-form
  issue templates, the CodeQL config, the actionlint and CodSpeed
  workflows, the five check scripts, a C++ hull, licence copies in every
  published crate and npm package, and dependabot coverage for the fuzz
  workspace and the Go example.

- CI gains `osv`, `links`, `binding-surface`, `semver`, `fuzz-smoke`,
  `examples` and `python-wheel-container-smoke`; the release pipeline gains
  the `gate` and `guard` jobs, provenance over the nupkg, jar and C ABI
  archives, a Maven artifact on the release page, and a Go mirror that
  builds before it publishes.

### Changed

- **The family pins move to the published releases.**
  `wickra-backtest-core` comes from crates.io at 0.1.4 rather than a git
  rev 130 commits behind, and `wickra-core`/`wickra-data` rise from 0.9 to
  1.0, so the tree carries one set of indicator types rather than two that
  share none.

- **The headline count is 497, not 514.** 514 is the indicator catalogue;
  497 is what the registry resolves by name, which is the number a reader
  can actually build a feature column from.

### Added

- Repository scaffolding: Cargo workspace, supply-chain configuration
  (`deny.toml`, `osv-scanner.toml`, `lychee.toml`), lint configuration
  (`clippy.toml`), `repo-metadata.toml`, governance docs, the `.github` tree
  (issue/PR templates, `setup-rust`, `sync-metadata.py`, dependabot), and dual
  `MIT OR Apache-2.0` licensing.
- `wickra-feature-store-core`: the data-driven core. A serde `FeatureSpec` (indicator /
  price / microstructure features, forward-return / triple-barrier labels,
  optional z-score / min-max scaling, warmup and trailing-window policies) is
  folded over each symbol's history into a deterministic `FeatureMatrix`, in
  parallel (rayon) or sequentially (the WASM path), byte-for-byte identical.
  Output as JSON, CSV, and — with the `arrow` feature — Apache Arrow / Parquet.
- `wickra-feature-store` reference CLI: build a matrix from a directory of CSVs
  or a JSON dataset on stdin, in any output format.
- Ten-language binding surface over a JSON-over-C-ABI hub: Rust, Python,
  Node.js and WASM natively, plus C, C++, C#, Go, Java and R, each with a
  `FeatureStore` handle exposing `command(json) -> json` and `version`.
- Golden corpus (`golden/`) pinning canonical specs to expected matrices, shared
  as a byte-for-byte cross-language parity suite.
- Runnable examples for every language, criterion benchmarks, fuzz targets, and
  the CI, nightly-benchmark and tagged-release workflows.
- Documentation: `docs/FEATURES.md`, `LABELS.md`, `SCALING.md`, `STREAMING.md`,
  `OUTPUT_FORMATS.md` and `Cookbook.md`.

[Unreleased]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-feature-store/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-feature-store/releases/tag/v0.1.0
