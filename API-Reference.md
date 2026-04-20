# API Reference

## Top-Level Functions

### `version()`

Returns the bundled ENet version:

```ts
const v = version();
// { major, minor, patch, raw }
```

### `initialize()`

Initializes ENet and returns a disposable handle.

- Reference-counted internally, so multiple calls are safe.
- ENet is deinitialized when the last handle is closed.
- The return value has `initialized: true` and `close()`.

### `time()`

Returns ENet's current internal time value.

### `setTime(value)`

Sets ENet's internal time value.

### `randomSeed()`

Returns ENet's global random seed.

### `address(host, port)`

Creates an `Address` object after validating the port range.

## Constants

### `ENetPacketFlag`

Packet flags can be passed to `Packet.fromBytes()` or `Packet.fromString()`.

- `ENetPacketFlag.RELIABLE`: reliable delivery
- `ENetPacketFlag.UNSEQUENCED`: bypass channel sequencing
- `ENetPacketFlag.NO_ALLOCATE`: mirrors ENet's native flag
- `ENetPacketFlag.UNRELIABLE_FRAGMENT`: mirrors ENet's native flag
- `ENetPacketFlag.SENT`: mirrors ENet's native flag

### `ENetEventType`

- `ENetEventType.NONE`
- `ENetEventType.CONNECT`
- `ENetEventType.DISCONNECT`
- `ENetEventType.RECEIVE`

### `PeerState`

- `PeerState.DISCONNECTED`
- `PeerState.CONNECTING`
- `PeerState.ACKNOWLEDGING_CONNECT`
- `PeerState.CONNECTION_PENDING`
- `PeerState.CONNECTION_SUCCEEDED`
- `PeerState.CONNECTED`
- `PeerState.DISCONNECT_LATER`
- `PeerState.DISCONNECTING`
- `PeerState.ACKNOWLEDGING_DISCONNECT`
- `PeerState.ZOMBIE`

## Core Types

### `Address`

```ts
type Address = {
  host: string;
  port: number;
};
```

### `Event`

Returned by `host.service()` and `host.checkEvents()`.

- `type`: one of `ENetEventType`
- `peer`: the `Peer` related to the event
- `channelID`: channel number
- `data`: event payload field from ENet
- `packet`: present on `RECEIVE` events while the event still owns the packet
- `takePacket()`: transfers packet ownership out of the event
- `dispose()`: releases the event-owned packet if one is still attached

### `HostInfo`

Snapshot of host-level stats and limits.

- `incomingBandwidth`
- `outgoingBandwidth`
- `mtu`
- `serviceTime`
- `randomSeed`
- `peers`
- `channelLimit`
- `connectedPeers`
- `bandwidthLimitedPeers`
- `duplicatePeers`
- `totalSentPackets`
- `totalSentData`
- `totalReceivedPackets`
- `totalReceivedData`

### `PeerInfo`

Snapshot of peer state and runtime metrics.

- `state`
- `roundTripTime`
- `packetLoss`
- `packetLossVariance`
- `packetThrottle`
- `packetThrottleLimit`
- `mtu`
- `incomingBandwidth`
- `outgoingBandwidth`
- `incomingDataTotal`
- `outgoingDataTotal`
- `lastSendTime`
- `lastReceiveTime`
- `packetsSent`
- `packetsLost`
- `pingInterval`
- `timeoutLimit`
- `timeoutMinimum`
- `timeoutMaximum`
- `totalWaitingData`
- `channels`
- `address`

## `Packet`

Represents an ENet packet allocated by the native library.

### Static Constructors

### `Packet.fromBytes(data, flags = ENetPacketFlag.RELIABLE)`

Creates a packet from binary data.

### `Packet.fromString(text, flags = ENetPacketFlag.RELIABLE)`

Encodes a UTF-8 string into a packet.

### `Packet.fromPointer(pointer)`

Advanced API for wrapping an existing native packet pointer.

## `Packet` Properties And Methods

### `packet.pointer`

Native packet pointer.

### `packet.disposed`

Whether the wrapper has already released ownership.

### `packet.length`

Current packet byte length.

### `packet.flags`

Native ENet flag bitmask.

### `packet.bytes()`

Returns a copy of the packet payload as `Uint8Array`.

### `packet.text()`

Decodes the payload as UTF-8 text.

### `packet.resize(length)`

Resizes the packet payload.

### `packet.release()`

Advanced ownership transfer method used internally by `send()` and `broadcast()`.

After calling `release()`, the original wrapper becomes disposed.

### `packet.dispose()`

Destroys the packet if it is still owned by the wrapper.

## `Peer`

Represents a remote ENet peer.

### Properties

### `peer.pointer`

Native peer pointer.

### `peer.info`

Returns a fresh `PeerInfo` snapshot.

### `peer.state`

Convenience getter for `peer.info.state`.

### `peer.address`

Convenience getter for `peer.info.address`.

### Methods

### `peer.send(channelID, packet)`

Queues a packet for sending on the given channel.

- Throws if ENet rejects the send.
- The packet is consumed by the call. Do not reuse it afterward.
- In practice, wait for a `CONNECT` event before calling this.

### `peer.ping()`

Requests an ENet ping.

### `peer.setPingInterval(intervalMs)`

Sets the peer ping interval.

### `peer.setTimeout(timeoutLimit, timeoutMinimum, timeoutMaximum)`

Configures peer timeout behavior.

### `peer.configureThrottle(interval, acceleration, deceleration)`

Configures ENet packet throttle settings.

### `peer.disconnect(data = 0)`

Starts a graceful disconnect.

### `peer.disconnectNow(data = 0)`

Disconnects immediately.

### `peer.disconnectLater(data = 0)`

Requests disconnect after queued outgoing data has been sent.

### `peer.reset()`

Resets peer state immediately.

## `Host`

Represents a local ENet host.

### Static Constructors

### `Host.createServer(options)`

Creates a listening host.

Options:

- `address`: required bind address
- `peers`: defaults to `32`
- `channels`: defaults to `2`
- `incomingBandwidth`: defaults to `0`
- `outgoingBandwidth`: defaults to `0`

### `Host.createClient(options = {})`

Creates a client host with no bound address.

Options:

- `peers`: defaults to `1`
- `channels`: defaults to `2`
- `incomingBandwidth`: defaults to `0`
- `outgoingBandwidth`: defaults to `0`

### `Host.create(options)`

Lower-level constructor used by the convenience helpers.

### Properties

### `host.pointer`

Native host pointer.

### `host.info`

Returns a fresh `HostInfo` snapshot.

### Methods

### `host.connect(remote, options = {})`

Starts a connection attempt and returns a `Peer` immediately.

Options:

- `channels`: defaults to `1`
- `data`: defaults to `0`

The returned peer is not ready for application traffic until a `CONNECT` event arrives.

### `host.service(timeoutMs = 0)`

Processes network activity and returns the next `Event`, or `null` if nothing happened before the timeout.

### `host.checkEvents()`

Returns the next already queued `Event`, or `null` if the queue is empty.

### `host.flush()`

Forces queued outgoing packets to be sent immediately.

### `host.broadcast(channelID, packet)`

Broadcasts a packet to connected peers on the given channel.

The packet is consumed by the call.

### `host.setChannelLimit(channelLimit)`

Changes the host channel limit.

### `host.setBandwidthLimit(incomingBandwidth, outgoingBandwidth)`

Applies new host bandwidth limits.

### `host.throttleBandwidth()`

Triggers ENet bandwidth throttling logic.

### `host.random()`

Returns a host-scoped ENet random value.

### `host.dispose()`

Destroys the host.
