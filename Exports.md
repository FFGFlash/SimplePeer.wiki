# @ffgflash/simple-peer

## Table of contents

### Classes

- [ContextError](../wiki/ContextError)
- [ValueError](../wiki/ValueError)
- [default](../wiki/default)

### Interfaces

- [PeerEvents](../wiki/PeerEvents)
- [SimplePeerOptions](../wiki/SimplePeerOptions)

### Type Aliases

- [JSONPrimitive](../wiki/Exports#jsonprimitive)
- [JSONValue](../wiki/Exports#jsonvalue)
- [PeerSignal](../wiki/Exports#peersignal)

## Type Aliases

### JSONPrimitive

Ƭ **JSONPrimitive**: `string` \| `number` \| `boolean` \| ``null`` \| `undefined`

#### Defined in

[src/index.ts:589](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L589)

___

### JSONValue

Ƭ **JSONValue**: [`JSONPrimitive`](../wiki/Exports#jsonprimitive) \| [`JSONValue`](../wiki/Exports#jsonvalue)[] \| \{ `[key: string]`: [`JSONValue`](../wiki/Exports#jsonvalue);  }

#### Defined in

[src/index.ts:590](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L590)

___

### PeerSignal

Ƭ **PeerSignal**: \{ `sdp?`: `string` ; `type`: `Exclude`\<`RTCSdpType`, ``"rollback"``\>  } \| \{ `candidate`: `RTCIceCandidateInit` ; `type`: ``"candidate"``  } \| \{ `id`: `string` ; `name`: `string` ; `type`: ``"stream"``  } \| \{ `type`: ``"close"``  }

#### Defined in

[src/index.ts:507](https://github.com/FFGFlash/SimplePeer/blob/7253442/src/index.ts#L507)
