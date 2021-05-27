## Before you read this section
**1. Please download EMMER and install all necessary packages:**
Detail instructions for download EMMER and its dependency can be found in [this page](https://github.com/HWChang/emmer/wiki/Download-and-Dependency).

**2. Input file(s):**
EMMER expect to work on csv file(s). Each row is a sample and each column is a measurement. Each cell in the matrix is a number (integer or float). This matrix should also have row names and column names.
- **Current limitations:** Currently EMMER does not support matrix with categorial data. In addition, please don't use "__" (double underscore) in row names.

## Figure illustration
Fig. 2 ([view figure](https://drive.google.com/file/d/1J0Xff0fIX3jA7rck9pjy-wHSPJaSJCCg/view?usp=sharing)) illustrates what we are trying to do in this part of the tutorial. EMMER will remove one column at a time from the input matrix and calculate the von Neumann entropy of the new matrix. If removing a given column "dramatically" affects the information contents of the matrix, we expect to see a "dramatically" change in the von Neumann. These kinds of column (or feature) are called **information-rich feature**. 

![Fig. 2](https://drive.google.com/uc?id=1J0Xff0fIX3jA7rck9pjy-wHSPJaSJCCg)
**Fig. 2 - EMMER will select a set of information-rich features**

## Code
We will use the example files that you download with the rest of the EMMER scripts for this part of the tutorial.

First, go to the directory where you store ```emmer```
```bash
cd where_you_want_to_store_the_script
```

Then enter the command: 
```
python3 -m emmer.harvest -i emmer/data/data_dir_3 -f 'HardFilter' -u 2 -l 2 -d 0.001 -z 0.33 -r -p -q -s
```

You will see a six-panel figure (Fig. 3; [view figure](https://drive.google.com/file/d/1IrfTrFPJW_bFQJZ4FnmCZD91TlwJCX0T/view?usp=sharing))

![Fig 3.](https://drive.google.com/uc?id=1IrfTrFPJW_bFQJZ4FnmCZD91TlwJCX0T)
**Fig. 3 - An interactive window visualize the EMMER output**. Characters in red are added after generate this figure. 3D PCA plot generated from input matrix (A), matrix containing columns that do not pass filter (B), matrix containing columns that pass filter (C), matrix with pass-filter columns that are not selected as information-rich feature (D), matrix with pass-filter columns that are selected as information-rich feature (E), matrix with all non-information-rich features (F).  


