<html><head></head><body><h1>JWT (JSON Web Token) Documentation</h1>
<h2>Table of Contents</h2>
<ul>
<li><a href="#what-is-jwt">What is JWT?</a></li>
<li><a href="#jwt-structure">JWT Structure</a></li>
<li><a href="#signing-and-verification">Signing and Verification</a></li>
<li><a href="#algorithm-comparison-hs256-vs-rs256">Algorithm Comparison: HS256 vs RS256</a></li>
<li><a href="#security-considerations">Security Considerations</a></li>
<li><a href="#implementation-examples">Implementation Examples</a></li>
<li><a href="#best-practices">Best Practices</a></li>
</ul>
<h2>What is JWT?</h2>
<p>JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed.</p>
<p>JWTs are commonly used for:</p>
<ul>
<li><strong>Authentication</strong>: After a user logs in, each subsequent request includes the JWT</li>
<li><strong>Information Exchange</strong>: Securely transmitting information between parties</li>
<li><strong>Authorization</strong>: Determining what resources a user can access</li>
</ul>
<h2>JWT Structure</h2>
<p>A JWT consists of three parts separated by dots (<code>.</code>):</p>
<pre><code>header.payload.signature
</code></pre>
<h3>Header</h3>
<p>Contains metadata about the token, typically the type of token and signing algorithm:</p>
<pre><code class="language-json">{
  "alg": "HS256",
  "typ": "JWT"
}
</code></pre>
<h3>Payload</h3>
<p>Contains the claims (statements about an entity and additional data):</p>
<pre><code class="language-json">{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022,
  "exp": 1516242622
}
</code></pre>
<p>Common claims:</p>
<ul>
<li><code>iss</code> (issuer): Who issued the token</li>
<li><code>sub</code> (subject): Who the token is about</li>
<li><code>aud</code> (audience): Who the token is intended for</li>
<li><code>exp</code> (expiration): When the token expires</li>
<li><code>iat</code> (issued at): When the token was issued</li>
<li><code>nbf</code> (not before): When the token becomes valid</li>
</ul>
<h3>Signature</h3>
<p>Used to verify the token hasn't been tampered with:</p>
<pre><code>HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
</code></pre>
<h2>Signing and Verification</h2>
<h3>Signing Process</h3>
<ol>
<li>Create the header and payload</li>
<li>Base64Url encode both parts</li>
<li>Concatenate them with a dot separator</li>
<li>Sign the result using the specified algorithm and secret/private key</li>
<li>Base64Url encode the signature</li>
<li>Concatenate all three parts with dots</li>
</ol>
<h3>Verification Process</h3>
<ol>
<li>Split the token into its three parts</li>
<li>Base64Url decode the header and payload</li>
<li>Verify the token structure and required claims</li>
<li>Recreate the signature using the header, payload, and secret/public key</li>
<li>Compare the recreated signature with the provided signature</li>
<li>Check expiration and other time-based claims</li>
</ol>
<h2>Algorithm Comparison: HS256 vs RS256</h2>
<h3>HS256 (HMAC with SHA-256)</h3>
<p><strong>Type</strong>: Symmetric algorithm<br>
<strong>Key</strong>: Single shared secret key</p>
<h4>Characteristics:</h4>
<ul>
<li>Uses the same secret key for both signing and verification</li>
<li>Faster computation</li>
<li>Smaller key size</li>
<li>Simpler key management for single-application scenarios</li>
</ul>
<h4>Pros:</h4>
<ul>
<li><strong>Performance</strong>: Faster signing and verification</li>
<li><strong>Simplicity</strong>: Easier to implement and manage</li>
<li><strong>Compact</strong>: Smaller signatures</li>
</ul>
<h4>Cons:</h4>
<ul>
<li><strong>Key Distribution</strong>: Same key must be shared between all parties</li>
<li><strong>Scalability</strong>: Difficult to manage in distributed systems</li>
<li><strong>Security Risk</strong>: If the key is compromised, anyone can create valid tokens</li>
<li><strong>No Non-repudiation</strong>: Can't prove who created the token</li>
</ul>
<h4>Use Cases:</h4>
<ul>
<li>Single application or service</li>
<li>Internal APIs within the same organization</li>
<li>When performance is critical</li>
<li>Simple authentication scenarios</li>
</ul>
<h3>RS256 (RSA Signature with SHA-256)</h3>
<p><strong>Type</strong>: Asymmetric algorithm<br>
<strong>Keys</strong>: Public/private key pair</p>
<h4>Characteristics:</h4>
<ul>
<li>Uses private key for signing, public key for verification</li>
<li>Slower computation</li>
<li>Larger key size (typically 2048+ bits)</li>
<li>More complex key management</li>
</ul>
<h4>Pros:</h4>
<ul>
<li><strong>Security</strong>: Private key never shared</li>
<li><strong>Scalability</strong>: Public key can be distributed freely</li>
<li><strong>Non-repudiation</strong>: Can prove who signed the token</li>
<li><strong>Key Rotation</strong>: Easier to rotate keys without service interruption</li>
</ul>
<h4>Cons:</h4>
<ul>
<li><strong>Performance</strong>: Slower than symmetric algorithms</li>
<li><strong>Complexity</strong>: More complex implementation and key management</li>
<li><strong>Size</strong>: Larger signatures and keys</li>
</ul>
<h4>Use Cases:</h4>
<ul>
<li>Distributed systems and microservices</li>
<li>Third-party integrations</li>
<li>When you need to verify tokens without sharing secrets</li>
<li>Multi-tenant applications</li>
<li>When non-repudiation is required</li>
</ul>
<h3>Comparison Table</h3>

