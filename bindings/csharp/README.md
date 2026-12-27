<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Exchange — streaming-native crypto-exchange connectivity: one typed API over the ten largest exchanges, across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/ci.svg)](https://github.com/wickra-lib/wickra-exchange/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-exchange)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/nuget.svg)](https://www.nuget.org/packages/WickraExchange)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/license.svg)](https://github.com/wickra-lib/wickra-exchange#license)

# Wickra Exchange — C#

---

**One typed API. Ten exchanges. Eight languages — for C#. `dotnet add package WickraExchange` — prebuilt native library, no system dependencies.**

.NET bindings for [`wickra-exchange`](https://github.com/wickra-lib/wickra-exchange)
over the Wickra C ABI via P/Invoke. One synchronous, pull-based API over the ten
largest crypto exchanges, plus offline paper and replay simulators that share the
same API.

## Install

```bash
dotnet add package WickraExchange     # .NET 8 or later
```

`Exchange.Paper`, `Exchange.ReplayTrades` and `Exchange.Connect` return the same class,
so a bot tested against the first two needs one line changed to trade.

## Quick start

```csharp
using WickraExchange;
using System.Collections.Generic;

using var ex = Exchange.Paper(new Dictionary<string, double> { ["USDT"] = 100_000.0 },
                              makerBps: 0, takerBps: 5, slippageBps: 0);
ex.SetPrice("BTC/USDT", 20_000.0);
var order = ex.PlaceMarket("BTC/USDT", Side.Buy, 1.0);
Console.WriteLine(order.Status);        // Filled
Console.WriteLine(ex.Balance("BTC"));    // 1.0
```

## Benchmark

`PlaceMarket` on a paper account takes 1 385 ns from C#, against 824 ns inside
Rust, so reaching the client costs about 0.6 µs per order. `Ticker` alone is
448 ns. The other languages are in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-exchange/blob/main/BENCHMARKS.md#what-a-binding-costs).

## Documentation

- **C# API page:** <https://exchange.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Program.cs`](https://github.com/wickra-lib/wickra-exchange/blob/main/examples/csharp/Program.cs), a paper trade
- **Venues and symbols:** [EXCHANGES.md](https://github.com/wickra-lib/wickra-exchange/blob/main/docs/EXCHANGES.md); futures: [DERIVATIVES.md](https://github.com/wickra-lib/wickra-exchange/blob/main/docs/DERIVATIVES.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-exchange/blob/main/SECURITY.md>.

## Disclaimer

Not a trading system and not financial advice. This library connects to exchanges
and can place real orders that risk real capital; any such use is **entirely at
your own risk**. Authentication, order rounding, reconnect handling and rate
limiting can fail in ways that lose money — test against testnets, use
withdrawal-disabled keys, and review the code before trading. The software is
provided **as is**, without warranty of any kind; see the license files for the
full terms.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-exchange/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-exchange/blob/main/LICENSE-MIT) at your option.
