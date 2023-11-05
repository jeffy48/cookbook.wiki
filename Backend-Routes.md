# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users

### User Sign-Up

* Signs up a new user account and logs them in

  * `POST /api/auth/signup`

### User Login

* A signed up user can login to their account

  * `POST /api/auth/login`

### User Logout

* A signed up user can log out of their account

  * `POST /api/auth/logout`

## Recipes

### Get all recipes

* Get all recipes

  * `GET /api/recipes`

### Get all user recipes

* Get all recipes owned by the logged in user

  * `GET /api/recipes/:user_id`

### Get one recipe

* Get a recipe by recipe_id

  * `GET /api/recipes/:recipe_id`

### Create a new recipe

* A logged in user can create a new recipe

  * `POST /api/recipes/create`

### Update an existing recipe

* A logged in user can update their existing recipe by recipe_id

  * `PUT /api/recipes/:recipe_id`

### Delete an existing recipe

* A logged in user can delete their existing recipe by recipe_id

  * `DELETE /api/recipes/:recipe_id`

## Recipe Ingredients

### Get all albums

* Get all albums

  * `GET /api/albums`

## Recipe Instructions

### Get all albums

* Get all albums

  * `GET /api/albums`

## Collections

### Get all albums

* Get all albums

  * `GET /api/albums`

### Create an album

* A logged in user can create an album

  * `POST /api/albums`

### Update an existing album

* A logged in user can update their existing album

  * `PUT /api/albums/:album-id`

### Delete an existing album

* A logged in user can delete their existing album

  * `DELETE /api/albums/:album-id`

## Reviews

### Get all liked songs by current user

* Get all songs liked by the logged in user

  * `GET /api/liked-songs`

### Like a song

* A logged in user can like a song

  * `POST /api/songs/:song-id/like`

### Unlike a song

* A logged in user can unlike a song

  * `DELETE /api/songs/:song-id/like`

## Grocery List

### Get all playlists

* A logged in user can get all their playlists

  * `GET /api/playlists`

### Create a playlist

* A logged in user can create their own playlist

  * `POST /api/playlists`

### Delete a playlist

* A logged in user can delete their playlist

  * `DELETE /api/playlists/:playlist-id`