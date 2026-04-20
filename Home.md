# bun-enet Documentation

`bun-enet` is a Bun wrapper around the ENet C library. It gives you ENet's host, peer, channel, and packet model from TypeScript while keeping the API close to the native runtime.

## At a Glance

- Runtime: Bun only
- Support status: Windows is the documented and supported target today
- Address format: IPv4 string plus port, for example `address("127.0.0.1", 9000)`
- Core workflow: `initialize()` -> create a `Host` -> pump events with `service()` -> send `Packet`s through a `Peer`

## Pages

- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [Examples](Examples)

## Quick Start

```ts
import {
  ENetEventType,
  Host,
  Packet,
  address,
  initialize,
} from "bun-enet";

using runtime = initialize();

using server = Host.createServer({
  address: address("127.0.0.1", 9000),
  peers: 32,
  channels: 2,
});

using client = Host.createClient({
  peers: 1,
  channels: 2,
});

const peer = client.connect(address("127.0.0.1", 9000), { channels: 2 });
const deadline = Date.now() + 2_000;
let connected = false;

while (Date.now() < deadline && !connected) {
  using serverEvent = server.service(25);
  using clientEvent = client.service(25);

  if (clientEvent?.type === ENetEventType.CONNECT) {
    connected = true;
  }
}

if (!connected) {
  throw new Error("Timed out waiting for the ENet connection");
}

peer.send(0, Packet.fromString("hello"));
client.flush();

while (Date.now() < deadline) {
  using event = server.service(25);
  if (event?.type === ENetEventType.RECEIVE && event.packet) {
    using packet = event.takePacket();
    console.log(packet?.text());
    break;
  }
}
```

## Key Concepts

- `initialize()` must be called before using ENet. It returns a disposable handle and is safe to call more than once.
- A `Host` represents a local ENet instance. Servers bind to an address. Clients usually use `Host.createClient()`.
- `Host.connect()` returns a `Peer` immediately, but the connection is only ready after a `CONNECT` event arrives.
- Incoming data arrives on `RECEIVE` events as a `Packet`.
- `Packet`, `Host`, the initialize handle, and `Event` are disposable. `using` is the cleanest way to manage them.

## Notes

- `service(0)` is a non-blocking poll. If you loop on it, sleep or do other work to avoid a busy spin.
- `flush()` forces queued outgoing packets to be sent immediately.
- `event.packet` is owned by the event until you call `event.takePacket()`.
- `peer.send()` and `host.broadcast()` transfer packet ownership into ENet.
