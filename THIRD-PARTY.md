# Third-party material

- The AES-128 implementation in `pkg/fernet/aes.blood` follows FIPS 197 (the published AES
  standard, algorithm and test vectors). No code was copied from another implementation.
- The tokens in `pkg/fernet/fernet_tests.blood` were generated anew with Python's
  `cryptography` package (`cryptography.fernet`) and are test vectors only; `cryptography` is
  Apache-2.0/BSD and is not redistributed.
- SHA-256, HMAC-SHA256 and base64 come from Blood's `std`.
