# rmep-bench

RMEP cryptographic primitive benchmark binaries.

- **Binaries only**: bench_avx2, bench_ref (Linux x86-64 + Windows x64).
- **Algorithm source code is NOT included** — proprietary IP.
- License (binaries): free to execute / redistribute / publish results.
- Designer: Kiwoong Eom <eric.eom@gmail.com>

## Usage

```
./bench_avx2 <size_bytes>
# → final line: RESULT_NS_PER_BYTE=<value>
```

## Reproducibility

Tarball SHA-256: `03e7e5802708bf48a694835e0529f34e2d9d7e91af11e82d99c701b0607f0b28` (162 KB)

## Performance measurements

Single-stream throughput on AMD Threadripper 3960X (Zen 2, 3.8 GHz, MSVC `/O2 /arch:AVX2`):

| Implementation | ns/byte (asymptotic) | cycles/byte |
|---|---:|---:|
| Reference C99 (byte-per-cell) | 768.66 | 2 920 |
| AVX2 (`__m256i` packed) | 8.52 | 32.4 |

Full 37-variant matrix + fairness audit + RFC 3161 timestamp: see Releases.

## Phoronix Test Suite

This binary is the back-end for the Phoronix Test Suite profile
`pts/rmh-256-sc` (pending merge into phoronix-test-suite/test-profiles).
