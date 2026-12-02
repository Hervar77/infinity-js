# Troubleshooting Guide

This guide helps you diagnose and resolve common issues when developing with INFINITY.JS. Issues are organized by category with symptoms, causes, and solutions.

## Quick Diagnostic Checklist

Before diving into specific issues, run through this quick checklist:

- [ ] Is INFINITY.JS running the latest version?
- [ ] Are all required modules loaded with `infinity.loadModule()`?
- [ ] Are file paths relative to the main program folder?
- [ ] Is the console output showing any error messages?
- [ ] Have you checked file permissions?
- [ ] Is there enough disk space and memory?
- [ ] Are ports available (not used by other processes)?

## Installation and Setup Issues

### Runtime Won't Start

**Symptoms:**
- Double-clicking `infinity.exe` does nothing
- Process starts and immediately exits
- No console output

**Causes & Solutions:**

1. **Missing dependencies (Windows):**
   ```bash
   # Check for missing DLLs
   dumpbin /dependents infinity.exe
   ```
   Solution: Install Visual C++ Redistributables from Microsoft

2. **Permission denied (Linux/macOS):**
   ```bash
   # Error: Permission denied
   ```
   Solution:
   ```bash
   chmod +x infinity
   ./infinity -console js/main.js
   ```

3. **Missing console flag:**
   ```bash
   # Windows: No output visible
   infinity.exe js/main.js  # No console window
   ```
   Solution:
   ```bash
   infinity.exe -console js/main.js  # Shows console
   ```

### Module Not Found

**Symptoms:**
```
Error: Module 'infinity.http' not found
```

**Cause:** Module name typo or module not available in your INFINITY.JS version.

**Solution:**
```typescript
// Correct module names (case-sensitive)
infinity.loadModule('infinity.http');      // Correct
infinity.loadModule('infinity.HTTP');      // WRONG - case matters
infinity.loadModule('http');               // WRONG - needs full name
```

Check available modules in `dist/bin/resources/infinity.d.ts`

### Script File Not Found

**Symptoms:**
```
Error: Cannot find script file 'services/user.js'
```

**Causes & Solutions:**

1. **Wrong relative path:**
   ```typescript
   // Paths are relative to main program folder, not current file
   infinity.include('services/user.js');  // Correct
   infinity.include('../services/user.js');  // WRONG if already in root
   ```

2. **TypeScript not compiled:**
   ```bash
   # TypeScript files must be compiled to JavaScript first
   cd your-project
   tsc  # Compile TypeScript to JavaScript
   ```

3. **File extension required:**
   ```typescript
   infinity.include('services/user.js');  // Correct
   infinity.include('services/user');     // WRONG - extension required
   ```

## HTTP Server Issues

### Port Already in Use

**Symptoms:**
```
Error: Cannot bind to port 8080: Address already in use
```

**Diagnosis:**
```bash
# Windows
netstat -ano | findstr :8080

# Linux/macOS
lsof -i :8080
netstat -tulpn | grep :8080
```

**Solutions:**

1. **Kill existing process:**
   ```bash
   # Windows (replace PID with actual process ID)
   taskkill /PID 12345 /F

   # Linux/macOS
   kill -9 12345
   ```

2. **Use different port:**
   ```typescript
   let server = new infinity.http.server(false, false, false, false, false, 8081);
   ```

3. **Wait for socket timeout:**
   - Windows/Linux: Wait 30-60 seconds after stopping previous server
   - Or use `SO_REUSEADDR` (enabled by default in INFINITY.JS)

### SSL/TLS Certificate Errors

**Symptoms:**
```
Error: Cannot load SSL certificate
Error: SSL handshake failed
```

**Solutions:**

1. **Certificate file not found:**
   ```typescript
   // Check certificate paths
   console.info(infinity.current.root + 'ssl/cert.pem');
   console.info(infinity.current.root + 'ssl/key.pem');
   ```

2. **Certificate format issues:**
   - Ensure certificates are in PEM format
   - Check for proper line endings (LF, not CRLF)
   - Verify certificate chain is complete

3. **Self-signed certificate in development:**
   ```typescript
   // Disable certificate verification for testing only
   let server = new infinity.http.server(
       true,    // ssl
       false,   // verifyCertificate - disable for self-signed
       false, false, false, 443
   );
   ```

   **Warning:** Never disable certificate verification in production!

### High Latency / Slow Responses

