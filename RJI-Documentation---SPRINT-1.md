
# Group-20: RJI Semester Project
Patrick Kunza, Austin Ibeh, and Jay Whang

RJI Deep Learning technology created to classify an image as good or bad. If the image is **GOOD** it will be downloaded onto the user's web browser.  If the image is **BAD** it will be discarded from the web application.


## Deployment Environment

   Link: http://ec2-52-14-244-154.us-east-2.compute.amazonaws.com/

## Functional Requirments
1. **Use Case: Login**
   * Login credentials, username, and password is required to have access to the system.
       * Success
         If credentials are correct they are redirected to the main page. 
       * Failure
         If credentials are incorrect error message is displayed on UI.
   * New User Sign up, RJI users are able to sign up with the system filling in the required
     fields which consist of a username, password, email, and RJI authentication password.
     * RJI users can select the sign-up tab to create an account but they will need the RJI
       authentication code which will be given to them via professor/staff.
       * Success
         If authentication code is correct account will be created and the user is redirected 
         to the main page.
       * Failure
         If authentication code is incorrect account error message will be displayed on UI.
2. **Use Case: New User/Login Setup**
   * User Information, RJI users will be required to fill out four fields which include Full
     name, Username, Password, and University password.
     * Success
       RJI users fill in all required fields and then submit their information to our SQL
       database and they are then redirected to the main page to use the system's image
       classification.
     * Failure
       If the RJI user does not fill in the required fields an error message will be 
       displayed on the UI and the required field that is missed is highlighted to be filled 
       out.
       If the RJI user inputs the incorrect university password there will be an error 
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
***
## Stubs - Test
   ### Login System:
       Username: Test
       Password: Pass
   ### File:
       login.php - line 37
   ### Explanation:
       Database is still in the process of being implemented into the ec2 system. We had issues using sql
       workbench so we had to change to phpadmin towards then end of the sprint.
   ### Progress:
       Implementation is Process
***

### User Interface Files
   1. index.php - Main welcome page of application
   2. page1.php - Main function of application
   3. signup.php - Create a user account
   4. app.css - Styling sheet 1
   5. app2.css - Styling sheet 2, signup.php
 
### Model Files
   1. signup.inc.php - Creates new user and error checks
   2. nav.config - basic formating config file for page1.php
   3. dbh.inc.php - database connection credintials

### Controller Files 
   1. uploads.php - upload an image from your machine
   2. login.php - searches database for user credentials
   3. logout.php - logout users from application


## Language Fundamentals

      1. What languages do you need to find examples for?

       * First Language
         Web Design Language - HTML, JavaScript, J-Query, PHP
       * Second Language
         Python

      2. How will you use examples or learn what you need?

       * Web Design Language - HTML, JavaScript, J-Query, PHP
         We used examples from past classes that worked within web design. Intro to Web 
         Design with Professor Wergles taught us the basics to HTML formating and the 
         creation of functions through JavaScript. 
       * Python
         A couple of us have some knownledge about Python language but we mostly found 
         examples of the code we needed through already completed projects on GitHub like
         the image-quality-assessment repo. 

      3. Skill gaps, if any, otherwise specify who is doing what

       * Skill Gaps
         Some of the gaps and issues we had while working on this project was trying to 
         coordinate and establish timeline goals for development. 
       * Individual Project Tasks
         * Patrick Kunza
           Documentation creation and formating
           Building web application UI
           Designing Database 
         * Austing Ibeh
           Building web application UI
           Designing Database
           Creating AWS ec2 Instant
         * Jay Whang
           Buidling web application UI
           Researching Deep Learning technology
           Building Python Image classification 
