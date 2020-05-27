# Postgres Database Schema

# users
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| fname  | string  | not null |
| lname  | string  | not null |
| email | string  | not null, indexed, unique  |
| zipcode | string  | not null |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on email, unique: true
* index on session_token, unique: true

# reviews
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null  |
| body  | string  | not null  |
| author_id | integer  | not null, indexed, foreign key, unique |
| business_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users, unique on scope of business_id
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
| price_range  | string  | not null |
| address  | string  | not null |
| longitude | float  | not null |
| latitude  | float  | not null |
| phone_number | string  | not null |
| hours  | string  | not null |
| website  | string  | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on name, unique: true

# categories
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null  |
| shopping | string | not null |
| nightlife | string  | not null |
| automotive | string  | not null  |
| home_services  | string  | not null  |
| active_life  | string | not null  |

# categories_businesses
| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null  |
| shopping | string | not null |
| nightlife | string  | not null |
| automotive | string  | not null  |
| home_services  | string  | not null  |
| active_life  | string | not null  |