Aspect | HS256 | RS256
-- | -- | --
Algorithm Type | Symmetric (HMAC) | Asymmetric (RSA)
Keys Required | 1 shared secret | Key pair (public/private)
Key Size | 256+ bits | 2048+ bits
Performance | Fast | Slower
Key Distribution | Difficult/risky | Easy (public key)
Scalability | Limited | High
Non-repudiation | No | Yes
Complexity | Low | Medium
Token Size | Smaller | Larger


<h2>Security Considerations</h2>
<h3>General JWT Security</h3>
<ul>
<li><strong>Always validate signatures</strong>: Never trust unsigned tokens</li>
<li><strong>Validate all claims</strong>: Check <code>exp</code>, <code>iat</code>, <code>nbf</code>, <code>iss</code>, <code>aud</code> claims</li>
<li><strong>Use HTTPS</strong>: Always transmit JWTs over secure connections</li>
<li><strong>Short expiration times</strong>: Minimize token lifetime</li>
<li><strong>Secure storage</strong>: Store tokens securely on the client side</li>
<li><strong>Algorithm verification</strong>: Verify the algorithm matches expectations</li>
</ul>
<h3>HS256 Security</h3>
<ul>
<li><strong>Strong secrets</strong>: Use cryptographically strong, long secrets (256+ bits)</li>
<li><strong>Secret rotation</strong>: Regularly rotate shared secrets</li>
<li><strong>Secret storage</strong>: Store secrets securely (environment variables, key vaults)</li>
<li><strong>Access control</strong>: Limit who has access to the secret</li>
</ul>
<h3>RS256 Security</h3>
<ul>
<li><strong>Key length</strong>: Use at least 2048-bit keys (4096+ recommended)</li>
<li><strong>Private key protection</strong>: Secure private keys with proper access controls</li>
<li><strong>Key rotation</strong>: Implement key rotation strategies</li>
<li><strong>Certificate validation</strong>: When using certificates, validate the certificate chain</li>
</ul>
<h2>Implementation Examples</h2>
<h3>HS256 Example (Node.js with jsonwebtoken)</h3>
<pre><code class="language-javascript">const jwt = require('jsonwebtoken');
const secret = 'your-256-bit-secret';

// Signing
const payload = {
  sub: '1234567890',
  name: 'John Doe',
  iat: Math.floor(Date.now() / 1000)
};