**Symptoms:**
- Requests taking > 1 second
- Slow request warnings in logs
- Poor load test results

**Diagnosis:**
```typescript
// Enable slow request logging
let server = new infinity.http.server(
    false, false, false, false, true,
    8080, 2048, 64, 1024 * 1024,
    0.5  // slowRequestTime - log requests > 500ms
);
```

**Solutions:**

1. **Thread pool too small:**
   ```typescript
   // Before: poolSize = 8
   let server = new infinity.http.server(false, false, false, false, false,
       8080, 2048, 8);

   // After: Increase to match workload
   let server = new infinity.http.server(false, false, false, false, false,
       8080, 2048, 32);  // 4× more threads
   ```

2. **Database not using connection pooling:**
   ```typescript
   // Enable pooling for 5-10× speedup
   db.specificOptions['Pooling'] = true;
   db.specificOptions['MinPoolSize'] = 5;
   db.specificOptions['MaxPoolSize'] = 20;
   ```

3. **Not using transactions for batch operations:**
   ```typescript
   // Slow: 183× slower without transaction
   for (let i = 0; i < 1000; i++) {
       db.execute('INSERT INTO ...');
   }

   // Fast: Use transaction
   db.beginTransaction();
   for (let i = 0; i < 1000; i++) {
       db.execute('INSERT INTO ...');
   }
   db.commitTransaction();
   ```

4. **Compression overhead:**
   ```typescript
   // Disable compression if CPU-bound
   let server = new infinity.http.server(false, false, false,
       false,  // compress = false
       false, 8080);
   ```

### Connection Refused / Cannot Connect

**Symptoms:**
```
Error: Connection refused
Error: ECONNREFUSED
```

**Solutions:**

1. **Server not started:**
   ```typescript
   server.start();  // Don't forget to call start()!

   while (!infinity.terminated) {
       infinity.sleep(250);
   }
   ```

2. **Binding to localhost only:**
   ```typescript
   // If you need external access, ensure server binds to 0.0.0.0
   // (This is default behavior in INFINITY.JS)
   ```

3. **Firewall blocking:**
   ```bash
   # Windows: Allow through firewall
   netsh advfirewall firewall add rule name="INFINITY.JS" dir=in action=allow protocol=TCP localport=8080

   # Linux: Check firewall
   sudo ufw status
   sudo ufw allow 8080/tcp
   ```

### Memory Leaks / Growing Memory Usage

**Symptoms:**
- Memory usage constantly increasing
- Server slows down over time
- Out of memory errors after hours/days

**Diagnosis:**
```typescript
// Monitor memory usage
setInterval(() => {
    console.info('Memory: ' + infinity.memory.used() + ' MB');
}, 60000);
```

**Solutions:**

1. **Objects not freed:**
   ```typescript
   // Always free objects with free() method
   let db = new infinity.database();
   try {
       // Use database
   } finally {
       db.free();  // Critical: release resources
   }
   ```

2. **Accumulating arrays/objects:**
   ```typescript
   // Bad: Keeps growing
   let cache = [];
   server.onRequest = () => {
       cache.push(getData());  // Memory leak!
   };

   // Good: Limit cache size
   let cache = [];
   const MAX_CACHE = 1000;
   server.onRequest = () => {
       cache.push(getData());
       if (cache.length > MAX_CACHE) {
           cache.shift();  // Remove oldest
       }
   };
   ```

3. **Event handlers not unregistered:**
   ```typescript
   // Register handler
   infinity.event.register('myEvent', callback);

   // Unregister when done
   infinity.event.unregister('myEvent');
   ```

## Database Issues

### Connection Failed

**Symptoms:**
```
Error: Cannot connect to database
Error: Access denied for user
Error: Unknown database
```

**Solutions:**

1. **SQLite - File not found or no permissions:**
   ```typescript
   db.specificOptions['Direct'] = true;
   db.specificOptions['ForceCreateDatabase'] = true;  // Create if not exists

   let dbPath = infinity.current.root + '../database.db';
   console.info('Database path: ' + dbPath);  // Verify path
   db.connect(infinity.database.provider.sqlite, '', 0, dbPath);
   ```

2. **MySQL/PostgreSQL - Wrong credentials:**
   ```typescript
   // Check connection parameters
   db.connect(
       infinity.database.provider.mysql,
       'localhost',  // server
       3306,         // port
       'mydb',       // database name
       'username',   // username
       'password'    // password
   );
   ```

