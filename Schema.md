`Users`

| **column name**   | **data type** | **details**|
| -------------     |:-------------:| :------|
| `id`              | integer       | not null, primary key|
| `username`        | string        | not null, indexed |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | string        | not null |
| `updated_at`      | string        | not null |

* index on `username` for faster lookup (discord usernames aren't unique)
* index on `email, unique: true`
* index on `session_token, unique: true`
----------------




`Servers`
| **column name**   | **data type** | **details**|
| -------------     |:-------------:| :------|
| `id`              | integer       | not null, primary key|
| `name`            | string        | not null, indexed |
| `owner_id`        | integer       | not null, indexed, foreign_key|
| `created_at`      | string        | not null |
| `updated_at`      | string        | not null |

* index on `name` (server names aren't unique)
* index on `owner_id, unique: true`
* `owner_id` references `users`
-----


`Channels`
| **column name**   | **data type** | **details**|
| -------------     |:-------------:| :------|
| `id`              | integer       | not null, primary key|
| `name`            | string        | not null |
| `server_id`       | integer       | not null, indexed, foreign_key|
| `created_at`      | string        | not null |
| `updated_at`      | string        | not null |

* index on `server_id`
* `server_id` references `servers`

---------

`Server_Users`
| **column name**   | **data type** | **details**|
| -------------     |:-------------:| :------|
| `id`              | integer       | not null, primary key|
| `user_id`         | integer       | not null, indexed, foreign_key |
| `server_id`       | integer       | not null, indexed, foreign_key|
| `created_at`      | string        | not null |
| `updated_at`      | string        | not null |

* `user_id` references `users`
* `server_id` references `servers`
* index on `[:user_id, :server_id], unique: true`
----

`Messages`
| **column name**   | **data type** | **details**|
| -------------     |:-------------:| :------|
| `id`              | integer       | not null, primary key|
| `body`            | string        | not null |
| `author_id`       | integer       | not null, indexed, foreign_key|
| `channel_id`      | integer       | not null, indexed, foreign_key|
| `created_at`      | string        | not null |
| `updated_at`      | string        | not null |

* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`