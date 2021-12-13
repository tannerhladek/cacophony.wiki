![db-schema-png](https://github.com/tannerhladek/cacophony/blob/main/app/db_schema/cacophony-discord-clone.png)

## Users Table
| column name | column type | constraints      |
|-------------|-------------|------------------|
| id          | int         | PK               |
| username    | varchar     | not null, unique |
| email       | varchar     | not null, unique |
| created_at  | date_time   |                  |
| updated_at  | date_time   |                  |


## Servers Table
| column name      | column type | constraints                        |
|------------------|-------------|------------------------------------|
| id               | int         | PK                                 |
| owner_id         | int         | FK (references users.id), not null |
| name             | varchar     | not null, unique                   |
| private          | boolean     | not null                           |
| server_image_url | varchar     |                                    |
| created_at       | date_time   |                                    |
| updated_at       | date_time   |                                    |


## Members Table
| column name | column type | constraints                          |
|-------------|-------------|--------------------------------------|
| id          | int         | PK                                   |
| user_id     | int         | FK (references users.id), not null   |
| server_id   | int         | FK (references servers.id), not null |
| created_at  | date_time   |                                      |
| updated_at  | date_time   |                                      |


## Channels Table
| column name | column type | constraints                          |
|-------------|-------------|--------------------------------------|
| id          | int         | PK                                   |
| server_id   | int         | FK (references servers.id), not null |
| name        | varchar     | not null                             |
| created_at  | date_time   |                                      |
| updated_at  | date_time   |                                      |


## Channel Messages Table
| column name | column type | constraints                           |
|-------------|-------------|---------------------------------------|
| id          | int         | PK                                    |
| user_id     | int         | FK (references users.id), not null    |
| channel_id  | int         | FK (references channels.id), not null |
| content     | varchar     | not null                              |
| created_at  | date_time   |                                       |
| updated_at  | date_time   |                                       |


## Direct Messages Table
| column name      | column type | constraints                        |
|------------------|-------------|------------------------------------|
| id               | int         | PK                                 |
| creator_user_id  | int         | FK (references users.id), not null |
| receiver_user_id | int         | FK (references users.id), not null |
| content          | varchar     | not null                           |
| created_at       | date_time   |                                    |
| updated_at       | date_time   |                                    |


