# blood-fernet

Fernet symmetric authenticated tokens in pure Blood, compatible with Python
`cryptography.fernet` and other Fernet implementations.

Token = URL-safe base64 (with padding) of
`0x80 || timestamp (8 bytes, big-endian Unix seconds) || IV (16) || AES-128-CBC(PKCS7(plaintext)) || HMAC-SHA256 (32)`.

The 32-byte key splits as in Python Fernet: the first 16 bytes sign (HMAC-SHA256), the last
16 encrypt (AES-128-CBC). AES-128 is implemented in the package (`aes.blood`); SHA-256,
HMAC-SHA256, constant-time comparison and base64 come from `std`. No dependencies.

## Requirement: Blood 0.0.29 (pre-alpha)

Tested with `blood 0.0.29` on Linux x86-64 and macOS arm64. The crypto primitives of Blood are unaudited; this package is not
for production use.

## Install

```sh
blood pkg add github:blood-nc/blood-fernet@v0.1.2 --path=pkg/fernet
```

`blood pkg add` prints the access the package needs (`.Clock` and `.Random`) and
edits nothing; add the printed lines to your manifest and run `blood pkg lock`.

A community package; not affiliated with the Blood project.

## Example

```sh
cd examples/fernet
blood build fernet_example.main -o ./roundtrip
./roundtrip
```

Encrypts and decrypts a message with a passphrase-derived key and prints the token and the
plaintext. The example is compiled in the test run.

## What it is NOT

- Not a key-derivation scheme: `Key.from_passphrase` is a plain SHA-256 of the text. Use a
  slow KDF (argon2/scrypt/PBKDF2) outside this package for real passphrases.
- No `MultiFernet` key rotation, no key wiping (the key is a `Copy` value), no streaming.
- AES-128 is a straightforward table-based FIPS 197 implementation; it is not constant-time
  with respect to cache timing (like most software AES without AES-NI).
- Not verified: interoperability with any implementation other than Python `cryptography`
  (the Fernet spec is language-neutral, but only Python vectors are in the tests).

## How it was checked

- FIPS 197 Appendix B and C.1 AES-128 test vectors (known-answer tests) and PKCS7 padding.
- Tokens generated with Python `cryptography.fernet` (`cryptography` 51.0.1, CPython 3.12):
  empty, one-block, 200-byte, UTF-8 Cyrillic plaintexts, passphrase and base64 keys.
- Deterministic-IV encryption, tampering, wrong key, wrong version, malformed tokens, bad
  padding under a valid HMAC, TTL expiry.
- 22 tests in `fernet_tests.blood`.

## Known differences

- Errors are a small enum (`InvalidKey`, `InvalidToken`, `Expired`) instead of Python's
  exception hierarchy.
- Python accepts any base64-decodable 32-byte key; this package accepts 32 raw bytes or a
  44-character URL-safe base64 key.

## Layout

```
pkg/fernet       AES-128, Fernet key/encrypt/decrypt
examples/fernet  runnable example member
workspace.blood  workspace
```

## License

MIT, see `LICENSE`.
