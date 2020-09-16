# Schema

## users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique                  |
| first_name      | string    | not null                  |
| account_type    | string    | "business"/"dining"       |
| last_name       | string    | not null                  |
| email           | string    | not null, unique                  |
| primary_location| string    | not null                  |
| prev_reservations| array    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## restaurants

| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| owner_id    | integer   | not null, indexed, foreign|
| price       | string    | not null, ($, $$, $$$)    |
| cuisine     | array     | not null (can have 1+)    |
| description | text      | not null                  |
| capacity    | integer   | not null                  |
| byo         | boolean   | not null                  |
| images      | array     | not null                  |
| hours       | array     | not null                  |
| reservations| array     | not null                  |
| address     | string    | not null                  |
| city        | string    | not null                  |
| state       | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## reservations

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, indexed, foreign|
| restaurant_id | integer   | not null, indexed, foreign     |
| date          | date      | not null              |
| time          | time      | not null              |
| party_size    | integer   | not null              |
| requests      | text      | optional              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

## reviews

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| reservation_id | integer   | not null, indexed, foreign     |
| review         | text      | optional              |
| rating         | integer   | not null (out of 5)   |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |