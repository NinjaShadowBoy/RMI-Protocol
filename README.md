# RMI Protocol Demo

A distributed calculator I built for a course at Saint Jean Ingénieur (`com.sji`) to practice Java RMI (Remote Method Invocation). The JavaFX client sends the expression you type to a remote server over RMI, the server evaluates it, and the result comes back to the UI.

## Modules

| Module | Role |
| --- | --- |
| `common` | Shared `ComputeEngineInterface` remote interface |
| `server` | `ComputeEngine` evaluator and `Main`, which starts an RMI registry on port `8080` and binds `compute` |
| `client` | JavaFX calculator UI that looks up `compute` |

## Run it

You need JDK 21 (Gradle and JavaFX are fetched automatically).

```bash
git clone https://github.com/NinjaShadowBoy/RMI-Protocol.git
cd RMI-Protocol
chmod +x gradlew
```

1. **Start the server:**

```bash
./gradlew :server:classes
java -cp server/build/classes/java/main:common/build/classes/java/main \
  com.sji.rmiprotocoldemo.server.Main
```

(On Windows, use `gradlew.bat` and `;` instead of `:`.) It prints the address it bound to, such as `rmi://192.168.1.10:8080/compute`. You can also run `server/src/main/java/com/sji/rmiprotocoldemo/server/Main.java` directly from IntelliJ IDEA.

2. **Point the client at the server:** update `IP_ADD` in `client/src/main/java/com/sji/rmiprotocoldemo/client/CalculatorController.java` (currently `"192.168.200.1"`) to match the server IP, or `"127.0.0.1"` if both run locally.

3. **Start the client:**

```bash
./gradlew :client:run
```

You can also package the client runtime image with `./gradlew :client:jlinkZip` (output in `client/build/distributions/`).
