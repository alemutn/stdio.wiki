[**stdio**](../README.md) • **Docs**

***

[stdio](../globals.md) / FileOpException

# Class: FileOpException

## Extends

- `default`

## Constructors

### new FileOpException()

> **new FileOpException**(`path`, `op`, `description`, `origError`?): [`FileOpException`](FileOpException.md)

#### Parameters

• **path**: `string`

• **op**: [`OPERATIONS`](../enumerations/OPERATIONS.md)

• **description**: `string`

• **origError?**: `Error`

#### Returns

[`FileOpException`](FileOpException.md)

#### Overrides

`BaseError.constructor`

#### Defined in

src/exceptions/FileOpenException.ts:6

## Properties

### cause

> **cause**: `undefined` \| `Error`

#### Inherited from

`BaseError.cause`

#### Defined in

src/exceptions/base-error.ts:3

***

### message

> **message**: `string`

#### Inherited from

`BaseError.message`

#### Defined in

node\_modules/typescript/lib/lib.es5.d.ts:1054

***

### name

> **name**: `string`

#### Inherited from

`BaseError.name`

#### Defined in

node\_modules/typescript/lib/lib.es5.d.ts:1053

***

### stack?

> `optional` **stack**: `string`

#### Inherited from

`BaseError.stack`

#### Defined in

node\_modules/typescript/lib/lib.es5.d.ts:1055

***

### prepareStackTrace()?

> `static` `optional` **prepareStackTrace**: (`err`, `stackTraces`) => `any`

Optional override for formatting stack traces

#### Parameters

• **err**: `Error`

• **stackTraces**: `CallSite`[]

#### Returns

`any`

#### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

`BaseError.prepareStackTrace`

#### Defined in

node\_modules/@types/node/globals.d.ts:29

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

#### Inherited from

`BaseError.stackTraceLimit`

#### Defined in

node\_modules/@types/node/globals.d.ts:31

## Methods

### getMessage()

> **getMessage**(): `string`

#### Returns

`string`

#### Overrides

`BaseError.getMessage`

#### Defined in

src/exceptions/FileOpenException.ts:10

***

### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Create .stack property on a target object

#### Parameters

• **targetObject**: `object`

• **constructorOpt?**: `Function`

#### Returns

`void`

#### Inherited from

`BaseError.captureStackTrace`

#### Defined in

node\_modules/@types/node/globals.d.ts:22
