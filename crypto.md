# encryption and hashing

## part 1: symmetric encryption

One key, used to both lock and unlock. Same key on both ends.

**Examples:** AES (the one that matters), ChaCha20. Older stuff you still see on the exam: 3DES (deprecated), DES (dead), RC4 (broken, don't).

**Good:** fast. Fast enough to encrypt a whole disk or a video stream.

**The problem:** the key. If you have 500 clients, you either share one key with everyone (bad) or manage 500 keys (painful). And you have to get the key to the other side without sending it over the same channel you're protecting. That's the key distribution problem, and it's the whole reason asymmetric encryption exists.

**Where you see it:** full disk encryption, file encryption, database encryption, and the actual data in every TLS connection after the handshake.

## part 2: asymmetric encryption

Two keys that are mathematically linked: a public key anyone can have, and a private key only you have. What one encrypts, only the other can decrypt.

**Examples:** RSA, ECC (elliptic curve - shorter keys, same strength, so it's what modern stuff uses).

**Good:** solves key distribution. You publish your public key. Someone encrypts to you with it. No shared secret needed up front.

**Bad:** slow. Hundreds of times slower than symmetric, so you never use it for bulk data.

**Where you see it:** the start of a TLS connection (to agree on a symmetric session key), signing, certificates, SSH keys.

**Key exchange:** the trick of agreeing on a shared secret over a public channel without ever sending the secret. Diffie-Hellman, and the ephemeral version (ECDHE) gives you *forward secrecy* - if the server's long-term key leaks later, old recorded sessions still can't be decrypted, because each session had its own throwaway key.

**So why both?** Because each one is bad at what the other is good at. TLS uses asymmetric to safely agree a key, then symmetric to encrypt the actual traffic. That combination is most of the internet.

## part 3: hashing

A one-way function. Feed it anything, get a fixed-length fingerprint out. Same input always gives the same output. Change one byte of input and the output changes completely. You can't go backwards.

**Examples:** SHA-256, SHA-3. Broken and should not be used for security: MD5, SHA-1 (both have practical collisions).

**Not encryption.** There's no key and no reverse. If a site emails you your password back, they were storing it badly.

**Used for:**
- integrity - a download page lists the SHA-256, you check it matches
- password storage - store the hash, not the password
- signatures - see below

**Salting:** before hashing a password, add a random value unique per user and store it alongside. Two users with the same password then get different hashes, which kills precomputed rainbow tables. Passwords should also use a deliberately *slow* hash (bcrypt, scrypt, Argon2, PBKDF2) - fast is a feature for file integrity and a bug for passwords. A "pepper" is an extra secret value kept separately from the database.

## the bit people mix up: digital signatures

Signing is not encrypting the message. It's:

1. hash the message
2. encrypt that hash with *your private key*
3. send message + signature

The receiver hashes the message themselves, decrypts your signature with your *public* key, and compares. Match means it really came from whoever holds that private key and it wasn't changed.

That gives integrity, authenticity and non-repudiation. It gives you no confidentiality at all - the message is still readable.

## certificates and PKI, in one paragraph

A certificate is a public key plus an identity (a domain name, a person) signed by a Certificate Authority. Your browser trusts a set of CAs, so when github.com presents a cert signed by one of them for the name github.com, the browser believes the key belongs to github.com. That's the chain of trust. PKI is all the machinery around it - issuing, revoking (CRL/OCSP), renewing.

## which one for which job

- **data at rest** - symmetric (AES). It's the only thing fast enough
- **data in transit** - TLS, which is both: asymmetric to agree a key, symmetric for the data
- **passwords** - salted slow hash. Never encryption, you should never be able to read them back
- **file integrity** - hash, compare against a known good value
- **proving who sent something** - digital signature
- **proving a site is who it says** - certificate
- **key agreement over an open channel** - Diffie-Hellman / ECDHE

## what I'd get wrong in a question

- calling a hash "encryption" - the exam will catch that
- thinking asymmetric encryption is used for bulk data (it's far too slow)
- forgetting signatures give integrity and authenticity but not confidentiality
- mixing up hashing a password (integrity-ish use, but really about not storing the real thing) with encrypting it

## still fuzzy

- the exact maths behind ECC - I know why it's used, not how it works
- where "non-repudiation" is really guaranteed in practice, since a stolen private key breaks the whole idea
