[◀︎ Previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-Google-Drive-services)

In this step you will set up an R Project and create the R scripts necessary to generate data, connect to Google and export the data to a Google Sheet every time the script is run.

For this project, you will use the `renv` package. If you haven't used it before, `renv` is a package that helps you to create reproducible environments for your R projects. There is some good documentation available on the [Posit website](https://docs.posit.co/ide/user/ide/guide/environments/r/renv.html) if you need more guidance. You will need `renv` on this project to make running your scripts in the cloud easier.

# Set up an R project
If you haven't already done so, clone the GitHub repo that you created in the [first step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Getting-started#create-or-fork-a-repository-for-your-project) to your local computer and create a new R Project in the cloned directory.

<img src="./assets/img/shot23.png" alt="RStudio new project wizard">

</br>

# Initialise `renv` for the project
In your console, run the following line of code.

> If you don't already have the `renv` package installed, you will need to install it using `install.packages()`.

```r
renv::init()
```

# Write code to generate data
You will need to create a new R script file and write some code to generate data that will change over time. In a real-world scenario, this might be extracting data from an API using the `httr` and `jsonlite` packages, or it could be reading data from a database.

For this example project, if you don't yet have a use case in mind, or just want to start simple, you can generate some dummy data in R itself that will be different every time the script is run.

The [GitHub repository](https://github.com/clarelgibson/tableau-public-autorefresh) for this project contains some scripts in the `R` folder that will do everything you need for this step. You can choose to copy these files and use them as they are or you can create your own script from scratch.

If you are creating your own script, it will need to contain at minimum the following elements:

## Data
In the example scripts, the data generated is a dataframe containing a timestamp, a set of numeric labels and a random value for teach label.

```r
df <- data.frame(
    timestamp = Sys.time(),
    label = 1:10,
    value = rnorm(10)
  )
```

## Export to Google
You will need to code to authenticate to Google, create the folders in your Google Drive if not done already and write your dataframe to a Google Sheets file.

```r
#################
### FUNCTIONS ###
#################

# GOOGLE AUTHENTICATION ########################################################
# Function allows user to authenticate with Google Drive and Google Sheets
google_auth <- function() {
  require(googledrive)
  require(googlesheets4)
  
  drive_auth(path = Sys.getenv("GOOGLE_AUTHENTICATION_CREDENTIALS"))
  gs4_auth(token = drive_token())
}

# CREATE DIRECTORY #############################################################
# Function creates a new directory for this project in Google Drive. Checks
# first for presence of directory with specified name. If exists, does not 
# create a new directory.
make_gdrive_folder <- function(name) {
  require(googledrive)
  
  # Check if folder already exists (0 = FALSE, >0 = TRUE)
  dir_flg <- nrow(drive_find(name))
  
  if (dir_flg == 0) {
    drive_mkdir(name) %>% 
      drive_share_anyone()
    cat("Folder", name, "created successfully.")
  } else {
    cat("Folder", name, "already exists. No need to recreate.")
  }
}
  
# CREATE SHEET ###############################################################
# Creates a new Google spreadsheet file for this project in Google Drive.
# Checks first for presence of file with specified name. If exists, does not
# create a new file.
make_gdrive_sheet <- function(name, path) {
  require(googledrive)
    
  # Check if file already exists (0 = FALSE, >0 = TRUE)
  sheet_flg <- nrow(drive_find(name))
  
  if (sheet_flg == 0) {
    drive_create(
      name = name,
      path = path,
      type = "spreadsheet"
    )
    cat("Spreadsheet", name, "created successfully.")
  } else {
    cat("Spreadsheet", name, "already exists. No need to recreate.")
  }
}
```
```r
##############
### SCRIPT ###
##############

# EXPORT DATA ##################################################################
# > Connect to Google ==========================================================
# Calling this function will open browser to complete authentication
google_auth()

# > Make project folder ========================================================
make_gdrive_folder(gdrive_dir)

# > Make google sheet file =====================================================
make_gdrive_sheet(
  name = gdrive_sheet,
  path = gdrive_dir
)

# > Store id of new file =======================================================
gdrive_sheet_id <- as_dribble(gdrive_sheet)$id

# > Append data into sheet =====================================================
sheet_write(
  data = df,
  ss = as_dribble(gdrive_sheet),
  sheet = "Sheet1"
)
```

# Take a snapshot of your project
In your console, run the following line of code.

```r
renv::snapshot()
```

This line will save the state of your project library to the lockfile (called `renv.lock`) which was created when you called `renv::init()`.

</br>

[▶︎ Next step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-GitHub-Actions)