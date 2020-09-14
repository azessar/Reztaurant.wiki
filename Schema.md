# Schema

## Users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Restaurants

| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| owner_id    | integer   | not null, indexed         |
| cuisine     | string    | not null, ($, $$, $$$)    |
| price       | string    | not null                  |
| description | text      | not null                  |
| city        | string    | not null                  |
| state       | string    | not null                  |

## Reservations

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, indexed     |
| restaurant_id | integer   | not null, indexed     |
| date          | date      | not null              |
| time          | time      | not null              |
| party_size    | integer   | not null              |
| requests      | text      | optional              |

## Reviews

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| restaurant_id  | integer   | not null, indexed     |
| reservation_id | integer   | not null, indexed     |
| review         | text      | optional              |
| rating         | integer   | not null (out of 5)   |