# Module map

Generated from the current .tg source tree for **tigr_argon2**.

- Distribution/import identifiers: `argon2, blake2b, argon2_modes, argon2_phc`

## Capabilities

Install with `daomai install tigr_argon2`. Imports: `argon2`, `blake2b`, `argon2_modes`, `argon2_phc`. Dependencies: `tigr_bytesutil`. Verified targets: Windows x64, native release build (except `argon2_hash`, which crashes in a native build with DaoMai 0.2.7). See the [documentation](docs/README.md).

| Task | Public API | Source owner |
| --- | --- | --- |
| Derive a key from a password, salt and explicit memory, lane and pass costs | `argon2_hash` | `argon2/_argon2d.tg` |
| Compute a BLAKE2b digest of a byte buffer | `blake2b` | `argon2/_blake2b.tg` |
| Argon2d/i/id tag with version, lanes and associated data | `ar_hash` | `argon2_modes.tg` |
| Parse and verify PHC strings, build the default Argon2id string | `phc_parse`, `phc_verify`, `phc_hash_with_salt` | `argon2_phc.tg` |

`argon2_hash` supports Argon2d (variant 0) only. The BLAKE2b API accepts unkeyed input and a digest length of 1 to 64 bytes.

## Source ownership

- `argon2_modes.tg`, `argon2_phc.tg`

- `argon2/__init__.tg`
- `blake2b.tg`
- `argon2/_blake2b.tg`
- `argon2/_argon2d.tg`

## Documentation, tests and benchmarks

- `argon2/docs/`: user documentation; [index](docs/README.md).
- `tests/`: `test_*.tg` programs; the benchmark source is in `tests/benchmarks/`.

## Public API

- `argon2/_blake2b.tg` — `blake2b_iv()`
- `argon2/_blake2b.tg` — `blake2b_rotr(x: u64, n: int)`
- `argon2/_blake2b.tg` — `blake2b(data: list[int], outlen: int)`
- `argon2/_blake2b.tg` — `compress(h_in: Array[u64, 8], data: list[int], total_len: int, block_offset: int, t0: u64, t1: u64, is_last: bool)`
- `argon2/_blake2b.tg` — `g_mix(v: Array[u64, 16], a: int, b: int, c: int, d: int, x: u64, y: u64)`
- `argon2/_blake2b.tg` — `le_bytes_to_u64(data: list[int], offset: int)`
- `argon2/_blake2b.tg` — `le_word_from(data: list[int], total_len: int, base: int)`
- `argon2/_blake2b.tg` — `sigma_row(round_idx: int)`
- `argon2/_blake2b.tg` — `u64_to_le_bytes(v: u64, out: list[int])`
- `argon2/_blake2b.tg` — `words_from_block(data: list[int], total_len: int, block_offset: int)`
- `argon2/_argon2d.tg` — `append_all(dst: list[int], src: list[int])`
- `argon2/_argon2d.tg` — `argon2_g(x: list[u64], y: list[u64])`
- `argon2/_argon2d.tg` — `argon2_hash(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int)`
- `argon2/_argon2d.tg` — `blake2b_into(data: list[int], outlen: int, out: list[int])`
- `argon2/_argon2d.tg` — `build_h0_input(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int)`
- `argon2/_argon2d.tg` — `bytes_to_u64_words(data: list[int])`
- `argon2/_argon2d.tg` — `copy_block_from_memory(memory: list[u64], block_idx: int)`
- `argon2/_argon2d.tg` — `fill_memory(memory: list[u64], p: int, m_prime: int, t: int)`
- `argon2/_argon2d.tg` — `fill_one_block(memory: list[u64], p: int, lane_length: int, segment_length: int, pass_i: int, slice_i: int, lane: int, idx: int)`
- `argon2/_argon2d.tg` — `gb_mix(v: Array[u64, 16], a: int, b: int, c: int, d: int)`
- `argon2/_argon2d.tg` — `gb_step(v: Array[u64, 16])`
- `argon2/_argon2d.tg` — `h_prime(input_bytes: list[int], outlen: int)`
- `argon2/_argon2d.tg` — `le32_append(n: int, out: list[int])`
- `argon2/_argon2d.tg` — `lo32(x: u64)`
- `argon2/_argon2d.tg` — `permute_col(blk: list[u64], c: int)`
- `argon2/_argon2d.tg` — `permute_p(blk: list[u64])`
- `argon2/_argon2d.tg` — `permute_row(blk: list[u64], row: int)`
- `argon2/_argon2d.tg` — `seed_lane_initial_blocks(memory: list[u64], h0: list[int], lane: int, lane_length: int)`
- `argon2/_argon2d.tg` — `words_to_bytes(words: list[u64])`

## Dependencies

- `argon2/__init__.tg` → `argon2._argon2d`
- `argon2/__init__.tg` → `blake2b`
- `blake2b.tg` → `argon2._blake2b`
- `blake2b.tg` → `byteints`
- `argon2/_blake2b.tg` → `byteints`
- `argon2/_argon2d.tg` → `blake2b`
