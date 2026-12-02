# Extensions

INFINITY.JS supports native extensions written in C/C++ or Delphi/Pascal that can extend the runtime with custom functionality. Extensions are dynamically loaded libraries (DLL on Windows, SO on Linux, DYLIB on macOS) that expose functions to the JavaScript runtime through a standardized interface.

## Overview

Native extensions allow you to:

- **Access system APIs** not directly available in JavaScript
- **Integrate third-party libraries** (e.g., image processing, OCR, hardware access)
- **Optimize performance-critical code** by implementing it in native code
- **Extend the runtime** with custom namespaces, classes, and functions

Extensions are loaded into the INFINITY.JS runtime and can be accessed just like built-in modules through the `infinity` namespace.

## Extension Architecture

Each extension must implement five required exported functions:

| Function | Purpose |
|----------|---------|
| `IFVersion()` | Returns the extension version string |
| `IFNamespace()` | Returns the JavaScript namespace for the extension |
| `IFLoadExtension()` | Called once when the extension is loaded |
| `IFUnloadExtension()` | Called once when the extension is unloaded |
| `IFInitRuntime()` | Called for each JavaScript runtime to register functions and properties |

## Creating Extensions

### C/C++ Extensions

#### Required Files

- **Header file** (`example.h`) - Declares exported functions
- **Source file** (`example.c` or `.cpp`) - Implements the extension logic
- **MuJS header** (`libmujs.h`) - JavaScript engine interface
- **Compile script** - Platform-specific build script

#### Example Extension (C)

**example.h:**
```c
#ifdef __cplusplus
extern "C" {
#endif

#if defined(_MSC_VER)
  #define DLLEXPORT __declspec(dllexport)
#else
  #define DLLEXPORT
#endif

#include "libmujs.h"

extern DLLEXPORT const char *IFVersion();
extern DLLEXPORT const char *IFNamespace();
extern DLLEXPORT void IFLoadExtension();
extern DLLEXPORT void IFUnloadExtension();
extern DLLEXPORT void IFInitRuntime(js_State *J);

#ifdef __cplusplus
}
#endif
```

**example.c:**
```c
#include <stdio.h>
#include "example.h"
#include "MuJS/lib/libmujs.c"

// JavaScript function: infinity.example.echo(text)
void IFEchoJs(js_State *J) {
    if (js_isdefined(J, 1) == 0)
        js_syntaxerror(J, "Invalid number of parameters");
    else
        js_pushstring(J, js_tostring(J, 1));
}

// Return extension version
DLLEXPORT const char *IFVersion() {
    return "1.0.0";
}

// Return JavaScript namespace
DLLEXPORT const char *IFNamespace() {
    return "infinity.example";
}

// Called when extension is loaded
DLLEXPORT void IFLoadExtension() {
    // Initialize extension resources here
}

// Called when extension is unloaded
DLLEXPORT void IFUnloadExtension() {
    // Clean up extension resources here
}

// Register functions and properties in the JavaScript runtime
DLLEXPORT void IFInitRuntime(js_State *J) {
    js_newobject(J);

    // Add a string property
    js_pushstring(J, "Some property value");
    js_defproperty(J, -2, "stringProp", 0);

    // Add a function
    js_newcfunction(J, IFEchoJs, "echo", 1);
    js_defproperty(J, -2, "echo", JS_READONLY | JS_DONTCONF);

    // Register the namespace
    js_defproperty(J, -2, "example", JS_READONLY | JS_DONTCONF);
    js_freestate(J);
}
```

#### Compiling C Extensions

**Windows (x64):**
```batch
gcc -shared -o example.dll example.c -I. -O2
```

**Linux:**
```bash
gcc -shared -fPIC -o example.so example.c -I. -O2
```

**macOS:**
```bash
gcc -shared -fPIC -o example.dylib example.c -I. -O2
```

### Delphi/Pascal Extensions

#### Example Extension (Delphi)

