
<!-- README.md is generated from README.Rmd. Please edit that file -->

# phihelper

An early collection of helper functions for analysts working with Scottish health data. It covers postcode formatting, financial-year quarters and basic CHI checks.

## Installation

Install the development version from GitHub:

``` r
# install.packages("remotes")
remotes::install_github("Moohan/phihelper")
```

## Example

Map calendar month numbers to quarters in a financial year starting in April:

``` r
phihelper::fy_quarter(c(4, 7, 10, 1))
#> [1] 1 2 3 4
```

The CHI checks are not a full validator. A passing result does not prove that an identifier is real or assigned.

See the [GPL-3 licence](LICENSE.md).
