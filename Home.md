Welcome to the sitePath wiki!

# Installation

You need [R programming language](https://cran.r-project.org/) to use sitePath.
### Dependency packages
First of all, install the dependencies.
```r
install.packages(c("ape", "seqinr", "Rcpp"))
```
And then try the following three ways to install sitePath.

### Install from GitHub
Part of sitePath is written in C++. Depending on your platform, the extra tool is needed for compiling the C++ code. Please install the extra tool or **the installation may fail**:
* For windows, [Rtools](https://cran.r-project.org/bin/windows/Rtools/).
* For Mac, **Xcode command line tools** or [tools](https://cran.r-project.org/bin/macosx/tools/) provided by CRAN.
* For Ubuntu/Debian, `r-devel` or `r-base-dev` package from the apt repository.

To install the package from GitHub, you'll need to install `devtools` R package:
```r
install.packages("devtools")
devtools::install_github("wuaipinglab/sitePath")
```

### Install from source
This will usually work on the Unix-like system, and again you need the extra tool to compile the C++ code.

Go to the [release page](https://github.com/wuaipinglab/sitePath/releases), scroll down to find a file named '**Source code** (tar.gz)'. Download the file and use `install.packages(path_to_source_code, repos = NULL)` to finish the installation. 



### Install from binary
This is the last assortment. We do not recommend installing from binary as the pre-build package is platform-dependent. In this case, you may not need the extra tool to compile the C++ code but make sure you're using 64-bit R.

Go to the [release page](https://github.com/wuaipinglab/sitePath/releases) and download the binary package according to your platform and R version. Use `install.packages(path_to_binary_package, repos = NULL)` to finish the installation. On windows, you may want to change the file name to **sitePath_x.x.x.zip** (x.x.x is the version number).

# Tutorial
First, load the libraries
```r
library(sitePath)
```
Read tree file and alignment file
```r
tree <- ape::read.tree(path_to_tree_file)
align <- seqinr::read.alignment(path_to_alignment_file, file_format)
```
Resolve phylogenetic lineages
```r
paths <- sitePath(tree, align, similarity_threshold)
```
Predict fixation sites
```r
mutations <- fixationSites(paths)
```
[Here](https://wuaipinglab.github.io/sitePath/) is a more detailed tutorial on using sitePath