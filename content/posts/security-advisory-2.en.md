+++
date = '2026-12-04T10:00:00+03:30'
draft = false
title = 'Eight tech giants warn: prepare for post-quantum cryptography'
description = 'A clear engineering review of the eight-company encryption warning: the real quantum threat, NIST standards and practical migration steps.'
contentType = 'analysis'
categories = ["Security"]
series = ["آزاد"]
tags = ["security", "cryptography", "post-quantum", "nist", "rsa", "ecc"]
cover = { image = "/images/covers/security-advisory-2.png", alt = "Eight tech giants warn: prepare for post-quantum cryptography", hiddenInSingle = true }
+++

On 3 December 2026, reports said that OpenAI, Anthropic, Google, Microsoft, Apple, Amazon, Cloudflare and Oracle had issued a joint warning about moving to quantum-resistant encryption standards. The news is a reminder of how much of today's network security rests on algorithms introduced decades ago.

It does not mean RSA or ECC has suddenly broken. It means we should treat cryptographic lifetime separately from the lifespan of today's algorithms and plan for gradual change.

The relationship behind the warning is simple. {{< term "rsa" "RSA" >}} and {{< term "ecc" "ECC" >}} algorithms rely on problems that classical computers find difficult. {{< term "shor-algorithm" "Shor's algorithm" >}} showed that a sufficiently capable quantum computer could solve factoring and discrete logarithms far more efficiently. The result was theoretical in 1994, and the practical threat still depends on building a sufficiently large, reliable quantum computer.

## The “harvest now, decrypt later” threat

The long-term risk is not only to live traffic. An attacker can capture encrypted records now, retain the keys or ciphertext, and decrypt them later when quantum computing becomes practical.

Every communication does not face the same risk. Short-lived session keys have a much shorter exposure window than legal records, developer credentials or data that must remain confidential for decades.

For engineering, evaluate data by its confidentiality lifetime:

- How long must the data remain confidential?
- When are its keys created, rotated and replaced?
- What key exchange and signature requirements does the current protocol have?
- Which components can be isolated and upgraded first?

If the required confidentiality lifetime exceeds the practical migration window, preparation should start now. This is not an incident-response panic; it is key lifecycle and infrastructure management.

## Where AI fits

AI models can accelerate code analysis, pattern search and vulnerability discovery. They can help find implementation mistakes in commonly used cryptographic code. But the report does not describe AI as the cause of an immediate, working break of RSA or ECC, and no public result has shown such a universal, immediate threat.

Keep three threats separate:

- Quantum computing: a different model that can defeat classes of mathematical assumptions used today.
- AI: a faster analysis and discovery tool that can find weaknesses more quickly.
- Implementation: real bugs, weak key management or nonce reuse that remain exploitable today.

Those are not the same problem. Faster research or better analysis does not mean a practical quantum computer already exists.

## Public-key algorithms most exposed to quantum computing

If a large, reliable quantum computer is built, Shor's algorithm targets the problems that underpin several common public-key cryptography families: integer factorization and discrete logarithms. That is why the algorithms in this table carry greater long-term concern:

| Algorithm or family | Common use | Effect of Shor if a sufficiently capable quantum computer exists |
|---|---|---|
| RSA-2048 / RSA-3072 | Signatures and some encryption or key-exchange uses | Threatens the integer-factorization assumption |
| ECC | Family of signature and key-agreement schemes | Threatens the elliptic-curve discrete-logarithm problem |
| ECDSA | Digital signatures | Vulnerable to Shor |
| ECDH | Key agreement | Vulnerable to Shor |
| Ed25519 | Elliptic-curve digital signatures | Vulnerable to Shor |
| DH / DHE | Key agreement over finite groups | Vulnerable to Shor |
| DSA | Digital signatures | Vulnerable to Shor |

This table does not mean these algorithms have been practically broken today. Such an attack requires a scalable quantum computer with sufficient capability and reliability. Also, TLS is not one algorithm: RSA's role depends on the protocol version and configuration. For example, TLS 1.3 does not support RSA key exchange, although RSA signatures can still be used to authenticate certificates.

The public report about the companies' warning also does not identify a specific algorithm directly affected by AI companies' findings. This table is therefore not a list of algorithms those findings have broken; it summarizes their theoretical exposure to quantum computing.

## Symmetric cryptography and hashes: a different threat

Quantum computing affects {{< term "aes" "AES" >}} and symmetric ciphers differently from RSA and ECC. {{< term "grover-algorithm" "Grover's algorithm" >}} speeds up unstructured search in an idealized model. That reduces the security margin of a symmetric key, but it is not the same as directly breaking the mathematical assumptions behind RSA or ECC. In the table, a “query” means one evaluation of the function that checks a candidate; it is not elapsed attack time or the number of attempts on a classical computer.

| Algorithm | Use | Quantum note |
|---|---|---|
| AES-128 | Symmetric encryption with a 128-bit key | Idealized Grover search needs about 2⁶⁴ quantum queries, reducing its security margin |
| AES-256 | Symmetric encryption with a 256-bit key | About 2¹²⁸ quantum queries in the same model, giving it more margin |
| {{< term "chacha20" "ChaCha20" >}} | Symmetric encryption with a 256-bit key | Not targeted by Shor; key search is also affected by Grover's speedup |
| {{< term "sha-256" "SHA-256" >}} / {{< term "sha-3" "SHA3-256" >}} | 256-bit-output hash function | Shor does not directly apply; quantum preimage and collision search change the generic security margin |

