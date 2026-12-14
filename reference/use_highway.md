# Set up a package to use Highway

Prepares the package at `path` to use the bundled 'Highway' headers with
runtime dispatch, in the style of `cpp11::use_cpp11()` and
`usethis::use_rcpp()`.

## Usage

``` r
use_highway(
  path = ".",
  language = c("cpp", "c"),
  kernel_template = TRUE,
  overwrite = FALSE
)
```

## Arguments

- path:

  Path to the root of an R package source directory.

- language:

  `"cpp"` or `"c"`: the language of the code that will call the kernels.
  See Details.

- kernel_template:

  Logical: write the example kernel files?

- overwrite:

  Logical: replace existing template files? Files that already have the
  template's content are left alone either way.

## Value

Invisibly, a named character vector with one element per file
considered, giving the action taken: `"created"`, `"modified"`,
`"overwritten"`, `"unchanged"` or `"skipped"` (exists, not overwritten).
Names are paths relative to `path`.

## Details

This function:

- adds `highway` to the `LinkingTo` field of `DESCRIPTION`;

- creates `src/highway-impl.cpp`, the one file that includes
  `"highway/impl.h"` (Highway's runtime, compiled once per package);

- adds `-I.` to `PKG_CPPFLAGS` in `src/Makevars` and `src/Makevars.win`
  (creating them if needed), so that `hwy/foreach_target.h` can
  re-include the kernel file named in `HWY_TARGET_INCLUDE`;

- if `kernel_template = TRUE`, writes `src/highway-kernels.cpp` with two
  example dispatched kernels and `src/highway-kernels.h` declaring them.

With `language = "cpp"` the kernels are declared as C++ functions, to be
called from Rcpp, cpp11 or `.Call` code. With `language = "c"`, for
packages whose code is otherwise written in C, they are declared as
plain `extern "C"` functions that take raw pointers and lengths, return
an integer status code (see `highway/c_status.h`) and never let a C++
exception escape; the header can be included from `.c` files. R compiles
and links packages that mix `.c` and `.cpp` files without further
settings.

Existing files are never replaced unless `overwrite = TRUE`. Changes to
an existing `DESCRIPTION` or `Makevars` only add to them. Nothing
outside `path` is touched. Each action is reported with
[`message()`](https://rdrr.io/r/base/message.html).

The function does not register native routines or edit `NAMESPACE`; it
prints what remains to be done.

## Examples

``` r
# Set up a throwaway package in a temporary directory.
pkg <- file.path(tempdir(), "mysimd")
dir.create(pkg)
writeLines(c("Package: mysimd", "Version: 0.0.1",
             "Title: Example", "License: MIT"),
           file.path(pkg, "DESCRIPTION"))
use_highway(pkg)
#> * DESCRIPTION: updated
#> * src/highway-impl.cpp: created
#> * src/Makevars: created
#> * src/Makevars.win: created
#> * src/highway-kernels.cpp: created
#> * src/highway-kernels.h: created
#> 
#> Next steps:
#> * Make sure NAMESPACE loads the compiled code, e.g. with 'useDynLib(mysimd, .registration = TRUE)'
#>   (roxygen2: #' @useDynLib mysimd, .registration = TRUE).
#> * Call the kernels declared in src/highway-kernels.h from your Rcpp, cpp11 or .Call code (for plain .Call, see highway/r_guard.h).
#> * See vignette("highway", package = "highway") for kernels, dispatch and CRAN advice.
readLines(file.path(pkg, "DESCRIPTION"))
#> [1] "Package: mysimd"    "Version: 0.0.1"     "Title: Example"    
#> [4] "License: MIT"       "LinkingTo: highway"
list.files(file.path(pkg, "src"))
#> [1] "Makevars"            "Makevars.win"        "highway-impl.cpp"   
#> [4] "highway-kernels.cpp" "highway-kernels.h"  
unlink(pkg, recursive = TRUE)
```
