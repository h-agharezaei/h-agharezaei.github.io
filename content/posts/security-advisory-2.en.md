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

The core technical point is simple: {{< term "rsa" "RSA" >}} and {{< term "ecc" "ECC" >}} rely on problems that are difficult for classical computers. {{< term "shor-algorithm" "Shor's algorithm" >}} showed that a sufficiently powerful quantum computer could solve integer factoring and discrete logarithms much more efficiently. That does not mean today's cryptography is broken. A practical attack would require a quantum computer with enough stable qubits and a sufficiently low error rate. Shor's algorithm was introduced in 1994; its theoretical implications have been understood for decades.

## The “harvest now, decrypt later” threat

One long-term concern is “harvest now, decrypt later.” An attacker could record encrypted traffic today and keep the ciphertext, then try to decrypt it if a capable quantum computer becomes available in the future.

The importance of this threat depends on how long the data must remain confidential. Data that must stay secret for decades—such as legal files or sensitive records—can remain valuable to an attacker who stores its ciphertext. Regularly rotating session keys is useful, but it does not replace assessing the risk to long-lived data.

For each data category, ask:

- How long must the data remain confidential?
- When are its keys created, rotated and replaced?
- What key exchange and signature requirements does the current protocol have?
- Which components can be isolated and upgraded first?

If data must remain confidential longer than the time available to migrate the infrastructure, preparation should begin early. This is not an emergency declaration; it is lifecycle management for data and keys.

## What role does AI play in this warning?

AI models can speed up code analysis and pattern search, and help find implementation vulnerabilities. But the report does not say that AI has broken RSA or ECC. Nor has public evidence shown that these algorithms have been practically broken at scale.

Keep three threats separate:

- Quantum computing: a different model that can defeat classes of mathematical assumptions used today.
- AI: a faster analysis and discovery tool that can find weaknesses more quickly.
- Implementation: real bugs, weak key management or nonce reuse that remain exploitable today.

Those are not the same problem. Faster research or better analysis does not mean a practical quantum computer already exists.

## Public-key algorithms most exposed to quantum computing

If a quantum computer with sufficient capability and reliability is built, Shor's algorithm could solve problems that underpin several common public-key cryptography families: integer factorization and discrete logarithms. That is why the algorithms in this table are a greater long-term concern:

| Algorithm or family | Common use | Effect of Shor if a sufficiently capable quantum computer exists |
|---|---|---|
| RSA-2048 / RSA-3072 | Signatures and some encryption or key-exchange uses | Threatens the integer-factorization assumption |
| ECC | Family of signature and key-agreement schemes | Threatens the elliptic-curve discrete-logarithm problem |
| ECDSA | Digital signatures | Vulnerable to Shor |
| ECDH | Key agreement | Vulnerable to Shor |
| Ed25519 | Elliptic-curve digital signatures | Vulnerable to Shor |
| DH / DHE | Key agreement over finite groups | Vulnerable to Shor |
| DSA | Digital signatures | Vulnerable to Shor |

This table does not mean these algorithms have been practically broken today; such an attack requires a scalable, reliable quantum computer. TLS is also not a cryptographic algorithm: it is a protocol that uses different algorithms depending on its version and configuration. For example, TLS 1.3 does not support RSA key exchange, although RSA signatures can still be used for authentication.

The public report about the companies' warning does not identify which algorithms, if any, were directly affected by the AI companies' findings. This table is not a list of algorithms those findings have broken; it summarizes their theoretical exposure to quantum computing.

## Symmetric cryptography and hashes: a different threat

Quantum computing affects {{< term "aes" "AES" >}} and symmetric ciphers differently from RSA and ECC. {{< term "grover-algorithm" "Grover's algorithm" >}} speeds up unstructured search in an idealized model. That reduces the security margin of a symmetric key, but it is not the same as breaking the mathematical assumptions behind RSA or ECC. In the table, a “query” is one call to the idealized quantum test for a candidate key. It is not elapsed time or a count of attempts on a classical computer.

