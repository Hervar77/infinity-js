# infinity.stream

Provides functionality for reading and writing data from and to streams.

Module: `infinity.stream`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [stream](#infinity.stream_class)

<div class="doc-toc-heading">Interfaces:</div>

- [byteArray](#infinity.stream.byteArray_interface)

</div>


Example:

```typescript
infinity.loadModule('infinity.stream');
infinity.loadModule('infinity.http');

let memStream = new infinity.stream();
let fileStream = new infinity.stream(infinity.current.root + '../stream.dat', infinity.fileMode.create | infinity.fileMode.shareDenyWrite, true);

try {
  let http = new infinity.http.client();

  try {
    http.timeout = 1000;
    http.getStream('https://localhost', fileStream);
  } finally {
    http.free();
    http = null;
  }

  console.debug(memStream.copyFrom(fileStream) + ' bytes copied');
  //52430 bytes copied

  memStream.position = 0;
  console.debug(memStream.readRawString(infinity.encoding.utf8));
  //<!DOCTYPE html>
  //...

} finally {
  fileStream.free();
  fileStream = null;

  memStream.free();
  memStream = null;
}
```


---

<div class="doc-heading">Interfaces</div>

---

## byteArray {: #infinity.stream.byteArray_interface .doc-interface}

Extends: `Array<number>`

An array of byte values (`0`-`255`), used by [readBytes()](#infinity.stream.readBytes_function) and [writeBytes()](#infinity.stream.writeBytes_function).

---

<div class="doc-heading">Classes</div>

---

## stream {: #infinity.stream_class .doc-class}

The class for operating with streams in INFINITY.JS. A stream created without parameters is a memory stream, a stream created with a filename is a file stream. All read and write methods operate at the current [position](#infinity.stream.position_property) and advance it.

<div class="doc-toc" markdown="1">

**Properties:**

- [position](#infinity.stream.position_property)
- [size](#infinity.stream.size_property)
- [fileName](#infinity.stream.fileName_property)

**Methods:**

- [constructor()](#infinity.stream.constructor_function)
- [constructor()](#infinity.stream.constructor_function)
- [copyFrom()](#infinity.stream.copyFrom_function)
- [free()](#infinity.stream.free_function)
- [read()](#infinity.stream.read_function)
- [readBoolean()](#infinity.stream.readBoolean_function)
- [readBytes()](#infinity.stream.readBytes_function)
- [readNumber()](#infinity.stream.readNumber_function)
- [readRawString()](#infinity.stream.readRawString_function)
- [readString()](#infinity.stream.readString_function)
- [write()](#infinity.stream.write_function)
- [writeBoolean()](#infinity.stream.writeBoolean_function)
- [writeBytes()](#infinity.stream.writeBytes_function)
- [writeNumber()](#infinity.stream.writeNumber_function)
- [writeRawString()](#infinity.stream.writeRawString_function)
- [writeString()](#infinity.stream.writeString_function)

</div>


Example:

```typescript
infinity.loadModule('infinity.stream');
let myStream = new infinity.stream('data.bin', infinity.fileMode.create);
myStream.free();
```

---

**Properties**

---

### position {: #infinity.stream.position_property .doc-property}

Type: `number`

Gets or sets the position (in bytes) within the current stream.

---

### size {: #infinity.stream.size_property .doc-property}

Type: `number`

Gets or sets the size of the stream in bytes. The stream will allocate memory as needed, when written to. You can set the size (in bytes) beforehand, however, to reduce memory re-allocation and increase performance. Setting a smaller size truncates the stream.

---

### fileName {: #infinity.stream.fileName_property .doc-property .doc-readonly}

Type: `string`

Gets the filename provided during stream object initialization. Throws an error for memory streams.

---

**Methods**

---

### constructor() {: #infinity.stream.constructor_function .doc-function}

Lets you create an INFINITY.JS stream object instance with input/output to a file with the possibility of specifying whether the file should be deleted automatically after object destruction. Throws an error if the file cannot be opened or created.

Signature:
```typescript
constructor( fileName: string, fileMode: infinity.fileMode, autoDelete?: boolean )
```

Parameters:

- fileName: `string`
  >Filename, relative path (location relative to the folder with the used INFINITY.JS executable file) or absolute path to the file which should be used.

- fileMode: `infinity.fileMode`
  >The mode for opening or creating the file according to [infinity.fileMode](infinity.fileMode.md).

- autoDelete: `boolean`, optional
  >Specifies whether the file should be deleted automatically when the stream is freed (with [free()](#infinity.stream.free_function) or by the garbage collector). Default: `false`.


Example:

```typescript
infinity.loadModule('infinity.stream');
let fileStream = new infinity.stream(infinity.current.root + '../stream.dat', infinity.fileMode.create | infinity.fileMode.shareDenyWrite);
```

---

### constructor() {: #infinity.stream.constructor_function .doc-function}

Lets you create an INFINITY.JS memory stream object instance. Doesn't accept parameters.

Signature:
```typescript
constructor()
```

Example:

```typescript
infinity.loadModule('infinity.stream');
let myStream = new infinity.stream();
```

---

### copyFrom() {: #infinity.stream.copyFrom_function .doc-function}

Copies the specified number of bytes from the current position of the provided stream to the current stream. If `count` is omitted or `0`, the complete source stream is copied from its beginning. Returns the number of bytes copied. Throws an error if the source stream contains less than `count` bytes after its current position.

Signature:
```typescript
copyFrom( stream: infinity.stream, count?: number ): number
```

Parameters:

- stream: `infinity.stream`
  >The stream object to copy from.

- count: `number`, optional
  >The number of bytes to copy. Default: `0` (complete stream).


Return type: `number`

Example:

```typescript
myStream.copyFrom(fileStream);
```

---

### free() {: #infinity.stream.free_function .doc-function}

Frees the memory previously occupied by the INFINITY.JS stream object instance and closes the file of a file stream. If buffered data of a file stream cannot be written (e.g. a file opened read-only), the file is closed anyway and an error is thrown. The object must not be used afterwards: all other methods and properties then throw an error. Calling free() again does nothing.

Signature:
```typescript
free(): void
```

Example:

```typescript
myStream.free();
```

---

### read() {: #infinity.stream.read_function .doc-function}

Reads and returns data from the current stream, if it was previously written to it with [write()](#infinity.stream.write_function) (a 4-byte length followed by UTF-8 encoded JSON, which is parsed). Returns `undefined` if the stored length is `0`.

Signature:
```typescript
read(): any
```

Return type: `any`

Example:

```typescript
myStream.read();
```

---

### readBoolean() {: #infinity.stream.readBoolean_function .doc-function}

Reads and returns a boolean value (1 byte) from the current stream, if it was previously written to it with [writeBoolean()](#infinity.stream.writeBoolean_function).

Signature:
```typescript
readBoolean(): boolean
```

Return type: `boolean`

Example:

```typescript
if( myStream.readBoolean() ){
  //..
}
```

---

### readBytes() {: #infinity.stream.readBytes_function .doc-function}

Reads the specified number of bytes from the current stream and returns them as an array of numbers.

Signature:
```typescript
readBytes( count?: number ): infinity.stream.byteArray
```

Parameters:

- count: `number`, optional
  >The number of bytes to read. Default: all bytes from the current position to the end of the stream. At most the bytes up to the end of the stream are returned.


Return type: [`infinity.stream.byteArray`](#infinity.stream.byteArray_interface)

Example:

```typescript
myStream.position = 0;
let header = myStream.readBytes(4);
```

---

### readNumber() {: #infinity.stream.readNumber_function .doc-function}

Reads and returns a number (8-byte double) from the current stream, if it was previously written to it with [writeNumber()](#infinity.stream.writeNumber_function).

Signature:
```typescript
readNumber(): number
```

Return type: `number`

Example:

```typescript
let number = myStream.readNumber();
```

---

### readString() {: #infinity.stream.readString_function .doc-function}

Reads and returns a string from the current stream, if it was previously written to it with [writeString()](#infinity.stream.writeString_function) (a 4-byte length in bytes followed by the encoded string).

Signature:
```typescript
readString( encoding?: infinity.encoding ): string
```

Parameters:

- encoding: [`infinity.encoding`](infinity.encoding.md), optional
  >The encoding of the string. Must match the encoding used for writing. Default: `infinity.encoding.utf8`.


Return type: `string`

Example:

```typescript
let string = myStream.readString();
```

---

### readRawString() {: #infinity.stream.readRawString_function .doc-function}

Reads the specified number of bytes from the current position of the stream and returns them decoded as a string (without length prefix, e.g. text written with [writeRawString()](#infinity.stream.writeRawString_function) or received via HTTP). A byte order mark (BOM) at the beginning of the data is skipped.

Signature:
```typescript
readRawString( encoding?: infinity.encoding, count?: number ): string
```

Parameters:

- encoding: [`infinity.encoding`](infinity.encoding.md), optional
  >Specifies the character encoding to be used for interpreting the bytes read from the stream. If omitted, the encoding is detected from a BOM, otherwise UTF-8 is used if the data is valid UTF-8, else Windows-1252.

- count: `number`, optional
  >The number of bytes to read from the stream. Default: all bytes from the current position to the end of the stream. At most the bytes up to the end of the stream are read.

Return type: `string`

Example:

```typescript
let string = myStream.readRawString(infinity.encoding.utf8, 100);
```

---

### write() {: #infinity.stream.write_function .doc-function}

Serializes the provided data as JSON and writes it to the current stream (a 4-byte length in bytes followed by the UTF-8 encoded JSON; before version 3.11 data with non-ASCII characters was written incompletely and could not be read). Reading will then be possible with [read()](#infinity.stream.read_function).

Signature:
```typescript
write( value: any ): void;
```

Parameters:

- value: `any`
  >The data to be written.


Example:

```typescript
myStream.write({data1: 'abc', 'code': 321, 'flag': true});
```

---

### writeBoolean() {: #infinity.stream.writeBoolean_function .doc-function}

Writes the provided boolean value (1 byte) to the current stream. Reading will then be possible with [readBoolean()](#infinity.stream.readBoolean_function).

Signature:
```typescript
writeBoolean( value: boolean ): void
```

Parameters:

- value: `boolean`
  >The boolean value to be written.


Example:

```typescript
myStream.writeBoolean(true);
```

---

### writeBytes() {: #infinity.stream.writeBytes_function .doc-function}

Writes the provided bytes to the current stream. Reading will then be possible with [readBytes()](#infinity.stream.readBytes_function).

Signature:
```typescript
writeBytes( value: infinity.stream.byteArray ): void
```

Parameters:

- value: [`infinity.stream.byteArray`](#infinity.stream.byteArray_interface)
  >An array of byte values (`0`-`255`) to be written.


Example:

```typescript
myStream.writeBytes([0x25, 0x50, 0x44, 0x46]);
```

---

### writeNumber() {: #infinity.stream.writeNumber_function .doc-function}

Writes the provided number (8-byte double) to the current stream. Reading will then be possible with [readNumber()](#infinity.stream.readNumber_function).

Signature:
```typescript
writeNumber( value: number ): void
```

Parameters:

- value: `number`
  >The number to be written.


Example:

```typescript
myStream.writeNumber(321);
```

---

### writeRawString() {: #infinity.stream.writeRawString_function .doc-function}

Writes the provided string (without length prefix) at the current position of the stream (before version 3.11 the string was always appended at the end of the stream). Reading will then be possible with [readRawString()](#infinity.stream.readRawString_function).

Signature:
```typescript
writeRawString( value: string, encoding?: infinity.encoding, writeBom?: boolean ): void
```

Parameters:

- value: `string`
  >The string to be written to the stream.

- encoding: [`infinity.encoding`](infinity.encoding.md), optional
  >Specifies the character encoding to be used when writing the string to the stream. Default: `infinity.encoding.utf8`.

- writeBom: `boolean`, optional
  >Writes a Byte Order Mark (BOM) of the encoding before the string, if the string is written at the beginning of the stream (position `0`). Default: `false`.


Example:

```typescript
myStream.writeRawString('Hello, world!', infinity.encoding.utf8);
```

---

### writeString() {: #infinity.stream.writeString_function .doc-function}

Writes the provided string to the current stream (a 4-byte length in bytes followed by the encoded string). Reading will then be possible with [readString()](#infinity.stream.readString_function).

Signature:
```typescript
writeString( value: string, encoding?: infinity.encoding ): void
```

Parameters:

- value: `string`
  >The string to be written.

- encoding: [`infinity.encoding`](infinity.encoding.md), optional
  >An [infinity.encoding](infinity.encoding.md) enum for the string. Default: `infinity.encoding.utf8`.


Example:

```typescript
myStream.writeString('abc');
```



