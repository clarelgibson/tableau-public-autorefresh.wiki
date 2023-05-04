[◀︎ Previous step](https://github.com/clarelgibson/tableau-public-autorefresh/wiki/Getting-started)

This project uses [Google Drive](https://drive.google.com) to store the data needed for the project and [Google Cloud Platform](https://cloud.google.com/) (GCP) for automated authentication (so that when your scripts run themselves on a schedule, they can log in to your Google account without you being physically present). If this is your first time using GCP it can be a little daunting. Following the steps below will get you all set up for this project. If you're interested in learning more about GCP, Google offers a wide range of [training materials](https://cloud.google.com/learn).

# Set up Google Cloud services

1. Navigate to [google.com](https://google.com) and sign in to the account you wish to use for this project. I have a Google account that I use solely for data science work and which is not linked to any of my personal emails or files.

<img src="./assets/img/shot03.png" alt="Google sign in screen" width="1000">

</br>

2. Now navigate to [Google Cloud Platform Console](https://console.cloud.google.com) to enter your GCP console. You should see a screen that looks like the one below. However, if you have ever previously created a project, your screen may look a little different and display the landing page for the last project you accessed.

<img src="./assets/img/shot02.png" alt="Google Cloud Platform landing page" width="1000">

</br>

3. On the left-hand menu sidebar, click on [IAM and admin](https://console.cloud.google.com/iam-admin). You may need to click on the **Navigation menu** icon at the top left of the screen to open the sidebar.

    Identity and Access Management (IAM) allows you to authorise who can take action on specific resources, giving you full control and visibility to manage Google Cloud resources centrally. 

<img src="./assets/img/shot04.png" alt="Google Cloud Platform landing page with IAM and admin button highlighted" width="1000">

</br>