| Algorithm | Use | Quantum note |
|---|---|---|
| AES-128 | Symmetric encryption with a 128-bit key | Idealized Grover search needs about 2⁶⁴ quantum queries, reducing its security margin |
| AES-256 | Symmetric encryption with a 256-bit key | About 2¹²⁸ quantum queries in the same model, giving it more margin |
| {{< term "chacha20" "ChaCha20" >}} | Symmetric encryption with a 256-bit key | Not targeted by Shor; key search is also affected by Grover's speedup |
| {{< term "sha-256" "SHA-256" >}} / {{< term "sha-3" "SHA3-256" >}} | 256-bit-output hash function | Shor does not directly apply; quantum search for an input matching a hash (a preimage) or two inputs with the same hash (a collision) reduces the generic security margin |

For hash functions, output length matters. SHA-256 and SHA3-256 both produce 256-bit digests; the different construction of SHA-3 does not by itself make it stronger against generic quantum attacks. If more security margin is needed, longer-output variants such as SHA-384, SHA-512, SHA3-384 or SHA3-512 can be evaluated based on the protocol's needs and support.

## Post-quantum cryptography

{{< term "post-quantum-cryptography" "Post-quantum cryptography" >}} is a family of algorithms designed to resist known attacks from both classical and quantum computers. In August 2024, the US National Institute of Standards and Technology (NIST) approved three standards:

| Standard | Name | Use |
|---|---|---|
| FIPS 203 | {{< term "ml-kem" "ML-KEM" >}} | Key establishment and shared-secret exchange |
| FIPS 204 | {{< term "ml-dsa" "ML-DSA" >}} | Digital signatures |
| FIPS 205 | {{< term "slh-dsa" "SLH-DSA" >}} | Hash-based digital signatures |

**ML-KEM**, derived from CRYSTALS-Kyber, is a key encapsulation mechanism that lets two parties establish a shared secret over a public channel. **ML-DSA**, derived from CRYSTALS-Dilithium, is a public-key signature standard. **SLH-DSA**, derived from SPHINCS+, uses stateless hash-based signatures. They are designed to resist known quantum attacks, not to make future cryptographic research unnecessary.

Replacing an algorithm is not just swapping one library call. Key and signature sizes, handshake protocols, packet lengths, token limits and backward compatibility can all change. Migration has to be measured and reversible.

## Digital assets

In Bitcoin and Ethereum, digital signatures verify that a transaction is authorized by the owner of the assets. If a sufficiently capable quantum computer is built, the security assumptions behind ECDSA and Ed25519 would no longer be reliable.

Not all addresses face the same exposure. In some address schemes, the public key is not revealed until the assets are spent; in others, it may already be visible on-chain. If a capable quantum computer exists, when the public key becomes visible affects how long the assets are exposed. This alone does not mean every blockchain needs an immediate migration.

A blockchain migration could affect:

- The signature and key-agreement algorithms
- Wallets and transaction formats
- Smart contracts and legacy address structures
- Compatibility and asset-recovery procedures
- Message sizes and their effect on transaction latency and propagation

For operators, a practical first step is to inventory assets and document cryptographic policies. Replacing keys without mapping dependencies and testing first can itself cause migration failures.

## The distance from the foundations

The important message in this warning is not just the future of one algorithm. Software development increasingly relies on frameworks, cloud services and ready-made tools. They are useful, but if a team does not know why an underlying cryptographic algorithm was chosen or what assumptions it depends on, the architecture may rest on assumptions no one has reviewed.

A software engineer does not need to become a mathematician, but should be able to answer:

- Why was this algorithm chosen, and what problem does it solve?
- What mathematical assumption does its security depend on?
- In this use, what does it keep confidential or authenticate?
- Where can a nonce, IV or key repeat?
- How long must the data and key remain protected?
- Which standard and implementation are in use, and how compatible is a replacement?

## Practical actions for teams

1. List where RSA, ECC, ECDSA and Diffie-Hellman are used in your systems.
2. Assign a confidentiality lifetime to every protected dataset.
3. For each library, protocol, HSM and TLS endpoint, record the algorithms in use and how they can be upgraded.
4. Test NIST-standardized algorithms in staging with the libraries your systems use.
5. Where the protocol supports it, test old and new algorithms side by side during migration.
6. Before rollout, test compatibility, key and message sizes, and the ability to roll back.

Do not replace a live protocol simply because a newer standard has appeared. First identify system dependencies, long-lived data and sensitive keys. Then build a small proof of concept and test message sizes, handshake stability and key management.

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

The next post is "Lifetimes in Rust", shifting from cryptographic key lifecycles to the rules Rust uses to track how long references remain valid.
