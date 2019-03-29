Welcome to the sitePath wiki!

# Installation

You need [R programming language](https://cran.r-project.org/) to use sitePath.
### Dependency packages
First of all, install the dependencies.
```r
install.packages(c("ape", "seqinr", "Rcpp"))
```
And then try the following two ways to install sitePath.

### External dependency
Depending on your platform, the external tool is needed for compiling the C++ code. Please make sure the external tool are installed accordingly or **the installation definitely will fail**:
* For windows, [Rtools](https://cran.r-project.org/bin/windows/Rtools/).
* For Mac, **Xcode command line tools** or [tools](https://cran.r-project.org/bin/macosx/tools/) provided by CRAN.
* For Ubuntu/Debian, `r-devel` or `r-base-dev` package from the apt repository.

### Install from source
Go to the [release page](https://github.com/wuaipinglab/sitePath/releases), scroll down to find the file named '**Source code** (tar.gz)'. Download the file and use `install.packages(path_to_source_code, repos = NULL)` to finish the installation.

### Install from GitHub
To install the package from GitHub, you'll need to install `devtools` R package:
```r
install.packages("devtools")
devtools::install_github("wuaipinglab/sitePath", ref = "pre-release")
```

# Tutorial
First, load the libraries
```r
library(sitePath)
```
Read tree file and alignment file
```r
tree <- ape::read.tree(path_to_tree_file)
tree <- addMSA(tree, path_to_alignment_file, format_of_alignment_file)
```
Resolve phylogenetic lineages
```r
paths <- lineagePath(tree)
```
Predict fixation sites
```r
mutations <- fixationSites(paths)
```
[Here](https://wuaipinglab.github.io/sitePath/) is a more detailed tutorial on using sitePath