All pages and all of their components must be responsive.

# Header and footer

Every individual page has the same header and footer. The 'login' page has no header or footer. The 'new project' page has only a header.

## Header

The header is a navbar that is located on top of the page. It has the following navigation options:

   * **Home**                                       => Redirects to the "Index" page.

   * **About me**                                   => Redirects to the "About" me page.

   * **Projects**                                   => Redirects to the "Index" page's 'projects section'.

   * **\*Admin\* New project**                      => _For admins only!!!_ Creates a new project.

   * **Blog**                                       => Redirects to the "Blog" page.

   * **\*Admin\* New post**                         => _For admins only!!!_ Creates new blog post.

   * **Language selector**                          => Change site's language between english and hungarian.

   * **Sign up and Login/My profile and Logout**    => The first two options show if the user is logged in. The latter two options show if the user is not logged in.

## Footer
The footer consists of 3 sections:

   * **Contacts**                                => Email, phone number, link to my LinkedIn profile.

   * **Terms of Service and Privacy Policy**     => These documents outline the rules for using this site and inform users how their data will be used and protected.

   * **Newsletter**                              => Includes a link that allows the user to subscribe to my newsletter. If the user is not logged in, the link takes them to the registration page first.



# Individual pages

## 1. Index page
From the get-go, the user should know who am I, what my profession is and how I can help them/why this site exists. The list of it's sections is as follows:

   * **Jumbotron section**          => Contains my name, profile picture, profession and two call to action buttons: move to projects and download CV. If download CV is clicked, a modal appears that asks if they want to download it in english or hungarian.

   * **Introduction section**       => This section is about what I do and why, what technologies I use, my experience in the given field, used technologies. It contains text next to an image of me coding.

   * **Qualifications section**     => This section is about my BSc degree. It consists of text next to an image of me holding my diploma. 

   * **Tech stack section**         => This section lists relevant technologies I use daily, and their descriptions. The descriptions are not shown by default. The user can click on a tech item and the description of that item should expand.

   * **Projects section**           => This section hosts all of my projects. Each project appears as a card, that contains the name of the project, a short description and an image. On clicking a card, the user is redirected to the page of the selected project.

   * **Contact me section**         => The user can send an email to me by filling out this form. The form contains a 'name' field, an 'email' field, a 'message' field, 'captcha' and a 'send' button. All fields are mandatory. Upon failed sending, the appropriate error messages should be shown under each text field and only the incorrect fields must be filled out again. Upon successful sending, a modal appears that informs the user of the successful sending. There is no need for the user to login in order to send a message.


## 2. About me page
This page's aim is presents me further to the user. This page consists of 4 sections that have an image next to some text:

   * **My background**              => Introduces my close family, former school experiences and how I got into programming.

   * **My experiences**             => Describes the hurdles of my career and how I overcame them.

   * **My hobbies**                 => Lists my hobbies.

   * **My goals**                   => What I'm currently learning and what I want to achieve. 


## 3. Individual project's page
This page presents a selected project. It contains these sections:

   * **Name** of the project as text.

   * **Long description** as text.

   * **Images and videos** of the project in work.

   * **Source code** button                 => The project's GitHub site link.

   * **Documentation** button               => The project's GitHub Wiki link.

   * **Try it yourself** button             => Download link/embedded content where the user can try the project.

   * **Back to all projects** button        => On clicking this button, the user is redirected to the "Index" page's 'projects section'.

   * **\*Admin\* Edit project** button      => _For admins only!!!_ Edit the current project. On pressing it, all fields become editable.

   * **\*Admin\* Delete project** buttom    => _For admins only!!!_ Deletes the current project. On pressing it, a modal appears that requires confirmation by the admin.


## 4. New project page
_!!!For admins only!!!_ 

Using this page, the admin can create and publish new projects. This page is a form, with the following parts:

   * **Project name** as text.

   * **Demo link** as text. (users can try the project using this link)

   * **Source code link** as text.

   * **Documentation link** as text.

   * **Description** as text.

   * **Upload images** section              => The admin can add new images and view/delete already uploaded ones. The first image is the thumbnail.

   * **Upload videos** section              => The admin can add new videos and view/delete already uploaded ones.

   * **Publish project** button.

   * **Discard project** button.            => By pressing it, the admin is sent back to the index page's projects section.


## 5. Login page
This page incorporates the login procedure. There is only one user profile, which is an admin. The only purpose of the login is to authenticate the admin to perform tasks in the CMS system. This page is hidden, meaning there is no login button on the website that leads here. Upon failed login, a "Wrong credentials" text appears. After login a modal appears that confirms the successful login.

   * **name/email** input field

   * **password** field

   * **Login** button                       => Upon pressing it, the login process is completed.
