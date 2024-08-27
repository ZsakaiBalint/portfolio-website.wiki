# Unit tests 

  * Header

      1. The language selector works properly 
      2. The 'new project' option is only available to admins

  * Footer

      1. The 'Terms of service' and 'Privacy policy' links open the appropriate pdf files in a new tab 

  * Index page

      1. Ensure that the index page loads correctly (HTTP reponse: 200 OK)
      2. A regular user can't create/edit/delete projects
      3. The CV can be downloaded by pressing the Download CV button
      4. The language selector works properly 
      5. The form works properly . all fields are mandatory
   
   * About me page

      1. Ensure that the About me page loads correctly (HTTP reponse: 200 OK)

   * Individual project's page
      
      1. Ensure that the Individual project's page loads correctly (HTTP reponse: 200 OK)
      2. A regular user can't edit/delete projects
      3. The admin can edit/delete the project
      
   * Create new project page
  
      1. Ensure that the New project page is only accessible if the user is an admin (HTTP reponse: 200 OK)
      2. The discard project button returns the admin to all projects (doesn't save the project)
      3. At least one image is needed, which will be the thumbnail image
      4. Video urls are optional
      5. All other form elements are mandatory

   * Login page

      1. Ensure that the Login page loads correctly (HTTP reponse: 200 OK)
      2. Both fields are mandatory
      3. Only registered users can log in

# Integration tests

   1. When the admin creates a new project, it appears on the index page
   2. All projects are shown correctly, that are in the database
   3. When the admin modifies an existing project, the modifications are shown on the index page
   4. When the admin deletes an existing project, it is not shown on the index page
   
# End-to-end tests

TODO...