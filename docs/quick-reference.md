# INFINITY.JS Quick Reference Card

A concise reference for common INFINITY.JS operations and patterns.

---

## Project Setup

### Basic Project Structure
```
project/
  ts/              # TypeScript source files
    main.ts        # Entry point
    services/      # Service modules
  js/              # Compiled JavaScript (output)
  web/             # Static web content (optional)
  tsconfig.json    # TypeScript configuration
```

### TypeScript Configuration (tsconfig.json)
```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["es5"],
    "module": "none",
    "outDir": "js/",
    "emitBOM": true,
    "sourceMap": true
  },
  "include": [
    "../../resources/infinity.d.ts",
    "**/*"
  ]
}
```

### Running Your Application
```bash
# Windows
dist\bin\win-x64\infinity.exe -console js/main.js

# Linux
dist/bin/linux-x64/infinity -console js/main.js

# With debugging (port 9090)
infinity.exe -debug js/main.js
```

---

## Core Runtime

### Module Loading
```typescript
infinity.loadModule('infinity.http');
infinity.loadModule('infinity.database');
infinity.loadModule('infinity.crypto');
infinity.loadModule('infinity.fileSystem');
```

### File Inclusion
```typescript
// Include compiled JavaScript files
infinity.include('core/database.js');
infinity.include('services/users.js');
```

### Runtime Control
```typescript
// Check termination flag
while (!infinity.terminated) {
  infinity.sleep(250);  // Sleep 250ms
}

// Terminate application
infinity.terminate();

// Garbage collection
infinity.gc();

// Process events (for UI)
infinity.processEvents();
```

### Important Paths
```typescript
infinity.current.root   // Main program folder
infinity.current.temp   // Temp folder
infinity.current.dir    // Current directory
infinity.current.file   // Current file
```

---

## File Operations

### File Operations
```typescript
infinity.loadModule('infinity.fileSystem');

// Check existence
infinity.file.exists('data.txt')

// Read file
let content = infinity.file.readString('data.txt', infinity.encoding.utf8);

// Write file
infinity.file.writeString('data.txt', 'content', infinity.encoding.utf8);

// Copy, move, delete
infinity.file.copy('src.txt', 'dst.txt');
infinity.file.move('old.txt', 'new.txt');
infinity.file.remove('file.txt');
```

### Directory Operations
```typescript
// List files
let files = infinity.directory.list('./', '*.txt', infinity.directory.filter.files);

// Create/remove directory
infinity.directory.create('newdir');
infinity.directory.remove('olddir', true); // recursive
```

### Path Utilities
```typescript
// Extract directory from path
let dir = infinity.fileName.extractDirectory('C:/path/to/file.txt');

// Extract filename
let name = infinity.fileName.extract('C:/path/to/file.txt', true); // strip extension

// Get extension
let ext = infinity.fileName.extension('file.txt');

// Expand relative path
let full = infinity.fileName.expand('../relative/path.txt');
```

---

## HTTP Server

### Basic Server Setup
```typescript
infinity.loadModule('infinity.http');

let server = new infinity.http.server(
  true,      // SSL
  false,     // Verify certificate
  true,      // Allow CORS
  true,      // Compress
  true,      // Access log
  443,       // Port
  1024,      // Max connections
  64,        // Pool size
  104857600, // Max content length (100MB)
  5.0        // Slow request time
);

// Static files
server.registerHandler(infinity.http.server.handler.staticFile, '/', '../web/');

// REST API
server.registerHandler(infinity.http.server.handler.rest, '/api/v1/rest');

// JSON-RPC
server.registerHandler(infinity.http.server.handler.jsonRpc, '/api/v1/json');

server.start();
```

### Type Definitions
```typescript
// Register custom types
server.registerTypes([
  // Enum
  {name: 'users.role', kind: 'enum', values: ['user = 1', 'admin = 2']},

  // Object with validation
  {name: 'users.user', kind: 'object', properties: [
    'id: number{0,}',           // Non-negative
    'username: string{3,32}',   // 3-32 chars
    'email: string{5,255}',     // Email length
    'role?: users.role'         // Optional enum
  ]},

  // Array
  {name: 'users.userList', kind: 'array', of: 'users.user'}
]);
```

