`lvmcomp2` is an R package for fast estimation of latent variable models with high-dimensional latent variables and constrained/penalized parameters.

## Why `lvmcomp2`?
- fast speed. By using state-of-the-art proximal quasi-Newton SA algorithms, `lvmcomp2` is much quicker than commonly implemented numerical integration methods or the Stochastic EM algorithm. 
- include a general class of algorithms which is able to handle many latent variable models.
- written concisely in a combination of R and C++.  


## Install the `lvmcomp2` package from GitHub
```
## install required packages
required_packages <- c("Rcpp", "RcppArmadillo")
new_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]
if(length(new_packages)) install.packages(new_packages)

remotes::install_github("slzhang-fd/lvmcomp2")
```

## Usage 
Check two examples in 
- [Two-factor-hierarchical-model](https://github.com/slzhang-fd/hmstem/wiki/1.-Two-factor-hierarchical-model)
- [Three-factor-hierarchical-model](https://github.com/slzhang-fd/hmstem/wiki/2.-Three-factor-hierarchical-model)
