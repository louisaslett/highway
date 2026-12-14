# Demonstration SIMD kernels

Small kernels written with Highway and compiled into this package, using
runtime dispatch (see
[`dispatched_target()`](https://highway.louisaslett.com/reference/supported_targets.md)).
They exist to show that the bundled headers work on the current platform
and to give the package vignette real output; their C++ source is in the
package's `src/` directory.

## Usage

``` r
hwy_demo_exp(x)

hwy_demo_log(x)

hwy_demo_sum(x, na.rm = FALSE)
```

## Arguments

- x:

  A numeric vector. Integer and logical vectors are converted to double.

- na.rm:

  Logical: should missing values (`NA` and `NaN`) be removed?

## Value

`hwy_demo_exp()` and `hwy_demo_log()` return a double vector with the
attributes of `x`; `hwy_demo_sum()` returns a single double.

## Details

`hwy_demo_exp()` and `hwy_demo_log()` return exactly what
[`exp()`](https://rdrr.io/r/base/Log.html) and
[`log()`](https://rdrr.io/r/base/Log.html) return for `NA`, `NaN`,
`Inf`, `-Inf`, `0`, `-0`, negative numbers, subnormal numbers, and
results that overflow or underflow. Such elements are computed as base R
computes them (with the C library, returning `NA` and `NaN` inputs
unchanged); all others use Highway's SIMD `Exp()` and `Log()`, which are
accurate to 1 and 4 units in the last place respectively, so they can
differ from base R in the last bits.

`hwy_demo_sum()` adds the elements with SIMD instructions. Base R adds
in extended precision where the platform has it, so results can differ
from [`sum()`](https://rdrr.io/r/base/sum.html) by rounding. If `x`
contains `NA`, `NaN` or infinite values the result is computed exactly
as [`sum()`](https://rdrr.io/r/base/sum.html) computes it.

## Examples

``` r
x <- c(-1, 0, 0.5, 1, 2, NA, Inf)
hwy_demo_exp(x)
#> [1] 0.3678794 1.0000000 1.6487213 2.7182818 7.3890561        NA       Inf
all.equal(hwy_demo_exp(x), exp(x))
#> [1] TRUE

hwy_demo_log(c(1, exp(1), 10, 0, -1, NA))
#> [1] 0.000000 1.000000 2.302585     -Inf      NaN       NA

y <- seq(0, 1, length.out = 1001)
hwy_demo_sum(y)
#> [1] 500.5
all.equal(hwy_demo_sum(y), sum(y))
#> [1] TRUE
```
