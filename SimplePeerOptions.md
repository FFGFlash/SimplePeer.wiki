# Interface: SimplePeerOptions

## Table of contents

### Properties

- [rtc](../wiki/SimplePeerOptions#rtc)
- [timeout](../wiki/SimplePeerOptions#timeout)

## Properties

### rtc

• `Optional` **rtc**: `RTCConfiguration`

Configuration options for the RTCPeerConnection.

[MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/RTCPeerConnection)

#### Defined in

[src/index.ts:502](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L502)

___

### timeout

• `Optional` **timeout**: `number`

Configure how long to wait before closing the RTCPeerConnection.

If 0 is provided then never close the connection.

#### Defined in

[src/index.ts:508](https://github.com/FFGFlash/SimplePeer/blob/c9e03b8/src/index.ts#L508)
