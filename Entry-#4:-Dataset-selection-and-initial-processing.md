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
- Organism - homo sapiens
- Study Type - Expression profiling by high throughput sequencing
- Sample count - can put minimum number (ex. 6)

## 4.2 Choosing My Dataset
I wanted to choose a dataset related to COVID-19 because it was a major event that still has many ongoing studies. Following the recommended filters from the lectures and adding `Covid` as an additional search parameters, I stumbled across many datasets on GEO. However, I noticed that many of these datasets **were not associated** with any papers, which was a problem for me since I wanted to read through their methods and results for this assignment. One quick way for me to find one with an associated paper without clicking on each individually is to see if each piece of result had a small button for `PubMed` right under, so I can quickly scroll past those that don't.\
\
I found a paper related to effects of COVID-19 on women, and I found that interesting because I suffered from COVID in the past. The paper was published recently, used high throughput sequencing, and had a decent amount of sample counts. 

### 4.2.1 Links to Dataset
- [GEO: GSE262861](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE262861)
- [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9624514/)
