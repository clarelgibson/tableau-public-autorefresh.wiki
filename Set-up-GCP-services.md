[◀︎ Previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Getting-started)

This project uses [Google Drive](https://drive.google.com) to store the data needed for the project and [Google Cloud Platform](https://cloud.google.com/) (GCP) for automated authentication (so that when your scripts run themselves on a schedule, they can log in to your Google account without you being physically present). If this is your first time using GCP it can be a little daunting. Following the steps below will get you all set up for this project. If you're interested in learning more about GCP, Google offers a wide range of [training materials](https://cloud.google.com/learn).

# Sign in to Google
Navigate to [google.com](https://google.com) and sign in to the account you wish to use for this project. I have a Google account that I use solely for data science work and which is not linked to any of my personal emails or files.

<img src="./assets/img/shot03.png" alt="Google sign in screen">

</br>

# Go to Google Cloud Platform
Now navigate to [Google Cloud Platform Console](https://console.cloud.google.com) to enter your GCP console. You should see a screen that looks like the one below. However, if you have ever previously created a project, your screen may look a little different and display the landing page for the last project you accessed.

<img src="./assets/img/shot02.png" alt="Google Cloud Platform landing page">

</br>

# Go to IAM and admin
On the left-hand menu sidebar, hover over [IAM and admin](https://console.cloud.google.com/iam-admin) to open its sub-menu. You may need to click on the **Navigation menu** icon at the top left of the screen to open the sidebar.

> Identity and Access Management (IAM) allows you to authorise who can take action on specific resources, giving you full control and visibility to manage Google Cloud resources centrally. 

<img src="./assets/img/shot04.png" alt="Google Cloud Platform landing page with IAM and admin button highlighted">

</br>

# Create a project
Click on [Create a project](https://console.cloud.google.com/iam-admin/projects/create) to create a new project.

<img src="./assets/img/shot05.png" alt="Google Cloud Platform landing page with Create a project button highlighted">

</br>

Give your project a name that states its purpose. The purpose of this project will be to allow automated authentication with Google Drive, and you will be able to use this Google Cloud project across many of your data analysis projects, so you may wish to choose a name like `google-drive-authentication`.

The system will suggest a [Project ID](https://support.google.com/googleapi/answer/7014113?hl=en&ref_topic=7014522&sjid=16431789209184974954-EU) for your project. You can choose to accept the suggestion or edit it to something more memorable for you. I chose to set the **Project ID** to be the same as the **Project Name**. You can leave the **Location** field set to "No organisation" and click **Create**.

<img src="./assets/img/shot06.png" alt="Google Cloud Platform new project set-up page">

</br>

# Create a service account
Next, you need to create a **Service account** for this project. Click on [Service account](https://console.cloud.google.com/iam-admin/serviceaccounts) under [IAM and admin](https://console.cloud.google.com/iam-admin).

<img src="./assets/img/shot07.png" alt="Google Cloud Platform landing page with Service account button highlighted">

</br>

Click on **CREATE SERVICE ACCOUNT**.

<img src="./assets/img/shot08.png" alt="Service account page with Create service account button highlighted">

</br>

Fill out the service account details. Give the account a descriptive name like `gdrive-service-account` and a description of what the service account will be used for, e.g. `Automated access to Google Drive`.

<img src="./assets/img/shot09.png" alt="Service account creation page">

</br>

Click **CREATE AND CONTINUE**, then grant the service account the role of `Owner`.

<img src="./assets/img/shot10.png" alt="Service account grant access page">

</br>

At this point you can click on **DONE**. Click on your newly created service account from the project page. The email you see listed is something you will need later on, so keep a copy of it somewhere.

<img src="./assets/img/shot13.png" alt="Service account details on project page">

</br>

# Create a key
From the **Service account details** page, click on [KEYS](https://console.cloud.google.com/iam-admin/serviceaccounts/details/102597231545428100621/keys) to create a new key.

<img src="./assets/img/shot12.png" alt="Service account details with Keys button highlighted">

</br>

Click on **ADD KEY** and **Create new key**.

<img src="./assets/img/shot14.png" alt="Create a new key button">

</br>

Make sure that the **Key type** is set to `JSON` then click **CREATE**.

<img src="./assets/img/shot15.png" alt="Create a private key message box">

</br>

You will see a message box and the JSON file will download to your computer. Store the file in a secure space, where it will not be uploaded to a public repository on GitHub. You can do this by adding it to your `.gitignore` file or by making it an environment variable.

# Enable Google Drive API
Go back to the main navigation sidebar, hover over [APIs and services](https://console.cloud.google.com/apis) and then click on [Library](https://console.cloud.google.com/apis/library).

<img src="./assets/img/shot16.png" alt="APIs and Services Library button">

</br>

From the library scroll down or search for `Google Drive API` and click on it.

<img src="./assets/img/shot18.png" alt="Google Drive API button">

</br>

On the next screen click **ENABLE**.

<img src="./assets/img/shot17.png" alt="Google Drive API Enable button">

</br>
</br>

[▶︎ Next step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Set-up-Google-Drive-services)