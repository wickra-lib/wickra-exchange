<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Exchange — streaming-native crypto-exchange connectivity: one typed API over the ten largest exchanges, across nine languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/ci.svg)](https://github.com/wickra-lib/wickra-exchange/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-exchange)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-exchange)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/license.svg)](https://github.com/wickra-lib/wickra-exchange#license)

# Wickra Exchange — Java

---

**One typed API. Ten exchanges. Nine languages — for Java. `org.wickra:wickra-exchange` — prebuilt native library inside the jar, no JNI, no system dependencies.**

JVM bindings for [`wickra-exchange`](https://github.com/wickra-lib/wickra-exchange)
over the Wickra C ABI via the Java FFM (Panama) API — no JNI. One synchronous,
pull-based API over the ten largest crypto exchanges, plus offline paper and
replay simulators that share the same API.

## Requirements

- **Java 22 or later**; start your bot with `java --enable-native-access=ALL-UNNAMED`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-exchange</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-exchange:0.2.3")
```

The client is inside the jar; `-Dnative.lib.dir=<dir>` makes it load one you built.
`paper`, `replayTrades` and `connect` are factories of one class, `Exchange`.

## Quick start

```java
import org.wickra.exchange.Exchange;
import java.util.Map;

try (Exchange ex = Exchange.paper(Map.of("USDT", 100_000.0), 0, 5, 0)) {
    ex.setPrice("BTC/USDT", 20_000.0);
    var order = ex.placeMarket("BTC/USDT", Exchange.Side.BUY, 1.0);
    System.out.println(order.status());        // FILLED
    System.out.println(ex.balance("BTC"));      // 1.0
}
```

## Benchmark

Java has the dearest ticker of the table, 1 471 ns, and an order takes 3 150 ns,
2.3 µs over Rust. That is still some three hundred thousand paper orders a second,
far beyond what a venue accepts. See
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-exchange/blob/main/BENCHMARKS.md#what-a-binding-costs).

## Documentation

- **Java API page:** <https://exchange.wickra.org/api/java>
- **Example:** [`examples/java/PaperTrade.java`](https://github.com/wickra-lib/wickra-exchange/blob/main/examples/java/PaperTrade.java), run as a single source file
- **Keys, passphrases, signatures per venue:** [AUTH.md](https://github.com/wickra-lib/wickra-exchange/blob/main/docs/AUTH.md)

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
