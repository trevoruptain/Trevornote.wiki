## API Endpoints

### `users`
  * `GET /api/users` - Returns the user's info for the profile info component
  * `POST /api/users` - Sign up

### `notes`

  * `GET /api/notes` - Returns all of a user's notes
  * `GET /api/notes/:id` - Returns a single note
  * `POST /api/notes` - Creates a new note
  * `PATCH /api/notes/:id` - Updates a note
  * `DELETE /api/notes/:id` - Deletes a note

### `notebooks`

  * `GET /api/notebooks` - Returns all of a user's notebooks
  * `GET /api/notebooks/:id` - Returns a single notebook
  * `POST /api/notebooks` - Creates a new notebook
  * `PATCH /api/notebooks/:id` - Updates a notebook
  * `DELETE /api/notebooks/:id` - Deletes a notebook

### `note_shortcuts`

  * `GET /api/note_shortcuts` - Returns all of a user's note shortcuts
  * `POST /api/note_shortcuts` - Creates a new note shortcut
  * `DELETE /api/note_shortcuts/:id` - Deletes a note shortcut
  * `UPDATE /api/note_shortcuts/:id` - Updates a note shortcut

### `notebook_shortcuts`

  * `GET /api/notebook_shortcuts` - Returns all of a user's notebook shortcuts
  * `POST /api/notebook_shortcuts` - Creates a new notebook shortcut
  * `DELETE /api/notebook_shortcuts/:id` - Deletes a notebook shortcut
  * `UPDATE /api/notebook_shortcuts/:id` - Updates a notebook shortcut

### `tags`

  * `GET /api/tags` - Returns all of a user's tags
  * `GET /api/tags/:id` - Returns a single tag
  * `POST /api/tags` - Creates a new tag
  * `PATCH /api/tag/:id` - Updates a tag
  * `DELETE /api/tag/:id` - Deletes a tag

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