# Wickra Feature Store examples — C#

`BuildFeatures/Program.cs` turns two arrays of closing prices into a labelled matrix with
the [C# binding](../../bindings/csharp). The core comes from your checkout, so build it
once:

```bash
cargo build -p wickra-feature-store-c --release
```

## Run

```bash
dotnet run --project examples/csharp/BuildFeatures
```

## The examples

| Example | What it does |
|---------|--------------|
| `BuildFeatures/Program.cs` | Reads the number of rows from the JSON and prints all of it. |
