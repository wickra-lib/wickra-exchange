# Wickra Exchange examples — C#

`Program.cs` opens a paper account with 100 000 USDT, buys one BTC at market and
prints the fill. It references the [C# binding](../../bindings/csharp) as a
project, which needs the native client built and findable:

```bash
cargo build -p wickra-exchange-c --release
export LD_LIBRARY_PATH="$PWD/target/release"     # Windows: add it to PATH
```

## Run

```bash
dotnet run --project examples/csharp
```

## The examples

| Example | What it does |
|---------|--------------|
| `Program.cs` | The paper trade, no keys and no network. CI builds it. |
