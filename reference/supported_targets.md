# SIMD targets: supported, compiled and dispatched

Highway calls each instruction set it can generate code for a *target*,
for example `"SSE2"`, `"AVX2"`, `"AVX3"` (AVX-512) or `"AVX3_SPR"` on
x86-64 and `"NEON"` or `"SVE2"` on arm64. `"EMU128"` and `"SCALAR"` are
portable fallbacks that need no SIMD instructions.

## Usage

``` r
supported_targets()

compiled_targets()

dispatched_target()
```

## Value

A character vector (length one for `dispatched_target()`).

## Details

- `supported_targets()` lists the targets the current CPU and operating
  system can run.

- `compiled_targets()` lists the targets compiled into this package's
  own demonstration kernels. A package that uses Highway compiles its
  own set, which depends on its compiler and settings.

- `dispatched_target()` gives the target this package's kernels actually
  use on this machine: the best one that is both compiled and supported.

Targets are listed best first.

## Examples

``` r
supported_targets()
#> [1] "AVX3_DL" "AVX3"    "AVX2"    "SSE4"    "SSSE3"   "SSE2"    "EMU128" 
#> [8] "SCALAR" 
compiled_targets()
#> [1] "AVX10_2"   "AVX3_SPR"  "AVX3_ZEN4" "AVX3_DL"   "AVX3"      "AVX2"     
#> [7] "SSE4"      "SSSE3"    
dispatched_target()
#> [1] "AVX3_DL"
```
