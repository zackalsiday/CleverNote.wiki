
## HTML 
- `GET /` - `StaticPagesController#root` 

## API Endpoints 
### `users` 
- `GET /api/users` - returns the user information 
- `POST /api/users` - sign up  
### `sessions` 
- `POST /api/session` - log in 
- `DELETE /api/session` - log out 
### `notes`
- `GET /api/notes` - returns all the notes
- `GET /api/notes/:id` - returns a selected note
- `GET /api/notes/:tag_id` returns all the notes with the tag label
- `POST /api/notes` - creates a note
- `PATCH /api/notes/:id` - edits/updates a note
- `DELETE /api/notes/:id` - deletes a note.
### `notebooks`
- `GET /api/notebooks` - returns all of the notebooks.
- `GET /api/notebooks/:id` - returns a single notebook.
- `POST /api/notebooks` - creates a notebook.
- `PATCH /api/notebooks/:id` - updates/edits a notebook
- `DELETE /api/notebooks/:id` - deletes a notebook
### `tags` 
- `GET api/tags` 
- `POST api/tags`
- `PATCH api/tags/:id`
- `DELETE api/tags/:id`
