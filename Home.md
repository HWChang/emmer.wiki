# PIEMMER: Simplify the Input for Principal Component Analysis
## What is PIMMER and EMMER?
PIEMMER is a python package that implement the EMMER algorithm.

EMMER, which stands for Entropy-based Method for Microbial Ecology Research, is **a feature selection algorithm that reduces the number of measurements in a matrix while allowing this new matrix to retains a similar data distribution on a Principal Component Analysis (PCA) plot** ([**Fig. 1**](https://drive.google.com/file/d/1m2O658NZMInmYYlyI9AdUuz2hbg14U6X/view?usp=sharing)). We named this algorithm EMMER because it was originally developed to processing microbiota and microbiome datasets. Later, we realize this algorithm has a wider application because the shared mathematical procedure between EMMER algorithm and PCA.

![Fig. 1](https://drive.google.com/uc?id=1m2O658NZMInmYYlyI9AdUuz2hbg14U6X)
**Fig. 1 What can EMMER do?**


## How to use PIMMER
To get more information about different arguments, you can also use the following commands:
```
# after download from pypi or conda
cd where_your_what_to_put_the_output_files
python3 -m piemmer.harvest -g
python3 -m piemmer.bake -g

# after download from github
cd where_you_what_to_store_your_file/emmer
python3 -m piemmer.harvest -g
python3 -m piemmer.bake -g
```
Following is a complete manual for PIMMER:

**Download, dependency and versions**
- **[0. Download, Dependency and version difference](https://github.com/HWChang/emmer/wiki/0.-Download,-Dependency-and-version-difference)**

**Quick start**
- **[1. Feature selection](https://github.com/HWChang/emmer/wiki/1.-Feature-selection)**
- **[2. Arguments used for feature selection](https://github.com/HWChang/emmer/wiki/2.-Arguments-used-for-feature-selection)**
- **[3. Parameter optimization](https://github.com/HWChang/emmer/wiki/3.-Parameter-optimization)**

**Before working on your own data**
- **4. PCA on a covariance or a correlation matrix?**

## About
- **Version:** 1.0.6
- **License:** BSD 3-Clause License
- **Developer/Maintainer:** Hao-Wei Chang (email: emmer.man42@gmail.com)
- **Citation:** H.-W. Chang et al., Gut microbiome contributions to altered metabolism in a pig model of undernutrition. (2021) _Proc Natl Acad Sci U S A._ **118**, e2024446118.
  1. [Main article; how to use EMMER in microbiota/microbiome studies](https://www.pnas.org/content/118/21/e2024446118)
  2. [SI Appendix; how EMMER algorithm works](https://www.pnas.org/content/pnas/suppl/2021/05/14/2024446118.DCSupplemental/pnas.2024446118.sapp.pdf)

