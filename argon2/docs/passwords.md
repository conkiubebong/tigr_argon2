# Password hashing

Import `argon2_phc`. It produces and reads PHC strings the way the Rust crates `argon2` 0.5.3 and `password-hash` 0.5.0 do; the tests compare against values produced by those crates.

```tigr
from argon2_phc import phc_hash_with_salt, phc_verify, phc_parse, PhcHash

def main() -> None:
    # use 16 fresh random bytes for every password
    salt: list[int] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    stored: str = phc_hash_with_salt("hunter2", salt)
    print(phc_verify(stored, "hunter2"))        # True
    h: PhcHash = phc_parse(stored)
    print(h.alg)                                # argon2id
    print(h.version)                            # 19
    print(len(h.tag))                           # 32

main()
```

Build it natively; see [speed](README.md#speed).

## Hashing

`phc_hash_with_salt(password: str, salt: list[int]) -> str`

Argon2id, version 19, m=19456 KiB, t=2, p=1, 32-byte tag. The password is hashed as its UTF-8 bytes. The salt is not checked here: pass 16 bytes. A salt shorter than 8 bytes gives a string that `phc_verify` rejects.

The costs are fixed. For other costs, compute the tag with [`ar_hash`](derive.md#ar_hash).

## Verifying

`phc_verify(stored: str, password: str) -> bool`

The algorithm (`argon2d`, `argon2i`, `argon2id`), version (16 or 19; 19 when absent), `m`, `t`, `p`, `data` and tag length are taken from the stored string. It returns `False` when:

- the string does not parse, or has no salt or no tag;
- the algorithm or version is another one, or a parameter is unknown;
- the salt decodes to fewer than 8 bytes;
- the parameters are out of range (see `ar_geometry_ok` in [key derivation](derive.md#ar_hash));
- `m` is above 1048576 KiB (1 GiB). The Rust crate would try to allocate it; this library refuses;
- the tag does not match.

A `keyid` parameter is accepted and not used. The tags are compared over their whole length with no early exit, but the compiler gives no timing guarantee.

## Parsing

`phc_parse(s: str) -> PhcHash` parses without hashing; check `ok` before reading other fields.

| Field | Meaning |
|---|---|
| `ok: bool` | the string is a valid PHC string |
| `alg: str` | algorithm identifier |
| `version: int` | `v=` value, -1 when absent |
| `names: list[str]`, `values: list[str]` | parameters, in order |
| `has_salt: bool`, `salt: str` | salt field, still Base64 text |
| `has_hash: bool`, `tag: list[int]` | decoded tag (10 to 64 bytes) |

`phc_phc_ok(s: str) -> bool` is `phc_parse(s).ok`: a shape check only. It accepts any well-formed algorithm name, so `True` does not mean `phc_verify` can check the string.
