# infinity.template

Provides HTML templating functionality with variables, conditional execution, loops and includes by using a special syntax inside curly brackets.

Module: `infinity.template`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [template](#infinity.template_class)

</div>


## Template Syntax

A template is an HTML file containing expressions in curly brackets. The template is compiled into a script that is executed in a separate JavaScript engine when [render()](#infinity.template.render_function) is called. All properties of [`vars`](#infinity.template.vars_property) and [`html`](#infinity.template.html_property) are available as global variables inside the template expressions.

| Syntax | Description |
|--------|-------------|
| `{%expression}` | Outputs the result of the JavaScript expression (e.g. `{%name}` or `{%i + 1}`). The output is not encoded; string values of `vars` are HTML entity encoded before rendering, values of `html` are not. |
| `{#if condition}` ... `{:else if condition}` ... `{:else}` ... `{/if}` | Conditional output. |
| `{#each items as item}` ... `{/each}`<br>`{#each items as item, index}` ... `{/each}` | Loop over the elements of an array (`items` must be a variable name). |
| `{@code statements}` | Executes JavaScript statements (e.g. `{@code var count = 0;}`). |
| `{@include file.html}`<br>`{@include file.html vars (a, b) html (c)}` | Renders another template file from the document root folder (the file name may only contain letters, digits, `_`, `.` and `-`) at this position. The listed variables are passed to the `vars` or `html` object of the included template (a space is required between `vars`/`html` and the opening parenthesis). |

HTML comments (`<!-- ... -->`) are removed from the output and expressions inside comments are not evaluated. Inside the template, the global variables `documentRoot`, `caching`, `expire` and `debug` contain the settings of the rendering template object.


Example:

main.ts:
```typescript
infinity.loadModule('infinity.http');

let myServer = new infinity.http.server(false, false, false, false, false, 80);

myServer.registerHandler(infinity.http.server.handler.custom, '/', '/custom.js');

myServer.start();

while (!infinity.terminated) {
  infinity.event.processQueue();
  infinity.sleep(25);
}

myServer.stop();
```


custom.ts:
```typescript
infinity.loadModule('infinity.template');

let myTemplate = new infinity.template(infinity.current.root + '../templates/');

try {
  let isCached = myTemplate.loadFromFile('index.html');

  if (!isCached) {
    myTemplate.vars['content'] = 'Loaded variable content';
    myTemplate.vars['muchdata'] = ['Data1', 'Data2', 'Data3'];
    myTemplate.vars['muchinfo'] = [{title: 'Title1', key: 'Info1'}, {title: 'Title2', key: 'Info2'}];
    myTemplate.html['tag'] = '<b>bold</b>';
  }

  infinity.http.response.contentType = 'text/html; charset="UTF-8"';
  infinity.http.response.encoding = infinity.encoding.utf8;
  infinity.http.response.contentText = myTemplate.render();
} finally {
  myTemplate.free();
}
```


index.html:
```html
<html>
<head>
<title>INFINITY.JS Template</title>
</head>
<body>
<p>{%content}</p>
<p>Not encoded: {%tag}</p>

{#if muchdata.length > 0}
  <ul>
  {#each muchdata as item, i}
    <li>{%i + 1}: {%item}</li>
  {/each}
  </ul>
{:else}
  <p>No data</p>
{/if}

<table border="1" cellspacing="0">
{#each muchinfo as info}
  <tr><td>{%info.title}</td><td>{%info.key}</td></tr>
{/each}
</table>

</body>
</html>
```

Folder structure:
```
+ example
  + ts
    - main.ts
    - custom.ts
  + templates
    - index.html
```

---

<div class="doc-heading">Classes</div>

---

## template {: #infinity.template_class .doc-class}

The class for operating with HTML templates in INFINITY.JS.

<div class="doc-toc" markdown="1">

**Properties:**

- [caching](#infinity.template.caching_property)
- [debug](#infinity.template.debug_property)
- [documentRoot](#infinity.template.documentRoot_property)
- [expire](#infinity.template.expire_property)
- [html](#infinity.template.html_property)
- [vars](#infinity.template.vars_property)

**Methods:**

- [constructor()](#infinity.template.constructor_function)
- [clear()](#infinity.template.clear_function)
- [free()](#infinity.template.free_function)
- [invalidate()](#infinity.template.invalidate_function)
- [isCached()](#infinity.template.isCached_function)
- [loadFromFile()](#infinity.template.loadFromFile_function)
- [loadFromStream()](#infinity.template.loadFromStream_function)
- [render()](#infinity.template.render_function)

</div>


Example:

```typescript
infinity.loadModule('infinity.template');
let myTemplate = new infinity.template(infinity.current.root + '../templates/');
```

---

**Properties**

---

### caching {: #infinity.template.caching_property .doc-property}

Type: `boolean`

Specifies whether the rendered HTML output should be cached. If enabled, [render()](#infinity.template.render_function) stores its result in a cache (shared by all template objects, identified by the template name), and [loadFromFile()](#infinity.template.loadFromFile_function) / [loadFromStream()](#infinity.template.loadFromStream_function) load the cached output instead of the template (and return `true`), as long as the cache entry has not expired. A cached output is returned by [render()](#infinity.template.render_function) unchanged, regardless of the current variables. Default: `false`.

---

### debug {: #infinity.template.debug_property .doc-property}

Type: `boolean`

If set to `true`, [render()](#infinity.template.render_function) returns the JavaScript source code generated from the template instead of the rendered output. Default: `false`.

---

### documentRoot {: #infinity.template.documentRoot_property .doc-property .doc-readonly}

Type: `string`

Gets the absolute path to the root folder for the template files (with trailing path delimiter).

---

### expire {: #infinity.template.expire_property .doc-property}

Type: `number`

Gets or sets the cache expiration time in seconds for the rendered output (see [caching](#infinity.template.caching_property)). `0` (the default) means that cached output does not expire. Negative values throw an error.

---

### html {: #infinity.template.html_property .doc-property}

Type: `object`

Variables for the template that are not HTML entity encoded (e.g. HTML fragments). Each property of the object is available as global variable inside the template. Every template object has its own `html` object (up to 3.10 it was shared by all template objects of a runtime).

---

### vars {: #infinity.template.vars_property .doc-property}

Type: `object`

Variables for the template. Each property of the object is available as global variable inside the template. All string values (also inside nested objects and arrays) are HTML entity encoded before rendering. Every template object has its own `vars` object (up to 3.10 it was shared by all template objects of a runtime). Variables passed to an included template with `@include ... vars(...)` are encoded only once (up to 3.10 they were encoded twice).

---

**Methods**

---

### constructor() {: #infinity.template.constructor_function .doc-function}

Lets you create an INFINITY.JS template object instance.

Signature:
```typescript
constructor( documentRoot: string )
```

Parameters:

- documentRoot: `string`
  >The path to the root folder for the template files. Template names passed to the other methods are relative to this folder.


Example:

```typescript
infinity.loadModule('infinity.template');
let myTemplate = new infinity.template(infinity.current.root + '../templates/');
```

---

### clear() {: #infinity.template.clear_function .doc-function}

Clears the currently loaded template from memory and resets [vars](#infinity.template.vars_property) and [html](#infinity.template.html_property) to empty objects.

Signature:
```typescript
clear(): void
```

Example:

```typescript
myTemplate.clear();
```

---

### free() {: #infinity.template.free_function .doc-function}

Frees the memory previously occupied by the template object instance. The instance must not be used afterwards.

Signature:
```typescript
free(): void
```

Example:

```typescript
myTemplate.free();
```

---

### invalidate() {: #infinity.template.invalidate_function .doc-function}

Removes the cached rendered output of the specified template (see [caching](#infinity.template.caching_property)).

Signature:
```typescript
invalidate( templateName: string ): void
```

Parameters:

- templateName: `string`
  >The name of the template (relative to the document root) which should be invalidated inside the cache.



Example:

```typescript
myTemplate.invalidate('index.html');
```

---

### isCached() {: #infinity.template.isCached_function .doc-function}

Reports whether there is a non-expired cached rendered output for the specified template. Always returns `false` if [caching](#infinity.template.caching_property) is disabled.

Signature:
```typescript
isCached( templateName: string ): boolean
```

Parameters:

- templateName: `string`
  >The name of the template (relative to the document root) for which the cache should be checked.


Return type: `boolean`

Example:

```typescript
myTemplate.isCached('index.html');
```

---

### loadFromFile() {: #infinity.template.loadFromFile_function .doc-function}

Loads a template from the specified file (relative to the document root) into memory. Returns `true` if [caching](#infinity.template.caching_property) is enabled and a cached rendered output of the template was loaded instead; in this case, the variables do not need to be set before calling [render()](#infinity.template.render_function). Compiled templates are cached internally and recompiled when the file changes.

Signature:
```typescript
loadFromFile( templateName: string ): boolean
```

Parameters:

- templateName: `string`
  >The name of the template file to be loaded.


Return type: `boolean`

Example:

```typescript
myTemplate.loadFromFile('index.html');
```

---

### loadFromStream() {: #infinity.template.loadFromStream_function .doc-function}

Loads a template from the specified stream into memory. Returns `true` if [caching](#infinity.template.caching_property) is enabled and a cached rendered output for the given template name was loaded instead. Note that the compiled template is cached internally under the given template name: once a template has been compiled for a name, later calls with the same name use the compiled template and do not read the stream again.

Signature:
```typescript
loadFromStream( stream: infinity.stream, templateName: string ): boolean
```

Parameters:

- stream: [`infinity.stream`](infinity.stream.md)
  >The stream object to load from.

- templateName: `string`
  >The name identifying the template (used for caching and error messages).


Return type: `boolean`

Example:

```typescript
myTemplate.loadFromStream(stream, 'generated.html');
```

---

### render() {: #infinity.template.render_function .doc-function}

Executes the loaded template with the current [`vars`](#infinity.template.vars_property) and [`html`](#infinity.template.html_property) and returns the rendered output. Throws an error if the template contains a syntax or runtime error.

Signature:
```typescript
render(): string
```

Return type: `string`

Example:

```typescript
infinity.http.response.contentText = myTemplate.render();
```



