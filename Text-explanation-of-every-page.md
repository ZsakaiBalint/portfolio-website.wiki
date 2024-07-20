# Pages

All pages, all components must be responsive. Every page has the same header and footer.
* Header:
   * Home
   * About
   * Projects
   * Blog
   * Login/User button
* Footer: 
   * Contacts: email, phone number, linkedin
   * Thanking the user for visiting the website
   * Newsletter subscription option

Pages:
1. **Home page/Index page**: on opening the index page, the user should know who am I, What my profession is, how I can help them.
   * jumbotron section: contains name, image, profession and call to action button.
     Upon pressing the button, the page's view should move to the bottom of the page, where the contact form is 
   * intorduction section: text next to image: what I do, what technologies I use, experience in the given field. Used technologies.
   * qualifications section: text nex to image of me: this section is about my BSc degree.
   * tech stack section: relevant technologies, and their descriptions. The user can click on a tech item and the description should expand.
   * projects section: this section hosts all relevant projects. Each project appears as a card, and contains the name of the project, a short
     description and an image. On clicking a card, the user is redirected to the page of the selected project.
   * contact form section: the user can send an email to me. The form contains a name field, an email field, a message field, "I'm not a
     robot checkbox", send button.

2. **About (me) page**:
   * **longer introduction section**: 'WHAT PROBLEM DO I SOLVE AND WHY?' this section must be humane, story based and really short ~5 small paragraphs. 
     It should have some images as well. 

      * why do I do, what I do
      * what I fight for/against
      * I struggled with same problem I solve for others now
      * explaining the potential employer how I can help them, what they get for hiring me

   * **testimonials and statistics of my work**: 'HOW WELL I SOLVE PROBLEMS?'
      * social proof
   

3. **Individual project's page**: 
   * name as text
   * description as text
   * images and videos of the project in work
   * source code button = GitHub link
   * documentation button = GitHub Wiki link
   * try it yourself button = download link/link where the user can try it. 
   * _If the user is logged in as an admin, they can edit the current project/delete it._

4. **Blog page**:

Here I list all books/blog pages that I read and are about the industry, what I learned from them.
Each blog post appears as a list item, and contains the name of the post, and a short description.
On clicking a blog post, the user is redirected to the page of the selected post.

5. **Individual blog post's page**:


6. **Login page**:

This page has 2 options: either login with google or facebook.
There should be a checkbox for legal apporvement of storing the user's name and email address.
After login, the user is redirected to the home page, and the user's first name appears in the navbar instead of login.
The login icon also changes to a user icon.

7. **User profile page**:

Here the user can see their personal information and modify it. 

   * full name in a text input
   * email address in a text input
   * there is a checkbox for subscribing to my newsletter
   * there is a button that deletes the user's profile from the database. When clicking it, they are greeted with a confirmation modal:
Are you sure you want to delete your profile?" -> yes / no / X
