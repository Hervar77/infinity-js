# infinity.ical

Reads and writes iCalendar data (RFC 5545) losslessly, provides a convenient view of the events and expands recurring
events (RRULE, RDATE, EXDATE, RECURRENCE-ID) with correct time zones and daylight saving time.

Module: `infinity.ical`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Functions:</div>

- [parse](#infinity.ical.parse_function)
- [stringify](#infinity.ical.stringify_function)
- [events](#infinity.ical.events_function)
- [expand](#infinity.ical.expand_function)
- [createEvent](#infinity.ical.createEvent_function)
- [setProperty](#infinity.ical.setProperty_function)
- [addProperty](#infinity.ical.addProperty_function)
- [removeProperty](#infinity.ical.removeProperty_function)
- [escape](#infinity.ical.escape_function)
- [unescape](#infinity.ical.unescape_function)

</div>


Example:

```typescript
infinity.loadModule('infinity.ical');

let cal = infinity.ical.parse(icsText);

// convenient view of the events (the raw structure stays unchanged)
for (let ev of infinity.ical.events(cal))
  console.writeLn(ev.summary + ': ' + ev.start.toISOString() + ' (' + ev.timeZone + ')');

// all instances of December, recurring events expanded
let occurrences = infinity.ical.expand(cal, new Date(2026, 11, 1), new Date(2027, 0, 1));

// change an event and write the calendar back: unknown properties (Apple, Google, Outlook extensions) are kept
infinity.ical.setProperty(occurrences[0].component, 'SUMMARY', 'New title');
let text = infinity.ical.stringify(cal);
```

---

<div class="doc-heading">Raw structure</div>

---

`parse()` returns every component (VCALENDAR, VEVENT, VTODO, VTIMEZONE, VALARM, ...) as an object:

```typescript
{
  name: 'VCALENDAR',
  properties: [
    { name: 'PRODID', params: {}, value: '-//Apple Inc.//macOS 15.1//EN' },
    { name: 'X-WR-CALNAME', params: {}, value: 'Work\\, private' }
  ],
  components: [
    { name: 'VEVENT', properties: [
        { name: 'DTSTART', params: { TZID: ['Europe/Berlin'] }, value: '20261215T100000' },
        { name: 'ATTENDEE', params: { CN: ['Doe, John'], PARTSTAT: ['ACCEPTED'] }, value: 'mailto:john@example.com' }
      ], components: [] }
  ]
}
```

- `name`: component and property names in upper case. A property with a group (`item1.EMAIL`) has the group in `group`.
- `params`: parameter names in upper case, values always as arrays. Quoted values are unquoted, RFC 6868 escapes
  (`^n`, `^^`, `^'`) are resolved.
- `value`: the value as text. Line folding, the character set and (vCard 2.1) quoted-printable are resolved; the
  backslash escapes (`\\`, `\;`, `\,`, `\n`) and the structure of the value (`;` and `,` separators) are kept, so every
  value is written back unchanged. Use [unescape()](#infinity.ical.unescape_function) for a TEXT value, or the
  convenient view of [events()](#infinity.ical.events_function).
- Text with several calendars returns a container `{ name: '', properties: [], components: [<calendars>] }`.
- Character set: a text whose characters are all below U+0100 (e.g. data read as bytes) is decoded as UTF-8 if it is
  valid UTF-8, otherwise as Windows-1252. The check is made after unfolding, so UTF-8 sequences split by folding
  (Google) are decoded correctly. A byte order mark is removed.
- Lenient reading: a line without colon continues the value of the previous property (unfolded line of a broken
  producer); a missing END of a nested component is tolerated. Missing BEGIN or a wrong END throw an error.

Round trip: `stringify(parse(text))` returns the text unchanged except for these normalisations: lines are folded at 75
octets (UTF-8 safe, continuation lines start with one space), line breaks are CRLF, the output is Unicode text (no BOM,
Windows-1252 input is converted), empty lines and lines outside of components are dropped, BEGIN/END names are upper case.
Files folded the same way (Apple, Thunderbird, Nextcloud/sabre) come back byte for byte. The original spelling of a
property head (parameter order, quoting, lower case names) is kept in a hidden (not enumerable) property and written again
as long as name and parameters are unchanged.

---

<div class="doc-heading">Time zones</div>

---

A `TZID` is resolved in this order:

1. The VTIMEZONE of the calendar with this TZID (RFC 5545: authoritative); STANDARD/DAYLIGHT observances with DTSTART,
   RRULE and RDATE are evaluated for any year.
2. The IANA time zone database of the runtime (as `infinity.date`). Windows zone names of Outlook/Exchange
   (`W. Europe Standard Time`), legacy prefixes (`/mozilla.org/20050126_1/Europe/Berlin`) and the display names of
   common Windows zones (`(UTC+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna`) are recognised.
3. Unknown TZIDs are treated like floating times.

Floating times (no TZID, no `Z`) and all-day dates (`VALUE=DATE`) are interpreted in the local time of the JavaScript
engine, like `new Date(year, month, day)`: an all-day event of 2026-12-24 starts at local midnight, `getDate()` returns
24. With the option `timeZone` they are interpreted in that zone instead (`'UTC'` or an IANA name).

Local times that do not exist (daylight saving gap) use the offset before the gap (02:30 becomes 03:30 summer time),
ambiguous local times (end of daylight saving time) the first occurrence (RFC 5545 3.3.5).

---

<div class="doc-heading">Functions</div>

---

## parse() {: #infinity.ical.parse_function .doc-function}

Parses iCalendar text into the raw structure described above.

Signature:
```
parse( text: string ): infinity.ical.component
```

Parameters:

- text: `string`
  >The iCalendar text (CRLF, LF or CR line breaks). Throws an error if it contains no component or an END line does not
  >match.

Return type: `infinity.ical.component`

Example:

```typescript
infinity.loadModule('infinity.ical');
let cal = infinity.ical.parse(infinity.file.readString('calendar.ics'));
```

---

## stringify() {: #infinity.ical.stringify_function .doc-function}

Writes a raw structure as iCalendar text: CRLF, lines folded at 75 octets. Values are written as they are (raw line
breaks in a value are written as `\n`); parameter values are quoted when they contain `:`, `;` or `,`.

Signature:
```
stringify( calendar: infinity.ical.component ): string
```

Parameters:

- calendar: `infinity.ical.component`
  >The component to write (usually the VCALENDAR of `parse()`). Throws an error if it is not an object.

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.ical');
let text = infinity.ical.stringify(cal);
```

---

## events() {: #infinity.ical.events_function .doc-function}

Returns a convenient view of the VEVENTs of a calendar (recurring events as one entry with `rrule`, overridden instances
as entries with `recurrenceId`). The raw structure is not changed.

Signature:
```
events( calendar: infinity.ical.component | string, options?: infinity.ical.options ): Array<infinity.ical.event>
```

Parameters:

- calendar: `infinity.ical.component | string`
  >The raw structure of `parse()` or iCalendar text.

- options: `infinity.ical.options`, optional
  >`{ timeZone: 'Europe/Berlin' }`: zone of floating times and all-day dates (default: local time of the JavaScript
  >engine).

Return type: `Array<infinity.ical.event>`

Event object:

| Property | Description |
|---|---|
| `uid`, `summary`, `description`, `location`, `status`, `transparency` | Text values (unescaped), `''` if missing |
| `start`, `end` | `Date` (instant). `end` is DTEND, otherwise DTSTART + DURATION (days in local time, hours exact), otherwise one day after an all-day start or the start itself |
| `allDay` | `true` for `DTSTART;VALUE=DATE` |
| `timeZone` | IANA name of the TZID (also for Windows names), the TZID if it cannot be mapped, `'UTC'` for UTC times, `''` for floating times and all-day events |
| `rrule` | The RRULE text (`''` if none), e.g. `'FREQ=WEEKLY;BYDAY=MO'` |
| `rdates`, `exdates` | Arrays of `Date` |
| `recurrenceId` | `Date` of RECURRENCE-ID (overridden instance) or `null` |
| `organizer` | `{ email, name }` or `null` (`email` without `mailto:`, the EMAIL parameter if present) |
| `attendees` | `[{ email, name, role, status, type, rsvp }]` (ROLE, PARTSTAT, CUTYPE, RSVP) |
| `alarms` | `[{ action, trigger, related, description }]`, `trigger` as written (e.g. `'-PT15M'`) |
| `categories` | Array of texts |
| `created`, `lastModified`, `stamp` | `Date` or `null` (CREATED, LAST-MODIFIED, DTSTAMP) |
| `sequence` | Number (0 if missing) |
| `index` | Index of the VEVENT in `components` of its calendar |
| `component` | Reference to the VEVENT of the raw structure (for `setProperty()`); for text input a new raw structure of the VEVENT |

Example:

```typescript
infinity.loadModule('infinity.ical');
let events = infinity.ical.events(cal);
console.writeLn(events[0].summary + ' ' + events[0].start.toISOString());
```

---

## expand() {: #infinity.ical.expand_function .doc-function}

Returns all instances of the VEVENTs that overlap the range `[from, to)`, sorted by start: single events, the instances
of recurring events and overridden instances.

- RRULE (RFC 5545 completely): FREQ SECONDLY to YEARLY, INTERVAL, COUNT, UNTIL, BYSECOND, BYMINUTE, BYHOUR, BYDAY (with
  ordinals for MONTHLY and YEARLY), BYMONTHDAY, BYYEARDAY, BYWEEKNO, BYMONTH, BYSETPOS, WKST. DTSTART is always the
  first instance and counts for COUNT; dates that do not exist (February 30) are skipped.
- Recurrences keep their local time in the zone of DTSTART across daylight saving changes; all-day events stay dates.
- RDATE (DATE, DATE-TIME and PERIOD values), EXDATE (instant, or the whole day for `EXDATE;VALUE=DATE`).
- Overridden instances: VEVENTs with the same UID and RECURRENCE-ID replace the original instance (also if moved into or
  out of the range); `RANGE=THISANDFUTURE` moves all following instances by the same offset and gives them the duration
  and properties of the override.
- An invalid RRULE is ignored (the event is a single event).

Signature:
```
expand( calendar: infinity.ical.component | string, from: Date | number, to: Date | number, maxCount?: number | infinity.ical.expandOptions, options?: infinity.ical.options ): Array<infinity.ical.event>
```

Parameters:

- calendar: `infinity.ical.component | string`
  >The raw structure of `parse()` or iCalendar text.

- from: `Date | number`
  >Start of the range (Date or milliseconds since 1970).

- to: `Date | number`
  >End of the range (exclusive).

- maxCount: `number | infinity.ical.expandOptions`, optional
  >Maximum number of instances (1 to 1,000,000, default 10,000); if more instances overlap the range, the first ones by
  >start are returned. Or an options object `{ maxCount, timeZone }`.

- options: `infinity.ical.options`, optional
  >`{ timeZone }` as for `events()`.

Return type: `Array<infinity.ical.event>`

The instances have the properties of `events()` (from the master or the overriding VEVENT) with these differences:
`start` and `end` are those of the instance, `recurrenceId` is the original start of the instance (`null` for single
events), `uid` is the UID of the series.

Example:

```typescript
infinity.loadModule('infinity.ical');
let december = infinity.ical.expand(cal, new Date(2026, 11, 1), new Date(2027, 0, 1));
for (let o of december)
  console.writeLn(o.start.toISOString() + ' ' + o.summary);
```

---

## createEvent() {: #infinity.ical.createEvent_function .doc-function}

Creates a VCALENDAR with one VEVENT (and the VTIMEZONE of its time zone) as text, e.g. for `infinity.dav` or as mail
attachment. UID and DTSTAMP are generated if missing; PRODID is `-//INFINITY.JS//INFINITY <version>//EN`.

Signature:
```
createEvent( event: infinity.ical.eventData ): string
```

Parameters:

- event: `infinity.ical.eventData`
  >The properties of the event, as in the event object of `events()`:
  >
  >- `start` (required), `end` or `duration` (e.g. `'PT1H'`): `Date` or milliseconds.
  >- `allDay`: dates (`VALUE=DATE`) of the local date of `start`/`end` (or of `timeZone` if given); `end` is the day
  >  after the last day.
  >- `timeZone`: IANA or Windows zone name: times are written as local times with TZID and the VTIMEZONE is generated
  >  from the IANA database (yearly rules of the year of `start`). Without `timeZone` times are written in UTC.
  >- `uid`, `summary`, `description`, `location`, `url`, `status`, `transparency`, `class`, `priority`, `sequence`,
  >  `categories` (array or text), `rrule` (text), `rdates`, `exdates`, `recurrenceId`, `created`, `lastModified`,
  >  `stamp` (DTSTAMP, default now).
  >- `organizer`: `{ email, name }` or an e-mail address; `attendees`: array of `{ email, name, role, status, type,
  >  rsvp }` or e-mail addresses.
  >- `alarms`: array of `{ action, trigger, related, description }` or trigger texts (`'-PT15M'`); default action
  >  DISPLAY with the summary as description.
  >- `properties`: further raw properties `[{ name, params, value }]` (e.g. `X-` properties of the application).

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.ical');
let text = infinity.ical.createEvent({
  summary: 'Planning', start: new Date(2027, 0, 12, 10), end: new Date(2027, 0, 12, 11, 30), timeZone: 'Europe/Berlin',
  rrule: 'FREQ=WEEKLY;COUNT=10', attendees: [{ email: 'anna@example.com', name: 'Anna', rsvp: true }], alarms: ['-PT15M']
});
```

---

## setProperty() {: #infinity.ical.setProperty_function .doc-function}

Sets a property of a component of the raw structure: the first property with this name is replaced (it keeps its
position), further ones are removed; if there is none, the property is appended.

Values are converted to the raw text:

- `string`: escaped for TEXT properties (SUMMARY, DESCRIPTION, LOCATION, X- properties ...), unchanged for other value
  types (DTSTART, RRULE, URL, ORGANIZER, a `VALUE` parameter other than TEXT ...).
- `Date`: UTC date-time (`20261215T090000Z`); with a `TZID` parameter the local time in that IANA zone, with
  `VALUE: 'DATE'` the local date of the JavaScript engine.
- `number`, `boolean`: as text (`TRUE`/`FALSE`).
- `Array`: the elements converted and joined with `,` (e.g. CATEGORIES, EXDATE).
- `null`/`undefined`: removes the properties of this name.

Signature:
```
setProperty( component: infinity.ical.component, name: string, value: any, params?: infinity.ical.paramValues ): any
```

Parameters:

- component: `infinity.ical.component`
  >The component (e.g. `event.component` of `events()`).

- name: `string`
  >Property name (case-insensitive), optionally with group (`item1.EMAIL`).

- value: `any`
  >The value (see above).

- params: `infinity.ical.paramValues`, optional
  >Parameters, e.g. `{ TZID: 'Europe/Berlin' }` or `{ CN: 'Anna', PARTSTAT: ['ACCEPTED'] }`.

Return type: `any` – the new property object, or the number of removed properties if `value` is `null`/`undefined`.

Example:

```typescript
infinity.loadModule('infinity.ical');
let ev = infinity.ical.events(cal)[0];
infinity.ical.setProperty(ev.component, 'SUMMARY', 'Meeting, new time');
infinity.ical.setProperty(ev.component, 'DTSTART', new Date(2027, 0, 12, 14), { TZID: 'Europe/Berlin' });
let text = infinity.ical.stringify(cal);
```

---

## addProperty() {: #infinity.ical.addProperty_function .doc-function}

Appends a property to a component (for properties that may occur several times, e.g. ATTENDEE, EXDATE, CATEGORIES).
Values are converted as for [setProperty()](#infinity.ical.setProperty_function).

Signature:
```
addProperty( component: infinity.ical.component, name: string, value: any, params?: infinity.ical.paramValues ): infinity.ical.property
```

Return type: `infinity.ical.property`

Example:

```typescript
infinity.loadModule('infinity.ical');
infinity.ical.addProperty(ev.component, 'ATTENDEE', 'mailto:joerg@example.com', { CN: 'Jörg', RSVP: 'TRUE' });
```

---

## removeProperty() {: #infinity.ical.removeProperty_function .doc-function}

Removes all properties with this name from a component.

Signature:
```
removeProperty( component: infinity.ical.component, name: string ): number
```

Return type: `number` – the number of removed properties.

Example:

```typescript
infinity.loadModule('infinity.ical');
infinity.ical.removeProperty(ev.component, 'RRULE');
```

---

## escape() {: #infinity.ical.escape_function .doc-function}

Escapes a text for a TEXT value (`\` `;` `,` and line breaks).

Signature:
```
escape( text: string ): string
```

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.ical');
infinity.ical.escape('a;b, c\nd'); // 'a\\;b\\, c\\nd'
```

---

## unescape() {: #infinity.ical.unescape_function .doc-function}

Resolves the escapes of a TEXT value (`\\` `\;` `\,` `\n`/`\N`; also `\:`). Unknown escapes (e.g. a Windows path written
without escaping) are kept.

Signature:
```
unescape( text: string ): string
```

Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.ical');
let name = infinity.ical.unescape(cal.properties[0].value);
```