### Service Registration
```typescript
server.registerService('users', 'users', 'services/users.js', [
  {
    name: 'login',
    params: ['username: string{3,32}', 'password: string{8,}'],
    result: 'object'
  },
  {
    name: 'get',
    params: ['id: number{1,}'],
    result: 'users.user',
    rest: 'get'
  },
  {
    name: 'add',
    params: ['user: users.user'],
    result: 'number',
    rest: 'post'
  }
]);
```

### Request/Response Access
```typescript
// In service methods with httpEnvironment: true
function upload(filename: string) {
  // Request data
  let contentType = infinity.http.request.contentType;
  let files = infinity.http.request.files;
  let cookies = infinity.http.request.cookies;

  // Response
  infinity.http.response.code = 200;
  infinity.http.response.contentType = 'application/json';
  infinity.http.response.setCookie('session', 'abc123');
}
```

### HTTP Client
```typescript
let client = new infinity.http.client();
client.timeout = 30000;
client.userAgent = 'MyApp/1.0';

// GET request
let response = client.get('https://api.example.com/data');

// POST JSON
client.contentType = 'application/json';
let result = client.post('https://api.example.com/users',
  JSON.stringify({name: 'John'}));

// Download file
client.getFile('https://example.com/file.zip', 'download.zip');

client.free();
```

---

## Database Operations

### Connection
```typescript
infinity.loadModule('infinity.database');

let db = new infinity.database();
try {
  // SQLite
  db.specificOptions['Direct'] = true;
  db.specificOptions['UseUnicode'] = true;
  db.connect(infinity.database.provider.sqlite, '', 0, 'database.db');

  // MySQL
  db.connect(infinity.database.provider.mysql, 'localhost', 3306, 'dbname', 'user', 'pass');

  // PostgreSQL
  db.connect(infinity.database.provider.postgresql, 'localhost', 5432, 'dbname', 'user', 'pass');

  // SQL Server
  db.connect(infinity.database.provider.sqlserver, 'localhost', 1433, 'dbname', 'user', 'pass');
} finally {
  db.free();
}
```

### Queries
```typescript
// Simple query
db.execute('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)');

// Parameterized query (prevents SQL injection!)
db.sql = 'SELECT * FROM users WHERE id = :id AND name = :name';
db.setParamValue('id', 1);
db.setParamValue('name', 'John');
db.execute();

// Fetch results
if (db.execute()) {
  while (!db.eof()) {
    let id = db.result('id');
    let name = db.result('name');
    console.log(id, name);
    db.next();
  }
}

// Single row as object
let user = db.rowObject();
```

### Transactions
```typescript
db.startTransaction(infinity.database.isolationLevel.readCommitted);
try {
  db.execute('UPDATE accounts SET balance = balance - 100 WHERE id = 1');
  db.execute('UPDATE accounts SET balance = balance + 100 WHERE id = 2');
  db.commit();
} catch (e) {
  db.rollback();
  throw e;
}
```

### NoSQL Operations
```typescript
infinity.loadModule('infinity.database');

// Create collection
infinity.noSql.create('users');

// Insert
let id = infinity.noSql.insert('users', {
  username: 'john',
  email: 'john@example.com',
  age: 30
});

// Find
let results = infinity.noSql.find('users',
  ['age', '>=', 18],  // Query
  'username',         // Order by
  infinity.noSql.orderDirection.ascending,
  0,                  // Offset
  10                  // Limit
);

// Update
infinity.noSql.update('users', id, {age: 31});

// Get by ID
let user = infinity.noSql.get('users', id);

// Remove
infinity.noSql.remove('users', id);
```

---

## Cryptography

### Hashing
```typescript
infinity.loadModule('infinity.crypto');

// MD5
let md5 = infinity.md5.hash('text', infinity.crypto.outputFormat.hex);

// SHA-256
let sha256 = infinity.sha256.hash('text', infinity.crypto.outputFormat.hex);

// SHA-512
let sha512 = infinity.sha512.hash('text', infinity.crypto.outputFormat.hex);

// HMAC
let hmac = infinity.sha256.hmac('text', 'secret-key', infinity.crypto.outputFormat.hex);
```

### Password Hashing
```typescript
// Hash password (bcrypt)
let hash = infinity.bcrypt.hash('password123', 10); // cost factor

// Verify password
let valid = infinity.bcrypt.verify('password123', hash);
```