**example.dpr:**
```pascal
library example;

uses
  libmujs,
  System.SysUtils;

{$R *.res}

procedure IFEchoJs(State: PJS_State); cdecl;
begin
  if JS_IsDefined(State, 1) = 0 then
    JS_SyntaxError(State, 'Invalid number of parameters')
  else
    JS_PushString(State, JS_ToString(State, 1));
end;

function IFVersion: MarshaledAString; cdecl;
begin
  Result := MarshaledAString(StringToCESU8('1.0.0'));
end;

function IFNamespace: MarshaledAString; cdecl;
begin
  Result := MarshaledAString(StringToCESU8('infinity.example'));
end;

procedure IFLoadExtension; cdecl;
begin
  if not InitMuJS(ExtractFilePath(ParamStr(0))) then
    raise Exception.Create('Cannot initialize javascript engine');
end;

procedure IFUnloadExtension; cdecl;
begin
  CloseMuJS;
end;

procedure IFInitRuntime(State: PJS_State); cdecl;
begin
  JS_NewObject(State);

  JS_PushString(State, 'Some property value');
  JS_DefProperty(State, -2, 'stringProp', 0);

  JS_NewCFunction(State, @IFEchoJs, 'echo', 1);
  JS_DefProperty(State, -2, 'echo', JS_READONLY or JS_DONTCONF);

  JS_DefProperty(State, -2, 'example', JS_READONLY or JS_DONTCONF);
end;

exports
  IFVersion,
  IFNamespace,
  IFLoadExtension,
  IFUnloadExtension,
  IFInitRuntime;

end.
```

## MuJS JavaScript Engine Interface

INFINITY.JS uses the MuJS JavaScript engine. Extensions interact with the runtime through the MuJS C API.

### Common MuJS Functions

#### Stack Operations

```c
// Push values onto the stack
js_pushstring(J, "text");           // Push string
js_pushnumber(J, 42);               // Push number
js_pushboolean(J, 1);               // Push boolean
js_pushnull(J);                     // Push null
js_pushundefined(J);                // Push undefined

// Get values from the stack
const char *str = js_tostring(J, index);
double num = js_tonumber(J, index);
int bool = js_toboolean(J, index);
```

#### Object Creation

```c
// Create a new object
js_newobject(J);

// Add properties
js_pushstring(J, "value");
js_defproperty(J, -2, "propertyName", 0);

// Create a new function
js_newcfunction(J, MyFunction, "functionName", argCount);
```

#### Type Checking

```c
int js_isundefined(J, index);
int js_isnull(J, index);
int js_isboolean(J, index);
int js_isnumber(J, index);
int js_isstring(J, index);
int js_isobject(J, index);
int js_isdefined(J, index);  // Not null or undefined
```

#### Error Handling

```c
js_error(J, "Error message");
js_syntaxerror(J, "Syntax error message");
js_typeerror(J, "Type error message");
```

## Installing Extensions

Extensions must be placed in the `extensions` directory of your INFINITY.JS installation:

```
infinity/
  bin/
    infinity.exe (or infinity)
    extensions/
      example.dll (or .so or .dylib)
      myextension.dll
```

## Loading Extensions

**Note:** Extensions are typically loaded automatically by the INFINITY.JS runtime at startup if they are present in the `extensions` directory. The specific method for loading extensions may vary depending on your INFINITY.JS version and configuration. Consult your INFINITY.JS runtime documentation for the exact loading mechanism.

Once loaded, extensions can be accessed through their namespace:

```typescript
// Use the extension (assuming it's been loaded)
console.log(infinity.example.stringProp);  // "Some property value"
let result = infinity.example.echo('Hello from extension!');
console.log(result);  // "Hello from extension!"
```

## Extension Namespaces

The namespace returned by `IFNamespace()` determines where your extension appears in the JavaScript runtime:

| Namespace | Access Pattern |
|-----------|---------------|
| `infinity.example` | `infinity.example.functionName()` |
| `infinity.mylib` | `infinity.mylib.functionName()` |
| `infinity.ocr` | `infinity.ocr.recognize()` |

**Note:** All extension namespaces must start with `infinity.` to maintain consistency with the runtime API.

## Advanced Topics

### Managing State

Extensions can maintain their own state between calls:

```c
// Global state
static int call_count = 0;

void MyFunction(js_State *J) {
    call_count++;
    js_pushnumber(J, call_count);
}
```

