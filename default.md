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
- [startAnswerTimeout](../wiki/default#startanswertimeout)
- [stopAnswerTimeout](../wiki/default#stopanswertimeout)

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

[src/index.ts:50](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L50)

## Properties

### #candidates

• `Private` **#candidates**: `RTCIceCandidateInit`[] = `[]`

#### Defined in

[src/index.ts:36](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L36)

___

### #channelQueue

• `Private` **#channelQueue**: \{ `dataChannelDict?`: `RTCDataChannelInit` ; `label`: `string`  }[] = `[]`

#### Defined in

[src/index.ts:39](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L39)

___

### #ignoringOffer

• `Private` **#ignoringOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:42](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L42)

___

### #isSettingRemoteAnswerPending

• `Private` **#isSettingRemoteAnswerPending**: `boolean` = `false`

#### Defined in

[src/index.ts:44](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L44)

___

### #makingOffer

• `Private` **#makingOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:43](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L43)

___

### #negotiated

• `Private` **#negotiated**: `boolean` = `false`

#### Defined in

[src/index.ts:34](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L34)

___

### #options

• `Private` **#options**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `rtc` | `undefined` \| `RTCConfiguration` |
| `timeout` | `number` |

#### Defined in

[src/index.ts:45](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L45)

___

### #pc

• `Private` **#pc**: `RTCPeerConnection`

#### Defined in

[src/index.ts:33](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L33)

___

### #polite

• `Private` **#polite**: `boolean` = `false`

#### Defined in

[src/index.ts:41](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L41)

___

### #sc

• `Private` **#sc**: `RTCDataChannel`

#### Defined in

[src/index.ts:35](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L35)

___

### #streamQueue

• `Private` **#streamQueue**: \{ `name`: `string` ; `stream`: `MediaStream`  }[] = `[]`

#### Defined in

[src/index.ts:38](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L38)

___

### #streams

• `Private` **#streams**: `Record`\<`string`, \{ `name?`: `string` ; `stream?`: `MediaStream`  }\> = `{}`

#### Defined in

[src/index.ts:37](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L37)

___

### #timeout

• `Private` `Optional` **#timeout**: `Timeout`

#### Defined in

[src/index.ts:40](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L40)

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

[src/index.ts:219](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L219)

___

### isOpen

• `get` **isOpen**(): `boolean`

Whether the RTCPeerConnection's signalingState is not closed

#### Returns

`boolean`

#### Defined in

[src/index.ts:205](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L205)

___

### isPolite

• `get` **isPolite**(): `boolean`

Whether the peer is polite

If the peer is polite it will concede when a signal collision occurs

#### Returns

`boolean`

#### Defined in

[src/index.ts:228](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L228)

___

### readyForOffer

• `get` **readyForOffer**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:240](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L240)

___

### stable

• `get` **stable**(): `boolean`

Whether the RTCPeerConnection's signalingState is stable

#### Returns

`boolean`

#### Defined in

[src/index.ts:212](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L212)

___

### streamNames

• `get` **streamNames**(): (`undefined` \| `string`)[]

An array of incoming MediaStream names

#### Returns

(`undefined` \| `string`)[]

#### Defined in

[src/index.ts:198](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L198)

___

### streams

• `get` **streams**(): \{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

An array of incoming MediaStreams

#### Returns

\{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

#### Defined in

[src/index.ts:191](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L191)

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

[src/index.ts:136](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L136)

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

[src/index.ts:75](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L75)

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

[src/index.ts:127](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L127)

___

### close

▸ **close**(): `void`

Close the RTCPeerConnection

#### Returns

`void`

#### Defined in

[src/index.ts:101](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L101)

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

[src/index.ts:374](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L374)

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

[src/index.ts:66](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L66)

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

[src/index.ts:232](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L232)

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

[src/index.ts:154](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L154)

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

[src/index.ts:352](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L352)

___

### handleClose

▸ **handleClose**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:107](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L107)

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

[src/index.ts:302](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L302)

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

[src/index.ts:356](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L356)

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

[src/index.ts:368](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L368)

___

### handleNegotiation

▸ **handleNegotiation**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/index.ts:327](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L327)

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

[src/index.ts:171](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L171)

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

[src/index.ts:251](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L251)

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

[src/index.ts:306](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L306)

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

[src/index.ts:84](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L84)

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

[src/index.ts:149](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L149)

___

### sendSignal

▸ **sendSignal**(`signal`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`PeerSignal`](../wiki/Exports#peersignal) |

#### Returns

`void`

#### Defined in

[src/index.ts:346](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L346)

___

### startAnswerTimeout

▸ **startAnswerTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:315](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L315)

___

### stopAnswerTimeout

▸ **stopAnswerTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:321](https://github.com/FFGFlash/SimplePeer/blob/7f0da5c/src/index.ts#L321)
