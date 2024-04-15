# Class: ValueError

## Hierarchy

- `Error`

  ↳ **`ValueError`**

## Table of contents

### Constructors

- [constructor](../wiki/ValueError#constructor)

### Properties

- [cause](../wiki/ValueError#cause)
- [message](../wiki/ValueError#message)
- [name](../wiki/ValueError#name)
- [stack](../wiki/ValueError#stack)
- [prepareStackTrace](../wiki/ValueError#preparestacktrace)
- [stackTraceLimit](../wiki/ValueError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/ValueError#capturestacktrace)

## Constructors

### constructor

• **new ValueError**(`value`): [`ValueError`](../wiki/ValueError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `unknown` |

#### Returns

[`ValueError`](../wiki/ValueError)

#### Overrides

Error.constructor

#### Defined in

[src/index.ts:559](https://github.com/FFGFlash/SimplePeer/blob/45e3d4f/src/index.ts#L559)

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

Error.cause

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### message

• **message**: `string`

#### Inherited from

Error.message

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1076

___

### name

• **name**: `string`

#### Inherited from

Error.name

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1075

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1077

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

Optional override for formatting stack traces

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

Error.prepareStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:28

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

#### Defined in

node_modules/@types/node/globals.d.ts:30

## Methods

### captureStackTrace

▸ **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:21
