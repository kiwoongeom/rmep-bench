# rmep-bench

Benchmark binaries for the RMH-256-SC cryptographic hash function.

## Contents

Compiled binaries only. Algorithm source code is the author's proprietary
IP and is **not** included.

| File | Platform |
|---|---|
| `bench_ref`      | Linux x86-64 |
| `bench_avx2`     | Linux x86-64 |
| `bench_ref.exe`  | Windows x64 |
| `bench_avx2.exe` | Windows x64 |

License (binaries): free to execute, redistribute unmodified, and publish
measurement results.

## Usage

```
./bench_avx2 <size_bytes>
```

Output: final line `RESULT_NS_PER_BYTE=<value>`.

## Integrity verification

Latest release tarball: `rmep-bench-1.0.0.tar.gz` (162 KB).

```
sha256sum rmep-bench-1.0.0.tar.gz
# expected:
# 03e7e5802708bf48a694835e0529f34e2d9d7e91af11e82d99c701b0607f0b28  rmep-bench-1.0.0.tar.gz
```

## Contact

Kiwoong Eom <eric.eom@gmail.com>
