---
"@idiomark/core": patch
---

Upgrade `@noble/curves` to 2.x. secp256k1 signing and verification keep
operating on the sha256 digest of the message (`prehash: false`), so
signatures made by earlier releases still verify and new signatures stay
byte-compatible.
