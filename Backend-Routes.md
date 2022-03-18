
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
- `GET api/tags` - returns all the tags
- `POST api/tags` - creates a new tag
- `PATCH api/tags/:id` - edits a tag
- `DELETE api/tags/:id` - deletes a tag
