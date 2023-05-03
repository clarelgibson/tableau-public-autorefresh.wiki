Welcome to the Tableau Public Auto-refresh wiki! This step-by-step guide will walk through how to reproduce this project. By the end of this tutorial you will be able to use R to create a simple dataset, export the data to Google Drive as a Google Sheet file and set-up a Github Action to run the script on a schedule.

The R script in this example creates a dataset that changes each time the script is run. The data itself is meaningless but is useful for showing how automation within a Tableau Public dashboard is possible.

The end product for this tutorial (the Tableau Public dashboard) can be found [here](https://public.tableau.com/views/TableauPublicAuto-Refresh/Dashboard?:language=en-GB&:display_count=n&:origin=viz_share_link).

I would like to give credit to [R by R(yo)](https://www.r-bloggers.com/author/r-by-ryo/) whose [intuitive article](https://www.r-bloggers.com/2021/09/creating-a-data-pipeline-with-github-actions-the-googledrive-package-for-the-canadian-premier-league-soccer-data-initiative/) on building a data pipeline with Github Actions and the `googledrive` package helped guide this project.

# Getting started
This project assumes that you will use Github for version control, which means that you will be able to take advantage of Github Actions to automate your pipeline.

## Create or fork a repository for your project
You can choose whether to start completely from scratch with a fresh repository or fork this one and adapt it to your needs.

1. Give your repository a name and description.
2. Initialise with a `.gitignore` template for R and (optionally) a README and license. 
3. Depending on your preferred ways of working, you may want to create a new branch at this point (e.g. a `dev` branch) to build out your initial workflow before pushing to `main`.

## Software requirements

* R (this project was built using R 4.2.1)
* RStudio/Posit or another IDE for coding in R
* R packages:
  * `googledrive`
  * `googlesheets4`

## Service requirements

* A [Google](https://google.com) account
* A [Github](https://www.github.com) account
* A [Tableau Public](https://public.tableau.com) account