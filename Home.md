Welcome to the Tableau Public Auto-refresh wiki! This step-by-step guide will walk through how to reproduce this project. By the end of this tutorial you will be able to use R to create a simple dataset, export the data to Google Drive as a Google Sheet file and set up a Github Action to run the script on a schedule.

The R script in this example creates a dataset that changes each time the script is run. The data itself is meaningless but is useful for showing how automation within a Tableau Public dashboard is possible.

The end product for this tutorial (the Tableau Public dashboard) can be found [here](https://public.tableau.com/views/TableauPublicAuto-Refresh/Dashboard?:language=en-GB&:display_count=n&:origin=viz_share_link).

I would like to give credit to [R by R(yo)](https://www.r-bloggers.com/author/r-by-ryo/) whose [intuitive article](https://www.r-bloggers.com/2021/09/creating-a-data-pipeline-with-github-actions-the-googledrive-package-for-the-canadian-premier-league-soccer-data-initiative/) on building a data pipeline with Github Actions and the `googledrive` package helped guide this project.

# Steps in the workflow
1. [Getting started](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/1.-Getting-started)
2. [Set up Google Cloud services](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/2.-Set-up-GCP-services)
3. [Set up Google Drive services](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/3.-Set-up-Google-Drive-services)
4. [Set up R script](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/4.-Set-up-R-script)
5. [Set up GitHub Actions](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/5.-Set-up-GitHub-Actions)
6. [Set up Tableau Public dashboard](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/6.-Set-up-Tableau-Public-dashboard)