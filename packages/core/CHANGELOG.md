# @idiomark/core

## 0.1.4

### Patch Changes

- [#70](https://github.com/idiomark/idiomark/pull/70) [`7ede4d0`](https://github.com/idiomark/idiomark/commit/7ede4d0810cf853f6050530352ab4eb41ab3f0c2) Thanks [@JordanNewell](https://github.com/JordanNewell)! - Upgrade `@noble/curves` to 2.x. secp256k1 signing and verification keep
  operating on the sha256 digest of the message (`prehash: false`), so
  signatures made by earlier releases still verify and new signatures stay
  byte-compatible.

## 0.1.3

### Patch Changes

- [#56](https://github.com/idiomark/idiomark/pull/56) [`9b416ba`](https://github.com/idiomark/idiomark/commit/9b416badc53e9a7675e84f4df62486b016fcfd32) Thanks [@JordanNewell](https://github.com/JordanNewell)! - Rebuild published tarballs: 0.1.2 shipped without `dist/` (release pipeline
  published before building). 0.1.3 includes built output; 0.1.2 is broken —
  do not use.

## 0.1.2

### Patch Changes

- [#53](https://github.com/idiomark/idiomark/pull/53) [`964a0e4`](https://github.com/idiomark/idiomark/commit/964a0e4c91aeaf0c670cd3b6e84a46d9db7c736f) Thanks [@JordanNewell](https://github.com/JordanNewell)! - Switch package publishing to npm trusted publishing (OIDC).
  Provenance attestations are now attached automatically on every release.
