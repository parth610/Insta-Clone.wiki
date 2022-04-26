# Landing page 
Prior to signing in, this will be the page users will see 
 - Users that aren't signed in will be able to see the landing page, which contains: log in form, a link to the sign-in form, as well as button to sign in as a dmeo user
 - Users that are not signed in will not have access to the features of the app (?) 
 - Alternatively, signed in users will have access to all the functionalities of the site 

# Sign in 
Signed in users will have access to app's functionalities 
 - The Sign in page will include a button/link that direct users to a sign up page, where our 'sign in as demo user' link will be as well 
 - The sign in field will ask to fill and authenticate the email and password 
 - Sign in validations: 
    1. The input fields are left empty (when fields are empty the log-in button will be disabled)
    2. The credentials that are filled in are not valid/do not exist  
 - When users click on log-in button and all credentials are existing and matching, users will be redirected to the home page
 
# Sign up 
 - If the users is on the sign up page, they will see a link 'Already have an account?' which will direct users back to the log in page 
 - Sign up form will ask to input a username, first name, last name, email, password and confirm password
 - Sign up validations: 
    1. A valid email will have to include '@' and '.com'
    2. first name 
    3. last naem 
    4. A password || len(password) > 10 (?) 
    5. Confirm password must match the password 
 - If on submit, our validations fail, our form will be re-rendered, displaying a <ul/> of the failed criteria
 - If sign up has been successful, a new user with filled in credentials will be created and users will be redirected to a home page  