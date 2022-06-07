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
- `GET /<int:id>` - return user's info
- `POST /<int:id>/recipes` - create a recipe
***

## Recipes
`/api/recipes`
- `GET /` - return 24 newest recipes from the database
- `PUT /<int:id>` - update a recipe
- `DELETE /<int:id>` - delete a recipe
- `/<int:id>/notes` - create a note for a recipe
***

## Notes
`/api/notes`
- `PUT /<int:id>` - update a note
- `DELETE /<int:id>` - delete a note 