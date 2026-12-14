# Changelog

## highway 1.4.0-1

CRAN release: 2026-12-12

- First release, bundling Google Highway 1.4.0 (commit `2607d3b`).
- Headers for `LinkingTo: highway`, with the upstream layout
  (`#include "hwy/highway.h"`), plus `highway/impl.h` (the dispatch
  runtime, compiled once per package), `highway/r_guard.h` (C++
  exceptions to R errors at `.Call`) and `highway/c_guard.h` (C++
  exceptions to status codes at C interfaces).
- [`use_highway()`](https://highway.louisaslett.com/reference/use_highway.md)
  sets up a package, for C++ or C code.
- [`highway_version()`](https://highway.louisaslett.com/reference/highway_version.md),
  [`supported_targets()`](https://highway.louisaslett.com/reference/supported_targets.md),
  [`compiled_targets()`](https://highway.louisaslett.com/reference/supported_targets.md)
  and
  [`dispatched_target()`](https://highway.louisaslett.com/reference/supported_targets.md)
  report on the bundled library and the CPU;
  [`hwy_demo_exp()`](https://highway.louisaslett.com/reference/hwy_demo_exp.md),
  [`hwy_demo_log()`](https://highway.louisaslett.com/reference/hwy_demo_exp.md)
  and
  [`hwy_demo_sum()`](https://highway.louisaslett.com/reference/hwy_demo_exp.md)
  are demonstration kernels.
- Local changes to Highway (details in `inst/COPYRIGHTS`; patches in
  `tools/patches/`):
  - 0001: the default abort handler throws `highway::abort_error`
    instead of writing to `stderr` and calling `abort()`; the default
    warning handler is silent.
  - 0002: Highway’s runtime symbols have hidden visibility, so packages
    that each compile the runtime cannot interfere with each other.
  - 0003: `highway/config.h` is included by `hwy/detect_targets.h`.
  - 0004, 0005, 0006: source fixes for `-pedantic` and
    `-Wignored-attributes` warnings.
  - 0007: Highway’s diagnostic-suppression pragmas are compiled out
    (CRAN policy).
  - 0008: format-string checking uses the GNU archetype on MinGW
    (Rtools), avoiding false `-Wformat` warnings.
  - 0009: on Arm NEON with GCC, `Undefined()` returns a zero vector,
    avoiding `-Wmaybe-uninitialized` warnings.
- Not bundled: tests, sorting (`vqsort`), the thread pool, the random
  number generator, benchmarking helpers, and the SIMD back ends for
  POWER, s390x, RISC-V, LoongArch and WebAssembly (those architectures
  use Highway’s portable EMU128 target).
