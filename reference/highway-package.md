# highway: 'Highway' C++ headers for portable SIMD with runtime dispatch

The package bundles the headers of Google's 'Highway' library so that
other packages can write portable SIMD (single instruction, multiple
data) kernels in C++ and use them through `LinkingTo: highway`. Kernels
are compiled for several instruction sets and the best one supported by
the running CPU is selected at run time, without CPU-specific compiler
flags.

## Details

To use it in a package, run
[`use_highway()`](https://highway.louisaslett.com/reference/use_highway.md)
and see
[`vignette("highway")`](https://highway.louisaslett.com/articles/highway.md).
The R functions in this package report on the bundled library and the
current CPU
([`highway_version()`](https://highway.louisaslett.com/reference/highway_version.md),
[`supported_targets()`](https://highway.louisaslett.com/reference/supported_targets.md),
[`compiled_targets()`](https://highway.louisaslett.com/reference/supported_targets.md),
[`dispatched_target()`](https://highway.louisaslett.com/reference/supported_targets.md))
and provide small demonstration kernels
([`hwy_demo_exp()`](https://highway.louisaslett.com/reference/hwy_demo_exp.md),
[`hwy_demo_log()`](https://highway.louisaslett.com/reference/hwy_demo_exp.md),
[`hwy_demo_sum()`](https://highway.louisaslett.com/reference/hwy_demo_exp.md)).

Licensing and the list of local changes to the bundled library are in
`system.file("COPYRIGHTS", package = "highway")`.

## See also

Useful links:

- <https://github.com/louisaslett/highway>

- Report bugs at <https://github.com/louisaslett/highway/issues>

## Author

**Maintainer**: Louis Aslett <louis.aslett@durham.ac.uk>
([ORCID](https://orcid.org/0000-0003-2211-233X))

Authors:

- Louis Aslett <louis.aslett@durham.ac.uk>
  ([ORCID](https://orcid.org/0000-0003-2211-233X))

Other contributors:

- Google LLC (Bundled 'Highway' library (inst/include/hwy)) \[copyright
  holder\]

- Arm Limited and/or its affiliates (Parts of the bundled 'Highway'
  library; see inst/COPYRIGHTS) \[copyright holder\]

- Matthew Kolbe (inst/include/hwy/contrib/unroller/unroller-inl.h)
  \[copyright holder\]

- The Highway Project Authors (Authors of the bundled 'Highway' library;
  see inst/COPYRIGHTS) \[contributor, copyright holder\]
