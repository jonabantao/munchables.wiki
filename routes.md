# Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endroutes
### `users`
* `POST /api/users` - creates a user
* `GET /api/users/:id` - (BONUS) user profile page (includes(:recipes))
### `session`
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out
### `recipes`
* `GET /api/recipes` - Fetch all recipes for front page (BONUS) Filter by :Category
* `GET /api/recipes/:id` - Return single recipe
* `POST /api/recipes` - Create new recipe
* `PATCH /api/recipes/:id` - Edit existing recipe
* `DELETE /api/recipes/:id` - Delete existing recipe
### `comments`
* `POST /api/recipes/:recipe_id/comments` - Create new comment in recipe
* `DELETE /api/comments/:id` - Delete comment
### `images`
* `POST /api/recipes/:recipe_id/images` - Create new image for recipe
* `DELETE /api/images/:id` - Delete image
### `videos`
* `POST /api/recipes/:recipe_id/videos` - Upload video for recipe
* `DELETE /api/videos` - Delete video
## API Endroutes (bonus)
### `favorites`
* `POST /api/favorites` - Favorite a recipe
* `DELETE /api/favorites/:id` - Unfavorite a recipe
## Frontend Routes
* `/login`
* `/signup`
* `/recipes/new` - Create a new recipe
* `/recipes/:recipeId` - Show recipe
* `/recipes/:recipeId/edit` - Update a recipe
## Frontend Routes (bonus)
* `/users/:userId` - Show profile page