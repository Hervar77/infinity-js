# INFINITY.JS

**A persistent JavaScript server runtime with real multi-threading, shared memory and a large set of built-in native modules.**

[![Latest release](https://img.shields.io/github/v/release/Hervar77/infinity-js?label=release)](https://github.com/Hervar77/infinity-js/releases/latest)
[![License: MIT](https://img.shields.io/badge/binaries-MIT-blue)](LICENSE)
![Platforms](https://img.shields.io/badge/platforms-Windows%20x64%20%7C%20Linux%20x64-lightgrey)
[![Documentation](https://img.shields.io/badge/docs-online-brightgreen)](https://hervar77.github.io/infinity-js/)
[![TypeScript definitions](https://img.shields.io/badge/TypeScript-definitions%20included-3178c6)](https://hervar77.github.io/infinity-js/)

INFINITY.JS runs your JavaScript (or TypeScript compiled to ES5) as a long-running server process. Unlike
event-loop runtimes, it gives you real operating-system threads, memory shared between them, and native modules for
HTTP, mail, databases, PDF, images, full-text and vector search – all in a single executable without a package
manager.

📖 **Documentation:** [hervar77.github.io/infinity-js](https://hervar77.github.io/infinity-js/) ·
⬇️ **Download:** [latest release](https://github.com/Hervar77/infinity-js/releases/latest) ·
💬 **Questions:** [Discussions](https://github.com/Hervar77/infinity-js/discussions)

> This repository contains the documentation and the release notes. The **release archive** contains the binaries,
> examples and type definitions. The engine source code is not public at this time. The binaries are free to use – privately and commercially – under the MIT license. See
> [SOURCE-PROMISE.md](SOURCE-PROMISE.md) for our binding commitment to publish the source code.

---

## Why INFINITY.JS

- **Threads, not callbacks** – start worker threads from JavaScript, pass events between them and share data
  through `infinity.memory` and the in-memory `infinity.noSql` store. Write straightforward synchronous code.
- **Batteries included** – servers and clients for HTTP/1.1, HTTP/2, SMTP, POP3, IMAP4 and SCGI, database access,
  PDF, image processing, full-text search and a vector database are part of the runtime.
- **Persistent process** – your application stays in memory, keeps caches warm and runs scheduled tasks. Scripts and
  bytecode are cached for fast startup.
- **One folder deployment** – copy the runtime and your scripts, start one executable. Runs as a console program, a
  Windows service or a systemd unit.
- **TypeScript ready** – complete type definitions (`infinity.d.ts`) for code completion and type checking.
- **Debuggable** – built-in remote debugger with a Visual Studio Code extension.
- **Extensible** – write native extensions in C or Delphi.

**Typical uses:** REST and JSON-RPC backends, business and intranet applications, mail processing (SMTP, POP3,
IMAP, CalDAV/CardDAV), document services with PDF, images and full-text or vector search, and long-running
scheduled jobs – on Windows servers and Linux alike.

## In production

INFINITY.JS powers **speedDesk**, a document and email management system with
OCR, full-text search, an AI assistant, IMAP import and a REST/JSON-RPC API – running on a single INFINITY.JS
process.

## Quick start

1. Download `infinity.zip` from the [latest release](https://github.com/Hervar77/infinity-js/releases/latest) and
   unpack it.
2. Create `hello/main.js` next to the runtime folder:

   ```js
   infinity.loadModule('infinity.http');

   // HTTP server on port 8080 – see the documentation for all constructor options
   var http = new infinity.http.server(false, false, false, false, true, 8080, 1024, 64, 1024 * 1024, 5.0);
   http.registerHandler(infinity.http.server.handler.custom, '/', '/hello.js');
   http.start();

   try {
     while (!infinity.terminated) {
       infinity.event.processQueue();
       infinity.sleep(25);
     }
   } finally {
     http.stop();
   }
   ```

3. Create `hello/hello.js`, which runs for every request:

   ```js
   infinity.http.response.contentType = 'text/plain; charset="utf-8"';
   infinity.http.response.encoding = infinity.encoding.utf8;
   infinity.http.response.contentText = 'Hello from INFINITY.JS!';
   ```

4. Start it and open <http://localhost:8080>:

   ```bash
   # Windows
   win-x64\infinity.exe -console ../hello/main.js

   # Linux
   chmod +x linux-x64/infinity
   linux-x64/infinity -console ../hello/main.js
   ```

More complete programs are in the `examples` folder of the release archive.

## Built-in modules

Modules are loaded on demand with `infinity.loadModule('infinity.<name>')`. Run `infinity -listModules` to see all
modules and extensions of your build.

| Area | Modules |
|---|---|
| Web | `http` (server and client, static files, REST and JSON-RPC handlers, sessions), `http2`, `dav` (CalDAV/CardDAV client), `scgi`, `session`, `template`, `html` (parser) |
| Mail | `smtp` (server and client), `pop3` (server and client), `imap4` (client), `mail` (MIME messages), `mimeType` |
| Data | `database` (SQLite, MySQL/MariaDB, PostgreSQL, SQL Server, Oracle, InterBase/Firebird, ODBC and more), `noSql` (in-memory store with queries), `fts` (full-text search), `vectordb` (vector search), `list`, `iniFile`, `xml`, `ical` (iCalendar, recurring events), `vcard` |
| Documents | `pdf` (render, text, draw), `image` (convert, resize, rotate) |
| Concurrency | `thread`, `memory` (shared between threads), `scheduler` (cron-like tasks), `process` |
| System | `fileSystem`, `stream`, `zip`, `zlib`, `encoding`, `date`, `crypto` (SHA, AES-256, RSA, bcrypt, random), `regEx`, `service` |

Always available without `loadModule`: `infinity.event` (event queue between threads), `infinity.lock`,
`infinity.include`, `infinity.sleep`, `infinity.terminated` and the `infinity.current` information.

Scripts are ECMAScript 5. Write modern code in TypeScript and compile it with `"target": "es5"`.

## TypeScript

Reference the type definitions from the release in your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["es5"],
    "module": "none",
    "outDir": "js/",
    "sourceMap": true
  },
  "include": ["../resources/infinity.d.ts", "ts/**/*"]
}
```

Split larger programs into files and include them at runtime with `infinity.include('services/users.js')` (paths
relative to the main script).

## Command line

```
infinity [options] [scriptfile]
```

| Option | Description |
|---|---|
| `-console` | Run as console application with standard output |
| `-interactive` | Interactive mode with standard output |
| `-listModules` | List all available runtime modules and extensions |
| `-debug` | Start with the remote debug server |
| `-port <n>` | Debugger TCP port (default 9090, value as separate argument: `-port 9091`) |
| `-paused` | Start the debugger paused |
| `-disableScriptCache` | Reload modified script files from disk |
| `-disableOpcodeCache` | Disable bytecode caching |
| `-disableLogFile` | No log file output |
| `-disableHeader` | No startup header |
| `-reportMemoryLeaks` | Report memory leaks on exit |
| `-help`, `-h`, `-?` | Show help |

## Configuration

On first start, copy `infinity.default.ini` to `infinity.ini` next to the executable. It controls the log file
(rotation, retention, level), additional MIME types and optional crash reporting (off by default). Your application
can read its own settings with `infinity.iniFile`.

## Running as a service

**Linux (systemd)** – example unit `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My INFINITY.JS application
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/myapp/linux-x64
ExecStart=/opt/myapp/linux-x64/infinity ../app/js/main.js
Restart=always
RestartSec=5
User=myapp
LimitNOFILE=49152

[Install]
WantedBy=multi-user.target
```

**Windows** – use `infinity.service.exe` and install it as a Windows service (`infinity.service.exe /install`,
remove with `/uninstall`, run as administrator). The service always starts `../app/js/main.js` relative to the
`win-x64` folder, so put your application into an `app` folder next to it. Copy `infinity.service.default.ini` to
`infinity.service.ini` to set the service name, display name, start type and dependencies, plus the log file and
MIME type settings.

Check `infinity.terminated` in your main loop so the service stops cleanly.

## Debugging with Visual Studio Code

Install the extension from `tools/vscode/infinity-*.vsix` in the release (*Extensions → … → Install from VSIX*).
VS Code can launch your program in the debugger directly (`F5`) or attach to a runtime started with `-debug`.
Breakpoints in JavaScript and TypeScript (source maps), stepping, call stack, threads, variables and break on
exceptions are supported. Source code, options and releases:
[infinity-vscode-extension](https://github.com/Hervar77/infinity-vscode-extension).

The debug port has no authentication – use `-debug` only for development and never expose the port publicly.

## Native extensions

Extensions are shared libraries placed in the `extensions` folder next to the executable. Templates for C and Delphi,
including the `libmujs` headers, are in the `extensions` folder of the release archive.

## Platforms

| Platform | Status |
|---|---|
| Windows x64 | Supported (requires the Visual C++ Redistributable, included in the release under `redist`) |
| Linux x64 | Supported: Ubuntu 24.04 LTS or newer (glibc 2.38 or newer) |

## License

- The INFINITY.JS **binaries**, examples and type definitions are licensed under the [MIT License](LICENSE). You may
  use, copy and redistribute them free of charge, including in commercial products and hosted services.
- INFINITY.JS ships with third-party components under their own licenses, see
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Their full license texts are in the `licenses` folder of the
  release archive.
- The engine source code is not published yet. [SOURCE-PROMISE.md](SOURCE-PROMISE.md) describes when it will be
  released under the MIT License.

## Security

Please report vulnerabilities privately, see [SECURITY.md](SECURITY.md).

The certificate and key in `resources` of the release archive (`infinity.crt`, `infinity.key`) are self-signed and
publicly known. Use them only for tests and the examples; for any real server use your own certificate.

## Credits

Created and maintained by **Tobias Frie**. Many thanks to **Robert Rosendahl** for his ideas and support in the
conceptual design.
