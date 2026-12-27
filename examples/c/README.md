# Wickra Exchange — C / C++ examples

A replay in C and a paper trade in C++, both offline and both on the plain header
[`wickra_exchange.h`](../../bindings/c/include/wickra_exchange.h).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-exchange-c --release
```

CMake takes it from `target/release/`.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/replay.c -I bindings/c/include -L target/release -lwickra_exchange -lm -o replay
LD_LIBRARY_PATH=target/release ./replay        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/replay.c -I bindings/c/include target/release/wickra_exchange.dll -lm -o replay.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `paper.cpp` | Paper-trading example from C++ (the header is `extern "C"` under __cplusplus). |
| `replay.c` | Replay-parity example: a recorded tape drives a signal that fills on the book. |

## Usage shape

Open an account (`wickra_paper_new`, `wickra_replay_new`, `wickra_connect`), loop
over `wickra_exchange_poll`, place orders into a `WickraOrder` on your stack, free
the account. Each call returns `WICKRA_OK` or a negative code; the examples assert
on it, which makes them the C tests of `ctest` too. More in
[`bindings/c/README.md`](../../bindings/c/README.md).
