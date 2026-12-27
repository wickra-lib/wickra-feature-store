# Wickra Feature Store examples — Java

`BuildFeatures.java` asks the [Java binding](../../bindings/java) for a matrix over two
symbols. Two builds come first, the core with Cargo and the classes with Maven:

```bash
cargo build -p wickra-feature-store-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/BuildFeatures.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" BuildFeatures
```

Use `;` in the class path on Windows. A project that takes the binding from Maven Central
drops `-Dnative.lib.dir`.

## The examples

| Example | What it does |
|---------|--------------|
| `BuildFeatures.java` | Concatenates the command, prints the answer. |
