[**stdio**](../README.md) • **Docs**

***

[stdio](../globals.md) / CustomFileClass

# Class: CustomFileClass

Represents a file object for opening, reading, writing, and closing files.

## Constructors

### new CustomFileClass()

> **new CustomFileClass**(): [`CustomFileClass`](CustomFileClass.md)

Creates a new File object with an empty descriptor.

#### Returns

[`CustomFileClass`](CustomFileClass.md)

#### Defined in

src/file.ts:19

## Methods

### close()

> **close**(): `void`

Closes the currently opened file.

#### Returns

`void`

#### Throws

Thrown if an error occurs while closing the file.

#### Defined in

src/file.ts:73

***

### open()

> **open**(`path`, `mode`): `void`

Opens a file with the specified path and mode.

#### Parameters

• **path**: `string`

The path to the file to open.

• **mode**: [`FileOpenMethod`](../type-aliases/FileOpenMethod.md)

The mode in which to open the file ("r" for read, "w" for write, etc.).

#### Returns

`void`

#### Throws

Thrown if an error occurs while opening the file.

#### Defined in

src/file.ts:35

***

### readLine()

> **readLine**(): `AsyncGenerator`\<`string`, `void`, `unknown`\>

Asynchronously reads lines from the opened file one at a time.

#### Returns

`AsyncGenerator`\<`string`, `void`, `unknown`\>

#### Throws

Thrown if the file is not open for reading.

#### Yields

The next line read from the file.

#### Defined in

src/file.ts:116

***

### writeToFile()

> **writeToFile**(`data`): `number`

Writes the provided data string to the opened file.

#### Parameters

• **data**: `string`

The data to write to the file.

#### Returns

`number`

The number of bytes written to the file.

#### Throws

Thrown if an error occurs while writing to the file.

#### Defined in

src/file.ts:99
