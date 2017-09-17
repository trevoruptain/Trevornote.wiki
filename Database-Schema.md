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
| title           | string        | not null, unique               |
| user_id         | string        | not null, indexed, foreign key |
| notebook_id     | string        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

## notebooks

| column name     | data type     | details                    |
| --------------- |:-------------:| ---------------------------|
| id              | integer       | not null, primary key      | 
| email           | string        | not null, indexed, unique  |
| friendly_name   | string        | not null                   |
| password_digest | string        | not null                   |
| session_token   | string        | not null, indexed, unique  |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

## tags

| column name     | data type     | details                    |
| --------------- |:-------------:| ---------------------------|
| id              | integer       | not null, primary key      | 
| email           | string        | not null, indexed, unique  |
| friendly_name   | string        | not null                   |
| password_digest | string        | not null                   |
| session_token   | string        | not null, indexed, unique  |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

## shortcuts

| column name     | data type     | details                    |
| --------------- |:-------------:| ---------------------------|
| id              | integer       | not null, primary key      | 
| email           | string        | not null, indexed, unique  |
| friendly_name   | string        | not null                   |
| password_digest | string        | not null                   |
| session_token   | string        | not null, indexed, unique  |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |