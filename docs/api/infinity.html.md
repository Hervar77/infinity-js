# infinity.html

Provides utilities for working with HTML content.

Module: `infinity.html`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [parser](#infinity.html.parser_class)

<div class="doc-toc-heading">Functions:</div>

- [decode](#infinity.html.decode_function)
- [encode](#infinity.html.encode_function)
- [toMarkdown](#infinity.html.toMarkdown_function)
- [toStructuredText](#infinity.html.toStructuredText_function)
- [toText](#infinity.html.toText_function)

<div class="doc-toc-heading">Interfaces:</div>

- [attributesArray](#infinity.html.parser.attributesArray_interface)

<div class="doc-toc-heading">Enums:</div>

- [partType](#infinity.html.parser.partType_enum)

</div>

---

<div class="doc-heading">Classes</div>

---

## parser {: #infinity.html.parser_class .doc-class}

A sequential HTML parser. Each call of [parse()](#infinity.html.parser.parse_function) reads the next part of the HTML code (tag, text content, comment, etc.) and provides its data in the `cur...` properties.

<div class="doc-toc" markdown="1">

**Properties:**

- [html](#infinity.html.parser.html_property)
- [normalize](#infinity.html.parser.normalize_property)
- [strict](#infinity.html.parser.strict_property)
- [code](#infinity.html.parser.code_property)
- [curAttributes](#infinity.html.parser.curAttributes_property)
- [curContent](#infinity.html.parser.curContent_property)
- [curPartType](#infinity.html.parser.curPartType_property)
- [curPosition](#infinity.html.parser.curPosition_property)
- [curTagName](#infinity.html.parser.curTagName_property)
- [text](#infinity.html.parser.text_property)

**Methods:**

- [constructor()](#infinity.html.parser.constructor_function)
- [clear()](#infinity.html.parser.clear_function)
- [free()](#infinity.html.parser.free_function)
- [loadFromFile()](#infinity.html.parser.loadFromFile_function)
- [loadFromStream()](#infinity.html.parser.loadFromStream_function)
- [parse()](#infinity.html.parser.parse_function)

</div>


Example:

```typescript
infinity.loadModule('infinity.html');
let myParser = new infinity.html.parser();

// Load HTML content
myParser.html = "<div data='test'>Hello <b>world</b>!</div>";

// Parse the HTML part by part
while (myParser.parse()) {
  if (myParser.curPartType == infinity.html.parser.partType.startTag)
    console.log('Tag: ' + myParser.curTagName + ', Attributes: ' + JSON.stringify(myParser.curAttributes));
  else if (myParser.curPartType == infinity.html.parser.partType.content)
    console.log('Content: ' + myParser.curContent);
}
//Tag: div, Attributes: [{"name":"data","value":"test"}]
//Content: Hello 
//Tag: b, Attributes: []
//...

myParser.free();
```

---

**Properties**

---

### html {: #infinity.html.parser.html_property .doc-property}

Type: `string`

Stores the HTML content to be parsed. This property should be set with the HTML string that needs to be processed before calling the parse() method. Setting it resets the parse position.

---

### normalize {: #infinity.html.parser.normalize_property .doc-property}

Type: `boolean`

If set to `true`, whitespace is trimmed from text content and attribute values. Default: `false`.

---

### strict {: #infinity.html.parser.strict_property .doc-property}

Type: `boolean`

If set to `true` (the default), [parse()](#infinity.html.parser.parse_function) throws an error on malformed HTML (e.g. missing closing characters, quotes or closing script/style tags, or an invalid XML prolog). If set to `false`, the parser tolerates these errors.

---

### code {: #infinity.html.parser.code_property .doc-property .doc-readonly}

Type: `string`

Returns the HTML code of the current part (e.g. `<div class="a">` for a start tag), rebuilt from the parsed data.

---

### curAttributes {: #infinity.html.parser.curAttributes_property .doc-property .doc-readonly}

Type: [`infinity.html.parser.attributesArray`](#infinity.html.parser.attributesArray_interface)

Holds the attributes of the current HTML element being parsed. This read-only property provides an array of attribute names and values for the current element.

---

### curContent {: #infinity.html.parser.curContent_property .doc-property .doc-readonly}

Type: `string`

Contains the text of the current part, if it is of the type `content`.

---

### curPartType {: #infinity.html.parser.curPartType_property .doc-property .doc-readonly}

Type: [`infinity.html.parser.partType`](#infinity.html.parser.partType_enum)

Contains the type of the current part. See [`partType`](#infinity.html.parser.partType_enum) for further details.

---

### curPosition {: #infinity.html.parser.curPosition_property .doc-property .doc-readonly}

Type: `string`

Indicates the current position of the parser within the HTML content in the format `'(row:column)'`.

---

### curTagName {: #infinity.html.parser.curTagName_property .doc-property .doc-readonly}

Type: `string`

Stores the name of the current HTML tag being parsed.

---

### text {: #infinity.html.parser.text_property .doc-property .doc-readonly}

Type: `string`

Returns the plain text of the complete HTML content (tags removed, entities decoded, line breaks for `br`, `p`, `tr` and `div` tags). Reading this property parses the whole content and changes the parse position.

---

**Methods**

---

### constructor() {: #infinity.html.parser.constructor_function .doc-function}

Creates a new instance of the HTML parser.

Signature:
```typescript
constructor( html?: string )
```

Parameters:

- html: `string`, optional
  >Initial HTML content to load into the parser.


Example:

```typescript
infinity.loadModule('infinity.html');
let myParser = new infinity.html.parser('<div>Hello World</div>');
```

---

### clear() {: #infinity.html.parser.clear_function .doc-function}

Resets the parser, clearing any loaded HTML content and resetting all internal states.

Signature:
```typescript
clear(): void
```

Example:

```typescript
myParser.clear();
```

---

### free() {: #infinity.html.parser.free_function .doc-function}

Frees up resources used by the parser. This method should be called to properly dispose of the parser when it's no longer needed. The instance must not be used afterwards.

Signature:
```typescript
free(): void
```

Example:

```typescript
myParser.free();
```

---

### loadFromFile() {: #infinity.html.parser.loadFromFile_function .doc-function}

Loads HTML content from a specified file into the parser.

**Note:** Up to version 3.10 this method was only registered under the name `readString`; since 3.11 it is available as `loadFromFile`, `readString` remains as an alias.

Signature:
```typescript
loadFromFile( fileName: string, encoding?: infinity.encoding ): void
```

Parameters:

- fileName: `string`
  >Filename, relative path (location relative to the folder with the used INFINITY.JS executable file) or absolute path to the file to examine.

- encoding: [`infinity.encoding`](infinity.encoding.md#infinity.encoding_enum), optional
  >Specifies the character encoding of the file. Default: UTF-8.


Example:

```typescript
myParser.loadFromFile('path/to/file.html');
```

---

### loadFromStream() {: #infinity.html.parser.loadFromStream_function .doc-function}

Loads HTML content from a provided stream into the parser.

Signature:
```typescript
loadFromStream( stream: infinity.stream, encoding?: infinity.encoding, fromBeginning?: boolean ): void
```

Parameters:

- stream: [`infinity.stream`](infinity.stream.md)
  >The stream from which to read the HTML content. See [infinity.stream](infinity.stream.md)

- encoding: [`infinity.encoding`](infinity.encoding.md#infinity.encoding_enum), optional
  >Specifies the character encoding of the stream content. Default: UTF-8.

- fromBeginning: `boolean`, optional
  >If `true` (the default), reading starts from the beginning of the stream, otherwise from the current position.


Example:

```typescript
myParser.loadFromStream(stream);
```

---

### parse() {: #infinity.html.parser.parse_function .doc-function}

Parses the next part of the loaded HTML content and updates the `cur...` properties. Returns `false` if the end of the content has been reached.

Signature:
```typescript
parse(): boolean
```

Return type: `boolean`

Example:

```typescript
myParser.parse();
```



---

<div class="doc-heading">Functions</div>

---

## decode() {: #infinity.html.decode_function .doc-function}

Decodes HTML entities in a string.

Signature:
```
decode( html: string ): string
```

Parameters:

- html: `string`
  >The string containing HTML entities to decode.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.html');
let decodedHtml = infinity.html.decode('&lt;div&gt;Hello World&lt;/div&gt;');
```

---

## encode() {: #infinity.html.encode_function .doc-function}

Encodes the special characters `&`, `<`, `>`, `"` and `'` in a string into HTML entities.

Signature:
```
encode( html: string ): string
```

Parameters:

- html: `string`
  >The string to encode.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.html');
let encodedHtml = infinity.html.encode('<div>Hello World</div>');
```

---

## toMarkdown() {: #infinity.html.toMarkdown_function .doc-function}

Converts HTML content to Markdown text.

Signature:
```
toMarkdown( html: string ): string
```

Parameters:

- html: `string`
  >The HTML content to convert.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.html');
let markdown = infinity.html.toMarkdown('<h1>Title</h1><p>Hello <a href="https://example.com">World</a></p>');
```

---

## toStructuredText() {: #infinity.html.toStructuredText_function .doc-function}

Converts HTML content to plain text while keeping the text structure (paragraphs, line breaks, lists, quotes, tables and links).

Signature:
```
toStructuredText( html: string ): string
```

Parameters:

- html: `string`
  >The HTML content to convert.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.html');
let text = infinity.html.toStructuredText('<ul><li>One</li><li>Two</li></ul>');
```

---

## toText() {: #infinity.html.toText_function .doc-function}

Converts HTML content to plain text, stripping out HTML tags and decoding entities. Line breaks are inserted for `br`, `p`, `tr` and `div` tags. Malformed HTML is tolerated.

Signature:
```
toText( html: string ): string
```

Parameters:

- html: `string`
  >The HTML content to convert to plain text.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.html');
let plainText = infinity.html.toText('<div>Hello <b>World</b></div>');
```


---

<div class="doc-heading">Interfaces</div>

---

## attributesArray {: #infinity.html.parser.attributesArray_interface .doc-interface}

Extends: `Array<{name: string, value: string}>`

An array structure used to store and manage HTML tag attributes. Each element of the array is an object representing a single attribute, with `name` and `value` properties.

### Properties:
- #### name
  >Type: `string`. The name of the attribute.
- #### value
  >Type: `string`. The value assigned to the attribute.


---

<div class="doc-heading">Enums</div>

---

## infinity.html.parser.partType {: #infinity.html.parser.partType_enum .doc-enum}

Values:

- emptyTag: `0`
  >Represents a self-closing tag in HTML, such as `img` or `br`.

- startTag: `1`
  >Indicates an opening HTML tag.

- endTag: `2`
  >Stands for a closing HTML tag.

- content: `3`
  >Represents the textual content within HTML tags.

- comment: `4`
  >Indicates an HTML comment.

- dtd: `5`
  >Denotes the Document Type Declaration in an HTML document.

- xmlProlog: `6`
  >Represents the XML prolog in HTML documents, often used in XHTML.

- script: `7`
  >Indicates a script tag and its content, e.g., <script>.

- style: `8`
  >Represents a style tag and its content, e.g., <style>.

Example:

```typescript
infinity.loadModule('infinity.html');
let partType = infinity.html.parser.partType.emptyTag;
```





