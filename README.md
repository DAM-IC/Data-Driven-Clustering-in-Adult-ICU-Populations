# Cluster Algorithm Scoping Review in the Intensive Care Unit

This repository contains the R code used for the scoping review by Bos et al. investigating the use and reporting of data-driven clustering algorithms in intensive care unit (ICU) populations.

The repository contains the complete R-based analysis used to process the extracted review data and generate the tables and figures reported in the manuscript and supplementary material.

## The Code

The complete analysis is contained in a single R Markdown file:

```text
Bos_et_al_R_Code_Cluster_Algorithm_Scoping_Review_GitHub.Rmd
```

The script includes:

- preparation and harmonisation of the extracted review data;
- descriptive analyses of study and clustering characteristics;
- harmonisation and analyses of clustering algorithms and algorithm families;
- harmonisation and analyses of clustering variables and variable subgroups;
- comparisons of variable use across clustering algorithms;
- subgroup analyses according to ICU population;
- generation of manuscript and supplementary tables and figures; and
- generation of the PRISMA flow diagram.

The R Markdown file should be run sequentially from top to bottom, as later sections use objects generated in preceding sections.

## Software Requirements

The analyses were performed using R version 4.5.3.

The following R packages are required:

```text
readxl
dplyr
tidyr
stringr
janitor
purrr
tibble
forcats
ggplot2
flextable
officer
DiagrammeR
glue
PRISMA2020
openxlsx
patchwork
rlang
knitr
rmarkdown
```

## The Data

The data extraction file used for the analyses is not (yet) included in this public repository. The dataset is available from the authors upon reasonable request.

After obtaining the dataset, the `input_file` path in the R Markdown file should be changed to the location where the data extraction file is stored on the user's computer. The `output_dir` path should similarly be changed to the directory in which the generated tables and figures should be saved.

## Running the Analysis

1. Clone or download this repository.
2. Obtain the data extraction file from the authors upon reasonable request.
3. Open `Bos_et_al_R_Code_Cluster_Algorithm_Scoping_Review_GitHub.Rmd` in RStudio.
4. Set `input_file` to the location of the obtained data extraction file and `output_dir` to the desired output directory.
5. Install any required R packages that are not yet installed.
6. Run the R Markdown file sequentially from top to bottom.

The generated tables and figures are saved automatically to the specified output directory.

The PRISMA flow-diagram section retrieves the official PRISMA 2020 template from the PRISMA2020 GitHub repository and therefore requires an internet connection when this section is run.

## Repository Structure

```text
├── Bos_et_al_R_Code_Cluster_Algorithm_Scoping_Review_GitHub.Rmd
├── README.md
└── LICENSE
```

## Citation

The associated scientific publication and corresponding citation will be added to this repository upon publication.

## Licence

This project is licensed under the MIT License.

## Contact

For questions regarding the code or requests for access to the analysis dataset, please contact the authors or DAM-IC at DAM-IC@mumc.nl.