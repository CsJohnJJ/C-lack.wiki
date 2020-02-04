# Users

| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| id              |  integer  | not null, primary key     |
| username        |   string  | not null,indexed, unique  |
| display_name    |   string  | not null                  |
| email           |   string  | not null                  |
| password_digest |   string  | not null                  |
| session_token   |   string  | not null, indexed, unique |
| created_at      |  datetime | not null                  |
| updated_at      |  datetime | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many: :channels, :workspaces, :messages
***
# Workspaces

| column name | data type | details               |
|-------------|:---------:|-----------------------|
| id          |  integer  | not null, primary key |
| name        |   string  | not null              |
| created_at  |  datetime | not null              |
| updated_at  |  datetime | not null              |

* has_many: :channels, :users, :joins
***

# Channels

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| channel_name |   string  | not null                       |
| description  |   string  | not null                       |
| creator_id   |  integer  | not null, indexed, foreign_key |
| workspace_id |  integer  | not null, indexed, foreign_key |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

* indexed on creator_id, workspace_id
* has_many: :users, :messages
* belongs_to: :workspace(workspace_id), :creator(creator_id)
***

# Messages

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| body        |   string  | not null                       |
| author_id   |  integer  | not null, indexed, foreign_key |
| channel_id  |  integer  | not null, indexed, foreign_key |
| created_at  |  datetime | not null                       |
| updated_at  |  datetime | not null                       |

* indexed on author_id, channel_id
* belongs_to: :user(author_id), :channel(channel_id)
***
# Direct Message

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| name        |   string  | not null                       |
| users_id    |  integer  | not null, indexed, foreign key |
| is_group    |  boolean  | inclusion(true/false)          |
| created_at  |  datetime | not null                       |
| updated_at  |  datetime | not null                       |

*

***

# Joins Table

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| user_id     |  integer  | not null, indexed, foreign key |
| sub_id      |  integer  | not null, indexed, foreign key |
| sub_type    |   string  | not null, indexed              |
| created_at  |  datetime | not null                       |
| updated_at  |  datetime | not null                       |
* indexed on member_id, sub_id, sub_type
* sub_id and sub_type are polymorphic association 
* belongs_to: :user(member_id), :channel(channel_id), :workspace(workspace_id

