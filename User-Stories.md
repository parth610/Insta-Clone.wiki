# Users
## Landing page 
* As an unregistered user, or a logged out user, I should be directed to the landing page
 - On the landing page I can view the login input fields with a login button, and a separate button to sign up if I do not currently have an account

## Sign up 
Unregistered users can sign up via a sign up form 
 - In the sign up page, users will also be able to see a button that will allow user to sing in as a demo user instead 
 - If the users is on the sign up page, they will see a link 'Already have an account?' which will direct users back to the log in page 
 - Sign up form will ask to input a username, first name, last name, email, password and confirm password
 - Sign up validations: 
    1. A valid email will have to include '@' and '.com'
    2. first name 
    3. last name 
    4. A password || len(password) > 8 (?) 
    5. Confirm password must match the password 
 - If on submit, our validations fail, our form will be re-rendered, displaying a <ul/> of the failed criteria
 - If sign up has been successful, a new user with filled in credentials will be created and users will be redirected to a home page  

## Sign in 
* The Sign in page will include a button/link that direct users to a sign up page, where our 'sign in as demo user' link will be as well 
* The sign in field will ask to fill and authenticate the email and password 
* Sign in validations: 
  1. The input fields are left empty (when fields are empty the log-in button will be disabled)
  2. The credentials that are filled in are not valid/do not exist  
* When users click on log-in button and all credentials are existing and matching, users will be redirected to the "/feed" page
* As a signed in user I will have access to app's functionalities 
* As a registered and unauthorized user, I want to be able to log in to my account on the app via a log in form.
    * When I'm on the `/` page (Landing page):
        * I can enter my username and password in a form
            * So that I can easily access my information and the app's functionality
    * When I enter invalid data on the log in form:
        * I would like the app to inform me of the errors for each failed validation, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
 
## Sign out
* As a logged in user, I want to be able to log out via an easy to find log out button in the navigation bar.
    * While on any page of the app:
        * I can log out of my account and be redirected to the Landing page
            * So that I can easily log out to keep my information secure.

## Demo 
If users do not have an account nor do they want to create an account, users can log in as a demo user. A demo user will have access to all the app's functionalities 
 - We will have the option to sign as a demo user, in both the sign up page and the sign in page

# Images
## Post Images (CREATE)
* As a logged in user, I want to be able to post new Images.
    * When I'm on the `/upload` page:
        * I can upload and submit a new Image with a caption.
            * So that I can share my experiences and thoughts with the world.

## View Images (READ)
* As a logged in user, I want to be able to view a feed of recent Images posted.
    * When I'm on the `/feed` page:
        * I can view a feed of the 20 most recent images posted.
            * So that my friends and I can see what we're up to and comment on each other's experiences.

* As a logged in user, I want to be able to view a single Image and its associated Comments and Likes.
    * When I'm on the `/post/:id` page:
        * I can view the single Image, along with the Comments and Likes specific to that Image.
            * So that I can read users' thoughts on a given Image, add a Comment of my own, or share my appreciation with a Like.

## Edit Images (UPDATE)
* As a logged in user, I want to be able to edit my Image captions by clicking an Edit button associated with the Image, if I was the user to upload the Image.
    * When I'm on the `/post/:id` page:
        * I can click "Edit" to make permanent changes to captions on Images I have posted.
            * So that I can fix any errors in my captions, or change my thoughts.

## Remove Images (DELETE)
* As a logged in user, I want to be able to delete my Images by clicking a Delete button associated with the Image, if I was the user to upload the Image.
    * When I'm on the `/post/:id` page:
        * I can click "Delete" to permanently delete an Image I have posted.
            * So that if I posted the wrong Image, or if I no longer want to share that Image publicly, I can easily remove it from the app.

# Comments
## Post Comments (CREATE)
* As a logged in user, I want to be able to post Comments on Images.
    * When I'm on the `/post/:id` page:
        * I can enter and submit a Comment in a form under the Image
            * So that I can share my thoughts on the Image with other Users.

## View Comments (READ)
* As a logged in user, I want to be able to view Comments on Images.
    * When I'm on the `/post/:id` page:
        * I can view Comments associated with that specific Image
            * So that I can know how my friends feel

## Edit Comments (UPDATE)
* As a logged in user, I want to be able to edit Comments I have posted by clicking an Edit button associated with the Comment, if I was the user to post the Comment.
    * When I'm on the `/post/:post_id/comment/:comment_id` page:
        * I can click "Edit" (under my Comment) to make permanent changes to the Comment I have posted.
            * So that I can fix any typos I made when being a keyboard warrior.

## Remove Comments (DELETE)
* As a logged in user, I want to be able to remove Comments I have posted by clicking a Delete button associated with the Comment, if I was the user to post the Comment.
    * When I'm on the `/post/:post_id/comment/:comment_id` page:
        * I can click "Delete" (under my Comment) to permanently delete a Comment I have posted.
            * So that I can take back what I said.

# Likes
## Post Likes (CREATE)
 - As a signed in user I will have access to post a like, if more users post likes, the like count for the post/comment will increment 
 - Likes will be added on a click of a button (thumbs up), onClick button will change color 
## View Likes (READ)
 - If users are signed and have access to view another user' post, they will also be able to view the like count of others 
## Remove Likes (DELETE)
 - As a signed in user I will have access to remove a like, if users remove likes, the like count for the post/comment will decrement, as long as likes count > 0  
 - If a post is already liked, on another button click the existing color will be removed 

# Following / Photo Feed
## Follow Users (CREATE)
 - As a signed in user, I will be able to follow other users
 - Users will be able to follow someone, without that user having to follow them back 

## View Followers/Following (READ)
 - As a signed in user, I can view the list of users that are following me
 - As a signed in user, I can view a list of users I am following 
 - As a signed in user, i am able to view the count of how many users I am following and how many followers I have, for every follow, the count increments 

## Unfollow Users (DELETE)
 - As a signed in user, I will be able to unfollow users 
 - As a signed in user, I can view a list of users I am following 
 - As a signed in user, i am able to view the count of how many users I am following and how many followers I have, for every unfollow, the count decrements