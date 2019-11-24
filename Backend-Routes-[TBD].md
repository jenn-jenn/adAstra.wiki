## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users/register` - sign up
* `POST /api/users/login` - login
* `GET /api/users/all` - get all users

### `calendar`
* `GET /api/events/user/:userId` - get dates of a user
* `GET /api/events/:dataId` - get date of event
* `PATCH /api/events/:dateId` - update event

### `events`
* `POST /api/events/new` - create event
* `GET /api/events` - get events
* `GET /api/events/dates/:id` - get events by date
* `GET /api/events/:eventId` - get an event
* `PATCH /api/events/:eventId` - update an event
* `DELETE /api/events/:eventId` - delete an event

### `posts`
* `GET /api/posts` - get all posts
* `GET /api/posts/:postId` - get a post
* `POST /api/posts/` - create a post
* `DELETE /api/posts/:postId` - delete a post

### `comments`
* `GET /api/comments` - get all comments
* `GET /api/comments/posts/:id` - get a post's comments
* `POST /api/comments/new` - create a comment
* `DELETE /api/comments/:id` - delete a comment

### `cosmicobjects`
* `GET /api/cosmicobjects` - get constellations

### `images`
* `GET /api/images/` - get all images
* `GET /api/images/posts/:id` - get a post's images
* `POST /api/images/uploadImage` - upload image to DB
* `POST /api/images/uploadImageDB` - upload image to S3
