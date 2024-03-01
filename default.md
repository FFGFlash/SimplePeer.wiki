# Class: default

## Hierarchy

- `EventEmitter`\<[`PeerEvents`](../wiki/PeerEvents)\>

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Properties

- [#answerTimeout](../wiki/default##answertimeout)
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

[src/index.ts:37](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L37)

## Properties

### #answerTimeout

• `Private` `Optional` **#answerTimeout**: `Timeout`

#### Defined in

[src/index.ts:30](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L30)

___

### #candidates

• `Private` **#candidates**: `RTCIceCandidateInit`[] = `[]`

#### Defined in

[src/index.ts:26](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L26)

___

### #channelQueue

• `Private` **#channelQueue**: `string`[] = `[]`

#### Defined in

[src/index.ts:29](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L29)

___

### #ignoringOffer

• `Private` **#ignoringOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:32](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L32)

___

### #isSettingRemoteAnswerPending

• `Private` **#isSettingRemoteAnswerPending**: `boolean` = `false`

#### Defined in

[src/index.ts:34](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L34)

___

### #makingOffer

• `Private` **#makingOffer**: `boolean` = `false`

#### Defined in

[src/index.ts:33](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L33)

___

### #negotiated

• `Private` **#negotiated**: `boolean` = `false`

#### Defined in

[src/index.ts:24](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L24)

___

### #options

• `Private` **#options**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `answerTimeout` | `number` |
| `rtc` | `undefined` \| `RTCConfiguration` |

#### Defined in

[src/index.ts:35](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L35)

___

### #pc

• `Private` **#pc**: `RTCPeerConnection`

#### Defined in

[src/index.ts:23](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L23)

___

### #polite

• `Private` **#polite**: `boolean` = `false`

#### Defined in

[src/index.ts:31](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L31)

___

### #sc

• `Private` **#sc**: `RTCDataChannel`

#### Defined in

[src/index.ts:25](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L25)

___

### #streamQueue

• `Private` **#streamQueue**: \{ `name`: `string` ; `stream`: `MediaStream`  }[] = `[]`

#### Defined in

[src/index.ts:28](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L28)

___

### #streams

• `Private` **#streams**: `Record`\<`string`, \{ `name?`: `string` ; `stream?`: `MediaStream`  }\> = `{}`

#### Defined in

[src/index.ts:27](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L27)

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

#### Returns

`boolean`

#### Defined in

[src/index.ts:162](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L162)

___

### isOpen

• `get` **isOpen**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:154](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L154)

___

### isPolite

• `get` **isPolite**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:166](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L166)

___

### readyForOffer

• `get` **readyForOffer**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:178](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L178)

___

### stable

• `get` **stable**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/index.ts:158](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L158)

___

### streamNames

• `get` **streamNames**(): (`undefined` \| `string`)[]

#### Returns

(`undefined` \| `string`)[]

#### Defined in

[src/index.ts:150](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L150)

___

### streams

• `get` **streams**(): \{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

#### Returns

\{ `name?`: `string` ; `stream?`: `MediaStream`  }[]

#### Defined in

[src/index.ts:146](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L146)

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

[src/index.ts:101](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L101)

___

### #createDataChannel

▸ **#createDataChannel**(`label`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |

#### Returns

`void`

#### Defined in

[src/index.ts:54](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L54)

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

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Defined in

[src/index.ts:92](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L92)

___

### close

▸ **close**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:72](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L72)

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

[src/index.ts:310](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L310)

___

### createDataChannel

▸ **createDataChannel**(`label`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |

#### Returns

`void`

#### Defined in

[src/index.ts:45](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L45)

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

[src/index.ts:170](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L170)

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

[src/index.ts:112](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L112)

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

[src/index.ts:288](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L288)

___

### handleClose

▸ **handleClose**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:78](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L78)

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

[src/index.ts:235](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L235)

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

[src/index.ts:292](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L292)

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

[src/index.ts:304](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L304)

___

### handleNegotiation

▸ **handleNegotiation**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/index.ts:263](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L263)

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

[src/index.ts:129](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L129)

___

### handleSignal

▸ **handleSignal**(`signal`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`PeerSignal`](../wiki/Exports#peersignal) |

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/index.ts:184](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L184)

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

[src/index.ts:239](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L239)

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

#### Returns

`void`

#### Defined in

[src/index.ts:59](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L59)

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

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | `MediaStream` |

#### Returns

`void`

#### Defined in

[src/index.ts:107](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L107)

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

[src/index.ts:282](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L282)

___

### startAnswerTimeout

▸ **startAnswerTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:248](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L248)

___

### stopAnswerTimeout

▸ **stopAnswerTimeout**(): `void`

#### Returns

`void`

#### Defined in

[src/index.ts:257](https://github.com/FFGFlash/SimplePeer/blob/19edd98/src/index.ts#L257)
