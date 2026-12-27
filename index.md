# ggsegJHU

This package provides JHU and ICBM white matter atlases formatted for
use with [ggseg](https://ggseg.github.io/ggseg/) and
[ggseg3d](https://ggseg.github.io/ggseg3d/).

| Atlas | Function | Regions | Reference |
|----|----|----|----|
| JHU Tracts | [`jhu_tracts()`](https://ggsegverse.github.io/ggsegJHU/reference/jhu_tracts.md) | 20 tracts | Hua et al. (2008) |
| JHU ICBM-DTI-81 Labels | [`jhu_wm()`](https://ggsegverse.github.io/ggsegJHU/reference/jhu_wm.md) | 48 regions | Mori et al. (2005) |

To learn how to use these atlases, please look at the documentation for
[ggseg](https://ggseg.github.io/ggseg/) and
[ggseg3d](https://ggseg.github.io/ggseg3d/).

## Installation

You can install ggsegJHU from [GitHub](https://github.com/) with:

``` r

# install.packages("remotes")
remotes::install_github("ggsegverse/ggsegJHU")
```

## Atlases

``` r

library(ggsegJHU)
library(ggseg.formats)

plot(jhu_tracts())
```

![](reference/figures/README-jhu-tracts-1.png)

``` r

plot(jhu_wm())
```

![](reference/figures/README-jhu-wm-1.png)

Both atlases also carry 3D geometry, for
[`ggseg3d::ggseg3d()`](https://ggsegverse.github.io/ggseg3d/reference/ggseg3d.html).

## Data source

Data obtained from the [FSL standard-space
atlases](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Atlases), which ship the
JHU white-matter tractography atlas and the ICBM-DTI-81 labels in
`$FSLDIR/data/atlases/JHU/`.
