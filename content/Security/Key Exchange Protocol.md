---
tags:
  - security
  - cryptography
aliases:
  - Internet Key Exchange
  - IKE
  - KEP
  - Key Exchange Algorithms
---
These are protocols that ensure key exchanges through unencrypted mediums do not leak any information to outside observers.
Used to setup [[Security Associations]] by sending the shared key to establish it.
# Modes
- Main Mode: Hashes and encrypts shared key
- Aggressive mode: Shared key is sent over plaintext
# Protocol
- [[Diffie Hellman Key Exchange]]
- [[Quantum Key Exchange]]
- [[RSA]]