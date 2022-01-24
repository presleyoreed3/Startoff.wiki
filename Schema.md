# Postgres Database Schema

## `Users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email unique: true`
* index on `session_token unique: true`
* `has many projects`
* `has many backed_projects`

## `Projects`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| project_name | string    | not null, indexed, unique |
| creator_id   | integer   | not null, indexed         |
| description  | string    | not null                  |
| category     | string    | not null                  |
| current_funding  | string    | not null                  |
| goal_amount  | integer   | not null                  |
| deadline     | datetime  | not null                  |
| created_at   | datetime  | not null                  |
| updated_at   | datetime  | not null                  |

* index on `project_name unique: true`
* index on `category`
* `has many backers`

## `Backers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| backer_id   | integer   | not null, indexed, foreign key |
| project_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `backer_id` references `user_id`
* `project_id` references `project_id`
* index on `[:backer_id, :project_id] unique: true`
* `belongs to project`
* `belongs to user`