3. **MySQL - Server not running:**
   ```bash
   # Windows
   net start MySQL80

   # Linux
   sudo systemctl start mysql
   sudo systemctl status mysql
   ```

4. **PostgreSQL - Authentication failed:**
   ```bash
   # Check pg_hba.conf for authentication settings
   # Linux: /etc/postgresql/*/main/pg_hba.conf
   # Windows: C:\Program Files\PostgreSQL\*\data\pg_hba.conf
   ```

### Slow Queries

**Symptoms:**
- Queries taking seconds instead of milliseconds
- Database operations blocking server threads

**Diagnosis:**
```typescript
// Time queries
let start = Date.now();
db.execute('SELECT * FROM large_table WHERE ...');
console.info('Query time: ' + (Date.now() - start) + 'ms');
```

**Solutions:**

1. **Missing indexes:**
   ```typescript
   // Add indexes to frequently queried columns
   db.execute('CREATE INDEX idx_user_email ON users(email)');
   db.execute('CREATE INDEX idx_order_date ON orders(created_at)');

   // Check query plan (SQLite)
   db.execute('EXPLAIN QUERY PLAN SELECT * FROM users WHERE email = ?');
   ```

2. **Not using parameterized queries:**
   ```typescript
   // Slow: String concatenation, no query plan caching
   db.execute('SELECT * FROM users WHERE id = ' + userId);

   // Fast: Parameterized, enables caching
   db.sql = 'SELECT * FROM users WHERE id = :id';
   db.setParamValue('id', userId);
   db.execute();
   ```

3. **Large result sets:**
   ```typescript
   // Limit results
   db.sql = 'SELECT * FROM large_table LIMIT 100 OFFSET :offset';
   db.setParamValue('offset', page * 100);
   db.execute();
   ```

### Transaction Deadlocks

**Symptoms:**
```
Error: Lock wait timeout exceeded
Error: Deadlock detected
```

**Solutions:**

1. **Keep transactions short:**
   ```typescript
   // Bad: Long-running transaction
   db.beginTransaction();
   // ... lots of processing ...
   db.commitTransaction();

   // Good: Short transaction
   // ... do processing first ...
   db.beginTransaction();
   db.execute('UPDATE ...');
   db.execute('INSERT ...');
   db.commitTransaction();
   ```

2. **Consistent lock ordering:**
   ```typescript
   // Always lock resources in same order
   // Good: Always lock users before orders
   db.execute('SELECT * FROM users WHERE id = ? FOR UPDATE');
   db.execute('SELECT * FROM orders WHERE user_id = ? FOR UPDATE');
   ```

3. **Use appropriate isolation level:**
   ```typescript
   db.isolationLevel = infinity.database.isolationLevel.readCommitted;
   db.beginTransaction();
   // ... operations ...
   db.commitTransaction();
   ```

### Character Encoding Issues

**Symptoms:**
- Special characters appear as `?` or garbled
- Emoji not displaying correctly

**Solutions:**

1. **Set database encoding:**
   ```typescript
   // MySQL
   db.specificOptions['Charset'] = 'utf8mb4';  // Supports emoji
   db.specificOptions['UseUnicode'] = true;

   // SQLite
   db.execute('PRAGMA encoding = "UTF-8"');
   ```

2. **Connection encoding:**
   ```typescript
   // PostgreSQL
   db.specificOptions['ClientEncoding'] = 'UTF8';
   ```

## Multi-threading Issues

### Thread Won't Terminate

**Symptoms:**
- `thread.stop()` called but thread keeps running
- Application hangs on exit

**Cause:** Thread not checking `infinity.threadTerminated` flag.

**Solution:**
```typescript
// main.js
let thread = new infinity.thread('worker.js');
thread.start();
// Later...
thread.stop();  // Sets infinity.threadTerminated = true in thread

// worker.js - MUST check flag regularly
while (!infinity.threadTerminated) {  // Check flag!
    // Do work
    infinity.sleep(100);  // Don't sleep too long
}
```

**Prevention:**
```typescript
// Bad: Thread never checks flag
while (true) {  // WRONG - will never terminate
    // Work
}

// Good: Regular checks
while (!infinity.threadTerminated) {
    // Work
    infinity.sleep(100);  // Check every 100ms
}
```

### Race Conditions

**Symptoms:**
- Inconsistent results between runs
- Data corruption
- Occasional crashes

**Solutions:**

