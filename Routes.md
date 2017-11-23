# Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoinds

### `users`

* `GET /api/users/:id` -returns user info and all associated entities
* `POST /api/users` -sign up

### `session`

* `POST /api/session` -login
* `DELETE /api/session` -logout

### `notes`

* `GET` /api/notes` -fetch all of current_user's notes
* `POST /api/notes` -create new note
* `PATCH /api/notes` -edit note
* `DELETE /api/notes` -delete note

### `notebooks`

* `POST /api/notebooks` -create new notebook
* `PATCH /api/notebooks` -edit notebook
* `DELETE /api/notebooks` -delete notebook

### `tags`

* `POST /api/tags` -create new tag
* `PATCH /api/tags` -edit tag
* `DELETE /api/tags` -delete tag

### `shortcuts`

* `POST /api/shortcuts` -create new shortcut
* `DELETE /api/shortcuts` -delete shortcut

____

## Frontend Routes

* `/` -show front page
* `/login`
* `/home` -`/` should redirect here if logged in
* `/signup` -`/home` should redirect here if not logged in
* `/home#n=:noteId` -show a note
* `/home#b=:noteBookId` -show a notebook's associated notes in the nav
* `/home#t=:tagId` -show a tag's associated notes in the nav
* `/home#x=:searchQuery` -show a search's results
