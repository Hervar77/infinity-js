# infinity.imap4

Module: `infinity.imap4`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [client](#infinity.imap4.client_class)

<div class="doc-toc-heading">Namespaces:</div>

- [client](#infinity.imap4.client_namespace)

<div class="doc-toc-heading">Interfaces:</div>

- [mailbox](#infinity.imap4.mailbox_interface)
- [mailboxArray](#infinity.imap4.mailboxArray_interface)
- [messageFlags](#infinity.imap4.messageFlags_interface)
- [searchCriteria](#infinity.imap4.searchCriteria_interface)

</div>

The `infinity.imap4` namespace contains a [client](#infinity.imap4.client_namespace) class for accessing IMAP4 email servers. In contrast to the [`infinity.pop3`](infinity.pop3.md) module, IMAP4 organizes messages in server-side mailboxes (folders) and keeps them on the server, so you typically select a mailbox first and then operate on the messages it contains.

---

<div class="doc-heading">Classes</div>

---

## client {: #infinity.imap4.client_class .doc-class}

<div class="doc-toc" markdown="1">

**Properties:**

- [allowUnsafeLegacyRenegotiation](#infinity.imap4.client.allowUnsafeLegacyRenegotiation_property)
- [authMode](#infinity.imap4.client.authMode_property)
- [encryptMode](#infinity.imap4.client.encryptMode_property)
- [host](#infinity.imap4.client.host_property)
- [password](#infinity.imap4.client.password_property)
- [port](#infinity.imap4.client.port_property)
- [timeout](#infinity.imap4.client.timeout_property)
- [useLegacyServerConnect](#infinity.imap4.client.useLegacyServerConnect_property)
- [username](#infinity.imap4.client.username_property)
- [verifyServerCertificate](#infinity.imap4.client.verifyServerCertificate_property)

**Methods:**

- [constructor()](#infinity.imap4.client.constructor_function)
- [closeMailbox()](#infinity.imap4.client.closeMailbox_function)
- [connect()](#infinity.imap4.client.connect_function)
- [copy()](#infinity.imap4.client.copy_function)
- [count()](#infinity.imap4.client.count_function)
- [createMailbox()](#infinity.imap4.client.createMailbox_function)
- [delete()](#infinity.imap4.client.delete_function)
- [deleteMailbox()](#infinity.imap4.client.deleteMailbox_function)
- [disconnect()](#infinity.imap4.client.disconnect_function)
- [examineMailbox()](#infinity.imap4.client.examineMailbox_function)
- [expunge()](#infinity.imap4.client.expunge_function)
- [flags()](#infinity.imap4.client.flags_function)
- [free()](#infinity.imap4.client.free_function)
- [listMailboxes()](#infinity.imap4.client.listMailboxes_function)
- [mailboxSeparator()](#infinity.imap4.client.mailboxSeparator_function)
- [renameMailbox()](#infinity.imap4.client.renameMailbox_function)
- [retrieve()](#infinity.imap4.client.retrieve_function)
- [retrievePeek()](#infinity.imap4.client.retrievePeek_function)
- [retrieveText()](#infinity.imap4.client.retrieveText_function)
- [search()](#infinity.imap4.client.search_function)
- [selectMailbox()](#infinity.imap4.client.selectMailbox_function)
- [size()](#infinity.imap4.client.size_function)
- [uid()](#infinity.imap4.client.uid_function)
- [uidSearch()](#infinity.imap4.client.uidSearch_function)

</div>

You can use the `infinity.imap4.client` object to access an IMAP4 server and work with the messages stored on it.
The first thing you need to do is set the [`host`](#infinity.imap4.client.host_property), [`port`](#infinity.imap4.client.port_property) and [`encryptMode`](#infinity.imap4.client.encryptMode_property) properties to specify how to connect to the server.
Then you'll usually need to set the [`authMode`](#infinity.imap4.client.authMode_property), [`username`](#infinity.imap4.client.username_property) and [`password`](#infinity.imap4.client.password_property) properties to specify how to authenticate yourself towards the server.
You can also set the [`timeout`](#infinity.imap4.client.timeout_property) to limit the time that the client will try to connect to the server.

After setting the properties, you can use the [`connect()`](#infinity.imap4.client.connect_function) method to establish a connection to the IMAP4 server. Most operations work on a selected mailbox, so you typically call [`selectMailbox()`](#infinity.imap4.client.selectMailbox_function) before retrieving messages with the other methods.
Make sure to call the [`free()`](#infinity.imap4.client.free_function) method when finished, to release the memory allocated by the client object.

Example:

```typescript
infinity.loadModule('infinity.imap4');
let myClient = new infinity.imap4.client();

try {
  myClient.host = 'imap.gmail.com';
  myClient.port = 993;
  myClient.encryptMode = infinity.imap4.client.encryptMode.sslTls;
  myClient.authMode = infinity.imap4.client.authMode.userPass;
  myClient.username = 'youraccount@gmail.com';
  myClient.password = 'yourpassword';

  myClient.connect();
  console.debug(myClient.listMailboxes());

  let inbox = myClient.selectMailbox('INBOX');

  if (inbox.totalMsgs > 0)
    console.debug(myClient.retrieveText(1));

  myClient.disconnect();
} finally {
  myClient.free();
}
```

---

**Properties**

---

### allowUnsafeLegacyRenegotiation {: #infinity.imap4.client.allowUnsafeLegacyRenegotiation_property .doc-property}

Type: `boolean`

Allows the deprecated ssl unsafe legacy renegotiation. This should be avoided and the server's ssl version should be fixed, instead. If that is not possible, then this option can be used to let the IMAP4 client establish a connection nonetheless. Default: `false`.

---

### authMode {: #infinity.imap4.client.authMode_property .doc-property}

Type: `infinity.imap4.client.authMode`

Gets and sets the authorization mode for the IMAP4 client to use, according to [`infinity.imap4.client.authMode`](#infinity.imap4.client.authMode_enum). Default: `userPass`.

---

### encryptMode {: #infinity.imap4.client.encryptMode_property .doc-property}

Type: `infinity.imap4.client.encryptMode`

Gets and sets the encryption mode for the IMAP4 client to use according to [`infinity.imap4.client.encryptMode`](#infinity.imap4.client.encryptMode_enum). Default: `none`.

With `sslTls`, the client uses implicit TLS if [`port`](#infinity.imap4.client.port_property) is `993`, and explicit TLS (STARTTLS) on any other port. The server must offer STARTTLS, otherwise `connect()` fails (since 3.11; before, the client went on unencrypted and sent the login data in plain text).

---

### host {: #infinity.imap4.client.host_property .doc-property}

Type: `string`

Gets and sets the IMAP4 server address to connect to.

---

### password {: #infinity.imap4.client.password_property .doc-property}

Type: `string`

Gets and sets the password for authorization.

---

### port {: #infinity.imap4.client.port_property .doc-property}

Type: `number`

Gets and sets the communication port of the IMAP4 server. Default: `143`.

---

### timeout {: #infinity.imap4.client.timeout_property .doc-property}

Type: `number`

Gets and sets the timeout in milliseconds, used both for connecting and for reading server responses. Default: `5000`.

---

### useLegacyServerConnect {: #infinity.imap4.client.useLegacyServerConnect_property .doc-property}

Type: `boolean`

Allows deprecated, unsafe ssl connections. This should be avoided and the server's ssl version should be fixed, instead. If that is not possible, then this option can be used to let the IMAP4 client establish a connection nonetheless. Default: `false`.

---

### username {: #infinity.imap4.client.username_property .doc-property}

Type: `string`

Gets and sets the username for authorization.

---

### verifyServerCertificate {: #infinity.imap4.client.verifyServerCertificate_property .doc-property}

Type: `boolean`

This option will turn on ssl certificate validation, which will result in a connection error if the server's ssl certificate is not valid (e.g. self-signed). Default: `false`.

---

**Methods**

---

### constructor() {: #infinity.imap4.client.constructor_function .doc-function}

Lets you create an INFINITY.JS IMAP4 client object instance. Doesn't accept parameters.

Signature:
```typescript
constructor()
```

Example:

```typescript
infinity.loadModule('infinity.imap4');
let myClient = new infinity.imap4.client();
```

---

### closeMailbox() {: #infinity.imap4.client.closeMailbox_function .doc-function}

Closes the currently selected mailbox. According to the IMAP4 protocol, all messages that have been marked as deleted in the mailbox are permanently removed (expunged) when the mailbox is closed.

Signature:
```typescript
closeMailbox(): boolean
```

Return type: `boolean`

Example:

```typescript
myClient.closeMailbox();
```

---

### connect() {: #infinity.imap4.client.connect_function .doc-function}

Connects to the IMAP4 server and logs in. The initial [properties](#infinity.imap4.client.authMode_property) should be set by the time connect() is called.

Signature:
```typescript
connect(): void
```

Example:

```typescript
myClient.connect();
```

---

### copy() {: #infinity.imap4.client.copy_function .doc-function}

Copies a message from the currently selected mailbox to another mailbox.

Signature:
```typescript
copy( msgNum: number, mailbox: string ): boolean
```

Parameters:

- msgNum: `number`
  >The number of the message to copy.

- mailbox: `string`
  >The name of the destination mailbox.


Return type: `boolean`

Example:

```typescript
myClient.copy(1, 'Archive');
```

---

### count() {: #infinity.imap4.client.count_function .doc-function}

Returns the number of messages in the currently selected mailbox. You need to [`selectMailbox()`](#infinity.imap4.client.selectMailbox_function) first.

Signature:
```typescript
count(): number
```

Return type: `number`

Example:

```typescript
let messageCount = myClient.count();
```

---

### createMailbox() {: #infinity.imap4.client.createMailbox_function .doc-function}

Creates a new mailbox (folder) with the specified name on the server.

Signature:
```typescript
createMailbox( name: string ): boolean
```

Parameters:

- name: `string`
  >The name of the mailbox to create.


Return type: `boolean`

Example:

```typescript
myClient.createMailbox('Archive');
```

---

### delete() {: #infinity.imap4.client.delete_function .doc-function}

Marks one or more messages in the currently selected mailbox for deletion (by setting the `\Deleted` flag). The messages are not removed until the mailbox is expunged with [`expunge()`](#infinity.imap4.client.expunge_function) or closed with [`closeMailbox()`](#infinity.imap4.client.closeMailbox_function).

Signature:
```typescript
delete( msgNum: number ): boolean
delete( msgNums: Array<number> ): boolean
```

Parameters:

- msgNum: `number` or `Array<number>`
  >The number of the message to mark for deletion, or an array of message numbers.


Return type: `boolean`

Example:

```typescript
myClient.delete(1);
myClient.delete([1, 2, 3]);
```

---

### deleteMailbox() {: #infinity.imap4.client.deleteMailbox_function .doc-function}

Deletes the specified mailbox (folder) from the server.

Signature:
```typescript
deleteMailbox( name: string ): boolean
```

Parameters:

- name: `string`
  >The name of the mailbox to delete.


Return type: `boolean`

Example:

```typescript
myClient.deleteMailbox('Archive');
```

---

### disconnect() {: #infinity.imap4.client.disconnect_function .doc-function}

Logs out and closes the connection; the client can `connect()` again afterwards. If a command failed in a way that leaves the connection out of step (e.g. an unexpected server response), the client resynchronizes it before the next command, or closes it if that is not possible.

Signature:
```typescript
disconnect(): void
```

Example:

```typescript
myClient.disconnect();
```

---

### examineMailbox() {: #infinity.imap4.client.examineMailbox_function .doc-function}

Opens the specified mailbox in read-only mode and returns its status as a [`infinity.imap4.mailbox`](#infinity.imap4.mailbox_interface) object. This works like [`selectMailbox()`](#infinity.imap4.client.selectMailbox_function), but does not allow changes (e.g. setting flags) to the mailbox.

Signature:
```typescript
examineMailbox( name: string ): infinity.imap4.mailbox
```

Parameters:

- name: `string`
  >The name of the mailbox to examine.


Return type: [`infinity.imap4.mailbox`](#infinity.imap4.mailbox_interface)

Example:

```typescript
let inbox = myClient.examineMailbox('INBOX');
console.debug(inbox.totalMsgs);
```

---

### expunge() {: #infinity.imap4.client.expunge_function .doc-function}

Permanently removes all messages that have been marked for deletion (with the `\Deleted` flag) from the currently selected mailbox.

Signature:
```typescript
expunge(): boolean
```

Return type: `boolean`

Example:

```typescript
myClient.delete(1);
myClient.expunge();
```

---

### flags() {: #infinity.imap4.client.flags_function .doc-function}

Returns the flags of the specified message in the currently selected (or examined) mailbox. The message is not changed, in particular it is not marked as seen.

Signature:
```typescript
flags( msgNum: number ): infinity.imap4.messageFlags
```

Parameters:

- msgNum: `number`
  >The number of the message.


Return type: [`infinity.imap4.messageFlags`](#infinity.imap4.messageFlags_interface)

Example:

```typescript
if (myClient.flags(1).seen)
  console.log('Message 1 has been read');
```

---

### free() {: #infinity.imap4.client.free_function .doc-function}

Frees the memory previously occupied by the IMAP4 client object instance.

Signature:
```typescript
free(): void
```

Example:

```typescript
myClient.free();
```

---

### listMailboxes() {: #infinity.imap4.client.listMailboxes_function .doc-function}

Returns a [`infinity.imap4.mailboxArray`](#infinity.imap4.mailboxArray_interface) with the names of all mailboxes (folders) in the account.

Signature:
```typescript
listMailboxes(): infinity.imap4.mailboxArray
```

Return type: [`infinity.imap4.mailboxArray`](#infinity.imap4.mailboxArray_interface)

Example:

```typescript
let mailboxes = myClient.listMailboxes();
console.debug(mailboxes[0]);
```

---

### mailboxSeparator() {: #infinity.imap4.client.mailboxSeparator_function .doc-function}

Returns the character the server uses to separate the levels of the mailbox hierarchy (e.g. `.` in `INBOX.Archive` or `/`), as reported with the last [`listMailboxes()`](#infinity.imap4.client.listMailboxes_function). Returns an empty string if the server reported no hierarchy. Before the first [`listMailboxes()`](#infinity.imap4.client.listMailboxes_function), `/` is returned, so call it after listing the mailboxes.

Signature:
```typescript
mailboxSeparator(): string
```

Return type: `string`

Example:

```typescript
let names = myClient.listMailboxes();
let separator = myClient.mailboxSeparator();
```

---

### renameMailbox() {: #infinity.imap4.client.renameMailbox_function .doc-function}

Renames a mailbox (folder) on the server.

Signature:
```typescript
renameMailbox( oldName: string, newName: string ): boolean
```

Parameters:

- oldName: `string`
  >The current name of the mailbox.

- newName: `string`
  >The new name of the mailbox.


Return type: `boolean`

Example:

```typescript
myClient.renameMailbox('Archive', 'Archive 2024');
```

---

### retrieve() {: #infinity.imap4.client.retrieve_function .doc-function}

Retrieves a raw (undecoded) message from the currently selected mailbox and marks it as read (sets the `\Seen` flag). Without a filename the message is returned as a string, otherwise it is written to the file and nothing is returned. The message is returned as stored on the server: the file gets exactly the bytes the server sent (before 3.27, 8-bit text such as UTF-8 with `Content-Transfer-Encoding: 8bit` was re-encoded as ISO-8859-1 and line breaks were changed to CRLF; before 3.11 the message was in SMTP transfer form: lines starting with `.` doubled and an additional final line `.`). The returned string is the message decoded as UTF-8 if it is valid UTF-8, otherwise as Windows-1252; it ends at the first NUL byte. Use a file for binary content or to keep the message byte for byte (e.g. for DKIM checks).

Signature:
```typescript
retrieve( msgNum: number ): string
retrieve( msgNum: number, filename: string ): void
```

Parameters:

- msgNum: `number`
  >The number of the message to retrieve.

- filename: `string`, optional
  >If a filename is specified, then the message will be saved to that file. The filename can be relative (location relative to the folder with the used INFINITY.JS executable file) or an absolute path.


Return type: `string` or `void`

Example:

```typescript
let messageText = myClient.retrieve(1);
myClient.retrieve(1, 'message.eml');
```

---

### retrievePeek() {: #infinity.imap4.client.retrievePeek_function .doc-function}

Retrieves a raw (undecoded) message from the currently selected mailbox without marking it as read (leaves the `\Seen` flag unchanged). Without a filename the message is returned as a string, otherwise it is written to the file and nothing is returned. Like [`retrieve()`](#infinity.imap4.client.retrieve_function), the message is returned as stored on the server.

Signature:
```typescript
retrievePeek( msgNum: number ): string
retrievePeek( msgNum: number, filename: string ): void
```

Parameters:

- msgNum: `number`
  >The number of the message to retrieve.

- filename: `string`, optional
  >If a filename is specified, then the message will be saved to that file. The filename can be relative (location relative to the folder with the used INFINITY.JS executable file) or an absolute path.


Return type: `string` or `void`

Example:

```typescript
let messageText = myClient.retrievePeek(1);
```

---

### retrieveText() {: #infinity.imap4.client.retrieveText_function .doc-function}

Retrieves only the body of the specified message (everything after the header, IMAP `BODY[TEXT]`) from the currently selected mailbox. The body is returned as sent by the server, i.e. for multipart messages including all MIME parts and boundaries, without transfer decoding. Like [`retrieve()`](#infinity.imap4.client.retrieve_function), this marks the message as read (sets the `\Seen` flag).

Signature:
```typescript
retrieveText( msgNum: number ): string
```

Parameters:

- msgNum: `number`
  >The number of the message whose text body to retrieve.


Return type: `string`

Example:

```typescript
let text = myClient.retrieveText(1);
```

---

### search() {: #infinity.imap4.client.search_function .doc-function}

Searches the currently selected (or examined) mailbox and returns the numbers of the matching messages. All given criteria must match; without criteria all messages are returned. `since` and `before` compare the date the server received the message (day precision).

Signature:
```typescript
search( criteria?: infinity.imap4.searchCriteria ): Array<number>
```

Parameters:

- criteria: [`infinity.imap4.searchCriteria`](#infinity.imap4.searchCriteria_interface)
  >Optional, the search criteria.


Return type: `Array<number>`

Example:

```typescript
// Unread messages of the last 30 days
let numbers = myClient.search({ since: Date.now() - 30 * 24 * 3600 * 1000, seen: false });
```

---

### selectMailbox() {: #infinity.imap4.client.selectMailbox_function .doc-function}

Selects a mailbox in the account for read-write access and returns its status as a [`infinity.imap4.mailbox`](#infinity.imap4.mailbox_interface) object. Most message operations (such as [`retrieve()`](#infinity.imap4.client.retrieve_function), [`delete()`](#infinity.imap4.client.delete_function) and [`count()`](#infinity.imap4.client.count_function)) work on the currently selected mailbox.

Signature:
```typescript
selectMailbox( name: string ): infinity.imap4.mailbox
```

Parameters:

- name: `string`
  >The name of the mailbox to select (e.g. `'INBOX'`).


Return type: [`infinity.imap4.mailbox`](#infinity.imap4.mailbox_interface)

Example:

```typescript
let inbox = myClient.selectMailbox('INBOX');
console.debug(inbox.totalMsgs + ' messages, ' + inbox.unseenMsgs + ' unseen');
```

---

### size() {: #infinity.imap4.client.size_function .doc-function}

Returns the size of the specified message in bytes, or the total size of the currently selected mailbox if no message number is specified. Returns `-1` if the size cannot be determined.

Signature:
```typescript
size( msgNum?: number ): number
```

Parameters:

- msgNum: `number`, optional
  >The number of the message to examine. If unspecified, the total size of the selected mailbox is returned.


Return type: `number`

Example:

```typescript
let messageSize = myClient.size(1);
let mailboxSize = myClient.size();
```

---

### uid() {: #infinity.imap4.client.uid_function .doc-function}

Returns the unique identifier (UID) of the specified message in the currently selected mailbox.

Signature:
```typescript
uid( msgNum: number ): string
```

Parameters:

- msgNum: `number`
  >The number of the message.


Return type: `string`

Example:

```typescript
let messageUid = myClient.uid(1);
```

---

### uidSearch() {: #infinity.imap4.client.uidSearch_function .doc-function}

Like [`search()`](#infinity.imap4.client.search_function), but returns the unique identifiers (UIDs) of the matching messages. UIDs stay the same as long as the `uidValidity` of the mailbox does not change, so they can be used to remember which messages were processed already.

Signature:
```typescript
uidSearch( criteria?: infinity.imap4.searchCriteria ): Array<string>
```

Parameters:

- criteria: [`infinity.imap4.searchCriteria`](#infinity.imap4.searchCriteria_interface)
  >Optional, the search criteria.


Return type: `Array<string>`

Example:

```typescript
let allUids = myClient.uidSearch();
```

---

<div class="doc-heading">Namespaces</div>

---

## infinity.imap4.client {: #infinity.imap4.client_namespace .doc-namespace}

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Enums:</div>

- [authMode](#infinity.imap4.client.authMode_enum)
- [encryptMode](#infinity.imap4.client.encryptMode_enum)

</div>


---

<div class="doc-heading">Enums</div>

---

### infinity.imap4.client.authMode {: #infinity.imap4.client.authMode_enum .doc-enum}

Values:

- userPass: `0`
  >Authenticate using username and password.


- sasl: `1`
  >Authenticate using SASL (Simple Authentication and Security Layer). The mechanisms CRAM-SHA1, CRAM-MD5, PLAIN and LOGIN are offered in this order; the first one the server supports is used (since 3.12; before, SASL login always failed).


- xoauth2: `2`
  >Authenticate with an OAuth 2.0 access token (SASL mechanism XOAUTH2), as required by Microsoft 365 / Exchange Online / Outlook.com and Google (Gmail, Google Workspace). Set [`username`](#infinity.imap4.client.username_property) to the mailbox address and [`password`](#infinity.imap4.client.password_property) to the access token; getting and renewing the token (OAuth authorization code flow) is up to the script. Only XOAUTH2 is used, there is no fallback to other mechanisms. If the server rejects the token, the exception contains the server's answer (e.g. `Invalid credentials`), so the script can renew the token and connect again. Since 3.20.

Example:

```typescript
infinity.loadModule('infinity.imap4');
let authMode = infinity.imap4.client.authMode.userPass;
```



---

### infinity.imap4.client.encryptMode {: #infinity.imap4.client.encryptMode_enum .doc-enum}

Values:

- none: `0`
  >Unencrypted connection.


- sslTls: `1`
  >SSL/TLS encrypted connection.


Example:

```typescript
infinity.loadModule('infinity.imap4');
let encryptMode = infinity.imap4.client.encryptMode.sslTls;
```





---

<div class="doc-heading">Interfaces</div>

---

## mailbox {: #infinity.imap4.mailbox_interface .doc-interface}

An object describing the status of an IMAP4 mailbox, as returned by [`selectMailbox()`](#infinity.imap4.client.selectMailbox_function) and [`examineMailbox()`](#infinity.imap4.client.examineMailbox_function). It has the following properties:

- `name`: `string` - the name of the mailbox
- `totalMsgs`: `number` - the total number of messages in the mailbox
- `recentMsgs`: `number` - the number of messages with the `\Recent` flag set
- `unseenMsgs`: `number` - the number of messages that have not been read yet (requested with `STATUS`; before 3.11 always `0` for `selectMailbox()`/`examineMailbox()`)
- `firstUnseenMsg`: `number` - the message number of the first unseen message
- `uidNext`: `string` - the UID that will be assigned to the next message
- `uidValidity`: `string` - the UID validity value of the mailbox

---

## messageFlags {: #infinity.imap4.messageFlags_interface .doc-interface}

The flags of a message, as returned by [`flags()`](#infinity.imap4.client.flags_function):

- `seen`: `boolean` - the message has been read
- `answered`: `boolean` - the message has been answered
- `flagged`: `boolean` - the message is flagged for urgent or special attention
- `deleted`: `boolean` - the message is marked for removal by the next expunge
- `draft`: `boolean` - the message is a draft
- `recent`: `boolean` - the message arrived recently in this mailbox

---

## searchCriteria {: #infinity.imap4.searchCriteria_interface .doc-interface}

The criteria of [`search()`](#infinity.imap4.client.search_function) and [`uidSearch()`](#infinity.imap4.client.uidSearch_function); all given ones must match:

- `since`: `number` - received on or after this time (milliseconds since 1970-01-01, day precision)
- `before`: `number` - received before this time (milliseconds, day precision)
- `seen`: `boolean` - read (`true`) or unread (`false`)
- `deleted`: `boolean` - marked as deleted (`true`) or not (`false`)
- `from`, `to`, `subject`: `string` - the field contains the text
- `text`: `string` - header or body contain the text

---

## mailboxArray {: #infinity.imap4.mailboxArray_interface .doc-interface}

Extends: `Array<string>`

An array of IMAP4 mailbox (folder) names.
