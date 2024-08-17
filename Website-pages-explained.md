All pages and all of their components must be responsive.

# Header and footer

Every individual page has the same header and footer.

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

   * **Contact me section**         => The user can send an email to me by filling out this form. The form contains a 'name' field, an 'email' field, a 'message' field, 'captcha' as checkbox and a 'send' button. All fields are mandatory. Upon failed sending, the appropriate error messages should be shown under each text field and only the incorrect fields must be filled out again. Upon successful sending, a modal appears that informs the user of the successful sending. 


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


## 4. Blog page 
_For logged in users only!!!_ Here I list all books/blog pages that I read and are about the programming industry, what I learned from them. 
Each blog post appears as a list item, that contains the following parts:

   * **Name of the post** string 

   * **Thumbnail** image 

   * **Short description** string

On clicking a blog post, the user is redirected to the page of the selected post. If the user is not logged in, a substitute text and a login button shows instead of this page's original content. The text explains that these are educational materials that take a lot of time to make and are valuable to me. Hence, logging in is required.  


## 5. Individual blog post's page
_For logged in users only!!!_ If the user is not logged in, a substitute text and a login button shows instead of this page's original content. The text explains that these are educational materials that take a lot of time to make and are valuable to me. Hence, logging in is required. A blog post consists of these parts:

   * **Name** of the blog post.

   * **Categories** of the blog post as colorful badges => Original/Cited & The content of the blog post like PHP/Laravel/Symfony

   * **Content**                                        => texts and images/embedded videos.

   * **Back to all posts** button                       => On clicking this button, the user is redirected to the "Blog" page.

   * **\*Admin\* Edit blog post** button                => _For admins only!!!_ Edit the current blog post. On pressing it, all fields become editable.

   * **\*Admin\* Delete blog post** buttom              => _For admins only!!!_ Deletes the current blog post. On pressing it, a modal appears that requires confirmation by the admin.


## 6. Sign up page
_For users that are not logged in!!!_ This page incorporates the registration procedure. Upon failed registration, the appropriate error messages should be shown under each text field and only the incorrect fields must be filled out again. After registration, the user is logged in automatically with their freshly created user profile. The user is redirected to the "Home" page, and the 'My profile' and 'Logout' options appear instead of 'Sign up' and 'Login' options. A modal also appears that confirms the successful signup.

   * **name** input field
   
   * **email** input field

   * **password** field

   * **Legal approvement** checkbox           => The user must accept it to log in. The site stores the user's name and email address
 
   * **Subscribe to newsletter** checkbox     => This checkbox is optional.

   * **Sign up** button                       => Upon pressing it, the registration process is completed.

## 7. Login page
_For users that are not logged in!!!_ This page incorporates the login procedure. Upon failed login, a "Wrong credentials" text appears. After login, user is redirected to the "Home" page, and the 'My profile' and 'Logout' options appear instead of 'Sign up' and 'Login' options. A modal also appears that confirms the successful login.

   * **name/email** input field

   * **password** field

   * **Login** button                       => Upon pressing it, the login process is completed.

## 8. User profile page
_For logged in users only!!!_ Here the user can see their personal information and modify it. 

   * **Your name** as text input, can be modified

   * **Your email address** as text, cannot be modified

   * **Subscribe/unsubscribe to my newsletter** radio button

   * **Save changes** button                      => Upon pressing this this button, the application updates the user's data.

   * **Deletes profile** button                   => On pressing it, a modal appears that requires confirmation by the user.
