## Before you read this section
**1. Please download EMMER and install all necessary packages:**
Detail instructions for download EMMER and its dependency can be found in:

-  [Download and dependency](https://github.com/HWChang/emmer/wiki/Download-and-Dependency)

**2. Input file(s):**
EMMER expect to work on csv file(s). Each row is a sample and each column is a measurement. Each cell in the matrix is a number (integer or float). This matrix should also have row names and column names.
- **Current limitations:** Currently EMMER does not support matrix with categorial data. In addition, please don't use "__" (double underscore) in row names.

## Figure illustration
**Fig. 2** ([view figure](https://drive.google.com/file/d/1J0Xff0fIX3jA7rck9pjy-wHSPJaSJCCg/view?usp=sharing)) illustrates what we are trying to do in this part of the tutorial. EMMER will remove one column at a time from the input matrix and calculate the von Neumann entropy of the new matrix. If removing a given column "dramatically" affects the information contents of the matrix, we expect to see a "dramatically" change in the von Neumann. These kinds of column (or feature) are called **information-rich feature**. 

![Fig. 2](https://drive.google.com/uc?id=1J0Xff0fIX3jA7rck9pjy-wHSPJaSJCCg)
**Fig. 2 - EMMER will select a set of information-rich features.** Dependent on your setting, EMMER might first transform and/or filter the data before feature selection.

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
**Fig. 3 - An interactive window visualize the EMMER output.** Characters in red are added after generate this figure. 3D PCA plot generated from input matrix (A), matrix containing columns that do not pass filter (B), matrix containing columns that pass filter (C), matrix with pass-filter columns that are not selected as information-rich features (D), matrix with pass-filter columns that are selected as information-rich features (E), matrix with all non-information-rich features (F).  

## Explain

The concept illustrated in **Fig 1** ([view figure](https://drive.google.com/file/d/1m2O658NZMInmYYlyI9AdUuz2hbg14U6X/view?usp=sharing)) is demonstrated in **Fig 3**. You can see the PCA plot generated from the matrix of information-rich features (**Fig. 3E**) looks very similar to the PCA plot generated from the original input matrix (**Fig. 3A**). Whereas the PCA plot generated from the matrix of non-information-rich features (**Fig. 3F**) does not looks very similar to the PCA plot generated from the original input matrix (**Fig. 3A**).

I hope this quick demonstration will help you to understand the usage of EMMER. 

Now, let turn our attention to understanding the arguments in our example command:
```
python3 -m emmer.harvest -i emmer/data/data_dir_3 -f 'HardFilter' -u 2 -l 2 -d 0.001 -z 0.33 -r -p -q -s
```

```-i``` is the input directory that contains one or many csv files or a path to a specific csv file.

- Tell me more about one versus multiple csv files **(TODO: add this page)**

As illustrate in **Fig. 2**, we can transform and/or filter the input matrix before running EMMER feature selection step. The objective of data filtering is to speed up EMMER feature selection step. You might need some prior knowledge when deciding whether your want to transform or filter the data. 

In our command, ```-r``` tells EMMER that you want to transform the input matrix. When adding this argument, EMMER will row normalized your input data before the filter and feature selection steps. In microbiota dataset, using ```-r``` allow user to convert a "count" matrix into a "relative abundance" matrix.

Set ```-f``` as ```'HardFilter'``` tells EMMER that you want filter the data. There are two additional arguments, ```-d``` and ```-z```, that tells EMMER how to filter your data. ```-d``` determines the detection limit. In our example, we set ```-d``` at 0.001, which is equivalent of 0.1% in relative abundance (we ask EMMER to calculate relative abundance by setting ```-r```, remember?). Any number that is less than ```-d``` will be set as 0.

```-z``` should be a number less than 1 but greater than 0. This number represents the maximum fraction of element in each column of you matrix that can be zero. Any column contains more 0 than ```-z``` will be remove before running EMMER feature selection step.

It is important to know that when you will ```-r```, ```-d```, and ```-z``` in your command. Their order of execution are: ```-r```, ```-d```, and ```-z```.

After decide whether you want to transform and filter input data, you need to set the thresholds for choosing information-rich feature. In this example, ```-t```, ```-l```, and ```-q``` are the three arguments that determine the thresholds in the example above. We will elucidate the details of threshold setting in the following sections.

- Arguments used for feature selection **(TODO: add this page)**
- Parameter optimization **(TODO: add this page)**

You will notice ```-p``` and ```-s``` in our example. ```-p``` tells EMMER to plot PCA plot(s). When using ```-p``` argument, EMMER will generate an interactive window that allows you to rotate 3D PCA plot(s). Once you are satisfy with the result, simply close the window and you will see a PDF file appear under ```where_you_want_to_store_the_script```. 

- **Current limitation:** EMMER cannot generate PCA plot if you only input one csv file (```-i```). 

- How can I change the coloring or aesthetic settings **(TODO: add this page)** 

We designed ```emmer.harvest``` module for feature selection and quick sanity checks. Add ```-s``` and ```-p``` together in the command will tell EMMER to generate plots for sanity checks. For example, how do you know the filter setting make sense? You can see if you set a reasonable filter by comparing **Fig. 3A** and **Fig. 3C**. To see if your thresholds for feature selection is OK, you can compare **Fig. 3A** to **Fig. 3E**. If **Fig. 3A** and **Fig. 3E** looks similar, the thresholds you use is fine.

- **Known bug:** EMMER will generate error when the feature selection results in only one or two information-rich features and you still want to use ```-s``` for sanity checks.

In addition to our PCA plot, EMMER will generate two folders under ```where_you_want_to_store_the_script```. You can find a log in ```emmer_notebook```. You will see a lot of files in ```output``` folder. Inside the ```output``` folder, you should see a csv file called ```information_rich_features_summary.csv```. The matrix in ```information_rich_features_summary.csv``` looks like this:

```
	group_A.csv	group_B.csv
ASV_1	1	        0
ASV_15	0           	1
ASV_2	1	        1
ASV_3	1	        0
ASV_32	0	        1
ASV_4	0	        1
ASV_7	0	        1
```
In this matrix, row names are the name of information-rich feature. Each column corresponding to a input csv file (based on ```-i``` setting). "1" and "0" means whether a given feature is a information-rich feature in a given input csv file. For example you can see (1,1) in this matrix is "1", that means "ASV_1" is considered as an information-rich feature in "group_A.csv". You can also see (1,2) is a "0", that means "ASV_1" is not considered as an information-rich feature in "group_B.csv".

- How reliable is this information-rich feature calling method? **(TODO: add this page)** 
- Learn more about other EMMER output files **(TODO: add this page)**

With the basic understanding of EMMER, let's learn more about **arguments used for feature selection** in our next section.
 