# Wickra Exchange WASM examples

`paper_trade.html` is a page with three fields and a button. A click opens a fresh
paper account in the [WebAssembly package](../../bindings/wasm), sets the mark
price, sends one market buy, and shows the fill, the balances and the events. No
venue is contacted: a browser has no TCP sockets, so this package has none of the
live clients.

## Build

The page imports `bindings/wasm/pkg/` and awaits `init()`, which is the `web`
target:

```bash
wasm-pack build bindings/wasm --target web
```

## Serve

```bash
python -m http.server 8000      # from the repository root
# http://localhost:8000/examples/wasm/paper_trade.html
```

## Demos

| Demo | What it shows |
|------|---------------|
| `paper_trade.html` | How fee and slippage move the average price away from the mark. CI checks the syntax of its script. |

## See also

- [`examples/node/paper_trade.js`](../node/paper_trade.js) — the same trade on the package that can also connect.
- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — which calls exist here and which do not.
