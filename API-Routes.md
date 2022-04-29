# Posts (url_prefix='/api/posts')
## /|| methods=[GET]
 - This is the backend route to get all posts that live in the database 
## /api/posts || methods=[POST] 
 - This is the backend route that will make a post request 
## /:id || methods=[PUT]
 - This is the backend route that will update a post 
## /:id || methods=[DELETE]
 - This is the backend route that will delete a post 

# Comments (url_prefix='/api/comments')
## /posts/:postId methods=[GET]
 - This is the backend route to get all the comments that belongs to a specific post 
## /posts/:postId || methods=[POST] 
 - This is the backend route that will make a post to a specific post
## /posts/:postId/:id || methods=[PUT]
 - This is the backend route that will update a a comment with id, that belongs to a specific post 
## /posts/:postId/:id || methods=[DELETE]
 - This is the backend route that will delete a post with id, that belongs to a specific post 

