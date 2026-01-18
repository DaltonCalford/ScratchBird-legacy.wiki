# Network and Listeners

ScratchBird exposes dedicated listeners per protocol and hands off sockets to
parser workers. The listener is untrusted and never parses SQL.

## Primary Specs

- `../../docs/specifications/network/NETWORK_LISTENER_AND_PARSER_POOL_SPEC.md`
- `../../docs/specifications/network/NETWORK_LAYER_SPEC.md`
- `../../docs/specifications/wire_protocols/README.md`
- `../../docs/specifications/wire_protocols/scratchbird_native_wire_protocol.md`
