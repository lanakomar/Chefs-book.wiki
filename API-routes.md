## Home Page   
`/api/recipes`
- `GET /` - return information about 18 newly created events
***

## Authentication   
`/api/auth`
- `GET /` - authenticating a user
- `POST /signup` - signup
- `POST /login` - login
- `GET /logout` - logout
- `GET /unauthorized` - return unauthorized when authentication fails
***

## Users
`/api/users`
- `POST /<int:id>/recipes` - create a recipe
- `POST /<int:id>/groceries` - add item/items to the Grocery list
- `DELETE /<int:id>/groceries` - delete item/items to the Grocery list
***

## Recipes
`/api/recipes`
- `GET /` - return all recipes from the database
- `GET /<int:id>` - return one recipe
- `PUT /<int:id>` - update a recipe
- `DELETE /<int:id>` - delete a recipe
- `/<int:id>/notes` - create a note for a recipe
***

## Notes
`/api/notes`
- `PUT /<int:id>` - update a note
- `DELETE /<int:id>` - delete a note 