const token = jwt.sign(payload, secret, {
  algorithm: 'HS256',
  expiresIn: '1h'
});

// Verification
try {
  const decoded = jwt.verify(token, secret, {
    algorithms: ['HS256']
  });
  console.log(decoded);
} catch (error) {
  console.error('Token verification failed:', error.message);
}
</code></pre>
<h3>RS256 Example (Node.js with jsonwebtoken)</h3>
<pre><code class="language-javascript">const jwt = require('jsonwebtoken');
const fs = require('fs');

// Load keys
const privateKey = fs.readFileSync('private.pem');
const publicKey = fs.readFileSync('public.pem');

// Signing
const payload = {
  sub: '1234567890',
  name: 'John Doe',
  iat: Math.floor(Date.now() / 1000)
};

const token = jwt.sign(payload, privateKey, {
  algorithm: 'RS256',
  expiresIn: '1h'
});

// Verification
try {
  const decoded = jwt.verify(token, publicKey, {
    algorithms: ['RS256']
  });
  console.log(decoded);
} catch (error) {
  console.error('Token verification failed:', error.message);
}
</code></pre>
<h3>Generating RSA Keys</h3>
<pre><code class="language-bash"># Generate private key
openssl genrsa -out private.pem 2048

# Generate public key
openssl rsa -in private.pem -pubout -out public.pem
</code></pre>
<h2>Best Practices</h2>
<h3>Token Design</h3>
<ul>
<li><strong>Minimal payload</strong>: Include only necessary claims</li>
<li><strong>Appropriate expiration</strong>: Balance security and user experience</li>
<li><strong>Consistent claims</strong>: Use standard claim names when possible</li>
<li><strong>Avoid sensitive data</strong>: Don't include sensitive information in the payload</li>
</ul>
<h3>Implementation</h3>
<ul>
<li><strong>Algorithm allowlisting</strong>: Specify allowed algorithms explicitly</li>
<li><strong>Library usage</strong>: Use well-tested JWT libraries</li>
<li><strong>Error handling</strong>: Implement proper error handling for token validation</li>
<li><strong>Logging</strong>: Log authentication events for monitoring</li>
</ul>
<h3>Operational</h3>
<ul>
<li><strong>Monitor token usage</strong>: Track token creation and validation</li>
<li><strong>Key management</strong>: Implement proper key lifecycle management</li>
<li><strong>Rate limiting</strong>: Implement rate limiting for token endpoints</li>
<li><strong>Revocation strategy</strong>: Plan for token revocation when needed</li>
</ul>
<h3>Choosing Between HS256 and RS256</h3>
<p><strong>Choose HS256 when:</strong></p>
<ul>
<li>You have a single application or tightly coupled services</li>
<li>Performance is critical</li>
<li>Key management complexity needs to be minimal</li>
<li>You're building internal systems</li>
</ul>
<p><strong>Choose RS256 when:</strong></p>
<ul>
<li>You have distributed systems or microservices</li>
<li>You need to verify tokens without sharing secrets</li>
<li>You're building APIs for third-party consumption</li>
<li>Non-repudiation is important</li>
<li>You need flexible key rotation</li>
</ul>
<h2>Conclusion</h2>
<p>JWTs provide a powerful and flexible way to handle authentication and information exchange. The choice between HS256 and RS256 depends on your specific use case, security requirements, and system architecture. HS256 offers simplicity and performance, while RS256 provides better security and scalability for distributed systems.</p>
<p>Always prioritize security in your implementation, validate all tokens properly, and follow industry best practices for key management and token handling.</p></body></html># JWT (JSON Web Token) Documentation