1. **Use shared memory for synchronization:**
   ```typescript
   infinity.loadModule('infinity.memory');

   // Thread 1: Write
   infinity.memory.putNumber('counters', 'requests', count);

   // Thread 2: Read
   let count = infinity.memory.getNumber('counters', 'requests');
   ```

2. **Use locks for critical sections:**
   ```typescript
   infinity.loadModule('infinity.lock');

   if (infinity.lock.tryLock('myResource', 5000)) {
       try {
           // Critical section - only one thread at a time
           let value = infinity.memory.getNumber('state', 'counter');
           value++;
           infinity.memory.putNumber('state', 'counter', value);
       } finally {
           infinity.lock.unlock('myResource');
       }
   }
   ```

3. **Use event system for communication:**
   ```typescript
   // Thread 1: Send event
   infinity.event.send('dataReady', { id: 123, data: 'test' });

   // Thread 2: Receive event
   infinity.event.register('dataReady', (params) => {
       console.info('Data received: ' + JSON.stringify(params));
   });

   while (!infinity.threadTerminated) {
       infinity.event.processQueue();  // Process events
       infinity.sleep(25);
   }
   ```

### Deadlock

**Symptoms:**
- Application hangs
- No CPU activity
- Threads waiting indefinitely

**Solution:**

1. **Use timeout on locks:**
   ```typescript
   // Bad: Wait forever (potential deadlock)
   infinity.lock.lock('resource1');

   // Good: Use timeout
   if (infinity.lock.tryLock('resource1', 5000)) {
       try {
           // Use resource
       } finally {
           infinity.lock.unlock('resource1');
       }
   } else {
       console.error('Could not acquire lock');
   }
   ```

2. **Consistent lock ordering:**
   ```typescript
   // Always acquire locks in same order across all threads
   // Good: Always lock A before B
   infinity.lock.lock('resourceA');
   infinity.lock.lock('resourceB');
   // Use resources
   infinity.lock.unlock('resourceB');
   infinity.lock.unlock('resourceA');
   ```

## Vector Database Issues

### Out of Memory

**Symptoms:**
```
Error: Out of memory
Error: Cannot allocate vector space
```

**Cause:** Vector database memory usage exceeds available RAM.

**Solutions:**

1. **Calculate memory requirements:**
   ```typescript
   // Memory per vector ≈ dimensions × 4 bytes × (1 + M/2)
   // For 384 dimensions, M=16:
   // ≈ 384 × 4 × (1 + 16/2) = 13,824 bytes ≈ 13.5 KB per vector

   // 1M vectors × 13.5 KB ≈ 13.5 GB RAM required
   ```

2. **Reduce vector dimensions:**
   ```typescript
   // Use dimensionality reduction (PCA, UMAP)
   // 384 dims → 128 dims = 3× less memory
   infinity.vectordb.open('index', 128, 1000000, ...);
   ```

3. **Use IVF for large datasets:**
   ```typescript
   // IVF uses less memory than HNSW for 10M+ vectors
   infinity.vectordb.open(
       'index',
       384,
       10000000,
       16,
       0.3,
       false,  // useHnsw = false (use IVF instead)
       infinity.vectordb.deleteStrategy.markDeleted,
       false,  // storeVectors = false (saves memory)
       200, 10
   );
   ```

### Poor Search Accuracy / Low Recall

**Symptoms:**
- Expected results not in top-k
- Recall < 0.90

**Solutions:**

1. **Increase efSearch:**
   ```typescript
   // Low accuracy: efSearch = 5
   infinity.vectordb.open('index', 384, 100000, 16, 0.3, true,
       infinity.vectordb.deleteStrategy.markDeleted, true, 200, 5);

   // Higher accuracy: efSearch = 20
   infinity.vectordb.open('index', 384, 100000, 16, 0.3, true,
       infinity.vectordb.deleteStrategy.markDeleted, true, 200, 20);
   ```

2. **Increase M parameter:**
   ```typescript
   // M = 32 for higher accuracy (uses more memory)
   infinity.vectordb.open('index', 384, 100000, 32, 0.3, true,
       infinity.vectordb.deleteStrategy.markDeleted, true, 200, 10);
   ```

3. **Increase efConstruction during indexing:**
   ```typescript
   // Higher efConstruction = better index quality
   infinity.vectordb.open('index', 384, 100000, 16, 0.3, true,
       infinity.vectordb.deleteStrategy.markDeleted, true, 400, 10);
   //                                                         ^^^ increased
   ```

