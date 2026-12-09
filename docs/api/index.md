# API Reference

The API reference lists and describes all namespaces of the INFINITY.JS runtime with their classes, interfaces, functions and enums.

## Always Available

The following namespaces are part of the runtime itself. They can be used without loading a module:

- **[console](console.md)** - Console and log file output
- **[infinity](infinity.md)** - Core runtime functions (`include()`, `loadModule()`, `sleep()`, `terminate()`, `terminated`, `version`, ...)
- **[infinity.current](infinity.current.md)** - Paths of the runtime, the main program, the temp folder and the current script
- **[infinity.os](infinity.os.md)** - Operating system information
- **[infinity.event](infinity.event.md)** - Event queue for the communication between threads
- **[infinity.lock](infinity.lock.md)** - Named read/write locks for thread synchronization
- **[infinity.encoding](infinity.encoding.md)** - Character encodings (enum) and the functions `toString()` and `convert()`
- **[infinity.fileMode](infinity.fileMode.md)** - File access modes (enum)

## Modules

All other namespaces are provided by runtime modules. Load a module with `infinity.loadModule()` before you use its namespaces:

```typescript
infinity.loadModule('infinity.crypto');
let hash = infinity.sha256.hash('text', infinity.crypto.outputFormat.hex);
```

Some modules provide more than one namespace:

| Module | Namespaces |
|--------|------------|
| `infinity.crypto` | [crypto](infinity.crypto.md), [aes256](infinity.aes256.md), [bcrypt](infinity.bcrypt.md), [md5](infinity.md5.md), `sha1` (`hmac()` only), [sha256](infinity.sha256.md), [sha512](infinity.sha512.md), [rsa](infinity.rsa.md), [random](infinity.random.md) |
| `infinity.database` | [database](infinity.database.md) |
| `infinity.date` | [date](infinity.date.md) |
| `infinity.dav` | [dav](infinity.dav.md) |
| `infinity.encoding` | [base64](infinity.base64.md), [hex](infinity.hex.md), [url](infinity.url.md), [quotedPrintable](infinity.quotedPrintable.md) |
| `infinity.fileSystem` | [file](infinity.file.md), [directory](infinity.directory.md), [fileName](infinity.fileName.md) |
| `infinity.fts` | [fts](infinity.fts.md) |
| `infinity.html` | [html](infinity.html.md) |
| `infinity.http` | [http](infinity.http.md) |
| `infinity.http2` | [http2](infinity.http2.md) |
| `infinity.ical` | [ical](infinity.ical.md) |
| `infinity.image` | [image](infinity.image.md) |
| `infinity.imap4` | [imap4](infinity.imap4.md) |
| `infinity.iniFile` | [iniFile](infinity.iniFile.md) |
| `infinity.list` | [list](infinity.list.md) |
| `infinity.mail` | [mail](infinity.mail.md) |
| `infinity.memory` | [memory](infinity.memory.md) |
| `infinity.mimeType` | [mimeType](infinity.mimeType.md) |
| `infinity.noSql` | [noSql](infinity.noSql.md) |
| `infinity.pdf` | [pdf](infinity.pdf.md) |
| `infinity.pop3` | [pop3](infinity.pop3.md) |
| `infinity.process` | [process](infinity.process.md) |
| `infinity.regEx` | [regEx](infinity.regEx.md) |
| `infinity.scgi` | [scgi](infinity.scgi.md) |
| `infinity.scheduler` | [scheduler](infinity.scheduler.md) |
| `infinity.service` | [service](infinity.service.md) |
| `infinity.session` | [session](infinity.session.md) |
| `infinity.smtp` | [smtp](infinity.smtp.md) |
| `infinity.stream` | [stream](infinity.stream.md) |
| `infinity.template` | [template](infinity.template.md) |
| `infinity.thread` | [thread](infinity.thread.md) |
| `infinity.vcard` | [vcard](infinity.vcard.md) |
| `infinity.vectordb` | [vectordb](infinity.vectordb.md) |
| `infinity.xml` | [xml](infinity.xml.md) |
| `infinity.zip` | [zip](infinity.zip.md) |
| `infinity.zlib` | [zlib](infinity.zlib.md) |

Run `infinity -listModules` to list all modules of your runtime, including the native [extensions](../concepts/extensions.md) found in the `extensions` folder.

## Namespaces by Topic

### Cryptography

