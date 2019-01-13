Welcome to the sitePath wiki!

# Installation

You need [R](https://cran.r-project.org/) to use sitePath.
### Dependency packages
First of all, install the dependencies.
```r
install.packages(c("ape", "seqinr", "Rcpp"))
```
And then try the following three ways to install sitePath.
### Install from binary
Go to the [release page](https://github.com/wuaipinglab/sitePath/releases) and download the binary package according to your platform and use `install.packages(path_to_binary_package)` to finish the installation.

### Install from source
Go to the [release page](https://github.com/wuaipinglab/sitePath/releases) and download the source code according to your platform and use `install.packages(path_to_source_code)` to finish the installation.

### Install from GitHub
To install the package from GitHub, you'll need to install `devtools`, which can be difficult in some cases:
```r
install.packages("devtools")
devtools::install_github("wuaipinglab/sitePath")
```
To compile the C++ code, some tools are needed:
* For windows, [Rtools](https://cran.r-project.org/bin/windows/Rtools/) (There might be no compatible Rtools for a newly released R, in which case an [older R  version](https://cran.r-project.org/bin/windows/base/old/) is required).
* For mac, **Xcode command line tools**.
* For ubuntu/debian, `r-devel` or `r-base-dev` package.
# Tutorial
[Here](https://wuaipinglab.github.io/sitePath/) is the tutorial on using sitePath