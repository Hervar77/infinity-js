# Changelog

All notable changes to the INFINITY.JS runtime. Each GitHub release uses its section as release notes.

Versioning: `3.<release>.<changes>` – every release increases the middle number by one; the last number grows by the
number of changes in that release and is never reset.

## [Unreleased]

## [3.31.402] – 2026-12-15
- `infinity.process.start` on Linux: with `waitfor = true` the `timeout` and the termination of INFINITY.JS are now respected as on Windows – the command runs in its own process group, which gets `SIGTERM` and after 2 seconds `SIGKILL` (including every program the command started), and `success` is `false`; before, a hanging program blocked the script forever and the runtime (or service) could not be stopped

## [3.30.401] – 2026-12-10
- `infinity.mail`: further content parts such as `text/calendar; method=REQUEST` (calendar invitations, RFC 6047) are written as further parts of the `multipart/alternative` block after the text and HTML part, also with attachments and inline images; before they were dropped without error (a text part with a calendar part even gave an empty mail). A content without `charset` uses the `charset` parameter of its `contentType`
- `infinity.mail`: further parameters of the `Content-Type` header of loaded parts (e.g. `method=REPLY; charset=utf-8`) are kept and written again when the mail is saved or sent (new optional property `contentTypeParams` of attachments and contents); before only the media type was kept

## [3.29.399] – 2026-12-09
- New module `infinity.ical`: iCalendar (RFC 5545) `parse`/`stringify` as lossless raw structure (unknown and `X-` properties, parameter spelling and order are kept; round trip byte-identical for files folded at 75 octets), `events()` as convenient view (start/end as `Date` with time zones from VTIMEZONE or the IANA database incl. Windows zone names of Outlook/Exchange, all-day and floating times, DURATION, attendees, alarms), `expand()` for recurring events (RRULE completely, RDATE, EXDATE, overridden instances incl. `RANGE=THISANDFUTURE`, local time kept across daylight saving changes, at most 10,000 instances per call by default), `createEvent()` (with generated VTIMEZONE), `setProperty`/`addProperty`/`removeProperty`, `escape`/`unescape`
- New module `infinity.vcard`: vCard 3.0/4.0 and 2.1 basics (quoted-printable, CHARSET, parameters without name) `parse`/`stringify` as lossless raw structure, `contact()` as convenient view (name parts, organization, e-mails/phones/addresses/URLs with types, preferred flag and Apple labels, birthday, note, photo as base64 or URL, categories, revision), `createContact()` for vCard 3.0 or 4.0, `setProperty`/`addProperty`/`removeProperty`, `escape`/`unescape`
- New module `infinity.dav`: CalDAV/CardDAV client (`infinity.dav.client`) for iCloud, Google, Nextcloud and other servers – discovery, listing calendars and address books, events of a time range, all or selected items (multiget), incremental sync with sync tokens (with full-sync fallback), ETag-checked `put`/`remove`, creating and removing calendars and address books; credentials are never sent to foreign hosts on redirects

## [3.28.396] – 2026-12-08
- MuJS: numbers are converted to text correctly rounded (e.g. `String(0.1 + 0.2)` is `0.30000000000000004`, was `0.30000000000000007`) and number literals and `Number()`/`parseFloat` are read exactly (`5e-324` and `2.2250738585072014e-308` were 0, integers above 2^53 and values like `-2.5e-300` could be off in the last digit); also fixed in MuJS: buffer overflows in regular expressions, `Array.prototype.sort`, `Object.defineProperty` and `replace` with `/^/gm` (Linux: like before, `libmujs.so` needs a CPU with AVX2, x86-64-v3)
- Debugger: variables are shown completely and correctly (valid data for strings with quotes or backslashes, exact numbers, complete arrays, errors with name and message, Date, RegExp and getter/setter values; deeply nested or cyclic objects no longer break the view; this includes the local variables of functions without closures, which lost digits of numbers, e.g. `123456789012345680000` shown as `123456789012345702000.0` or `0.30000000000000004` as `0.3`, and the name and message of errors), and `stopOnExceptions` also stops at runtime errors such as calling `undefined`; an exception no longer counts as a breakpoint or step event, so a breakpoint or step on a line that throws (also inside a native function such as `JSON.parse`) stops only once instead of a second time on the same line or in the native function (VS Code extension 1.1.16 shows the new value types)

## [3.27.394] – 2026-12-08
- `infinity.imap4`: `retrieve`/`retrievePeek` write the message byte for byte as the server sends it. 8-bit text (e.g. `Content-Transfer-Encoding: 8bit` with UTF-8) was re-encoded as ISO-8859-1 with characters such as "€" lost as "?" (DKIM signatures broke), bare LF/CR line ends became CRLF, a missing final line break was added and binary parts were damaged. Without a file name the returned text is decoded as UTF-8 if the message is valid UTF-8, otherwise as Windows-1252; any 8-bit message threw an EEncodingError before

## [3.26.393] – 2026-12-07
- The shipped PDFium library is the standard build of pdfium-binaries (chromium/8193) for Windows (`pdfium.dll`) and Linux (`libpdfium.so`) instead of the WINSOFT build of `pdfium.dll`; rendered pages can differ slightly in anti-aliasing, and PDF 2.0 documents are saved as PDF 2.0
- `infinity.pdf` is available on Linux x64 too (requires `libpdfium.so` next to the `infinity` executable; without it `new infinity.pdf()` throws a catchable error, as on Windows without `pdfium.dll`)
- `pdf.renderPage` with a width or height of 0 or less throws "Cannot render page, invalid width or height" instead of an access violation; a size too large for the bitmap throws "Cannot create bitmap" (was an unrelated text such as "File not found or could not be opened")
- `infinity.pdf` errors report the failed operation (e.g. "Cannot create bitmap", "Cannot set text"); on Windows they could show an unrelated text taken from the last system error. Text and image objects of a failed `addText`/`addImage` are freed instead of leaked
- `pdf.addText` with an empty text (or one starting with a NUL character) adds nothing; it threw "External exception 80000003" from inside PDFium
- `pdf.version` returns "2.0" for PDF 2.0 documents (was "unknown")
- `infinity.pdf` can be used by several threads at the same time (PDFium calls are serialized); concurrent use failed with access violations or "External exception 80000003"
- Windows: clients with `verifyServerCertificate = true` (`http.client`, `imap4`, `pop3`, `smtp`) also accept server certificates whose root Windows trusts but has not downloaded yet (automatic root update), e.g. the D-TRUST roots of `fints1.atruvia.de`; the chain sent by the server is then verified by Windows incl. the host name, all other certificate errors fail as before
- The IVF index of the vector database stays valid when `flush` compacts the data file or `open` rebuilds it after a crash; before, IVF searches read wrong vectors or failed with an access violation. When a namespace is opened, an `ivf.idx` that does not match the data file is repaired.
- Damaged vector database index files (`vectors.idx`/`deleted.idx` with a wrong count, `ivf.idx` of other dimensions or with impossible sizes) are rebuilt or retrained instead of allocating huge amounts of memory.
- If the data file of a vector database namespace cannot be opened or created, `open` fails and the namespace stays closed; before, it stayed half-open and later calls failed with access violations.
- Write errors on vector database files (e.g. disk full) now raise an EWriteError instead of being ignored.
- `infinity.imap4`: `count()` after `expunge()` no longer counts the removed messages (the message count kept its old value)
- `infinity.imap4`: `retrieve`/`retrievePeek` work when the server sends an unsolicited FETCH (e.g. a flag update) before the message; such a message failed and the next command had to resynchronize. A command following a refused one (NO/BAD, e.g. the STATUS of `selectMailbox`) no longer loses its answer
- `infinity.pop3.server`: RETR and TOP answer "-ERR" when the `onRetrieve`/`onTop` handler fails or is not set; the server answered "+OK" without data and the client waited forever
- `infinity.pop3.server`: the whole PASS argument is the password (RFC 1939); passwords with spaces were cut after the first word
- `infinity.pop3.server`: message lines are sent in UTF-8; non-ASCII characters were sent as "?"
- `infinity.pop3.server` and `infinity.smtp.server`: a client that drops the connection is no longer logged as "server exception: Socket Error # 10053/10054"
- `infinity.smtp`: `sendFile` and `sendStream` delete the temporary attachment files of the parsed mail; they were left in the temp folder
- `infinity.imap4`, `infinity.pop3`, `infinity.smtp`: calling a client method with a client of another type raises "Missing client user data" instead of an access violation or acting on the wrong object
- `infinity.pop3`: a read timeout while receiving `retrieve`, `top`, `list()` or `uidl()` raises "Read timed out." and closes the connection; the client kept waiting forever
- `image.loadFromStream()` now applies its `flag` argument (e.g. `jpeg_greyscale`, `jpeg_exifrotate`, `fif_load_nopixels`); it was ignored before
- `image.getChannel()` and `image.getThumbnail()` return false and leave the destination unchanged when nothing could be extracted; before they returned true if the destination already held an image
- `getData()`, `setData()`, `fill()`, `adaptiveThreshold()`, `deskew()` and `thumbnail()` on an image loaded with `fif_load_nopixels` throw "The image has no pixel data" instead of an access violation
- `image.adaptiveThreshold()` throws "Invalid window size for adaptiveThreshold" for negative window sizes, and `adaptiveThreshold()`/`deskew()` throw "… needs an image with at least 8 bits per pixel" for images below 8 bits per pixel, instead of reading and writing outside the pixel buffer
- `image.deskew()` with large maximum angles no longer writes outside its internal buffer (crashes or heap corruption before); on Linux the background colour of rotated 24/32-bit images now matches Windows
- `image.thumbnail()` no longer truncates memory addresses to 32 bits (it could crash on Linux and with large heaps); results are unchanged
- `image.copySubImage()` and `image.splitChannels()` free the previous image of the destination(s) instead of leaking it
- `image.getMetaData()` is now safe when called from several threads at the same time (tag values could be mixed up between threads)
- `infinity.http2.server`: HTTP/2 streams are released after their response. A client could only send 256 requests over one connection before the server ended it with GOAWAY, and every request kept its headers and body in memory until the connection closed. The rest of a response is no longer sent after the client cancels the stream
- `infinity.http2.server`: a POST whose headers are split into HEADERS and CONTINUATION frames is answered once, with its body. It was answered twice (first without body), or the connection was closed with GOAWAY when the request had a `content-length` header
- `infinity.http2.server`: a stream error while reading frames (e.g. a WINDOW_UPDATE that overflows the flow control window) now closes the connection with RST_STREAM and GOAWAY. The connection used to stay open and misread all following frames
- Full-text search: NOT queries (`-word`) keep each remaining document's own relevance (the order of the results was arbitrary)
- Full-text search: documents removed shortly before an automatic clean-up merge, or while it was running, no longer reappear after the merge (sometimes with "Invalid data, two tokens on the same position")
- Full-text search: documents with ID 2147483647 are no longer lost when other documents are removed, and searching them no longer causes an access violation
- Full-text search: index parts are merged again after `close` and `open` of a namespace in the same process
- Full-text search: `open` no longer fails with "Read buffer error" on an empty or incomplete change log (`FulltextIndex.log`); complete entries are replayed and the rest is ignored
- Full-text search: duplicate entries in `stopwords.txt` no longer make every call of a namespace fail
- Full-text search: the background merger can no longer miss a wake-up and leave too many index parts unmerged
- Full-text search: namespace names that resolve to the fts folder itself or its parent (such as `.` and `..`) are rejected with a catchable error; before, `purge('..')` deleted every file in the folder above `fts/`
- Full-text search: `add()` and `remove()` before `open()` no longer write a change log entry before failing with "Index parts are inactive"
- Number texts (JSON documents, database document queries, ini `writeFloat`): very small values are no longer written as 0.0 and values above about 1e35 no longer as " 1.0E+004"; such values use JavaScript notation (e.g. 1e-20, 1e+40). All other values are written as before
- Integral numbers of 2^63 and above are no longer turned into -9223372036854775808 in database parameters, JSON document queries and JSON texts
- Number texts (JSON, ini `readFloat`, XML `convertNumbers`, REST parameters) are parsed correctly rounded (e.g. 9007199254740991 stays 9007199254740991); the accepted texts are unchanged
- SQL Server with the default provider (OLE DB) works in threads (was "OLE DB error occurred. Code 800401F0h")
- `infinity.database`: using the object after `free()` raises "Database is already freed" instead of an access violation
- SQL Server (OLE DB mode): stream parameters are stored completely instead of as an empty value; streams over 8000 bytes into varchar/nvarchar columns now report the provider's error
- SQL Server: the largest money value 922337203685477.5807 is no longer returned negative
- SQLite: BINARY(n)/VARBINARY(n) values longer than n are read completely instead of raising an access violation
- `infinity.http2` no longer uses the commercial sgcWebSockets library: HTTP/2, HPACK and WebSockets are INFINITY's own code; the JS API is unchanged
- `infinity.http2`: HTTP/1.1 requests are answered by the `infinity.http` server (same headers, compression and keep-alive as `infinity.http`); `connection_count` of the status handler counts all connections
- `infinity.http2`: limits against HTTP/2 abuse (header block size, CONTINUATION floods, HPACK decompression bombs, rapid reset, PRIORITY floods) and on WebSocket message and request body sizes
- `infinity.http.server` (also HTTP/1.1 on the `infinity.http2.server` port): request bodies with `Transfer-Encoding: chunked` are supported (chunk extensions and trailer fields are ignored, the decoded body is limited by `maxContentLength`, invalid chunk syntax is answered with 400 and closes the connection). Before, the chunks were read as the next request, which a reverse proxy in front of the server could be tricked into (request smuggling)
- `infinity.http.server`: requests with both `Transfer-Encoding` and `Content-Length`, with `Transfer-Encoding` in HTTP/1.0 or with an invalid (e.g. "abc", "0x10", negative) or conflicting `Content-Length` are answered with 400, a transfer coding other than `chunked` with 501; the connection is closed afterwards. Before, such requests were processed with a wrong or empty body
- `infinity.http.server`: responses to HEAD requests contain only the headers (with the `Content-Length` of the GET response); the body was sent as well and corrupted the next response on a keep-alive connection
- `infinity.http.server`: every response has a `Date` header (unless the handler sets its own `date`); before, only static files had one
- `infinity.http.server`: `Expect: 100-continue` (HTTP/1.1) is answered with "100 Continue" before the request body is read; errors found before (e.g. 413) are sent instead and close the connection. Other expectations are answered with 417
- `infinity.http.server`: an HTTP/1.1 request without `Host` header is answered with 400 Bad request (was 500)
- `infinity.http2.server`: HTTP/2 responses and the WebSocket handshake send the same `Server` header as `infinity.http` ("INFINITY.JS/<version> (<platform>)"); it was "sgcWebSockets 2024.5.0"
- `infinity.http.server`, `infinity.http2.server`, `infinity.scgi.server`: PATCH requests are handled as PATCH (`request.method` is "PATCH", JSON bodies are read like PUT, other bodies become an uploaded file, REST methods can be mapped with `rest: 'patch'`, CORS lists PATCH); they were treated as GET, so static and other GET handlers answered them and JSON bodies were refused with 405. Requests with an unknown method are answered with 501 Not Implemented, an invalid method (not a token) with 400, and the connection is closed; before, they were processed as GET
- `infinity.http2.server`: the `Date` header of HTTP/2 responses with a date set by the handler (`response.date`, static files) is correct; it was shifted by the server's UTC offset
- `infinity.http.server`, `infinity.http2.server`, `infinity.scgi.server`: a request body that cannot be read or stored completely (e.g. disk full in the temp folder, client closes the connection) aborts the request: a write error is answered with 500 "Cannot write request content to temporary file" (HTTP/1.1: the connection is closed; HTTP/2: only this stream, the connection stays open) and the temp file is deleted. Before, uploads and large bodies were silently truncated or emptied and the handler ran anyway
- `infinity.http2.server`: 404 responses (unknown REST service or method, missing static file, no matching handler) reach HTTP/2 clients with the same status, body and content type as on HTTP/1.1; they carried a `Connection` header, which HTTP/2 forbids, so clients reset the stream with PROTOCOL_ERROR. `Upgrade` and `Proxy-Connection` headers set by a handler are no longer sent over HTTP/2 either
- `infinity.http.server`, `infinity.http2.server`, `infinity.scgi.server`: CONNECT requests are answered with 501 "Not implemented, unknown request method" like other unsupported methods (HTTP/1.1 and SCGI close the connection, HTTP/2 ends the stream with RST_STREAM NO_ERROR after the answer); they were handled as GET, and an HTTP/2 CONNECT without `:scheme` and `:path` closed the whole connection with GOAWAY PROTOCOL_ERROR
- `infinity.vectordb` on Windows: namespaces whose folder path exceeds the Windows path limit of 260 characters can be opened, filled and purged; `open` failed with "cannot create … vectors.dat". Shorter paths keep their folders unchanged
- `infinity.vectordb`: namespace names that resolve to the `vectordb` folder itself or its parent (such as `.` and `..`) are rejected with "Invalid namespace name"; before, `..` stored its files in the folder above `vectordb/` and `purge('..')` deleted every file there

## [3.25.327] – 2026-12-05
- `infinity.database`: a SELECT from a table no longer reads the table's column metadata from the server as well (MySQL/MariaDB opened a second connection and queried `INFORMATION_SCHEMA.COLUMNS` on every SELECT; about 6 times faster). Applies to MySQL, PostgreSQL, SQLite, InterBase/Firebird, Oracle, ODBC, DB2 and DBF

## [3.24.326] – 2026-12-05
- `registerService` with `{ reuse: true }`: a method that throws a value without `message` (e.g. `throw {code: 401}` or `throw ''`) now discards its runtime like any other error; such runtimes stayed in the pool and kept their state. The response is unchanged
- `unregisterService` while a JSON-RPC or REST call of the service is still running: the call finishes normally; the service and its methods were freed while the call still used them

## [3.23.324] – 2026-12-05
- `infinity.regEx.matchList`, `replace` and `extractList` with `\K` in a lookaround (e.g. `(?=a\K)`): a match that ends before its start no longer finds itself forever until the memory is full; the search continues one character behind it, like after an empty match
- `infinity.zip.stream`: reading more than is left (e.g. `copyFrom` with a count larger than the size) no longer loops forever at the end of the last file; it raises a read error
- `infinity.xml.parse` without `strict`: a comment, CDATA section or end tag that is not closed (`<r><!-- x`, `<r><![CDATA[x`, `<r></r`) no longer loops forever until the memory is full; it extends to the end of the text
- `infinity.xml`: very deeply nested documents no longer end the process: `parse` handles them up to the limit of the script engine (an error that can be caught), `stringify` raises the stack overflow error (`EStackOverflow`, text in the language of the system) for objects nested 2794 levels or deeper (or cyclic objects) before the stack runs out, also on Linux
- `infinity.template`: errors in templates included with `@include` no longer leak memory; on Linux the process ended with "Runtime error 231" after 16 such errors
- `infinity.http.server`, `infinity.http2.server`, `infinity.scgi.server`, `infinity.pop3.server` and `infinity.smtp.server`: calling a method of one server class with an object of another class raises "Missing … server user data" instead of an access violation

## [3.22.318] – 2026-12-05
- `registerService` of `infinity.http.server`, `infinity.http2.server` and `infinity.scgi.server`: new optional parameter `{ reuse: true, maxRequests: 1000 }` keeps the runtimes of a service in a pool and reuses them for the following JSON-RPC and REST requests instead of running the service file with all its modules and includes for every request (two to three times as many requests per second for a service with many includes). The top level of the service file then runs once per runtime; see "Reusing runtimes" in the documentation of `infinity.http.server`. Without the option nothing changes; with a disabled script cache (`-disableScriptCache`, `-interactive`, `-debug`) the option has no effect
- Windows: `infinity.process.start` with `waitFor` returns UTF-8 output of programs (node, git, ...) correctly also when it contains characters such as `€`; such output was decoded with the OEM code page and came back garbled

## [3.21.316] – 2026-12-04
- Linux: clients with `verifyServerCertificate = true` (http, imap4, pop3, smtp) find the CA certificates of the system; the shipped OpenSSL looked in the folder of its own build machine, so every verified connection failed unless `SSL_CERT_FILE` was set. Without `SSL_CERT_FILE`/`SSL_CERT_DIR` the runtime now uses the bundle of the distribution (`/etc/ssl/certs/ca-certificates.crt` on Debian/Ubuntu, also the RHEL, Fedora, SUSE and Alpine locations, else `/etc/ssl/certs`); the package `ca-certificates` must be installed

## [3.20.315] – 2026-12-04
- Windows: scripts in parallel threads (HTTP requests, threads, templates) no longer block each other: the JavaScript engine allocates from the process heap instead of the Delphi memory manager (in a benchmark, 8 threads handled about 6 times more requests than before instead of fewer than one thread); on Linux it uses the C library's malloc directly (a few percent faster)
- Runtime errors with a call stack no longer leak memory (the stack dump of the engine was not freed)
- IMAP4, POP3 and SMTP clients: new `authMode.xoauth2` logs in with an OAuth 2.0 access token in `password` (SASL XOAUTH2, required by Microsoft 365 / Exchange Online / Outlook.com and Google); only XOAUTH2 is used, and a rejected token raises an exception with the server's answer
- `infinity.mail`: text parts with transfer encoding `7bit` (the default of a new part, and common in received mails) were saved as garbage in multipart mails (files and SMTP); they are saved correctly now

## [3.19.311] – 2026-12-03
- New self-signed test certificate `resources/infinity.crt` with key `resources/infinity.key` for `localhost`, `127.0.0.1` and `::1` (issuer and subject `INFINITY.JS Test Cert`, valid until 2036); the old certificate used the OpenSSL default organization and `infinity.li` without subject alternative names

## [3.18.310] – 2026-12-03
- `THIRD-PARTY-NOTICES.md` lists the compiled-in commercial components WINSOFT PDFium Component Suite and sgcWebSockets; `pdfium.dll` is delivered for Windows only

## [3.17.309] – 2026-12-03
- Release archive: new folder `licenses` with the full license texts of MuJS, OpenSSL, PDFium, FreeImage, Indy and TaurusTLS (`THIRD-PARTY-NOTICES.md` refers to it)
- Examples `http1`, `http2`, `http3`, `scgi` and `service`: the web page uses plain browser JavaScript (`fetch`) instead of jQuery 3.2.1 and no longer includes `sgcWebSockets.js` (its WebSocket connection to port 8081 had no server)
- Examples `nosql` and `database2`: sample mail addresses use `example.com`

## [3.16.306] – 2026-12-02
- JavaScript engine: a regular expression literal directly after a closing block brace (e.g. `try { … } catch (e) {}/x/.test(s)`, as in minified code) is parsed correctly instead of failing with a syntax error; `/` after an object literal in an expression is still a division

## [3.15.305] – 2026-12-02
- JavaScript engine: `unescape()` with surrogate pairs (`%uD83D%uDE00`) returns a string that is equal (`===`) to the same emoji written in the source or as `\ud83d\ude00`
- Strings with characters outside the Basic Multilingual Plane (e.g. emojis) that the engine stores as 4-byte UTF-8 are converted correctly when they are passed to native functions

## [3.14.303] – 2026-12-02
- JavaScript engine: `Array.prototype.sort` is stable (elements that compare equal keep their order, e.g. results with the same relevance) and puts `undefined` values and holes at the end; before, equal elements could be reordered

## [3.13.302] – 2026-12-02
- JavaScript engine (MuJS): comparisons with `NaN` are false (`NaN === 1` was true on Windows), `String(NaN)` is `"NaN"` and `Math.max(NaN, 1)` is `NaN`
- JavaScript engine: `Date` UTC values (`toISOString()`, `getUTCHours()`, `Date.UTC`, local date parts) are no longer one hour off on Windows
- JavaScript engine: an exception thrown in `try` is no longer replaced by the value of a function call in its `finally` block (e.g. `try { … } finally { db.free(); }` on script level reported `undefined`)
- JavaScript engine: `length`, `s[i]`, `charAt` and `charCodeAt` no longer copy the whole string on every access – loops over long texts, especially with umlauts or emojis, are several hundred times faster; `indexOf`/`lastIndexOf` return correct positions after emojis
- JavaScript engine, built-in regular expressions: texts larger than 64 KB, correct `index` after umlauts, `^` with the `m` flag, `replace(/^/gm, …)` no longer doubles the last character; **Changed:** expressions with exponential backtracking (`(a+)+`, nested `{n,m}`) throw `regexec failed` after a fraction of a second instead of hanging (use `infinity.regEx` for such patterns and for greedy repetitions over more than about 1000 characters)
- JavaScript engine: `escape()` and `unescape()` are available
- JavaScript engine: a regular expression literal directly after `for(…)`, `if(…)` or `while(…)` (as in minified code) is parsed correctly, and the `;` after `do … while(…)` may be omitted
- Native extension templates: `libmujs.h` and `libmujs.pas` match the engine of this release (`js_Debug` parameter order, `js_setlimit`, `js_isbooleanobject`, `js_isdateobject`, …)

## [3.12.294] – 2026-12-02
- HTTP static file and SPA handlers (Windows): a request with `If-Modified-Since` equal to the file's `Last-Modified` now gets `304 Not Modified` (the file time was compared with milliseconds, so the file always counted as newer); Linux already behaved like this
- Examples `fts`, `database1` and `date` work again: `fts` uses the current `add`/`find` parameters and the documented query syntax, `database1` uses an SQLite database in the temp folder instead of a local MySQL server, `date` uses the `infinity.date` functions (there is no `infinity.date` class)
- **Changed:** `infinity.memory.increment`/`decrement` on a missing key start at 0: the result is `value` or `-value` (was always `1` for increment and `2147483647` for decrement, independent of `value`)
- `infinity.fts.find`: prefix search works with two characters (`li*`); before, prefixes shorter than three characters were ignored and nothing was found
- `infinity.lock` (Windows): the thread that holds a write lock can call `beginWrite`/`beginRead` again for the same name instead of deadlocking (as on Linux); every call needs its own `endWrite`/`endRead`
- IMAP4, POP3 and SMTP clients: `authMode` `sasl` works (CRAM-SHA1, CRAM-MD5, PLAIN and LOGIN, the first one the server offers is used); before, no SASL mechanism was configured and the login always failed
- Native extension template `extensions/example c`: uses the `libmujs` library of the runtime instead of an own MuJS copy, no longer frees the script state in `IFInitRuntime`, fixed header; only Windows x64 and Linux x64 build scripts
- VS Code template `resources/vscode/tasks.json`: English labels, only Windows x64 and Linux x64, runs `js/main.js` of the workspace; `tsconfig.json` template writes source maps
- `infinity.service.default.ini`: MIME type `.json=application/json` (as in `infinity.default.ini`)

## [3.11.285] – 2026-12-02
- `infinity.encoding.ansi` is Windows-1252 on every platform (was UTF-8 on Linux) and lossless for all byte values; non-UTF-8 data (automatic detection in `hex.decode`, `url.decode`, `stream.readRawString`, file and JSON loading, HTTP charsets `iso-8859-1`/`windows-1252`) is decoded as Windows-1252 on Linux too
- Mail parser detects the real charset: text parts without a charset no longer inherit Windows-1252, and text declared as US-ASCII/ISO-8859-1/Windows-1252 that is valid UTF-8 is decoded as UTF-8; raw 8-bit header text (e.g. UTF-8 subjects) is decoded as UTF-8 or Windows-1252
- New mails, contents and addresses use UTF-8 as default charset (was Windows-1252)
- IMAP4 client: after a failed command the connection is resynchronized, so the next command no longer reads the remains of the failed response (e.g. after an unsolicited FETCH line from the server); if that is not possible, the connection is closed
- IMAP4 client: `disconnect()` closes the socket, so the client can `connect()` again
- `process.start` (Windows): bare program names are searched in `PATH` with `PATHEXT`, `.cmd`/`.bat` files run through `cmd.exe`, starting without `waitfor` works for bare names, programs without a path run in the current directory, line breaks in the output are kept and UTF-8 output is decoded correctly; `exitCode` is 0 when not waiting
- `process.which` (Windows): names without extension only match with a `PATHEXT` extension (e.g. `npm.cmd`, not the extensionless `npm` script)
- Errors inside about 330 runtime functions and property setters (e.g. unknown time zones in `infinity.date`, invalid JSON in `memory`/`list`, `iniFile`, `image`, `mail` addresses, file system, `console`, `process`, `service`) are now regular script errors that can be caught with `try`/`catch`; before, they ended the whole script
- `stream.readNumber()`/`readBoolean()` at the end of a stream return 0/false instead of an undefined value
- Linux: failing `imap4`/`pop3` retrieve/top/list/uidl, `pdf` and `template.render` calls no longer leave files open, and a failing `event.register`/`event.unregister` no longer leaves the event lock held (which blocked later events)
- SMTP client: sending authenticates first if `authenticate()` was not called (STARTTLS and login as configured, like Indy's own send); after an error during sending the connection is closed instead of being left in the DATA state; `disconnect()` closes the socket
- POP3 client: after an aborted `retrieve`/`top`/`list`/`uidl` transfer the connection is closed (the rest of the response would have been read as answer to the next commands); `disconnect()` closes the socket
- database: document store functions quote table names, query keys and orderBy as identifiers and accept only numbers as ids in get() (SQL injection)
- database: remove(table, id) no longer raises an access violation after the delete
- database: find/update/remove queries: "not", "<> null", null values and beginswith/contains with numbers give valid SQL, "="/"<" values are no longer escaped as LIKE patterns, nested groups no longer overwrite the preceding conditions
- database: BLOB/binary values are no longer cut at the first #0 byte; GUID and VARBINARY columns are supported
- noSql: capped collections remove the oldest document (lowest id), maxCount 0 means no limit (crashed)
- noSql: documents with null values work (access violation on get/find/update)
- noSql: insert/update errors (duplicate id, unique violation, missing collection) no longer crash or corrupt documents and indexes; update by query/id is all or nothing; replacing a document no longer leaks memory
- noSql: range queries (>, >=) on indexed properties and ids also match when the compare value itself is not stored
- noSql: find in count mode on an empty collection returns [0]; an offset beyond the end returns []
- noSql: a failed unique index build no longer leaves a partial index
- list: exchange() checks the indexes; toArray(index, count) returns the requested range; assign with operator.not removes all matching elements
- vectordb: search() on a closed namespace returns []; maxItems with deleteStrategy firstId keeps the right ids
- vectordb: splitText() keeps the text order, no longer doubles separators and no longer exceeds chunkSize
- fts: add() of a document without indexable words removes the old version; find() with only unknown attributes finds nothing; purge() of an open namespace no longer keeps the purged documents in memory
- xml: parse() ignores comments, strict mode throws on unclosed elements; stringify() no longer writes top-level attributes into the XML declaration or "#comment" elements
- http client: the Content-Type/Content-Disposition of a response is no longer sent as request header of the next request (the properties still return the response values after a request)
- http client: `maxContentLength` values above 2 GB work (were cut to 32 bit)
- http server: `response.expires` and `response.lastModified` of custom handlers and httpEnvironment methods are sent as Expires/Last-Modified headers (were written to the Date header)
- http server: an unsupported or `*` Accept-Charset no longer fails the request, the default encoding is used
- http server: the connection is closed when a request body is rejected unread, so the next keep-alive request no longer breaks
- http/http2/scgi server: `registerHandler()` on an already registered path replaces the handler (threw EListError); unregistered handlers and types are kept until the server is freed (no dangling references)
- http/http2/scgi server: rate limits are counted per handler and client (counters were shared by all limited handlers)
- http/http2/scgi server: service methods with `httpEnvironment: true` return their result via jsonRpc and rest (the body was empty)
- http/http2/scgi server: method declarations accept the documented key `result` (`return` still works); rest error "Method not found in service" names the service
- mimeType: ini entries are matched case-insensitively
- http2 server: HTTP/1.1 (and HTTP/2) responses carry the real status code and the handler headers (Location, Cache-Control, ETag, cookies, Content-Encoding …); urlencoded form fields are parsed for HTTP/1.1 requests
- http2 server: `broadcastStream()` takes the stream from its first parameter; session `write*`/`disconnect` outside a WebSocket handler throw an error instead of an access violation; onMessage/onBinary scripts may be outside the exe folder
- template: `vars` and `html` belong to each template object (were shared by all objects of a runtime); `clear()` resets them; `@include … vars(...)` values are HTML encoded only once
- html: `parser.loadFromFile()` is available under its documented name (`readString` kept as alias); `parser.text` strips control characters
- session: `algorithm.none` is a regular cookie session in `start()`, `get()` and `remove()`; unsigned JWTs are no longer issued or accepted
- stream.write() writes the JSON length in UTF-8 bytes: data with non-ASCII characters can be read again with read() (was cut off)
- stream.writeRawString() writes at the current position and writes the BOM at the beginning of the stream when writeBom is true (was always appended without BOM)
- stream.readBytes()/readRawString()/readString() return at most the bytes up to the end of the stream (were padded with zero bytes)
- stream.free() closes the file even if buffered data cannot be written; stream, zip, image and pdf methods after free() throw a clear "already freed" error instead of an access violation
- zip.file.extract() refuses archive entries that point outside of the target directory (path traversal)
- zip.file.add() and zip.stream.add() without archive name store only the file name (stored the given path, e.g. "../temp/x.txt")
- Archives created by zip.stream can be read by zip.file (ZIP64 extra field in the local header)
- zip.stream.fileList returns the real crc32 and size; missing time stamps are 0 (were 1899-12-30); add()/comment after the archive was read throw an error (were ignored)
- zip.file properties of a closed archive throw catchable errors (aborted the script)
- zlib.compress() encodes strings as UTF-8, zlib.extract() detects UTF-8/Windows-1252: characters outside the Windows ANSI code page are kept
- image.getData() returns the red channel of 24/48-bit images (blue was returned twice); getData/setData/fill support 1- and 4-bit images without memory corruption
- image.threshold(), colorQuantize() and dither() use the given value/algorithm (only 0/1 worked)
- new infinity.image(type, …) and setSize() create the given image type (always a standard bitmap before); getThumbnail() copies the thumbnail (double free)
- image.toneMapping(fattal02) returns false for images smaller than 32 pixels (crashed in FreeImage)
- pdf: ships pdfium 8.1 (the previous pdfium.dll lacked FPDFText_GetTextObject, so the pdf module could not be used); new infinity.pdf() throws a catchable error if pdfium.dll cannot be loaded or is incompatible (aborted the script)
- pdf.addImage(stream) works (always failed); pdf.stroke returns a boolean; pdf.addImage(fileName) resolves the path like the other file functions
- Security: `rsa.verify()`/`rsa.hashAndVerify()` returned `true` for empty data regardless of signature and key; they now return `false`
- Security: JWT HS256 signatures (`infinity.session`) are compared in constant time
- `rsa.encrypt()`/`sign()`/`decrypt()`/`generateKeys()` check the OpenSSL results and throw an error (too long data returned "AAAA…", invalid ciphertext an empty string)
- `random.digits()` returns an evenly distributed number in [0, 1) (was 1 divided by a random 64-bit integer); `random.characters()` supports odd lengths and length 1
- md5/sha256/sha512 `hash`/`hashFile`/`hashStream` and md5/sha1/sha256/sha512 `hmac` return the real hash for empty input (was an empty string)
- `quotedPrintable.encodeFile/decodeFile/encodeStream/decodeStream` produce correct output (were garbage); `quotedPrintable.decode()` no longer reads past the end with a trailing `=`
- `url.decode()` with `%uXXXX` and no encoding no longer crashes (access violation)
- `date.listTimeZones()` and `date.listAliases()` returned each other's list
- `regEx.extractList()` is linear instead of quadratic and finds the same matches as `matchList()`/`replace()`
- Linux: `process.start()` without waitfor starts the process in the background (did nothing); `file.read*` of /proc and /sys files returns the content (was empty); `directory.move()` moves files without an extension and returns false if the source folder remains
- Windows: `service.stop()` with force waits the given seconds for the terminated process (was milliseconds)
- Empty command line arguments (`""`) no longer crash the switch parsing
- mail: attachment files assigned by the script are no longer deleted when the mail is freed, cleared, loaded or reassigned (data loss); temp files of loaded attachments are still deleted
- mail: .eml files are written without dot-stuffing and lines starting with "." are read as text (only data ending with a "." line is un-stuffed); smtp send dot-stuffs every line starting with "." (lines starting with "." lost a dot, single-part texts ended at a "." line)
- mail: .eml files with LF line endings are parsed; a line break at a 64 KB read-buffer border no longer joins two lines
- mail: raw 8-bit display names in address headers are decoded like the subject (UTF-8, otherwise windows-1252)
- mail: address setters leave the value unchanged on an invalid address; contents with nested items no longer overflow the stack; MIME-Version is written for single-part mails; receivedFrom contains only the IP addresses
- mail: `multipartType` and `priority.highest` added (the old names `mulitpartType` and `epHighest` still work)
- imap4/pop3/smtp: encryptMode sslTls requires STARTTLS; the connection no longer falls back to unencrypted login
- imap4: retrieve/retrievePeek return the message as stored (no final "." line, no doubled dots); unseenMsgs of selectMailbox/examineMailbox is filled; count() is correct after expunge()
- pop3: list(n)/uidl(n) return the entry of message n; top(n) and top(n, 0) work; the server sends messages correctly dot-stuffed without an extra CRLF, answers -ERR when deleting a deleted message, and keeps a writable session.data across retrieve/top/delete
- pop3/smtp servers: handler scripts are resolved relative to the script that created the server (paths outside the main script folder work)
- smtp: verify() without an argument throws a SyntaxError
- core: read buffer `ReadUntil` (HTTP multipart) no longer loses a byte or misses a terminator at buffer borders
- `infinity.thread` results containing `null` crashed the `onTerminated` callback and made a following `stop()` hang
- `onTerminated` callbacks are executed by `infinity.processEvents()` / `thread.stop()` in the thread of the runtime that created the thread; `processEvents()` now also works in thread scripts and in the main script of the Windows service (it threw an error there and callbacks were never delivered)
- `thread.terminated` is `true` after the thread script failed; the error text no longer leaks memory
- `infinity.terminated` is `true` inside a thread after `thread.stop()` and inside scheduler tasks during `scheduler.free()` (`free()` hung if a task waited for it)
- scheduler and memory cursor methods called after `free()` throw a clear error instead of an access violation
- `infinity.include()`, thread and scheduler scripts accept absolute paths
- `infinity.include()` ignores other spellings of an already included file (normalized path, case-insensitive on Windows), retries a failed include and restores `infinity.current.file`/`dir` after an include error
- `infinity.event.register`/`unregister`/`processQueue` in server handler scripts throw a clear error instead of an access violation
- `infinity.memory.delList` removed substrings (deleting `1` from `[11, 1]`) and left an invalid list after deleting the first element
- `infinity.memory.addList`/`delList`/`dump` released a `memory.lock()` held by the script
- `infinity.memory.setMaxSize` works without `setMaxCount`; limits set after entries were added no longer throw a list index error
- `infinity.memory.cursor.findExact()` added
- `infinity.service.start(name, waitFor)` ignored `waitFor`
- `infinity.sendSentryEvent` without level sends `'error'` instead of `'undefined'`
- mimeType: `.json=application/json` added to `infinity.default.ini`
- OpenSSL updated from 1.1.1w (end of life) to 3.5 LTS on Windows and Linux (`libcrypto-3-x64.dll`/`libssl-3-x64.dll`, `libcrypto.so.3`/`libssl.so.3`, `openssl.exe`/`openssl`); TLS 1.0 and 1.1 keep working, and data from earlier versions (AES-256 strings and files, RSA keys and signatures, bcrypt hashes) stays readable and valid
- Linux: Ubuntu 24.04 LTS or newer is required (glibc 2.38 or newer, needed by the shipped OpenSSL 3.5); older distributions are no longer supported
- TLS clients (HTTP, SMTP, POP3, IMAP4) with `verifyServerCertificate = true` check the certificate against the Windows certificate store and also verify the host name (before only against the OpenSSL default paths, which usually failed on Windows)

## [3.10.185] – 2026-11-30
- Fixed error in mail parser charset decoding
- Added IMAP4/POP3 max content length for reading stream

## [3.10.181] – 2026-11-20
- Fehler in infinity.regEx.Replace behoben
- Fehler im Mailparser in Zusammenhang mit In-Reply-To Feldern

## [3.10.180] – 2026-11-18
- FromRuntime löst den JS-Fehler nicht mehr innerhalb des except-Blocks aus. JS_Error springt per longjmp heraus, dadurch gab die RTL unter Linux ihre Exception-Plätze nie frei. Davon gibt es nur 16 pro Thread, danach folgte Runtime-Fehler 231. Beim Beenden kam es außerdem zur Zugriffsverletzung in _Halt0. Neu ist RaisePending(State) nach jedem try..except, umgestellt an 335 Stellen in 30 Units. Mit ClearThread werden die threadvar-Strings beim Thread-Ende aufgeräumt. Fehlermeldungen gehen jetzt über '%s' hinaus, % in Meldungen ist dadurch unschädlich.
- Die Ausgabe wird nur noch bis zum #0 von fgets gelesen, vorher kam der ganze Puffer samt Resten früherer Zeilen mit. Umgewandelt wird erst am Ende als UTF-8. Der Exit-Code ist jetzt der echte Wert aus pclose statt immer 0.
- Nach dem Verdichten wird die ID-Liste sortiert, und doppelte IDs werden entfernt. Vorher fand die Binärsuche vorhandene IDs nicht mehr, es entstanden doppelte Einträge, und gelöschte blieben stehen. Beim Öffnen wird jetzt geprüft, ob die IDs streng aufsteigen. Ist das nicht der Fall, wird die Datenbank automatisch neu aufgebaut.
- /proc/meminfo, /proc/self/status und /proc/uptime werden vollständig gelesen (ReadProcFile). Diese Dateien melden die Größe 0, deshalb hat LoadFromFile nichts gelesen. Am auffälligsten war das bei processMemory.
- move ersetzt jetzt eine vorhandene Zieldatei wie unter Windows. Dafür nutzt die Runtime libc rename, über Dateisystemgrenzen hinweg Kopieren und Löschen. Vorher scheiterte TFile.Move, wenn das Ziel schon existierte.

## [3.10.175] – 2026-11-18
- infinity.version, terminate(exitCode?), os.memoryTotal/memoryFree/processMemory/uptime, os.environment(name) und die Korrektur von os.platforms
- directory.freeSpace(path) und totalSpace(path); Windows über GetDiskFreeSpaceEx, Linux über statvfs
- process.which(name): sucht in PATH, unter Windows mit den Endungen aus PATHEXT
- fts.count(ns), vectordb.count(ns), dazu TIFVectorDb.Count ohne gelöschte Plätze
- infinity.file.getMode(name) und infinity.file.setMode(name, mode).
- fixed rsa functions

## [3.10.173] – 2026-11-17
- Fehlerhafter ZIP-Header, den strenge Programme ablehnten

## [3.10.172] – 2026-11-17
- Session-Cookie SID: Es wird jetzt mit HttpOnly und SameSite=Lax gesetzt. Secure kommt dazu, wenn die Anfrage per HTTPS kam, direkt oder über einen Proxy mit X-Forwarded-Proto: https. Hinter nginx muss dieser Header gesetzt sein. Eure Vorlage in resources/nginx setzt ihn derzeit nicht.
- Umleitung /web/x?… → /web/x/?…: Der Teil nach dem ? bleibt jetzt erhalten, im SPA-Handler und im Handler für statische Dateien.

## [3.10.171] – 2026-11-02
- Fixed dead lock in memory storage

## [3.10.168] – 2026-06-15
- Added Imap4 client
- Fixed bugs

## [3.10.164] – 2026-05-05
- Updated MuJS engine to latest version 1.3.9
- Updated UniDac database components
- Optimized VectorDB, Fulltext Search
- Fixed bugs in Mail components

## [3.9.158] – 2026-02-08
- Updated MuJS engine, optimized performance
- Updated and completed documentation, including architecture overview, benchmarks etc.
- Updated VSCode debugger extension to newest packages and VSCode extension API version, fixed debugger errors

## [3.9.157] – 2026-02-07
- VectorDB and fulltext search optimized heavily
- Changed from TFileStream to TBufferedFileStream
- Added use of mapped memory file for Win64 and Linux64 target for faster sequential read
- Multithreaded parallel search
- Optional use of IVF (inverted file index) clustering for O(n/k) search instead of O(n) brute-force search
- Introduced SIMD AVX, AVX2, AVX-512 for vector operations

## [3.8.153] – 2026-01-15
- Allow custom content type, content text or binary files for response in REST and JSON-RPC requests.

## [3.8.152] – 2026-01-15
- Fixed issue #5

## [3.8.151] – 2026-01-14
- Removed UI features
- Removed win-x86 32bit target
- Updated MuJS to the latest stable version 1.3.8
- Added strict data model type checking for REST / JSON-RPC endpoints

 **Breaking changes:** Async mode for HTTP client instances is no longer available due to removed UI features

## [3.7.145] – 2025-06-30
- Fixed issue with email parser

## [3.6.143] – 2025-01-28
- Fixed issue with memory cursor valueAsNumber in conjunction with memory increment/decrement

## [3.6.142] – 2024-12-19
- Fixed issue with service

## [3.5.141] – 2024-10-22
- Support multipart formdata content from string and stream
- Backport for simplified wine compatible windows service controller service

## [3.4.139] – 2024-09-05
- Added support for text and binary blob field handling for infinity.database
- Setting text blob can be achieved by using db.setParamValue('blob', 'longstringgoeshere')
- Setting binary blob can be achieved by using with stream db.setParamValue('blob', myStream)
- Getting text blob by db.result('blob'), same as any string or varchar database field
- Getting binary blob by db.resultToStream('blob', myStream)
- Introducing new database function **resultToStream(field: number|string, stream: infinity.stream): void;**
- Important notice: After using stream supporting functions for queries it can be necessary to reset the stream position pointer!

## [3.3.138] – 2024-07-29
- added new crypto function hashAndSign(value: string, privateKey: string, algorithm?: infinity.crypto.algorithm): string;
- added new crypto function hashAndVerify(value: string, publicKey: string, signature: string, algorithm?: infinity.crypto.algorithm): boolean;

## [3.2.136] – 2024-07-25
- Optional parameter "outputFormat" added to infinity.md5, infinity.sha256 and infinity.sha512 functions
- Property "logFile" added to http client object, if set to a valid filename, all network traffic will be logged into this file

## [3.1.134] – 2024-07-04
- PDFium Update 7.3
- Removed macOS target from project
- Updated SSL libraries
- Added vectorDb
- Fixed issue #3

## [3.0.130] – 2024-02-05
- PDFium Update 7.2
- Fixed bug in HTTP Server with empty header requests
- Allow Response content in HTTP redirect calls

## [3.0.128] – 2023-12-06
- MuJS Update version 1.3.4
- Fix XML parse error

## [3.0.126] – 2023-12-05
- OpenSSL Libraries Update
- Intel TBB Memory Manager Update
- Handling for optional parameters in REST API fixed
- Added new parameter stripNameSpaces in XML parse function

## [3.0.122] – 2023-12-04
- Further improvements for HTTP & SCGI Server network performance

## [3.0.121] – 2023-08-18
- Further improvements for REST/JSON-RPC error handling

## [3.0.120] – 2023-08-18
- Internal change for session ID key from ID to SID. This provides better REST compatibility (cookie name and query parameter are now called SID)

- Improved error handling for REST/JSON-RPC API interfaces. You can now throw an error object or a simple string as before. Example: throw {code: 404, message: 'User not found'};

## [3.0.118] – 2023-07-10
- NULL value for database query parameter added, example: db.setParamValue('fieldname', null);

## [3.0.117] – 2023-06-29
