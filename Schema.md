# Postgres Database Schema

# users
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| name  | string  | not null |
| email | string  | not null, indexed, unique  |
| location | string  | not null |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

# reviews
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null  |
| body  | string  | not null  |
| author_id | integer  | not null, indexed, foreign key |
| business_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users
* business_id references businesses

# likes
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null  |
| user_id | integer  | not null, indexed, foreign key |
| review_id  | integer  | not null, indexed, foreign key |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* user_id references users
* review_id references reviews

# businesses
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null  |
| name | string  | not null, indexed, unique |
| address  | string  | not null |
| phone_number | string  | not null |
| hours  | string  | not null |
| website  | string  | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |


