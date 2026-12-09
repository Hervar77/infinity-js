# infinity.vcard

Reads and writes vCards (3.0 RFC 2426, 4.0 RFC 6350, basics of 2.1) losslessly, provides a convenient contact view and
creates cards from such a view.

Module: `infinity.vcard`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Functions:</div>

- [parse](#infinity.vcard.parse_function)
- [stringify](#infinity.vcard.stringify_function)
- [contact](#infinity.vcard.contact_function)
- [createContact](#infinity.vcard.createContact_function)
- [setProperty](#infinity.vcard.setProperty_function)
- [addProperty](#infinity.vcard.addProperty_function)
- [removeProperty](#infinity.vcard.removeProperty_function)
- [escape](#infinity.vcard.escape_function)
- [unescape](#infinity.vcard.unescape_function)

</div>


Example:

```typescript
infinity.loadModule('infinity.vcard');

// a .vcf file may contain several cards
let cards = infinity.vcard.parse(vcfText);

for (let card of cards) {
  let c = infinity.vcard.contact(card);
  console.writeLn(c.name + ' <' + (c.emails.length ? c.emails[0].value : '') + '>');
}

let text = infinity.vcard.createContact({ firstname: 'Anna', lastname: 'Müller', emails: ['anna@example.com'] });
```

---

<div class="doc-heading">Raw structure</div>

---

`parse()` returns the cards in the raw structure of [infinity.ical](infinity.ical.md) (same rules for names, groups,
parameters, values, character sets and round trip), plus the version:

```typescript
{
  name: 'VCARD', version: '3.0',
  properties: [
    { name: 'VERSION', params: {}, value: '3.0' },
    { name: 'N', params: {}, value: 'Müller;Anna;;Dr.;' },
    { name: 'EMAIL', group: 'item1', params: { TYPE: ['INTERNET', 'pref'] }, value: 'anna@example.com' },
    { name: 'X-ABLABEL', group: 'item1', params: {}, value: '_$!<Other>!$_' }
  ]
}
```

- Values keep their escapes and structure (`N`, `ADR`, `ORG` are separated by `;`); [contact()](#infinity.vcard.contact_function)
  resolves them.
- vCard 2.1: quoted-printable values (also with soft line breaks) are decoded with the `CHARSET` parameter (UTF-8 or
  Windows-1252/ISO-8859-x, otherwise detected); parameters without name (`TEL;WORK;VOICE`) become `TYPE` values,
  `QUOTED-PRINTABLE`/`BASE64` become `ENCODING`. `stringify()` encodes quoted-printable values again (with soft line
  breaks instead of folding).
- A quoted list of types (`TYPE="work,voice"`, vCard 4.0) is split into single values.
- Nested cards (2.1 AGENT) are kept in `components`.

---

<div class="doc-heading">Functions</div>

---

## parse() {: #infinity.vcard.parse_function .doc-function}

Parses vCard text into an array of cards (an empty array if the text contains no card).

Signature:
```
parse( text: string ): Array<infinity.vcard.card>
```

Parameters:

- text: `string`
  >The vCard text. A text whose characters are all below U+0100 (e.g. read as bytes) is decoded as UTF-8 if valid,
  >otherwise as Windows-1252.

Return type: `Array<infinity.vcard.card>`

Example:

```typescript
infinity.loadModule('infinity.vcard');
let cards = infinity.vcard.parse(infinity.file.readString('contacts.vcf'));
```

---

## stringify() {: #infinity.vcard.stringify_function .doc-function}

Writes one card or an array of cards as vCard text (CRLF, lines folded at 75 octets).

Signature:
```
stringify( card: infinity.vcard.card | Array<infinity.vcard.card> ): string
```

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.vcard');
let text = infinity.vcard.stringify(cards);
```

---

## contact() {: #infinity.vcard.contact_function .doc-function}

Returns a convenient view of a card. The card is not changed.

Signature:
```
contact( card: infinity.vcard.card | string ): infinity.vcard.contact
```

Parameters:

- card: `infinity.vcard.card | string`
  >A card of `parse()`, or vCard text (the first card is used).

Return type: `infinity.vcard.contact`

Contact object:

| Property | Description |
|---|---|
| `version`, `uid` | VERSION and UID |
| `name` | FN; built from the name parts or the organization if missing |
| `lastname`, `firstname`, `middlename`, `prefix`, `suffix` | Parts of N |
| `nickname`, `title`, `role`, `note` | NICKNAME, TITLE, ROLE, NOTE (unescaped) |
| `organization`, `department` | ORG (first part, further parts joined with `, `) |
| `kind` | KIND (4.0, e.g. `'individual'`, `'org'`), Apple's `X-ADDRESSBOOKSERVER-KIND`, or `'org'` for `X-ABShowAs:COMPANY` |
| `emails`, `phones`, `urls` | `[{ value, types, preferred, label }]`: `types` in lower case without `pref`; `preferred` from `TYPE=pref` (2.1/3.0) or `PREF` (4.0); `label` from Apple's `X-ABLabel` of the same group; `tel:`/`mailto:` prefixes are removed |
| `addresses` | `[{ types, preferred, label, poBox, extended, street, city, region, postalCode, country }]`, `label` from the LABEL parameter (4.0) or X-ABLabel |
| `birthday`, `anniversary` | `'YYYY-MM-DD'`, or `'--MM-DD'` without year (also Apple's `X-APPLE-OMIT-YEAR`); other texts unchanged |
| `photo` | `{ mediaType, data }` for embedded images (base64: 3.0 `ENCODING=b`, 2.1 `BASE64`, 4.0 `data:` URI), `{ mediaType, url }` for links, `null` if none |
| `categories` | Array of texts |
| `rev` | `Date` of REV or `null` |

Example:

```typescript
infinity.loadModule('infinity.vcard');
let c = infinity.vcard.contact(cards[0]);
console.writeLn(c.lastname + ', ' + c.firstname + ' ' + c.phones.map(p => p.value).join(' / '));
```

---

## createContact() {: #infinity.vcard.createContact_function .doc-function}

Creates a vCard text from a contact view. A UID is generated if missing; PRODID is
`-//INFINITY.JS//INFINITY <version>//EN`.

Signature:
```
createContact( contact: infinity.vcard.contactData, version?: string ): string
```

Parameters:

- contact: `infinity.vcard.contactData`
  >The properties of `contact()`. `emails`, `phones` and `urls` may contain plain texts, `types` may be a text,
  >`categories` an array or a text, `rev` a `Date`. A `label` of an e-mail, phone or URL is written like Apple
  >(`itemN.` group with `X-ABLabel`); the label of an address as LABEL parameter (4.0 only).

- version: `string`, optional
  >`'3.0'` (default; understood by all address books, required by iCloud) or `'4.0'`. 3.0 writes `TYPE=WORK,PREF`,
  >`PHOTO;ENCODING=b;TYPE=JPEG` and birthdays without year as `1604-MM-DD` with `X-APPLE-OMIT-YEAR=1604`; 4.0 writes
  >`TYPE=work;PREF=1`, `data:` URIs and `--MMDD`.

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.vcard');
let text = infinity.vcard.createContact({
  firstname: 'Max', lastname: 'Mustermann', organization: 'Muster AG',
  emails: [{ value: 'max@muster.example', types: ['work'], preferred: true }],
  phones: ['+49 30 123'], birthday: '--12-24'
}, '3.0');
```

---

## setProperty() {: #infinity.vcard.setProperty_function .doc-function}

Sets a property of a card like [infinity.ical.setProperty()](infinity.ical.md#infinity.ical.setProperty_function).
For structured properties (`N`, `ADR`, `ORG`, `GENDER`, `CLIENTPIDMAP`) an array is joined with `;` (each part escaped,
nested arrays with `,`); a text is written unchanged. Text values of other properties are escaped.

Signature:
```
setProperty( card: infinity.vcard.card, name: string, value: any, params?: infinity.ical.paramValues ): any
```

Return type: `any` – the new property object, or the number of removed properties if `value` is `null`/`undefined`.

Example:

```typescript
infinity.loadModule('infinity.vcard');
infinity.vcard.setProperty(card, 'N', ['Müller', 'Anna', '', 'Dr.', '']);
infinity.vcard.setProperty(card, 'NOTE', 'Call back; tomorrow');
let text = infinity.vcard.stringify(card);
```

---

## addProperty() {: #infinity.vcard.addProperty_function .doc-function}

Appends a property to a card (e.g. a further EMAIL or TEL).

Signature:
```
addProperty( card: infinity.vcard.card, name: string, value: any, params?: infinity.ical.paramValues ): infinity.ical.property
```

Return type: `infinity.ical.property`

Example:

```typescript
infinity.loadModule('infinity.vcard');
infinity.vcard.addProperty(card, 'EMAIL', 'anna@example.org', { TYPE: ['HOME'] });
```

---

## removeProperty() {: #infinity.vcard.removeProperty_function .doc-function}

Removes all properties with this name from a card.

Signature:
```
removeProperty( card: infinity.vcard.card, name: string ): number
```

Return type: `number` – the number of removed properties.

Example:

```typescript
infinity.loadModule('infinity.vcard');
infinity.vcard.removeProperty(card, 'PHOTO');
```

---

## escape() {: #infinity.vcard.escape_function .doc-function}

Escapes a text for a TEXT value (`\` `;` `,` and line breaks), as [infinity.ical.escape()](infinity.ical.md#infinity.ical.escape_function).

Signature:
```
escape( text: string ): string
```

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.vcard');
let value = infinity.vcard.escape('Weiß & Söhne; Berlin');
```

---

## unescape() {: #infinity.vcard.unescape_function .doc-function}

Resolves the escapes of a TEXT value, as [infinity.ical.unescape()](infinity.ical.md#infinity.ical.unescape_function).

Signature:
```
unescape( text: string ): string
```

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.vcard');
let note = infinity.vcard.unescape(card.properties[5].value);
```
