# Anti-Pattern: Homegrown Encryption

## The Mistake

Implementing your own encryption, hashing, or security primitives.

```javascript
// Dangerous: Custom "encryption"
function encrypt(data) {
  let result = '';
  for (let i = 0; i < data.length; i++) {
    result += String.fromCharCode(data.charCodeAt(i) ^ 42);
  }
  return Buffer.from(result).toString('base64');
}

// Dangerous: Custom password hashing
function hashPassword(password) {
  return crypto.createHash('md5').update(password + 'salt123').digest('hex');
}
```

## Why It's Dangerous

1. **You Are Not a Cryptographer**
   - Crypto is hard. Really hard.
   - Subtle bugs are invisible until exploited
   - "It looks encrypted" ≠ secure

2. **Known Vulnerabilities**
   - MD5, SHA1 are broken for security use
   - Simple XOR is trivially reversible
   - Static salts defeat the purpose

3. **Compliance Failure**
   - PCI DSS requires approved algorithms
   - Auditors will flag homegrown crypto

4. **No Key Management**
   - Keys in source code
   - No rotation capability
   - No access logging

## The Fix

Use standard libraries and managed services:

```javascript
// Better: Standard library with proper algorithm
const crypto = require('crypto');

// Encryption with AES-256-GCM
function encrypt(data, key) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  const encrypted = Buffer.concat([cipher.update(data), cipher.final()]);
  const tag = cipher.getAuthTag();
  return { iv, encrypted, tag };
}

// Password hashing with bcrypt/argon2
const argon2 = require('argon2');

async function hashPassword(password) {
  return argon2.hash(password);
}

async function verifyPassword(password, hash) {
  return argon2.verify(hash, password);
}
```

**Even better: Use managed services**
- AWS KMS / GCP KMS / Azure Key Vault for encryption keys
- AWS Secrets Manager for secrets
- HashiCorp Vault for comprehensive secrets management

## Approved Algorithms (PCI DSS)

| Use Case | Approved | Avoid |
|----------|----------|-------|
| Symmetric encryption | AES-256 | DES, 3DES, RC4 |
| Hashing (integrity) | SHA-256, SHA-3 | MD5, SHA-1 |
| Password hashing | Argon2, bcrypt, scrypt | MD5, SHA-*, plain hashing |
| Key exchange | ECDH, DH-2048+ | RSA-1024 |

## Related Patterns

See: [Compliance Event Sourcing](../patterns/compliance-event-sourcing/) (for crypto-shredding)
