# tigr-argon2

Argon2 password hashing (PHC strings, as the Rust `argon2` crate writes them), Argon2 key derivation and BLAKE2b for Tigr. Tested on Windows x64.

## Install

```
daomai install tigr-argon2
```

## Quick start

```tigr
from argon2_phc import phc_hash_with_salt, phc_verify

def main() -> None:
    # use 16 fresh random bytes for every password; this library has no random source
    salt: list[int] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    stored: str = phc_hash_with_salt("correct-horse-battery-staple", salt)
    print(stored)                                                  # $argon2id$v=19$m=19456,t=2,p=1$...
    print(phc_verify(stored, "correct-horse-battery-staple"))      # True
    print(phc_verify(stored, "wrong-password"))                    # False

main()
```

Build it natively (`daomai build -o app.exe app.tg`): the default cost is very slow under `daomai run`.

## Imports

| Import | Gives | Page |
|---|---|---|
| `argon2_phc` | hash and verify `$argon2id$...` password strings | [Password hashing](argon2/docs/passwords.md) |
| `argon2_modes` | Argon2d, Argon2i and Argon2id tags with chosen costs | [Key derivation](argon2/docs/derive.md) |
| `argon2` | `argon2_hash`: Argon2d only, with a secret key | [Key derivation](argon2/docs/derive.md#argon2_hash) |
| `blake2b` | unkeyed BLAKE2b digests | [BLAKE2b](argon2/docs/blake2b.md) |

Full index: [argon2/docs/README.md](argon2/docs/README.md). Licence: MIT or Apache-2.0.
