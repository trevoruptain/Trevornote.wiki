## users

| column name     | data type     | details                    |
| --------------- |:-------------:| ---------------------------|
| id              | integer       | not null, primary key      | 
| email           | string        | not null, indexed, unique  |
| friendly_name   | string        | not null                   |
| password_digest | string        | not null                   |
| session_token   | string        | not null, indexed, unique  |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

## notes

| column name     | data type     | details                        |
| --------------- |:-------------:| -------------------------------|
| id              | integer       | not null, primary key          | 
| user_id         | string        | not null, indexed, foreign key |
| notebook_id     | string        | not null, indexed, foreign key |
| title           | string        | not null, unique               |
| body            | string        | not null, unique               |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## notebooks

| column name     | data type     | details                        |
| --------------- |:-------------:| -------------------------------|
| id              | integer       | not null, primary key          |
| user_id         | string        | not null, indexed, foreign key | 
| name            | string        | not null, unique               |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## tags

| column name     | data type     | details                        |
| --------------- |:-------------:| -------------------------------|
| id              | integer       | not null, primary key          |
| user_id         | string        | not null, indexed, foreign key | 
| name            | string        | not null, unique               |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## note_shortcuts

| column name     | data type     | details                        |
| --------------- |:-------------:| -------------------------------|
| id              | integer       | not null, primary key          |
| user_id         | string        | not null, indexed, foreign key | 
| note_id         | string        | not null, indexed, foreign key | 
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## notebook_shortcuts

| column name     | data type     | details                        |
| --------------- |:-------------:| -------------------------------|
| id              | integer       | not null, primary key          |
| user_id         | string        | not null, indexed, foreign key | 
| notebook_id     | string        | not null, indexed, foreign key | 
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## notes_tags

| column name     | data type     | details                        |
| --------------- |:-------------:| -------------------------------|
| note_id         | integer       | not null, indexed, foreign_key |
| tag_id          | string        | not null, indexed, foreign key | 