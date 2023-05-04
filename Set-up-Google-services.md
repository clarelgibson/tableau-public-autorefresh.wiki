[◀︎ Previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Getting-started)

This project uses [Google Drive](https://drive.google.com) to store the data needed for the project and [Google Cloud Platform](https://cloud.google.com/) (GCP) for automated authentication (so that when your scripts run themselves on a schedule, they can log in to your Google account without you being physically present). If this is your first time using GCP it can be a little daunting. Following the steps below will get you all set up for this project. If you're interested in learning more about GCP, Google offers a wide range of [training materials](https://cloud.google.com/learn).

# Sign in to Google
Navigate to [google.com](https://google.com) and sign in to the account you wish to use for this project. I have a Google account that I use solely for data science work and which is not linked to any of my personal emails or files.

<img src="./assets/img/shot03.png" alt="Google sign in screen" width="1000">

</br>

# Go to Google Cloud Platform
Now navigate to [Google Cloud Platform Console](https://console.cloud.google.com) to enter your GCP console. You should see a screen that looks like the one below. However, if you have ever previously created a project, your screen may look a little different and display the landing page for the last project you accessed.

<img src="./assets/img/shot02.png" alt="Google Cloud Platform landing page" width="1000">

</br>

# Go to IAM and admin
On the left-hand menu sidebar, hover over [IAM and admin](https://console.cloud.google.com/iam-admin) to open its sub-menu. You may need to click on the **Navigation menu** icon at the top left of the screen to open the sidebar.

> Identity and Access Management (IAM) allows you to authorise who can take action on specific resources, giving you full control and visibility to manage Google Cloud resources centrally. 

<img src="./assets/img/shot04.png" alt="Google Cloud Platform landing page with IAM and admin button highlighted" width="1000">

</br>

# Create a project
Click on [Create a project](https://console.cloud.google.com/iam-admin/projects/create) to create a new project.

<img src="./assets/img/shot05.png" alt="Google Cloud Platform landing page with Create a project button highlighted" width="1000">

</br>

Give your project a name that states its purpose. The purpose of this project will be to allow automated authentication with Google Drive, and you will be able to use this Google Cloud project across many of your data analysis projects, so you may wish to choose a name like `google-drive-authentication`.

The system will suggest a [Project ID](https://support.google.com/googleapi/answer/7014113?hl=en&ref_topic=7014522&sjid=16431789209184974954-EU) for your project. You can choose to accept the suggestion or edit it to something more memorable for you. I chose to set the **Project ID** to be the same as the **Project Name**. You can leave the **Location** field set to "No organisation" and click **Create**.

<img src="./assets/img/shot06.png" alt="Google Cloud Platform new project set-up page" width="1000">

</br>

# Create a service account
Next, you need to create a **Service account** for this project.