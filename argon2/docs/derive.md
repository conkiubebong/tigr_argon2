# Key derivation

There are two functions. Use `ar_hash` unless you need a secret key.

| | `ar_hash` (`argon2_modes`) | `argon2_hash` (`argon2`) |
|---|---|---|
| Variants | Argon2d, Argon2i, Argon2id | Argon2d only |
| Versions | 16 and 19 | 19 |
| Secret key | no | yes |
| Native build | works | crashes |

## ar_hash

`ar_hash(algo: int, version: int, m_kib: int, t: int, p: int, pwd: list[int], salt: list[int], data: list[int], tag_len: int) -> list[int]`

`algo` is `AR_D`, `AR_I` or `AR_ID`; `m_kib` is memory in KiB, `t` passes, `p` lanes, `data` the associated data (may be empty).

The function does not check its arguments. The caller must ensure:

- `ar_geometry_ok(m_kib, t, p, tag_len)`: `m_kib >= 8`, `m_kib >= 8 * p`, `t >= 1`, `1 <= p <= 16777215`, `tag_len >= 4`;
- `version` is 16 or 19;
- `salt` has at least 8 bytes;
- `m_kib <= AR_MAX_KIB` (1048576).

`ar_block_count(m_kib, p)` gives the number of 1 KiB blocks actually used (memory is rounded down to a multiple of `4 * p`).

```tigr
from argon2_modes import ar_hash, ar_geometry_ok, AR_ID

def main() -> None:
    password: list[int] = [112, 97, 115, 115]
    salt: list[int] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    no_data: list[int] = []
    # small costs for the example, not for real passwords
    if ar_geometry_ok(64, 2, 1, 32):
        tag: list[int] = ar_hash(AR_ID, 19, 64, 2, 1, password, salt, no_data, 32)
        print(tag)

main()
```

## argon2_hash

`argon2_hash(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int) -> list[int]`

Note the argument order: lanes, tag length, memory, passes, type.

Limits:

- Pass `0` (Argon2d) as `argon2_type`. The number is written into the initial hash, but block addressing is always Argon2d, so `1` and `2` do **not** give Argon2i or Argon2id. Use `ar_hash` for those.
- Arguments are not checked.
- With DaoMai 0.2.7 on Windows x64, a native build of a program calling `argon2_hash` stops with an access violation. It works under `daomai run`.

```tigr
from argon2 import argon2_hash

def main() -> None:
    password: list[int] = [112, 97, 115, 115]
    salt: list[int] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    secret: list[int] = [9, 9, 9, 9, 9, 9, 9, 9]
    no_data: list[int] = []
    tag: list[int] = argon2_hash(password, salt, secret, no_data, 4, 32, 32, 3, 0)
    print(tag)

main()
```

Run this one with `daomai run`. The tests check `argon2_hash` against the Argon2d test vector of RFC 9106 section 5.1.
