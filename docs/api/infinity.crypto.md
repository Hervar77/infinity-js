# infinity.crypto

Provides shared types and enumerations for cryptographic operations. This namespace contains common types used by the cryptographic namespaces `infinity.md5`, `infinity.sha1`, `infinity.sha256`, `infinity.sha512` and `infinity.rsa`.

Loading the module `infinity.crypto` registers the namespaces `infinity.crypto`, [`infinity.random`](infinity.random.md), [`infinity.md5`](infinity.md5.md), `infinity.sha1`, [`infinity.sha256`](infinity.sha256.md), [`infinity.sha512`](infinity.sha512.md), [`infinity.aes256`](infinity.aes256.md), [`infinity.rsa`](infinity.rsa.md) and [`infinity.bcrypt`](infinity.bcrypt.md).

Module: `infinity.crypto`

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Functions:</div>

- [infinity.sha1.hmac](#infinity.sha1.hmac_function)

<div class="doc-toc-heading">Enumerations:</div>

- [outputFormat](#infinity.crypto.outputFormat_enum)
- [algorithm](#infinity.crypto.algorithm_enum)

</div>

---

<div class="doc-heading">Functions</div>

---

## infinity.sha1.hmac() {: #infinity.sha1.hmac_function .doc-function}

Returns a keyed hash value (HMAC-SHA1) of the given string. Message and key are encoded as UTF-8. An empty `value` or `key` is used as is (before 3.11: an empty string was returned). This is the only function of the `infinity.sha1` namespace; there is no plain SHA-1 hash function.

Signature:
```
hmac( value: string, key: string, outputFormat?: infinity.crypto.outputFormat ): string
```

Parameters:

- value: `string`
  >Message to be hashed.

- key: `string`
  >Shared secret key used for generating the HMAC variant of the message digest.

- outputFormat: [`infinity.crypto.outputFormat`](#infinity.crypto.outputFormat_enum), optional
  >The format of the result: `infinity.crypto.outputFormat.hex` (lowercase hexadecimal, default) or `infinity.crypto.outputFormat.base64`.


Return type: `string`

Example:

```typescript
infinity.loadModule('infinity.crypto');
let hmac = infinity.sha1.hmac('message', 'secretKey');
console.debug(hmac);
//b5fd3df92abdaeefa8c973f771612c9fcb9da2fd
```

---

<div class="doc-heading">Enumerations</div>

---

## outputFormat {: #infinity.crypto.outputFormat_enum .doc-enum}

Specifies the output format for cryptographic hash and HMAC functions.

Values:

- **hex**: `0`
  Output as hexadecimal string (lowercase). This is the default for all functions with an `outputFormat` parameter.

  Example: `"5d41402abc4b2a76b9719d911017c592"`

- **base64**: `1`
  Output as Base64-encoded string (standard alphabet with `=` padding, no line breaks).

  Example: `"XUFAKrxLKna5cZ2REBfFkg=="`

Used by:

- [infinity.sha1.hmac()](#infinity.sha1.hmac_function)
- [infinity.md5.hash()](infinity.md5.md#infinity.md5.hash_function)
- [infinity.md5.hashStream()](infinity.md5.md#infinity.md5.hashStream_function)
- [infinity.md5.hashFile()](infinity.md5.md#infinity.md5.hashFile_function)
- [infinity.md5.hmac()](infinity.md5.md#infinity.md5.hmac_function)
- [infinity.sha256.hash()](infinity.sha256.md#infinity.sha256.hash_function)
- [infinity.sha256.hashStream()](infinity.sha256.md#infinity.sha256.hashStream_function)
- [infinity.sha256.hashFile()](infinity.sha256.md#infinity.sha256.hashFile_function)
- [infinity.sha256.hmac()](infinity.sha256.md#infinity.sha256.hmac_function)
- [infinity.sha512.hash()](infinity.sha512.md#infinity.sha512.hash_function)
- [infinity.sha512.hashStream()](infinity.sha512.md#infinity.sha512.hashStream_function)
- [infinity.sha512.hashFile()](infinity.sha512.md#infinity.sha512.hashFile_function)
- [infinity.sha512.hmac()](infinity.sha512.md#infinity.sha512.hmac_function)

Example:

```typescript
infinity.loadModule('infinity.crypto');

// Hash with hexadecimal output (default)
let hexHash = infinity.md5.hash('Hello World', infinity.crypto.outputFormat.hex);
console.log(hexHash);  // "b10a8db164e0754105b7a99be72e3fe5"

// Hash with base64 output
let base64Hash = infinity.md5.hash('Hello World', infinity.crypto.outputFormat.base64);
console.log(base64Hash);  // "sQqNsWTgdUEFt6mb5y4/5Q=="
```

---

## algorithm {: #infinity.crypto.algorithm_enum .doc-enum}

Specifies the hash algorithm used for RSA signatures created and verified with `hashAndSign()` and `hashAndVerify()`. If the algorithm is omitted, these functions use `sha1`.

Values:

- **sha1**: `0`
  SHA-1 (160-bit). Note: SHA-1 is considered weak for security-critical applications. Use SHA-256 or higher for new applications.

- **sha224**: `1`
  SHA-224 (224-bit). Part of the SHA-2 family.

- **sha256**: `2`
  SHA-256 (256-bit). Recommended for most applications. Part of the SHA-2 family.

- **sha384**: `3`
  SHA-384 (384-bit). Part of the SHA-2 family.

- **sha512**: `4`
  SHA-512 (512-bit). Part of the SHA-2 family. Provides the highest security level.

- **md5**: `5`
  MD5 (128-bit). Note: MD5 is cryptographically broken and should not be used for security purposes. Use only for checksums or non-security applications.

Used by:

- [infinity.rsa.hashAndSign()](infinity.rsa.md#infinity.rsa.hashAndSign_function)
- [infinity.rsa.hashAndVerify()](infinity.rsa.md#infinity.rsa.hashAndVerify_function)

Example:

```typescript
infinity.loadModule('infinity.crypto');

// Generate RSA key pair
let keys = infinity.rsa.generateKeys(2048);

// Sign data using SHA-256 (recommended)
let data = 'Important message';
let signature = infinity.rsa.hashAndSign(data, keys.private, infinity.crypto.algorithm.sha256);

// Verify signature
let isValid = infinity.rsa.hashAndVerify(data, keys.public, signature, infinity.crypto.algorithm.sha256);
console.log('Signature valid: ' + isValid);  // true
```

---

## Security Recommendations

### Hash Algorithm Selection

For different use cases, choose appropriate algorithms:

**Digital Signatures and Certificates:**
- Use **SHA-256** or **SHA-512** for production systems
- Avoid SHA-1 and MD5 for security-critical applications

**Password Hashing:**
- Use [infinity.bcrypt](infinity.bcrypt.md) instead of regular hash functions
- Bcrypt includes salt and is designed specifically for password storage

**File Integrity and Checksums:**
- **SHA-256** for security-sensitive files
- **MD5** acceptable for non-security checksums (e.g., detecting file corruption)

**HMAC (Message Authentication):**
- Use **SHA-256** or **SHA-512**
- Higher bit algorithms (SHA-512) provide better security for long-term applications

### Output Format Selection

**Hexadecimal (hex):**
- Human-readable
- Commonly used in debugging and logging
- Direct comparison with other tools
- 2x longer than base64 for the same data

**Base64:**
- More compact (about one third shorter than hex)
- Better for transmission over networks or storage
- Required for many APIs and protocols

Example showing both formats:

```typescript
infinity.loadModule('infinity.crypto');

let data = 'Sensitive data';

// Hex output - good for logging and debugging
let hexHash = infinity.sha256.hash(data, infinity.crypto.outputFormat.hex);
console.log('Hex: ' + hexHash);
// Output: "Hex: 474de7276ecc120b83bc42291a96a36c648a0f6428bf7c88bfdccf32bfbb4339"

// Base64 output - good for APIs and compact storage
let base64Hash = infinity.sha256.hash(data, infinity.crypto.outputFormat.base64);
console.log('Base64: ' + base64Hash);
// Output: "Base64: R03nJ27MEguDvEIpGpajbGSKD2Qov3yIv9zPMr+7Qzk="
```

---

## Related Modules

The `infinity.crypto` namespace provides types used by these cryptographic modules:

- **[infinity.random](infinity.random.md)** - Random numbers and strings
- **[infinity.md5](infinity.md5.md)** - MD5 hashing
- **[infinity.sha1](#infinity.sha1.hmac_function)** - HMAC-SHA1
- **[infinity.sha256](infinity.sha256.md)** - SHA-256 hashing
- **[infinity.sha512](infinity.sha512.md)** - SHA-512 hashing
- **[infinity.aes256](infinity.aes256.md)** - AES-256 encryption/decryption
- **[infinity.rsa](infinity.rsa.md)** - RSA encryption and digital signatures
- **[infinity.bcrypt](infinity.bcrypt.md)** - Password hashing with bcrypt

---

## Complete Example

```typescript
infinity.loadModule('infinity.crypto');

// === Hash Functions with Different Output Formats ===

let message = 'Hello, World!';

// MD5 (for checksums only, not security)
let md5Hex = infinity.md5.hash(message, infinity.crypto.outputFormat.hex);
let md5Base64 = infinity.md5.hash(message, infinity.crypto.outputFormat.base64);

console.log('MD5 (hex): ' + md5Hex);
console.log('MD5 (base64): ' + md5Base64);

// SHA-256 (recommended for most uses)
let sha256Hex = infinity.sha256.hash(message, infinity.crypto.outputFormat.hex);
let sha256Base64 = infinity.sha256.hash(message, infinity.crypto.outputFormat.base64);

console.log('SHA-256 (hex): ' + sha256Hex);
console.log('SHA-256 (base64): ' + sha256Base64);

// === RSA Digital Signatures with Different Algorithms ===

let keys = infinity.rsa.generateKeys(2048);

// Sign with SHA-256 (recommended)
let signatureSHA256 = infinity.rsa.hashAndSign(
    message,
    keys.private,
    infinity.crypto.algorithm.sha256
);

// Sign with SHA-512 (higher security)
let signatureSHA512 = infinity.rsa.hashAndSign(
    message,
    keys.private,
    infinity.crypto.algorithm.sha512
);

// Verify signatures
let valid256 = infinity.rsa.hashAndVerify(
    message,
    keys.public,
    signatureSHA256,
    infinity.crypto.algorithm.sha256
);

let valid512 = infinity.rsa.hashAndVerify(
    message,
    keys.public,
    signatureSHA512,
    infinity.crypto.algorithm.sha512
);

console.log('SHA-256 signature valid: ' + valid256);
console.log('SHA-512 signature valid: ' + valid512);

// === HMAC with Different Output Formats ===

let secretKey = 'my-secret-key';

let hmacHex = infinity.sha256.hmac(
    message,
    secretKey,
    infinity.crypto.outputFormat.hex
);

let hmacBase64 = infinity.sha256.hmac(
    message,
    secretKey,
    infinity.crypto.outputFormat.base64
);

console.log('HMAC (hex): ' + hmacHex);
console.log('HMAC (base64): ' + hmacBase64);
```

---

## Best Practices

1. **Use appropriate algorithms:**
   - SHA-256 or SHA-512 for security-sensitive operations
   - Avoid MD5 and SHA-1 for cryptographic purposes
   - Use bcrypt specifically for password hashing

2. **Choose output format based on use case:**
   - Hex for debugging, logging, and human readability
   - Base64 for APIs, network transmission, and compact storage

3. **Keep cryptographic libraries updated:**
   - INFINITY.JS includes up-to-date cryptographic implementations
   - Review security advisories for your application domain

4. **Use appropriate key sizes:**
   - RSA: minimum 2048 bits, 4096 bits for long-term security
   - AES: use AES-256 (provided by `infinity.aes256`)

5. **Never implement custom cryptography:**
   - Use the provided modules instead of creating custom algorithms
   - Cryptography is difficult to implement correctly