### Slow Vector Search

**Symptoms:**
- Search latency > 50ms
- Low queries per second

**Solutions:**

1. **Decrease efSearch:**
   ```typescript
   // Trade accuracy for speed
   infinity.vectordb.open('index', 384, 100000, 16, 0.3, true,
       infinity.vectordb.deleteStrategy.markDeleted, true, 200, 5);
   //                                                             ^ lower
   ```

2. **Use smaller M:**
   ```typescript
   // M = 8 for faster search (slightly less accurate)
   infinity.vectordb.open('index', 384, 100000, 8, 0.3, true,
       infinity.vectordb.deleteStrategy.markDeleted, true, 200, 10);
   ```

3. **Reduce vector dimensions:**
   ```typescript
   // Use dimensionality reduction
   // 768 dims → 384 dims ≈ 2× faster
   ```

## Performance Issues

### High CPU Usage

**Symptoms:**
- CPU at 100% constantly
- System unresponsive

**Diagnosis:**
```bash
# Windows
wmic path win32_perfformatteddata_perfproc_process get Name,PercentProcessorTime | findstr infinity

# Linux
top -p $(pgrep infinity)
```

**Solutions:**

1. **Too many threads:**
   ```typescript
   // Reduce thread count to match CPU cores
   let cpuCores = 8;
   let server = new infinity.http.server(false, false, false, false, false,
       8080, 2048, cpuCores);  // Don't exceed cores for CPU-bound work
   ```

2. **Compression overhead:**
   ```typescript
   // Disable compression if CPU-bound
   let server = new infinity.http.server(false, false, false,
       false,  // compress = false
       false, 8080);
   ```

3. **Infinite loops in threads:**
   ```typescript
   // Bad: Busy-wait (100% CPU)
   while (!infinity.threadTerminated) {
       // No sleep - spins at 100% CPU!
   }

   // Good: Sleep between iterations
   while (!infinity.threadTerminated) {
       // Work
       infinity.sleep(25);  // Yield CPU
   }
   ```

### High Memory Usage

**Symptoms:**
- Memory usage in GB range
- Out of memory errors
- System swapping

**Diagnosis:**
```typescript
infinity.loadModule('infinity.memory');
console.info('Memory used: ' + infinity.memory.used() + ' MB');
```

**Solutions:**

1. **Free database objects:**
   ```typescript
   let db = new infinity.database();
   try {
       // Use database
   } finally {
       db.free();  // Release immediately
   }
   ```

2. **Limit cache sizes:**
   ```typescript
   const MAX_CACHE = 1000;
   if (cache.length > MAX_CACHE) {
       cache = cache.slice(-MAX_CACHE);  // Keep only recent
   }
   ```

3. **Stream large responses:**
   ```typescript
   // Don't load entire file into memory
   // Use streaming for large files
   infinity.http.response.sendFile('large-file.zip');
   ```

## Common JavaScript Errors

### Type Error

**Symptoms:**
```
TypeError: Cannot read property 'x' of undefined
TypeError: xxx is not a function
```

**Solutions:**

1. **Check for undefined:**
   ```typescript
   // Bad
   let value = user.address.city;  // Error if address is undefined

   // Good
   let value = user && user.address ? user.address.city : 'Unknown';

   // Or use optional chaining (if supported)
   let value = user?.address?.city ?? 'Unknown';
   ```

2. **Verify function exists:**
   ```typescript
   if (typeof myFunction === 'function') {
       myFunction();
   } else {
       console.error('myFunction is not defined');
   }
   ```

### Module Loading Order

**Symptoms:**
```
Error: infinity.http is undefined
```

**Cause:** Accessing module before loading.

**Solution:**
```typescript
// Load modules at start of file
infinity.loadModule('infinity.http');
infinity.loadModule('infinity.database');

// Now safe to use
let server = new infinity.http.server();
```

### File Path Issues

**Symptoms:**
```
Error: File not found
Error: Cannot read file
```

**Solutions:**

1. **Use absolute paths:**
   ```typescript
   // Relative to main program folder
   let configPath = infinity.current.root + '../config.ini';
   console.info('Config path: ' + configPath);  // Verify
   ```

2. **Check file exists before reading:**
   ```typescript
   infinity.loadModule('infinity.file');

   let filePath = infinity.current.root + 'data.json';
   if (infinity.file.exists(filePath)) {
       let content = infinity.file.readText(filePath);
   } else {
       console.error('File not found: ' + filePath);
   }
   ```

