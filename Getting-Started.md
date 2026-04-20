# Getting Started

## Requirements

- Bun
- Windows for the supported setup
- TypeScript 5 if you want type checking and `using` syntax in your own code

`bun-enet` is a Bun-native package built on `bun:ffi`. It is not intended for Node.js or browsers.

## Install

```bash
bun add bun-enet
```

## Native Library Loading

The published package includes the compiled native library.

If you are working from the repository instead of the published package, build the native library first:

```bash
bun run build:native
```

You can also point the runtime at a custom native library path with `BUN_ENET_LIBRARY_PATH`.

If startup fails with a message like `Native ENet library not found`, the runtime could not locate `enet-wrapper.dll`.

## First Connection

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

using client = Host.createClient({ peers: 1, channels: 2 });
const peer = client.connect(address("127.0.0.1", 9000), { channels: 2 });

const deadline = Date.now() + 2_000;
let clientConnected = false;
let serverConnected = false;

while (Date.now() < deadline && (!clientConnected || !serverConnected)) {
  using serverEvent = server.service(25);
  using clientEvent = client.service(25);

  if (serverEvent?.type === ENetEventType.CONNECT) {
    serverConnected = true;
  }

  if (clientEvent?.type === ENetEventType.CONNECT) {
    clientConnected = true;
  }
}

if (!clientConnected || !serverConnected) {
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

## Lifecycle

1. Call `initialize()` once near process startup.
2. Create a server with `Host.createServer()` or a client with `Host.createClient()`.
3. For clients, call `host.connect()` and wait for a `CONNECT` event before sending packets.
4. Pump the ENet event queue with `host.service()` or `host.checkEvents()`.
5. Dispose `Host`, `Event`, `Packet`, and the initialize handle when they are no longer needed.

## Polling For Events

- `host.service(timeoutMs)` waits for up to `timeoutMs` milliseconds for the next event.
- `host.checkEvents()` only returns already queued events and never waits.
- `host.service(0)` is useful for game-style loops, but do not spin on it without sleeping or doing other work.

## Ownership Rules

- `Host`, `Packet`, `Event`, and the handle from `initialize()` are disposable.
- `event.packet` is owned by the event. If the event is disposed, the packet is disposed too.
- `event.takePacket()` transfers packet ownership to you. After that, you must dispose it yourself or hand it to `peer.send()` or `host.broadcast()`.
- `peer.send()` and `host.broadcast()` consume packet ownership immediately. After calling them, do not reuse or dispose the original `Packet` object.

This pattern is correct:

```ts
using event = server.service(25);

if (event?.type === ENetEventType.RECEIVE && event.packet) {
  using packet = event.takePacket();
  console.log(packet?.text());
}
```

This pattern is also correct when forwarding a received packet:

```ts
using event = server.service(25);

if (event?.type === ENetEventType.RECEIVE && event.packet) {
  const packet = event.takePacket();
  if (packet) {
    try {
      event.peer.send(0, packet);
      server.flush();
    } catch (error) {
      packet.dispose();
      throw error;
    }
  }
}
```

## Addresses And Channels

- Use `address(host, port)` to create ENet addresses.
- `host` should be an IPv4 address string such as `127.0.0.1`.
- `port` must be an integer from `0` to `65535`.
- Channels are numbered from `0` up to the channel limit you configured on the host or connection.
- Client and server should agree on how many channels are available.

## Common Pitfalls

- Sending before the `CONNECT` event arrives. `Host.connect()` starts the connection attempt, it does not complete it.
- Forgetting to call `flush()` when you want packets to leave immediately.
- Reading `event.packet` after the event was disposed.
- Reusing a `Packet` after `send()` or `broadcast()`.
- Busy-polling `service(0)` without any delay.
