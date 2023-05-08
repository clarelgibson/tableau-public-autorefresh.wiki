[◀︎ Previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-Google-Drive-services)

In this step we need to set-up the R Project environment and create the R scripts necessary to generate data, connect to Google and export the data to a Google Sheet every time the script is run.

# Set-up an R project
If you haven't already done so, clone the GitHub repo that you created in the [first step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Getting-started#create-or-fork-a-repository-for-your-project) to your local computer and create a new R Project in the cloned directory.

<img src="./assets/img/shot23.png" alt="RStudio new project wizard">

</br>

In your console, type in the following lines of code.
> If you don't already have the `renv` and `usethis` packages installed, you will need to install them using `install.packages()`.

```r
renv::init();
usethis::use_github_actions()
```

</br>

[▶︎ Next step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-GitHub-Actions)