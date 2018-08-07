# Backend Routes 
## HTML
* `GET/ StaticPagesController#root`

## API Endpoints 
### `users`
* `GET/api/users/:user_id` -returns the user information of displayed posts and 
* `POST/api/users ` - sign up
## `session`
* `POST/api/session` -log in 
* `DELETE/api/session` -log out 
## `posts `
* `GET/api/posts`- returns relevant posts (filtered by `data/params`)
* `GET/api/posts/:id` - returns a post
* `POST/api/posts` -creates a post 
* `PATCH/api/posts/:id` - updates a post
* `DELETE/api/posts/:id` -remove a post
## `likes`
* `POST /api/posts/:post_id/likes` -like a post
* `DELETE api/posts/:post_id/likes` -unlike a post 
## `followings`
* `POST /api/users/:user_id` - follow a user 
* `DELETE /api/users/:user_id` - unfollow a user