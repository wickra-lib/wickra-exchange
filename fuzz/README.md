# Fuzzing Wickra Exchange

[`cargo-fuzz`](https://rust-fuzz.github.io/book/cargo-fuzz.html) harnesses for
the entry points that take input from somewhere other than the caller: a venue's
JSON, a WebSocket frame, a symbol string, a credential. Everything a remote
server can put on the wire is untrusted, and none of it may panic across the C
ABI, where a panic is undefined behaviour.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01   # the version CI fuzzes with
```

## Targets

| Target | What it exercises |
| --- | --- |
| `response_parse` | The JSON response-parsing path: arbitrary bytes are fed to serde deserialization of the public wire types and to the decimal parser. |
| `credentials_parse` | Credential construction/validation and symbol parsing with arbitrary strings. |
| `filter_round` | The instrument-filter rounding with a value and realistic (step, tick) increments. |
| `ws_frame` | The WebSocket-frame parsing path: arbitrary text frames are deserialized into the public streaming event types. |
| `orderbook_diff` | The local order-book maintenance: apply an arbitrary snapshot, then a stream of arbitrary diffs. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu response_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu credentials_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu filter_round
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu ws_frame
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu orderbook_diff
```

`response_parse` and `ws_frame` deserve the long runs, hours rather than minutes.
CI gives each target 30 seconds:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu response_parse -- -max_total_time=30
```

A frame that makes no sense has to end as an `Err` the bot can log. A bot that
aborts on one leaves its open orders behind at the venue.
