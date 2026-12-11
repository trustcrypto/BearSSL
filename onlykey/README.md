# OnlyKey additions to BearSSL

These files connect BearSSL to the OnlyKey firmware. They are distributed
under the OnlyKey license in [`LICENSE.txt`](LICENSE.txt) in this directory.
The BearSSL files they build are not modified.

## What the firmware uses

NIST P-384 and P-521 keys and ECDSA signatures:

- BearSSL's generic prime-curve engine (`ec_prime_i31`) for the curve
  arithmetic,
- ECDSA signing with deterministic nonces (RFC 6979), using BearSSL's HMAC and
  HMAC-DRBG,
- SHA-384 and SHA-512 from the firmware's own SHA-2 code, handed to BearSSL
  through two small hash classes, so that BearSSL's hash functions do not have
  to be linked as well.

## Files

| File | Purpose |
|---|---|
| `ok_bearssl.c` | Builds the BearSSL files the firmware needs as one translation unit. It also lists exactly which files those are. |
| `ok_nistec.h`, `ok_nistec.cpp` | The interface the firmware calls: check a private key, compute a public key, sign a digest, hash. Contains the SHA-384 / SHA-512 hash classes for BearSSL. |
| `LICENSE.txt` | The OnlyKey license. |

## How the firmware takes these files

The firmware keeps a flat copy of the BearSSL files it needs in a directory
named `bearssl_src/`: the headers from `inc/`, `src/inner.h`, `src/config.h`,
and the `.c` files named in `ok_bearssl.c`. `ok_bearssl.c` sits next to that
directory and `ok_nistec.*` one level above it, which is why their include
paths look the way they do.

`ok_nistec.cpp` uses the `SHA512` class of the Arduino Cryptography Library
that the firmware already contains, with two small additions there
(`getState()` / `setState()`) to save and restore the hash state.

`ok_bearssl.c` wraps BearSSL's Montgomery multiplication so that
`ok_crypto_yield()` is called regularly during a long operation. The default
does nothing; the firmware provides its own.
