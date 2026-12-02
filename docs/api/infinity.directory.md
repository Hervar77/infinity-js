# infinity.directory

Provides directory manipulation and examination functionality.

Module: `infinity.fileSystem`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Interfaces:</div>

- [stringArray](#infinity.directory.stringArray_interface)

<div class="doc-toc-heading">Functions:</div>

- [create](#infinity.directory.create_function)
- [exists](#infinity.directory.exists_function)
- [freeSpace](#infinity.directory.freeSpace_function)
- [list](#infinity.directory.list_function)
- [move](#infinity.directory.move_function)
- [remove](#infinity.directory.remove_function)
- [totalSpace](#infinity.directory.totalSpace_function)

<div class="doc-toc-heading">Enums:</div>

- [filter](#infinity.directory.filter_enum)

</div>


Example:

```typescript
infinity.loadModule('infinity.fileSystem');

if(!infinity.directory.exists('testDir')){
  
    infinity.directory.create('testDir/testDir2');
    console.debug(infinity.directory.list('testDir', '*', 0));
    //["testDir/testDir2"]

    infinity.directory.move('testDir/testDir2', 'testDir2');
    infinity.directory.remove('testDir2');
    
    console.debug(infinity.directory.list('./', '*', 0));
    //["./testDir"]
    
    infinity.directory.remove('testDir');
}
```

---

<div class="doc-heading">Interfaces</div>

---

## stringArray {: #infinity.directory.stringArray_interface .doc-interface}

Extends: `Array<string>`

An array of strings.


---

<div class="doc-heading">Functions</div>

---

## create() {: #infinity.directory.create_function .doc-function}

Creates a directory with the specified name, including all missing parent directories. Returns `true` if the directory was created or already exists, otherwise `false`.

Signature:
```
create( directory: string ): boolean
```

Parameters:

- directory: `string`
  >The name of the directory to be created.


Return type: `boolean`

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
if ( infinity.directory.create(directory) ) {
  //...
}
```

---

## exists() {: #infinity.directory.exists_function .doc-function}

Indicates whether a directory with the specified name exists.

Signature:
```
exists( directory: string ): boolean
```

Parameters:

- directory: `string`
  >The name of the directory to be checked for.


Return type: `boolean`

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
if ( infinity.directory.exists(directory) ) {
  //...
}
```

---

## freeSpace() {: #infinity.directory.freeSpace_function .doc-function}

Returns the number of free bytes on the volume containing the specified path that are available to the current process (respecting disk quotas; like the "Available" column of `df`). Returns `-1` if the value cannot be determined (e.g. because the path does not exist).

Signature:
```
freeSpace( directory: string ): number
```

Parameters:

- directory: `string`
  >A path on the volume to examine.


Return type: `number`

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
let free = infinity.directory.freeSpace(infinity.current.root);
if ( free >= 0 && free < 1024 * 1024 * 1024 ) {
  console.warn('Less than 1 GB free disk space');
}
```

---

## list() {: #infinity.directory.list_function .doc-function}

Returns a [infinity.directory.stringArray](#infinity.directory.stringArray_interface) of contents of the specified directory (not recursive). Each entry is the given directory path followed by the entry's name, using `/` as path delimiter. Shows only files that are not hidden, system, read-only or symbolic links by default, but can be adjusted otherwise through the filter parameter. The entries `.` and `..` are never returned.

Signature:
```
list( directory: string, mask?: string, filter?: infinity.directory.filter ): infinity.directory.stringArray
```

Parameters:

- directory: `string`
  >The directory to look in.

- mask: `string`, optional
  >A search mask with wildcards (`*`, `?`), e.g. `'*.txt'`. Default: `'*'`.

- filter: [infinity.directory.filter](#infinity.directory.filter_enum), optional
  >A combination of [infinity.directory.filter](#infinity.directory.filter_enum) flags, allowing to specify the type of elements to search for. Default: `infinity.directory.filter.files`.


Return type: [infinity.directory.stringArray](#infinity.directory.stringArray_interface)

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
let directories = infinity.directory.list('c:/', '*',infinity.directory.filter.files | infinity.directory.filter.directories);
console.debug(directories);
```

---

## move() {: #infinity.directory.move_function .doc-function}

Moves all files and subdirectories of the source directory into the target directory and then removes the source directory. The target directory (including missing parent directories) is created if necessary; existing files in it are overwritten. Returns `false` if the target directory could not be created or any element could not be moved.

Signature:
```
move( srcDirectory: string, dstDirectory: string ): boolean
```

Parameters:

- srcDirectory: `string`
  >The path to the source directory.

- dstDirectory: `string`
  >The path to the target directory, which receives the contents of the source directory. To keep the name of the source directory, include it at the end of this path.


Return type: `boolean`

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
if ( infinity.directory.move('c:/tmp/toBeMoved', 'c:/tmp/toHold/toBeMoved') ) {
  //...
}
```

---

## remove() {: #infinity.directory.remove_function .doc-function}

Removes the specified directory, if it is empty (or including its contents, if `recursive` is `true`). Returns `false` if the directory does not exist or could not be removed.

Signature:
```
remove( directory: string, recursive?: boolean ): boolean
```

Parameters:

- directory: `string`
  >The path of the directory to remove. If the directory has contents, it will not be deleted and the function will return `false`, unless the parameter `recursive` is set to `true`.

- recursive: `boolean`, optional
  >Whether to remove the directory and all its contents, including any subdirectories and files. Default: `false`.


Return type: `boolean`

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
if ( infinity.directory.remove('c:/tmp/toBeDeleted/') ) {
  //...
}
```

---

## totalSpace() {: #infinity.directory.totalSpace_function .doc-function}

Returns the total size in bytes of the volume containing the specified path. Returns `-1` if the value cannot be determined (e.g. because the path does not exist).

Signature:
```
totalSpace( directory: string ): number
```

Parameters:

- directory: `string`
  >A path on the volume to examine.


Return type: `number`

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
let total = infinity.directory.totalSpace(infinity.current.root);
let free = infinity.directory.freeSpace(infinity.current.root);
if ( total > 0 && free >= 0 ) {
  console.debug('Disk usage: ' + Math.round((total - free) / total * 100) + '%');
}
```



---

<div class="doc-heading">Enums</div>

---

## infinity.directory.filter {: #infinity.directory.filter_enum .doc-enum}

Flags for [list()](#infinity.directory.list_function), combinable with `|`. `files` and `directories` select the element types to return. `hidden`, `system`, `readOnly` and `symLink` don't restrict the result to such elements, but additionally include them; without these flags, such elements are excluded.

Values:

- none: `0`
  >No filter (show all elements, including hidden, system, read-only elements and symbolic links).

- files: `1`
  >Include files.

- directories: `2`
  >Include directories.

- hidden: `4`
  >Include hidden elements.

- system: `8`
  >Include system elements.

- readOnly: `16`
  >Include read-only elements.

- symLink: `32`
  >Include symbolic links.

Example:

```typescript
infinity.loadModule('infinity.fileSystem');
let filter = infinity.directory.filter.files | infinity.directory.filter.directories;
```