### Working with Objects

```c
void CreateComplexObject(js_State *J) {
    // Create main object
    js_newobject(J);

    // Add nested object
    js_newobject(J);
    js_pushstring(J, "nested value");
    js_defproperty(J, -2, "nestedProp", 0);
    js_defproperty(J, -2, "nested", 0);

    // Add array
    js_newarray(J);
    js_pushstring(J, "item1");
    js_setindex(J, -2, 0);
    js_pushstring(J, "item2");
    js_setindex(J, -2, 1);
    js_defproperty(J, -2, "items", 0);
}
```

### Error Handling in Extensions

```c
void SafeFunction(js_State *J) {
    if (js_isdefined(J, 1) == 0) {
        js_error(J, "Missing required parameter");
        return;
    }

    const char *param = js_tostring(J, 1);

    // Perform operation
    if (operation_failed) {
        js_error(J, "Operation failed: reason");
        return;
    }

    // Return result
    js_pushstring(J, result);
}
```

### Memory Management

```c
void IFInitRuntime(js_State *J) {
    // Allocate resources
    char *buffer = malloc(1024);

    // Use resources
    // ...

    // Important: Free resources before returning
    free(buffer);

    // Don't forget to free the state
    js_freestate(J);
}
```

## Real-World Examples

INFINITY.JS includes several native extensions in the `src` directory:

- **OCR Extension** - Optical Character Recognition using Tesseract
- **PDF Extension** - PDF manipulation and text extraction

These extensions demonstrate advanced integration patterns and can serve as templates for your own extensions.

## Best Practices

1. **Version Your Extensions**
   - Return meaningful version strings from `IFVersion()`
   - Document breaking changes

2. **Use Descriptive Namespaces**
   - Choose clear, unique namespace names
   - Avoid conflicts with existing modules

3. **Validate Parameters**
   - Always check parameter count and types
   - Provide clear error messages

4. **Clean Up Resources**
   - Release memory in `IFUnloadExtension()`
   - Free allocated resources properly

5. **Thread Safety**
   - INFINITY.JS is multi-threaded
   - Use appropriate synchronization for shared state

6. **Error Handling**
   - Use `js_error()` for runtime errors
   - Provide descriptive error messages
   - Don't crash - return errors gracefully

7. **Documentation**
   - Document your extension's API
   - Provide usage examples
   - Include type definitions if possible

## Platform-Specific Considerations

### Windows

- Use `.dll` extension
- Export functions using `__declspec(dllexport)`
- Compile with MSVC or MinGW/GCC

### Linux

- Use `.so` extension
- Compile with `-fPIC` flag
- Test on multiple distributions

### macOS

- Use `.dylib` extension
- Compile with `-fPIC` flag
- Code sign for distribution

## Debugging Extensions

### Logging

Use INFINITY.JS's console output from extensions:

```c
void MyFunction(js_State *J) {
    // Log to console
    js_getglobal(J, "console");
    js_getproperty(J, -1, "log");
    js_pushstring(J, "Debug message from extension");
    js_call(J, 0);
    js_pop(J, 2);
}
```

### Testing

Create test scripts to verify extension functionality:

```typescript
// Test basic functionality (assuming extension is loaded)
try {
    let result = infinity.example.echo('test');
    console.assert(result === 'test', 'Echo test failed');
    console.log('✓ Echo test passed');
} catch (e) {
    console.error('✗ Echo test failed:', e);
}
```

## Troubleshooting

### Extension Not Loading

- Verify the file is in the `extensions` directory
- Check file permissions (must be executable)
- Ensure all required functions are exported
- Verify compatibility with INFINITY.JS version

### Crashes

- Check for memory leaks
- Verify proper stack management
- Ensure thread safety
- Add error handling for edge cases

### Incorrect Results

- Validate input parameters
- Check return value types
- Verify stack operations
- Test with various inputs

## Resources

- Example extensions: `dist/extensions/example c` and `dist/extensions/example delphi`
- MuJS documentation: [https://mujs.com/](https://mujs.com/)
- INFINITY.JS source code: Native extensions in `src` directory
