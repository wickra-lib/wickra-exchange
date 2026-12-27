<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Exchange — streaming-native crypto-exchange connectivity: one typed API over the ten largest exchanges, across nine languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/ci.svg)](https://github.com/wickra-lib/wickra-exchange/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-exchange)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/npm.svg)](https://www.npmjs.com/package/wickra-exchange)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-exchange/license.svg)](https://github.com/wickra-lib/wickra-exchange#license)

# Wickra Exchange — Node.js

---

**One typed API. Ten exchanges. Nine languages — for Node.js. `npm install wickra-exchange` — prebuilt native binary, no system dependencies.**

Node.js bindings for [`wickra-exchange`](https://github.com/wickra-lib/wickra-exchange):
streaming-native, unified connectivity for the ten largest crypto exchanges, with
offline paper and replay simulators that share the exact same API.

## Install

```bash
npm install wickra-exchange     # Node.js 22 or newer
```

### Building from this repository (contributors)

```bash
npm install
npm run build   # regenerates index.js, index.d.ts and the native .node
npm test
```

Licensed under `MIT OR Apache-2.0`.

## Quick start

```js
const { Exchange, Credentials, OrderRequest } = require("wickra-exchange");

// Offline paper account — deterministic, network-free.
const ex = Exchange.paper({ USDT: 100000 }, 1, 5); // maker/taker bps
ex.setPrice("BTC/USDT", 20000);
const order = ex.placeOrder(OrderRequest.marketBuy("BTC/USDT", 1));
console.log(order.status); // "filled"
console.log(ex.balances());

// Replay a recorded tape through the same API:
const rex = Exchange.replayTrades("BTC/USDT", [100, 101, 110], { USDT: 10000 });
let events;
while ((events = rex.pollEvents()).length) {
  for (const event of events) {
    // drive your strategy
  }
}

// Live venue (needs API keys):
//   const creds = new Credentials("key", "secret");
//   const live = Exchange.connect("binance", creds);
```

`paper`, `replayTrades` and `connect` all return an `Exchange`. Write the strategy
against that and choose the backend from an environment variable.

## Benchmark

From Node a paper order takes 2 669 ns and a ticker 1 467 ns, 1.8 µs per order more
than inside Rust. Decoding one trade frame of a stream costs the core 0.85 µs
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-exchange/blob/main/BENCHMARKS.md)).

## Documentation

- **API page:** <https://exchange.wickra.org/api/node>
- **Example:** [`examples/node/paper_trade.js`](https://github.com/wickra-lib/wickra-exchange/blob/main/examples/node/paper_trade.js)
- **Coming from ccxt:** the [migration guide](https://github.com/wickra-lib/wickra-exchange/blob/main/docs/ccxt-migration.md) maps its calls to these
- **In a page:** [`wickra-exchange-wasm`](https://www.npmjs.com/package/wickra-exchange-wasm) has the paper and replay accounts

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
