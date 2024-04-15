# Class: default

## Hierarchy

- `EventEmitter`\<[`PeerEvents`](../wiki/PeerEvents)\>

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Properties

- [#candidates](../wiki/default##candidates)
- [#channelQueue](../wiki/default##channelqueue)
- [#dataChannels](../wiki/default##datachannels)
- [#ignoringOffer](../wiki/default##ignoringoffer)
- [#isSettingRemoteAnswerPending](../wiki/default##issettingremoteanswerpending)
- [#makingOffer](../wiki/default##makingoffer)
- [#negotiated](../wiki/default##negotiated)
- [#options](../wiki/default##options)
- [#pc](../wiki/default##pc)
- [#polite](../wiki/default##polite)
- [#sc](../wiki/default##sc)
- [#streamQueue](../wiki/default##streamqueue)
- [#streams](../wiki/default##streams)
- [#timeout](../wiki/default##timeout)
- [prefixed](../wiki/default#prefixed)

### Accessors

- [canSignal](../wiki/default#cansignal)
- [isOpen](../wiki/default#isopen)
- [isPolite](../wiki/default#ispolite)
- [readyForOffer](../wiki/default#readyforoffer)
- [stable](../wiki/default#stable)
- [streamNames](../wiki/default#streamnames)
- [streams](../wiki/default#streams)

### Methods

- [#addStream](../wiki/default##addstream)
- [#createDataChannel](../wiki/default##createdatachannel)
- [addListener](../wiki/default#addlistener)
- [addStream](../wiki/default#addstream)
- [close](../wiki/default#close)
- [createConnection](../wiki/default#createconnection)
- [createDataChannel](../wiki/default#createdatachannel)
- [emit](../wiki/default#emit)
- [eventNames](../wiki/default#eventnames)
- [getDataChannel](../wiki/default#getdatachannel)
- [handleAddStream](../wiki/default#handleaddstream)
- [handleChannelStateChange](../wiki/default#handlechannelstatechange)
- [handleClose](../wiki/default#handleclose)
- [handleConnectionStateChange](../wiki/default#handleconnectionstatechange)
- [handleDataChannel](../wiki/default#handledatachannel)
- [handleIceConnectionStateChange](../wiki/default#handleiceconnectionstatechange)
- [handleNegotiation](../wiki/default#handlenegotiation)
- [handleRemoveStream](../wiki/default#handleremovestream)
- [handleSignal](../wiki/default#handlesignal)
- [handleSignalingStateChange](../wiki/default#handlesignalingstatechange)
- [listenerCount](../wiki/default#listenercount)
- [listeners](../wiki/default#listeners)
- [off](../wiki/default#off)
- [on](../wiki/default#on)
- [once](../wiki/default#once)
- [open](../wiki/default#open)
- [removeAllListeners](../wiki/default#removealllisteners)
- [removeListener](../wiki/default#removelistener)
- [removeStream](../wiki/default#removestream)
- [sendSignal](../wiki/default#sendsignal)
- [startTimeout](../wiki/default#starttimeout)
- [stopTimeout](../wiki/default#stoptimeout)

## Constructors

### constructor

• **new default**(`options?`): [`default`](../wiki/default)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`SimplePeerOptions`](../wiki/SimplePeerOptions) |

#### Returns

[`default`](../wiki/default)

#### Overrides

EventEmitter\&lt;PeerEvents\&gt;.constructor

#### Defined in

[src/index.ts:31](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L31)

## Properties

### #candidates

• `Private` **#candidates**: `RTCIceCandidateInit`[] = `[]`

#### Defined in

[src/index.ts:16](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L16)

___

### #channelQueue

• `Private` **#channelQueue**: \{ `dataChannelDict?`: `RTCDataChannelInit` ; `label`: `string`  }[] = `[]`

#### Defined in

[src/index.ts:19](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L19)

___

### #dataChannels

• `Private` **#dataChannels**: `Record`\<`string`, `RTCDataChannel`\> = `{}`

#### Defined in

[src/index.ts:26](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L26)

___

### #ignoringOffer

• `Private` **#ignoringOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:22](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L22)

___

### #isSettingRemoteAnswerPending

• `Private` **#isSettingRemoteAnswerPending**: `boolean` = `false`

#### Defined in

[src/index.ts:24](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L24)

___

### #makingOffer

• `Private` **#makingOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:23](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L23)

___

### #negotiated

• `Private` **#negotiated**: `boolean` = `false`

#### Defined in

[src/index.ts:14](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L14)

___

### #options

• `Private` **#options**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `rtc` | `undefined` \| `RTCConfiguration` |
| `timeout` | `number` |

#### Defined in

[src/index.ts:25](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L25)

___

### #pc

• `Private` **#pc**: `RTCPeerConnection`

#### Defined in

[src/index.ts:13](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L13)

___

### #polite

• `Private` **#polite**: `boolean` = `false`

#### Defined in

[src/index.ts:21](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L21)

___

### #sc

• `Private` **#sc**: `RTCDataChannel`

#### Defined in

[src/index.ts:15](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L15)

___

### #streamQueue

• `Private` **#streamQueue**: \{ `name`: `string` ; `stream`: `MediaStream`  }[] = `[]`

#### Defined in

[src/index.ts:18](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L18)

___

### #streams

• `Private` **#streams**: `Record`\<`string`, \{ `name?`: `string` ; `stream?`: `MediaStream`  }\> = `{}`

#### Defined in

[src/index.ts:17](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L17)

___

### #timeout

• `Private` `Optional` **#timeout**: `Timeout`

#### Defined in

[src/index.ts:20](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L20)

___

### prefixed

▪ `Static` **prefixed**: `string` \| `boolean`

#### Inherited from

EventEmitter.prefixed

#### Defined in

node_modules/eventemitter3/index.d.ts:9

## Accessors

### canSignal

• `get` **canSignal**(): `boolean`

Whether the signaling channel's readyState is open

#### Returns

`boolean`

#### Defined in

[src/index.ts:222](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L222)

___

### isOpen

• `get` **isOpen**(): `boolean`

Whether the RTCPeerConnection's signalingState is not closed

#### Returns

`boolean`

#### Defined in

[src/index.ts:208](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L208)

___

### isPolite

• `get` **isPolite**(): `boolean`

Whether the peer is polite

If the peer is polite it will concede when a signal collision occurs

#### Returns

`boolean`

#### Defined in

[src/index.ts:231](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L231)

___

### readyForOffer

• `get` **readyForOffer**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:243](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L243)

___

### stable

• `get` **stable**(): `boolean`

Whether the RTCPeerConnection's signalingState is stable

#### Returns

`boolean`

#### Defined in

[src/index.ts:215](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L215)

___

### streamNames

• `get` **streamNames**(): (`undefined` \| `string`)[]

An array of incoming MediaStream names

#### Returns

(`undefined` \| `string`)[]

#### Defined in

[src/index.ts:201](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L201)

___

### streams

• `get` **streams**(): \{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

An array of incoming MediaStreams

#### Returns

\{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

#### Defined in

[src/index.ts:194](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L194)

## Methods

### #addStream

▸ **#addStream**(`name`, `stream`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Defined in

[src/index.ts:139](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L139)

___

### #createDataChannel

▸ **#createDataChannel**(`label`, `dataChannelDict?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |
| `dataChannelDict?` | `RTCDataChannelInit` |

#### Returns

`void`

#### Defined in

[src/index.ts:56](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L56)

___

### addListener

▸ **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

`this`

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### addStream

▸ **addStream**(`name`, `stream`): `void`

Add a MediaStream to the RTCPeerConnection for streaming audio and video.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Defined in

[src/index.ts:126](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L126)

___

### close

▸ **close**(): `void`

Close the RTCPeerConnection

#### Returns

`void`

#### Defined in

[src/index.ts:82](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L82)

___

### createConnection

▸ **createConnection**(`polite?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `polite` | `boolean` | `false` |

#### Returns

`void`

#### Defined in

[src/index.ts:431](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L431)

___

### createDataChannel

▸ **createDataChannel**(`label`, `dataChannelDict?`): `void`

Creates a new data channel with the given label for streaming data across the WebRTC Connection.

[MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDataChannel)

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |
| `dataChannelDict?` | `RTCDataChannelInit` |

#### Returns

`void`

#### Defined in

[src/index.ts:47](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L47)

___

### emit

▸ **emit**\<`T`\>(`event`, `...args`): `boolean`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>] |

#### Returns

`boolean`

#### Overrides

EventEmitter.emit

#### Defined in

[src/index.ts:235](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L235)

___

### eventNames

▸ **eventNames**(): keyof [`PeerEvents`](../wiki/PeerEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`PeerEvents`](../wiki/PeerEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### getDataChannel

▸ **getDataChannel**(`label`): `RTCDataChannel`

Retrieve the RTCDataChannel with the given label.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `label` | `string` | The label of the data channel to retrieve |

#### Returns

`RTCDataChannel`

The RTCDataChannel with the given label

#### Defined in

[src/index.ts:93](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L93)

___

### handleAddStream

▸ **handleAddStream**(`newStream`, `local?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `newStream` | `MediaStream` | `undefined` |
| `local` | `boolean` | `false` |

#### Returns

`void`

#### Defined in

[src/index.ts:157](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L157)

___

### handleChannelStateChange

▸ **handleChannelStateChange**(`state`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCDataChannelState` |

#### Returns

`void`

#### Defined in

[src/index.ts:404](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L404)

___

### handleClose

▸ **handleClose**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:97](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L97)

___

### handleConnectionStateChange

▸ **handleConnectionStateChange**(`state`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCPeerConnectionState` |

#### Returns

`void`

#### Defined in

[src/index.ts:321](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L321)

___

### handleDataChannel

▸ **handleDataChannel**(`channel`): `undefined` \| `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `channel` | `RTCDataChannel` |

#### Returns

`undefined` \| `boolean`

#### Defined in

[src/index.ts:408](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L408)

___

### handleIceConnectionStateChange

▸ **handleIceConnectionStateChange**(`state`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCIceConnectionState` |

#### Returns

`void`

#### Defined in

[src/index.ts:425](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L425)

___

### handleNegotiation

▸ **handleNegotiation**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/index.ts:365](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L365)

___

### handleRemoveStream

▸ **handleRemoveStream**(`stream`, `local?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `stream` | `MediaStream` | `undefined` |
| `local` | `boolean` | `false` |

#### Returns

`void`

#### Defined in

[src/index.ts:174](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L174)

___

### handleSignal

▸ **handleSignal**(`signal`): `Promise`\<`void`\>

Processes the signals received from the signaling server.

#### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`PeerSignal`](../wiki/Exports#peersignal) |

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/index.ts:254](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L254)

___

### handleSignalingStateChange

▸ **handleSignalingStateChange**(`state`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `RTCSignalingState` |

#### Returns

`void`

#### Defined in

[src/index.ts:327](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L327)

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### listeners

▸ **listeners**\<`T`\>(`event`): (...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

#### Defined in

node_modules/eventemitter3/index.d.ts:20

___

### off

▸ **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

`this`

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### on

▸ **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

`this`

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### once

▸ **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

`this`

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### open

▸ **open**(): `void`

Open the RTCPeerConnection and begin negotiation.

#### Returns

`void`

#### Defined in

[src/index.ts:65](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L65)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): `this`

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof PeerEvents |

#### Returns

`this`

#### Inherited from

EventEmitter.removeAllListeners

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### removeListener

▸ **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`PeerEvents`](../wiki/PeerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`\<[`PeerEvents`](../wiki/PeerEvents)\>[`Extract`\<`T`, keyof [`PeerEvents`](../wiki/PeerEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

`this`

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### removeStream

▸ **removeStream**(`stream`): `void`

Remove a MediaStream from the RTCPeerConnection.

This will stop local and remote playback.

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Defined in

[src/index.ts:152](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L152)

___

### sendSignal

▸ **sendSignal**(`signal`): `undefined` \| `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`PeerSignal`](../wiki/Exports#peersignal) |

#### Returns

`undefined` \| `boolean`

#### Defined in

[src/index.ts:384](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L384)

___

### startTimeout

▸ **startTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:353](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L353)

___

### stopTimeout

▸ **stopTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:359](https://github.com/FFGFlash/SimplePeer/blob/5c1a244/src/index.ts#L359)
