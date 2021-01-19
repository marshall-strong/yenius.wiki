# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

+ `GET /api/users` - returns list of all users
+ `GET /api/user` - returns user data
+ `POST /api/users` - creates a new user

### `session`

+ `POST /api/session` - logs in a user
+ `DELETE /api/session` - logs out a user

### `artists`

+ `GET /api/artists` - returns relevant artists (filtered by `data`/`params`)
+ `GET /api/artists/:id` - returns artist data

### `albums`

+ `GET /api/albums` - returns relevant albums (filtered by `data`/`params`)
+ `GET /api/albums/:id` - returns album data

### `songs`

+ `GET /api/songs` - returns relevant songs (filtered by `data`/`params`)
+ `GET /api/songs/:id` - returns song data

### `verses`

+ `GET /api/verses` - returns relevant verses (filtered by `data`/`params`)
+ `GET /api/verses/:id` - returns verse data

### `annotations`

+ `GET /api/annotations` - returns relevant annotations (filtered by `data`/`params`)
+ `GET /api/annotations/:id` - returns annotation
+ `POST /api/annotations` - creates a annotation
+ `PATCH /api/annotations/:id` - edit a annotation
+ `DELETE /api/annotations/:id` - remove a annotation

### `comments`

+ `GET /api/comments` - returns relevant comments (filtered by `data`/`params`)
+ `GET /api/comments/:id` - returns comment
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `upvotes`

+ `POST /api/upvotes` - upvote/downvote an annotation/comment
+ `DELETE /api/upvotes/:id` - remove upvote/downvote from an annotation/comment
