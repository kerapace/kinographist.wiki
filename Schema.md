## `users`

| field name       | type    |   | conditions                    |
|------------------|---------|---|-------------------------------|
| `id`             | integer |   | primary key, unique, non-null |
| `username`       | string  |   | unique, non-null, indexed     |
| `email`          | string  |   | unique, non-null, indexed     |
| `password_digest`| string  |   | non-null                      |
| `session_token`  | string  |   | non-null, indexed             |

* Index on `username, unique: true`
* Index on `email, unique: true`
* Index on `session_token`

## `films`

| field name     | type    |   | conditions                    |
|----------------|---------|---|-------------------------------|
| `id`           | integer |   | primary key, unique, non-null |
| `title`        | string  |   | non-null, indexed             |
| `release_year` | integer |   |                               |
| `blurb`        | text    |   |                               |
| `studio`       | string  |   |                               |
| `languages`    | string  |   |                               |
| `country`      | string  |   |                               |

* Index on `title`

## `people`

| field name   | type    |   | conditions                    |
|--------------|---------|---|-------------------------------|
| `id`         | integer |   | primary key, unique, non-null |
| `name`       | string  |   | non-null, indexed             |
| `birth_date` | date    |   |                               |
| `death_date` | date    |   |                               |
| `birthplace` | string  |   |                               |
| `blurb`      | text    |   |                               |

* Index on `name`

## `film_crew`

| field name   | type     |   | conditions                                             |
|--------------|----------|---|--------------------------------------------------------|
| `id`         | integer  |   | primary key, unique, non-null                          |
| `film_id`    | integer  |   | foreign key, non-null, indexed                         |
| `person_id`  | integer  |   | foreign key, non-null, indexed                         |
| `position`   | string   |   | non-null, can be "actor", "director", "producer", etc. |
| `role`       | string   |   | should only be non-null if position = 'actor'          |

* `film_id` references `films`
* `person_id` references `people`
* Index on `film_id`
* Index on `person_id`

## `reviews`

| field name   | type    |   | conditions                                                 |
|--------------|---------|---|------------------------------------------------------------|
| `id`         | integer |   | primary key, unique, non-null                              |
| `film_id`    | integer |   | foreign key, non-null, indexed                             |
| `user_id`    | integer |   | foreign key, non-null, indexed                             |
| `rating`     | float   |   |                                                            |
| `watched`    | boolean |   | must be true if rating / liked / body is non-null          |
| `liked`      | boolean |   |                                                            |
| `title`      | string  |   | must be null if body is null                               |
| `body`       | text    |   |                                                            |

* `film_id` references `films`
* `user_id` references `users`
* Index on `[film_id, user_id], unique: true`

## `comments`

| field name   | type    |   | conditions                    |
|--------------|---------|---|-------------------------------|
| `id`         | integer |   | primary key, unique, non-null |
| `user_id`    | integer |   | non-null                      |
| `review_id`  | integer |   | non-null, indexed             |
| `body`       | text    |   | non-null                      |

* `user_id` references `users`
* `review_id` references `reviews`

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
| `user_id`    | integer |   | non-null, indexed             |
| `body`       | integer |   |                               |

* Index on `user_id`

## `list_elements`

| field name   | type    |   | conditions                               |
|--------------|---------|---|------------------------------------------|
| `id`         | integer |   | primary key, unique, non-null            |
| `ord`        | integer |   | non-null, indexed                        |
| `list_id`    | integer |   | non-null, indexed                        |
| `film_id`    | integer |   | non-null, indexed                        |

* `list_id` refers to `lists`
* `film_id` refers to `films`
* Index on `[list_id, ord], unique: true`
* Index on `film_id`
