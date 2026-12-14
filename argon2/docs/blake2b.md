# BLAKE2b

`blake2b(data: list[int], outlen: int) -> list[int]`

BLAKE2b (RFC 7693) without a key. `outlen` is the digest length, 1 to 64 bytes; it is not checked.

```tigr
from blake2b import blake2b

def main() -> None:
    digest: list[int] = blake2b([97, 98, 99], 64)
    print(len(digest))    # 64
    print(digest[0])      # 186 (0xba)

main()
```

There is no streaming interface: the whole input is passed in one call.

The import also exposes the parts the digest is built from (`blake2b_iv`, `blake2b_rotr`, `compress`, `g_mix`, `sigma_row`, `words_from_block`, `le_word_from`, `le_bytes_to_u64`, `u64_to_le_bytes`); see the [module map](../MODULE_MAP.md).