## Table of Contents
- [[What is JWT?](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#what-is-jwt)](#what-is-jwt)
- [[JWT Structure](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#jwt-structure)](#jwt-structure)
- [[Signing and Verification](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#signing-and-verification)](#signing-and-verification)
- [[Algorithm Comparison: HS256 vs RS256](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#algorithm-comparison-hs256-vs-rs256)](#algorithm-comparison-hs256-vs-rs256)
- [[Security Considerations](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#security-considerations)](#security-considerations)
- [[Implementation Examples](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#implementation-examples)](#implementation-examples)
- [[Best Practices](https://github.com/Golden76z/social_network/wiki/JSON-Web-Token#best-practices)](#best-practices)

## What is JWT?

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed.

JWTs are commonly used for:
- **Authentication**: After a user logs in, each subsequent request includes the JWT
- **Information Exchange**: Securely transmitting information between parties
- **Authorization**: Determining what resources a user can access

## JWT Structure

A JWT consists of three parts separated by dots (`.`):

```
header.payload.signature
```

### Header
Contains metadata about the token, typically the type of token and signing algorithm:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Payload
Contains the claims (statements about an entity and additional data):

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022,
  "exp": 1516242622
}
```

Common claims:
- `iss` (issuer): Who issued the token
- `sub` (subject): Who the token is about
- `aud` (audience): Who the token is intended for
- `exp` (expiration): When the token expires
- `iat` (issued at): When the token was issued
- `nbf` (not before): When the token becomes valid

### Signature
Used to verify the token hasn't been tampered with:

```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
```

## Signing and Verification

### Signing Process
1. Create the header and payload
2. Base64Url encode both parts
3. Concatenate them with a dot separator
4. Sign the result using the specified algorithm and secret/private key
5. Base64Url encode the signature
6. Concatenate all three parts with dots

### Verification Process
1. Split the token into its three parts
2. Base64Url decode the header and payload
3. Verify the token structure and required claims
4. Recreate the signature using the header, payload, and secret/public key
5. Compare the recreated signature with the provided signature
6. Check expiration and other time-based claims

## Algorithm Comparison: HS256 vs RS256

### HS256 (HMAC with SHA-256)

**Type**: Symmetric algorithm  
**Key**: Single shared secret key

#### Characteristics:
- Uses the same secret key for both signing and verification
- Faster computation
- Smaller key size
- Simpler key management for single-application scenarios

#### Pros:
- **Performance**: Faster signing and verification
- **Simplicity**: Easier to implement and manage
- **Compact**: Smaller signatures

#### Cons:
- **Key Distribution**: Same key must be shared between all parties
- **Scalability**: Difficult to manage in distributed systems
- **Security Risk**: If the key is compromised, anyone can create valid tokens
- **No Non-repudiation**: Can't prove who created the token

#### Use Cases:
- Single application or service
- Internal APIs within the same organization
- When performance is critical
- Simple authentication scenarios

### RS256 (RSA Signature with SHA-256)

**Type**: Asymmetric algorithm  
**Keys**: Public/private key pair

#### Characteristics:
- Uses private key for signing, public key for verification
- Slower computation
- Larger key size (typically 2048+ bits)
- More complex key management

#### Pros:
- **Security**: Private key never shared
- **Scalability**: Public key can be distributed freely
- **Non-repudiation**: Can prove who signed the token
- **Key Rotation**: Easier to rotate keys without service interruption

#### Cons:
- **Performance**: Slower than symmetric algorithms
- **Complexity**: More complex implementation and key management
- **Size**: Larger signatures and keys

#### Use Cases:
- Distributed systems and microservices
- Third-party integrations
- When you need to verify tokens without sharing secrets
- Multi-tenant applications
- When non-repudiation is required

### Comparison Table

| Aspect | HS256 | RS256 |
|--------|-------|--------|
| **Algorithm Type** | Symmetric (HMAC) | Asymmetric (RSA) |
| **Keys Required** | 1 shared secret | Key pair (public/private) |
| **Key Size** | 256+ bits | 2048+ bits |
| **Performance** | Fast | Slower |
| **Key Distribution** | Difficult/risky | Easy (public key) |
| **Scalability** | Limited | High |
| **Non-repudiation** | No | Yes |
| **Complexity** | Low | Medium |
| **Token Size** | Smaller | Larger |

## Security Considerations

### General JWT Security
- **Always validate signatures**: Never trust unsigned tokens
- **Validate all claims**: Check `exp`, `iat`, `nbf`, `iss`, `aud` claims
- **Use HTTPS**: Always transmit JWTs over secure connections
- **Short expiration times**: Minimize token lifetime
- **Secure storage**: Store tokens securely on the client side
- **Algorithm verification**: Verify the algorithm matches expectations

### HS256 Security
- **Strong secrets**: Use cryptographically strong, long secrets (256+ bits)
- **Secret rotation**: Regularly rotate shared secrets
- **Secret storage**: Store secrets securely (environment variables, key vaults)
- **Access control**: Limit who has access to the secret

### RS256 Security
- **Key length**: Use at least 2048-bit keys (4096+ recommended)
- **Private key protection**: Secure private keys with proper access controls
- **Key rotation**: Implement key rotation strategies
- **Certificate validation**: When using certificates, validate the certificate chain

## Implementation Examples

### HS256 Example (Node.js with jsonwebtoken)

```javascript
const jwt = require('jsonwebtoken');
const secret = 'your-256-bit-secret';

// Signing
const payload = {
  sub: '1234567890',
  name: 'John Doe',
  iat: Math.floor(Date.now() / 1000)
};

const token = jwt.sign(payload, secret, {
  algorithm: 'HS256',
  expiresIn: '1h'
});

// Verification
try {
  const decoded = jwt.verify(token, secret, {
    algorithms: ['HS256']
  });
  console.log(decoded);
} catch (error) {
  console.error('Token verification failed:', error.message);
}
```

### RS256 Example (Node.js with jsonwebtoken)

```javascript
const jwt = require('jsonwebtoken');
const fs = require('fs');

// Load keys
const privateKey = fs.readFileSync('private.pem');
const publicKey = fs.readFileSync('public.pem');

// Signing
const payload = {
  sub: '1234567890',
  name: 'John Doe',
  iat: Math.floor(Date.now() / 1000)
};

const token = jwt.sign(payload, privateKey, {
  algorithm: 'RS256',
  expiresIn: '1h'
});

// Verification
try {
  const decoded = jwt.verify(token, publicKey, {
    algorithms: ['RS256']
  });
  console.log(decoded);
} catch (error) {
  console.error('Token verification failed:', error.message);
}
```

### Generating RSA Keys

```bash
# Generate private key
openssl genrsa -out private.pem 2048

# Generate public key
openssl rsa -in private.pem -pubout -out public.pem
```

## Best Practices

### Token Design
- **Minimal payload**: Include only necessary claims
- **Appropriate expiration**: Balance security and user experience
- **Consistent claims**: Use standard claim names when possible
- **Avoid sensitive data**: Don't include sensitive information in the payload

### Implementation
- **Algorithm allowlisting**: Specify allowed algorithms explicitly
- **Library usage**: Use well-tested JWT libraries
- **Error handling**: Implement proper error handling for token validation
- **Logging**: Log authentication events for monitoring

### Operational
- **Monitor token usage**: Track token creation and validation
- **Key management**: Implement proper key lifecycle management
- **Rate limiting**: Implement rate limiting for token endpoints
- **Revocation strategy**: Plan for token revocation when needed

### Choosing Between HS256 and RS256

**Choose HS256 when:**
- You have a single application or tightly coupled services
- Performance is critical
- Key management complexity needs to be minimal
- You're building internal systems

**Choose RS256 when:**
- You have distributed systems or microservices
- You need to verify tokens without sharing secrets
- You're building APIs for third-party consumption
- Non-repudiation is important
- You need flexible key rotation

## Conclusion

JWTs provide a powerful and flexible way to handle authentication and information exchange. The choice between HS256 and RS256 depends on your specific use case, security requirements, and system architecture. HS256 offers simplicity and performance, while RS256 provides better security and scalability for distributed systems.

Always prioritize security in your implementation, validate all tokens properly, and follow industry best practices for key management and token handling.