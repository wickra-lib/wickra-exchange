# Wickra Exchange examples — Java

`PaperTrade.java` is started as a source file, without compiling it first. It wants
the classes of the [Java binding](../../bindings/java) and the directory of the
native client:

```bash
cargo build -p wickra-exchange-c --release
mvn -f bindings/java package -DskipTests
```

## Run

```bash
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir=target/release \
     -cp bindings/java/target/classes examples/java/PaperTrade.java
```

## The examples

| Example | What it does |
|---------|--------------|
| `PaperTrade.java` | Opens a paper account in a try-with-resources block, sets BTC/USDT to 20 000 and buys one. |
