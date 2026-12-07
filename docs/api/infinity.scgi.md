# infinity.scgi

Provides functionality for setting up an INFINITY.JS instance as a SCGI server.

Module: `infinity.scgi`

## SCGI Server Architecture Overview

The INFINITY.JS SCGI server uses the same multi-threaded architecture as HTTP and HTTP/2 servers. SCGI (Simple Common Gateway Interface) is designed to work behind a web server (like Nginx or Apache) that forwards requests via the SCGI protocol.

### Architecture Highlights

```mermaid
graph LR
    WebServer["Web Server<br/>(Nginx/Apache)"]
    Listener["SCGI Listener<br/>(Port 9000)"]
    Queue["Connection Queue"]
    Workers["Worker Thread Pool<br/>(poolSize)"]
    Handlers["Request Handlers<br/>JavaScript Engine"]

    Client["HTTP Client"]

    Client -->|"HTTP Request"| WebServer
    WebServer -->|"SCGI Protocol"| Listener
    Listener --> Queue
    Queue -.-> Workers
    Workers --> Handlers
    Handlers -.->|"SCGI Response"| WebServer
    WebServer -.->|"HTTP Response"| Client

    style WebServer fill:#9c27b0
    style Listener fill:#ab47bc
    style Queue fill:#ffa726
    style Workers fill:#7cb342
    style Handlers fill:#26c6da
```

**SCGI Architecture:**
- **Reverse Proxy Setup**: Web server (Nginx/Apache) forwards requests to SCGI server
- **Same Threading Model**: Uses `maxConnections` and `poolSize` parameters
- **Protocol Simplicity**: Netstring-based protocol simpler than FastCGI
- **Performance**: Similar to HTTP server with proxy overhead

**Typical Nginx Configuration:**
```nginx
location / {
    scgi_pass 127.0.0.1:9000;
    include scgi_params;
}
```

**Example Server Setup:**
```typescript
infinity.loadModule('infinity.scgi');

let scgi = new infinity.scgi.server(
    false,   // allowCrossOrigin
    false,   // compress
    true,    // accessLog
    9000,    // port
    1024,    // maxConnections
    64       // poolSize
);

scgi.registerHandler(infinity.scgi.server.handler.staticFile, '/', '../web/');
scgi.registerHandler(infinity.scgi.server.handler.jsonRpc, '/api/v1/jsonrpc');
scgi.start();
```

