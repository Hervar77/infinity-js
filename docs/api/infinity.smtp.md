# infinity.smtp

Module: `infinity.smtp`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [client](#infinity.smtp.client_class)
- [server](#infinity.smtp.server_class)

<div class="doc-toc-heading">Namespaces:</div>

- [client](#infinity.smtp.client_namespace)
- [server](#infinity.smtp.server_namespace)
- [session](#infinity.smtp.session_namespace)

</div>

The `infinity.smtp` namespace contains classes for sending messages through SMTP email servers as a [client](#infinity.smtp.client_namespace) as well as building your own SMTP [server](#infinity.smtp.server_namespace).

---

<div class="doc-heading">Classes</div>

---

## client {: #infinity.smtp.client_class .doc-class}

<div class="doc-toc" markdown="1">

**Properties:**

- [allowUnsafeLegacyRenegotiation](#infinity.smtp.client.allowUnsafeLegacyRenegotiation_property)
- [authMode](#infinity.smtp.client.authMode_property)
- [encryptMode](#infinity.smtp.client.encryptMode_property)
- [host](#infinity.smtp.client.host_property)
- [password](#infinity.smtp.client.password_property)
- [port](#infinity.smtp.client.port_property)
- [timeout](#infinity.smtp.client.timeout_property)
- [useLegacyServerConnect](#infinity.smtp.client.useLegacyServerConnect_property)
- [username](#infinity.smtp.client.username_property)
- [verifyServerCertificate](#infinity.smtp.client.verifyServerCertificate_property)

**Methods:**

- [constructor()](#infinity.smtp.client.constructor_function)
- [authenticate()](#infinity.smtp.client.authenticate_function)
- [connect()](#infinity.smtp.client.connect_function)
- [disconnect()](#infinity.smtp.client.disconnect_function)
- [free()](#infinity.smtp.client.free_function)
- [sendFile()](#infinity.smtp.client.sendFile_function)
- [sendStream()](#infinity.smtp.client.sendStream_function)
- [sendMail()](#infinity.smtp.client.sendMail_function)
- [verify()](#infinity.smtp.client.verify_function)

</div>

You can use the `infinity.smtp.client` object to connect to an SMTP server and send messages through it.
The first thing you need to do is set the [`host`](#infinity.smtp.client.host_property), [`port`](#infinity.smtp.client.port_property) and [`encryptMode`](#infinity.smtp.client.encryptMode_property) properties to specify how to connect to the server.
Then you'll usually need to set the [`authMode`](#infinity.smtp.client.authMode_property), [`username`](#infinity.smtp.client.username_property) and [`password`](#infinity.smtp.client.password_property) properties to specify how to authenticate yourself towards the server.
You can also set the [`timeout`](#infinity.smtp.client.timeout_property) to limit the time that the client will try to connect to the server.

After setting the properties, you can use the [`connect()`](#infinity.smtp.client.connect_function) method to establish a connection to the SMTP server, followed by calls to the other methods. [`authenticate()`](#infinity.smtp.client.authenticate_function) switches to the encrypted connection (explicit TLS, STARTTLS) and logs in; since 3.11 the send methods call it themselves if it was not called before (before 3.11 it had to be called after connecting and before sending). Make sure to call the [`free()`](#infinity.smtp.client.free_function) method when finished, to release the memory allocated by the client object.

Example:

```typescript
infinity.loadModule('infinity.smtp');
let myClient = new infinity.smtp.client();

try {
  myClient.host = 'smtp.gmail.com';
  myClient.port = 465;
  myClient.encryptMode = infinity.smtp.client.encryptMode.sslTls;
  myClient.authMode = infinity.smtp.client.authMode.default;
  myClient.username = 'youraccount@gmail.com';
  myClient.password = 'yourpassword';

  myClient.connect();

  myClient.authenticate();
  myClient.sendFile('mail.eml');

  myClient.disconnect();
} finally {
  myClient.free();
}
```


mail.eml example:

```
To: recipientName@domain.com
From: youraccount@gmail.com
Subject: The Subject
X-Sender: youraccount@gmail.com
Content-Type: text/plain; charset=US-ASCII;
 format=flowed
Content-Transfer-Encoding: 7bit

Mailbody text
```

---

**Properties**

---

### allowUnsafeLegacyRenegotiation {: #infinity.smtp.client.allowUnsafeLegacyRenegotiation_property .doc-property}

Type: `boolean`

Allows the deprecated ssl unsafe legacy renegotiation. This should be avoided and the server's ssl version should be fixed, instead. If that is not possible, then this option can be used to let the SMTP client establish a connection nonetheless. Default: `false`.

---

### authMode {: #infinity.smtp.client.authMode_property .doc-property}

Type: [`infinity.smtp.client.authMode`](#infinity.smtp.client.authMode_enum)

Gets and sets the authorization mode for the SMTP client to use, according to [`infinity.smtp.client.authMode`](#infinity.smtp.client.authMode_enum). Default: `none`.

---

### encryptMode {: #infinity.smtp.client.encryptMode_property .doc-property}

Type: [`infinity.smtp.client.encryptMode`](#infinity.smtp.client.encryptMode_enum)

Gets and sets the encryption mode for the SMTP client to use according to [`infinity.smtp.client.encryptMode`](#infinity.smtp.client.encryptMode_enum). Default: `none`.

With `sslTls`, the client uses implicit TLS if [`port`](#infinity.smtp.client.port_property) is `465`, and explicit TLS (STARTTLS, done by [`authenticate()`](#infinity.smtp.client.authenticate_function)) on any other port. The server must offer STARTTLS, otherwise `authenticate()` fails (since 3.11; before, the client went on unencrypted and sent the login data and the messages in plain text).

---

### host {: #infinity.smtp.client.host_property .doc-property}

Type: `string`

Gets and sets the SMTP server address to connect to.

---

### password {: #infinity.smtp.client.password_property .doc-property}

Type: `string`

Gets and sets the password for authorization.

---

### port {: #infinity.smtp.client.port_property .doc-property}

Type: `number`

Gets and sets the communication port with the SMTP server. Default: `25`.

---

### timeout {: #infinity.smtp.client.timeout_property .doc-property}

Type: `number`

Gets and sets the timeout in milliseconds, used both for connecting and for reading server responses. Default: `5000`.

---

### useLegacyServerConnect {: #infinity.smtp.client.useLegacyServerConnect_property .doc-property}

Type: `boolean`

Allows deprecated, unsafe ssl connections. This should be avoided and the server's ssl version should be fixed, instead. If that is not possible, then this option can be used to let the SMTP client establish a connection nonetheless. Default: `false`.

---

### username {: #infinity.smtp.client.username_property .doc-property}

Type: `string`

Gets and sets the username for authorization.

---

### verifyServerCertificate {: #infinity.smtp.client.verifyServerCertificate_property .doc-property}

Type: `boolean`

This option will turn on ssl certificate validation, which will result in a connection error if the server's ssl certificate is not valid (e.g. self-signed). Default: `false`.

---

**Methods**

---

### constructor() {: #infinity.smtp.client.constructor_function .doc-function}

Lets you create an INFINITY.JS SMTP client object instance. Doesn't accept parameters.

Signature:
```typescript
constructor()
```

Example:

```typescript
infinity.loadModule('infinity.smtp');
let myClient = new infinity.smtp.client();
```

---

### authenticate() {: #infinity.smtp.client.authenticate_function .doc-function}

Carries out the authentication process with the SMTP server, according to [`authMode`](#infinity.smtp.client.authMode_property). If [`encryptMode`](#infinity.smtp.client.encryptMode_property) is `sslTls` with explicit TLS (any port other than `465`), the connection is switched to TLS (STARTTLS) first. The send methods call it themselves if it was not called after [`connect()`](#infinity.smtp.client.connect_function) (since 3.11; before, it had to be called before sending, also with `authMode` `none`).

Signature:
```typescript
authenticate(): boolean
```

Return type: `boolean`

Returns `true` if the client is authenticated (always with `authMode` `none`). With `authMode` `default`, `false` is returned if no [`username`](#infinity.smtp.client.username_property) is set or the server doesn't offer the `LOGIN` method. An error is thrown if the server rejects the credentials.

Example:

```typescript
myClient.authenticate();
```

---

### connect() {: #infinity.smtp.client.connect_function .doc-function}

Connects to the SMTP server and sends the greeting (`EHLO`/`HELO`). The initial [properties](#infinity.smtp.client.authMode_property) should be set by the time connect() is called.

Signature:
```typescript
connect(): void
```

Example:

```typescript
myClient.connect();
```

---

### disconnect() {: #infinity.smtp.client.disconnect_function .doc-function}

Ends the SMTP session by sending the `QUIT` command.

Signature:
```typescript
disconnect(): void
```

Example:

```typescript
myClient.disconnect();
```

---

### free() {: #infinity.smtp.client.free_function .doc-function}

Frees the memory previously occupied by the SMTP client object instance. An open connection is closed first.

Signature:
```typescript
free(): void
```

Example:

```typescript
myClient.free();
```

---

### sendFile() {: #infinity.smtp.client.sendFile_function .doc-function}

Sends an email, reading the email data from the specified file. The file is parsed with [`infinity.mail`](infinity.mail.md) and the message is rebuilt from the parsed data before sending, so header fields that [`infinity.mail`](infinity.mail.md) does not support are not transferred. The sender of the envelope (`MAIL FROM`) is the `From` address, the recipients (`RCPT TO`) are all `To`, `CC` and `BCC` addresses; `BCC` addresses are not written to the message header.

Signature:
```typescript
sendFile( fileName: string ): void
```

Parameters:

- fileName: `string`
  >Filename, relative path (location relative to the folder with the used INFINITY.JS executable file) or absolute path to the file. The file needs to contain an email in RFC822 format. You can use [`infinity.mail`](infinity.mail.md) to create an RFC822 string.



Example:

```typescript
myClient.sendFile('mail.eml');
```

---

### sendStream() {: #infinity.smtp.client.sendStream_function .doc-function}

Sends an email, reading the email data from a stream (from its beginning, regardless of the current position). Like with [`sendFile()`](#infinity.smtp.client.sendFile_function), the message is parsed and rebuilt with [`infinity.mail`](infinity.mail.md) before sending.

Signature:
```typescript
sendStream( stream: infinity.stream ): void
```

Parameters:

- stream: [`infinity.stream`](infinity.stream.md)
  >Stream from which to read the email data. The data needs to be in RFC822 format. You can use [`infinity.mail`](infinity.mail.md) to create an RFC822 string.



Example:

```typescript
myClient.sendStream(myStream);
```

---

### sendMail() {: #infinity.smtp.client.sendMail_function .doc-function}

Sends an email, reading the email data from an [`infinity.mail`](infinity.mail.md) object. The sender of the envelope (`MAIL FROM`) is the [`from`](infinity.mail.md#infinity.mail.from_property) address, the recipients (`RCPT TO`) are all [`recipients`](infinity.mail.md#infinity.mail.recipients_property), [`cc`](infinity.mail.md#infinity.mail.cc_property) and [`bcc`](infinity.mail.md#infinity.mail.bcc_property) addresses; `bcc` addresses are not written to the message header.

Signature:
```typescript
sendMail( mail: infinity.mail ): void
```

Parameters:

- mail: [`infinity.mail`](infinity.mail.md)
  >Mail object from which to read the RFC822 data.



Example:

```typescript
myClient.sendMail(myMail);
```

---

### verify() {: #infinity.smtp.client.verify_function .doc-function}

Verifies an address or username (sending a `VRFY` command to the smtp server) and returns the first line of the server's reply. An error is thrown if the server doesn't confirm the address (many servers don't support `VRFY`), and without `username` (before 3.11: `undefined` was returned).

Signature:
```typescript
verify( username: string ): string
```

Parameters:

- username: `string`
  >Username or encoded address (an address in angle brackets `<...>`).



Return type: `string`

Example:

```typescript
myClient.verify('username');
```



---

## server {: #infinity.smtp.server_class .doc-class}

<div class="doc-toc" markdown="1">

**Properties:**

- [onConnect](#infinity.smtp.server.onConnect_property)
- [onDisconnect](#infinity.smtp.server.onDisconnect_property)
- [onLogin](#infinity.smtp.server.onLogin_property)
- [onMailFrom](#infinity.smtp.server.onMailFrom_property)
- [onRcptTo](#infinity.smtp.server.onRcptTo_property)
- [onReceive](#infinity.smtp.server.onReceive_property)

**Methods:**

- [constructor()](#infinity.smtp.server.constructor_function)
- [setCertificate()](#infinity.smtp.server.setCertificate_function)
- [start()](#infinity.smtp.server.start_function)
- [stop()](#infinity.smtp.server.stop_function)

</div>

To run an SMTP server using `infinity.smtp.server` you need to set script filenames in the server's `onConnect`, `onLogin`, etc. properties. These script filenames have to be relative to the script that created the server (usually your main script; before 3.11 only files below the folder of the main script were found) and these scripts will be called when the SMTP server receives the corresponding SMTP command from a client.

Within these scripts, you can access the [`infinity.smtp.session`](#infinity.smtp.session_namespace) object, which will be filled with the parameters of the client's SMTP command. You will also use this SMTP session object to pass back your reply to the client. You can find the specifics per command in the documentation of each `on...` property.

The script files are checked when [`start()`](#infinity.smtp.server.start_function) is called; an error is thrown if one of them does not exist. Clients have to log in (SMTP `AUTH`) before they can send a message, so you need an [`onLogin`](#infinity.smtp.server.onLogin_property) handler. Senders, recipients and messages are refused unless the [`onMailFrom`](#infinity.smtp.server.onMailFrom_property), [`onRcptTo`](#infinity.smtp.server.onRcptTo_property) and [`onReceive`](#infinity.smtp.server.onReceive_property) handlers accept them.

Example:

```typescript
infinity.loadModule('infinity.smtp');
let myServer = new infinity.smtp.server(true, false, 587);
myServer.onLogin = 'smtp/login.js';
myServer.onMailFrom = 'smtp/mailfrom.js';
myServer.onRcptTo = 'smtp/rcptto.js';
myServer.onReceive = 'smtp/receive.js';
myServer.start();
```

---

**Properties**

---

### onConnect {: #infinity.smtp.server.onConnect_property .doc-property}

Type: `string`

Script filename (relative to the main script) that will handle SMTP connection requests.
Within that script, you can access the `infinity.smtp.session` object, which will contain the following properties:

- `id`: SMTP session id
- `ip`: IP address of the connecting SMTP client
- `port`: port of the SMTP client connection
- `data`: custom session data (see [`data`](#infinity.smtp.session.data_property))
- `disconnect`: this is a function that you can call to disconnect the connection.

These properties will remain valid throughout the SMTP session, so you can access these in the other SMTP command handlers, as well. The only exception is the `id` property, which will become invalid in the `onDisconnect` handler.

---

### onDisconnect {: #infinity.smtp.server.onDisconnect_property .doc-property}

Type: `string`

Script filename (relative to the main script) that will handle SMTP disconnects.
Within that script, you can access the `infinity.smtp.session` object, which will contain the same properties described in the [`onConnect`](#infinity.smtp.server.onConnect_property) handler (except for the `id` property no longer being valid), plus `username` and `password` of the session.

---

### onLogin {: #infinity.smtp.server.onLogin_property .doc-property}

Type: `string`

Script filename (relative to the main script) that will handle SMTP login requests.
Within that script, you can access the `infinity.smtp.session` object, which will contain the same properties described in the [`onConnect`](#infinity.smtp.server.onConnect_property) handler, plus the following:

- `username`: the username for authentication
- `password`: the password for authentication
- `authenticated`: `false`, set this to `true` if the credentials are valid

The `username` and `password` properties will remain valid throughout the rest of the SMTP session, in addition to the properties described in the `onConnect` command handler. You should validate these credentials and set the `authenticated` property accordingly. If `authenticated` is not `true` after the script ran (or no `onLogin` handler is set), the login is refused, and the client can't send messages.

---

### onMailFrom {: #infinity.smtp.server.onMailFrom_property .doc-property}

Type: `string`

Script filename (relative to the main script) that will handle SMTP mail-from requests.
Within that script, you can access the `infinity.smtp.session` object, which will contain the same properties described in the [`onConnect`](#infinity.smtp.server.onConnect_property) handler, plus the following:

- `address`: sender address
- `accept`: `false`, set this to `true` to accept the sender address. If it stays `false` (or no `onMailFrom` handler is set), the sender is refused.

---

### onRcptTo {: #infinity.smtp.server.onRcptTo_property .doc-property}

Type: `string`

Script filename (relative to the main script) that will handle SMTP recipient-to requests.
Within that script, you can access the `infinity.smtp.session` object, which will contain the same properties described in the [`onConnect`](#infinity.smtp.server.onConnect_property) handler, plus the following:

- `address`: recipient address
- `accept`: `false`, set this to `true` to accept the recipient address. If it stays `false`, the recipient is refused (relay denied); without an `onRcptTo` handler all recipients are refused.

---

### onReceive {: #infinity.smtp.server.onReceive_property .doc-property}

Type: `string`

Script filename (relative to the main script) that will handle SMTP receive requests.
Within that script, you can access the `infinity.smtp.session` object, which will contain the same properties described in the [`onConnect`](#infinity.smtp.server.onConnect_property) handler, plus the following:

- `msg`: RFC822 email message data.
- `received`: `false`, set this to `true` to signal to the client that the message has been received successfully. If it stays `false`, the client gets an error reply.

In the `onReceive` handler, you will get the message to be sent in the `infinity.smtp.session.msg` property. This will contain an RFC822 string, containing the message headers and contents. You can use [`infinity.mail`](infinity.mail.md) to parse the string into an object to handle the sender, recipient, subject, content and attachments of the message.

You need to set the `infinity.smtp.session.received` property to `true` after you have stored or forwarded the message. Without an `onReceive` handler, all messages are refused.

---

**Methods**

---

### constructor() {: #infinity.smtp.server.constructor_function .doc-function}

Creates an SMTP server object.

Signature:
```typescript
constructor( ssl?: boolean, verifyCertificate?: boolean, port?: number, maxConnections?: number, poolSize?: number, minProtocol?: infinity.smtp.server.protocol, maxProtocol?: infinity.smtp.server.protocol )
```

Parameters:

- ssl: `boolean`, optional
  >`true` to accept encrypted connections (using TLS/SSL), `false` to only accept unencrypted connections (not recommended). Default: `false`. With `ssl`, the server initially uses the certificate files `infinity.crt`, `infinity.key` and `infinity.root.crt` from the `resources` folder next to the folder of the INFINITY.JS executable (if they exist); use [`setCertificate()`](#infinity.smtp.server.setCertificate_function) to use your own certificate.

- verifyCertificate: `boolean`, optional
  >`true` to request and verify a client certificate (against the root certificate); connections from clients without a valid certificate are refused. Only effective if a root certificate file exists. Default: `false`.

- port: `number`, optional
  >The port on which to listen for SMTP client connections. Default: `465` if `ssl` is `true`, otherwise `25`. With `ssl`, port `465` uses implicit SSL; on any other port the server accepts unencrypted connections and handles STARTTLS requests by the client to switch to an encrypted connection.


- maxConnections: `number`, optional
  >Maximum number of simultaneous connections. Default: `0` (unlimited).


- poolSize: `number`, optional
  >Size of the thread pool. If greater than `0`, the server keeps a pool of threads that are reused for new connections; otherwise a new thread is created for each connection. Default: `0`.


- minProtocol: [`infinity.smtp.server.protocol`](#infinity.smtp.server.protocol_enum), optional
  >Minimal encryption protocol accepted. You can use this to refuse client connections that are using old (possibly obsolete) encryption protocols. Default: SSL 3.


- maxProtocol: [`infinity.smtp.server.protocol`](#infinity.smtp.server.protocol_enum), optional
  >Maximum encryption protocol accepted. Default: `tls1_3`.



Example:

```typescript
infinity.loadModule('infinity.smtp');
let myServer = new infinity.smtp.server();
let mySslServer = new infinity.smtp.server(true, false, 465, 0, 0, infinity.smtp.server.protocol.tls1_2);
```

---

### setCertificate() {: #infinity.smtp.server.setCertificate_function .doc-function}

Sets the SSL certificate for the current server instance using the corresponding files provided in the function parameters. Throws an error if the server was created without `ssl`. Files that do not exist are ignored.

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
  >`true` to request and verify client certificates against the root certificate (only effective if `rootCertFile` is given). Default: `false`.


Example:

```typescript
myServer.setCertificate('certFile.crt', 'keyFile.key', 'rootCertFile.crt', true);
```

---

### start() {: #infinity.smtp.server.start_function .doc-function}

Starts the SMTP server. The server will run as a separate thread, listening to incoming SMTP client connections and running the scripts specified in the `on...` command handlers.

Signature:
```typescript
start(): void
```

Example:

```typescript
myServer.start();
```

---

### stop() {: #infinity.smtp.server.stop_function .doc-function}

Stops the SMTP server. The server will close its port and stop listening for SMTP connections.

Signature:
```typescript
stop(): void
```

Example:

```typescript
myServer.stop();
```



---

<div class="doc-heading">Namespaces</div>

---

## infinity.smtp.client {: #infinity.smtp.client_namespace .doc-namespace}

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Enums:</div>

- [authMode](#infinity.smtp.client.authMode_enum)
- [encryptMode](#infinity.smtp.client.encryptMode_enum)

</div>

---

<div class="doc-heading">Enums</div>

---

### infinity.smtp.client.authMode {: #infinity.smtp.client.authMode_enum .doc-enum}

Values:

- none: `0`
  >No authentication (allow sending messages without authentication).


- default: `1`
  >Authenticate using the default username and password method.


- sasl: `2`
  >Authenticate using SASL (Simple Authentication and Security Layer). The mechanisms CRAM-SHA1, CRAM-MD5, PLAIN and LOGIN are offered in this order; the first one the server supports is used (since 3.12; before, SASL login always failed).


- xoauth2: `3`
  >Authenticate with an OAuth 2.0 access token (SASL mechanism XOAUTH2), as required by Microsoft 365 / Exchange Online / Outlook.com and Google (Gmail, Google Workspace). Set [`username`](#infinity.smtp.client.username_property) to the mailbox address and [`password`](#infinity.smtp.client.password_property) to the access token; getting and renewing the token (OAuth authorization code flow) is up to the script. Only XOAUTH2 is used, there is no fallback to other mechanisms. If the server rejects the token, the exception contains the server's answer (e.g. `Invalid credentials`), so the script can renew the token and connect again. As with the other modes, the SMTP client logs in when the first mail is sent or when [`authenticate()`](#infinity.smtp.client.authenticate_function) is called, not in `connect()`. Since 3.20.

Example:

```typescript
infinity.loadModule('infinity.smtp');
let authMode = infinity.smtp.client.authMode.default;
```



---

### infinity.smtp.client.encryptMode {: #infinity.smtp.client.encryptMode_enum .doc-enum}

Values:

- none: `0`
  >Unencrypted connection.


- sslTls: `1`
  >SSL/TLS encrypted connection.


Example:

```typescript
infinity.loadModule('infinity.smtp');
let encryptMode = infinity.smtp.client.encryptMode.sslTls;
```





---

## infinity.smtp.server {: #infinity.smtp.server_namespace .doc-namespace}

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Enums:</div>

- [protocol](#infinity.smtp.server.protocol_enum)

</div>

---

<div class="doc-heading">Enums</div>

---

### infinity.smtp.server.protocol {: #infinity.smtp.server.protocol_enum .doc-enum}

Values:

- tls1: `2`
  >TLS 1.0 encrypted connection.

- tls1_1: `3`
  >TLS 1.1 encrypted connection.

- tls1_2: `4`
  >TLS 1.2 encrypted connection.

- tls1_3: `5`
  >TLS 1.3 encrypted connection.

Example:

```typescript
infinity.loadModule('infinity.smtp');
let protocol = infinity.smtp.server.protocol.tls1_2;
```





---

## infinity.smtp.session {: #infinity.smtp.session_namespace .doc-namespace}

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Properties:</div>

- [accept](#infinity.smtp.session.accept_property)
- [authenticated](#infinity.smtp.session.authenticated_property)
- [received](#infinity.smtp.session.received_property)
- [address](#infinity.smtp.session.address_property)
- [data](#infinity.smtp.session.data_property)
- [id](#infinity.smtp.session.id_property)
- [ip](#infinity.smtp.session.ip_property)
- [msg](#infinity.smtp.session.msg_property)
- [password](#infinity.smtp.session.password_property)
- [port](#infinity.smtp.session.port_property)
- [username](#infinity.smtp.session.username_property)

<div class="doc-toc-heading">Functions:</div>

- [disconnect](#infinity.smtp.session.disconnect_function)

</div>

The `infinity.smtp.session` object will be available in the command handler scripts run by the `infinity.smtp.server`. The properties will be filled depending on the command handler and some of the properties are used to provide results of the handler to be returned back to the client.

---

<div class="doc-heading">Properties</div>

---

### accept {: #infinity.smtp.session.accept_property}

Type: `boolean`

This is a property that you need to set in the [onMailFrom](#infinity.smtp.server.onMailFrom_property) and [onRcptTo](#infinity.smtp.server.onRcptTo_property) command handlers to either accept or refuse the given address.

---

### authenticated {: #infinity.smtp.session.authenticated_property}

Type: `boolean`

Only available in the `onLogin` command handler. You need to set this property to `true` or `false` depending on whether the provided credentials (`username` and `password`) are valid.

---

### received {: #infinity.smtp.session.received_property}

Type: `boolean`

Set this property to `true` or `false` in the [onReceive](#infinity.smtp.server.onReceive_property) command handler to notify the client of success or failure.

---

### address {: #infinity.smtp.session.address_property .doc-readonly}

Type: `string`

This property will contain the sender or recipient email address in the [onMailFrom](#infinity.smtp.server.onMailFrom_property) and [onRcptTo](#infinity.smtp.server.onRcptTo_property) command handlers.

---

### data {: #infinity.smtp.session.data_property}

Type: `any`

Custom data that you can keep for the session. The value is stored as JSON, so it must be JSON-serializable. Values assigned in the `onLogin`, `onMailFrom`, `onRcptTo` and `onReceive` handlers are kept and are available in all later handlers of the same session; changes made in `onConnect` and `onDisconnect` are discarded. Initially `undefined`.

---

### id {: #infinity.smtp.session.id_property .doc-readonly}

Type: `number`

The SMTP session id. This will remain constant throughout a single SMTP session and will turn invalid on disconnect.

---

### ip {: #infinity.smtp.session.ip_property .doc-readonly}

Type: `string`

The IP address from which the SMTP client connected.

---

### msg {: #infinity.smtp.session.msg_property .doc-readonly}

Type: `string`

In the [onReceive](#infinity.smtp.server.onReceive_property) command handler, this will contain the RFC822 message data to be sent. You can use [`infinity.mail`](infinity.mail.md) to parse this RFC822 string and access the email's addresses, subject, contents and attachments.

---

### password {: #infinity.smtp.session.password_property .doc-readonly}

Type: `string`

The password used to authenticate the SMTP session.

---

### port {: #infinity.smtp.session.port_property .doc-readonly}

Type: `number`

The port used by the SMTP connection with the client.

---

### username {: #infinity.smtp.session.username_property .doc-readonly}

Type: `string`

The username used to authenticate the SMTP session.

---

<div class="doc-heading">Functions</div>

---

### disconnect() {: #infinity.smtp.session.disconnect_function .doc-function}

Disconnects the current SMTP connection.

Signature:
```typescript
disconnect(): void
```
