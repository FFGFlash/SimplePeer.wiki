# Interface: PeerEvents

## Table of contents

### Properties

- [add-stream](../wiki/PeerEvents#add-stream)
- [channel-state-change](../wiki/PeerEvents#channel-state-change)
- [connection-state-change](../wiki/PeerEvents#connection-state-change)
- [data-channel](../wiki/PeerEvents#data-channel)
- [ice-connection-state-change](../wiki/PeerEvents#ice-connection-state-change)
- [remove-stream](../wiki/PeerEvents#remove-stream)
- [signal](../wiki/PeerEvents#signal)
- [signaling-state-change](../wiki/PeerEvents#signaling-state-change)

## Properties

### add-stream

• **add-stream**: (`name`: `string`, `stream`: `MediaStream`) => `void`

#### Type declaration

▸ (`name`, `stream`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `stream` | `MediaStream` |

##### Returns

`void`

#### Defined in

[src/index.ts:358](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L358)

___

### channel-state-change

• **channel-state-change**: (`state`: `RTCDataChannelState`) => `void`

#### Type declaration

▸ (`state`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCDataChannelState` |

##### Returns

`void`

#### Defined in

[src/index.ts:354](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L354)

___

### connection-state-change

• **connection-state-change**: (`state`: `RTCPeerConnectionState`) => `void`

#### Type declaration

▸ (`state`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCPeerConnectionState` |

##### Returns

`void`

#### Defined in

[src/index.ts:357](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L357)

___

### data-channel

• **data-channel**: (`channel`: `RTCDataChannel`) => `void`

#### Type declaration

▸ (`channel`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `channel` | `RTCDataChannel` |

##### Returns

`void`

#### Defined in

[src/index.ts:355](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L355)

___

### ice-connection-state-change

• **ice-connection-state-change**: (`state`: `RTCIceConnectionState`) => `void`

#### Type declaration

▸ (`state`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCIceConnectionState` |

##### Returns

`void`

#### Defined in

[src/index.ts:360](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L360)

___

### remove-stream

• **remove-stream**: (`id`: `string`) => `void`

#### Type declaration

▸ (`id`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

##### Returns

`void`

#### Defined in

[src/index.ts:359](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L359)

___

### signal

• **signal**: (`signal`: [`PeerSignal`](../wiki/Exports#peersignal)) => `void`

#### Type declaration

▸ (`signal`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`PeerSignal`](../wiki/Exports#peersignal) |

##### Returns

`void`

#### Defined in

[src/index.ts:353](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L353)

___

### signaling-state-change

• **signaling-state-change**: (`state`: `RTCSignalingState`) => `void`

#### Type declaration

▸ (`state`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCSignalingState` |

##### Returns

`void`

#### Defined in

[src/index.ts:356](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L356)
