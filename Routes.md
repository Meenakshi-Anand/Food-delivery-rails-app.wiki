# Routes

### **HTML**

* `GET /` `StaticPagesController#root`

## **API Endpoints**

### **users**

* `GET /api/users` - get all users (for search)
* `GET /api/users/:id` - get a single user (profile page)
* `POST /api/users` - sign up

### **session**

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **posts**

* `GET /api/posts` - get all posts (for friends of current_user only)
* `GET /api/users/:userId/posts` - get all posts for a user (profile page)
* `POST /api/posts` - create a new post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - delete a post

### **comments**

* `GET /api/posts/:post_id/comments` - get all comments for a post
* `POST /api/posts/:post_id/comments` - create a comment on a post
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment 

## **Frontend Routes**

* `/` - home page
* `/login` - routes to the login page
* `/signup` - routes to signup page
* `/users/:userId` - routes to user profile
* `/users/:userId/posts` - routes to posts of the user 
* `/users/:userId/posts/:postId/comments` - routes to comments of the user's particular post
* `/users/:userId/newsFeed` - routes to users news feed

