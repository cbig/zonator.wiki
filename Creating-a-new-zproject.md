Zonator can create a new project (or Zproject) in two ways:

1. By creating a new, empty project with template folder structure and files (.spp, .dat, .bat) for user-defined variants.
1. By scanning an existing Zonation setup folder for bat-files and constructing a project based on those. 

```
library(zonator)

# Path must include also the actual poject folder name
root.path <- PATH_TO_PROJECT_INCLUDING_PROJECT_NAME

# Name the variants
variant.names <- c("GPAN_01_abf", 
                   "GPAN_02_caz", 
                   "GPAN_03_abf_w",
                   "GPAN_04_caz_w", 
                   "GPAN_05_abf_w_ecor_w10", 
                   "GPAN_06_caz_w_ecor_w10", 
                   "GPAN_07_abf_w_ecor_w40",
                   "GPAN_08_caz_w_ecor_w40")

# Which dat-template to use in all variants
dat.template <- system.file("extdata", "template_GPAN.dat", package="zonator")

project <- create_zproject(root=root.path, 
                           variants=variant.names,
                           dat.from=dat.template)
```