### 4.1 Gene Expression Data
- There are different types of gene expression (microarray, RNASeq, protein expression, etc.)
- Recommended to use **Bulk RNASeq** expression data because it is easier to process
- For Bulk RNASeq, have at least 6 samples(the more samples, the better)
- Make sure to check how the number of reads are quantified in the dataset (ex. HTSeq generates raw counts)

### 4.2 Filters for GEO Search
- Publication dates - if you are looking for more recent datasets, you can change this setting to 1 year
- In additional filters, check **Supplementary files** and look for **TXT files**
- Organism - _homo sapiens_
- Study Type - Expression profiling by high throughput sequencing
- Sample count - can put minimum number (ex. 6)