- **[infinity.crypto](infinity.crypto.md)** - Shared cryptographic types and enumerations
- **[infinity.aes256](infinity.aes256.md)** - AES-256 encryption and decryption
- **[infinity.bcrypt](infinity.bcrypt.md)** - Password hashing with bcrypt
- **[infinity.md5](infinity.md5.md)** - MD5 hashing
- **[infinity.sha256](infinity.sha256.md)** - SHA-256 hashing
- **[infinity.sha512](infinity.sha512.md)** - SHA-512 hashing
- **[infinity.rsa](infinity.rsa.md)** - RSA encryption and digital signatures
- **[infinity.random](infinity.random.md)** - Random digits and character strings

### Data Storage

- **[infinity.database](infinity.database.md)** - SQL database connectivity (SQLite, MySQL/MariaDB, PostgreSQL, SQL Server, Oracle, InterBase/Firebird, ODBC, MongoDB and more)
- **[infinity.noSql](infinity.noSql.md)** - In-memory document store with queries
- **[infinity.memory](infinity.memory.md)** - Shared memory cache for multi-threading
- **[infinity.session](infinity.session.md)** - Session management with JWT support
- **[infinity.vectordb](infinity.vectordb.md)** - Vector database for semantic search and AI/ML applications

### File System

- **[infinity.file](infinity.file.md)** - File operations
- **[infinity.directory](infinity.directory.md)** - Directory operations
- **[infinity.fileName](infinity.fileName.md)** - File path manipulation
- **[infinity.stream](infinity.stream.md)** - Stream-based I/O
- **[infinity.iniFile](infinity.iniFile.md)** - INI file configuration

### Networking & Communication

- **[infinity.http](infinity.http.md)** - HTTP/HTTPS client and server
- **[infinity.http2](infinity.http2.md)** - HTTP/2 and WebSocket server
- **[infinity.dav](infinity.dav.md)** - CalDAV/CardDAV client (iCloud, Google, Nextcloud, ...)
- **[infinity.scgi](infinity.scgi.md)** - SCGI server for web server integration
- **[infinity.smtp](infinity.smtp.md)** - SMTP email client and server
- **[infinity.pop3](infinity.pop3.md)** - POP3 email client and server
- **[infinity.imap4](infinity.imap4.md)** - IMAP4 email client
- **[infinity.mail](infinity.mail.md)** - Email message parsing and composition

### Data Processing

- **[infinity.encoding](infinity.encoding.md)** - Character encodings and conversion
- **[infinity.base64](infinity.base64.md)** - Base64 encoding/decoding
- **[infinity.hex](infinity.hex.md)** - Hexadecimal encoding/decoding
- **[infinity.url](infinity.url.md)** - URL encoding/decoding
- **[infinity.quotedPrintable](infinity.quotedPrintable.md)** - Quoted-printable encoding
- **[infinity.zip](infinity.zip.md)** - ZIP archive operations
- **[infinity.zlib](infinity.zlib.md)** - ZLIB compression
- **[infinity.xml](infinity.xml.md)** - XML parsing and generation
- **[infinity.html](infinity.html.md)** - HTML parsing and conversion
- **[infinity.ical](infinity.ical.md)** - iCalendar parsing and generation, events and recurrence expansion
- **[infinity.vcard](infinity.vcard.md)** - vCard parsing and generation, contact view
- **[infinity.template](infinity.template.md)** - Template engine
- **[infinity.regEx](infinity.regEx.md)** - Regular expressions

### Image & Document Processing

- **[infinity.image](infinity.image.md)** - Image manipulation and processing
- **[infinity.pdf](infinity.pdf.md)** - PDF rendering, text extraction and manipulation

### Search & Indexing

- **[infinity.fts](infinity.fts.md)** - Full-text search engine
- **[infinity.vectordb](infinity.vectordb.md)** - Vector similarity search for AI/ML

### Multi-threading & Scheduling

- **[infinity.thread](infinity.thread.md)** - Multi-threading support
- **[infinity.scheduler](infinity.scheduler.md)** - Cron-like task scheduling
- **[infinity.lock](infinity.lock.md)** - Read/write locks for thread synchronization
- **[infinity.event](infinity.event.md)** - Event system for inter-thread communication

### Utilities

- **[infinity.date](infinity.date.md)** - Date/time operations with timezone support
- **[infinity.list](infinity.list.md)** - Enhanced array/list functionality
- **[infinity.mimeType](infinity.mimeType.md)** - MIME type detection
- **[infinity.os](infinity.os.md)** - Operating system information
- **[infinity.process](infinity.process.md)** - Process execution and management
- **[infinity.service](infinity.service.md)** - Windows service management

### Enumerations

- **[infinity.fileMode](infinity.fileMode.md)** - File access modes
- **[infinity.encoding](infinity.encoding.md)** - Character encodings
