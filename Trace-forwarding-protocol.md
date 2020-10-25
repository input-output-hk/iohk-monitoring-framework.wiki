The Cardano node is able to send its metrics for an external process using `TraceForwarderBK` plugin, and the external process is able to receive these metrics using `TraceAcceptorBK` plugin. This guide describes the `TraceForwarderBK`/`TraceAcceptorBK` protocol.

## Protocol

`TraceForwarderBK` plugin sends its metrics as a pair of `ByteString`s (to be precise, `Data.ByteString.Char8`):

1. hostname,
2. list of `LogObject`s:

The hostname is a `ByteString` containing the name of host (for example, "linux") encoded in UTF-8 ([source code](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/plugins/backend-trace-forwarder/src/Cardano/BM/Backend/TraceForwarder.lhs#L256)).

The list of `LogObject`s is a `ByteString` conaining `[LogObject a]` encoded to JSON as UTF-8 ([source code](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/plugins/backend-trace-forwarder/src/Cardano/BM/Backend/TraceForwarder.lhs#L260)).

## Example

```
linux
[{"loname":"cardano.node.release","locontent":{"kind":"LogMessage","message":"ByronProtocol"},"lometa":{"tstamp":"2020-08-11T15:04:32.354943121Z","hostname":"linux","severity":"Notice","privacy":"Public","tid":"48"}},{"loname":"cardano.node.version","locontent":{"kind":"LogMessage","message":"1.18.0"},"lometa":{"tstamp":"2020-08-11T15:04:32.354943121Z","hostname":"linux","severity":"Notice","privacy":"Public","tid":"48"}},{"loname":"cardano.node.commit","locontent":{"kind":"LogMessage","message":"a0eb636"},"lometa":{"tstamp":"2020-08-11T15:04:32.354943121Z","hostname":"linux","severity":"Notice","privacy":"Public","tid":"48"}}]
```

## Links

1. `Data.ByteString.Char8` [module](https://hackage.haskell.org/package/bytestring-0.11.0.0/docs/Data-ByteString-Char8.html).
2. `LogObject a` [definition](https://github.com/input-output-hk/iohk-monitoring-framework/blob/e6be772eacb9a92d4e145f66fa1be37e99fddd28/iohk-monitoring/src/Cardano/BM/Data/LogItem.lhs#L68-L72).
3. `TraceForwarderBK` [plugin](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-forwarder).
4. `TraceAcceptorBK` [plugin](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-acceptor).