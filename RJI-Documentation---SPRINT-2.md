# Group-20: RJI Semester Project
Patrick Kunza, Austin Ibeh, and Jay Whang

RJI Deep Learning technology created to classify an image as good or bad. If the image is **GOOD** it will be downloaded onto the user's web browser.  If the image is **BAD** it will be discarded from the web application. New features that are still in the development stage is creating a function that can take a folder of multiple images and rate several images at once. When a user uploads a file of images, deep learning will tag each image as good or bad.

## Deployment Environment

   Link: http://ec2-52-14-244-154.us-east-2.compute.amazonaws.com/RJI%20Project/

# General Design
## Functional Requirement - 2.0

1. **Use Case: Login**
   * Login credentials, username, and password is required to have access to the system.
       * Success
         If credentials are correct they are redirected to the main page. 
       * Failure
         If credentials are incorrect error message is displayed on UI.
   * New User Sign up, RJI users are able to sign up with the system filling in the required
     fields which consist of a username, password, email, and name.
     * RJI users can select the sign-up tab to create an account but they will need to use a 
       university email in order to successfully use deep learning.
       * Success
         If authentication code is correct account will be created and the user is redirected 
         to the main page.
       * Failure
         If a user inputs a non-university email, an account error message will be displayed 
         on UI.
2. **Use Case: New User/Login Setup**
   * User Information, RJI users will be required to fill out four fields which include Full
     name, Username, Password, and University email.
     * Success
       RJI users fill in all required fields and then submit their information to our SQL
       database and they are then redirected to the main page to use the system's image
       classification.
     * Failure
       If the RJI user does not fill in the required fields an error message will be 
       displayed on the UI and the required field that is missed is highlighted to be filled 
       out.
       If the RJI user inputs the incorrect university email there will be an error 
       message displayed on the UI and they will have a chance to try again.
3. **Use Case: Photo Classification**
   * This is the main function of the system and will classify if an image is good or bad.
     Users upload an image to the Deep Learning system and then press the run button to 
     determine if the image is good or bad.
     * Success
       If the image is in the correct format they may upload it and check if it is good or
       bad. Good images are redownloaded to the RJI Users web browser and a message saying 
       good will show on the UI. If the image is considered bad it will be discarded a 
       message is displayed saying bad.
     * Failure
       If the RJI user uploads an image that is not supported due to formating an error 
       message will be displayed on the UI.

## Database Design

ERD
    Gourp 20 RJI ERD - Link:
    [Users](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R1VZNb%2BIwEP01OSLlQ4ReC7SstHTVFbta7dHETmLVsYPtLNBfv2PHzkdTpFaCQ3OA%2BM145mVm%2FJIgWVWnjUR1%2BSQwYUEc4lOQrIM4TuIUfg1wboE0mbdAISluoagHdvSVODB0aEMxUSNHLQTTtB6DmeCcZHqEISnFceyWCzbOWqOCTIBdhtgU%2FUOxLlv0bh72%2BDdCi9JnjkJnqZB3doAqERbHAZQ8BMlKCqHbu%2Bq0IszUztel3fd4wdoRk4Trj2zYPEe7%2BsfmIA7VE1qW25%2Ff%2Fy5mLso%2FxBr3wL8Vkcox1mdfBnWkFUMcVsuspAxv0Vk0Jq3SKHvxq2UpJH0VXCMGpggAMEvtupqEI4%2Bd2QmwQXPK2EowIW22JAzvsjw3OHgO8Ed7AS5FwzHBLonxcjmi1K8d99CSkOKla19s9hMF%2Fs%2B%2BdmEHbZHSnrrvl7FipEqbzywQowWH%2Bwx2E6C2dEUkUpPTxe5EXc%2FhrBBRES3P4OI2pG5K3DGJ%2FNQc%2B6GDurRYORi4bryQG%2FSiC93PAty4cfjEaCwmo0FxOxzJfWCypky7Ytvz57uUHhoz0lCUJLPXEEoL80%2B5jiIfAMi1MVqbh%2FdyNIE%2BhHGdKdtswyKO69M0fnM1ppryMzRV35AsqRBlX4dufbxWbZngxY3J5hxV5OvUlt2GLqpqAPhe1dYeTqELT%2FTmJWDDgYTrysu7FU2075S2FnC0rRDNl8F8bbSy0UI5bR5IJyO5CWUkk8LL9t7BWhg%2BqkYZ5cUvs1jP4ncVfKD5cdzvcWmuIMiLN4KcflCQO8dPCDIs%2B%2B8Aaxt8TCUP%2FwE%3D)

### DDL
    CREATE TABLE "users" (
    "idUsers" int(11) AUTO INCREMENT PRIMARY KEY NOT NULL,
    "uidUsers" TINYTEXT NOT NULL,
    "emailUsers" TINYTEXT NOT NULL,
    "pwdUsers" LONGTEXT NOT NULL,
    "fnameUsers" TINYTEXT NOT NULL,
    "lnameUsers" TINYTEXT NOT NULL
    )

## Design Documents

[Design Documentation Link](https://github.com/pskggc/Group-20-Software-Engineering/blob/master/Desing_Document.pdf)

   ### System Requirments
       1. Computer with internet access - Basic computer with decent internet access in order 
          to maintain deep learning web application and provide necessary updates.
       2. EC2 Instance account through Amazon Web Service - A web site to host our web 
          application and make it easily accessible for RJI users to interact with.
       3. MySQL Database - RDS Database is connected to the ec2 instance to handle large 
          amounts of data. This data is stored and manipulated within RDS and can be accessed 
          through the MySQL workbench. 
       4. Python Web Classification Environment - The image classification function is on the 
          the backend of the web site and this is where decisions are made on image quality. 

## Visual Design

[Visual Design Documentation](https://github.com/pskggc/Group-20-Software-Engineering/blob/master/Visual_Design.pdf)

## Coding

   1. [DB Creation Schema](https://github.com/pskggc/Group-20-Software-Engineering/blob/master/webFiles/connect2.php) Lines 1-14 
   2. [Dummy Data DB schema](https://github.com/pskggc/Group-20-Software-Engineering/blob/master/Database_Test.png)
   3. Application Files
      app.css
      connect.php
      connect2.php
      createUser.php
      createUser_form.php
      db.conf
      error.php
      header.css
      header.php
      index.css
      index.php
      login.css
      login.php
      page1.php
      signup.css
   4. Appropriate Unit Testing

      **User Login Test** - Testing if users can log in to the web application.

      **User Creation Test** - Testing if new users can create a new account with deep learning.

      **Image Classification Test** - Teaching deep learning what is good and bad so it is 
      then able to make those decisions on its own. 

## Testing
1. Unit Testing Results

   **User Login Test** - SUCCESS
     After creating a user and submitting the user's credentials in the username and password 
     fields we were able to have access to the main application.

   **User Creation Test** - SUCCESS
     After filling in the required fields to create a user and then submitting user creation 
     information about the user was stored in the MySQL database.

   **Image Classification Test** - IN-PROGRESS
     We are able to upload an image but we are still working on the backend action of the 
     the application so that it gives the correct classification of an image.
