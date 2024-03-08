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

[src/index.ts:441](https://github.com/FFGFlash/SimplePeer/blob/a9a9da9/src/index.ts#L441)
