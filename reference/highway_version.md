# Version of the bundled Highway library

Reports the version of the 'Highway' headers bundled in this package, as
compiled into it. The package version has the form
`<Highway version>-<packaging revision>`, so `1.4.0-1` is the first
release of this package bundling Highway 1.4.0.

## Usage

``` r
highway_version()
```

## Value

A [numeric_version](https://rdrr.io/r/base/numeric_version.html) such as
`1.4.0`.

## Examples

``` r
highway_version()
#> [1] ‘1.4.0’
highway_version() >= "1.4.0"
#> [1] TRUE
```
