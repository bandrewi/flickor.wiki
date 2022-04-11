# Session/Users
* Users can login, logout, have their login information persist, and signup
  * `POST /api/session/`
  * `DELETE /api/session/`
  * `GET /api/session/`
  * `POST /api/users/`
[API Documentation](https://github.com/bandrewi/solo-project/wiki/API-Documentation)
# Photos
* Users can create, view, update, and delete their photos
  * `POST /api/photos/new`
  * `GET /api/photos`
  * `GET /api/photos/users/:id`
  * `PUT /api/photos/:id/edit`
  * `DELETE /api/photos/:id/delete`

# Favorites
* Users can create, view, and delete favorites on photos
  * `POST /api/favorites/new`
  * `GET /api/favorites`
  * `DELETE /api/favorites/:id/delete`