The Cardano node is able to send its metrics for an external process using `TraceForwarderBK` plugin, and the external process is able to receive these metrics using `TraceAcceptorBK` plugin. This guide describes the `TraceForwarderBK`/`TraceAcceptorBK` protocol.

## Protocol

`TraceForwarderBK` plugin sends its metrics as a pair of `ByteString`s:

1. hostname,
2. list of `LogObject`s:

The hostname is a `ByteString` containing the name of host (for example, "linux") encoded in UTF-8 ([source code](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/plugins/backend-trace-forwarder/src/Cardano/BM/Backend/TraceForwarder.lhs#L256)).

The list of `LogObject`s is a `ByteString` conaining `[LogObject a]` encoded to JSON as UTF-8 ([source code](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/plugins/backend-trace-forwarder/src/Cardano/BM/Backend/TraceForwarder.lhs#L260)).

## Links

1. `LogObject a` [definition](https://github.com/input-output-hk/iohk-monitoring-framework/blob/e6be772eacb9a92d4e145f66fa1be37e99fddd28/iohk-monitoring/src/Cardano/BM/Data/LogItem.lhs#L68-L72).
2. `TraceForwarderBK` [plugin](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-forwarder).
3. `TraceAcceptorBK` [plugin](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-acceptor).