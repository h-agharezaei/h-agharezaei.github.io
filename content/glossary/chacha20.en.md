+++
title = "ChaCha20"
summary = "A 256-bit-key symmetric stream cipher used in the authenticated ChaCha20-Poly1305 construction."
category = "Security"
related = ["aes-gcm", "post-quantum-cryptography"]
posts = ["security-advisory-2"]
+++

ChaCha20 is a symmetric stream cipher with a 256-bit key. It does not authenticate messages by itself; the common IETF construction combines it with Poly1305.
