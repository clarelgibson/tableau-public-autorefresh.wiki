[◀︎ Previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-GCP-services)

In this step we need to create the folders and permissions needed to automate our pipeline in [Google Drive](https://drive.google.com). The timing of when and how you complete this step may vary depending on your preferences. You can choose to set up your working folder in Google Drive manually, using the Google Drive UI, or programatically within your R script (we'll explore how to do this in the R section).

The important thing is to ensure that the Google service account that you set up in the [last step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-GCP-services#create-a-service-account) can access the Google Drive directory where you intend to store the data for your Tableau dashboard.

# Create a Google Drive directory
Log in to your Google account and navigate to [Google Drive](https://drive.google.com/drive/my-drive).

<img src="./assets/img/shot19.png" alt="Google Drive landing page">

</br>

Create a new directory in your Drive by clicking on **New** and then **New folder**. You can give this folder whatever name you wish. If you prefer to do this step programmatically, then refer to the instructions in [Set-up R scripts](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-R-scripts).

<img src="./assets/img/shot20.png" alt="Google Drive New Folder button">

</br>

# Grant service account access
In order for your code to run automatically, your Google service account will need to be able to access your Google Drive. To do this, select the folder you just created, click on the **More actions** menu (the three dots at the right) and choose **Share**.

<img src="./assets/img/shot21.png" alt="Google Drive Share button">

</br>

In the message box, where it says **Add people and groups**, type in the service account email address that you stored from the [previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-GCP-services#create-a-service-account). Choose **Editor** as the level of access to grant. You can uncheck the **Notify people** box, since this account can't receive mail, and click **Share**.

<img src="./assets/img/shot22.png" alt="Google Drive Share message box">

</br>
</br>

[▶︎ Next step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-GitHub-Actions)