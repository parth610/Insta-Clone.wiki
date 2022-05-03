# Login
`/`
This is the page that will render the login form.
(This page will only render when a user is not logged in)

# Signup
`/`
If the "signup" button is selected, a component will render the signup form.
(This page will only render when a user is not logged in)

# Home
`/home`
This is the page that will render all of the posts of the users that the signed in user follows.

# Profile Page
`/users/:user_id`
This is the page that will render the individual posts of a specific users, as well as display the amount of accounts following the specific user, and the amount of accounts that specific user is following.

# Followers
`/users/:user_id`
If the "follower" button is selected, a component will display all of the accounts that are following the signed in user.

# Following
`/users/:user_id`
If the "following" button is selected, a component will display all of the accounts that the signed is user is following.

# Individual Post
`/users/:user_id`
Upon selecting a specific post of a user, a modal will appear with an enlarged copy of the image, including the posts caption, its total amount of likes, and all of the comments for that post.