## API Endpoints

### `users`
  * `GET /api/users` - Returns the user's info for the profile info component
  * `POST /api/users` - Sign up

### `notes`

  * `GET /api/user/notes` - Returns all of a user's notes
  * `GET /api/user/notes/:id` - Returns a single note
  * `POST /api/user/notes` - Creates a new note
  * `PATCH /api/user/notes/:id` - Updates a note
  * `DELETE /api/user/notes/:id` - Deletes a note

### `notebooks`

  * `GET /api/user/notebooks` - Returns all of a user's notebooks
  * `GET /api/user/notebooks/:id` - Returns a single notebook
  * `POST /api/user/notebooks` - Creates a new notebook
  * `PATCH /api/user/notebooks/:id` - Updates a notebook
  * `DELETE /api/user/notebooks/:id` - Deletes a notebook

### `note_shortcuts`

  * `GET /api/user/note_shortcuts` - Returns all of a user's note shortcuts
  * `POST /api/user/note_shortcuts` - Creates a new note shortcut
  * `DELETE /api/user/note_shortcuts/:id` - Deletes a note shortcut
  * `UPDATE /api/user/note_shortcuts/:id` - Updates a note shortcut

### `notebook_shortcuts`

  * `GET /api/user/notebook_shortcuts` - Returns all of a user's notebook shortcuts
  * `POST /api/user/notebook_shortcuts` - Creates a new notebook shortcut
  * `DELETE /api/user/notebook_shortcuts/:id` - Deletes a notebook shortcut
  * `UPDATE /api/user/notebook_shortcuts/:id` - Updates a notebook shortcut

### `tags`

  * `GET /api/user/tags` - Returns all of a user's tags
  * `GET /api/user/tags/:id` - Returns a single tag
  * `POST /api/user/tags` - Creates a new tag
  * `PATCH /api/user/tag/:id` - Updates a tag
  * `DELETE /api/user/tag/:id` - Deletes a tag

## Frontend Routes

  * `/login`
  * `/signup`
  * `/notes` - View all notes
  * `/notes/new` - Create a new note
  * `/notes/:id` - Edit and update notes
  * `/notebooks` - Add, delete, and view all notebooks
  * `/notebooks/new` - Create a new notebook
  * `/notebooks/:id/notes` - View notebook and the notes it contains
  * `/tags` - View all tags
  * `/tags/new` - Create a new tag
  * `/tags/name/notes` - View specific tag and its notes
  * `/shortcuts` - View all shortcuts