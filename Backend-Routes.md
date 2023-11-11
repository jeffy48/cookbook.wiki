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

  * `GET /api/users/:user_id/recipes`

### Get one recipe

* Get a recipe by recipe_id

  * `GET /api/recipes/:recipe_id`

### Create a new recipe

* A logged in user can create a new recipe

  * `POST /api/recipes`

### Update an existing recipe

* A logged in user can update their existing recipe by recipe_id

  * `PUT /api/recipes/:recipe_id`

### Delete an existing recipe

* A logged in user can delete their existing recipe by recipe_id

  * `DELETE /api/recipes/:recipe_id`

## Recipe Ingredients

### Get ingredients for a recipe

* Get recipe ingredients by recipe_id

  * `GET /api/recipes/:recipe_id/ingredients`

### Create a new ingredient for a recipe

* A logged in user can create a new recipe ingredient for a recipe they own

  * `POST /api/ingredients`

### Update an existing ingredient for a recipe

* A logged in user can edit a recipe ingredient for a recipe they own

  * `PUT /api/ingredients/:ingredient_id`

### Delete an existing ingredient for a recipe

* A logged in user can delete a recipe ingredient for a recipe they own

  * `DELETE /api/ingredients/:ingredient_id`

## Recipe Instructions

### Get instructions for a recipe

* Get recipe instructions by recipe_id

  * `GET /api/recipes/:recipe_id/instructions`

### Create a new instruction for a recipe

* A logged in user can create a new recipe instruction for a recipe they own

  * `POST /api/instructions`

### Update an existing instruction for a recipe

* A logged in user can edit a recipe instruction for a recipe they own

  * `PUT /api/instructions/:instruction_id`

### Delete an existing instruction for a recipe

* A logged in user can delete a recipe instruction for a recipe they own

  * `DELETE /api/instructions/:instruction_id`

## Collections

### Get all user collections

* Get all collections owned by the logged in user

  * `GET /api/users/:user_id/collections`

### Create a new collection

* A logged in user can create a new collection

  * `POST /api/collections`

### Update an existing collection for a user

* A logged in user can edit an existing collection they own

  * `PUT /api/collections/:collection_id`

### Delete an existing collection

* A logged in user can delete an existing collection they own

  * `DELETE /api/collections/:collection_id`

## Collection Recipes

### Get all recipes in a collection

* Get all recipes by collection id

  * `GET /api/collections/:collection_id/recipes`

### Add a recipe to a collection

* A logged in user can add a recipe to a collection they own by recipe_id

  * `POST /api/collection-recipes`

### Remove a recipe from a collection

* A logged in user can remove a recipe from a collection they own by recipe_id

  * `DELETE /api/collection-recipes/:collection_recipe_id`

## Reviews

### Get all reviews for a recipe

* Get all reviews for a recipe

  * `GET /api/recipes/:recipe_id/reviews`

### Get all user reviews

* A logged in user can get all reviews they've created

  * `GET /api/users/:user_id/reviews`

### Create a new review for a recipe

* A logged in user can create a new review for a recipe

  * `POST /api/reviews`

### Update a review for a recipe

* A logged in user can edit a review they own for a recipe

  * `PUT /api/reviews/:review_id`

### Delete a review for a recipe

* A logged in user can delete a review they own for a recipe

  * `DELETE /api/reviews/:review_id`

## Grocery List

### Get all ingredients in the user's grocery list

* A logged in user can get all the recipe ingredients in their grocery list

  * `GET /api/users/:user_id/grocery-list-ingredients`

### Add an ingredient to a user's grocery list

* A logged in user can add a recipe's ingredients to their grocery list

  * `POST /api/grocery-list-ingredients`

### Update an ingredient from a user's grocery list

* A logged in user can update a recipe's ingredients from their grocery list

  * `PUT /api/grocery-list-ingredients/:grocery_list_ingredient_id`

### Delete an ingredient from a user's grocery list

* A logged in user can remove a recipe's ingredient from their grocery list

  * `DELETE /api/grocery-list-ingredients/:grocery_list_ingredient_id`