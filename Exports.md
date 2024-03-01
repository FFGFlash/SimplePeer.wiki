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

[src/index.ts:346](https://github.com/FFGFlash/SimplePeer/blob/cf30c43/src/index.ts#L346)
