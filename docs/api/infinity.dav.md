# infinity.dav

Module: `infinity.dav`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Classes:</div>

- [client](#infinity.dav.client_class)

<div class="doc-toc-heading">Interfaces:</div>

- [account](#infinity.dav.account_interface)
- [addressBookInfo](#infinity.dav.addressBookInfo_interface)
- [calendarInfo](#infinity.dav.calendarInfo_interface)
- [collectionOptions](#infinity.dav.collectionOptions_interface)
- [item](#infinity.dav.item_interface)
- [itemArray](#infinity.dav.itemArray_interface)
- [syncResult](#infinity.dav.syncResult_interface)

</div>

The `infinity.dav` namespace contains a [client](#infinity.dav.client_class) for CalDAV (calendars, RFC 4791) and CardDAV (address books, RFC 6352) servers such as Apple iCloud, Google, Nextcloud, Fastmail or Mailbox.org. The runtime handles the protocol (discovery, XML, redirects, ETags, sync tokens); calendar and address book data is returned as text and parsed with [`infinity.ical`](infinity.ical.md) and [`infinity.vcard`](infinity.vcard.md). Available since 3.29.

---

<div class="doc-heading">Classes</div>

---

## client {: #infinity.dav.client_class .doc-class}

<div class="doc-toc" markdown="1">

**Properties:**

- [bearerToken](#infinity.dav.client.bearerToken_property)
- [password](#infinity.dav.client.password_property)
- [timeout](#infinity.dav.client.timeout_property)
- [userAgent](#infinity.dav.client.userAgent_property)
- [userName](#infinity.dav.client.userName_property)
- [verifyServerCertificate](#infinity.dav.client.verifyServerCertificate_property)

**Methods:**

- [constructor()](#infinity.dav.client.constructor_function)
- [addressBooks()](#infinity.dav.client.addressBooks_function)
- [calendars()](#infinity.dav.client.calendars_function)
- [createAddressBook()](#infinity.dav.client.createAddressBook_function)
- [createCalendar()](#infinity.dav.client.createCalendar_function)
- [discover()](#infinity.dav.client.discover_function)
- [events()](#infinity.dav.client.events_function)
- [free()](#infinity.dav.client.free_function)
- [get()](#infinity.dav.client.get_function)
- [items()](#infinity.dav.client.items_function)
- [put()](#infinity.dav.client.put_function)
- [remove()](#infinity.dav.client.remove_function)
- [removeCollection()](#infinity.dav.client.removeCollection_function)
- [sync()](#infinity.dav.client.sync_function)

</div>

The `infinity.dav.client` reads and writes calendars and address books of a CalDAV/CardDAV account. All methods are synchronous (they block the calling thread); load several calendars in parallel with [threads](infinity.thread.md).

Authentication is either Basic ([`userName`](#infinity.dav.client.userName_property) and [`password`](#infinity.dav.client.password_property), e.g. an app-specific password for iCloud) or an OAuth 2.0 access token in [`bearerToken`](#infinity.dav.client.bearerToken_property) (Google). The app gets and renews the token itself, like for XOAUTH2 with the mail modules.

Errors are thrown as catchable exceptions. Protocol errors have fixed messages with the HTTP status, so the app can react to them:

| Message | Meaning |
|---|---|
| `Authentication failed (401)` | wrong (app-specific) password or expired token |
| `Precondition failed (412)` | the ETag does not match: the item was changed in the meantime – load it again and resolve the conflict |
| `Not found (404)` | the item or collection does not exist |
| `Forbidden (403)` | e.g. a read-only calendar |
| `Method not allowed (405)` | e.g. `createCalendar()` on Google, or the collection exists already |
| `Insufficient storage (507)` | quota exceeded |

Other HTTP errors use the reason phrase of the server, e.g. `Internal Server Error (500)`. An invalid sync token is not an error: [`sync()`](#infinity.dav.client.sync_function) then returns `full: true`.

Redirects are followed for every method (e.g. from `caldav.icloud.com` to the partition host). The credentials are only sent to the host of the URL passed to the method, to hosts of the same domain (`p42-caldav.icloud.com` and `contacts.icloud.com` for `icloud.com`), to the hosts of the same provider (Google: `google.com`, `googleapis.com`, `googleusercontent.com`; Apple: `icloud.com`, `me.com`, `mac.com`) and never from `https` to `http`. A redirect to any other host is followed without credentials.

Example:

```typescript
infinity.loadModule('infinity.dav');
infinity.loadModule('infinity.ical');

let dav = new infinity.dav.client();

try {
  dav.userName = 'someone@icloud.com';
  dav.password = 'abcd-efgh-ijkl-mnop';   // app-specific password

  let account = dav.discover('icloud.com');
  let calendars = dav.calendars(account.calendarHome);

  for (let calendar of calendars) {
    let items = dav.events(calendar.url, new Date(2026, 11, 1), new Date(2027, 0, 1));

    for (let item of items) {
      if (item.calendar)
        console.debug(infinity.ical.events(item.calendar));
    }
  }
} finally {
  dav.free();
}
```

---

**Properties**

---

### bearerToken {: #infinity.dav.client.bearerToken_property .doc-property}

Type: `string`

Gets and sets an OAuth 2.0 access token, sent as `Authorization: Bearer <token>`. Takes precedence over [`userName`](#infinity.dav.client.userName_property) and [`password`](#infinity.dav.client.password_property). Required for Google. Default: `''`.

---

### password {: #infinity.dav.client.password_property .doc-property}

Type: `string`

Gets and sets the password for Basic authentication (iCloud: an app-specific password). Default: `''`.

---

### timeout {: #infinity.dav.client.timeout_property .doc-property}

Type: `number`

Gets and sets the timeout in **seconds** for connecting and for reading a response. Default: `30`.

---

### userAgent {: #infinity.dav.client.userAgent_property .doc-property}

Type: `string`

Gets and sets the `User-Agent` header. Default: `INFINITY.JS/<version>`.

---

### userName {: #infinity.dav.client.userName_property .doc-property}

Type: `string`

Gets and sets the user name for Basic authentication. Without user name, password and bearer token no `Authorization` header is sent. Default: `''`.

---

### verifyServerCertificate {: #infinity.dav.client.verifyServerCertificate_property .doc-property}

Type: `boolean`

Checks the TLS certificate of the server (on Windows with the Windows certificate store as fallback, like [`infinity.http.client`](infinity.http.md)). Default: `true`. The client uses TLS 1.2 or 1.3.

---

**Methods**

---

### constructor() {: #infinity.dav.client.constructor_function .doc-function}

Creates a CalDAV/CardDAV client. Doesn't accept parameters.

Signature:
```typescript
constructor()
```

---

### addressBooks() {: #infinity.dav.client.addressBooks_function .doc-function}

Lists the address books of an address book home (PROPFIND, depth 1). Other collections are left out.

Signature:
```typescript
addressBooks( addressBookHome: string ): Array<infinity.dav.addressBookInfo>
```

Parameters:

- addressBookHome: `string`
  >The `addressBookHome` of [`discover()`](#infinity.dav.client.discover_function).

Return type: Array<[`infinity.dav.addressBookInfo`](#infinity.dav.addressBookInfo_interface)>

---

### calendars() {: #infinity.dav.client.calendars_function .doc-function}

Lists the calendars of a calendar home (PROPFIND, depth 1). Other collections (inbox, outbox, notifications) are left out.

Signature:
```typescript
calendars( calendarHome: string ): Array<infinity.dav.calendarInfo>
```

Parameters:

- calendarHome: `string`
  >The `calendarHome` of [`discover()`](#infinity.dav.client.discover_function).

Return type: Array<[`infinity.dav.calendarInfo`](#infinity.dav.calendarInfo_interface)>

Example:

```typescript
let calendars = dav.calendars(account.calendarHome);
// [{ url, displayName: 'Privat', color: '#FF2968', description: '', timeZone: 'Europe/Berlin',
//    components: ['VEVENT'], readOnly: false, ctag: '...', syncToken: '...' }, ...]
```

---

### createAddressBook() {: #infinity.dav.client.createAddressBook_function .doc-function}

Creates an address book (extended MKCOL, RFC 5689) and returns its URL. `name` is the last path segment (URL-encoded by the client).

Signature:
```typescript
createAddressBook( addressBookHome: string, name: string, options?: infinity.dav.collectionOptions ): string
```

Parameters:

- addressBookHome: `string`
  >The address book home.
- name: `string`
  >Name of the new collection in the URL.
- options: [`infinity.dav.collectionOptions`](#infinity.dav.collectionOptions_interface)
  >Optional `displayName` and `description`.

Return type: `string`

---

### createCalendar() {: #infinity.dav.client.createCalendar_function .doc-function}

Creates a calendar (MKCALENDAR) and returns its URL. Not supported by Google (`Method not allowed (405)`).

Signature:
```typescript
createCalendar( calendarHome: string, name: string, options?: infinity.dav.collectionOptions ): string
```

Parameters:

- calendarHome: `string`
  >The calendar home.
- name: `string`
  >Name of the new collection in the URL.
- options: [`infinity.dav.collectionOptions`](#infinity.dav.collectionOptions_interface)
  >Optional `displayName`, `color` (`#RRGGBB`), `description` and `components` (default `['VEVENT']`; iCloud does not allow events and tasks in one calendar).

Return type: `string`

Example:

```typescript
let url = dav.createCalendar(account.calendarHome, 'speedDesk', { displayName: 'speedDesk', color: '#3366FF' });
```

---

### discover() {: #infinity.dav.client.discover_function .doc-function}

Finds the principal, the calendar home and the address book home of the account. Accepts a host name (`cloud.example.com`, `https` is added), a URL or a `.well-known` URL. The client tries `/.well-known/caldav` and `/.well-known/carddav` (RFC 6764), follows redirects and reads `current-user-principal`, `calendar-home-set`, `addressbook-home-set`, `displayname` and `calendar-user-address-set`. CardDAV may live on another host (iCloud: `contacts.icloud.com`): if the CalDAV principal has no address book home, the client discovers `/.well-known/carddav` of the same base separately.

The host names `icloud.com`, `me.com`, `mac.com` and `caldav.icloud.com` start at `https://caldav.icloud.com/` and `https://contacts.icloud.com/`; `google.com`, `gmail.com`, `calendar.google.com` and `apidata.googleusercontent.com` at `https://apidata.googleusercontent.com/caldav/v2/` and `https://www.googleapis.com/.well-known/carddav`.

Signature:
```typescript
discover( url: string ): infinity.dav.account
```

Parameters:

- url: `string`
  >Host name or URL of the server.

Return type: [`infinity.dav.account`](#infinity.dav.account_interface)

Example:

```typescript
let account = dav.discover('https://cloud.example.com/');
// { principal: 'https://cloud.example.com/remote.php/dav/principals/users/tobi/',
//   calendarHome: 'https://cloud.example.com/remote.php/dav/calendars/tobi/',
//   addressBookHome: 'https://cloud.example.com/remote.php/dav/addressbooks/users/tobi/',
//   displayName: 'Tobias', email: 'tobi@example.com' }
```

---

### events() {: #infinity.dav.client.events_function .doc-function}

Reads the events of a time range (calendar-query with time-range; the server filters). Recurring events are returned as master with RRULE; with `expand: true` the server resolves them into single occurrences, as far as it can.

Signature:
```typescript
events( calendarUrl: string, from?: Date | number | null, to?: Date | number | null, options?: {expand?: boolean, component?: string} ): infinity.dav.itemArray
```

Parameters:

- calendarUrl: `string`
  >URL of the calendar.
- from: `Date | number | null`
  >Start of the range (a `Date` or milliseconds since 1970); `null`/omitted: open.
- to: `Date | number | null`
  >End of the range; `null`/omitted: open.
- options: `{expand?: boolean, component?: string}`
  >`expand`: let the server expand recurrences (needs `from` and `to`); `component`: `VEVENT` (default) or e.g. `VTODO`.

Return type: [`infinity.dav.itemArray`](#infinity.dav.itemArray_interface)

Example:

```typescript
let items = dav.events(calendar.url, new Date(2026, 11, 1), new Date(2027, 0, 1), { expand: false });
// [{ url, etag, data: 'BEGIN:VCALENDAR...', calendar: {...} }, ...]
```

---

### free() {: #infinity.dav.client.free_function .doc-function}

Closes the connection and releases the client. Every later call throws `Client already freed`.

Signature:
```typescript
free(): void
```

---

### get() {: #infinity.dav.client.get_function .doc-function}

Reads selected items (calendar-multiget / addressbook-multiget, in requests of 100 items). Items that no longer exist are left out. Servers without multiget are read with one GET per item.

Signature:
```typescript
get( collectionUrl: string, urls: Array<string | {url: string}> ): infinity.dav.itemArray
```

Parameters:

- collectionUrl: `string`
  >URL of the calendar or address book.
- urls: `Array<string | {url: string}>`
  >Item URLs (absolute, or paths), or objects with an `url` property such as `changed` of [`sync()`](#infinity.dav.client.sync_function).

Return type: [`infinity.dav.itemArray`](#infinity.dav.itemArray_interface)

Example:

```typescript
let r = dav.sync(calendar.url, stored.syncToken);
let items = dav.get(calendar.url, r.changed);
```

---

### items() {: #infinity.dav.client.items_function .doc-function}

Reads all items of a calendar or address book (calendar-query / addressbook-query without filter). Servers that do not support the query are read with a PROPFIND listing and multiget.

Signature:
```typescript
items( collectionUrl: string ): infinity.dav.itemArray
```

Parameters:

- collectionUrl: `string`
  >URL of the calendar or address book.

Return type: [`infinity.dav.itemArray`](#infinity.dav.itemArray_interface)

---

### put() {: #infinity.dav.client.put_function .doc-function}

Creates or changes an item and returns its URL and new ETag. Without `etag` the item must not exist yet (`If-None-Match: *`), with `etag` it must be unchanged (`If-Match`), otherwise `Precondition failed (412)` is thrown. `null` writes without precondition. The ETag is `''` if the server does not return one (e.g. because it changed the data): read the item with [`get()`](#infinity.dav.client.get_function) if needed. The content type follows the extension (`.ics`, `.vcf`) or the data (`BEGIN:VCARD`).

Signature:
```typescript
put( collectionUrl: string, name: string, data: string, etag?: string | null ): {url: string, etag: string}
```

Parameters:

- collectionUrl: `string`
  >URL of the calendar or address book.
- name: `string`
  >File name of the item (e.g. `uid-123.ics`, URL-encoded by the client), or the full item URL.
- data: `string`
  >iCalendar or vCard text.
- etag: `string | null`
  >ETag of the version to replace.

Return type: `{url: string, etag: string}`

Example:

```typescript
let res = dav.put(calendar.url, 'uid-123.ics', icalText);           // new
res = dav.put(calendar.url, 'uid-123.ics', changedText, res.etag);  // change
```

---

### remove() {: #infinity.dav.client.remove_function .doc-function}

Deletes an item; with `etag` only if it is unchanged (`If-Match`).

Signature:
```typescript
remove( url: string, etag?: string ): void
```

Parameters:

- url: `string`
  >URL of the item.
- etag: `string`
  >Optional ETag of the expected version.

---

### removeCollection() {: #infinity.dav.client.removeCollection_function .doc-function}

Deletes a calendar or address book with all its items.

Signature:
```typescript
removeCollection( url: string ): void
```

Parameters:

- url: `string`
  >URL of the collection.

---

### sync() {: #infinity.dav.client.sync_function .doc-function}

Returns the changes since the last sync (WebDAV sync-collection, RFC 6578): `changed` contains URL and ETag only, read the contents with [`get()`](#infinity.dav.client.get_function). Truncated results (status 507) are continued automatically. With token `''`, when the server rejects the token (expired) or does not support sync-collection, `full` is `true` and `changed` lists all items (via a PROPFIND listing as fallback): items that are not listed were removed.

Signature:
```typescript
sync( collectionUrl: string, token?: string ): infinity.dav.syncResult
```

Parameters:

- collectionUrl: `string`
  >URL of the calendar or address book.
- token: `string`
  >The `token` of the previous sync, `''` for the first sync.

Return type: [`infinity.dav.syncResult`](#infinity.dav.syncResult_interface)

Example:

```typescript
let r = dav.sync(calendar.url, stored.syncToken);
for (let i = 0; i < r.changed.length; i += 100) {
  for (let item of dav.get(calendar.url, r.changed.slice(i, i + 100)))
    upsertLocal(item.url, item.etag, item.calendar);
}
for (let url of r.removed)
  deleteLocal(url);
stored.syncToken = r.token;
```

---

<div class="doc-heading">Interfaces</div>

---

## account {: #infinity.dav.account_interface .doc-interface}

Result of [`discover()`](#infinity.dav.client.discover_function): `{principal: string, calendarHome: string, addressBookHome: string, displayName: string, email: string}`. A home is `''` if the account does not offer the service; `email` is the first `mailto:` address of the principal.

---

## addressBookInfo {: #infinity.dav.addressBookInfo_interface .doc-interface}

`{url: string, displayName: string, description: string, readOnly: boolean, ctag: string, syncToken: string}`

`readOnly` is `true` if the server reports privileges without a write privilege.

---

## calendarInfo {: #infinity.dav.calendarInfo_interface .doc-interface}

`{url: string, displayName: string, color: string, description: string, timeZone: string, components: string[], readOnly: boolean, ctag: string, syncToken: string}`

`color` is `#RRGGBB` (the alpha part of iCloud's `#RRGGBBAA` is removed), `timeZone` the IANA id of the calendar time zone, `components` the supported component types (empty if the server does not report them).

---

## collectionOptions {: #infinity.dav.collectionOptions_interface .doc-interface}

`{displayName?: string, color?: string, description?: string, components?: string[]}` – `color` and `components` only for calendars.

---

## item {: #infinity.dav.item_interface .doc-interface}

`{url: string, etag: string, data: string, calendar?: object | null, card?: object | null, parseError?: string}`

`data` is the iCalendar or vCard text as sent by the server. Calendar items carry `calendar` (the structure of `infinity.ical.parse()`), address book items `card` (the first vCard of `infinity.vcard.parse()`). If the data cannot be parsed, `calendar`/`card` is `null` and `parseError` holds the message – one bad item never fails the whole call. ETags are always returned with quotes.

---

## itemArray {: #infinity.dav.itemArray_interface .doc-interface}

Extends: `Array<infinity.dav.item>`

---

## syncResult {: #infinity.dav.syncResult_interface .doc-interface}

`{token: string, full: boolean, changed: Array<{url: string, etag: string}>, removed: string[]}` – see [`sync()`](#infinity.dav.client.sync_function).
