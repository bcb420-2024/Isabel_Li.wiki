# Overview
The purpose of this assignment is to prepare a notebook that will produce a clean, normalized dataset that will be used for the remaining assignments in this course. 

# Progress
## Selecting an Expression Data Set 
* The dataset I will be using is [GSE24799](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE24799)
* The process of selecting a dataset for this assignment is shown in this [journal entry](https://github.com/bcb420-2024/Isabel_Li/wiki/3.-Choosing-a-dataset-(Assignment-1))

## Cleaning the data and mapping to HUGO symbols
* I used the biomaRt package to map the genes to HUGO symbols

## Apply Normalization
* TMM normalization was applied to the data

## Interpret, and document
## Q1. What are the control and test conditions of the dataset?

```
The control for this dataset were 10 healthy patients that the paper terms 'HC' and the test conditions for this dataset were 12 AOSD patients (9 with AOSD-MAS and 3 without AOSD).
```

## Q2. Why is the dataset of interest to you?

```
This dataset was interesting to me because im interested in arthritis research, thus, I found out that the disease AOSD is characterized by multiple symptoms, one of which is arthritis.

More can be read in my journal entry on [github](https://github.com/bcb420-2024/Isabel_Li/wiki/3.-Choosing-a-dataset-(Assignment-1))
```

## Q3. Were there expression values that were not unique for specific genes? How did you handle these?

```
Yes, there were expression values that were not unique. Those expression values were left in the dataset.
```

## Q4. Were there expression values that could not be mapped to current HUGO symbols?

```
Yes, there were expression values that could not be mapped to HUGO symbols. After manually checking, I found that indeed, there was no HUGO symbol associated with those genes.
```

## Q5. How many outliers were removed?

```
There were no outliers that were removed by myself. However, I suspect that there were outliers that were removed from the supplemented file that I used. 
```

## Q6. How did you handle replicates?

```
I treated replicates as a either one of the conditions which is either the healthy control, AOSD-MAS or AOSD.
```

## Q7. What is the final coverage of your dataset?

```
The final coverage of the dataset is `r nrow(TMM_norm_counts)`
```

## Conclusions
Overall, the dataset provided by the authors was clearly labelled so it was easy to figure out the conditions. The next step is to work from the normalized dataset to find the differentially expressed genes.