# Group-20: RJI Semester Project
Patrick Kunza, Austin Ibeh, and Jay Whang

RJI Deep Learning technology created to classify an image as good or bad. If the image is **GOOD** it will be downloaded onto the user's web browser.  If the image is **BAD** it will be discarded from the web application.

## General Design
**Functional Requirements**

**Use Case: Login**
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
