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

[src/index.ts:53](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L53)

## Properties

### #candidates

• `Private` **#candidates**: `RTCIceCandidateInit`[] = `[]`

#### Defined in

[src/index.ts:38](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L38)

___

### #channelQueue

• `Private` **#channelQueue**: \{ `dataChannelDict?`: `RTCDataChannelInit` ; `label`: `string`  }[] = `[]`

#### Defined in

[src/index.ts:41](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L41)

___

### #dataChannels

• `Private` **#dataChannels**: `Record`\<`string`, `RTCDataChannel`\> = `{}`

#### Defined in

[src/index.ts:48](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L48)

___

### #ignoringOffer

• `Private` **#ignoringOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:44](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L44)

___

### #isSettingRemoteAnswerPending

• `Private` **#isSettingRemoteAnswerPending**: `boolean` = `false`

#### Defined in

[src/index.ts:46](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L46)

___

### #makingOffer

• `Private` **#makingOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:45](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L45)

___

### #negotiated

• `Private` **#negotiated**: `boolean` = `false`

#### Defined in

[src/index.ts:36](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L36)

___

### #options

• `Private` **#options**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `rtc` | `undefined` \| `RTCConfiguration` |
| `timeout` | `number` |

#### Defined in

[src/index.ts:47](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L47)

___

### #pc

• `Private` **#pc**: `RTCPeerConnection`

#### Defined in

[src/index.ts:35](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L35)

___

### #polite

• `Private` **#polite**: `boolean` = `false`

#### Defined in

[src/index.ts:43](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L43)

___

### #sc

• `Private` **#sc**: `RTCDataChannel`

#### Defined in

[src/index.ts:37](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L37)

___

### #streamQueue

• `Private` **#streamQueue**: \{ `name`: `string` ; `stream`: `MediaStream`  }[] = `[]`

#### Defined in

[src/index.ts:40](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L40)

___

### #streams

• `Private` **#streams**: `Record`\<`string`, \{ `name?`: `string` ; `stream?`: `MediaStream`  }\> = `{}`

#### Defined in

[src/index.ts:39](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L39)

___

### #timeout

• `Private` `Optional` **#timeout**: `Timeout`

#### Defined in

[src/index.ts:42](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L42)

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

[src/index.ts:244](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L244)

___

### isOpen

• `get` **isOpen**(): `boolean`

Whether the RTCPeerConnection's signalingState is not closed

#### Returns

`boolean`

#### Defined in

[src/index.ts:230](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L230)

___

### isPolite

• `get` **isPolite**(): `boolean`

Whether the peer is polite

If the peer is polite it will concede when a signal collision occurs

#### Returns

`boolean`

#### Defined in

[src/index.ts:253](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L253)

___

### readyForOffer

• `get` **readyForOffer**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:265](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L265)

___

### stable

• `get` **stable**(): `boolean`

Whether the RTCPeerConnection's signalingState is stable

#### Returns

`boolean`

#### Defined in

[src/index.ts:237](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L237)

___

### streamNames

• `get` **streamNames**(): (`undefined` \| `string`)[]

An array of incoming MediaStream names

#### Returns

(`undefined` \| `string`)[]

#### Defined in

[src/index.ts:223](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L223)

___

### streams

• `get` **streams**(): \{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

An array of incoming MediaStreams

#### Returns

\{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

#### Defined in

[src/index.ts:216](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L216)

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

[src/index.ts:161](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L161)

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

[src/index.ts:78](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L78)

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

[src/index.ts:148](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L148)

___

### close

▸ **close**(): `void`

Close the RTCPeerConnection

#### Returns

`void`

#### Defined in

[src/index.ts:104](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L104)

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

[src/index.ts:444](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L444)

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

[src/index.ts:69](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L69)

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

[src/index.ts:257](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L257)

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

[src/index.ts:115](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L115)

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

[src/index.ts:179](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L179)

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

[src/index.ts:417](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L417)

___

### handleClose

▸ **handleClose**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:119](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L119)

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

[src/index.ts:341](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L341)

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

[src/index.ts:421](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L421)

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

[src/index.ts:438](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L438)

___

### handleNegotiation

▸ **handleNegotiation**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/index.ts:384](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L384)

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

[src/index.ts:196](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L196)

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

[src/index.ts:276](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L276)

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

[src/index.ts:347](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L347)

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

[src/index.ts:87](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L87)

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

[src/index.ts:174](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L174)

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

[src/index.ts:400](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L400)

___

### startTimeout

▸ **startTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:372](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L372)

___

### stopTimeout

▸ **stopTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:378](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L378)
