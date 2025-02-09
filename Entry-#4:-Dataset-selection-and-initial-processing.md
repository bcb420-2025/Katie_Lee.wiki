## Objectives
- Find an interesting and informative dataset to use for Assignment 1

## 4.1 Lecture Notes
### 4.1.1 Gene Expression Data
- There are different types of gene expression (microarray, RNASeq, protein expression, etc.)
- Recommended to use **Bulk RNASeq** expression data because it is easier to process
- For Bulk RNASeq, have at least 6 samples(the more samples, the better)
- Make sure to check how the number of reads are quantified in the dataset (ex. HTSeq generates raw counts)

### 4.1.2 Filters for GEO Search
- Publication dates - if you are looking for more recent datasets, you can change this setting to 1 year
- In additional filters, check **Supplementary files** and look for **TXT files**
- Organism - _homo sapiens_
- Study Type - Expression profiling by high throughput sequencing
- Sample count - can put minimum number (ex. 6)

## 4.2 Choosing My Dataset
I wanted to choose a dataset related to COVID-19 because it was a major event that still has many ongoing studies. Following the recommended filters from the lectures and adding `Covid` as an additional search parameter, I stumbled across many datasets on GEO. However, I noticed that many of these datasets **were not associated** with any papers, which was a problem for me since I wanted to read through their methods and results for this assignment. One quick way for me to find one with an associated paper without clicking on each individually is to see if each piece of result had a small button for `PubMed` right under, so I can quickly scroll past those that don't.\
\
I found a paper related to **COVID-19 vaccines**, which was interesting because the major COVID vaccines are mRNA vaccines, rather than inactivated. The paper compares the antibody counts of patients who recovered from COVID and  healthy individuals after being vaccinated. It highlights the crucial role of innate immunity for prior pathogen exposure because the patients had a much higher antibody levels than healthy individuals. The paper was published recently, used high throughput sequencing, and had a decent amount of sample counts. 

### 4.2.1 Links to Dataset
- [GEO: GSE189263](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE189263)
- [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC8851474/)

## 4.3 Initial Processing of the Data
### 4.3.1 Downloading the Data
While searching for the dataset using the GEOquery package, I noticed that there was **only one file** attached to the paper I chose:
```
[1] "GSE189263_tpm_of_25_samples.txt.gz"
```
Because there was only one file, I simplified the code provided from the lecture, so it doesn't include any unneccessary iteratives.

* File contains 31019 rows and 26 columns (1 for title, 25 for samples)
* Rows are gene names
* Columns are samples - 5 **control**, 5 **patient**, 5 **healthy** with first dose, 5 **healthy** with second dose, 5 **healthy** with third dose)

### 4.3.2 Cleaning the Data
### 4.3.3 Normalizing the Data

