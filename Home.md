![](https://dbdiagram.io/d/64629a83dca9fb07c42128cb)
# Database Schema

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| password    | string    | not null                  |
| first_name  | string    | not null                  |
| last_name   | string    | not null                  |
| email       | string    | not null, unique          |
| profile_pic | string    |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


## 'restaurants'

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| phone_number| string    | not null                  |
| address     | string    | not null                  |
| city        | string    | not null                  |
| state       | string    | not null                  |
| zipcode     | string    | not null                  |
| lat         | float     | not null                  |
| lng         | float     | not null                  |
| price       | string    | not null                  |
| hours       | string    |                           |
| description | string    |                           |
| categories  | string    |                           |
| website     | string    |                           |
| owner_id    |  integer  | not null , foreign key    |