All pages and all of their components must be responsive. Every page has the same header and footer.

# Header and footer
* Header:
   * Home = redirects to the index page (1.)
   * About = redirects to about me page (2.)
   * Projects = redirects to index page - projects section (1.)
   * _For admins only_: create new project (appears as a new nav option) (3.)
   * Blog = redirects to the blog page (4.)
   * _For admins only_: create new blog post (appears as a new nav option) (5.)
   * Login/User button = redirects to the login page/user profile page (6. & 7.)

* Footer: 
   * Contacts: email, phone number, linkedin
   * Thanking the user for visiting the website
   * Newsletter subscription option

# Individual pages
## 1. Home page/Index page
From the get-go, the user should know who am I, what my profession is and how I can help them/why this site exists.
   * jumbotron section: contains name, image, profession and call to action button.
     Upon pressing the button, the page's view should move to the bottom of the page, where the contact form is (1.)
   * intorduction section: text next to image: what I do, what technologies I use, experience in the given field. Used technologies.
   * qualifications section: text nex to image of me: this section is about my BSc degree.
   * tech stack section: relevant technologies, and their descriptions. The user can click on a tech item and the description should expand.
   * projects section: this section hosts all relevant projects. Each project appears as a card, and contains the name of the project, a short
     description and an image. On clicking a card, the user is redirected to the page of the selected project.
   * contact form section: the user can send an email to me. The form contains a name field, an email field, a message field, "I'm not a
     robot checkbox", send button.

## 2. About (me) page
   * **longer introduction section**: Explains the following question: "What problem do I solve and why?" This section must be humane, story based and really short ~5 small paragraphs. 
     It should have some images as well. 

      * why do I do, what I do
      * what I fight for/against
      * I struggled with same problem I solve for others now
      * explaining the potential employer how I can help them, what they get for hiring me

   * **testimonials and statistics of my work** Explains the following question: "How well I solve the problem?"
      * social proof
   
## 3. Individual project's page
   * name as text
   * description as text
   * images and videos of the project in work
   * source code button = GitHub link
   * documentation button = GitHub Wiki link
   * try it yourself button = download link/link where the user can try it.
   * back to all projects button. = _On clicking this button, the user is redirected to the index page - projects section._
   * _If the user is logged in as an admin, they can edit the current project/delete it._

## 4. Blog page 
Here I list all books/blog pages that I read and are about the industry, what I learned from them.
Each blog post appears as a list item, and contains the name of the post, and a short description.
_On clicking a blog post, the user is redirected to the page of the selected post._

## 5. Individual blog post's page
   * name of the blog post
   * categories of the blog post
   * content: text + images/videos
   * back to all blog posts button
   * _If the user is an admin, they can edit/delete the current blog post._

## 6. Login page
This page is for seamless login without additional registration.
   * two buttons as options: either login with google or facebook
   * checkbox for legal apporvement of storing the user's name and email address
   * _After login, the user is redirected to the home page, and the user's first name appears in the navbar instead of login.
The login icon also changes to a user icon._

## 7. User profile page
Here the user can see their personal information and modify it. 

   * full name in a text input
   * email address in a text input
   * checkbox for subscribing to my newsletter
   * button for saving changes
   * a button that deletes the user's profile from the database. _When clicking it, they are greeted with a confirmation modal:
Are you sure you want to delete your profile?" -> yes / no / X_
