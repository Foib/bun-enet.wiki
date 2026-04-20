# Examples

The repository already includes complete runnable examples:

- Ping round-trip example: [`example/ping`](https://github.com/Foib/bun-enet/tree/master/example/ping)
- Reliable packet-loss measurement example: [`example/packetloss`](https://github.com/Foib/bun-enet/tree/master/example/packetloss)

## Echo Server

```ts
import { ENetEventType, Host, address, initialize } from "bun-enet";

using runtime = initialize();
using server = Host.createServer({
  address: address("127.0.0.1", 9000),
  peers: 32,
  channels: 2,
});

while (true) {
  using event = server.service(25);

  if (!event) {
    continue;
  }

  if (event.type === ENetEventType.CONNECT) {
    console.log(`Client connected: ${event.peer.address.host}:${event.peer.address.port}`);
    continue;
  }

  if (event.type === ENetEventType.RECEIVE && event.packet) {
    const packet = event.takePacket();
    if (!packet) {
      continue;
    }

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

## Echo Client

```ts
import {
  ENetEventType,
  Host,
  Packet,
  address,
  initialize,
} from "bun-enet";

using runtime = initialize();
using client = Host.createClient({ peers: 1, channels: 2 });

const peer = client.connect(address("127.0.0.1", 9000), { channels: 2 });
const deadline = Date.now() + 2_000;
let connected = false;

while (Date.now() < deadline && !connected) {
  using event = client.service(25);
  if (event?.type === ENetEventType.CONNECT) {
    connected = true;
  }
}

if (!connected) {
  throw new Error("Timed out waiting for the ENet connection");
}

peer.send(0, Packet.fromString("hello from client"));
client.flush();

while (Date.now() < deadline) {
  using event = client.service(25);

  if (event?.type === ENetEventType.RECEIVE && event.packet) {
    using packet = event.takePacket();
    console.log(packet?.text());
    break;
  }
}
```

## Measuring Outgoing Queue Drain

`PeerInfo.totalWaitingData` is useful when you want to know when reliable traffic has fully left the outgoing queue:

```ts
import { Host, type Peer } from "bun-enet";

async function waitForOutgoingQueueToDrain(client: Host, peer: Peer, timeoutMs: number) {
  const deadline = Date.now() + timeoutMs;
  let emptySince = 0;

  while (Date.now() < deadline) {
    using _event = client.service(10);

    if (peer.info.totalWaitingData === 0) {
      emptySince ||= Date.now();
      if (Date.now() - emptySince >= 100) {
        return;
      }
    } else {
      emptySince = 0;
    }
  }

  throw new Error(`Timed out while waiting for ${peer.info.totalWaitingData} bytes to be sent`);
}
```

## Sending Binary Data

```ts
import { ENetPacketFlag, Packet } from "bun-enet";

const buffer = new ArrayBuffer(8);
const view = new DataView(buffer);
view.setBigUint64(0, 42n, true);

const packet = Packet.fromBytes(buffer, ENetPacketFlag.RELIABLE);
```

## Sending Unsequenced Pings

```ts
import { ENetPacketFlag, Packet } from "bun-enet";

const ping = Packet.fromString("ping", ENetPacketFlag.UNSEQUENCED);
peer.send(0, ping);
client.flush();
```
