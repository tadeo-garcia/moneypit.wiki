## Users
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| email         | string      | not null                  |
| username      | string      | not null, indexed         |
| last_name     | string      | not null                  |
| first_name    | string      | not null                  |
| password      | string      | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |


## Projects
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| owner_id      | integer     | not null                  |
| description   | string      | not null                  |
| organization  | string      | not null                  |
| location      | string      | not null                  |
| category_id   | integer     | not null                  |
| funding_goal  | integer     | not null, default(0)      |
| launch_date   | datetime    | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

projects belongs_to users (foreignKey owner_id)