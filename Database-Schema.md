![db-schema-png](https://github.com/tannerhladek/cacophony/blob/main/app/db_schema/cacophony-discord-clone.png)

## Users Table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| user_id     | int         | FK (references users.id), not null |
| post_id     | int         | FK (references posts.id), not null |
| content     | varchar     | not null                           |
| created_at  | date_time   |                                    |
| updated_at  | date_time   |                                    |