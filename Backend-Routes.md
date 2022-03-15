# Backend Routes 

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
- `GET /api/notes`
- `GET /api/notes/:id`
- `GET /api/notes/:tag_id`
- `POST /api/notes`
- `PATCH /api/notes/:id` 
- `DELETE /api/notes/:id` 
### `notebooks`
- `GET /api/notebooks` 
- `GET /api/notebooks/:id`
- `POST /api/notebooks`
- `PATCH /api/notebooks/:id`
- `DELETE /api/notebooks/:id`
### `tags` 
- `GET api/tags`
- `POST api/tags`
- `PATCH api/tags/:id`
- `DELETE api/tags/:id`