### Encryption
```typescript
// AES-256
let encrypted = infinity.aes256.encrypt('secret data', 'password');
let decrypted = infinity.aes256.decrypt(encrypted, 'password');

// RSA
let keys = infinity.rsa.generateKeys(2048);
let encrypted = infinity.rsa.encrypt('data', keys.public);
let decrypted = infinity.rsa.decrypt(encrypted, keys.private);

// Digital signature
let signature = infinity.rsa.hashAndSign('data', keys.private,
  infinity.crypto.algorithm.sha256);
let valid = infinity.rsa.hashAndVerify('data', keys.public, signature,
  infinity.crypto.algorithm.sha256);
```

### Encoding
```typescript
// Base64
let encoded = infinity.base64.encode('text', infinity.encoding.utf8);
let decoded = infinity.base64.decode(encoded, infinity.encoding.utf8);

// URL encoding
let urlEncoded = infinity.url.encode('text with spaces');
let urlDecoded = infinity.url.decode(urlEncoded);

// Hex
let hex = infinity.hex.encode('text');
let text = infinity.hex.decode(hex);
```

---

## Multi-Threading

### Creating Threads
```typescript
infinity.loadModule('infinity.thread');

let thread = new infinity.thread('worker.js',
  infinity.thread.priority.normal,
  function(result, error) {
    console.log('Thread finished:', result, error);
  }
);

thread.start();

// Wait for completion or terminate
while (!infinity.terminated && !thread.terminated) {
  infinity.sleep(100);
}

thread.stop();
```

### Thread Script (worker.js)
```typescript
// Check thread termination
while (!infinity.threadTerminated) {
  // Do work
  infinity.sleep(100);
}

// Set result
infinity.thread.result = {status: 'completed', data: 123};
```

### Shared Memory
```typescript
infinity.loadModule('infinity.memory');

// Store data (thread-safe)
infinity.memory.putString('cache', 'key1', 'value');
infinity.memory.putNumber('cache', 'counter', 42);
infinity.memory.putBoolean('cache', 'flag', true);
infinity.memory.put('cache', 'user', {id: 1, name: 'John'});

// Retrieve data
let value = infinity.memory.getString('cache', 'key1');
let counter = infinity.memory.getNumber('cache', 'counter');
let user = infinity.memory.get('cache', 'user');

// Atomic operations
infinity.memory.increment('cache', 'counter', 1);
infinity.memory.decrement('cache', 'counter', 1);

// Check existence
if (infinity.memory.exists('cache', 'key1')) {
  // Key exists
}

// Remove
infinity.memory.remove('cache', 'key1');
infinity.memory.clear('cache'); // Clear namespace
```

### Locks (Read/Write)
```typescript
// Read lock (multiple readers allowed)
infinity.lock.beginRead('resource');
try {
  let value = infinity.memory.getNumber('data', 'value');
  console.log(value);
} finally {
  infinity.lock.endRead('resource');
}

// Write lock (exclusive)
if (infinity.lock.beginWrite('resource')) {
  try {
    let value = infinity.memory.getNumber('data', 'value');
    infinity.memory.putNumber('data', 'value', value + 1);
  } finally {
    infinity.lock.endWrite('resource');
  }
}
```

### Events
```typescript
infinity.loadModule('infinity.event');

// Register event handler
infinity.event.register('dataUpdated', function(params) {
  console.log('Data updated:', params);
});

// Send event
infinity.event.send('dataUpdated', {id: 1, value: 'new data'});

// Process event queue
infinity.event.processQueue();

// Unregister
infinity.event.unregister('dataUpdated');
```

---

## Session Management

### Sessions
```typescript
infinity.loadModule('infinity.session');

// Configure
infinity.session.secret = 'your-secret-key';
infinity.session.expires = 3600; // 1 hour in seconds

// Create session
let sessionData = {
  userId: 1,
  username: 'john',
  role: 'admin'
};
let sessionId = infinity.session.start(sessionData,
  infinity.session.algorithm.hs256);

// Get session (from cookie/token)
let session = infinity.session.get(infinity.session.algorithm.hs256);
if (session) {
  console.log('User:', session.username);
}

// Update session
session.lastActivity = Date.now();
infinity.session.put(session);

// Remove session
infinity.session.remove(sessionId);
```

---

## Email

