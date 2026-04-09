````md
# ConeSnailMicrobiome-16S-Group2

This repository contains the R Markdown workflow for the Group 2 cone snail microbiome 16S analysis.

## Overview

The project analyzes 16S rRNA sequencing data from cone snail samples using exported QIIME2 and DADA2 results.

The workflow includes:

- Importing metadata, taxonomy, feature tables, and phylogenetic trees
- Creating a phyloseq object
- Alpha diversity analysis
- Beta diversity analysis
- PCoA visualization
- Relative abundance plots at the phylum and genus levels
- Heatmaps of phylum and genus abundance
- Statistical testing such as PERMANOVA
- Taxonomic composition summaries

## Main File

- `_16S_Group2_ConeSnailMicrobiome.Rmd`

## Required R Packages

```r
library(phyloseq)
library(ggplot2)
library(dplyr)
library(tidyr)
library(scales)
library(vegan)
library(ape)
library(ComplexHeatmap)
library(DESeq2)
library(rstatix)
library(microbiome)
library(RColorBrewer)
````

## Project Structure

```text
Group2_16S_ConeSnailMicrobiome/
│
├── _16S_Group2_ConeSnailMicrobiome.Rmd
├── README.md
├── .gitignore
```

## How to Run

1. Open the R Markdown file in RStudio
2. Install the required packages if needed
3. Update file paths if necessary
4. Run the chunks in order
5. Knit the file to HTML or PDF

## Output

The workflow produces:

* Alpha diversity boxplots
* PCoA plots
* Relative abundance barplots
* Heatmaps
* Diversity statistics
* Taxonomy summaries
* Statistical significance tests

```
```