For hashes, output length matters. SHA-256 and SHA3-256 both produce 256-bit digests; SHA-3 is not inherently more resistant to generic quantum attacks than SHA-256 just because of its name or different construction. If more margin is needed, longer-output variants such as SHA-384 or SHA-512 and SHA3-384 or SHA3-512 can be evaluated against the protocol's requirements and support.

## Post-quantum cryptography

{{< term "post-quantum-cryptography" "Post-quantum cryptography" >}} is the family of algorithms designed to resist known attacks by both classical and quantum computers. In August 2024, the US National Institute of Standards and Technology (NIST) approved three standards:

| Standard | Name | Use |
|---|---|---|
| FIPS 203 | {{< term "ml-kem" "ML-KEM" >}} | Key establishment and shared-secret exchange |
| FIPS 204 | {{< term "ml-dsa" "ML-DSA" >}} | Digital signatures |
| FIPS 205 | {{< term "slh-dsa" "SLH-DSA" >}} | Hash-based digital signatures |

**ML-KEM**, derived from CRYSTALS-Kyber, is a key encapsulation mechanism that lets two parties establish a shared secret over a public channel. **ML-DSA**, derived from CRYSTALS-Dilithium, is a public-key signature standard. **SLH-DSA**, derived from SPHINCS+, uses stateless hash-based signatures. They are designed to resist known quantum attacks, not to make future cryptographic research unnecessary.

Replacing an algorithm is not just swapping one library call. Key and signature sizes, handshake protocols, packet lengths, token limits and backward compatibility can all change. Migration has to be measured and reversible.

## Digital assets

Bitcoin and Ethereum rely heavily on digital signatures for ownership. A powerful, reliable quantum computer would weaken the long-term security assumptions behind ECDSA or Ed25519-style signature schemes.

The exposure is not uniform. Some public keys have already been revealed in spending or transaction activity. Other addresses may not expose their public key until a later stage. Revealed public keys create a clearer quantum concern than keys that have not yet been exposed, but that observation is not a reason to rewrite every blockchain protocol immediately.

A blockchain migration would touch:

- The signature and key-agreement algorithms
- Wallets and transaction formats
- Contracts and legacy address structures
- Consensus and recovery processes
- Message size, propagation and latency

The immediate engineering response is to inventory assets and make cryptographic policy replaceable. Replacing every key at once without mapping and testing creates migration errors.

## The distance from the foundations

The biggest message in this warning is not the future of a single algorithm. Much of software development has moved close to frameworks, cloud services and ready-made tools. They are useful, but hiding the cryptographic assumptions beneath them also hides architectural risk.

A software engineer does not need to become a mathematician. But it should be possible to answer:

- What problem was this algorithm chosen to solve?
- What mathematical assumptions support it?
- What does it authenticate or conceal?
- Where can a nonce, IV or key repeat?
- What is the lifetime of the data and key?
- What standards implementation is in use, and what replacement is compatible?

## Practical actions for teams

1. Inventory every use of RSA, ECC, ECDSA and Diffie-Hellman.
2. Assign a confidentiality lifetime to every protected dataset.
3. Record algorithms and upgrade paths for libraries, protocols, HSMs and TLS endpoints.
4. Test approved and supported NIST algorithms in staging environments.
5. Keep migration hybrid while old and new algorithms run under controlled compatibility tests.
6. Add compatibility tests, key-volume tests and rollback before rollout.

Do not replace live protocols only because a new standard looks current. Start with the dependency map, long-lived data and sensitive keys. Build one small proof of concept, and test handshake size, stability and key management before widening scope.

> This article tested no real cryptographic key or third-party service. The findings rely on NIST documentation and public sources; the industry-warning claim is limited to the public report linked below.

## Conclusion

The eight-company warning is a practical reason to plan gradual migration, not evidence of an immediate cryptographic collapse. Today's algorithms remain central to network and signature security. Quantum computing, AI-assisted analysis and continued research may shorten their useful lifetime.

The most useful response works at two levels. First, remove today's implementation mistakes: do not hard-code keys, reuse nonces or omit authentication. Second, make the cryptographic architecture replaceable with a clear inventory, a switchable key-management layer and compatibility tests.

## References

- [Reuters: tech giants warn firms to migrate to advanced encryption, 3 December 2026](https://www.reuters.com/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/)
- [NIST: Approval of Three Post-Quantum Cryptography Standards](https://www.nist.gov/news-events/news/2024/08/announcing-approval-three-federal-information-processing-standards-fips)
- [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST IR 8105: Report on Post-Quantum Cryptography](https://csrc.nist.gov/pubs/ir/8105/final)
- [NIST FIPS 197: Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
- [NIST FIPS 202: SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final)
- [RFC 8439: ChaCha20 and Poly1305](https://www.rfc-editor.org/rfc/rfc8439)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

## What's next

The next post is "Lifetimes in Rust". It examines how Rust tracks the lifetime of references, the same way this article examines the lifetime of cryptographic keys.
