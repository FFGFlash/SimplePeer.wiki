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

[src/index.ts:23](https://github.com/FFGFlash/SimplePeer/blob/66a5182/src/index.ts#L23)

___

### timeout

• `Optional` **timeout**: `number`

Configure how long we should wait before giving up on a failed connection.

If 0 is provided then never give up the connection.

#### Defined in

[src/index.ts:29](https://github.com/FFGFlash/SimplePeer/blob/66a5182/src/index.ts#L29)
