# Interface: PeerEvents

## Table of contents

### Properties

- [add-stream](../wiki/PeerEvents#add-stream)
- [channel-state-change](../wiki/PeerEvents#channel-state-change)
- [connection-state-change](../wiki/PeerEvents#connection-state-change)
- [data-channel](../wiki/PeerEvents#data-channel)
- [error](../wiki/PeerEvents#error)
- [ice-connection-state-change](../wiki/PeerEvents#ice-connection-state-change)
- [remove-stream](../wiki/PeerEvents#remove-stream)
- [signal](../wiki/PeerEvents#signal)
- [signaling-state-change](../wiki/PeerEvents#signaling-state-change)

## Properties

### add-stream

• **add-stream**: (`name`: `string`, `stream`: `MediaStream`) => `void`

Fired when a MediaStream is received.

**`Param`**

**`Param`**

#### Type declaration

▸ (`name`, `stream`): `void`

Fired when a MediaStream is received.

##### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `stream` | `MediaStream` |

##### Returns

`void`

#### Defined in

[src/index.ts:554](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L554)

___

### channel-state-change

• **channel-state-change**: (`state`: `RTCDataChannelState`) => `void`

Fired when the signaling channel's readyState changes.

**`Param`**

#### Type declaration

▸ (`state`): `void`

Fired when the signaling channel's readyState changes.

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCDataChannelState` |

##### Returns

`void`

#### Defined in

[src/index.ts:529](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L529)

___

### connection-state-change

• **connection-state-change**: (`state`: `RTCPeerConnectionState`) => `void`

Fired when the RTCPeerConnection's connectionState changes.

**`Param`**

#### Type declaration

▸ (`state`): `void`

Fired when the RTCPeerConnection's connectionState changes.

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCPeerConnectionState` |

##### Returns

`void`

#### Defined in

[src/index.ts:547](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L547)

___

### data-channel

• **data-channel**: (`channel`: `RTCDataChannel`) => `void`

Fired when a RTCDataChannel is created or received.

**`Param`**

#### Type declaration

▸ (`channel`): `void`

Fired when a RTCDataChannel is created or received.

##### Parameters

| Name | Type |
| :------ | :------ |
| `channel` | `RTCDataChannel` |

##### Returns

`void`

#### Defined in

[src/index.ts:535](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L535)

___

### error

• **error**: (`error`: `default`) => `void`

Fired when an error occurs.

**`Param`**

#### Type declaration

▸ (`error`): `void`

Fired when an error occurs.

##### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `default` |

##### Returns

`void`

#### Defined in

[src/index.ts:572](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L572)

___

### ice-connection-state-change

• **ice-connection-state-change**: (`state`: `RTCIceConnectionState`) => `void`

Fired when the RTCPeerConnection's iceConnectionState changes.

**`Param`**

#### Type declaration

▸ (`state`): `void`

Fired when the RTCPeerConnection's iceConnectionState changes.

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCIceConnectionState` |

##### Returns

`void`

#### Defined in

[src/index.ts:566](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L566)

___

### remove-stream

• **remove-stream**: (`id`: `string`) => `void`

Fired when a received MediaStream is removed.

**`Param`**

#### Type declaration

▸ (`id`): `void`

Fired when a received MediaStream is removed.

##### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

##### Returns

`void`

#### Defined in

[src/index.ts:560](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L560)

___

### signal

• **signal**: (`signal`: [`PeerSignal`](../wiki/Exports#peersignal)) => `void`

Fired when a signal can't be transported internally via the signaling channel.

**`Param`**

#### Type declaration

▸ (`signal`): `void`

Fired when a signal can't be transported internally via the signaling channel.

##### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`PeerSignal`](../wiki/Exports#peersignal) |

##### Returns

`void`

#### Defined in

[src/index.ts:523](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L523)

___

### signaling-state-change

• **signaling-state-change**: (`state`: `RTCSignalingState`) => `void`

Fired when the RTCPeerConnection's signalingState changes.

**`Param`**

#### Type declaration

▸ (`state`): `void`

Fired when the RTCPeerConnection's signalingState changes.

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCSignalingState` |

##### Returns

`void`

#### Defined in

[src/index.ts:541](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L541)
