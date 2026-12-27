<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Exchange — streaming-native crypto-exchange connectivity: one typed API over the ten largest exchanges, across nine languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/ci.svg)](https://github.com/wickra-lib/wickra-exchange/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-exchange)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/license.svg)](https://github.com/wickra-lib/wickra-exchange#license)

# Wickra Exchange — R

---

**One typed API. Ten exchanges. Nine languages — for R. `install.packages("wickraexchange", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

R bindings for [`wickra-exchange`](https://github.com/wickra-lib/wickra-exchange)
over the Wickra C ABI (`.Call`): one synchronous, pull-based API over the ten
largest crypto exchanges, plus offline paper and replay simulators that share the
same API.

## Install

From r-universe:

```r
install.packages("wickraexchange", repos = "https://wickra-lib.r-universe.dev")
```

The `.Call` glue is compiled on your machine, so Windows needs Rtools.

In the browser (webR, r-universe's WebAssembly build) the package installs and loads, but it
cannot run: it is a network client, and webR has no sockets. Every call says so; the offline
paper and replay simulators run in the browser as the `wickra-exchange-wasm` npm package.

`configure` fetches the C ABI for your platform from the GitHub release matching
this package's version, stages it into `src/`, and `install.libs.R` bundles it
beside the compiled object — so the installed package carries its own native
library and needs nothing on `LD_LIBRARY_PATH`, `DYLD_LIBRARY_PATH` or `PATH`.

To build against a locally built C ABI instead — after
`cargo build -p wickra-exchange-c --release` — point `WKEX_INC` at the header
directory and `WKEX_LIB` at the library directory, and `configure` uses those
rather than downloading:

```sh
WKEX_INC=/path/to/bindings/c/include \
WKEX_LIB=/path/to/target/release \
  R CMD INSTALL bindings/r
```

A session starts with `wkex_paper`, a replay or a connection, and every other
`wkex_*` function takes the object that returns.

## Quick start

```r
library(wickraexchange)

ex <- wkex_paper(c(USDT = 100000), taker_bps = 5)
wkex_set_price(ex, "BTC/USDT", 20000)
order <- wkex_place_market(ex, "BTC/USDT", "buy", 1)
order$status          # "filled"
wkex_balance(ex, "BTC")  # 1
```

## Benchmark

An order from R costs 3 203 ns on a paper account, the most of all the languages
measured, and a ticker 1 373 ns. Even so that is 2.4 µs over Rust, nothing beside a
round trip to a venue. `benchmarks/r` measures it, and
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-exchange/blob/main/BENCHMARKS.md#what-a-binding-costs)
explains it.

## Documentation

- **R API page:** <https://exchange.wickra.org/api/r>
- **Example:** [`examples/r/paper_trade.R`](https://github.com/wickra-lib/wickra-exchange/blob/main/examples/r/paper_trade.R)
- **Polling a stream from one thread:** [STREAMING.md](https://github.com/wickra-lib/wickra-exchange/blob/main/docs/STREAMING.md)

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
