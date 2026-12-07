# infinity.http2

Provides HTTP/2 server functionality with WebSocket support.

Module: `infinity.http2`

## HTTP/2 Server Architecture Overview

The INFINITY.JS HTTP/2 server uses the same multi-threaded architecture as the HTTP server, with additional support for HTTP/2 multiplexing and WebSocket connections.

### Architecture Highlights

HTTP/2 servers in INFINITY.JS benefit from:
- **Same Thread Pool Model**: Uses `maxConnections` and `poolSize` parameters (see [HTTP Architecture](infinity.http.md#http-server-architecture-overview) for details)
- **HTTP/2 Multiplexing**: Multiple requests/responses on single TCP connection
- **WebSocket Support**: Bidirectional communication with the scripts set in the `onMessage` and `onBinary` properties
- **Channels**: WebSocket clients can subscribe to channels, the server can broadcast data to all clients of a channel
- **Connection Reuse**: Reduced latency through persistent connections

```mermaid
graph TB
    subgraph "Main Program Thread"
        MainJS["main.js"]
        ServerObj["server = new infinity.http2.server()"]
        Listener["HTTP/2 Listener<br/>(TLS Required)"]
    end

    subgraph "Connection Queue"
        Queue["HTTP/2 Connections<br/>(Multiplexed Streams)"]
    end

    subgraph "Worker Thread Pool"
        Worker1["Worker Thread 1<br/>JavaScript Engine<br/>HTTP/2 Stream Handler"]
        Worker2["Worker Thread 2<br/>JavaScript Engine<br/>HTTP/2 Stream Handler"]
        WorkerN["Worker Thread N<br/>JavaScript Engine<br/>HTTP/2 Stream Handler"]
    end

    Client["HTTP/2 Client<br/>Multiple Streams"]

    MainJS --> ServerObj
    ServerObj --> Listener

    Client -->|"Single TCP + TLS<br/>Multiple Streams"| Listener
    Listener -->|"Stream 1, 3, 5..."| Queue

    Queue -.->|"Assign Stream"| Worker1
    Queue -.->|"Assign Stream"| Worker2
    Queue -.->|"Assign Stream"| WorkerN

    Worker1 -.->|"Response"| Client
    Worker2 -.->|"WebSocket Frame"| Client
    WorkerN -.->|"Response"| Client

    style MainJS fill:#4a90e2
    style Listener fill:#ab47bc
    style Queue fill:#ffa726
    style Worker1 fill:#7cb342
    style Worker2 fill:#7cb342
    style WorkerN fill:#7cb342
    style Client fill:#ef5350
```

### HTTP/2-Specific Features

**Stream Multiplexing:**
- Single TCP connection carries multiple request/response pairs (streams)
- Each stream processed independently by worker threads
- Eliminates head-of-line blocking from HTTP/1.1

**WebSocket Support:**

The `onMessage` and `onBinary` properties of the server contain the file names of scripts that are executed for each received WebSocket text or binary message. Inside these scripts, the [`infinity.http2.session`](#infinity.http2.session_namespace) namespace gives access to the message and the connection:

main.ts:
```typescript
infinity.loadModule('infinity.http2');

let server = new infinity.http2.server(true);
server.onMessage = 'message.js';
server.start();
```

message.ts:
```typescript
console.log('WebSocket message: ' + infinity.http2.session.message);
infinity.http2.session.writeString('Echo: ' + infinity.http2.session.message);
```

**Connection Management:**
- Browsers only use HTTP/2 over TLS (HTTPS)
- Up to 256 concurrent streams per connection
- Worker threads assigned per stream, not per connection

**Performance Benefits:**
- Reduced latency through multiplexing
- Header compression (HPACK) reduces bandwidth
- Binary protocol improves parsing efficiency

**Request and response data:** Scripts of `custom` handlers and service methods registered with `httpEnvironment: true` access the request and response data via [`infinity.http.request`](infinity.http.md#infinity.http.request_namespace) and [`infinity.http.response`](infinity.http.md#infinity.http.response_namespace) (there are no `infinity.http2.request` and `infinity.http2.response` namespaces).

For detailed thread pool architecture and configuration guidelines, see [HTTP Server Architecture Overview](infinity.http.md#http-server-architecture-overview).

---

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [server](#infinity.http2.server_class)

<div class="doc-toc-heading">Namespaces:</div>

- [server](#infinity.http2.server_namespace)
- [session](#infinity.http2.session_namespace)

<div class="doc-toc-heading">Interfaces:</div>

- [headerArray](#infinity.http2.headerArray_interface)
- [methodArray](#infinity.http2.methodArray_interface)

</div>



---

<div class="doc-heading">Classes</div>

---

## server {: #infinity.http2.server_class .doc-class}

Allows for your instance of INFINITY.JS to act as an HTTP/2-server (also supporting HTTP/1.1 and WebSocket connections). Lets you receive requests and send data. Can register handlers for static files, single page applications, custom scripts, REST requests, the JSON-RPC protocol, API descriptions and a status report (JSON-RPC, REST and API handlers require the simultaneous usage of [registerHandler()](#infinity.http2.server.registerHandler_function) and [registerService()](#infinity.http2.server.registerService_function)). JSON-RPC and REST handlers can be combined in one service. The handlers work like the handlers of [infinity.http.server](infinity.http.md#infinity.http.server_class); request and response data is available via [`infinity.http.request`](infinity.http.md#infinity.http.request_namespace) and [`infinity.http.response`](infinity.http.md#infinity.http.response_namespace).

The server instance has no `free()` method; it is released when the object is garbage collected.

<div class="doc-toc" markdown="1">

**Properties:**

- [onBinary](#infinity.http2.server.onBinary_property)
- [onMessage](#infinity.http2.server.onMessage_property)

**Methods:**

- [constructor()](#infinity.http2.server.constructor_function)
- [broadcast()](#infinity.http2.server.broadcast_function)
- [broadcastStream()](#infinity.http2.server.broadcastStream_function)
- [broadcastString()](#infinity.http2.server.broadcastString_function)
- [registerHandler()](#infinity.http2.server.registerHandler_function)
- [registerService()](#infinity.http2.server.registerService_function)
- [registerTypes()](#infinity.http2.server.registerTypes_function)
- [setCertificate()](#infinity.http2.server.setCertificate_function)
- [start()](#infinity.http2.server.start_function)
- [stop()](#infinity.http2.server.stop_function)
- [unregisterHandler()](#infinity.http2.server.unregisterHandler_function)
- [unregisterService()](#infinity.http2.server.unregisterService_function)
- [unregisterTypes()](#infinity.http2.server.unregisterTypes_function)
- [write()](#infinity.http2.server.write_function)
- [writeStream()](#infinity.http2.server.writeStream_function)
- [writeString()](#infinity.http2.server.writeString_function)

</div>



Example:

```typescript
infinity.loadModule('infinity.http2');
let myServer = new infinity.http2.server(true, false, false, false, false, false, 443, 1024, 64, 104857600, 5.0);

myServer.registerHandler(infinity.http2.server.handler.status, '/status');
myServer.registerHandler(infinity.http2.server.handler.staticFile, '/', '../web/', 60.0, 256144);
myServer.registerHandler(infinity.http2.server.handler.jsonRpc, '/v1/jsonrpc');
myServer.registerService('system', 'system', 'system.js', [
  {name: 'shutdown'},
  {name: 'getVersion', result: 'string'}
]);

myServer.start();

while (!infinity.terminated) {
  infinity.event.processQueue();
  infinity.sleep(25);
}

myServer.stop();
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
```


Example POST-request against `/v1/jsonrpc`:

```json
{"jsonrpc": "2.0", "method": "system.getVersion"}
```


---

**Properties**

---

### onBinary {: #infinity.http2.server.onBinary_property .doc-property}

Type: `string`

The filename (relative to the folder of the main script) of the script that is executed for each binary WebSocket message. The property is evaluated by [start()](#infinity.http2.server.start_function), which throws an error if the file does not exist. Default: `''` (binary messages are ignored). Within that script, you can access the infinity.http2.session object, which will contain (among others) the following property:

- [`fileName`](#infinity.http2.session.fileName_property): the path to a temporary file containing the binary data sent by the client (the file is deleted after the script has finished)

---

### onMessage {: #infinity.http2.server.onMessage_property .doc-property}

Type: `string`

The filename (relative to the folder of the main script) of the script that is executed for each text WebSocket message. The property is evaluated by [start()](#infinity.http2.server.start_function), which throws an error if the file does not exist. Default: `''` (text messages are ignored). Within that script, you can access the infinity.http2.session object, which will contain (among others) the following property:

- [`message`](#infinity.http2.session.message_property): the message text that has been sent by the client

---

**Methods**

---

### constructor() {: #infinity.http2.server.constructor_function .doc-function}

Lets you create an INFINITY.JS HTTP/2 server object instance. Takes the most important parameters for the server to function.

Signature:
```typescript
constructor( ssl?: boolean, verifyCertificate?: boolean, allowCrossOrigin?: boolean, compress?: boolean, accessLog?: boolean, iocp?: boolean, port?: number, maxConnections?: number, poolSize?: number, maxContentLength?: number, slowRequestTime?: number, protocol?: infinity.http2.server.protocol, maxRateCounter?: number )
```

Parameters:

- ssl: `boolean`, optional
  >For using SSL connections. Default: `false`. If enabled, the server initially uses the certificate files `infinity.crt`, `infinity.key` and `infinity.root.crt` from the `resources` folder next to the folder of the INFINITY.JS executable. Use [setCertificate()](#infinity.http2.server.setCertificate_function) to set other certificate files.

- verifyCertificate: `boolean`, optional
  >Whether to verify SSL client certificates. Default: `false`.

- allowCrossOrigin: `boolean`, optional
  >For allowing cross-origin-requests (CORS headers). Default: `false`.

- compress: `boolean`, optional
  >For turning compression of responses on or off. Default: `false`.

- accessLog: `boolean`, optional
  >For turning on or off the logging of all requests to the console/log file. Default: `false`.

- iocp: `boolean`, optional
  >Specifies the usage of I/O completion ports (Windows) for socket handling. Default: `false`.

- port: `number`, optional
  >Specifies the port to listen on. Default: `443` if `ssl` is `true`, otherwise `80`.

- maxConnections: `number`, optional
  >Specifies the maximum number of simultaneous connections. Default: `0` (unlimited).

- poolSize: `number`, optional
  >Specifies the number of worker threads to be held ready. Default: `0` (no thread pool).

- maxContentLength: `number`, optional
  >Specifies the maximum number of bytes (content-length header) that the server accepts in http requests. Default: `104857600` (100 MB).

- slowRequestTime: `number`, optional
  >Specifies how many seconds the processing of a request is allowed to take without being logged as "slow". Accepts decimals with `.` as well. Default: `0` (slow requests are not logged).

- protocol: [`infinity.http2.server.protocol`](#infinity.http2.server.protocol_enum), optional
  >Specifies the TLS version to be used. Default: `all`.

- maxRateCounter: `number`, optional
  >The maximum number of rate counters (one per handler and client IP address) tracked for rate limiting (see the `limit`, `period` and `delay` parameters of [registerHandler()](#infinity.http2.server.registerHandler_function)). If more addresses are tracked, all rate counters are reset. Default: `0` (unlimited).


Example:

```typescript
infinity.loadModule('infinity.http2');
let myServer = new infinity.http2.server(true, false, false, false, false, false, 443, 1024, 64, 104857600, 5.0);
```

---

### broadcast() {: #infinity.http2.server.broadcast_function .doc-function}

Sends data as JSON text message to all WebSocket clients that have subscribed to a specific channel. The channel name can be chosen arbitrarily and the data will be sent to all clients that are subscribed to the channel by this name.

Signature:
```typescript
broadcast( data: any, channel?: string, exclude?: string, include?: string ): void
```

Parameters:

- data: `any`
  >Data to be sent (can be any object, number, string, etc.). The data is serialized to JSON, so a string is sent including quotes; use [broadcastString()](#infinity.http2.server.broadcastString_function) to send a string as it is.


- channel: `string`, optional
  >Channel name. If omitted, the data is sent to all clients.

- exclude: `string`, optional
  >Comma-separated list of client ids to exclude from the broadcast.

- include: `string`, optional
  >Comma-separated list of client ids to include from the broadcast (in addition to those subscribed to the given channel).


Example:

```typescript
myServer.broadcast({event: 'update', id: 1}, 'news');
```

---

### broadcastStream() {: #infinity.http2.server.broadcastStream_function .doc-function}

Sends data from a stream as binary message to all WebSocket clients that have subscribed to a specific channel. The channel name can be chosen arbitrarily and the data will be sent to all clients that are subscribed to the channel by this name.

Signature:
```typescript
broadcastStream( stream: infinity.stream, channel?: string, exclude?: string, include?: string ): void
```

Parameters:

- stream: [`infinity.stream`](infinity.stream.md)
  >A stream from which to read data and send it to the clients.


- channel: `string`, optional
  >Channel name. If omitted, the data is sent to all clients.

- exclude: `string`, optional
  >Comma-separated list of client ids to exclude from the broadcast.

- include: `string`, optional
  >Comma-separated list of client ids to include from the broadcast (in addition to those subscribed to the given channel).


Example:

```typescript
myServer.broadcastStream(stream, 'news');
```

---

### broadcastString() {: #infinity.http2.server.broadcastString_function .doc-function}

Sends a string as text message to all WebSocket clients that have subscribed to a specific channel. The channel name can be chosen arbitrarily and the data will be sent to all clients that are subscribed to the channel by this name.

Signature:
```typescript
broadcastString( message: string, channel?: string, exclude?: string, include?: string ): void
```

Parameters:

- message: `string`
  >Message to send to the clients.


- channel: `string`, optional
  >Channel name. If omitted, the message is sent to all clients.

- exclude: `string`, optional
  >Comma-separated list of client ids to exclude from the broadcast.

- include: `string`, optional
  >Comma-separated list of client ids to include from the broadcast (in addition to those subscribed to the given channel).


Example:

```typescript
myServer.broadcastString('Hello subscribers', 'news');
```

---

### registerHandler() {: #infinity.http2.server.registerHandler_function .doc-function}

Registers a handler for client requests on the given path. The meaning of the parameters following `path` depends on the handler type:

- `jsonRpc`, `rest`, `api` and `status`: `registerHandler(handler, path, limit?, period?, delay?)`
- `custom`: `registerHandler(handler, path, alias, limit?, period?, delay?)`
- `staticFile` and `spa`: `registerHandler(handler, path, alias, expire?, maxCacheSize?, headers?, limit?, period?, delay?)`

A handler registered for an already registered path replaces the previous handler. See [infinity.http.server.registerHandler()](infinity.http.md#infinity.http.server.registerHandler_function) for details.

Signatures:
```typescript
registerHandler( handler: infinity.http2.server.handler, path: string, limit?: number, period?: number, delay?: number ): void
registerHandler( handler: infinity.http2.server.handler, path: string, alias: string, limit?: number, period?: number, delay?: number ): void
registerHandler( handler: infinity.http2.server.handler, path: string, alias: string, expire?: number, maxCacheSize?: number, headers?: infinity.http2.headerArray, limit?: number, period?: number, delay?: number ): void
```

Parameters:

- handler: [`infinity.http2.server.handler`](#infinity.http2.server.handler_enum)
  >The type of handler to register.

- path: `string`
  >The request path the handler is registered for.

- alias: `string`
  >Only for `custom`, `staticFile` and `spa` handlers. For `custom` handlers: the path of the script file (relative to the folder of the main script) that is executed for each request. For `staticFile` and `spa` handlers: the path of the folder (relative to the folder of the main script) containing the files to be served.

- expire: `number`, optional
  >Only for `staticFile` and `spa` handlers. The cache expiration time in whole seconds. After the specified period the file will have to be examined for changes at the next call. Default: `0` (files are not cached).

- maxCacheSize: `number`, optional
  >Only for `staticFile` and `spa` handlers. The cache threshold in bytes. Files with sizes exceeding the specified number will not be cached. Default: `0`.

- headers: [`infinity.http2.headerArray`](#infinity.http2.headerArray_interface), optional
  >Only for `staticFile` and `spa` handlers. Additional headers to be sent with every response of the handler.

- limit: `number`, optional
  >The maximum number of requests per client IP address that can be made to this handler in the defined period (rate limiting; every handler has its own counters). If the limit is exceeded, the request is answered with status code `429`. Default: `0` (no rate limiting).

- period: `number`, optional
  >The rate limit time period in seconds.

- delay: `number`, optional
  >The number of seconds the server waits before sending the `429` response to a client that exceeded the rate limit.


Example:

```typescript
myServer.registerHandler(infinity.http2.server.handler.status, '/status');
myServer.registerHandler(infinity.http2.server.handler.staticFile, '/', '../web/');
myServer.registerHandler(infinity.http2.server.handler.staticFile, '/', '../web/', 60, 256144);
```

---

### registerService() {: #infinity.http2.server.registerService_function .doc-function}

Registers a service, allowing requests for execution of custom defined methods. Supports parameter and result type validation using built-in types, validation constraints (e.g., `number{1,}`, `string{3,32}`), and custom types defined with [registerTypes()](#infinity.http2.server.registerTypes_function).

Signature:
```typescript
registerService( name: string, namespace: string, path: string, methods: infinity.http2.methodArray, options?: infinity.http2.serviceOptions ): void
```

Parameters:

- name: `string`
  >The name of the service.

- namespace: `string`
  >The namespace for the service.

- path: `string`
  >The path to the file with the custom defined methods.

- methods: [`infinity.http2.methodArray`](#infinity.http2.methodArray_interface)
  >An array of method definitions. Each method can specify:
  >- `name`: Method name (required)
  >- `params`: Array of parameter definitions with types and validation constraints
  >- `result`: Declared return type (only used for the description generated by the `api` handler, return values are not validated)
  >- `rest`: REST method mapping (`'get'`, `'getList'`, `'post'`, `'put'`, `'patch'` or `'delete'`)
  >- `httpEnvironment`: If true, provides access to `infinity.http.request` and `infinity.http.response` inside the method

- options: `infinity.http2.serviceOptions`, optional
  >Options of the service (since 3.22): `reuse` (`boolean`, default `false`) keeps the runtimes of the service in a pool and reuses them for the following requests, `maxRequests` (`number`, default `1000`) is the number of requests a runtime serves before it is built again. See [Reusing runtimes](infinity.http.md#reusing-runtimes) for the rules.

**Parameter Type Validation:**

Supports the same validation syntax as [infinity.http.server.registerService()](infinity.http.md#infinity.http.server.registerService_function):
- `number{min,max}` - Numeric range validation
- `string{min,max}` - String length validation
- Custom types - Reference types defined with `registerTypes()`


Example:

```typescript
myServer.registerHandler(infinity.http2.server.handler.jsonRpc, '/v1/jsonrpc');

// Basic service without validation
myServer.registerService('system', 'system', 'system.js', [
  {name: 'shutdown'},
  {name: 'getVersion', result: 'string'}
]);

// Service with validation constraints
myServer.registerService('users', 'users', 'users.js', [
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

Folder structure:
```
+ example
  + ts
    - main.ts
    - system.ts
```

POST-request against `/v1/jsonrpc`:

```json
{"jsonrpc": "2.0", "method": "system.getVersion"}
```

---

### registerTypes() {: #infinity.http2.server.registerTypes_function .doc-function}

Registers custom type definitions for request/response validation. This method works identically to [infinity.http.server.registerTypes()](infinity.http.md#infinity.http.server.registerTypes_function) and supports the same type system including enums, objects, and arrays with validation constraints.

Signature:
```typescript
registerTypes( types: infinity.http.typesArray ): void
```

For complete documentation including validation syntax, examples, and type definition reference, see [infinity.http.server.registerTypes()](infinity.http.md#infinity.http.server.registerTypes_function).

Example:

```typescript
infinity.loadModule('infinity.http2');

let http2 = new infinity.http2.server();

http2.registerTypes([
    {name: 'users.role', kind: 'enum', values: ['user = 1', 'admin = 2']},
    {name: 'users.user', kind: 'object', properties: [
        'id: number{0,}',
        'username: string{3,32}',
        'role?: users.role'
    ]}
]);

http2.registerService('users', 'users', 'users.js', [
    {name: 'add', params: ['user: users.user'], result: 'number'}
]);
```

---

### unregisterTypes() {: #infinity.http2.server.unregisterTypes_function .doc-function}

Unregisters a previously registered custom type definition. See [infinity.http.server.unregisterTypes()](infinity.http.md#infinity.http.server.unregisterTypes_function) for details.

Signature:
```typescript
unregisterTypes( name: string ): void
```

---

### setCertificate() {: #infinity.http2.server.setCertificate_function .doc-function}

Sets the SSL certificate for the current server instance using the corresponding files provided in the function parameters. Throws an error if the server was created without SSL. Files that do not exist are ignored.

Signature:
```typescript
setCertificate( certFile: string, keyFile: string, rootCertFile?: string, verify?: boolean ): void
```

Parameters:

- certFile: `string`
  >The path to the certificate file to be used.

- keyFile: `string`
  >The path to the key file to be used.

- rootCertFile: `string`, optional
  >The path to the root certificate file to be used.

- verify: `boolean`, optional
  >Whether to verify SSL client certificates. Default: `false`.


Example:

```typescript
myServer.setCertificate('certFile.crt', 'keyFile.key', 'rootCertFile.crt', true);
```

---

### start() {: #infinity.http2.server.start_function .doc-function}

Starts the server instance with previously specified parameters. Evaluates the [`onMessage`](#infinity.http2.server.onMessage_property) and [`onBinary`](#infinity.http2.server.onBinary_property) properties.

Signature:
```typescript
start(): void
```

Example:

```typescript
myServer.start();
```

---

### stop() {: #infinity.http2.server.stop_function .doc-function}

Shuts down the server instance.

Signature:
```typescript
stop(): void
```

Example:

```typescript
myServer.stop();
```

---

### unregisterHandler() {: #infinity.http2.server.unregisterHandler_function .doc-function}

Unregisters the specified registered handler, making the previously defined functionality unavailable.

Signature:
```typescript
unregisterHandler( path: string ): void
```

Parameters:

- path: `string`
  >The request path for the client, which the handler has previously been registered for.


Example:

```typescript
myServer.unregisterHandler('/');
```

---

### unregisterService() {: #infinity.http2.server.unregisterService_function .doc-function}

Unregisters the specified registered service, making the previously defined functionality unavailable.

Signature:
```typescript
unregisterService( name: string ): void
```

Parameters:

- name: `string`
  >The name of the previously registered service.


Example:

```typescript
myServer.unregisterService('system');
```

---

### write() {: #infinity.http2.server.write_function .doc-function}

Sends data as JSON text message to a specific WebSocket client connection. Returns whether the data could be sent.

Signature:
```typescript
write( id: string, data: any ): boolean
```

Parameters:

- id: `string`
  >Id of the client connection (see [`infinity.http2.session.id`](#infinity.http2.session.id_property)).


- data: `any`
  >Data to be sent (can be any object, number, string, etc.). The data is serialized to JSON.



Return type: `boolean`

Example:

```typescript
myServer.write(id, data);
```

---

### writeStream() {: #infinity.http2.server.writeStream_function .doc-function}

Sends data from a stream as binary message to a specific WebSocket client connection. Returns whether the data could be sent.

Signature:
```typescript
writeStream( id: string, stream: infinity.stream ): boolean
```

Parameters:

- id: `string`
  >Id of the client connection (see [`infinity.http2.session.id`](#infinity.http2.session.id_property)).


- stream: [`infinity.stream`](infinity.stream.md)
  >A stream from which to read data and send it to the client.



Return type: `boolean`

Example:

```typescript
myServer.writeStream(id, stream);
```

---

### writeString() {: #infinity.http2.server.writeString_function .doc-function}

Sends a string as text message to a specific WebSocket client connection. Returns whether the message could be sent.

Signature:
```typescript
writeString( id: string, message: string ): boolean
```

Parameters:

- id: `string`
  >Id of the client connection (see [`infinity.http2.session.id`](#infinity.http2.session.id_property)).


- message: `string`
  >Message to send to the client.



Return type: `boolean`

Example:

```typescript
myServer.writeString(id, message);
```


---

<div class="doc-heading">Namespaces</div>

---


## infinity.http2.server {: #infinity.http2.server_namespace .doc-namespace}


<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Enums:</div>

- [handler](#infinity.http2.server.handler_enum)
- [protocol](#infinity.http2.server.protocol_enum)

</div>


---

<div class="doc-heading">Enums</div>

---

### infinity.http2.server.handler {: #infinity.http2.server.handler_enum .doc-enum}

Values:

- custom: `0`
  >A custom handler: the script file specified in the third function parameter (`alias`) of [registerHandler()](#infinity.http2.server.registerHandler_function) is executed for each request. Inside the script, [`infinity.http.request`](infinity.http.md#infinity.http.request_namespace) and [`infinity.http.response`](infinity.http.md#infinity.http.response_namespace) are available.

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
infinity.loadModule('infinity.http2');
let handler = infinity.http2.server.handler.custom;
```



---

### infinity.http2.server.protocol {: #infinity.http2.server.protocol_enum .doc-enum}

Values:

- all: `0`
  >No specific TLS version is set (default).

- tls1_0: `1`
  >Specifies the usage of TLS 1.0.

- tls1_1: `2`
  >Specifies the usage of TLS 1.1.

- tls1_2: `3`
  >Specifies the usage of TLS 1.2.

- tls1_3: `4`
  >Specifies the usage of TLS 1.3.

Example:

```typescript
infinity.loadModule('infinity.http2');
let protocol = infinity.http2.server.protocol.tls1_2;
```





## infinity.http2.session {: #infinity.http2.session_namespace .doc-namespace}

The `infinity.http2.session` object is available in the scripts set in the [`onMessage`](#infinity.http2.server.onMessage_property) and [`onBinary`](#infinity.http2.server.onBinary_property) properties of the `infinity.http2.server`. It provides information about the WebSocket connection that sent the message and functions to send data back to it. Each message is processed in a new script runtime.

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Properties:</div>

- [fileName](#infinity.http2.session.fileName_property)
- [id](#infinity.http2.session.id_property)
- [ip](#infinity.http2.session.ip_property)
- [message](#infinity.http2.session.message_property)
- [port](#infinity.http2.session.port_property)

<div class="doc-toc-heading">Functions:</div>

- [disconnect](#infinity.http2.session.disconnect_function)
- [subscribe](#infinity.http2.session.subscribe_function)
- [subscribed](#infinity.http2.session.subscribed_function)
- [unsubscribe](#infinity.http2.session.unsubscribe_function)
- [write](#infinity.http2.session.write_function)
- [writeStream](#infinity.http2.session.writeStream_function)
- [writeString](#infinity.http2.session.writeString_function)

</div>


---

<div class="doc-heading">Functions</div>

---

### disconnect() {: #infinity.http2.session.disconnect_function .doc-function}

Disconnects the current WebSocket connection.

Signature:
```
disconnect(): void
```

Example:

```typescript
infinity.loadModule('infinity.http2');
infinity.http2.session.disconnect();
```

---

### subscribe() {: #infinity.http2.session.subscribe_function .doc-function}

Subscribes the current connection to a specific channel. The channel name can be chosen arbitrarily and the server can use the [`broadcast()`](#infinity.http2.server.broadcast_function), [`broadcastString()`](#infinity.http2.server.broadcastString_function) and [`broadcastStream()`](#infinity.http2.server.broadcastStream_function) methods to send data to all connections that are subscribed to a specific channel.

Signature:
```
subscribe( channel: string ): void
```

Parameters:

- channel: `string`
  >Channel name.


Example:

```typescript
infinity.loadModule('infinity.http2');
infinity.http2.session.subscribe(channel);
```

---

### subscribed() {: #infinity.http2.session.subscribed_function .doc-function}

Checks whether the current connection has been subscribed to a specific channel.

Signature:
```
subscribed( channel: string ): boolean
```

Parameters:

- channel: `string`
  >Channel name.


Return type: `boolean`

Example:

```typescript
infinity.loadModule('infinity.http2');
if ( infinity.http2.session.subscribed(channel) ) {}
```

---

### unsubscribe() {: #infinity.http2.session.unsubscribe_function .doc-function}

Unsubscribes the current connection from a specific channel.

Signature:
```
unsubscribe( channel: string ): void
```

Parameters:

- channel: `string`
  >Channel name.


Example:

```typescript
infinity.loadModule('infinity.http2');
infinity.http2.session.unsubscribe(channel);
```

---

### write() {: #infinity.http2.session.write_function .doc-function}

Sends data as JSON text message to the current connection.

Signature:
```
write( data: any ): void
```

Parameters:

- data: `any`
  >Data to be sent (can be any object, number, string, etc.). The data is serialized to JSON.


Example:

```typescript
infinity.http2.session.write({status: 'ok'});
```

---

### writeStream() {: #infinity.http2.session.writeStream_function .doc-function}

Sends data from a stream as binary message to the current connection.

Signature:
```
writeStream( stream: infinity.stream ): void
```

Parameters:

- stream: [`infinity.stream`](infinity.stream.md)
  >A stream from which to read and send data.


Example:

```typescript
infinity.http2.session.writeStream(stream);
```

---

### writeString() {: #infinity.http2.session.writeString_function .doc-function}

Sends a string as text message to the current connection.

Signature:
```
writeString( message: string ): void
```

Parameters:

- message: `string`
  >Message to send.


Example:

```typescript
infinity.http2.session.writeString('Echo: ' + infinity.http2.session.message);
```



---

<div class="doc-heading">Properties</div>

---

### fileName {: #infinity.http2.session.fileName_property .doc-property}

Type: `string`

Only in the [`onBinary`](#infinity.http2.server.onBinary_property) script: the path to a temporary file containing the binary data sent by the client. The file is deleted after the script has finished.

---

### id {: #infinity.http2.session.id_property .doc-property}

Type: `string`

The id of the WebSocket connection. It remains constant as long as the connection exists and can be used with the server methods [write()](#infinity.http2.server.write_function), [writeString()](#infinity.http2.server.writeString_function) and [writeStream()](#infinity.http2.server.writeStream_function) and the `exclude`/`include` parameters of the broadcast methods.

---

### ip {: #infinity.http2.session.ip_property .doc-property}

Type: `string`

The IP address from which the client connected.

---

### message {: #infinity.http2.session.message_property .doc-property}

Type: `string`

Only in the [`onMessage`](#infinity.http2.server.onMessage_property) script: the text message sent by the client.

---

### port {: #infinity.http2.session.port_property .doc-property}

Type: `number`

The port used by the connection with the client.









---

<div class="doc-heading">Interfaces</div>

---

## headerArray {: #infinity.http2.headerArray_interface .doc-interface}

Extends: `Array<{name: string, value: string}>`

An array of HTTP-header names and values.

### Properties:
- #### name
  >Type: `string`. The field name.
- #### value
  >Type: `string`. The field value.

---

## methodArray {: #infinity.http2.methodArray_interface .doc-interface}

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



