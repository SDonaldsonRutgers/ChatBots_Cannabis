# Cannabis use and AI chatbot support

This repository contains the Wave 2 analysis code and a codebook for the variables used in the analysis.

- [ChatBots_Cannabis.Rmd](ChatBots_Cannabis.Rmd) calculates survey-weighted estimates, logistic regression models, reliability estimates, and follow-up statistics.
- [Wave2_Codebook.csv](Wave2_Codebook.csv) lists the source variables and their SPSS labels. The R Markdown file defines derived variables and handles skipped items.

## Running the analysis

The participant-level dataset is not included. Researchers with authorized access should place `ChatBots_DATA_2.sav` in the same local directory as the R Markdown file. Keep the dataset out of version control.

Install the R packages `haven`, `dplyr`, `survey`, `freqdist`, `psych`, `knitr`, and `rmarkdown`. Open the R Markdown file in RStudio and select **Knit** to generate the HTML report locally.
