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

[src/index.ts:571](https://github.com/FFGFlash/SimplePeer/blob/45e3d4f/src/index.ts#L571)

___

### JSONValue

Ƭ **JSONValue**: [`JSONPrimitive`](../wiki/Exports#jsonprimitive) \| [`JSONValue`](../wiki/Exports#jsonvalue)[] \| \{ `[key: string]`: [`JSONValue`](../wiki/Exports#jsonvalue);  }

#### Defined in

[src/index.ts:572](https://github.com/FFGFlash/SimplePeer/blob/45e3d4f/src/index.ts#L572)

___

### PeerSignal

Ƭ **PeerSignal**: \{ `sdp?`: `string` ; `type`: `Exclude`\<`RTCSdpType`, ``"rollback"``\>  } \| \{ `candidate`: `RTCIceCandidateInit` ; `type`: ``"candidate"``  } \| \{ `id`: `string` ; `name`: `string` ; `type`: ``"stream"``  } \| \{ `type`: ``"close"``  }

#### Defined in

[src/index.ts:489](https://github.com/FFGFlash/SimplePeer/blob/45e3d4f/src/index.ts#L489)
