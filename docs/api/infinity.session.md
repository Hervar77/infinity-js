# infinity.session

Provides functionality for storing authentification information in session data. It supports the JSON Web Token standard, employing the HS256 and RS256 signing algorithms.

Session data is always an object that must contain a non-empty string property `id` (the property name is not case-sensitive), which is used as the session ID. When starting a session within an HTTP request handler (a `custom` handler script or a service method registered with `httpEnvironment: true`), INFINITY.JS will automatically return a cookie called `SID` in the response headers and will also automatically handle that cookie in subsequent requests and be able to restore the session from that ID. If you don't want to rely on the cookie, you can also send the session ID in the HTTP `Authorization: Bearer` header, passing the session ID in as a bearer token. A third alternative is to pass the session ID as a query parameter called `SID` in an HTTP request. JWT sessions (see [algorithm](#infinity.session.algorithm_enum)) are not stored in a cookie; the token is expected in the `Authorization: Bearer` header or in a query parameter called `JWT`.

The functions [get()](#infinity.session.get_function), [getId()](#infinity.session.getId_function), [start()](#infinity.session.start_function) and [remove()](#infinity.session.remove_function) use the request context of the script they are called in. Outside of a request context (e.g. in the main script), [get()](#infinity.session.get_function) and [getId()](#infinity.session.getId_function) return `undefined`.

Module: `infinity.session`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Interfaces:</div>

- [objectArray](#infinity.session.objectArray_interface)
- [stringArray](#infinity.session.stringArray_interface)

<div class="doc-toc-heading">Properties:</div>

- [expires](#infinity.session.expires_property)
- [secret](#infinity.session.secret_property)

<div class="doc-toc-heading">Functions:</div>

- [clear](#infinity.session.clear_function)
- [exists](#infinity.session.exists_function)
- [flushExpired](#infinity.session.flushExpired_function)
- [get](#infinity.session.get_function)
- [getDataList](#infinity.session.getDataList_function)
- [getId](#infinity.session.getId_function)
- [getIdList](#infinity.session.getIdList_function)
- [put](#infinity.session.put_function)
- [remove](#infinity.session.remove_function)
- [start](#infinity.session.start_function)

<div class="doc-toc-heading">Enums:</div>

- [algorithm](#infinity.session.algorithm_enum)
- [authKind](#infinity.session.authKind_enum)

</div>


Example (script of a `custom` handler):

```typescript
infinity.loadModule('infinity.session');
infinity.loadModule('infinity.crypto');

infinity.session.expires = 3600;

let session: any = infinity.session.get();

if (!session) {
  session = {id: infinity.random.characters(32), userId: 1, userName: 'tf'};
  infinity.session.start(session); // sets the SID cookie in the response
}

infinity.http.response.contentType = 'application/json';
infinity.http.response.contentText = JSON.stringify(session);
```

---

<div class="doc-heading">Interfaces</div>

---

## objectArray {: #infinity.session.objectArray_interface .doc-interface}

Extends: `Array<object>`

An array containing objects.

---

## stringArray {: #infinity.session.stringArray_interface .doc-interface}

Extends: `Array<string>`

An array containing strings.



---

<div class="doc-heading">Functions</div>

---

## clear() {: #infinity.session.clear_function .doc-function}

Removes all sessions from the session storage.

Signature:
```
clear(): void
```

Example:

```typescript
infinity.loadModule('infinity.session');
infinity.session.clear();
```

---

## exists() {: #infinity.session.exists_function .doc-function}

Reports whether a session with the specified ID is present inside the session storage. Does not consider expiration settings (expired sessions are only removed by [flushExpired()](#infinity.session.flushExpired_function)).

Signature:
```
exists( id: string ): boolean
```

Parameters:

- id: `string`
  >The session ID.


Return type: `boolean`

Example:

```typescript
infinity.loadModule('infinity.session');
if ( infinity.session.exists(id) ) {
  //...
}
```

---

## flushExpired() {: #infinity.session.flushExpired_function .doc-function}

Removes expired sessions (sessions that have not been accessed for more than [`expires`](#infinity.session.expires_property) seconds) from the session storage and returns the data of the removed sessions. The check is performed at most every 10 seconds; calls within 10 seconds after the last check return an empty array.

Signature:
```
flushExpired(): objectArray
```

Return type: [`objectArray`](#infinity.session.objectArray_interface)

Example:

```typescript
infinity.loadModule('infinity.session');
let x = infinity.session.flushExpired();
```

---

## get() {: #infinity.session.get_function .doc-function}

Returns the data of the session of the current request and updates the last access time of the session. Does not consider expiration settings. In an HTTP request context, INFINITY.JS will automatically look for a session ID in the `Authorization: Bearer` header, the `SID` cookie or the `SID` query parameter (in this order). If it finds a valid session ID, it will return the session data. If it doesn't find a session ID or there is no session by that ID, then it will return `undefined`. In a WebSocket or TCP connection context (e.g. `infinity.http2` message scripts), the session of the connection is returned. Outside of a request context, `undefined` is returned.

Signature:
```
get( algorithm?: infinity.session.algorithm, checkIfSessionExists?: boolean ): object
```

Parameters:

- algorithm: [`infinity.session.algorithm`](#infinity.session.algorithm_enum), optional
  >Only in HTTP request contexts. If this parameter is given, the session is read from a JSON Web Token in the `Authorization: Bearer` header or the `JWT` query parameter, which is verified with the given algorithm and the [`secret`](#infinity.session.secret_property). The token contains the actual session data, so that sessions can be shared across servers in a distributed server environment.


- checkIfSessionExists: `boolean`, optional, default: `true`
  >When using JWT sessions (by specifying a JWT algorithm as the first parameter), then this parameter controls whether session data is returned on all servers or only on the server that actually started the session. Setting the parameter to `true` (the default value) will not return session data unless the script is running on the server that actually started the session, thus mimicking non-distributed sessions. It set to `false`, then the session data from the JWT session ID will be returned on all servers, thus acting as a distributed session. Note that in both cases the session's last access timestamp will only be updated when this function is called on the server that started the session, as other servers don't actually contain the session, but take the session data from the session ID.


Return type: `object`

Example:

```typescript
infinity.loadModule('infinity.session');
let session = infinity.session.get();
```

---

## getDataList() {: #infinity.session.getDataList_function .doc-function}

Returns the data out of all stored sessions as an [`objectArray`](#infinity.session.objectArray_interface).

Signature:
```
getDataList(): objectArray
```

Return type: [`objectArray`](#infinity.session.objectArray_interface)

Example:

```typescript
infinity.loadModule('infinity.session');
let sessionData = infinity.session.getDataList();
```

---

## getId() {: #infinity.session.getId_function .doc-function}

Returns the session ID sent with the current HTTP request in the specified way (an empty string if no session ID was sent that way). Does not check whether the session exists. Outside of an HTTP request context, `undefined` is returned.

Signature:
```
getId( authKind: infinity.session.authKind ): string
```

Parameters:

- authKind: [`infinity.session.authKind`](#infinity.session.authKind_enum)
  >Where to read the session ID from: `Authorization: Bearer` header, `SID` cookie or `SID` query parameter.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.session');
let id = infinity.session.getId(infinity.session.authKind.cookie);
```

---

## getIdList() {: #infinity.session.getIdList_function .doc-function}

Returns the IDs out of all stored sessions as a [`stringArray`](#infinity.session.stringArray_interface).

Signature:
```
getIdList(): stringArray
```

Return type: [`stringArray`](#infinity.session.stringArray_interface)

Example:

```typescript
infinity.loadModule('infinity.session');
let sessionIds = infinity.session.getIdList();
```

---

## put() {: #infinity.session.put_function .doc-function}

Replaces the data of the session whose ID matches the `id` property of the provided data and updates the last access time of the session. Does nothing if no such session exists. Throws an error if the data has no `id` property.

Signature:
```
put( sessionData: object ): void
```

Parameters:

- sessionData: `object`
  >Data to serve as the replacement. Must contain the `id` property of the session.


Example:

```typescript
infinity.loadModule('infinity.session');
let sessionId = infinity.session.start({'id': '123', 'name': 'TestName'});
infinity.session.put({'id': sessionId, 'name': 'OtherName'});
```

---

## remove() {: #infinity.session.remove_function .doc-function}

Removes a session from the session storage. If an ID is given, the session with this ID is removed. Otherwise the session of the current request (HTTP request, WebSocket or TCP connection) is removed. In an HTTP request context, the `SID` cookie is cleared in the response.

Signature:
```
remove( id?: string, algorithm?: infinity.session.algorithm ): void
```

Parameters:

- id: `string`, optional
  >Removes the session with the specified ID. Pass an empty string or `undefined` to remove the session of the current request.

- algorithm: [`infinity.session.algorithm`](#infinity.session.algorithm_enum), optional
  >Only in HTTP request contexts and without `id`: removes the session referenced by the JSON Web Token of the request, verified with this algorithm.


Example:

```typescript
infinity.loadModule('infinity.session');
infinity.session.remove();
```

---

## start() {: #infinity.session.start_function .doc-function}

Starts a session with the provided data (or replaces the data of an existing session with the same ID) and returns the session ID. The data must come inside an object and contain a non-empty string property `id`, otherwise an error is thrown.

- In an HTTP request context without `algorithm`: the `id` of the data is used as session ID and the `SID` cookie is set in the response (expires after one day).
- In an HTTP request context with `algorithm`: the session is stored under the `id` of the data and a signed JSON Web Token containing the session data is returned instead of the ID (no cookie is set).
- In a WebSocket or TCP connection context: the session ID is derived from the connection.
- Outside of a request context: the `id` of the data is used as session ID.

Note: when starting a session using the `start` function, this session will not be returned by the `get` function until the next client request. The `infinity.session.get` method fetches the session from cookie, query parameter or request header data and this will only be available after the client has received the session ID and included it in its next request.

Signature:
```
start( data: object, algorithm?: infinity.session.algorithm ): string
```

Parameters:

- data: `object`
  >An object containing session data, including the `id` property.

- algorithm: [`infinity.session.algorithm`](#infinity.session.algorithm_enum), optional
  >Only in HTTP request contexts: the algorithm for signing the JSON Web Token.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.session');
let sessionId = infinity.session.start({'id': '123', 'name': 'TestName'});
```



---

<div class="doc-heading">Properties</div>

---

## expires {: #infinity.session.expires_property .doc-property}

Type: `number`

Specifies, how many seconds after its last access a session should be considered as valid (used by [flushExpired()](#infinity.session.flushExpired_function)). Default: `60`.

---

## secret {: #infinity.session.secret_property .doc-property}

Type: `string`

The key used to sign and verify JSON Web Token sessions (HMAC key for `hs256`, RSA key for `rs256`). Default: `''`.



---

<div class="doc-heading">Enums</div>

---

## infinity.session.algorithm {: #infinity.session.algorithm_enum .doc-enum}

Values:

- none: `0`
  >Regular, non-distributed session (without storing session data inside the session token). Passing `none` to [start()](#infinity.session.start_function), [get()](#infinity.session.get_function) or [remove()](#infinity.session.remove_function) is the same as omitting the algorithm (up to 3.10, `start()` returned an unsigned JWT and `get()` accepted unsigned tokens).


- hs256: `1`
  >JWT session, using the HMAC algorithm with SHA-256. In this case, every server will share the same key.


- rs256: `2`
  >JWT session, using an RSA Signature with SHA-256. In this case, every server will have its own key.


Example:

```typescript
infinity.loadModule('infinity.session');
let algorithm = infinity.session.algorithm.hs256;
```

---

## infinity.session.authKind {: #infinity.session.authKind_enum .doc-enum}

Values:

- bearer: `0`
  >The session ID is sent in the `Authorization: Bearer` HTTP-header.

- cookie: `1`
  >The session ID is sent in the `SID` cookie.

- queryParam: `2`
  >The session ID is sent in the `SID` query parameter.

Example:

```typescript
infinity.loadModule('infinity.session');
let authKind = infinity.session.authKind.cookie;
```



