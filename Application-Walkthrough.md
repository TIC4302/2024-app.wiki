## Application Use Case

Chaimtube application is an application used for demonstrating the DevSecOps pipeline in the course. The main application of Chaimtube are
* Users can upload/delete videos to the app
* View videos from other users in the app
* Users can login using the username and password

A brief diagram showing the Application states and usecase is depicted below 
![use-case](img/use_cases.png) 


## Application Features

The following pages are available in the application with specified features
* `login.html` : Users can enter the credentials to authenticate to the application. Only users with valid username and password are allowed to navigate to Homepage.

* `home.html`: Users can interact with videos. This page has the following features
    - **Add Video** Users can upload a video from the computer/from URL
    - **Delete Video** Users can delete an uploaded video 
    - **View Video** Users can view the videos uploaded by them or other users of the application
    - **Logout** Users can logout of the application and return to login screen

A summary of application features are depicted in the diagram below
![app-features](img/state_diagram.png) 