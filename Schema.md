## `users`

| field name       | type    |   | conditions                    |
|------------------|---------|---|-------------------------------|
| `id`             | integer |   | primary key, unique, non-null |
| `username`       | string  |   | unique, non-null              |
| `email`          | string  |   | unique, non-null              |
| `password_digest`| string  |   | non-null                      |
| `session_token`  | string  |   | non-null                      |

## `films`

| field name     | type    |   | conditions                    |
|----------------|---------|---|-------------------------------|
| `id`           | integer |   | primary key, unique, non-null |
| `title`        | string  |   | non-null                      |
| `release_year` | integer |   |                               |
| `blurb`        | text    |   |                               |
| `studio`       | string  |   |                               |
| `languages`    | string  |   |                               |
| `country`      | string  |   |                               |

## `people`

| field name   | type    |   | conditions                    |
|--------------|---------|---|-------------------------------|
| `id`         | integer |   | primary key, unique, non-null |
| `name`       | string  |   | non-null                      |
| `birth_date` | date    |   |                               |
| `death_date` | date    |   |                               |
| `birthplace` | string  |   |                               |
| `blurb`      | text    |   |                               |

## `film_crew`

| field name   | type     |   | conditions                                             |
|--------------|----------|---|--------------------------------------------------------|
| `id`         | integer  |   | primary key, unique, non-null                          |
| `film_id`    | integer  |   | foreign key, non-null                                  |
| `person_id`  | integer  |   | foreign key, non-null                                  |
| `position`   | string   |   | non-null, can be "actor", "director", "producer", etc. |
| `role`       | string   |   | should only be non-null if position = 'actor'          |

## `reviews`

| field name   | type    |   | conditions                                                 |
|--------------|---------|---|------------------------------------------------------------|
| `id`         | integer |   | primary key, unique, non-null                              |
| `film_id`    | integer |   | foreign key, non-null                                      |
| `user_id`    | integer |   | foreign key, non-null, [film_id, user_id] should be unique |
| `rating`     | float   |   |                                                            |
| `watched`    | boolean |   | must be true if rating / liked / body is non-null          |
| `liked`      | boolean |   |                                                            |
| `title`      | string  |   | must be null if body is null                               |
| `body`       | text    |   |                                                            |

## `comments`

| field name   | type    |   | conditions                    |
|--------------|---------|---|-------------------------------|
| `id`         | integer |   | primary key, unique, non-null |
| `user_id`    | integer |   | non-null                      |
| `review_id`  | integer |   | non-null                      |
| `body`       | text    |   | non-null                      |

## Table: Likes

| field name | type    |   | conditions                                    |
|------------|---------|---|-----------------------------------------------|
| id         | integer |   | primary key, unique, non-null                 |
| user_id    | integer |   | non-null                                      |
| review_id  | integer |   | non-null, [user_id, review_id] must be unique |

## `lists`

| field name   | type    |   | conditions                    |
|--------------|---------|---|-------------------------------|
| `id`         | integer |   | primary key, unique, non-null |
| `title`      | string  |   | non-null                      |
| `user_id`    | integer |   | non-null                      |
| `body`       | integer |   |                               |

## `list_elements`

| field name   | type    |   | conditions                               |
|--------------|---------|---|------------------------------------------|
| `id`         | integer |   | primary key, unique, non-null            |
| `ord`        | integer |   | non-null, [list_id, ord] must be unique  |
| `list_id`    | integer |   | non-null                                 |
| `film_id`    | integer |   | non-null                                 |

