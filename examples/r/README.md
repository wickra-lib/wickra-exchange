# Wickra Exchange examples — R

Fifteen lines of `wickraexchange`: a paper account, one order, the balances.
Install the package from r-universe, or this checkout's
[binding](../../bindings/r) against a client you built:

```bash
cargo build -p wickra-exchange-c --release
WKEX_INC="$PWD/bindings/c/include" WKEX_LIB="$PWD/target/release" R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/paper_trade.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `paper_trade.R` | Buys one BTC for paper USDT and shows what fees and slippage left over. |
