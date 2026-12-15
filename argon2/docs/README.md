# tigr_argon2 documentation

- [Password hashing](passwords.md): PHC strings, verification rules, parsing.
- [Key derivation](derive.md): `ar_hash` and `argon2_hash`.
- [BLAKE2b](blake2b.md): unkeyed digests.

Binary data is a `list[int]` of bytes (0 to 255). The library has no random source: the caller supplies salts.

## Platforms

Verified on Windows x64. Other targets have not been verified.

## Speed

Build programs that use the default password cost (19456 KiB, 2 passes) natively with `daomai build`. In one measurement with DaoMai 0.2.7 on Windows x64, one such hash took about 55 seconds under `daomai run`, while a native program doing one hash and two verifications finished in about 1 second.

## Dependencies

`tigr_bytesutil`.

## Where the code is

The [module map](../MODULE_MAP.md) lists each file and its public names.