### Send Email (SMTP)
```typescript
infinity.loadModule('infinity.smtp');

let smtp = new infinity.smtp.client();
smtp.host = 'smtp.example.com';
smtp.port = 587;
smtp.username = 'user@example.com';
smtp.password = 'password';
smtp.authMode = infinity.smtp.client.authMode.sasl;
smtp.encryptMode = infinity.smtp.client.encryptMode.sslTls;

// Create mail
infinity.loadModule('infinity.mail');
let mail = new infinity.mail();
mail.from = 'sender@example.com';
mail.recipients = ['recipient@example.com'];
mail.subject = 'Test Email';
mail.contentText = 'Hello World!';

smtp.connect();
smtp.sendMail(mail);
smtp.disconnect();

smtp.free();
mail.free();
```

---

## Data Processing

### JSON
```typescript
// Parse
let obj = JSON.parse('{"name":"John","age":30}');

// Stringify
let json = JSON.stringify({name: 'John', age: 30});
```

### XML
```typescript
infinity.loadModule('infinity.xml');

// Parse XML
let obj = infinity.xml.parse('<root><item>value</item></root>');

// Generate XML
let xml = infinity.xml.stringify({root: {item: 'value'}});
```

### Regular Expressions
```typescript
infinity.loadModule('infinity.regEx');

// Match
let matches = infinity.regEx.match('\\d+', 'test 123',
  [infinity.regEx.option.caseLess]);

// Replace
let result = infinity.regEx.replace('\\d+', 'test 123', 'XXX');

// Extract matches
let matches = infinity.regEx.matchList('(\\w+)@(\\w+\\.\\w+)',
  'user@example.com');
```

### Template Engine
```typescript
infinity.loadModule('infinity.template');

let tmpl = new infinity.template('../templates/');
tmpl.vars = {
  title: 'My Page',
  users: [{name: 'John'}, {name: 'Jane'}]
};

let html = tmpl.render();
tmpl.free();
```

---

## Utilities

### Date/Time
```typescript
infinity.loadModule('infinity.date');

// Current timestamp
let now = infinity.date.now('Europe/Berlin');

// Format date
let formatted = infinity.date.formatLocal('dd.mm.yyyy hh:nn:ss', now);

// Time zones
let zones = infinity.date.listTimeZones();

// Convert between zones
let local = infinity.date.toLocalTime('America/New_York', utcTimestamp);
let utc = infinity.date.toUniversalTime('America/New_York', localTimestamp);
```

### Compression
```typescript
infinity.loadModule('infinity.zip');

// ZIP file
let zip = new infinity.zip.file();
zip.open('archive.zip', infinity.zip.file.mode.write);
zip.add('local-file.txt', 'archive-name.txt');
zip.close();
zip.free();

// ZLIB
let compressed = infinity.zlib.compress('data');
let extracted = infinity.zlib.extract(compressed);
```

### Image Processing
```typescript
infinity.loadModule('infinity.image');

let img = new infinity.image();
img.loadFromFile('photo.jpg');

// Resize
img.rescale(800, 600, infinity.image.filter.lanczos3);

// Rotate
img.rotate(90);

// Convert
img.convertTo24Bits();

img.saveToFile('output.jpg', infinity.image.flag.jpeg_qualitygood);
img.free();
```

### PDF
```typescript
infinity.loadModule('infinity.pdf');

let pdf = new infinity.pdf();
pdf.loadFromFile('document.pdf');

console.log('Pages:', pdf.pageCount);

// Extract text
let text = pdf.text;

// Render page to image
pdf.pageNumber = 1;
pdf.renderPage('page1.jpg', 0, 0, 800, 1000);

pdf.free();
```

### Process Execution
```typescript
infinity.loadModule('infinity.process');

let result = infinity.process.start(
  'program.exe',
  'arg1 arg2',
  true,   // Wait for completion
  30000   // Timeout (ms)
);

if (result.success) {
  console.log('Output:', result.output);
  console.log('Exit code:', result.exitCode);
} else {
  console.error('Error:', result.error);
}
```

---

## Validation Syntax Reference

### Number Constraints
```typescript
'id: number'           // Any number
'id: number{0,}'       // Non-negative (>= 0)
'id: number{1,}'       // Positive (>= 1)
'age: number{0,150}'   // Range 0-150
'score: number{,100}'  // Maximum 100
```

### String Constraints
```typescript
'name: string'             // Any string
'name: string{1,}'         // Non-empty
'username: string{3,32}'   // Length 3-32
'email: string{5,255}'     // Length 5-255
'code: string{6,6}'        // Exactly 6 chars
```