## Getting Help

If you've tried the solutions above and still have issues:

### 1. Enable Detailed Logging

```typescript
// Enable debug output
infinity.loadModule('infinity.http');
let server = new infinity.http.server(false, false, false, false,
    true,  // accessLog = true
    8080);
```

### 2. Collect Diagnostic Information

```typescript
// System information
console.info('INFINITY.JS Version: ' + infinity.version);  // Always include version!

infinity.loadModule('infinity.os');
console.info('OS: ' + infinity.os.name);
console.info('CPU cores: ' + infinity.os.processorCount);
console.info('Root path: ' + infinity.current.root);
console.info('Temp path: ' + infinity.current.temp);
```

**Important:** Always include the `infinity.version` output when reporting issues. Different versions may have different behaviors or known issues.

### 3. Create Minimal Reproduction

Create the smallest possible code that reproduces the issue:

```typescript
// Minimal reproduction example
infinity.loadModule('infinity.http');

let server = new infinity.http.server(false, false, false, false, false, 8080);
server.start();

console.info('Server started, press Ctrl+C to stop');

while (!infinity.terminated) {
    infinity.sleep(250);
}

server.stop();
```

### 4. Check Documentation

- [API Reference](api/index.md) - Complete API documentation
- [Performance Guide](performance/index.md) - Optimization tips
- [Examples](example/index.md) - Working code examples

### 5. Report Issues

If you've found a bug:

1. Check [existing issues](https://github.com/Hervar77/infinity-js/issues)
2. Create new issue with:
   - **INFINITY.JS version** (from `infinity.version`) - **REQUIRED**
   - Operating system and version
   - Minimal code reproduction
   - Complete error messages
   - Expected vs actual behavior
   - Steps to reproduce

**Example Issue Template:**
```
**INFINITY.JS Version:** 3.0.1234
**OS:** Windows 10 Pro / Ubuntu 22.04
**Issue:** Server crashes on large POST requests

**Code to reproduce:**
[paste minimal code here]

**Error message:**
[paste complete error here]

**Expected:** Server should handle request
**Actual:** Server crashes with error
```

## Prevention Tips

### Code Quality

1. **Always use try-finally for resources:**
   ```typescript
   let db = new infinity.database();
   try {
       // Use database
   } finally {
       db.free();  // Always freed, even if exception
   }
   ```

2. **Check infinity.terminated regularly:**
   ```typescript
   while (!infinity.terminated) {
       // Work
       infinity.sleep(100);
   }
   ```

3. **Use parameterized queries:**
   ```typescript
   db.sql = 'SELECT * FROM users WHERE id = :id';
   db.setParamValue('id', userId);
   db.execute();
   ```

### Development Practices

1. **Enable strict mode:**
   ```typescript
   'use strict';
   ```

2. **Log important events:**
   ```typescript
   console.info('Server started on port ' + port);
   console.info('Database connected: ' + dbPath);
   ```

3. **Validate inputs:**
   ```typescript
   if (!username || username.length < 3) {
       throw 'Invalid username';
   }
   ```

### Production Deployment

1. **Set appropriate limits:**
   ```typescript
   let server = new infinity.http.server(
       true, false, false, false, true,
       443,
       2048,   // maxConnections
       64,     // poolSize
       10 * 1024 * 1024,  // maxContentLength
       2.0     // slowRequestTime
   );
   ```

2. **Enable logging:**
   ```typescript
   // Access log for monitoring
   let server = new infinity.http.server(false, false, false, false,
       true,  // accessLog
       8080);
   ```

3. **Monitor resource usage:**
   ```typescript
   setInterval(() => {
       console.info('Memory: ' + infinity.memory.used() + ' MB');
   }, 300000);  // Every 5 minutes
   ```

## Quick Reference

| Issue | Quick Fix |
|-------|-----------|
| Port in use | Use different port or kill process |
| Slow queries | Add indexes, use transactions |
| Thread won't stop | Check `infinity.threadTerminated` in loop |
| Memory leak | Call `.free()` on objects |
| High CPU | Reduce threads, add `sleep()` calls |
| Module not found | Check spelling, use full name |
| File not found | Use `infinity.current.root` for absolute path |
| Connection refused | Call `server.start()` |
| Encoding issues | Set `charset = 'utf8mb4'` |
| Deadlock | Use lock timeouts, consistent ordering |

For more detailed solutions, see the sections above.
