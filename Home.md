Welcome to the Tableau Public Auto-refresh wiki! This step-by-step guide will walk through how to reproduce this project. By the end of this tutorial you will be able to use R to create a simple dataset, export the data to Google Drive as a Google Sheet file and set-up a Github Action to run the script on a schedule.

I would like to give credit to [R by R(yo)](https://www.r-bloggers.com/author/r-by-ryo/) whose [intuitive article](https://www.r-bloggers.com/2021/09/creating-a-data-pipeline-with-github-actions-the-googledrive-package-for-the-canadian-premier-league-soccer-data-initiative/) on building a data pipeline with Github Actions and the `googledrive` package helped guide this project.

# Getting started
This project assumes that you will use Github for version control, which means that you will be able to take advantage of Github Actions to automate your pipeline.

## Create or fork a repository for your project
You can choose whether to start completely from scratch with a fresh repository or fork this one and adapt it to your needs.

1. Give your repository a name and description.
2. Initialise with a `.gitignore` template for R and (optionally) a README and license. 