### Optional Properties
```typescript
'email?: string{5,255}'    // Optional email
'age?: number{0,150}'      // Optional age
'role?: users.role'        // Optional enum
```

### Custom Types
```typescript
'user: users.user'         // Custom object type
'role: users.role'         // Custom enum type
'ids: users.idList'        // Custom array type
```

---

## Best Practices

### Resource Management
```typescript
// Always free objects with free() method
let database = new infinity.database();
try {
  // Use database
} finally {
  database.free();  // Ensures cleanup
}
```

### SQL Injection Prevention
```typescript
// NEVER do this:
db.execute('SELECT * FROM users WHERE id = ' + userId); // UNSAFE!

// ALWAYS use parameterized queries:
db.sql = 'SELECT * FROM users WHERE id = :id';
db.setParamValue('id', userId);
db.execute();
```

### Thread Safety
```typescript
// Use locks for shared data
infinity.lock.beginWrite('resource');
try {
  // Modify shared data
} finally {
  infinity.lock.endWrite('resource');
}
```

### Error Handling
```typescript
try {
  // Operations that might fail
  database.connect(...);
  database.execute(...);
} catch (error) {
  console.error('Database error:', error);
  // Handle error appropriately
} finally {
  // Cleanup
  if (database) {
    database.disconnect();
    database.free();
  }
}
```

### Graceful Termination
```typescript
// Main loop pattern
while (!infinity.terminated) {
  // Check termination frequently
  infinity.sleep(250);  // Short sleep intervals
}

// Cleanup on exit
server.stop();
database.disconnect();
```

---

## Common Patterns

### HTTP Server with Database
```typescript
infinity.loadModule('infinity.http');
infinity.loadModule('infinity.database');

let server = new infinity.http.server(false, false, true, false, false, 8080);
server.registerHandler(infinity.http.server.handler.rest, '/api');
server.registerService('users', 'users', 'services/users.js', [
  {name: 'list', result: 'array'},
  {name: 'get', params: ['id: number{1,}'], result: 'object'}
]);

server.start();

while (!infinity.terminated) {
  infinity.event.processQueue();
  infinity.sleep(25);
}

server.stop();
```

### Scheduled Tasks
```typescript
infinity.loadModule('infinity.scheduler');

let scheduler = new infinity.scheduler();

// Run every 10 seconds: */10 * * * * * *
// Cron format: second minute hour day month weekday year
scheduler.add('backup', '0 0 * * * * *', 'tasks/backup.js',
  infinity.scheduler.priority.normal);

while (!infinity.terminated) {
  scheduler.processTasks();
  infinity.sleep(250);
}

scheduler.free();
```

### Full-Text Search
```typescript
infinity.loadModule('infinity.fts');

// Open index
infinity.fts.open('documents');

// Add documents
infinity.fts.add('documents', 1, 0, {
  title: 'Document Title',
  content: 'Document content text...'
});

// Search
let results = infinity.fts.find('documents', 'search terms', 0, 10);
for (let result of results) {
  console.log('ID:', result.id, 'Relevance:', result.relevance);
}
```

### Vector Search (AI/ML)
```typescript
infinity.loadModule('infinity.vectordb');

// Open database
infinity.vectordb.open(
  'embeddings',  // namespace
  384,           // dimensions
  100000,        // max items
  2,             // parallel threads
  0.3,           // compact threshold
  true,          // normalize
  infinity.vectordb.deleteStrategy.firstId,
  true,          // enable IVF
  100,           // IVF clusters
  5              // IVF probe
);

// Add vector
infinity.vectordb.add('embeddings', 1, [0.1, 0.5, 0.3, ...]); // 384 dims

// Search similar
let results = infinity.vectordb.search('embeddings', queryVector, 0.7, 10);
```

---

## Additional Resources

- **Full API Documentation**: [api/index.md](api/index.md)
- **Getting Started Guide**: [getting-started/index.md](getting-started/index.md)
- **Server Example Tutorial**: [example/index.md](example/index.md)
- **Concepts**: [concepts/index.md](concepts/index.md)
- **Type Definitions**: `dist/bin/resources/infinity.d.ts`
- **Examples**: `dist/bin/examples/`

---

*For detailed documentation on any topic, refer to the full API reference.*
