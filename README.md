# RMI Protocol Demo

A distributed calculator that demonstrates Java RMI (Remote Method
Invocation). A JavaFX calculator client sends the expression you type to a
server over RMI, the server evaluates it, and the result comes back to the
client's display.

The project is a multi-module Gradle build:

| Module | What it is |
|---|---|
| `common` | `ComputeEngineInterface`, the remote interface shared by both sides |
| `server` | `ComputeEngine`, which evaluates expressions, and `Main`, which starts an RMI registry on port **8080** and binds the engine as `compute` |
| `client` | JavaFX calculator UI that looks up `compute` and calls it |

## Requirements

- JDK 21
- Nothing else: the Gradle wrapper and JavaFX are downloaded by the build

## Get the code

```bash
git clone https://github.com/NinjaShadowBoy/RMI-Protocol.git
cd RMI-Protocol
chmod +x gradlew      # macOS/Linux: the wrapper is not marked executable in git
```

## 1. Start the server

```bash
./gradlew :server:classes
java -cp server/build/classes/java/main:common/build/classes/java/main \
  com.sji.rmiprotocoldemo.server.Main
```

On Windows, use `gradlew.bat` and separate the classpath with `;` instead of
`:`. The server prints the address it is listening on, for example
`rmi://192.168.1.10:8080/compute`. Leave it running.

You can also open the project in IntelliJ IDEA and run
`server/src/main/java/com/sji/rmiprotocoldemo/server/Main.java` directly.

## 2. Point the client at the server

The server address is set in
`client/src/main/java/com/sji/rmiprotocoldemo/client/CalculatorController.java`:

```java
private final String IP_ADD = "192.168.200.1";
```

Change it to the IP the server printed (or `127.0.0.1` if both run on the
same machine).

## 3. Start the client

```bash
./gradlew :client:run
```

Type an expression on the calculator and press `=`: the expression is
evaluated on the server.

`./gradlew :client:jlinkZip` packages the client as a self-contained runtime
image in `client/build/distributions/`.