For detailed thread pool architecture and configuration guidelines, see [HTTP Server Architecture Overview](infinity.http.md#http-server-architecture-overview).

---

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [server](#infinity.scgi.server_class)

<div class="doc-toc-heading">Namespaces:</div>

- [server](#infinity.scgi.server_namespace)

<div class="doc-toc-heading">Interfaces:</div>

- [headerArray](#infinity.scgi.headerArray_interface)
- [methodArray](#infinity.scgi.methodArray_interface)

</div>

---

<div class="doc-heading">Classes</div>

---

## server {: #infinity.scgi.server_class .doc-class}

The class for operations with SCGI servers in INFINITY.JS. The handlers work like the handlers of [infinity.http.server](infinity.http.md#infinity.http.server_class). Scripts of `custom` handlers and service methods registered with `httpEnvironment: true` access the request and response data via [`infinity.http.request`](infinity.http.md#infinity.http.request_namespace) (with [`scgi`](infinity.http.md#infinity.http.request.scgi_property) set to `true` and the additional SCGI properties like `remoteHost` or `scriptFilename`) and [`infinity.http.response`](infinity.http.md#infinity.http.response_namespace).

The server instance has no `free()` method; it is released when the object is garbage collected.

<div class="doc-toc" markdown="1">

**Methods:**

- [constructor()](#infinity.scgi.server.constructor_function)
- [registerHandler()](#infinity.scgi.server.registerHandler_function)
- [registerHandler()](#infinity.scgi.server.registerHandler_function2)
- [registerHandler()](#infinity.scgi.server.registerHandler_function3)
- [registerService()](#infinity.scgi.server.registerService_function)
- [registerTypes()](#infinity.scgi.server.registerTypes_function)
- [start()](#infinity.scgi.server.start_function)
- [stop()](#infinity.scgi.server.stop_function)
- [unregisterHandler()](#infinity.scgi.server.unregisterHandler_function)
- [unregisterService()](#infinity.scgi.server.unregisterService_function)
- [unregisterTypes()](#infinity.scgi.server.unregisterTypes_function)

</div>


Example:
```typescript
infinity.loadModule('infinity.scgi');

let myScgi = new infinity.scgi.server(false, false, false, 9000);
myScgi.registerHandler(infinity.scgi.server.handler.staticFile, '/', '../web/');
myScgi.registerHandler(infinity.scgi.server.handler.jsonRpc, '/v1/jsonrpc');

myScgi.registerService('system', 'system', 'system.js', [
  {name: 'shutdown'},
  {name: 'getVersion', result: 'string'}
]);

myScgi.start();

while (!infinity.terminated) {
  infinity.event.processQueue();
  infinity.sleep(25);
}

myScgi.stop();
```

system.ts:
```typescript
namespace system {

    export function shutdown(): void {
      infinity.terminate();
    }

    export function getVersion(): string {
      return '1.0.0 build 1234';
    }
  }
```

Folder structure:
```
+ example
  + ts
    - main.ts
    - system.ts
  + web
    - index.html
```

---

**Methods**

---

### constructor() {: #infinity.scgi.server.constructor_function .doc-function}

Lets you create an INFINITY.JS SCGI server object instance.

Signature:
```typescript
constructor( allowCrossOrigin?: boolean, compress?: boolean, accessLog?: boolean, port?: number, maxConnections?: number, poolSize?: number, maxContentLength?: number, slowRequestTime?: number, maxRateCounter?: number )
```

Parameters:

- allowCrossOrigin: `boolean`, optional
  >For allowing cross-origin-requests (CORS headers). Default: `false`.

- compress: `boolean`, optional
  >For turning compression of responses on or off. Default: `false`.

- accessLog: `boolean`, optional
  >For turning on or off the logging of all requests to the console/log file. Default: `false`.

- port: `number`, optional
  >Specifies the port to listen on. Default: `4000`.

- maxConnections: `number`, optional
  >Specifies the maximum number of simultaneous connections. Default: `0` (unlimited).

- poolSize: `number`, optional
  >Specifies the number of worker threads to be held ready. Default: `0` (no thread pool, a new thread is created for each connection).

- maxContentLength: `number`, optional
  >Specifies the maximum number of bytes (content-length header) that the server accepts in requests. Default: `104857600` (100 MB).

- slowRequestTime: `number`, optional
  >Specifies how many seconds the processing of a request is allowed to take without being logged as "slow". Accepts decimals with `.` as well. Default: `0` (slow requests are not logged).

- maxRateCounter: `number`, optional
  >The maximum number of rate counters (one per handler and client IP address) tracked for rate limiting (see the `limit`, `period` and `delay` parameters of [registerHandler()](#infinity.scgi.server.registerHandler_function)). If more addresses are tracked, all rate counters are reset. Default: `0` (unlimited).


Example:

```typescript
infinity.loadModule('infinity.scgi');
let myScgi = new infinity.scgi.server(false, false, false, 9000);
```

---

### registerHandler() {: #infinity.scgi.server.registerHandler_function3 .doc-function}

Registers a `jsonRpc`, `rest`, `api` or `status` handler for processing client requests on the SCGI server, with optional rate limiting.

Signature:
```typescript
registerHandler( handler: infinity.scgi.server.handler, path: string, limit?: number, period?: number, delay?: number ): void
```

Parameters:

- handler: [`infinity.scgi.server.handler`](#infinity.scgi.server.handler_enum)
  >The type of handler to register for handling client requests.

- path: `string`
  >The URL path on which this handler will be activated.

- limit: `number`, optional
  >The maximum number of requests per client IP address on this path within the specified time period. If the limit is exceeded, the request is answered with status code `429`. Default: `0` (no rate limiting).

- period: `number`, optional
  >The time frame in seconds for the rate limit.

- delay: `number`, optional
  >The number of seconds the server waits before sending the `429` response to a client that exceeded the rate limit.


Example:

```typescript
myScgi.registerHandler(infinity.scgi.server.handler.rest, '/api', 100, 3600, 300);
```

---

### registerHandler() {: #infinity.scgi.server.registerHandler_function .doc-function}

Registers a `custom` handler for processing client requests on the SCGI server: the given script file is executed for each request. Optionally sets rate limits.

Signature:
```typescript
registerHandler( handler: infinity.scgi.server.handler, path: string, alias: string, limit?: number, period?: number, delay?: number ): void
```

Parameters:

- handler: [`infinity.scgi.server.handler`](#infinity.scgi.server.handler_enum)
  >The type of handler to be registered (`custom`).

- path: `string`
  >The URL path on which the handler will be activated.

- alias: `string`
  >The path of the script file (relative to the folder of the main script) that is executed for each request.

- limit: `number`, optional
  >The maximum number of requests per client IP address on this path within the specified time period. If the limit is exceeded, the request is answered with status code `429`. Default: `0` (no rate limiting).

- period: `number`, optional
  >The time frame in seconds for the rate limit.

- delay: `number`, optional
  >The number of seconds the server waits before sending the `429` response to a client that exceeded the rate limit.


Example:

```typescript
myScgi.registerHandler(infinity.scgi.server.handler.custom, '/custom', '/custom.js');
```

---

### registerHandler() {: #infinity.scgi.server.registerHandler_function2 .doc-function}

Registers a `staticFile` or `spa` handler for client requests, serving files from a local folder, including caching functionality.

Signature:
```typescript
registerHandler( handler: infinity.scgi.server.handler, path: string, alias: string, expire?: number, maxCacheSize?: number, headers?: infinity.scgi.headerArray, limit?: number, period?: number, delay?: number ): void
```

Parameters:

- handler: [`infinity.scgi.server.handler`](#infinity.scgi.server.handler_enum)
  >The type of handler to register (`staticFile` or `spa`).

- path: `string`
  >The request path for the client.

- alias: `string`
  >The path of the folder (relative to the folder of the main script) containing the files to be served.

- expire: `number`, optional
  >Cache expiration time in whole seconds. After the specified period the file will have to be examined for changes at the next call. Default: `0` (files are not cached).

- maxCacheSize: `number`, optional
  >The cache threshold in bytes. Files with sizes exceeding the specified number will not be cached. Default: `0`.

- headers: [`infinity.scgi.headerArray`](#infinity.scgi.headerArray_interface), optional
  >Additional headers to be sent with every response of the handler.

- limit: `number`, optional
  >The maximum number of requests per client IP address that can be made in the defined period (rate limiting). If the limit is exceeded, the request is answered with status code `429`. Default: `0` (no rate limiting).

- period: `number`, optional
  >The rate limit time period in seconds.

- delay: `number`, optional
  >The number of seconds the server waits before sending the `429` response to a client that exceeded the rate limit.


Example:

```typescript
myScgi.registerHandler(infinity.scgi.server.handler.staticFile, '/', '../web/');
```

---

### registerService() {: #infinity.scgi.server.registerService_function .doc-function}

Registers a service, allowing requests for execution of custom defined methods. Supports parameter and result type validation using built-in types, validation constraints (e.g., `number{1,}`, `string{3,32}`), and custom types defined with [registerTypes()](#infinity.scgi.server.registerTypes_function).

Signature:
```typescript
registerService( name: string, namespace: string, path: string, methods: infinity.scgi.methodArray, options?: infinity.scgi.serviceOptions ): void
```

Parameters:

- name: `string`
  >The name of the service.

- namespace: `string`
  >The namespace for the service.

- path: `string`
  >The path to the file with the custom defined methods.

- methods: [`infinity.scgi.methodArray`](#infinity.scgi.methodArray_interface)
  >An array of method definitions. Each method can specify:
  >- `name`: Method name (required)
  >- `params`: Array of parameter definitions with types and validation constraints
  >- `result`: Declared return type (only used for the description generated by the `api` handler, return values are not validated)
  >- `rest`: REST method mapping (`'get'`, `'getList'`, `'post'`, `'put'`, `'patch'` or `'delete'`)
  >- `httpEnvironment`: If true, provides access to `infinity.http.request` and `infinity.http.response` inside the method

- options: `infinity.scgi.serviceOptions`, optional
  >Options of the service (since 3.22): `reuse` (`boolean`, default `false`) keeps the runtimes of the service in a pool and reuses them for the following requests, `maxRequests` (`number`, default `1000`) is the number of requests a runtime serves before it is built again. See [Reusing runtimes](infinity.http.md#reusing-runtimes) for the rules.

**Parameter Type Validation:**

Supports the same validation syntax as [infinity.http.server.registerService()](infinity.http.md#infinity.http.server.registerService_function):
- `number{min,max}` - Numeric range validation
- `string{min,max}` - String length validation
- Custom types - Reference types defined with `registerTypes()`


Example:

```typescript
// Basic service without validation
myScgi.registerService('system', 'system', 'system.js', [
  {name: 'shutdown'},
  {name: 'getVersion', result: 'string'}
]);

// Service with validation constraints
myScgi.registerService('users', 'users', 'users.js', [
  {
    name: 'login',
    params: ['username: string{3,32}', 'password: string{8,}'],
    result: 'object'
  },
  {
    name: 'get',
    params: ['id: number{1,}'],
    result: 'object'
  }
]);
```

**For detailed validation syntax and examples, see:** [infinity.http.server.registerService()](infinity.http.md#infinity.http.server.registerService_function)

system.ts:
```typescript
namespace system {

    export function shutdown(): void {
      infinity.terminate();
    }

    export function getVersion(): string {
      return '1.0.0 build 1234';
    }
  }
```

---

### registerTypes() {: #infinity.scgi.server.registerTypes_function .doc-function}

Registers custom type definitions for request/response validation. This method works identically to [infinity.http.server.registerTypes()](infinity.http.md#infinity.http.server.registerTypes_function) and supports the same type system including enums, objects, and arrays with validation constraints.

Signature:
```typescript
registerTypes( types: infinity.http.typesArray ): void
```

For complete documentation including validation syntax, examples, and type definition reference, see [infinity.http.server.registerTypes()](infinity.http.md#infinity.http.server.registerTypes_function).

Example:

```typescript
infinity.loadModule('infinity.scgi');

let scgi = new infinity.scgi.server();

scgi.registerTypes([
    {name: 'api.status', kind: 'enum', values: ['ok = 1', 'error = 2']},
    {name: 'api.response', kind: 'object', properties: [
        'status: api.status',
        'message: string{1,255}'
    ]}
]);

scgi.registerService('api', 'api', 'api.js', [
    {name: 'getStatus', result: 'api.response'}
]);
```

---

### unregisterTypes() {: #infinity.scgi.server.unregisterTypes_function .doc-function}

Unregisters a previously registered custom type definition. See [infinity.http.server.unregisterTypes()](infinity.http.md#infinity.http.server.unregisterTypes_function) for details.

Signature:
```typescript
unregisterTypes( name: string ): void
```

---

### start() {: #infinity.scgi.server.start_function .doc-function}

Starts the server with previously specified parameters.

Signature:
```typescript
start(): void
```

Example:

```typescript
myScgi.start();
```

---

### stop() {: #infinity.scgi.server.stop_function .doc-function}

Shuts down the server.

Signature:
```typescript
stop(): void
```

Example:

```typescript
myScgi.stop();
```

---

### unregisterHandler() {: #infinity.scgi.server.unregisterHandler_function .doc-function}

Unregisters the specified registered handler, making the previously specified functionality unavailable.

Signature:
```typescript
unregisterHandler( path: string ): void
```

Parameters:

- path: `string`
  >The request path for the client, which the handler has previously been registered for.


Example:

```typescript
myScgi.unregisterHandler('/');
```

---

### unregisterService() {: #infinity.scgi.server.unregisterService_function .doc-function}

Unregisters the specified registered service, making the previously specified functionality unavailable.

Signature:
```typescript
unregisterService( name: string ): void
```

Parameters:

- name: `string`
  >The name of the previously registered service.


Example:

```typescript
myScgi.unregisterService('system');
```



---

<div class="doc-heading">Namespaces</div>

---

## infinity.scgi.server {: #infinity.scgi.server_namespace .doc-namespace}

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Enums:</div>

- [handler](#infinity.scgi.server.handler_enum)

</div>


---

<div class="doc-heading">Enums</div>

---

### infinity.scgi.server.handler {: #infinity.scgi.server.handler_enum .doc-enum}

Values:

- custom: `0`
  >A custom handler: the script file specified in the third function parameter (`alias`) of [registerHandler()](#infinity.scgi.server.registerHandler_function) is executed for each request.

- staticFile: `1`
  >A handler for serving static file content from the folder specified in the `alias` parameter. For requests to a folder, the `index.html` file of the folder is served.

- jsonRpc: `2`
  >A handler for requests according to the JSON-RPC protocol (calls methods of the registered services).

- rest: `3`
  >A handler for REST-requests (calls methods of the registered services according to their `rest` mapping).

- api: `4`
  >A handler that returns a JSON-WSP description of all registered services and methods (`GET` requests).

- status: `5`
  >A handler for server-status requests, returning server and resource usage information as JSON.

- spa: `6`
  >A handler for single page applications: like `staticFile`, but requests for files that do not exist are answered with the `index.html` (or `index.htm`) file of the `alias` folder.

Example:

```typescript
infinity.loadModule('infinity.scgi');
let handler = infinity.scgi.server.handler.custom;
```





---

<div class="doc-heading">Interfaces</div>

---

## headerArray {: #infinity.scgi.headerArray_interface .doc-interface}

Extends: `Array<{name: string, value: string}>`

An array of objects containing name-value string pairs (HTTP-header names and values).

---

## methodArray {: #infinity.scgi.methodArray_interface .doc-interface}

Extends: `Array<{name: string, params?: Array<string>, result?: any, rest?: string, httpEnvironment?: boolean}>`

An array containing objects with data inside its properties.

### Properties:
- #### name
  >Type: `string`. The name of the function.
- #### params
  >Type: `Array<string>`, optional. The function parameters in the format `'name: type'` or `'name?: type'` (optional parameter), see [infinity.http.server.registerService()](infinity.http.md#infinity.http.server.registerService_function).
- #### result
  >Type: `any`, optional. The declared return type of the function result (only used for the description of the `api` handler, not validated).
- #### rest
  >Type: `string`, optional. The REST verb the function is mapped to: `'get'`, `'getList'`, `'post'`, `'put'`, `'patch'` or `'delete'`.
- #### httpEnvironment
  >Type: `boolean`, optional.  If set to true, [`infinity.http.request`](infinity.http.md#infinity.http.request_namespace) and [`infinity.http.response`](infinity.http.md#infinity.http.response_namespace) are available inside the function.




