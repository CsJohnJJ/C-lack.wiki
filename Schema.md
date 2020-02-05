# Users

| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| id              |  integer  | not null, primary key     |
| username        |   string  | not null, indexed, unique |
| display_name    |   string  | not null                  |
| email           |   string  | not null, unique          |
| password_digest |   string  | not null                  |
| session_token   |   string  | not null, indexed, unique |
| created_at      |  datetime | not null                  |
| updated_at      |  datetime | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many: :channels, :workspaces, :messages
***

# Channels

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| name         |   string  | not null                       |
| description  |   string  | not null                       |
| creator_id   |  integer  | not null, indexed, foreign_key |
| is_private   |  boolean  | not null,inclusion[true, false}|
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

* has_many: :users, :messages
* belongs_to: :creator(creator_id)
***

# Messages

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| id              |  integer  | not null, primary key          |
| user_id         |  integer  | not null, indexed, foreign key |
| body            |    text   | not null                       |
| messageble_id   |  integer  | not null, indexed, foreign key |
| messageble_type |  integer  | not null                       |
| parent_id       |  integer  | not null, indexed, foreign key |
| created_at      |  datetime | not null                       |
| updated_at      |  datetime | not null                       |

* messageble refers to polymorphic association between messages and either channel or DM

***
# Direct Message

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| created_at  |  datetime | not null                       |
| updated_at  |  datetime | not null                       |


***

# Memberships 
| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| id              |  integer  | not null, primary key          |
| user_id         |  integer  | not null, indexed, foreign key |
| memberable_id   |  integer  | not null, indexed, foreign key |
| memberable_type |   string  | not null                       |
| created_at      |  datetime | not null                       |
| updated_at      |  datetime | not null                       |

*memberable refers to a polymorphic association between memberships and either channels or direct messages [user_id, memberable_id]


***
***
# BONUS FEATURE
# Workspaces

| column name | data type | details               |
|-------------|:---------:|-----------------------|
| id          |  integer  | not null, primary key |
| name        |   string  | not null              |
| created_at  |  datetime | not null              |
| updated_at  |  datetime | not null              |

* has_many: :channels, :users, :joins
***

