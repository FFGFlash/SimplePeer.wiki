# @ffgflash/simple-peer

## Table of contents

### Classes

- [default](../wiki/default)

### Interfaces

- [PeerEvents](../wiki/PeerEvents)
- [SimplePeerOptions](../wiki/SimplePeerOptions)

### Type Aliases

- [PeerSignal](../wiki/Exports#peersignal)

## Type Aliases

### PeerSignal

Ƭ **PeerSignal**: \{ `sdp?`: `string` ; `type`: `Exclude`\<`RTCSdpType`, ``"rollback"``\>  } \| \{ `candidate`: `RTCIceCandidateInit` ; `type`: ``"candidate"``  } \| \{ `id`: `string` ; `name`: `string` ; `type`: ``"stream"``  } \| \{ `type`: ``"close"``  }

#### Defined in

[src/index.ts:511](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L511)
