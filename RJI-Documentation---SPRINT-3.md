# Group-20: RJI Semester Project
Patrick Kunza, Austin Ibeh, and Jay Whang

RJI Deep Learning technology created to classify an image as good or bad. If the image is **GOOD** it will be downloaded onto the user's web browser.  If the image is **BAD** it will be discarded from the web application. New features that are still in the development stage is creating a function that can take a folder of multiple images and rate several images at once. When a user uploads a file of images, deep learning will tag each image as good or bad.


## Deployment Environment

   Link: http://ec2-52-14-244-154.us-east-2.compute.amazonaws.com/RJI%20Project/

## Persona Interaction
   **Persona 1:** Journalistic Photographer - New User

   **Affiliation:** RJI

   **Scenario:**

        When a Journalistic Photographer from RJI visits our web application they will 
     begin their experience on the login page. There they will create an account by   
     clicking the signup button. When they click the signup button they will be redirected  
     to the signup page where they are required to fill in six fields. These six fields 
     consist of first name, last name, university email, username, password, and re-type 
     password. After filling in the fields the Journalistic Photographer can click the submit 
     button which will create a user within our web application.
        After creating a user the Journalistic Photographer will be redirected to the main 
     page of the web application. There the RJI user can choose to log out from the system 
     that is located at the top left-hand corner of the web application. The RJI user can 
     also use the upload button to select an image or folder of images to upload to the web 
     application in order to classify and rate images. After uploading image(s) the RJI user 
     can click the run button which will calculate the image(s) quality and display the 
     results at the bottom of the UI.

## Remaining Work

   1. **Docker Image** - Image rating and classification software that we are using from a 
      GitHub repository. We are still working on installing packages and testing images.  

   2. **Web Design** - Login, signup, and main page web application design. We have a basic 
      design right now but the goal is to use bootstrap to create a better UI. 

   3. **Backend Image Classification** - After learning more about docker and packages that 
      are apart of our image rating system we will need to figure out how to connect the 
      the rating system on the backend of the web application.

   4. **Rating/Results Box** - On the main page we still need to create the AJAX function for 
      loading in the results of an image(s). Instead of sending the user to another page to 
      see the results information will appear at the bottom of the screen in the results box.

## Developer Instructions

developer-instructions.md file: https://github.com/pskggc/Group-20-Software-Engineering/blob/master/developer-instructions.md

## End User Test - Issues
   ### 1. User Test (1) - Roommate
       Overall Note: "Creating an account and login into the system was very easy and everything was simple to use."

       Image Classifier - work in progress
       Result Text Box - work in progress
       
   ### 2. User Test (2) - Track teammate
       Overall Note: "The web application has a friendly UI and is overall awesome. I think after the image classifier is 
                      fully implemented I would use it for my own photography."

       Image Classifier - work in progress
       Result Text Box - work in progress

## Image Classifier Technology

**Link:** https://github.com/pskggc/Group-20-Software-Engineering/blob/master/our-classifier.md