# Postgres Data base schema 

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- indexed on `username, unique: true`
- indexed on `email, unique: true` 
- indexed on `session_token, unique: true`
- `has many notes`
- `has many notebooks` 

## `notes` 

| column name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | not null, primary key    |
| `title`       | string    | not null, indexed        |
| `body`        | text      |                          |
| `author_id`   | integer   | not null, foreign_key    |
| `notebook_id` | integer   | foreign_key              |
| `created_at`  | datetime  | not null                 |
| `updated_at`  | datetime  | not null                 |

- indexed on `title`
- `belongs to notebook_id`
- `belongs to author_id`

## `notebooks`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | primary key, not null |
| `title`       | string    | not null, indexed     |
| `author_id`  | integer   | not null, foreign key |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- indexed on `title`
- `has many notes`
- `belongs to author`

## `tags`

| column name | data type  | details               |
|-------------|------------|-----------------------|
| `id`          | integer    | primary key, not null |
| `name`        | string     | not null , indexed    |
| `author_id`   | integer    | not null, foreign key |
| `created_at`  | datetime   | not null              |
| `updates_at`  | updatetime | not null              |

- indexed on `name`
- `belongs to author`

## `note_tags`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | primary key, not null |
| `tag_id`      | integer   | foreign key, not null |
| `note_id`     | integer   | foreign key, not null |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- `belongs to author`
- `belongs to note`
