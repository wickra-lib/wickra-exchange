# Wickra Exchange examples — Go

`paper_trade.go` imports the released module, not this checkout, and there is no
`go.mod` beside it. Copy it into a module of your own; everything it needs,
the compiled client included, comes with `go get`:

```bash
mkdir paper && cd paper && go mod init paper
cp ../examples/go/paper_trade.go .
go get github.com/wickra-lib/wickra-exchange-go
```

## Run

```bash
go run paper_trade.go
```

## The examples

| Example | What it does |
|---------|--------------|
| `paper_trade.go` | One market buy with 1 bp maker, 5 bp taker fee and 10 bp slippage; prints the average price it filled at and the BTC balance. |

To run it against the [Go binding](../../bindings/go) as it is in this repository,
add a `replace` line for that directory and put the library into its `lib/`.
